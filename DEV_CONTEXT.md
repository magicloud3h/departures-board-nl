# Development Context & Handoff — `departures-board-nl`

Dit document vat alle architectuurdetails, ontwerpbeslissingen en doorgevoerde wijzigingen samen uit de vorige ontwikkelsessie, zodat een volgende agent/sessie direct en foutloos verder kan werken.

---

## 1. Project- & Build-architectuur

- **Hardware:** ESP32 D1 Mini (`CH9102`, USB-COM5 tijdens ontwikkeling) + 3.12" 256×64 monochrome OLED (`SSD1322`, 4-wire SPI via `U8g2`).
- **Build-systeem:** PlatformIO (`platformio.ini`) met `pioarduino/platform-espressif32#55.03.312-1`, `ArduinoJson@7.2.2`, `U8g2@2.36.5`, `ESPAsyncWebServer@3.12.1`, `WiFiManager@2.0.17`.
  - **Let op:** PlatformIO Core moet `>=6.2.0` (zonder `-post.1`) zijn voor `pioarduino`.
  - **Webinterface-generatie:** `extra_scripts = pre:scripts/generate_headers.py` comprimeert `web/*.htm` (o.a. `web/index.htm`) automatisch met gzip naar C-arrays in `include/webgui/*.h` (o.a. `include/webgui/index.h`). Na wijzigingen in `web/index.htm` altijd opnieuw bouwen of `python scripts/generate_headers.py` draaien.
- **Bestandsstructuur:**
  - `src/Departures Board.cpp` — monolithisch hoofdbestand (configuratie, webserver, Core 0 achtergrond-fetchtaak, Core 1 U8g2-displayloops).
  - `lib/SharedDataStructs/sharedDataStructs.h` — gedeelde structs `rdStation`, `rdService`, `rdiStation`, `busTubeStation`, `coaches`, `sharedBufferSpace`.
  - `web/index.htm` — Bootstrap 5 + jQuery + Bootstrap 3 Typeahead webconfiguratiepagina.
- **Core 0 / Core 1 architectuur:**
  - Netwerkcalls draaien asynchroon in `fetchDeparturesTask()` op **Core 0** (stack 10240 bytes) en schrijven naar `xfrStation` / `xfrBusTubeStation`.
  - **Core 1** (`loop()`) kopieert data naar `rdStation station` en ververst het OLED-display zonder stotteren.
- **Geheugen / anti-OOM:**
  - Alle nieuwe API-calls gebruiken `http.useHTTP10(true)` + `Accept-Encoding: identity` en streamen direct van `http.getStream()` in `deserializeJson(doc, stream, DeserializationOption::Filter(filter))` (ArduinoJson v7 `JsonDocument`). Nooit `http.getString()` gebruiken voor grote API-responses.
  - Bij opeenvolgende HTTPS-calls (zoals NS `/departures` gevolgd door Virtual Train API) eerst `http.end()` + `doc.clear()` aanroepen zodat er nooit twee TLS-verbindingen tegelijk open staan.
- **U8g2 Fonts & ASCII:**
  - Project compileert met `-DU8G2_WITHOUT_UNICODE`; tekens `> 127` in `NatRailSmall9` zijn custom pictogrammen (treinneuzen `\xD7`/`\xD8`, wagonsegment `\xC7`, wagoncijfers `'0'..'9' + 152`, koppeling `\xD2`, busicoon `\x86`, enz.).
  - Alle Nederlandse teksten uit NS/OVAPI worden daarom door `sanitizeDutchAscii()` gehaald (zet `é`, `ë`, `ï`, `ö`, `ü`, enz. om naar plain ASCII).

---

## 2. Board Modes & Configuratie

- `enum boardModes`:
  - `0 = MODE_RAIL` (UK National Rail — volledig behouden)
  - `1 = MODE_TUBE` (London Underground — volledig behouden)
  - `2 = MODE_BUS` (UK BusTimes — volledig behouden)
  - `3 = MODE_NL_TRAIN` (NS Reisinformatie API v2 + Virtual Train API)
  - `4 = MODE_NL_BUS` (OVAPI)
- **Instellingen (`NLConfig` in `src/Departures Board.cpp`):**
  - `nlTrainCode` (UIC-code of stationsverkorting)
  - `nlTrainName` (volledige stationsnaam voor de kopregel)
  - `nlTrainLat`, `nlTrainLon` (coördinaten voor weer-integratie)
  - `nsApiKey` (`Ocp-Apim-Subscription-Key`)
  - `nlBusCode` (OVAPI halte TPC-code)
  - Statusvlaggen: `nlTrainIsSet`, `nlBusIsSet` (ook meegenomen in `MODE_NEXTMODE` touch-cycling, `setup()`, `/savesettings`, `/savekeys`).
  - **Opslaan:** `/savesettings` schrijft de volledige JSON-body van `web/index.htm` direct weg als `/config.json` op LittleFS. `loadConfig()` en `loadSlot()` lezen de NL-velden uit `config.json`.
  - **First-time setup:** De originele UK `/keys.htm` flow blijft behouden wanneer `/apikeys.json` nog niet bestaat.

---

## 3. Mode 3 — NL Trein (NS API)

### API-koppelingen
1. **Vertrektijden (`fetchNlTrainDepartures()`):**
   - URL: `https://gateway.apiportal.ns.nl/reisinformatie-api/api/v2/departures?<uicCode=|station=><code>&maxJourneys=9`
     - Detecteert automatisch: alleen cijfers → `?uicCode=`, anders → `?station=`.
   - Header: `Ocp-Apim-Subscription-Key: <nsApiKey>`.
   - Filter: `direction`, `trainCategory`, `product.number`, `product.shortCategoryName`, `plannedDateTime`, `actualDateTime`, `plannedTrack`, `actualTrack`, `delayInMinutes`, `cancelled`, `routeStations[0].mediumName`.
   - Verversingsinterval: `NLTRAINDATAUPDATEINTERVAL` (60s).
2. **Stationsnaam opzoeken & Autocomplete:**
   - Web-endpoint `GET /nsstations?q=<query>` (`handleNsStations()`) met optionele header `X-NS-Api-Key` (fallback naar opgeslagen `nlConfig.nsApiKey`).
   - Proxiet naar `https://gateway.apiportal.ns.nl/reisinformatie-api/api/v2/stations?q=...&limit=10&countryCodes=NL` met strikte filter (`code`, `UICCode`, `namen.lang`, `lat`, `lng`).
   - In `web/index.htm` (`#nlTrainBox`): eerst het **NS API Key**-veld, daaronder Bootstrap Typeahead-zoekveld `#searchNameNL` (zoekt vanaf 2 tekens op naam, verkorting of UIC-code en vult `nlTrainName`, `nlTrainCode`, `nlTrainLat`, `nlTrainLon` automatisch in). Handmatig een code intypen blijft mogelijk.
   - Als `nlTrainName` leeg is (oude config of handmatige code), lost `resolveNlStationName()` eenmalig automatisch de volledige naam (`namen.lang`) op.
3. **Treinformatie / gekoppelde treinstellen (`fetchNlTrainUnits()`):**
   - **Let op:** Gebruikt het **NS Virtual Train API** endpoint (niet `/api/v2/journey`):
     `https://gateway.apiportal.ns.nl/virtual-train-api/v1/trein?lang=NL&ids=<product.number>`
   - Wordt alleen aangeroepen voor de 1e trein (`service[0]`) indien niet geannuleerd en het treintype valt in `isNlFormationTrainCategory()`:
     `IC`, `ICD`, `ECD`, `ECC`, `EST`, `ICE`, `EC`, `INT`, `ICN`, `NJ`, `TGV`, `THA`, `EIC`.
   - Filter past zich automatisch aan op root-array `[...]` of root-object `{...}` (via `stream.peek()`) en telt per materieeldeel in `materieeldelen[]` het aantal bakken via `bakken.size()` (filtertruc `bakken[0]["_"] = true` zodat zware velden binnen `bakken` geen RAM kosten; fallback op `materieeldelen[].lengte` en root `lengte`).
   - Resultaat wordt 3 minuten gecachet per `station|trainNumber|plannedDT` (alleen als `units` niet leeg is).
   - **Gekoppelde treinstellen op het display:** Bit `16` (`0x10`) in `station.coach[i].data` markeert het laatste rijtuig vóór een volgend gekoppeld treinstel. In `drawStationBoard()` wordt daar `\xD8 \xD7` (sluitende rechterneus + spatie + nieuwe linkerneus) getekend in plaats van koppeling `\xD2`, zodat bijv. 2×3 bakken als twee losse gekoppelde treinstellen verschijnen: `< [1]|[2]|[3] > < [4]|[5]|[6] >`.

### Displayregels voor Mode 3 (Nederlandse labels; Modes 0–2 blijven Engels)
- **Kopregel:** Volledige stationsnaam (`nlTrainName`).
- **Bestemming:** `<trainCategory> <direction>` (bijv. `IC Vlissingen`, `SPR Leeuwarden`).
- **Spoor:** `Spoor <track>` (voorkeur voor `actualTrack`, fallback `plannedTrack`; `plat[12]` buffer tegen overflow).
- **Status rechts (`etd`, max 10 tekens in `char etd[11]`):**
  - Op tijd → **leeg** (geen `"Op tijd"` tonen; `Spoor X` lijnt dan strak rechts uit zonder out-of-bounds read op lege `etd`).
  - Vertraagd → `+<X> min` (uit `delayInMinutes` of berekend uit `actualDateTime - plannedDateTime`).
  - Geannuleerd → **`Rijdt niet`** en spoornummer wordt **niet getoond** (`svc.platform[0] = '\0'`).
- **Regel 2 (`LINE2`) & Regel 3 (`LINE3`):**
  - `Via: <routeStations>` voor niet-Sprinters; voor **Sprinters (`SPR` / `Sprinter`)** wordt `Via:` altijd overgeslagen.
  - Afwisselend met het treindiagram (als `trainLength > 0` en `showFormation == true`; anders `"Deze trein heeft X rijtuigen."`).
  - **Geen lege regel 2:** Via `line2ShowsNextTrain` wordt automatisch de **2e trein** op `LINE2` getoond zodra `numMessages == 0` (geen `Via:`, geen treindiagram, geen RSS — bijv. bij Sprinters, directe ritten zonder tussenstops of geannuleerde 1e trein), en scrollt `LINE3` vanaf de 3e trein.
- **Ordinals & attributie:** `2e`, `3e`, `4e`... en `Powered by NS API`.
- **Debug via `/info`:** `NS OK: UP/NC N:<aantal> L:<lengte>(VT:<bijv. 4+6>) T:<ms>`.

---

## 4. Mode 4 — NL Bus (OVAPI)

### API-koppeling (`fetchNlBusDepartures()`)
- URL: `http://v0.ovapi.nl/tpc/<nlBusCode>/departures` (plain HTTP).
- Verversingsinterval: `NLBUSDATAUPDATEINTERVAL` (45s).
- Strikte wildcard-filter op `*[Stop][TimingPointName]` en `*[Passes][*]` (`LinePublicNumber`, `DestinationName50`, `LineName`, `LineDirection`, `TargetDepartureTime`, `ExpectedDepartureTime`, `JourneyStopType`, `TripStopStatus`).
- **Parsing & sortering:**
  - Negeert ritten met `JourneyStopType == "LAST"` of `TripStopStatus == "PASSED"`.
  - **Bestemming:** Gebruikt `LineName` (gesplitst op `" - "`) met slimme cross-check tegen `DestinationName50` (als één van beide eindpunten al in `DestinationName50` voorkomt, wint dat eindpunt altijd). Zo niet (bijv. generieke `DestinationName50 = "Station"`), dan geldt `LineDirection == 1` → deel vóór `" - "` en `LineDirection == 2` → deel ná `" - "`.
  - **Tijden:** `sTime` = `TargetDepartureTime.substring(11, 16)`. `etd` wordt alleen gevuld met `ExpectedDepartureTime.substring(11, 16)` als deze afwijkt van `sTime` en de rit niet vervallen is (toont dan `Verw. HH:MM`, anders gewoon `HH:MM`).
  - **Live- & uitvalstatus (`TripStopStatus`):** `"CANCEL"` zet `service[i].isCancelled` (toont `Rijdt niet` zonder live-icoon); `"DRIVING"` of `"ARRIVED"` zet `service[i].atPlatform` (via `xfrBusTubeStation.service[i].timeToStation`: `-1` = geannuleerd, `1` = rijdend/aangekomen, `0` = gepland).
  - Chronologisch gesorteerd op volledige ISO `ExpectedDepartureTime` (fallback `TargetDepartureTime`) via `std::vector` + `std::sort`, maximaal 5 vertrekken getoond.

### Displayregels voor Mode 4
- **Kopregel:** Haltenaam uit `Stop.TimingPointName` (fallback `Halte <TPC>`).
- **Live Wi-Fi/signaal-icoon:** `drawLiveBusIcon()` tekent een 7×6 pixel Wi-Fi-symbool direct links naast de vertrektijd wanneer `TripStopStatus` = `"DRIVING"` of `"ARRIVED"`. Bij `"PLANNED"` wordt het icoon weggelaten.
- **Attributie:** `Powered by OVAPI`.

---

## 5. Bouwen & Flashen

- **Via USB (COM5):**
  ```powershell
  pio run -t upload --upload-port COM5
  ```
- **Via Wi-Fi (OTA):**
  1. `pio run` (genereert `.pio/build/esp32dev/firmware.bin` inclusief geüpdatete `include/webgui/index.h`).
  2. Open `http://<IP-van-je-bord>/update` en upload `firmware.bin`.
- **Handige diagnostische endpoints op de ESP32:**
  - `http://<IP>/info` — geheugen, uptime, laatste API-resultaat (`NS OK: ... L:6(VT:3+3)` / `OVAPI OK: ...`).
  - `http://<IP>/screen.bmp` — live screenshot van het OLED-scherm.
