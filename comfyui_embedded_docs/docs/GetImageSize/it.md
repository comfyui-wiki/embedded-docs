# Ottieni Dimensione Immagine

GetImageSize legge un'immagine o una maschera di input e restituisce la sua larghezza, altezza e dimensione del batch. Il nodo visualizza inoltre questi valori misurati direttamente sull'interfaccia del nodo.

## Input

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `immagine` | L'immagine o la maschera di input da cui vengono estratte larghezza, altezza e dimensione del batch | IMAGE o MASK | Sì | - |

## Output

| Nome output | Descrizione | Tipo di dati |
|-------------|-------------|--------------|
| `larghezza` | La larghezza dell'immagine o della maschera di input in pixel | INT |
| `altezza` | L'altezza dell'immagine o della maschera di input in pixel | INT |
| `dimensione_batch` | Il numero di immagini o maschere contenute nel batch di input | INT |

> Questa documentazione è stata generata dall'IA. Se trovi errori o hai suggerimenti per migliorarla, sentiti libero di contribuire! [Modifica su GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetImageSize/it.md)

---
**Source fingerprint (SHA-256):** `daa1c6f4d13363de04753daa28ebda50dab262d4b687d899a731f96d9f6268fd`
