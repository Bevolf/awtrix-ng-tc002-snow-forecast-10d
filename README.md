# AWTRIX NG TC002 Snow Forecast (10 Days)

![Vorschau](preview.png)

Ein Home-Assistant-Blueprint, der eine **10-Tage-Schneevorhersage** der Integration [open_meteo_snow](https://github.com/tzwickl/open_meteo_snow) als Balken- oder Liniendiagramm auf einem oder mehreren **Ulanzi TC002** Displays mit **AWTRIX NG** anzeigt.

Sobald der verknüpfte Toggle-Helper ausgeschaltet wird, wird die App automatisch wieder vom Display entfernt.

## Features

- **10-Tage-Forecast aus `open_meteo_snow`**: Liest das `forecast`-Mapping (`Datum → cm`) direkt aus dem Sensor-Attribut und sortiert es automatisch chronologisch. **Vergangene Tage werden ignoriert**, es werden immer heute und die folgenden Tage angezeigt (max. 10 Werte). Listen-Attribute (z. B. mit `datetime` und `snowfall`) werden ebenfalls unterstützt.
- **Fallback auf Today/Tomorrow-Sensor**: Fehlt das Forecast-Attribut, können stattdessen die Sensoren für heute und morgen verwendet werden.
- **Schutz vor falschen Anzeigen**: Ist der Sensor `unavailable` oder `unknown` (z. B. nach einem Neustart), wird nichts gesendet. Es erscheint also kein falsches „No snow“.
- **Automatischer Trocken-Text**: Wenn für alle 10 Tage kein Schnee gemeldet ist, wird statt eines leeren Charts ein eigener Text (Standard: `No snow`) angezeigt.
- **Zwei Layout-Modi**: Zweizeilig (Text oben, Graph unten) oder **eine große Zeile über die volle Höhe (16 px)**. Die große Zeile richtet sich nach der Uhr-Einstellung *Display → Text → „Enlarge apps“* (siehe [Anzeigemodi](#anzeigemodi)).
- **Autoscale oder fester Maximalwert**: Der Graph skaliert automatisch auf den höchsten Wert oder auf ein festes Maximum in cm, das du selbst festlegst.
- **Icon-Fallback**: Besitzt die Uhr ein eingestelltes Icon nicht, wird das Layout automatisch ohne Icons neu gesendet, statt gar nichts anzuzeigen.
- **Individuelle Darstellung**: Balken- oder Liniendiagramm, Farben, Rainbow-Modus, Farbverlauf, Zeilenhintergründe oder AWTRIX-NG-Hintergrundeffekte, optionale 8×8-Icons in beiden Zeilen.
- **Zur App wechseln**: Beim Einschalten des Toggles springt die Uhr zur App, bei Änderungen der Vorhersage auf Wunsch ebenfalls.
- **Multi-Display-Support**: Unterstützt mehrere TC002 über Home Assistant Discovery (automatisches Auslesen des `MQTT prefix`-Sensors) sowie optionale manuelle MQTT-Präfixe.

## Voraussetzungen

- **Home Assistant**: Version `2025.2.0` oder neuer
- **AWTRIX NG** auf einem oder mehreren **Ulanzi TC002** (mit aktiviertem HA MQTT Discovery oder bekanntem MQTT-Präfix)
- Integration **[tzwickl/open_meteo_snow](https://github.com/tzwickl/open_meteo_snow)** (mit konfigurierten 10 Vorhersage-Tagen, sodass der Sensor *Expected Snowfall Today* das `forecast`-Attribut liefert)
- Ein **`input_boolean`**-Helfer zum Ein- und Ausschalten der App

## Installation

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FBevolf%2Fawtrix-ng-tc002-snow-forecast-10d%2Fblob%2Fmain%2Fawtrix_ng_tc002_snow_forecast_10d.yaml)

Alternativ manuell:

1. Öffne in Home Assistant **Einstellungen → Automatisierungen & Szenen → Blaupausen**.
2. Klicke auf **Blaupause importieren** und füge die GitHub-URL der YAML-Datei ein:

   ```text
   https://github.com/Bevolf/awtrix-ng-tc002-snow-forecast-10d/blob/main/awtrix_ng_tc002_snow_forecast_10d.yaml
   ```

3. Erstelle aus der Blaupause eine neue Automatisierung und wähle Display, Toggle-Helper und Schnee-Sensor aus.
4. Schalte den Toggle-Helper ein. Die App erscheint auf der Uhr.

## Konfiguration

### Allgemein

| Einstellung | Beschreibung |
| --- | --- |
| **AWTRIX Displays** | Ein oder mehrere TC002 (Discovery muss aktiv sein, der MQTT-Präfix wird aus dem Sensor `MQTT prefix` gelesen). |
| **Extra MQTT prefixes** | Optional. Präfixe von Displays, die nicht in Home Assistant vorhanden sind. |
| **Toggle Helper** | `input_boolean`, der die App ein- und ausschaltet. |
| **Snow Today Sensor** | Sensor *Expected Snowfall Today* mit dem `forecast`-Attribut (Datum → cm). |
| **Snow Forecast Attribute Name** | Name des Attributs mit der Vorhersage (Standard: `forecast`). |
| **Snow Tomorrow Sensor** | Optionaler Fallback, nur genutzt, wenn das Forecast-Attribut fehlt. |
| **Weather Sensor** | Optional. Der Zustand dient als Icon-Name, wenn *Icon Name* leer ist. |
| **Chart Value Multiplier** | Faktor auf die cm-Werte vor dem Runden (Standard `10` = 0,1 cm Genauigkeit). Tage unter einem halben Schritt zählen als trocken. |
| **Icon Name** | AWTRIX-Icon (Name, ID oder PNG/JPEG-URL), Standard `snow`. Leer lassen, um den Zustand des Weather Sensors zu verwenden. |
| **Icon Width / Height** | Optionaler Platz für das Hauptsymbol (Standard 16 × 16). |

### Top line (Text)

| Einstellung | Beschreibung |
| --- | --- |
| **Top Line Text** | Text über dem Graph, z. B. `Snow 10d`. **Leer lassen**, um den Graph auf einer großen Zeile (16 px) zu zeigen. |
| **Top Line Icon** | Optionales 8×8-Icon vor dem Text (in der großen Zeile vor dem Graph). |
| **Top Line Font / Color** | Schriftart und Farbe der oberen Zeile. |
| **Top Line Background Color** | Schwarz bedeutet kein eigener Zeilenhintergrund. In der großen Zeile füllt er die ganze App. |
| **Top Line Rainbow Colors** | Regenbogen-Farben, überschreibt die Textfarbe. |

### Bottom line (10-Tage-Graph)

| Einstellung | Beschreibung |
| --- | --- |
| **Bottom Line Icon** | Optionales 8×8-Icon vor dem Graph (nicht in der großen Zeile). |
| **Graph Type** | Balken- oder Liniendiagramm. |
| **Graph Color** | Farbe von Graph und Custom Text. |
| **Autoscale** | An: Der Graph skaliert auf den höchsten Wert. Aus: feste Skala von 0 bis zum Maximum. |
| **Fixed Chart Maximum (cm)** | Schneemenge pro Tag, die den Graph komplett füllt. Nur aktiv, wenn Autoscale aus ist. |
| **Custom Text** | Wird statt des Graphen angezeigt, wenn kein Schnee erwartet wird (Standard `No snow`). |
| **Bottom Line Font** | Schriftart des Custom Texts (und der ganzen Zeile in der großen Zeile). |
| **Bottom Line Background Color** | Eigener Hintergrund der unteren Zeile, schwarz bedeutet keiner. |
| **Bottom Line Rainbow Colors** | Regenbogen-Farben für Graph und Custom Text. |

### Layout options

| Einstellung | Beschreibung |
| --- | --- |
| **Display Mode** | `Two lines` oder `One large line`. Bei leerem Top Line Text ist es immer eine große Zeile. |
| **Text Alignment / Text Case** | Ausrichtung und Groß-/Kleinschreibung. |
| **Background Color** | Hintergrundfarbe, wird bei Farbverlauf oder Effekt ignoriert. |
| **Background Gradient** | Vertikaler Farbverlauf zwischen *Gradient Top Color* und *Gradient Bottom Color*. |
| **Effect** | Optionaler AWTRIX-Hintergrundeffekt, ersetzt die Hintergrundfarbe. |

### Advanced options

| Einstellung | Beschreibung |
| --- | --- |
| **Repeat** | Wie oft eine scrollende Zeile durchläuft, bevor die App endet (`0` = aus). |
| **Duration** | Anzeigedauer in Sekunden (`0` = globale App-Zeit). |
| **Lifetime / On lifetime expiry** | Lebensdauer der App und was danach passiert (entfernen oder als veraltet markieren). |
| **Switch to app on value change** | Wechselt bei geänderter Vorhersage sofort zur App. Beim Einschalten des Toggles passiert das immer. |
| **Scroll the text? / Scroll Speed** | Text, der nicht passt, scrollen lassen, und die Geschwindigkeit in Prozent. |

## Anzeigemodi

**Two lines**: Links das Icon (16 × 16), rechts oben der Top Line Text und darunter der 10-Tage-Graph.

```text
+----------------+-+-----------------------------------+
|                | |  Top line: Top Line Text          |
|  Weather icon  | +-----------------------------------+
|    16 x 16     | |  Bottom line: snow graph (10 d)   |
+----------------+-+-----------------------------------+
```

**One large line** (Top Line Text leer oder Display Mode `One large line`): Icon und Graph nutzen die volle Höhe. Das Verhalten richtet sich nach der Uhr-Einstellung **Display → Text → „Enlarge apps“**, die vor jedem Senden aus der Uhr gelesen wird:

- **Enlarge apps an** (oder nicht lesbar): Die App wird als normale Push-App gesendet und von der Uhr in doppelter Größe gezeichnet. *Icon Width/Height* werden nicht verwendet. Bei ausgeschaltetem Autoscale werden die Werte passend auf die Höhe skaliert.
- **Enlarge apps aus**: Icon und Graph behalten ihre normale Größe und nutzen die volle Höhe von 16 px.

## So funktioniert es

- Die App heißt `snow_forecast_10d` und wird per MQTT an `<prefix>/cmd/apps/pushed/snow_forecast_10d` gesendet.
- Ausgelöst wird beim Ein-/Ausschalten des Toggle-Helpers und bei jeder Änderung des Schnee-Sensors (auch des Attributs `forecast`, mit 2 Sekunden Verzögerung).
- Beim Ausschalten wird die App mit einer leeren Nachricht wieder von der Uhr gelöscht.
- Lehnt die Uhr das Layout wegen eines unbekannten Icons ab, sendet der Blueprint es automatisch ohne Icons neu.
- Push-Apps liegen nur im Arbeitsspeicher der Uhr. Nach einem Neustart der Uhr erscheint die App erst wieder, wenn der Toggle aus- und wieder eingeschaltet wird oder sich der Sensor ändert.

## Fehlerbehebung

- **Änderungen am Blueprint wirken nicht**: Nach dem Ersetzen oder Aktualisieren der YAML-Datei in den Entwicklerwerkzeugen unter **YAML → Automatisierungen neu laden** ausführen (oder Home Assistant neu starten). Danach den Toggle-Helper einmal aus- und wieder einschalten.
- **Top Line Text lässt sich nicht leeren**: Ein geleertes Feld kann auf den Standardwert zurückfallen. Stelle dann **Display Mode** auf `One large line`, der Top Line Text wird dann ignoriert.
- **Es erscheint nichts auf der Uhr**: Prüfe, ob das Icon auf der Uhr existiert (der Blueprint sendet sonst ohne Icon neu), ob der Toggle an ist und ob der Sensor nicht `unavailable` oder `unknown` ist. Die Ablaufverfolgung der Automation zeigt die Werte von `snow_10d` und `targets`.
- **Graph immer voll**: Bei ausgeschaltetem Autoscale das *Fixed Chart Maximum (cm)* höher setzen oder Autoscale einschalten.

## Credits

Dieser Blueprint basiert auf dem Blueprint *AWTRIX NG TC002 Rain Forecast* von Smart Home Junkie.
