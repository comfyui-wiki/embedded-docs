# Bild spiegeln

Der ImageFlip-Node spiegelt Bilder oder Masken entlang verschiedener Achsen. Er kann ein Bild oder eine Maske vertikal entlang der x-Achse oder horizontal entlang der y-Achse spiegeln. Bei einer Maske als Eingabe wird wieder eine Maske ausgegeben. Der Node verwendet torch.flip-Operationen, um die Spiegelung basierend auf der ausgewählten Methode durchzuführen.

## Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
| --- | --- | --- | --- | --- |
| `image` | Das zu spiegelnde Eingabebild oder die Eingabemaske | IMAGE oder MASK | Ja | - |
| `flip_method` | Die anzuwendende Spiegelungsrichtung (Standard: "x-axis: vertically") | STRING | Ja | "x-axis: vertically"<br>"y-axis: horizontally" |

## Ausgaben

| Ausgabenname | Beschreibung | Datentyp |
| --- | --- | --- |
| `flipped` | Das gespiegelte Ausgabebild oder die Ausgabemaske | IMAGE oder MASK |

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/de.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
