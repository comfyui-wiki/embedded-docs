# Morphologie anwenden

Der Morphology-Knoten wendet verschiedene morphologische Operationen auf Bilder oder Masken an. Dabei handelt es sich um mathematische Operationen, die verwendet werden, um Formen zu verarbeiten und zu analysieren. Bei einer Maske als Eingabe wird wieder eine Maske ausgegeben. Er kann Operationen wie Erosion, Dilatation, Öffnen, Schließen und weitere ausführen, wobei eine anpassbare Kernel-Größe die Stärke des Effekts steuert.

## Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
| --- | --- | --- | --- | --- |
| `image` | Das zu verarbeitende Eingabebild oder die Eingabemaske | IMAGE oder MASK | Ja | - |
| `operation` | Die anzuwendende morphologische Operation (Standard: "erode") | STRING | Ja | `"erode"`<br>`"dilate"`<br>`"open"`<br>`"close"`<br>`"gradient"`<br>`"bottom_hat"`<br>`"top_hat"` |
| `kernel_size` | Die Größe des Kernels des Strukturierungselements (Standard: 3). Muss eine ungerade Zahl sein. | INT | Ja | 3-999 |

## Ausgaben

| Ausgabenamen | Beschreibung | Datentyp |
| --- | --- | --- |
| `filtered` | Das verarbeitete Bild oder die verarbeitete Maske nach Anwendung der morphologischen Operation | IMAGE oder MASK |

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Morphology/de.md)

---
**Source fingerprint (SHA-256):** `0761006b6e794feb4e046cd17e18936d7d6aa4b84cca85deea475a73027aae91`
