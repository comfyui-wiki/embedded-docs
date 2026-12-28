# Hunyuan3D: Parte 3D

Questo nodo utilizza l'API Tencent Hunyuan3D per identificare e generare automaticamente i componenti di un modello 3D in base alla sua struttura. Accetta un modello GLB o FBX, lo elabora e restituisce un nuovo file GLB. Il GLB contiene un oggetto per parte, ciascuno con il proprio colore. Le texture e il rigging originali non vengono mantenuti.

## Input

| Parametro | Descrizione | Tipo di dato | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `modello_3d` | Modello 3D in formato GLB o FBX. Il modello deve avere meno di 30000 facce. | FILE3D | Sì | GLB, FBX, Any |
| `seed` | Il seed controlla se il nodo deve essere rieseguito; i risultati non sono deterministici indipendentemente dal seed. (predefinito: 0) | INT | Sì | 0 a 2147483647 |

**Nota:** L'input `model_3d` supporta solo file in formato GLB o FBX. Se viene fornito un formato di file 3D diverso, il nodo genererà un errore.

## Output

| Nome output | Descrizione | Tipo di dato |
|-------------|-------------|--------------|
| `FBX` | Il modello 3D elaborato, restituito come file GLB. | FILE3DGLB |

> Questa documentazione è stata generata dall'IA. Se trovi errori o hai suggerimenti per migliorarla, sentiti libero di contribuire! [Modifica su GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/it.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
