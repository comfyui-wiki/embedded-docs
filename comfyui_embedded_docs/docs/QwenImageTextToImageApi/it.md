# Qwen Image 3 Da Testo a Immagine

Qwen Image 3 Text to Image genera una o più immagini da un prompt testuale utilizzando i modelli Qwen-Image 3.5 e 3.0. Selezioni un modello e fornisci un prompt, e il nodo restituisce le immagini generate come batch.

## Input

### Input comuni

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `modello` | Modello da utilizzare (predefinito: "qwen-image-3.0-pro"). Questo selettore composito fornisce anche il prompt, la larghezza e l'altezza specifici del modello; `qwen-image-3.5` aggiunge un'opzione di sfondo e non ha un prompt negativo. | DYNAMIC_COMBO | Sì | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `n` | Numero di immagini da generare, restituite come batch (predefinito: 1). | INT | No | 1 a 6 |
| `seed` | Seed da utilizzare per la generazione (predefinito: 42). Può essere impostato per l'aggiornamento automatico dopo ogni generazione. | INT | No | 0 a 2147483647 |
| `prompt_extend` | Indica se migliorare il prompt con l'assistenza AI (predefinito: true). Opzione avanzata. | BOOLEAN | No | true<br>false |
| `watermark` | Indica se aggiungere al risultato una filigrana generata dall'AI (predefinito: false). Opzione avanzata. | BOOLEAN | No | true<br>false |

### Input di qwen-image-3.5

Visualizzato quando è selezionato il modello `qwen-image-3.5`.

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `prompt` | Prompt che descrive l'immagine. Supporta inglese e cinese. Deve contenere almeno 1 carattere. | STRING | Sì | Testo libero |
| `background` | Gestione dello sfondo (predefinito: "auto"). `"transparent"` restituisce un'immagine con canale alfa e funziona al meglio quando il prompt descrive un soggetto isolato; `"auto"` segue il prompt. | COMBO | Sì | `"auto"`<br>`"transparent"` |
| `width` | L'area totale in pixel deve essere compresa tra 512x512 e 2560x2560; qualsiasi proporzione entro tale area è valida. (predefinito: 1024) | INT | No | 256 a 2560 (passo 16) |
| `height` | L'area totale in pixel deve essere compresa tra 512x512 e 2560x2560; qualsiasi proporzione entro tale area è valida. (predefinito: 1024) | INT | No | 256 a 2560 (passo 16) |

### Input di qwen-image-3.0-pro e qwen-image-3.0

Condivisi da qwen-image-3.0-pro e qwen-image-3.0.

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `prompt` | Prompt che descrive l'immagine. Supporta inglese e cinese. Deve contenere almeno 1 carattere. | STRING | Sì | Testo libero |
| `negative_prompt` | Prompt negativo che descrive ciò che si desidera evitare (predefinito: ""). | STRING | No | Testo libero |
| `width` | L'area totale in pixel deve essere compresa tra 512x512 e 2560x2560; qualsiasi proporzione entro tale area è valida. (predefinito: 1024) | INT | No | 256 a 2560 (passo 16) |
| `height` | L'area totale in pixel deve essere compresa tra 512x512 e 2560x2560; qualsiasi proporzione entro tale area è valida. (predefinito: 1024) | INT | No | 256 a 2560 (passo 16) |

Nota: l'input `model` è un selettore composito con i sottocampi `model` (ID del modello), `prompt` (obbligatorio, deve contenere almeno 1 carattere), `negative_prompt` (facoltativo, solo per i modelli 3.0), `background` (solo per `qwen-image-3.5`), `width` e `height`. L'area combinata in pixel di `width` e `height` deve essere compresa tra 262.144 pixel (512x512) e 6.553.600 pixel (2560x2560), e le proporzioni devono rimanere tra 1:8 e 8:1. Quando `background` è "transparent", il prompt viene inviato con un'istruzione finale che richiede uno sfondo trasparente e l'immagine viene richiesta in RGBA.

## Output

| Nome output | Descrizione | Tipo di dati |
|-------------|-------------|--------------|
| `image` | L'immagine o le immagini generate, restituite come batch. | IMAGE |

> Questa documentazione è stata generata dall'IA. Se trovi errori o hai suggerimenti per migliorarla, sentiti libero di contribuire! [Modifica su GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageTextToImageApi/it.md)

---
**Source fingerprint (SHA-256):** `47459c09cb46f262de0cf4ad452c7ce30faf145ccb906d5eacd0cb9d50be282e`
