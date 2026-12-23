# ByteDance Seedance 2.6 de texto a vídeo

Este nodo genera un video a partir de un prompt de texto utilizando los modelos Seedance 2.6, 2.5 o 2.0 de ByteDance. Envía el prompt al modelo seleccionado, espera a que el video termine de procesarse y devuelve el archivo de video resultante. Seleccionar el modelo `Seedance 2.5 Draft` genera en su lugar una vista previa rápida en 480p; conecta el `draft_task_id` resultante al nodo ByteDance Seedance 2.5 Draft to Final Video para renderizar el final en 1080p o 4k.

## Entradas

### Entradas comunes

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `modelo` | El modelo Seedance que se usará para la generación de video. Seedance 2.6 es el modelo más reciente y admite videos de 720p a 4k de hasta 30 segundos y salida mp4; Seedance 2.6 Flash es para videos de 720p y 1080p de menor costo de hasta 30 segundos; Seedance 2.5 admite videos de 480p a 4k de hasta 30 segundos y salida mp4; Seedance 2.5 Draft genera una vista previa rápida en 480p cuya salida `draft_task_id` renderiza el final en 1080p o 4k en el nodo ByteDance Seedance 2.5 Draft to Final Video; Seedance 2.5 Flash es para videos de 480p y 720p de hasta 30 segundos; Seedance 2.0 es para máxima calidad y 4k; Seedance 2.0 Fast es para optimización de velocidad; Seedance 2.0 Mini es para la generación más rápida y de menor costo. Al seleccionar un modelo se muestran entradas adicionales para el prompt, la resolución, la relación de aspecto, la duración y la generación de audio. | DYNAMIC_COMBO | Sí | `"Seedance 2.6"`<br>`"Seedance 2.6 Flash"`<br>`"Seedance 2.5"`<br>`"Seedance 2.5 Draft"`<br>`"Seedance 2.5 Flash"`<br>`"Seedance 2.0"`<br>`"Seedance 2.0 Fast"`<br>`"Seedance 2.0 Mini"` |
| `semilla` | Controla si el nodo debe volver a ejecutarse; los resultados no son deterministas independientemente de la semilla. (predeterminado: 0) | INT | No | 0 a 2147483647 |
| `marca_de_agua` | Indica si se debe añadir una marca de agua al video. (predeterminado: False) Esta es una configuración avanzada. | BOOLEAN | No | True o False |

### Entradas de Seedance 2.6

Estas entradas aparecen cuando se selecciona `Seedance 2.6`.

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt de texto para la generación de video. Coloca las líneas habladas entre comillas dobles para dirigir el diálogo generado. | STRING | Sí | — |
| `resolution` | Resolución del video de salida. Usa el valor exacto en minúsculas `"4k"` para renderizar en 4k. (predeterminado: `"720p"`) | COMBO | Sí | `"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Relación de aspecto del video de salida. (predeterminado: `"16:9"`) | COMBO | Sí | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Duración del video de salida en segundos. (predeterminado: 5) | INT | Sí | 4 a 30 |
| `generate_audio` | Habilita la generación de audio para el video de salida. (predeterminado: True) | BOOLEAN | Sí | True o False |
| `output_format` | Formato de contenedor del video de salida. (predeterminado: `"mp4"`) | COMBO | Sí | `"mp4"` |

### Entradas de Seedance 2.6 Flash

Estas entradas aparecen cuando se selecciona `Seedance 2.6 Flash`.

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt de texto para la generación de video. Coloca las líneas habladas entre comillas dobles para dirigir el diálogo generado. | STRING | Sí | — |
| `resolution` | Resolución del video de salida. (predeterminado: `"720p"`) | COMBO | Sí | `"720p"`<br>`"1080p"` |
| `ratio` | Relación de aspecto del video de salida. (predeterminado: `"16:9"`) | COMBO | Sí | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Duración del video de salida en segundos. (predeterminado: 5) | INT | Sí | 4 a 30 |
| `generate_audio` | Habilita la generación de audio para el video de salida. (predeterminado: True) | BOOLEAN | Sí | True o False |
| `output_format` | Formato de contenedor del video de salida. (predeterminado: `"mp4"`) | COMBO | Sí | `"mp4"` |

### Entradas de Seedance 2.5

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt de texto para la generación de video. Coloca las líneas habladas entre comillas dobles para dirigir el diálogo generado. | STRING | Sí | — |
| `resolution` | Resolución del video de salida. Usa el valor exacto en minúsculas `"4k"` para renderizar en 4k. El modelo Seedance 2.5 Draft solo renderiza en 480p; para obtener 4k, renderiza el final del draft con el nodo ByteDance Seedance 2.5 Draft to Final Video y establece el `resolution` de ese nodo en `"4k"` (su valor predeterminado es `"1080p"`). Si vuelves a ejecutar el Draft, primero establece su control de `seed` en fijo (o pega el `draft_task_id` del draft que revisaste en ese nodo); de lo contrario, la nueva ejecución crea un draft nuevo y el final no coincidirá con el que revisaste. (predeterminado: `"720p"`) | COMBO | Sí | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Relación de aspecto del video de salida. (predeterminado: `"16:9"`) | COMBO | Sí | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Duración del video de salida en segundos. (predeterminado: 5) | INT | Sí | 4 a 30 |
| `generate_audio` | Habilita la generación de audio para el video de salida. (predeterminado: True) | BOOLEAN | Sí | True o False |
| `output_format` | Formato de contenedor del video de salida. (predeterminado: `"mp4"`) | COMBO | Sí | `"mp4"` |

### Entradas de Seedance 2.5 Draft

Estas entradas aparecen cuando se selecciona `Seedance 2.5 Draft`. El conjunto de parámetros coincide con el de Seedance 2.5 anterior, excepto que `resolution` ofrece solo `"480p"` (predeterminado `"480p"`).

### Entradas de Seedance 2.5 Flash

Estas entradas aparecen cuando se selecciona `Seedance 2.5 Flash`.

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt de texto para la generación de video. Coloca las líneas habladas entre comillas dobles para dirigir el diálogo generado. | STRING | Sí | — |
| `resolution` | Resolución del video de salida. (predeterminado: `"720p"`) | COMBO | Sí | `"480p"`<br>`"720p"` |
| `ratio` | Relación de aspecto del video de salida. (predeterminado: `"16:9"`) | COMBO | Sí | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Duración del video de salida en segundos. (predeterminado: 5) | INT | Sí | 4 a 30 |
| `generate_audio` | Habilita la generación de audio para el video de salida. (predeterminado: True) | BOOLEAN | Sí | True o False |
| `output_format` | Formato de contenedor del video de salida. (predeterminado: `"mp4"`) | COMBO | Sí | `"mp4"` |

### Entradas de Seedance 2.0

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt de texto para la generación de video. | STRING | Sí | — |
| `resolution` | Resolución del video de salida. | COMBO | Sí | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Relación de aspecto del video de salida. (predeterminado: `"16:9"`) | COMBO | Sí | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Duración del video de salida en segundos. (predeterminado: 7) | INT | Sí | 4 a 15 |
| `generate_audio` | Habilita la generación de audio para el video de salida. (predeterminado: True) | BOOLEAN | Sí | True o False |

### Entradas de Seedance 2.0 Fast y Seedance 2.0 Mini

Compartidas por Seedance 2.0 Fast y Seedance 2.0 Mini; ambos modelos exponen los mismos parámetros.

| Parámetro | Descripción | Tipo de datos | Obligatorio | Rango |
|-----------|-------------|-----------|----------|-------|
| `prompt` | Prompt de texto para la generación de video. | STRING | Sí | — |
| `resolution` | Resolución del video de salida. | COMBO | Sí | `"480p"`<br>`"720p"` |
| `ratio` | Relación de aspecto del video de salida. (predeterminado: `"16:9"`) | COMBO | Sí | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Duración del video de salida en segundos. (predeterminado: 7) | INT | Sí | 4 a 15 |
| `generate_audio` | Habilita la generación de audio para el video de salida. (predeterminado: True) | BOOLEAN | Sí | True o False |

**Nota:** El selector `model` es dinámico; las entradas que se muestran en cada sección de modelo aparecen cuando se selecciona ese modelo. El prompt debe tener al menos 1 carácter después de eliminar los espacios en blanco. Los límites de resolución y duración dependen del modelo seleccionado: Seedance 2.5 admite 480p/720p/1080p/4k y de 4 a 30 segundos; Seedance 2.0 admite 480p/720p/1080p/4k y de 4 a 15 segundos; Seedance 2.0 Fast y Seedance 2.0 Mini admiten solo 480p/720p y de 4 a 15 segundos; Seedance 2.5 Draft admite solo 480p y de 4 a 30 segundos. Seedance 2.5 Flash admite 480p/720p y de 4 a 30 segundos. Seedance 2.6 admite 720p/1080p/4k y de 4 a 30 segundos. Seedance 2.6 Flash admite 720p/1080p y de 4 a 30 segundos. Cada ejecución devuelve su ID de tarea como `draft_task_id`, pero solo el ID de una ejecución de `Seedance 2.5 Draft` puede ser renderizado por el nodo ByteDance Seedance 2.5 Draft to Final Video; por lo tanto, con cualquier otro modelo la salida debe dejarse sin conectar, de lo contrario la ejecución falla. El valor de `seed` solo controla si el nodo se vuelve a ejecutar; no hace que los resultados sean deterministas.

## Salidas

| Nombre de salida | Descripción | Tipo de datos |
|-------------|-------------|-----------|
| `video` | El archivo de video generado. | VIDEO |
| `draft_task_id` | ID de tarea devuelto por la ejecución. Solo una ejecución de `Seedance 2.5 Draft` produce un draft que el nodo ByteDance Seedance 2.5 Draft to Final Video puede renderizar; con cualquier otro modelo la salida debe dejarse sin conectar, de lo contrario la ejecución falla. | STRING |

> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2TextToVideoNode/es.md)

---
**Source fingerprint (SHA-256):** `642d6e52163473566b9013804d026d3fc2e435aa870532923c5ab684e0fc9f62`
