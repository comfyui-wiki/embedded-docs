# Bild/Maske invertieren

Der `ImageInvert`-Node invertiert die Farben eines Bildes oder die Werte einer Maske und wandelt jeden Pixel in seinen Komplementärwert um. Bei einem Bild wird jede Farbe durch ihre Komplementärfarbe auf dem Farbkreis ersetzt, was nützlich ist, um Negativbilder oder visuelle Effekte zu erzeugen. Bei einer Maske wird jeder Wert durch seinen Kehrwert (1 minus dem Wert) ersetzt; bei einer Maske als Eingabe wird wieder eine Maske ausgegeben.

## Eingaben

| Parameter | Beschreibung | Datentyp |
| --- | --- | --- |
| `image` | Das zu invertierende Eingabebild oder die Eingabemaske. Wenn ein Bild mit Alpha-Kanal verbunden wird, bleibt der Alpha-Kanal unverändert. | `IMAGE oder MASK` |

## Ausgaben

| Parameter | Beschreibung | Datentyp |
| --- | --- | --- |
| `inverted` | Das invertierte Bild oder die invertierte Maske. | `IMAGE oder MASK` |

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageInvert/de.md)
