# Hunyuan3D: 3D-Teil

Dieser Node verwendet die Tencent Hunyuan3D API, um Komponenten eines 3D-Modells anhand seiner Struktur automatisch zu identifizieren und zu generieren. Er akzeptiert ein GLB- oder FBX-Modell, verarbeitet es und gibt eine neue GLB-Datei zurück. Die GLB enthält ein Objekt pro Teil, jedes in einer eigenen Farbe. Originale Texturen und Riggings werden nicht beibehalten.

## Eingaben

| Parameter | Beschreibung | Datentyp | Erforderlich | Bereich |
|-----------|-------------|-----------|----------|-------|
| `model_3d` | 3D-Modell im GLB- oder FBX-Format. Das Modell sollte weniger als 30000 Flächen haben. | FILE3D | Ja | GLB, FBX, Any |
| `seed` | Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. (Standard: 0) | INT | Ja | 0 bis 2147483647 |

**Hinweis:** Die Eingabe `model_3d` unterstützt nur Dateien im GLB- oder FBX-Format. Wenn ein anderes 3D-Dateiformat bereitgestellt wird, löst der Node einen Fehler aus.

## Ausgaben

| Ausgabename | Beschreibung | Datentyp |
|-------------|-------------|-----------|
| `FBX` | Das verarbeitete 3D-Modell, zurückgegeben als GLB-Datei. | FILE3DGLB |

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/de.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
