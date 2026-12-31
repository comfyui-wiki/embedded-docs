# Qwen Image 3 Modifica

Questo nodo utilizza i modelli Qwen-Image 3.5 e 3.0 per modificare o combinare immagini di riferimento guidate da un prompt testuale. I modelli 3.0 accettano fino a 3 immagini di riferimento, mentre `qwen-image-3.5` ne accetta fino a 10 e aggiunge una `mode` di modifica. Si seleziona un modello, si forniscono il prompt e le immagini di riferimento e il nodo restituisce una o più immagini generate.

## Input

### Input comuni

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `modello` | Modello da utilizzare. Questa selezione include anche il prompt testuale, gli input delle immagini di riferimento e le opzioni specifiche del modello, come un prompt negativo facoltativo. | DYNAMIC_COMBO | Sì | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `dimensione` | Risoluzione di output. "match input" riutilizza la dimensione della prima immagine di riferimento, "auto" lascia che il modello scelga una dimensione con lo stesso rapporto d'aspetto, "custom" imposta una larghezza e un'altezza esplicite. | DYNAMIC_COMBO | Sì | "match input"<br>"auto"<br>"custom" |
| `n` | Numero di immagini da generare, restituite come batch. (predefinito: 1) | INT | No | 1 a 6 |
| `seed` | Seed da utilizzare per la generazione. (predefinito: 42) | INT | No | 0 a 2147483647 |
| `prompt_extend` | Indica se migliorare il prompt con l'assistenza dell'IA. (predefinito: True) | BOOLEAN | No | True<br>False |
| `watermark` | Indica se aggiungere un watermark generato dall'IA al risultato. (predefinito: False) | BOOLEAN | No | True<br>False |

### Input di qwen-image-3.5

Visualizzato quando è selezionato il modello `qwen-image-3.5`.

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `images` | Slot espandibile: collegare da 1 a 10 immagini di riferimento (`image_1` a `image_10`). Fare riferimento a esse nel prompt come @Image1, @Image2 e così via, numerate nell'ordine di input; un input in batch conta una volta per immagine. | IMAGE | Sì | 1 a 10 |
| `prompt` | Istruzioni di modifica. Supporta inglese e cinese e riferimenti in stile @Image1 alle immagini di input. (predefinito: "") | STRING | Sì | - |
| `mode` | Modalità di modifica (predefinito: "standard"). `"standard"` esegue una modifica normale. `"consistent"` cerca di mantenere invariato tutto ciò che è esterno alla modifica richiesta e non può rimuovere lo sfondo; con più immagini il prompt decide quale viene modificata e, con `prompt_extend` disabilitato, è sempre la prima immagine. `"transparent"` restituisce un'immagine con canale alfa. | COMBO | Sì | `"standard"`<br>`"consistent"`<br>`"transparent"` |

### Input di qwen-image-3.0-pro e qwen-image-3.0

Entrambi i modelli condividono gli stessi sottoparametri.

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `prompt` | Istruzioni di modifica. Supporta inglese e cinese e riferimenti in stile @Image1 alle immagini di input. (predefinito: "") | STRING | Sì | - |
| `negative_prompt` | Prompt negativo che descrive ciò che va evitato. (predefinito: "") | STRING | No | - |

### Input di riferimento (qwen-image-3.0-pro e qwen-image-3.0)

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `images` | Slot espandibile: collegare da 1 a 3 immagini di riferimento (`image_1`, `image_2`, `image_3`). Fare riferimento a esse nel prompt come @Image1, @Image2, @Image3, numerate nell'ordine di input; un input in batch conta una volta per immagine. | IMAGE | Sì | 1 a 3 |

### Input di dimensioni personalizzate

Visualizzato quando `size` è impostato su "custom".

| Parametro | Descrizione | Tipo di dati | Obbligatorio | Intervallo |
|-----------|-------------|--------------|--------------|------------|
| `width` | Larghezza di output. L'area totale in pixel deve essere compresa tra 512x512 e 2448x2448; qualsiasi rapporto d'aspetto all'interno di tale area è valido. (predefinito: 1024) | INT | Sì (quando `size` è "custom") | 256 a 2560, passo 16 |
| `height` | Altezza di output. L'area totale in pixel deve essere compresa tra 512x512 e 2448x2448; qualsiasi rapporto d'aspetto all'interno di tale area è valido. (predefinito: 1024) | INT | Sì (quando `size` è "custom") | 256 a 2560, passo 16 |

### Vincoli

- Il prompt testuale è obbligatorio e deve contenere almeno un carattere.
- Il numero massimo di immagini di riferimento dipende dal modello: 3 per `qwen-image-3.0-pro` e `qwen-image-3.0`, 10 per `qwen-image-3.5`. Viene generato un errore se ne vengono fornite di più (un input in batch conta una volta per immagine).
- Quando `size` è impostato su "custom", è necessario fornire valori espliciti di larghezza e altezza, che vengono convalidati: l'area totale in pixel deve essere compresa tra 262.144 (512x512) e 5.992.704 (2448x2448) pixel e il rapporto d'aspetto deve essere compreso tra 1:8 e 8:1.
- Quando `size` è impostato su "match input", è richiesta almeno un'immagine di riferimento perché vengono utilizzate le dimensioni della prima immagine di riferimento; le dimensioni vengono scalate per rientrare nell'area supportata e nell'intervallo di rapporti d'aspetto.
- Quando `size` è impostato su "auto", il modello sceglie la dimensione di output (1,9-4,2 megapixel) preservando il rapporto d'aspetto dell'input.
- I riferimenti nel prompt usano @Image1, @Image2 e così via, numerati nell'ordine di input; un riferimento a un indice superiore al numero di immagini collegate genera un errore. I tag vengono riconosciuti solo ai confini di parola, quindi indirizzi come user@image1.com restano invariati.
- Con `qwen-image-3.5`, ogni immagine di riferimento viene caricata come file con il relativo canale alfa mantenuto: l'immagine viene ridimensionata verso il basso per rientrare in 2448x2448 pixel come PNG, poi in 2048x2048 pixel come PNG, poi in 2048x2048 pixel come WebP, usando la prima forma entro il limite di 10 MB dell'API. I modelli 3.0 inviano ogni immagine come data URI inline, ridimensionata verso il basso a non più di 2048x2048 pixel e ricodificata come JPEG se il PNG supera il limite di dimensione dell'API.
- Con `qwen-image-3.5`, `mode` seleziona il comportamento di modifica: "standard" esegue una modifica normale; "consistent" cerca di mantenere invariato tutto ciò che è esterno alla modifica richiesta e non può rimuovere lo sfondo (le immagini di riferimento con canale alfa vengono prima appiattite su bianco e, con più immagini, il prompt decide quale viene modificata, oppure la prima immagine quando `prompt_extend` è disattivato); "transparent" restituisce un'immagine con canale alfa e invia il prompt con un'istruzione finale che richiede uno sfondo trasparente.

## Output

| Nome output | Descrizione | Tipo di dati |
|-------------|-------------|--------------|
| `IMAGE` | L'immagine o le immagini generate, restituite come batch. Vengono restituite fino a `n` immagini. | IMAGE |

> Questa documentazione è stata generata dall'IA. Se trovi errori o hai suggerimenti per migliorarla, sentiti libero di contribuire! [Modifica su GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageEditApi/it.md)

---
**Source fingerprint (SHA-256):** `070635495e3545d339a1cbd0b2e6f0c4ef4af22d26175778ae9e120fb30f549d`
