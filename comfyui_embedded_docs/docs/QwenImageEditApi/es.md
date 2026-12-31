# Qwen Image 3 Edit

Este nodo usa los modelos Qwen-Image 3.5 y 3.0 para editar o combinar imágenes de referencia guiadas por un prompt de texto. Los modelos 3.0 aceptan hasta 3 imágenes de referencia, mientras que `qwen-image-3.5` acepta hasta 10 y agrega un `mode` de edición. Usted selecciona un modelo, proporciona el prompt y las imágenes de referencia, y el nodo devuelve una o más imágenes generadas.

## Entradas

### Entradas comunes

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|---------------|-------------|-------|
| `model` | Modelo a usar. Esta selección también incluye el prompt de texto, las entradas de imágenes de referencia y opciones específicas del modelo, como un prompt negativo opcional. | DYNAMIC_COMBO | Sí | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `size` | Resolución de salida. "match input" reutiliza el tamaño de la primera imagen de referencia, "auto" permite que el modelo elija un tamaño con la misma relación de aspecto y "custom" establece un ancho y un alto explícitos. | DYNAMIC_COMBO | Sí | "match input"<br>"auto"<br>"custom" |
| `n` | Número de imágenes a generar, devueltas como un lote. (predeterminado: 1) | INT | No | 1 a 6 |
| `seed` | Semilla que se usará para la generación. (predeterminado: 42) | INT | No | 0 a 2147483647 |
| `prompt_extend` | Si se debe mejorar el prompt con asistencia de IA. (predeterminado: True) | BOOLEAN | No | True<br>False |
| `watermark` | Si se debe agregar una marca de agua generada por IA al resultado. (predeterminado: False) | BOOLEAN | No | True<br>False |

### Entradas de qwen-image-3.5

Se muestra cuando se selecciona el modelo `qwen-image-3.5`.

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|---------------|-------------|-------|
| `images` | Ranura ampliable: conecte de 1 a 10 imágenes de referencia (`image_1` a `image_10`). Haga referencia a ellas en el prompt como @Image1, @Image2, etc., numeradas en el orden de entrada; una entrada por lotes cuenta una vez por imagen. | IMAGE | Sí | 1 a 10 |
| `prompt` | Instrucciones de edición. Admite inglés y chino, y referencias al estilo @Image1 a las imágenes de entrada. (predeterminado: "") | STRING | Sí | - |
| `mode` | Modo de edición (predeterminado: "standard"). `"standard"` realiza una edición normal. `"consistent"` intenta mantener sin cambios todo lo que esté fuera de la edición solicitada y no puede eliminar el fondo; con varias imágenes, el prompt decide cuál se edita y, con `prompt_extend` desactivado, siempre es la primera imagen. `"transparent"` devuelve una imagen con un canal alfa. | COMBO | Sí | `"standard"`<br>`"consistent"`<br>`"transparent"` |

### Entradas de qwen-image-3.0-pro y qwen-image-3.0

Ambos modelos comparten los mismos subparámetros.

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|---------------|-------------|-------|
| `prompt` | Instrucciones de edición. Admite inglés y chino, y referencias al estilo @Image1 a las imágenes de entrada. (predeterminado: "") | STRING | Sí | - |
| `negative_prompt` | Prompt negativo que describe lo que se debe evitar. (predeterminado: "") | STRING | No | - |

### Entradas de referencia (qwen-image-3.0-pro y qwen-image-3.0)

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|---------------|-------------|-------|
| `images` | Ranura ampliable: conecte de 1 a 3 imágenes de referencia (`image_1`, `image_2`, `image_3`). Haga referencia a ellas en el prompt como @Image1, @Image2, @Image3, numeradas en el orden de entrada; una entrada por lotes cuenta una vez por imagen. | IMAGE | Sí | 1 a 3 |

### Entradas de tamaño personalizado

Se muestra cuando `size` está establecido en "custom".

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|---------------|-------------|-------|
| `width` | Ancho de salida. El área total de píxeles debe estar entre 512x512 y 2448x2448; cualquier relación de aspecto dentro de ese área es válida. (predeterminado: 1024) | INT | Sí (cuando `size` es "custom") | 256 a 2560, paso 16 |
| `height` | Alto de salida. El área total de píxeles debe estar entre 512x512 y 2448x2448; cualquier relación de aspecto dentro de ese área es válida. (predeterminado: 1024) | INT | Sí (cuando `size` es "custom") | 256 a 2560, paso 16 |

### Restricciones

- El prompt de texto es obligatorio y debe contener al menos un carácter.
- El número máximo de imágenes de referencia depende del modelo: 3 para `qwen-image-3.0-pro` y `qwen-image-3.0`, y 10 para `qwen-image-3.5`. Se genera un error si se proporcionan más (una entrada por lotes cuenta una vez por imagen).
- Cuando `size` se establece en "custom", se deben proporcionar valores explícitos de ancho y alto y se validan: el área total de píxeles debe estar entre 262,144 (512x512) y 5,992,704 (2448x2448) píxeles, y la relación de aspecto debe estar entre 1:8 y 8:1.
- Cuando `size` se establece en "match input", se requiere al menos una imagen de referencia porque se usan las dimensiones de la primera imagen de referencia; las dimensiones se escalan para ajustarse al área compatible y al rango de relación de aspecto.
- Cuando `size` se establece en "auto", el modelo elige el tamaño de salida (1.9-4.2 megapíxeles) mientras conserva la relación de aspecto de la entrada.
- Las referencias del prompt usan @Image1, @Image2, etc., numeradas en el orden de entrada; una referencia a un índice mayor que el número de imágenes conectadas genera un error. Las etiquetas se reconocen solo en los límites de palabra, por lo que direcciones como user@image1.com se dejan sin cambios.
- Con `qwen-image-3.5`, cada imagen de referencia se sube como archivo conservando su canal alfa: la imagen se reduce de escala para ajustarse a 2448x2448 píxeles como PNG, luego a 2048x2048 píxeles como PNG y luego a 2048x2048 píxeles como WebP, usando la primera forma que esté dentro del límite de 10 MB de la API. Los modelos 3.0 envían cada imagen como un data URI en línea, reducida a un máximo de 2048x2048 píxeles y recodificada como JPEG si el PNG supera el límite de tamaño de la API.
- Con `qwen-image-3.5`, `mode` selecciona el comportamiento de edición: "standard" realiza una edición normal; "consistent" intenta mantener sin cambios todo lo que esté fuera de la edición solicitada y no puede eliminar el fondo (las imágenes de referencia que tienen un canal alfa se aplanan primero sobre blanco y, con varias imágenes, el prompt decide cuál se edita, o la primera imagen cuando `prompt_extend` está desactivado); "transparent" devuelve una imagen con un canal alfa y envía el prompt con una instrucción final que solicita un fondo transparente.

## Salidas

| Nombre de salida | Descripción | Tipo de datos |
|------------------|-------------|---------------|
| `IMAGE` | La imagen o las imágenes generadas, devueltas como un lote. Se devuelven hasta `n` imágenes. | IMAGE |

> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageEditApi/es.md)

---
**Source fingerprint (SHA-256):** `070635495e3545d339a1cbd0b2e6f0c4ef4af22d26175778ae9e120fb30f549d`
