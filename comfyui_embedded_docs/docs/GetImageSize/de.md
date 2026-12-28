# Bildgröße abrufen

GetImageSize liest ein Eingabebild oder eine Eingabemaske und gibt deren Breite, Höhe und Batch-Größe zurück. Der Node zeigt diese gemessenen Werte auch direkt auf der Node-Oberfläche an.

## Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `image` | Das Eingabebild oder die Eingabemaske, aus denen Breite, Höhe und Batch-Größe extrahiert werden | IMAGE oder MASK | Ja | - |

## Ausgaben

| Ausgabename | Beschreibung | Datentyp |
|-------------|-------------|-----------|
| `width` | Die Breite des Eingabebilds oder der Eingabemaske in Pixeln | INT |
| `height` | Die Höhe des Eingabebilds oder der Eingabemaske in Pixeln | INT |
| `batch_size` | Die Anzahl der im Eingabe-Batch enthaltenen Bilder oder Masken | INT |

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetImageSize/de.md)

---
**Source fingerprint (SHA-256):** `daa1c6f4d13363de04753daa28ebda50dab262d4b687d899a731f96d9f6268fd`
