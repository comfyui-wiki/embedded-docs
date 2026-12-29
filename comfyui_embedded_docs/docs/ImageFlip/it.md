# Ribalta immagine

Il nodo ImageFlip ribalta immagini o maschere lungo assi diversi. Può ribaltare un'immagine o una maschera verticalmente lungo l'asse x oppure orizzontalmente lungo l'asse y. Se l'input è una maschera, viene restituita una maschera. Il nodo utilizza operazioni torch.flip per eseguire il ribaltamento in base al metodo selezionato.

## Input

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
| --- | --- | --- | --- | --- |
| `immagine` | L'immagine o la maschera di input da ribaltare | IMAGE o MASK | Sì | - |
| `metodo di ribaltamento` | La direzione di ribaltamento da applicare (predefinito: "x-axis: vertically") | STRING | Sì | "x-axis: vertically"<br>"y-axis: horizontally" |

## Output

| Nome output | Descrizione | Tipo di dati |
| --- | --- | --- |
| `flipped` | L'immagine o la maschera di output ribaltata | IMAGE o MASK |

> Questa documentazione è stata generata dall'IA. Se trovi errori o hai suggerimenti per migliorarla, sentiti libero di contribuire! [Modifica su GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/it.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
