🇳🇱 Nederlands · [🇬🇧 English](CHANGELOG.en.md)

# Changelog

Alle noemenswaardige wijzigingen. Formaat volgens [Keep a Changelog](https://keepachangelog.com/nl/1.1.0/),
versies volgens [SemVer](https://semver.org/lang/nl/).

Een nieuwe release wordt automatisch gemaakt zodra `project_version` in
`esphome/components/basis.yaml` verandert. Voeg dan eerst hier (en in `CHANGELOG.en.md`) een
sectie `## [x.y.z]` toe, anders mislukt de release met een duidelijke foutmelding.

## [Unreleased]

### Gewijzigd
- **DIY-pagina:** vijf nieuwe aansluitschema's (water + kWh, alleen water, alleen kWh, 2-draads sensor en de kant-en-klare S0tool) vervangen de oude schema's en foto's.

### Opgelost
- **Aansluitschema's:** de lijnen hebben nu in alle schema's de echte draadkleuren van de NPN-sensor: bruin is 5V, zwart is D2 (signaal) en blauw is GND.
- **Cyble Sensor V2 en andere 2-draads sensoren (zoals een reedcontact):** de 10K-weerstand hoort tussen 5V en D2, net als bij de NPN-sensor, en niet tussen GND en D2. Aangepast op de DIY-pagina, de installatiepagina en in de README. Op de kant-en-klare S0tool zit de weerstand al op de print.
- **NPN-sensor:** in twee oude schema's waren de zwarte en blauwe draad omgewisseld. Zwart is het signaal (D2), blauw is GND.

## [3.6.14] - 2026-12-30

### Toegevoegd
- **Nieuwe configuratie `s0tool-watermeter-eng`:** alleen de watermeter, met Engelse entiteitsnamen (`esphome/watermeter_eng.yaml`). Entity-ID's zijn gelijk aan het waterdeel van `s0tool-standard-eng` (bijvoorbeeld `sensor.water_meter_total`).
- **Home Assistant-package voor de Engelse watermeter:** `packages/s0tool_watermeter_eng.yaml` met utility meters, updatemelding en meterstand, zonder kWh-sensoren.
- **Nieuwe configuratie `s0tool-kwh-puls-eng`:** alleen de kWh-meter, met Engelse entiteitsnamen (`esphome/S0-puls-kwhpuls_eng.yaml`), met een eigen Home Assistant-package `packages/s0tool_kwh_eng.yaml`.
- **Installatiepagina:** nieuwe kaarten voor de Engelse watermeter en de Engelse kWh-meter.
- De nieuwe configuraties zijn toegevoegd aan `build.yml`, zodat de firmware en het manifest automatisch worden gebouwd.

### Gewijzigd
- **`s0tool-dsz15de-water`:** de standaard pulswaarde is nu 1000 imp/kWh (was 2000), gelijk aan de S0-uitgang van de Eltako DSZ15DE-3x80A. Bestaande apparaten bewaren hun ingestelde waarde: zet "Pulse rate kWh" zelf op 1000.
- **Installatiepagina opnieuw ingedeeld:** Engelse en Nederlandse versie staan nu apart naast elkaar, met compactere kaarten, een EN/NL-label op de speciale configuraties en de gekozen firmware boven de Connect-knop.

### Opgelost
- **Home Assistant-packages:** in `packages/s0tool_nl.yaml` en `packages/s0tool_standard_eng.yaml` stonden de utility meters onder extra kopjes (`energy:`, `water:`), waardoor Home Assistant ze afkeurde. De uitleg gebruikt nu `!include_dir_named packages/`, passend bij deze bestanden.

## [3.6.13] - 2026-11-22

### Toegevoegd
- **Nieuwe configuratie `s0tool-dsz15de-water`:** de Eltako DSZ15DE-3x80A (kWh) met een watermeter, met Engelse entiteitsnamen (`esphome/DSZ15DE-3x80A-water_eng.yaml`, `esphome/components/kwhpuls_DSZ15DE.yaml`). De S0-ingang gebruikt een filter van 30 ms voor de korte pulsen van deze meter, standaard 2000 imp/kWh (instelbaar 10-4000). Entity-ID's zijn Engels, net als bij `s0tool-standard-eng`.
- **Installatiepagina:** nieuwe kaart "DSZ15DE-3x80A-water" met foto van de meter.
- De nieuwe configuratie is toegevoegd aan `build.yml`, zodat de firmware en het manifest automatisch worden gebouwd.

### Gewijzigd
- **ESPHome 2026.11:** de firmware wordt gebouwd met ESPHome 2026.11.0 (was 2026.10.0).
- `tx_buffer_size: 200` uitgecommentarieerd in `basis.yaml` en `basis_eng.yaml`: de logger gebruikt nu weer de standaard buffergrootte van ESPHome.
- **Installatiepagina:** de kaart "Puls Water Internal" wees naar een manifest dat niet bestond (`s0tool-puls-water-internal`) en gebruikt nu de echte naam `s0tool-standard-internal`. De kaart "Flux & Puls" is verwijderd: die had geen firmware, "Standard Flux" dekt dit.

## [3.6.12] - 2026-11-15

### Toegevoegd
- **Nieuwe configuratie `s0tool-standard-eng`:** de Standard (watermeter + kWh) met Engelse entiteitsnamen voor buitenlandse gebruikers (`esphome/pulscounter_eng.yaml`, `basis_eng.yaml`, `kwhpuls_eng.yaml`, `watermeter_eng.yaml`). Entity-ID's zijn hier Engels (bijvoorbeeld `sensor.current_power`), dus de bestaande Nederlandse Home Assistant packages en utility meters passen er niet automatisch bij. De namen van de diagnostische sensoren (`s0tool online since`, `s0tool IP address`, `s0tool MAC address`) bevatten bewust niet de apparaatnaam, zodat ze beter te vertalen zijn.
- De Engelse Home Assistant-acties heten `meter_reading_water` en `meter_reading_kwh`.
- **Home Assistant-bestanden voor de Engelse Standard:** `packages/s0tool_standard_eng.yaml` en `utility_meter/utility_eng.yaml` met Engelse entity-ID's. De Nederlandse bestanden (`packages/s0tool_nl.yaml`, `utility_meter/utility.yaml`) blijven voor de Nederlandse Standard en hebben nu een kop die dat aangeeft.
- **README:** sectie "Which Standard do you have?" en voor utility meters, updatemeldingen en het aanpassen van meterstanden een Nederlandse en een Engelse variant.

### Gewijzigd
- **Installatiepagina:** "Standard (English entity names)" is nu de standaard voorgeselecteerde configuratie, de bestaande kaart heet "Standard (Dutch entity names)".
- De nieuwe configuratie staat in de tabel op de CI/CD-pagina. Hij wordt na het mergen aan `build.yml` toegevoegd, omdat de firmware zijn onderdelen via `ref: main` ophaalt.

## [3.6.11] - 2026-11-07

### Toegevoegd
- **Vertalingen voor Home Assistant** in `s0tool_translations/`: Nederlands, English, Deutsch en Français (49 entiteiten per taal). Alleen de weergegeven naam verandert, de entity-ID's blijven gelijk, dus dashboards, utility meters en het Energy-dashboard blijven werken.
- **Nieuwe pagina Translations** op s0tool.nl met taalkiezer en download (zip), in het menu van alle pagina's.
- **Controle van de vertalingen:** `check_translations.py` en de workflow *Translations* controleren dat de bestanden geldige YAML zijn en dezelfde entiteiten bevatten. De downloadbestanden worden bij elke site-build automatisch gemaakt.

### Gewijzigd
- **Installatiepagina verbeterd:** elke configuratiekaart toont nu waarvoor je hem gebruikt, de pinnen (D2/D5), voorbeeldmeters en de standaard imp/kWh, zodat je makkelijker de juiste configuratie kiest. Ook de Translations-link staat in het menu.
- **Website bijgewerkt met een beter lettertype:** de configuratiekaarten gebruiken nu een duidelijk leesbaar schreefloos lettertype (DM Sans) in plaats van Space Mono.
- `esp8266_store_log_strings_in_flash` uitgecommentarieerd in `basis.yaml`: ESPHome negeert deze optie en wijst hem vanaf 2027.4.0 af.
- README: uitleg over de vertalingen.

## [3.6.10] - 2026-10-29

### Gewijzigd
- **Minimale versies:** Home Assistant en ESPHome minimaal **2026.8**. De firmware wordt gebouwd met ESPHome 2026.8.0.
- Documentatie en CI/CD bijgewerkt voor ESPHome 2026.8.
- **Eltako DSZ15DE-3x80A:** de WSZ15D32A-configuratie en de keuzelijst op de installatiepagina noemen nu ook dit meter-model.
- **Navigatie:** link naar de CI/CD-pagina op alle pagina's van s0tool.nl.

### Toegevoegd
- **Nieuwe CI/CD-pagina** op s0tool.nl, met uitleg over bouwen en releases en de projectbadges.
- **Cyble Sensor V2:** aansluitschema op de pagina *DIY of kopen* (10K-weerstand tussen `GND` en `D2`).
- **kWh-meters:** tabel met bekende S0-meters en uitleg over pulsen per kWh.
- **Utility meters:** uitleg bij problemen oplossen over uur-, dag-, week- en maandverbruik in Home Assistant.
- **Handmatig Wi-Fi instellen** op de installatiepagina, voor wie geen Chrome of Edge heeft (Firefox, Safari, mobiel): verbind met het access point `S0tool` en ga naar `192.168.4.1`.
- **Automatische releases:** er wordt vanzelf een release gemaakt (met tweetalige notities) zodra `project_version` in `basis.yaml` verandert.
