# Qwen Image 3 Text zu Bild

Qwen Image 3 Text to Image generiert ein oder mehrere Bilder aus einem Text-Prompt mit den Modellen Qwen-Image 3.5 und 3.0. Sie wählen ein Modell aus und geben einen Prompt an; der Node gibt die generierten Bilder als Batch zurück.

## Eingaben

### Gemeinsame Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `model` | Zu verwendendes Modell (Standard: "qwen-image-3.0-pro"). Dieser zusammengesetzte Selektor stellt außerdem den modellspezifischen Prompt, die Breite und die Höhe bereit; `qwen-image-3.5` fügt eine Hintergrundoption hinzu und hat keinen Negativ-Prompt. | DYNAMIC_COMBO | Ja | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `n` | Anzahl der zu generierenden Bilder, die als Batch zurückgegeben werden (Standard: 1). | INT | Nein | 1 bis 6 |
| `seed` | Seed für die Generierung (Standard: 42). Kann so eingestellt werden, dass er nach jeder Generierung automatisch aktualisiert wird. | INT | Nein | 0 bis 2147483647 |
| `prompt_extend` | Gibt an, ob der Prompt mit KI-Unterstützung verbessert werden soll (Standard: true). Erweiterte Option. | BOOLEAN | Nein | true<br>false |
| `watermark` | Gibt an, ob dem Ergebnis ein KI-generiertes Wasserzeichen hinzugefügt werden soll (Standard: false). Erweiterte Option. | BOOLEAN | Nein | true<br>false |

### qwen-image-3.5 Eingaben

Wird angezeigt, wenn das Modell `qwen-image-3.5` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt, der das Bild beschreibt. Unterstützt Englisch und Chinesisch. Muss mindestens 1 Zeichen enthalten. | STRING | Ja | Freitext |
| `background` | Hintergrundbehandlung (Standard: "auto"). `"transparent"` liefert ein Bild mit Alpha-Kanal und funktioniert am besten, wenn der Prompt ein isoliertes Motiv beschreibt; `"auto"` folgt dem Prompt. | COMBO | Ja | `"auto"`<br>`"transparent"` |
| `width` | Die gesamte Pixelfläche muss zwischen 512x512 und 2560x2560 liegen; jedes Seitenverhältnis innerhalb dieser Fläche ist möglich. (Standard: 1024) | INT | Nein | 256 bis 2560 (Schritt 16) |
| `height` | Die gesamte Pixelfläche muss zwischen 512x512 und 2560x2560 liegen; jedes Seitenverhältnis innerhalb dieser Fläche ist möglich. (Standard: 1024) | INT | Nein | 256 bis 2560 (Schritt 16) |

### qwen-image-3.0-pro und qwen-image-3.0 Eingaben

Gemeinsam genutzt von qwen-image-3.0-pro und qwen-image-3.0.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt, der das Bild beschreibt. Unterstützt Englisch und Chinesisch. Muss mindestens 1 Zeichen enthalten. | STRING | Ja | Freitext |
| `negative_prompt` | Negativ-Prompt, der beschreibt, was vermieden werden soll (Standard: ""). | STRING | Nein | Freitext |
| `width` | Die gesamte Pixelfläche muss zwischen 512x512 und 2560x2560 liegen; jedes Seitenverhältnis innerhalb dieser Fläche ist möglich. (Standard: 1024) | INT | Nein | 256 bis 2560 (Schritt 16) |
| `height` | Die gesamte Pixelfläche muss zwischen 512x512 und 2560x2560 liegen; jedes Seitenverhältnis innerhalb dieser Fläche ist möglich. (Standard: 1024) | INT | Nein | 256 bis 2560 (Schritt 16) |

Hinweis: Die Eingabe `model` ist ein zusammengesetzter Selektor mit den Unterfeldern `model` (Modell-ID), `prompt` (erforderlich, muss mindestens 1 Zeichen enthalten), `negative_prompt` (optional, nur für 3.0-Modelle), `background` (nur `qwen-image-3.5`), `width` und `height`. Die kombinierte Pixelfläche von `width` und `height` muss zwischen 262.144 Pixeln (512x512) und 6.553.600 Pixeln (2560x2560) liegen, und das Seitenverhältnis muss zwischen 1:8 und 8:1 bleiben. Wenn `background` auf "transparent" gesetzt ist, wird der Prompt mit einer nachgestellten Anweisung gesendet, die einen transparenten Hintergrund anfordert, und das Bild wird als RGBA angefordert.

## Ausgaben

| Ausgabenname | Beschreibung | Datentyp |
|-------------|-------------|-----------|
| `image` | Das generierte Bild oder die generierten Bilder, als Batch zurückgegeben. | IMAGE |

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageTextToImageApi/de.md)

---
**Source fingerprint (SHA-256):** `47459c09cb46f262de0cf4ad452c7ce30faf145ccb906d5eacd0cb9d50be282e`
