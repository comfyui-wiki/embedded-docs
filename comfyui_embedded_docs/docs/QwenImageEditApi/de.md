# Qwen Image 3 bearbeiten

Dieser Node verwendet die Modelle Qwen-Image 3.5 und 3.0, um Referenzbilder anhand eines Text-Prompts zu bearbeiten oder zu kombinieren. Die 3.0-Modelle akzeptieren bis zu 3 Referenzbilder, während `qwen-image-3.5` bis zu 10 akzeptiert und einen `mode` für die Bearbeitung hinzufügt. Sie wählen ein Modell aus, geben den Prompt und die Referenzbilder an, und der Node gibt ein oder mehrere generierte Bilder zurück.

## Eingaben

### Gemeinsame Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `model` | Zu verwendendes Modell. Diese Auswahl umfasst auch den Text-Prompt, die Referenzbildeingaben und modellspezifische Optionen wie einen optionalen negativen Prompt. | DYNAMIC_COMBO | Ja | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `size` | Ausgabeauflösung. „match input“ verwendet die Größe des ersten Referenzbilds wieder, „auto“ lässt das Modell eine Größe mit demselben Seitenverhältnis wählen, „custom“ legt eine explizite Breite und Höhe fest. | DYNAMIC_COMBO | Ja | "match input"<br>"auto"<br>"custom" |
| `n` | Anzahl der zu generierenden Bilder, als Batch zurückgegeben. (Standard: 1) | INT | Nein | 1 bis 6 |
| `seed` | Seed für die Generierung. (Standard: 42) | INT | Nein | 0 bis 2147483647 |
| `prompt_extend` | Ob der Prompt mit KI-Unterstützung erweitert werden soll. (Standard: True) | BOOLEAN | Nein | True<br>False |
| `watermark` | Ob dem Ergebnis ein KI-generiertes Wasserzeichen hinzugefügt werden soll. (Standard: False) | BOOLEAN | Nein | True<br>False |

### qwen-image-3.5 Eingaben

Wird angezeigt, wenn das Modell `qwen-image-3.5` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `images` | Erweiterbarer Slot: Verbinden Sie 1 bis 10 Referenzbilder (`image_1` bis `image_10`). Verweisen Sie im Prompt darauf als @Image1, @Image2 usw., nummeriert in Eingabereihenfolge; eine gebatchte Eingabe zählt einmal pro Bild. | IMAGE | Ja | 1 bis 10 |
| `prompt` | Bearbeitungsanweisungen. Unterstützt Englisch und Chinesisch sowie Referenzen im @Image1-Stil auf die Eingabebilder. (Standard: "") | STRING | Ja | - |
| `mode` | Bearbeitungsmodus (Standard: "standard"). `"standard"` führt eine normale Bearbeitung durch. `"consistent"` versucht, alles außerhalb der angeforderten Bearbeitung unverändert zu lassen, und kann den Hintergrund nicht entfernen; bei mehreren Bildern entscheidet der Prompt, welches bearbeitet wird, und wenn `prompt_extend` deaktiviert ist, ist es immer das erste Bild. `"transparent"` gibt ein Bild mit Alpha-Kanal zurück. | COMBO | Ja | `"standard"`<br>`"consistent"`<br>`"transparent"` |

### qwen-image-3.0-pro und qwen-image-3.0 Eingaben

Beide Modelle verwenden dieselben Unterparameter.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Bearbeitungsanweisungen. Unterstützt Englisch und Chinesisch sowie Referenzen im @Image1-Stil auf die Eingabebilder. (Standard: "") | STRING | Ja | - |
| `negative_prompt` | Negativer Prompt, der beschreibt, was vermieden werden soll. (Standard: "") | STRING | Nein | - |

### Referenzeingaben (qwen-image-3.0-pro und qwen-image-3.0)

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `images` | Erweiterbarer Slot: Verbinden Sie 1 bis 3 Referenzbilder (`image_1`, `image_2`, `image_3`). Verweisen Sie im Prompt darauf als @Image1, @Image2, @Image3, nummeriert in Eingabereihenfolge; eine gebatchte Eingabe zählt einmal pro Bild. | IMAGE | Ja | 1 bis 3 |

### Benutzerdefinierte Größeneingaben

Wird angezeigt, wenn `size` auf "custom" gesetzt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `width` | Ausgabebreite. Die gesamte Pixeloberfläche muss zwischen 512x512 und 2448x2448 liegen; jedes Seitenverhältnis innerhalb dieser Fläche ist zulässig. (Standard: 1024) | INT | Ja (wenn `size` „custom“ ist) | 256 bis 2560, Schritt 16 |
| `height` | Ausgabehöhe. Die gesamte Pixeloberfläche muss zwischen 512x512 und 2448x2448 liegen; jedes Seitenverhältnis innerhalb dieser Fläche ist zulässig. (Standard: 1024) | INT | Ja (wenn `size` „custom“ ist) | 256 bis 2560, Schritt 16 |

### Einschränkungen

- Der Text-Prompt ist erforderlich und muss mindestens ein Zeichen enthalten.
- Die maximale Anzahl an Referenzbildern hängt vom Modell ab: 3 für `qwen-image-3.0-pro` und `qwen-image-3.0`, 10 für `qwen-image-3.5`. Bei mehr Bildern wird ein Fehler ausgelöst (eine gebatchte Eingabe zählt einmal pro Bild).
- Wenn `size` auf "custom" gesetzt ist, müssen explizite Breiten- und Höhenwerte angegeben werden, und sie werden validiert: Die gesamte Pixeloberfläche muss zwischen 262.144 (512x512) und 5.992.704 (2448x2448) Pixeln liegen, und das Seitenverhältnis muss zwischen 1:8 und 8:1 liegen.
- Wenn `size` auf "match input" gesetzt ist, ist mindestens ein Referenzbild erforderlich, da die Abmessungen des ersten Referenzbilds verwendet werden; die Abmessungen werden skaliert, um in den unterstützten Flächen- und Seitenverhältnisbereich zu passen.
- Wenn `size` auf "auto" gesetzt ist, wählt das Modell die Ausgabegröße (1,9–4,2 Megapixel) unter Beibehaltung des Eingabeseitenverhältnisses.
- Prompt-Referenzen verwenden @Image1, @Image2 usw., nummeriert in Eingabereihenfolge; eine Referenz auf einen Index, der höher als die Anzahl der verbundenen Bilder ist, löst einen Fehler aus. Tags werden nur an Wortgrenzen erkannt, daher bleiben Adressen wie user@image1.com unverändert.
- Bei `qwen-image-3.5` wird jedes Referenzbild als Datei mit beibehaltenem Alpha-Kanal hochgeladen: Das Bild wird auf 2448x2448 Pixel als PNG herunterskaliert, dann auf 2048x2048 Pixel als PNG und dann auf 2048x2048 Pixel als WebP, wobei die erste Form verwendet wird, die innerhalb des 10-MB-Limits der API liegt. Die 3.0-Modelle senden jedes Bild als Inline-Data-URI, herunterskaliert auf höchstens 2048x2048 Pixel und als JPEG neu codiert, wenn das PNG das Größenlimit der API überschreitet.
- Bei `qwen-image-3.5` wählt `mode` das Bearbeitungsverhalten: "standard" führt eine normale Bearbeitung durch; "consistent" versucht, alles außerhalb der angeforderten Bearbeitung unverändert zu lassen, und kann den Hintergrund nicht entfernen (Referenzbilder mit Alpha-Kanal werden zuerst auf einen weißen Hintergrund reduziert, und bei mehreren Bildern entscheidet der Prompt, welches bearbeitet wird, oder das erste Bild, wenn `prompt_extend` deaktiviert ist); "transparent" gibt ein Bild mit Alpha-Kanal zurück und sendet den Prompt mit einer nachgestellten Anweisung, die einen transparenten Hintergrund anfordert.

## Ausgaben

| Ausgabenname | Beschreibung | Datentyp |
|-------------|-------------|-----------|
| `IMAGE` | Das generierte Bild oder die generierten Bilder, als Batch zurückgegeben. Es werden bis zu `n` Bilder zurückgegeben. | IMAGE |

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageEditApi/de.md)

---
**Source fingerprint (SHA-256):** `070635495e3545d339a1cbd0b2e6f0c4ef4af22d26175778ae9e120fb30f549d`
