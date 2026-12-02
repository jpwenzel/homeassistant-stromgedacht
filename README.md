_(Find the [English project description](#stromgedacht-api-sensor-for-home-assistant) below)_

## StromGedacht API-Sensor für Home Assistant

In der Datei [sensor.yml](sensor.yml) wird ein Sensor definiert, der die Status-Daten von der StromGedacht API (Netzauslastung bei TransnetBW) abfragt.

Diese Information kannst Du nutzen, um z.B. temporär das Laden Deines Elektroautos an der Wallbox während einer Hochlastphase zu pausieren. Damit ermöglichst Du dem Netzbetreiber einen einfacherern Lastausgleich. Beim Wert "supergrün" wird ein hoher Anteil der Stromerzeugung durch CO2-neutrale Energiequellen wie Wind und Sonne gedeckt, daher ist es sinnvoll, planbaren Verbrauch in diese Zeiten zu verschieben.

Mögliche Werte des Sensors sind:

- `-1`= supergrün
- `1` = grün
- `3` = orange
- `4` = rot

### Einrichtung

1. Füge den Inhalt von [helpers.yml](helpers.yml) in Deine `configuration.yaml` ein (oder binde die Datei per `homeassistant: packages:` ein). Dieser Helper speichert die PLZ als konfigurierbaren Wert in Home Assistant.
2. Füge den Inhalt von [sensor.yml](sensor.yml) entsprechend in Deine Konfiguration ein.
3. Starte Home Assistant neu.
4. Ändere die PLZ über **Einstellungen → Geräte & Dienste → Helfer → StromGedacht ZIP code** – oder direkt im Dashboard über die Entity `input_text.stromgedacht_zip_code`.

Eine Beispiel-Karte für das Lovelace-Dashboard findest Du in der Datei [simple_lovelace_gauge.yml](simple_lovelace_gauge.yml).

![Lovelace Dashboard Karte](lovelace_gauge.png)

### Sprache der Statusmeldung

`sensor.stromgedacht_status_message` zeigt den Status als Text. Die Sprache wählst Du über den Helper `input_select.stromgedacht_language` (`English` oder `Deutsch`, Standard ist `English`). Home Assistant stellt die eingestellte Systemsprache in Templates nicht bereit, deshalb ist die Auswahl ein eigener Helper. Alle Texte stehen gesammelt im Block `texts` in [sensor.yml](sensor.yml); weitere Sprachen lassen sich dort und im Helper ergänzen. Für unbekannte Sprachen oder fehlende Texte wird Englisch verwendet.

### Vorhersage (48 Stunden)

[sensor.yml](sensor.yml) definiert zusätzlich zwei Sensoren (Home Assistant 2024.10 oder neuer):

- `sensor.stromgedacht_status_forecast`: Der Zustand ist der aktuelle Statuscode. Das Attribut `segments` enthält die Statusabschnitte (`from`, `to`, `state`) der nächsten 48 Stunden. Unbekannte Abschnitte (`-99`) werden entfernt. Aktualisiert wird stündlich, beim Start und bei Änderung der PLZ.
- `sensor.stromgedacht_load_forecast`: Der Zustand ist die aktuelle Residuallast in MW. Die Attribute `load`, `renewableEnergy`, `residualLoad` und `superGreenThreshold` enthalten die Werte für heute und morgen (UTC) im 15-Minuten-Raster. Aktualisiert wird täglich ab 18:00 Uhr (Ortszeit) mit einer zufälligen Verzögerung von 10 Sekunden bis 5 Minuten, damit die Anfragen nicht alle zur gleichen Zeit bei der API eingehen. Die API hat die Vorhersage für den Folgetag dann veröffentlicht. Bei einer Änderung der PLZ wird sofort aktualisiert. Die Vorhersage reicht damit bis zum Ende des Folgetags.

[sensor.yml](sensor.yml) enthält dafür die Abschnitte `sensor:`, `rest_command:`, `template:` und `automation:`. Falls es einen dieser Abschnitte in Deiner Konfiguration schon gibt, füge die Einträge dort ein (oder binde die Datei als Package ein).

Karten für das Dashboard:

- [simple_lovelace_forecast.yml](simple_lovelace_forecast.yml): Tabelle der Statusabschnitte, nur mit eingebauten Karten.
- [simple_lovelace_forecast_graph.yml](simple_lovelace_forecast_graph.yml): Diagramm von Residuallast und Supergrün-Schwelle für den aktuellen Tag. Benötigt [apexcharts-card](https://github.com/RomRider/apexcharts-card) (Installation z.B. über HACS).

![Status-Tabelle der Vorhersage](lovelace_status_forecast.png)

![Diagramm der Lastvorhersage](lovelace_load_forecast.png)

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

- StromGedacht (TransnetBW): <https://www.stromgedacht.de/>
- StromGedacht API-Dokumentation: <https://api.stromgedacht.de/>
- Home Assistant Sensor-Konfiguration: <https://www.home-assistant.io/integrations/sensor/>

## StromGedacht API sensor for Home Assistant

Use the sensor defined in [sensor.yml](sensor.yml) to provide information about TransNet electrical grid load.

Based on this load, you can decide to temporarily turn of energy consuming devices, e.g., your EV car charger, to allow for easier grid balancing for the provider. The value "supergreen" indicates an increased share of CO2-neutral sources in power production, e.g., by solar panels and wind turbines, and power consumption should probably be expedited/postponed to this time frame.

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

![Lovelace Dashboard card](lovelace_gauge.png)

### Status message language

`sensor.stromgedacht_status_message` shows the status as text. Choose its language with the helper `input_select.stromgedacht_language` (`English` or `Deutsch`, default `English`). Home Assistant does not expose its configured system language to templates, so the choice is a helper of its own. All texts are kept together in the `texts` block in [sensor.yml](sensor.yml); add further languages there and in the helper. Unknown languages and missing texts fall back to English.

### Forecast (48 hours)

[sensor.yml](sensor.yml) defines two additional sensors (Home Assistant 2024.10 or newer):

- `sensor.stromgedacht_status_forecast`: The state is the current status code. The attribute `segments` lists the status segments (`from`, `to`, `state`) for the next 48 hours. Unknown segments (`-99`) are removed. It updates hourly, on startup, and when the ZIP code changes.
- `sensor.stromgedacht_load_forecast`: The state is the current residual load in MW. The attributes `load`, `renewableEnergy`, `residualLoad` and `superGreenThreshold` hold the values for today and tomorrow (UTC) in 15-minute steps. It updates daily at 18:00 local time plus a random delay of 10 seconds to 5 minutes, so that requests from many installations are spread out, after the API has published the next day's forecast. A ZIP code change updates it immediately. This way the forecast reaches until the end of the next day.

For this, [sensor.yml](sensor.yml) contains the sections `sensor:`, `rest_command:`, `template:` and `automation:`. If your configuration already has one of these sections, add the entries there (or include the file as a package).

Dashboard cards:

- [simple_lovelace_forecast.yml](simple_lovelace_forecast.yml): table of status segments, using built-in cards only.
- [simple_lovelace_forecast_graph.yml](simple_lovelace_forecast_graph.yml): graph of residual load and supergreen threshold for the current day. Requires [apexcharts-card](https://github.com/RomRider/apexcharts-card) (installable e.g. through HACS).

![Status table of the forecast](lovelace_status_forecast.png)

![Graph of the load forecast](lovelace_load_forecast.png)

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

- StromGedacht (TransnetBW): <https://www.stromgedacht.de/>
- StromGedacht API documentation: <https://api.stromgedacht.de/>
- Home Assistant sensor configuration: <https://www.home-assistant.io/integrations/sensor/>
