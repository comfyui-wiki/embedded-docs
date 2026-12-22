# ByteDance Seedance 2.6 Erstes-letztes-Frame zu Video

Dieser Node erzeugt ein Video aus einem erforderlichen Erstbild und einem optionalen Letztbild mithilfe von ByteDance-Seedance-Modellen. Sie beschreiben das Video mit einem Text-Prompt; das erste Bild steuert den Beginn des Videos und das letzte Bild das Ende. Unterstützt werden Seedance 2.6, Seedance 2.5 und die Seedance-2.0-Familie (Seedance 2.0, Seedance 2.0 Fast und Seedance 2.0 Mini). Wenn Sie das Modell `Seedance 2.5 Draft` auswählen, wird stattdessen eine schnelle 480p-Vorschau gerendert; verbinden Sie die resultierende `draft_task_id` mit dem Node „ByteDance Seedance 2.5 Draft to Final Video“, um das 1080p- oder 4k-Finale zu rendern.

## Eingaben

### Gemeinsame Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `model` | Seedance 2.6 für das neueste Modell, Videos von 720p bis 4k mit bis zu 30 Sekunden; Seedance 2.6 Flash für kostengünstigere 720p- und 1080p-Videos mit bis zu 30 Sekunden; Seedance 2.5 für Videos von 480p bis 4k mit bis zu 30 Sekunden; Seedance 2.5 Draft für eine schnelle 480p-Vorschau, deren `draft_task_id`-Ausgabe das 1080p- oder 4k-Finale im Node „ByteDance Seedance 2.5 Draft to Final Video“ rendert; Seedance 2.5 Flash für 480p- und 720p-Videos mit bis zu 30 Sekunden; Seedance 2.0 für maximale Qualität und 4k; Fast für Geschwindigkeitsoptimierung; Mini für die schnellste, kostengünstigste Generierung. Die Auswahl eines Modells blendet unten modellspezifische Eingaben ein. | DYNAMIC_COMBO | Ja | `"Seedance 2.6"`<br>`"Seedance 2.6 Flash"`<br>`"Seedance 2.5"`<br>`"Seedance 2.5 Draft"`<br>`"Seedance 2.5 Flash"`<br>`"Seedance 2.0"`<br>`"Seedance 2.0 Fast"`<br>`"Seedance 2.0 Mini"` |
| `first_frame` | Erstbild für das Video. | IMAGE | Nein | - |
| `last_frame` | Letztbild für das Video. | IMAGE | Nein | - |
| `first_frame_asset_id` | Seedance-asset_id, die als Erstbild verwendet wird. Schließt sich mit dem `first_frame`-Bildeingang gegenseitig aus. Standard ist eine leere Zeichenkette. | STRING | Nein | - |
| `last_frame_asset_id` | Seedance-asset_id, die als Letztbild verwendet wird. Schließt sich mit dem `last_frame`-Bildeingang gegenseitig aus. Standard ist eine leere Zeichenkette. | STRING | Nein | - |
| `seed` | Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. Standard ist 0. | INT | Ja | 0 bis 2147483647 |
| `watermark` | Ob dem Video ein Wasserzeichen hinzugefügt wird. Standard ist False. | BOOLEAN | Ja | False<br>True |

### Seedance 2.6 Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.6` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. Setzen Sie gesprochene Zeilen in doppelte Anführungszeichen, um den generierten Dialog zu steuern. | STRING | Ja | - |
| `resolution` | Auflösung des Ausgabevideos. Verwenden Sie den exakten Wert in Kleinbuchstaben `"4k"`, um in 4k zu rendern. Standard ist 720p. | COMBO | Ja | `"720p"`<br>`"1080p"`<br>`"4k"` |
| `duration` | Dauer des Ausgabevideos in Sekunden (4–30). Standard ist 5. | INT | Ja | 4 bis 30 |
| `generate_audio` | Audiogenerierung für das Ausgabevideo aktivieren. Standard ist True. | BOOLEAN | Ja | False<br>True |
| `output_format` | Containerformat des Ausgabevideos. Standard ist mp4. | COMBO | Ja | `"mp4"` |

### Seedance 2.6 Flash Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.6 Flash` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. Setzen Sie gesprochene Zeilen in doppelte Anführungszeichen, um den generierten Dialog zu steuern. | STRING | Ja | - |
| `resolution` | Auflösung des Ausgabevideos. (Standard: `"720p"`) | COMBO | Ja | `"720p"`<br>`"1080p"` |
| `duration` | Dauer des Ausgabevideos in Sekunden (4–30). Standard ist 5. | INT | Ja | 4 bis 30 |
| `generate_audio` | Audiogenerierung für das Ausgabevideo aktivieren. Standard ist True. | BOOLEAN | Ja | False<br>True |
| `output_format` | Containerformat des Ausgabevideos. Standard ist mp4. | COMBO | Ja | `"mp4"` |

### Seedance 2.5 Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.5` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. Setzen Sie gesprochene Zeilen in doppelte Anführungszeichen, um den generierten Dialog zu steuern. | STRING | Ja | - |
| `resolution` | Auflösung des Ausgabevideos. Standard ist 720p. Verwenden Sie den exakten Wert in Kleinbuchstaben `"4k"`, um in 4k zu rendern. Das Modell Seedance 2.5 Draft rendert nur 480p; um 4k zu erhalten, rendern Sie das Finale des Drafts mit dem Node „ByteDance Seedance 2.5 Draft to Final Video“ und setzen Sie dessen `resolution` auf `"4k"` (Standard ist `"1080p"`). Wenn Sie den Draft erneut ausführen, stellen Sie dessen Seed-Steuerung zuerst auf fest (oder fügen Sie die `draft_task_id` des von Ihnen geprüften Drafts in diesen Node ein); andernfalls erzeugt die erneute Ausführung einen neuen Draft und das Finale entspricht nicht dem von Ihnen geprüften. | COMBO | Ja | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `duration` | Dauer des Ausgabevideos in Sekunden (4–30). Standard ist 5. | INT | Ja | 4 bis 30 |
| `generate_audio` | Audiogenerierung für das Ausgabevideo aktivieren. Standard ist True. | BOOLEAN | Ja | False<br>True |
| `output_format` | Containerformat des Ausgabevideos. Standard ist mp4. | COMBO | Ja | `"mp4"` |

### Seedance 2.5 Draft Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.5 Draft` ausgewählt ist. Der Parametersatz entspricht dem oben für Seedance 2.5, mit der Ausnahme, dass `resolution` nur `"480p"` anbietet (Standard `"480p"`).

### Seedance 2.5 Flash Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.5 Flash` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. Setzen Sie gesprochene Zeilen in doppelte Anführungszeichen, um den generierten Dialog zu steuern. | STRING | Ja | - |
| `resolution` | Auflösung des Ausgabevideos. (Standard: `"720p"`) | COMBO | Ja | `"480p"`<br>`"720p"` |
| `duration` | Dauer des Ausgabevideos in Sekunden (4–30). Standard ist 5. | INT | Ja | 4 bis 30 |
| `generate_audio` | Audiogenerierung für das Ausgabevideo aktivieren. Standard ist True. | BOOLEAN | Ja | False<br>True |
| `output_format` | Containerformat des Ausgabevideos. Standard ist mp4. | COMBO | Ja | `"mp4"` |

### Seedance 2.0 Eingaben

Diese Eingaben erscheinen, wenn `Seedance 2.0` ausgewählt ist.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. | STRING | Ja | - |
| `resolution` | Auflösung des Ausgabevideos. | COMBO | Ja | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Seitenverhältnis des Ausgabevideos. Standard ist `adaptive`, wodurch das nächstgelegene unterstützte Verhältnis zum Seitenverhältnis des Eingabebilds verwendet wird. | COMBO | Ja | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Dauer des Ausgabevideos in Sekunden (4–15). Standard ist 7. | INT | Ja | 4 bis 15 |
| `generate_audio` | Audiogenerierung für das Ausgabevideo aktivieren. Standard ist True. | BOOLEAN | Ja | False<br>True |

### Seedance 2.0 Fast und Seedance 2.0 Mini Eingaben

Gemeinsam verwendet von `Seedance 2.0 Fast` und `Seedance 2.0 Mini`.

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Text-Prompt für die Videogenerierung. | STRING | Ja | - |
| `resolution` | Auflösung des Ausgabevideos. | COMBO | Ja | `"480p"`<br>`"720p"` |
| `ratio` | Seitenverhältnis des Ausgabevideos. Standard ist `adaptive`, wodurch das nächstgelegene unterstützte Verhältnis zum Seitenverhältnis des Eingabebilds verwendet wird. | COMBO | Ja | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Dauer des Ausgabevideos in Sekunden (4–15). Standard ist 7. | INT | Ja | 4 bis 15 |
| `generate_audio` | Audiogenerierung für das Ausgabevideo aktivieren. Standard ist True. | BOOLEAN | Ja | False<br>True |

**Parametereinschränkungen**

- Sie müssen das Erstbild entweder als `first_frame`-Bild oder als `first_frame_asset_id` bereitstellen. Die Angabe beider löst einen Fehler aus; die Angabe keines von beiden ebenfalls.
- Die Eingaben `last_frame` und `last_frame_asset_id` sind optional, aber Sie können nicht beide für dasselbe Bild angeben.
- Asset-IDs müssen auf vorhandene, aktive Seedance-Image-Assets verweisen.
- Die Eingabe `prompt` ist erforderlich und darf nicht leer sein.
- Jeder Lauf gibt seine Task-ID als `draft_task_id` zurück, aber nur die ID eines Laufs mit `Seedance 2.5 Draft` kann vom Node „ByteDance Seedance 2.5 Draft to Final Video“ gerendert werden. Bei jedem anderen Modell muss die Ausgabe unverbunden bleiben, andernfalls schlägt der Lauf fehl.
- Bei `Seedance 2.6`, `Seedance 2.6 Flash`, `Seedance 2.5` und `Seedance 2.5 Flash` ist das Ausgabeseitenverhältnis immer adaptiv und folgt dem eigenen Seitenverhältnis des Erstbilds, daher wird keine `ratio`-Eingabe angezeigt.
- Bei Modellen der Seedance-2.0-Familie und lokalen Frame-Bildern werden die Bilder vor der Generierung mittig zugeschnitten und auf die Zielausgabauflösung und das Zielverhältnis skaliert. Wenn `ratio` `adaptive` ist, wird das nächstgelegene unterstützte Verhältnis zum Eingabebild verwendet.
- Lokale Frame-Bilder werden auf unterstützte Seitenverhältnisse und Abmessungen validiert; überdimensionierte Bilder werden herunterskaliert.

## Ausgaben

| Ausgabenname | Beschreibung | Datentyp |
|-------------|-------------|-----------|
| `output` | Das generierte Video. | VIDEO |
| `draft_task_id` | Vom Lauf zurückgegebene Task-ID. Nur ein Lauf mit `Seedance 2.5 Draft` erzeugt einen Draft, den der Node „ByteDance Seedance 2.5 Draft to Final Video“ rendern kann; bei jedem anderen Modell muss die Ausgabe unverbunden bleiben, andernfalls schlägt der Lauf fehl. | STRING |

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2FirstLastFrameNode/de.md)

---
**Source fingerprint (SHA-256):** `4b21af2dbf4291c1eea8f362aae900fa1fd740460e396a41ea446fa46bc60303`
