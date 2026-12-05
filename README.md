_(Find the [English project description](#stromgedacht-api-sensor-for-home-assistant) below)_

## StromGedacht API-Sensor für Home Assistant

Die Datei [sensor.yml](sensor.yml) bindet die [StromGedacht API](https://www.stromgedacht.de/api-docs) in Home Assistant ein. [StromGedacht](https://www.stromgedacht.de/) ist ein Angebot von TransnetBW (Baden-Württemberg), an dem seit 2026 auch EWE NETZ (Teile Niedersachsens) beteiligt ist. Du kannst die API für Postleitzahlen im Netzgebiet von TransnetBW in Baden-Württemberg und im Netzgebiet von EWE NETZ in Niedersachsen nutzen. Die Werte gelten für die von Dir eingestellte Postleitzahl:

- **Aktueller Status** als Code und als Text auf Deutsch oder Englisch
- **Statusprognose** für den aktuellen Tag, ab 18 Uhr auch für den Folgetag
- **Lastprognose** mit Last, erneuerbarer Erzeugung, Residuallast und Supergrün-Schwelle (nur im Netzgebiet von TransnetBW)

### Wofür Du die Informationen nutzen kannst

Du kannst damit z.B.

- das Laden Deines Elektroautos an der eigenen Wallbox während einer Orange- oder Rot-Phase pausieren
- das Laden des eigenen Hausakkus höher priorisieren als das Einspeisen, wenn ohnehin schon ausreichend PV-Strom im Netz vorhanden ist
- den Hausakku in einer Grün- oder Supergrün-Phase mit Strom aus dem Netz laden, um während einer Orange-Phase den eigenen Haushalt aus dem Akku statt aus dem Stromnetz zu versorgen
- Waschmaschine, Trockner oder Spülmaschine bevorzugt in Supergrün-Phasen starten

Das lohnt sich laut StromGedacht aus mehreren Gründen:

- **Erneuerbare Energien nutzen:** In Supergrün-Phasen steht besonders viel Strom aus erneuerbaren Quellen wie Wind und Sonne zur Verfügung. Planbaren Verbrauch solltest Du möglichst in diese Zeiten verschieben.
- **Netz entlasten:** Im Netzgebiet von TransnetBW hilft ein geringerer Verbrauch in Orange-Phasen, Netzengpässe zu vermeiden. Im Netzgebiet von EWE NETZ zeigt Orange an, dass regional weniger erneuerbarer Strom verfügbar ist.
- **CO2 und Kosten:** Du kannst dazu beitragen, CO2-intensive Stromerzeugung und die Kosten von Netzengpässen für die Allgemeinheit zu reduzieren.

Eine Orange-Phase bedeutet nicht, dass die Stromversorgung gefährdet ist. Rot steht dagegen für einen vorhergesagten Strommangel: Dann reicht die Kraftwerksleistung nicht aus, um die Nachfrage in der Region zu decken.

Die API ist laut [Nutzungsbedingungen](https://www.stromgedacht.de/api-info/nutzungsbedingungen) kostenlos, aber nur für private, nicht kommerzielle Zwecke und auf sechs Lesezugriffe pro Minute begrenzt. Wenn Du die Daten weitergibst, musst Du als Quelle „StromGedacht“ und den Netzbetreiber nennen.

### Einrichtung

1. Füge den Inhalt von [helpers.yml](helpers.yml) in Deine `configuration.yaml` ein (oder binde die Datei per `homeassistant: packages:` ein). Dieser Helper speichert die PLZ als konfigurierbaren Wert in Home Assistant.
2. Füge den Inhalt von [sensor.yml](sensor.yml) entsprechend in Deine Konfiguration ein.
3. Starte Home Assistant neu.
4. Ändere die PLZ über **Einstellungen → Geräte & Dienste → Helfer → StromGedacht ZIP code** – oder direkt im Dashboard über die Entity `input_text.stromgedacht_zip_code`.

Eine Beispiel-Karte für das Lovelace-Dashboard findest Du in der Datei [simple_lovelace_gauge.yml](simple_lovelace_gauge.yml).

<img src="lovelace_gauge.png" alt="Lovelace Dashboard Karte" width="250">

### Werte des Sensors

Mögliche Werte des Sensors sind:

- `-1`= supergrün
- `1` = grün
- `3` = orange
- `4` = rot


### Genutzte API-Endpunkte

| Endpunkt | Sensor | Grenzen laut API-Dokumentation |
| --- | --- | --- |
| `/v1/now` | `sensor.stromgedacht_status_code` | nur der gegenwärtige Zeitpunkt |
| `/v1/statesRelative` | `sensor.stromgedacht_status_forecast` | maximal 4 Tage zurück und 2 Tage voraus; der Sensor fragt 48 Stunden voraus ab |
| `/v1/forecast` | `sensor.stromgedacht_load_forecast` | historische Daten und maximal 1 Tag voraus |

Außerdem gibt es `/v1/states` für einen frei wählbaren Zeitraum (maximal 4 Tage zurück und 2 Tage voraus). Diesen Endpunkt und die Abfrage vergangener Werte nutzt das Projekt nicht.

### Sprache der Statusmeldung

`sensor.stromgedacht_status_message` zeigt den Status als Text. Die Sprache wählst Du über den Helper `input_select.stromgedacht_language` (`English` oder `Deutsch`, Standard ist `English`). Home Assistant stellt die eingestellte Systemsprache in Templates nicht bereit, deshalb ist die Auswahl ein eigener Helper. Alle Texte stehen gesammelt im Block `texts` in [sensor.yml](sensor.yml); weitere Sprachen lassen sich dort und im Helper ergänzen. Für unbekannte Sprachen oder fehlende Texte wird Englisch verwendet.

### Vorhersage (heute und morgen)

[sensor.yml](sensor.yml) definiert zusätzlich zwei Sensoren (Home Assistant 2024.10 oder neuer):

- `sensor.stromgedacht_status_forecast`: Der Zustand ist der aktuelle Statuscode. Das Attribut `segments` enthält die Statusabschnitte (`from`, `to`, `state`) des aktuellen Tages, ab 18 Uhr auch des Folgetags. Unbekannte Abschnitte (`-99`) werden entfernt. Aktualisiert wird stündlich, beim Start und bei Änderung der PLZ.
- `sensor.stromgedacht_load_forecast`: Der Zustand ist die aktuelle Residuallast in MW. Die Attribute `load`, `renewableEnergy`, `residualLoad` und `superGreenThreshold` enthalten die Werte für heute und morgen (UTC) im 15-Minuten-Raster. Aktualisiert wird täglich ab 18:00 Uhr (Ortszeit) mit einer zufälligen Verzögerung von 10 Sekunden bis 5 Minuten, damit die Anfragen nicht alle zur gleichen Zeit bei der API eingehen. Die API hat die Vorhersage für den Folgetag dann veröffentlicht. Bei einer Änderung der PLZ wird sofort aktualisiert. Die Vorhersage reicht damit bis zum Ende des Folgetags. Für Postleitzahlen im Netzgebiet von EWE NETZ liefert die API derzeit keine Lastprognose; der Sensor ist dann „unbekannt“ und das Diagramm bleibt leer.

[sensor.yml](sensor.yml) enthält dafür die Abschnitte `sensor:`, `rest_command:`, `template:` und `automation:`. Falls es einen dieser Abschnitte in Deiner Konfiguration schon gibt, füge die Einträge dort ein (oder binde die Datei als Package ein).

Karten für das Dashboard:

- [simple_lovelace_forecast.yml](simple_lovelace_forecast.yml): Tabelle der Statusabschnitte, nur mit eingebauten Karten.
- [simple_lovelace_forecast_graph.yml](simple_lovelace_forecast_graph.yml): Diagramm von Residuallast und Supergrün-Schwelle für den aktuellen Tag. Benötigt die [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card) ab Version 4 (Installation z.B. über HACS bzw. den Marketplace von Home Assistant).

<img src="lovelace_status_forecast.png" alt="Status-Tabelle der Vorhersage" width="300">

<img src="lovelace_load_forecast.png" alt="Diagramm der Lastvorhersage" width="400">

Die Attribute der Lastvorhersage sind größer als das Limit der Aufzeichnung (16 kB), weshalb Home Assistant eine Warnung protokolliert. Um das zu vermeiden, kannst Du den Sensor von der Aufzeichnung ausschließen:

```yaml
recorder:
  exclude:
    entities:
      - sensor.stromgedacht_load_forecast
```

Ideen oder Bug Reports kannst Du [hier](issues/) eintragen.

Copyright (c) 2023–2026 by [Jean Pierre Wenzel](https://github.com/jpwenzel/).

Weitere Infos findest Du hier:

- StromGedacht (TransnetBW, EWE NETZ): <https://www.stromgedacht.de/>
- StromGedacht API-Dokumentation: <https://api.stromgedacht.de/>
- Home Assistant Sensor-Konfiguration: <https://www.home-assistant.io/integrations/sensor/>

## StromGedacht API sensor for Home Assistant

[sensor.yml](sensor.yml) brings the [StromGedacht API](https://www.stromgedacht.de/api-docs) into Home Assistant. [StromGedacht](https://www.stromgedacht.de/) is a service by TransnetBW (Baden-Württemberg), which EWE NETZ (parts of Lower Saxony) joined in 2026. You can use the API for ZIP codes in the TransnetBW grid area in Baden-Württemberg and in the EWE NETZ grid area in Lower Saxony. The values apply to the ZIP code you configure:

- **Current status** as a code and as a text in English or German
- **Status forecast** for the current day, and from 18:00 also for the next day
- **Load forecast** with load, renewable generation, residual load and supergreen threshold (TransnetBW grid area only)

### What you can use this for

For example, you can

- pause charging your electric car at your own wallbox during an orange or red phase
- give charging your home battery priority over feeding into the grid when there is already plenty of solar power in the grid
- charge your home battery from the grid during a green or supergreen phase, and then power your home from the battery instead of the grid during an orange phase
- preferably start your washing machine, dryer or dishwasher during supergreen phases

According to StromGedacht, this is worthwhile for several reasons:

- **Use renewable energy:** During supergreen phases, a particularly large amount of power from renewable sources such as wind and sun is available. Move flexible consumption into these times where possible.
- **Relieve the grid:** In the TransnetBW grid area, consuming less during orange phases helps to avoid grid congestion. In the EWE NETZ grid area, orange indicates that less renewable power is available in the region.
- **CO2 and cost:** You can help reduce CO2-intensive power generation and the cost of grid congestion to the general public.

An orange phase does not mean that the power supply is at risk. Red, however, stands for a forecast power shortage: there is not enough power plant capacity to meet the demand in the region.

According to the [terms of use](https://www.stromgedacht.de/api-info/nutzungsbedingungen) (German), the API is free of charge, but only for private, non-commercial purposes, and limited to six read requests per minute. If you pass on the data, you must name "StromGedacht" and the grid operator as the source.

Available states are:

- `-1` = supergreen
- `1` = green
- `3` = amber/orange
- `4` = red

### Setup

1. Add the contents of [helpers.yml](helpers.yml) to your `configuration.yaml` (or include the file via `homeassistant: packages:`). This helper stores the ZIP code as a configurable value in Home Assistant.
2. Add the contents of [sensor.yml](sensor.yml) to your configuration accordingly.
3. Restart Home Assistant.
4. Change the ZIP code via **Settings → Devices & Services → Helpers → StromGedacht ZIP code** — or directly on the dashboard via the entity `input_text.stromgedacht_zip_code`.

You can find a simple gauge to be used with the Lovelace dashboard in [simple_lovelace_gauge.yml](simple_lovelace_gauge.yml).

<img src="lovelace_gauge.png" alt="Lovelace Dashboard card" width="250">

### API endpoints used

| Endpoint | Sensor | Limits according to the API documentation |
| --- | --- | --- |
| `/v1/now` | `sensor.stromgedacht_status_code` | the present moment only |
| `/v1/statesRelative` | `sensor.stromgedacht_status_forecast` | at most 4 days back and 2 days ahead; the sensor requests 48 hours ahead |
| `/v1/forecast` | `sensor.stromgedacht_load_forecast` | historical data and at most 1 day ahead |

There is also `/v1/states` for a freely chosen period (at most 4 days back and 2 days ahead). This project uses neither that endpoint nor queries for past values.

### Status message language

`sensor.stromgedacht_status_message` shows the status as text. Choose its language with the helper `input_select.stromgedacht_language` (`English` or `Deutsch`, default `English`). Home Assistant does not expose its configured system language to templates, so the choice is a helper of its own. All texts are kept together in the `texts` block in [sensor.yml](sensor.yml); add further languages there and in the helper. Unknown languages and missing texts fall back to English.

### Forecast (today and tomorrow)

[sensor.yml](sensor.yml) defines two additional sensors (Home Assistant 2024.10 or newer):

- `sensor.stromgedacht_status_forecast`: The state is the current status code. The attribute `segments` lists the status segments (`from`, `to`, `state`) for the current day, and from 18:00 also for the next day. Unknown segments (`-99`) are removed. It updates hourly, on startup, and when the ZIP code changes.
- `sensor.stromgedacht_load_forecast`: The state is the current residual load in MW. The attributes `load`, `renewableEnergy`, `residualLoad` and `superGreenThreshold` hold the values for today and tomorrow (UTC) in 15-minute steps. It updates daily at 18:00 local time plus a random delay of 10 seconds to 5 minutes, so that requests from many installations are spread out, after the API has published the next day's forecast. A ZIP code change updates it immediately. This way the forecast reaches until the end of the next day. For ZIP codes in the EWE NETZ grid area, the API currently provides no load forecast; the sensor is then unknown and the graph stays empty.

For this, [sensor.yml](sensor.yml) contains the sections `sensor:`, `rest_command:`, `template:` and `automation:`. If your configuration already has one of these sections, add the entries there (or include the file as a package).

Dashboard cards:

- [simple_lovelace_forecast.yml](simple_lovelace_forecast.yml): table of status segments, using built-in cards only.
- [simple_lovelace_forecast_graph.yml](simple_lovelace_forecast_graph.yml): graph of residual load and supergreen threshold for the current day. Requires [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card) version 4 or newer (installable e.g. through HACS or the Home Assistant Marketplace).

<img src="lovelace_status_forecast.png" alt="Status table of the forecast" width="300">

<img src="lovelace_load_forecast.png" alt="Graph of the load forecast" width="400">

The load forecast attributes exceed the recorder size limit (16 kB), so Home Assistant logs a warning. To avoid it, you can exclude the sensor from recording:

```yaml
recorder:
  exclude:
    entities:
      - sensor.stromgedacht_load_forecast
```

Ideas or bugs can be reported [here](issues/).

Copyright (c) 2023–2026 by [Jean Pierre Wenzel](https://github.com/jpwenzel/).

More info:

- StromGedacht (TransnetBW, EWE NETZ): <https://www.stromgedacht.de/>
- StromGedacht API documentation: <https://api.stromgedacht.de/>
- Home Assistant sensor configuration: <https://www.home-assistant.io/integrations/sensor/>
