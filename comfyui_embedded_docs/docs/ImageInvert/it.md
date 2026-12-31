# Inverti immagine/maschera

Il nodo `ImageInvert` inverte i colori di un'immagine o i valori di una maschera, trasformando ogni pixel nel suo valore complementare. Per un'immagine, ogni colore viene sostituito dal suo colore complementare sulla ruota dei colori, utile per creare immagini negative o effetti visivi. Per una maschera, ogni valore viene sostituito dal suo inverso (1 meno il valore); se l'input è una maschera, viene restituita una maschera.

## Input

| Parametro | Descrizione | Tipo di dati |
| --- | --- | --- |
| `immagine` | L'immagine o la maschera di input da invertire. Se viene collegata un'immagine con canale alfa, il canale alfa resta invariato. | `IMAGE o MASK` |

## Output

| Parametro | Descrizione | Tipo di dati |
| --- | --- | --- |
| `inverted` | L'immagine o la maschera invertita. | `IMAGE o MASK` |

> Questa documentazione è stata generata dall'IA. Se trovi errori o hai suggerimenti per migliorarla, sentiti libero di contribuire! [Modifica su GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageInvert/it.md)
