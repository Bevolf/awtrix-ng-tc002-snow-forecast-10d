# AWTRIX NG TC002 Snow Forecast (10 Days)

Ein Home-Assistant-Blueprint, der eine **10-Tage-Schneevorhersage** der Integration [open_meteo_snow](https://github.com/tzwickl/open_meteo_snow) als Balken- oder Liniendiagramm auf einem oder mehreren **Ulanzi TC002** Displays mit **AWTRIX NG** anzeigt.

Sobald der verknüpfte Toggle-Helper ausgeschaltet wird, wird die App automatisch wieder vom Display entfernt.

## Features

- **10-Tage-Forecast aus `open_meteo_snow`**: Liest das `forecast`-Mapping (`Datum → cm`) direkt aus dem Sensor-Attribut und sortiert es automatisch chronologisch (`dictsort`).
- **Automatischer Trocken-Text**: Wenn für alle 10 Tage `0` cm Schnee gemeldet sind, wird statt eines leeren Charts ein eigener Text (z. B. `No snow 10d`) angezeigt.
- **Zwei Layout-Modi**: Zweizeilig (Text oben, Graph unten) oder einzeilig über die volle Höhe (`16 px`).
- **Individuelle Darstellung**: Balken- oder Liniendiagramm, Autoscale, Farben, Rainbow-Modus, Farbverlauf oder AWTRIX-NG-Hintergrundeffekte.
- **Multi-Display-Support**: Unterstützt mehrere TC002 über Home Assistant Discovery (automatisches Auslesen des `MQTT prefix`-Sensors) sowie optionale manuelle MQTT-Präfixe.

## Voraussetzungen

- **Home Assistant**: Version `2025.2.0` oder neuer
- **AWTRIX NG** auf einem oder mehreren **Ulanzi TC002** (mit aktiviertem HA MQTT Discovery oder bekanntem MQTT-Präfix)
- Integration **[tzwickl/open_meteo_snow](https://github.com/tzwickl/open_meteo_snow)** (mit konfigurierten 10 Vorhersage-Tagen, sodass der Sensor *Expected Snowfall Today* das `forecast`-Attribut liefert)
- Ein **`input_boolean`**-Helfer zum Ein- und Ausschalten der App

## Installation

1. Öffne in Home Assistant **Einstellungen → Automatisierungen & Szenen → Blaupausen**.
2. Klicke auf **Blaupause importieren** und füge die GitHub-URL der YAML-Datei ein:
   ```text
   [https://github.com/Bevolf/](https://github.com/Bevolf/)<DEIN_REPO>/blob/main/<PFAD_ZUR_YAML>/awtrix_ng_tc002_snow_forecast_10d.yaml
