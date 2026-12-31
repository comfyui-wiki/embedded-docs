# Invertir Imagen/Máscara

El nodo `ImageInvert` invierte los colores de una imagen o los valores de una máscara, transformando cada píxel en su valor complementario. Para una imagen, cada color se reemplaza por su color complementario en el círculo cromático, lo que es útil para crear imágenes en negativo o efectos visuales. Para una máscara, cada valor se reemplaza por su inverso (1 menos el valor); si la entrada es una máscara, se devuelve una máscara.

## Entradas

| Parámetro | Descripción | Tipo de Dato |
| --- | --- | --- |
| `imagen` | La imagen o máscara de entrada que se va a invertir. Si se conecta una imagen con canal alfa, el canal alfa se mantiene sin cambios. | `IMAGE o MASK` |

## Salidas

| Parámetro | Descripción | Tipo de Dato |
| --- | --- | --- |
| `inverted` | La imagen o máscara invertida. | `IMAGE o MASK` |

> Esta documentación fue generada por IA. Si encuentra algún error o tiene sugerencias de mejora, ¡no dude en contribuir! [Editar en GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageInvert/es.md)
