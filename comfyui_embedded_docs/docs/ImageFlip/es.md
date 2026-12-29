# VoltearImagen

El nodo ImageFlip invierte imágenes o máscaras a lo largo de diferentes ejes. Puede invertir una imagen o máscara verticalmente a lo largo del eje x u horizontalmente a lo largo del eje y. Si la entrada es una máscara, se devuelve una máscara. El nodo utiliza operaciones torch.flip para realizar la inversión según el método seleccionado.

## Entradas

| Parámetro | Descripción | Tipo de Dato | Obligatorio | Rango |
| --- | --- | --- | --- | --- |
| `imagen` | La imagen o máscara de entrada que se va a invertir | IMAGE o MASK | Sí | - |
| `método_volteo` | La dirección de inversión a aplicar (predeterminado: "x-axis: vertically") | STRING | Sí | "x-axis: vertically"<br>"y-axis: horizontally" |

## Salidas

| Nombre de Salida | Descripción | Tipo de Dato |
| --- | --- | --- |
| `flipped` | La imagen o máscara de salida invertida | IMAGE o MASK |

> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/es.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
