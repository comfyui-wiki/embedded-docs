# MorfologiaDeImagen

El nodo Morfología aplica diversas operaciones morfológicas a imágenes o máscaras, las cuales son operaciones matemáticas utilizadas para procesar y analizar formas. Si la entrada es una máscara, se devuelve una máscara. Puede realizar operaciones como erosión, dilatación, apertura, cierre y más, utilizando un tamaño de kernel personalizable para controlar la intensidad del efecto.

## Entradas

| Parámetro | Descripción | Tipo de Dato | Obligatorio | Rango |
| --- | --- | --- | --- | --- |
| `imagen` | La imagen o máscara de entrada a procesar | IMAGE o MASK | Sí | - |
| `operacion` | La operación morfológica a aplicar (predeterminado: "erode") | STRING | Sí | `"erode"`<br>`"dilate"`<br>`"open"`<br>`"close"`<br>`"gradient"`<br>`"bottom_hat"`<br>`"top_hat"` |
| `tamaño_kernel` | El tamaño del kernel del elemento estructurante (predeterminado: 3). Debe ser un número impar. | INT | Sí | 3-999 |

## Salidas

| Nombre de Salida | Descripción | Tipo de Dato |
| --- | --- | --- |
| `filtered` | La imagen o máscara procesada después de aplicar la operación morfológica | IMAGE o MASK |

> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Morphology/es.md)

---
**Source fingerprint (SHA-256):** `0761006b6e794feb4e046cd17e18936d7d6aa4b84cca85deea475a73027aae91`
