# Qwen Image 3 Text to Image

Qwen Image 3 Text to Image genera una o más imágenes a partir de un prompt de texto utilizando los modelos Qwen-Image 3.5 y 3.0. Se selecciona un modelo y se proporciona un prompt, y el nodo devuelve las imágenes generadas como un lote.

## Entradas

### Entradas comunes

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `model` | Modelo que se utilizará (predeterminado: "qwen-image-3.0-pro"). Este selector compuesto también proporciona el prompt, el ancho y el alto específicos del modelo; `qwen-image-3.5` agrega una opción de fondo y no tiene prompt negativo. | DYNAMIC_COMBO | Sí | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `n` | Número de imágenes a generar, devueltas como un lote (predeterminado: 1). | INT | No | 1 a 6 |
| `seed` | Semilla que se utilizará para la generación (predeterminado: 42). Se puede configurar para actualizarse automáticamente después de cada generación. | INT | No | 0 a 2147483647 |
| `prompt_extend` | Si se debe mejorar el prompt con asistencia de IA (predeterminado: true). Opción avanzada. | BOOLEAN | No | true<br>false |
| `watermark` | Si se debe agregar una marca de agua generada por IA al resultado (predeterminado: false). Opción avanzada. | BOOLEAN | No | true<br>false |

### Entradas de qwen-image-3.5

Se muestra cuando se selecciona el modelo `qwen-image-3.5`.

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt que describe la imagen. Admite inglés y chino. Debe contener al menos 1 carácter. | STRING | Sí | Texto libre |
| `background` | Gestión del fondo (predeterminado: "auto"). `"transparent"` devuelve una imagen con un canal alfa y funciona mejor cuando el prompt describe un sujeto aislado; `"auto"` sigue el prompt. | COMBO | Sí | `"auto"`<br>`"transparent"` |
| `width` | El área total en píxeles debe estar entre 512x512 y 2560x2560; cualquier relación de aspecto dentro de esa área es válida. (predeterminado: 1024) | INT | No | 256 a 2560 (paso 16) |
| `height` | El área total en píxeles debe estar entre 512x512 y 2560x2560; cualquier relación de aspecto dentro de esa área es válida. (predeterminado: 1024) | INT | No | 256 a 2560 (paso 16) |

### Entradas de qwen-image-3.0-pro y qwen-image-3.0

Compartidas por qwen-image-3.0-pro y qwen-image-3.0.

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt que describe la imagen. Admite inglés y chino. Debe contener al menos 1 carácter. | STRING | Sí | Texto libre |
| `negative_prompt` | Prompt negativo que describe lo que se debe evitar (predeterminado: ""). | STRING | No | Texto libre |
| `width` | El área total en píxeles debe estar entre 512x512 y 2560x2560; cualquier relación de aspecto dentro de esa área es válida. (predeterminado: 1024) | INT | No | 256 a 2560 (paso 16) |
| `height` | El área total en píxeles debe estar entre 512x512 y 2560x2560; cualquier relación de aspecto dentro de esa área es válida. (predeterminado: 1024) | INT | No | 256 a 2560 (paso 16) |

Nota: La entrada `model` es un selector compuesto con los subcampos `model` (ID del modelo), `prompt` (obligatorio, debe contener al menos 1 carácter), `negative_prompt` (opcional, solo modelos 3.0), `background` (solo `qwen-image-3.5`), `width` y `height`. El área combinada en píxeles de `width` y `height` debe estar entre 262,144 píxeles (512x512) y 6,553,600 píxeles (2560x2560), y la relación de aspecto debe mantenerse entre 1:8 y 8:1. Cuando `background` es "transparent", el prompt se envía con una instrucción final que solicita un fondo transparente y la imagen se solicita como RGBA.

## Salidas

| Nombre de salida | Descripción | Tipo de datos |
|-------------|-------------|-----------|
| `image` | La imagen o imágenes generadas, devueltas como un lote. | IMAGE |

> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageTextToImageApi/es.md)

---
**Source fingerprint (SHA-256):** `47459c09cb46f262de0cf4ad452c7ce30faf145ccb906d5eacd0cb9d50be282e`
