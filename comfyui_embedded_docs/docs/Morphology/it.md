# Applica Morfologia

Il nodo Morphology applica varie operazioni morfologiche a immagini o maschere, ovvero operazioni matematiche utilizzate per elaborare e analizzare le forme. Se l'input è una maschera, viene restituita una maschera. Può eseguire operazioni come erosione, dilatazione, apertura, chiusura e altre, utilizzando una dimensione del kernel personalizzabile per controllare l'intensità dell'effetto.

## Input

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
| --- | --- | --- | --- | --- |
| `immagine` | L'immagine o la maschera di input da elaborare | IMAGE o MASK | Sì | - |
| `operazione` | L'operazione morfologica da applicare (predefinito: "erode") | STRING | Sì | `"erode"`<br>`"dilate"`<br>`"open"`<br>`"close"`<br>`"gradient"`<br>`"bottom_hat"`<br>`"top_hat"` |
| `dimensione kernel` | La dimensione del kernel dell'elemento strutturante (predefinito: 3). Deve essere un numero dispari. | INT | Sì | 3-999 |

## Output

| Nome output | Descrizione | Tipo di dati |
| --- | --- | --- |
| `filtered` | L'immagine o la maschera elaborata dopo l'applicazione dell'operazione morfologica | IMAGE o MASK |

> Questa documentazione è stata generata dall'IA. Se trovi errori o hai suggerimenti per migliorarla, sentiti libero di contribuire! [Modifica su GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Morphology/it.md)

---
**Source fingerprint (SHA-256):** `0761006b6e794feb4e046cd17e18936d7d6aa4b84cca85deea475a73027aae91`
