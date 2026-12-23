# ByteDance Seedance 2.6 Text zu Video

Dieser Node generiert ein Video aus einem Text-Prompt mit den Modellen Seedance 2.6, 2.5 oder 2.0 von ByteDance. Er sendet den Prompt an das ausgewählte Modell, wartet, bis die Videoverarbeitung abgeschlossen ist, und gibt die resultierende Videodatei zurück. Wenn Sie das Modell `Seedance 2.5 Draft` auswählen, wird stattdessen eine schnelle 480p-Vorschau gerendert; verbinden Sie die resultierende `draft_task_id` mit dem Node „ByteDance Seedance 2.5 Draft to Final Video“, um das finale 1080p- oder 4k-Video zu rendern.

## Eingaben

### Gemeinsame Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `Modell` | Das Seedance-Modell, das für die Videogenerierung verwendet wird. Seedance 2.6 ist das neueste Modell und unterstützt 720p- bis 4k-Videos mit bis zu 30 Sekunden und mp4-Ausgabe; Seedance 2.6 Flash für kostengünstigere 720p- und 1080p-Videos mit bis zu 30 Sekunden; Seedance 2.5 unterstützt 480p- bis 4k-Videos mit bis zu 30 Sekunden und mp4-Ausgabe; Seedance 2.5 Draft rendert eine schnelle 480p-Vorschau, deren `draft_task_id`-Ausgabe das finale 1080p- oder 4k-Video im Node „ByteDance Seedance 2.5 Draft to Final Video“ rendert; Seedance 2.5 Flash für 480p- und 720p-Videos mit bis zu 30 Sekunden; Seedance 2.0 ist für maximale Qualität und 4k; Seedance 2.0 Fast ist für Geschwindigkeitsoptimierung; Seedance 2.0 Mini ist für die schnellste und kostengünstigste Generierung. Die Auswahl eines Modells blendet zusätzliche Eingaben für Prompt, Auflösung, Seitenverhältnis, Dauer und Audioerzeugung ein. | DYNAMIC_COMBO | Ja | `"Seedance 2.6"`<br>`"Seedance 2.6 Flash"`<br>`"Seedance 2.5"`<br>`"Seedance 2.5 Draft"`<br>`"Seedance 2.5 Flash"`<br>`"Seedance 2.0"`<br>`"Seedance 2.0 Fast"`<br>`"Seedance 2.0 Mini"` |
| `Seed` | Steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. (Standard: 0) | INT | Nein | 0 bis 2147483647 |
| `Wasserzeichen` | Gibt an, ob dem Video ein Wasserzeichen hinzugefügt wird. (Standard: False) Dies ist eine erweiterte Einstellung. | BOOLEAN | Nein | True oder False |

### Seedance 2.6 Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.6` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. Setzen Sie gesprochene Zeilen in doppelte Anführungszeichen, um den generierten Dialog zu steuern. | STRING | Ja | — |
| `resolution` | Auflösung des Ausgabevideos. Verwenden Sie den exakten Wert in Kleinbuchstaben `"4k"`, um in 4k zu rendern. (Standard: `"720p"`) | COMBO | Ja | `"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Seitenverhältnis des Ausgabevideos. (Standard: `"16:9"`) | COMBO | Ja | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Dauer des Ausgabevideos in Sekunden. (Standard: 5) | INT | Ja | 4 bis 30 |
| `generate_audio` | Audioerzeugung für das Ausgabevideo aktivieren. (Standard: True) | BOOLEAN | Ja | True oder False |
| `output_format` | Containerformat des Ausgabevideos. (Standard: `"mp4"`) | COMBO | Ja | `"mp4"` |

### Seedance 2.6 Flash Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.6 Flash` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. Setzen Sie gesprochene Zeilen in doppelte Anführungszeichen, um den generierten Dialog zu steuern. | STRING | Ja | — |
| `resolution` | Auflösung des Ausgabevideos. (Standard: `"720p"`) | COMBO | Ja | `"720p"`<br>`"1080p"` |
| `ratio` | Seitenverhältnis des Ausgabevideos. (Standard: `"16:9"`) | COMBO | Ja | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Dauer des Ausgabevideos in Sekunden. (Standard: 5) | INT | Ja | 4 bis 30 |
| `generate_audio` | Audioerzeugung für das Ausgabevideo aktivieren. (Standard: True) | BOOLEAN | Ja | True oder False |
| `output_format` | Containerformat des Ausgabevideos. (Standard: `"mp4"`) | COMBO | Ja | `"mp4"` |

### Seedance 2.5 Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. Setzen Sie gesprochene Zeilen in doppelte Anführungszeichen, um den generierten Dialog zu steuern. | STRING | Ja | — |
| `resolution` | Auflösung des Ausgabevideos. Verwenden Sie den exakten Wert in Kleinbuchstaben `"4k"`, um in 4k zu rendern. Das Modell Seedance 2.5 Draft rendert nur 480p; um 4k zu erhalten, rendern Sie das Finale des Drafts mit dem Node „ByteDance Seedance 2.5 Draft to Final Video“ und setzen Sie dessen `resolution` auf `"4k"` (Standard ist `"1080p"`). Wenn Sie den Draft erneut ausführen, setzen Sie zuvor seine Seed-Steuerung auf fest (oder fügen Sie die `draft_task_id` des von Ihnen geprüften Drafts in diesen Node ein); andernfalls erzeugt die erneute Ausführung einen neuen Draft und das Finale passt nicht zu dem, das Sie geprüft haben. (Standard: `"720p"`) | COMBO | Ja | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Seitenverhältnis des Ausgabevideos. (Standard: `"16:9"`) | COMBO | Ja | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Dauer des Ausgabevideos in Sekunden. (Standard: 5) | INT | Ja | 4 bis 30 |
| `generate_audio` | Audioerzeugung für das Ausgabevideo aktivieren. (Standard: True) | BOOLEAN | Ja | True oder False |
| `output_format` | Containerformat des Ausgabevideos. (Standard: `"mp4"`) | COMBO | Ja | `"mp4"` |

### Seedance 2.5 Draft Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.5 Draft` ausgewählt ist. Der Parametersatz entspricht dem obigen Seedance 2.5, mit der Ausnahme, dass `resolution` nur `"480p"` anbietet (Standard `"480p"`).

### Seedance 2.5 Flash Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.5 Flash` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. Setzen Sie gesprochene Zeilen in doppelte Anführungszeichen, um den generierten Dialog zu steuern. | STRING | Ja | — |
| `resolution` | Auflösung des Ausgabevideos. (Standard: `"720p"`) | COMBO | Ja | `"480p"`<br>`"720p"` |
| `ratio` | Seitenverhältnis des Ausgabevideos. (Standard: `"16:9"`) | COMBO | Ja | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Dauer des Ausgabevideos in Sekunden. (Standard: 5) | INT | Ja | 4 bis 30 |
| `generate_audio` | Audioerzeugung für das Ausgabevideo aktivieren. (Standard: True) | BOOLEAN | Ja | True oder False |
| `output_format` | Containerformat des Ausgabevideos. (Standard: `"mp4"`) | COMBO | Ja | `"mp4"` |

### Seedance 2.0 Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. | STRING | Ja | — |
| `resolution` | Auflösung des Ausgabevideos. | COMBO | Ja | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Seitenverhältnis des Ausgabevideos. (Standard: `"16:9"`) | COMBO | Ja | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Dauer des Ausgabevideos in Sekunden. (Standard: 7) | INT | Ja | 4 bis 15 |
| `generate_audio` | Audioerzeugung für das Ausgabevideo aktivieren. (Standard: True) | BOOLEAN | Ja | True oder False |

### Seedance 2.0 Fast und Seedance 2.0 Mini Eingaben

Gemeinsam von Seedance 2.0 Fast und Seedance 2.0 Mini verwendet; beide Modelle stellen dieselben Parameter bereit.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. | STRING | Ja | — |
| `resolution` | Auflösung des Ausgabevideos. | COMBO | Ja | `"480p"`<br>`"720p"` |
| `ratio` | Seitenverhältnis des Ausgabevideos. (Standard: `"16:9"`) | COMBO | Ja | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Dauer des Ausgabevideos in Sekunden. (Standard: 7) | INT | Ja | 4 bis 15 |
| `generate_audio` | Audioerzeugung für das Ausgabevideo aktivieren. (Standard: True) | BOOLEAN | Ja | True oder False |

**Hinweis:** Die Auswahl von `model` ist dynamisch; die unter jedem Modellabschnitt angezeigten Eingaben erscheinen, wenn dieses Modell ausgewählt ist. Der Prompt muss nach dem Entfernen von Leerzeichen mindestens 1 Zeichen lang sein. Die Auflösungs- und Dauerbeschränkungen hängen vom ausgewählten Modell ab: Seedance 2.5 unterstützt 480p/720p/1080p/4k und 4 bis 30 Sekunden, Seedance 2.0 unterstützt 480p/720p/1080p/4k und 4 bis 15 Sekunden, und Seedance 2.0 Fast und Seedance 2.0 Mini unterstützen nur 480p/720p und 4 bis 15 Sekunden; Seedance 2.5 Draft unterstützt nur 480p und 4 bis 30 Sekunden. Seedance 2.5 Flash unterstützt 480p/720p und 4 bis 30 Sekunden. Seedance 2.6 unterstützt 720p/1080p/4k und 4 bis 30 Sekunden. Seedance 2.6 Flash unterstützt 720p/1080p und 4 bis 30 Sekunden. Jede Ausführung gibt ihre Task-ID als `draft_task_id` zurück, aber nur die ID eines `Seedance 2.5 Draft`-Laufs kann vom Node „ByteDance Seedance 2.5 Draft to Final Video“ gerendert werden; bei jedem anderen Modell muss die Ausgabe unverbunden bleiben, sonst schlägt die Ausführung fehl. Der Wert `seed` steuert nur, ob der Node erneut ausgeführt wird; er macht die Ergebnisse nicht deterministisch.

## Ausgaben

| Ausgabename | Beschreibung | Datentyp |
|-------------|-------------|-----------|
| `video` | Die generierte Videodatei. | VIDEO |
| `draft_task_id` | Task-ID, die von der Ausführung zurückgegeben wird. Nur ein `Seedance 2.5 Draft`-Lauf erzeugt einen Draft, den der Node „ByteDance Seedance 2.5 Draft to Final Video“ rendern kann; bei jedem anderen Modell muss die Ausgabe unverbunden bleiben, sonst schlägt die Ausführung fehl. | STRING |

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2TextToVideoNode/de.md)

---
**Source fingerprint (SHA-256):** `642d6e52163473566b9013804d026d3fc2e435aa870532923c5ab684e0fc9f62`
