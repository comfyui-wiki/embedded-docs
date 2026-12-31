# Inverser l'image/le masque

Le nœud `ImageInvert` inverse les couleurs d'une image ou les valeurs d'un masque, en transformant chaque pixel en sa valeur complémentaire. Pour une image, chaque couleur est remplacée par sa couleur complémentaire sur le cercle chromatique, ce qui est utile pour créer des images négatives ou des effets visuels. Pour un masque, chaque valeur est remplacée par son inverse (1 moins la valeur) ; si l'entrée est un masque, un masque est renvoyé.

## Entrées

| Paramètre | Description | Type de données |
| --- | --- | --- |
| `image` | L'image ou le masque d'entrée à inverser. Lorsqu'une image avec canal alpha est connectée, le canal alpha reste inchangé. | `IMAGE ou MASK` |

## Sorties

| Paramètre | Description | Type de données |
| --- | --- | --- |
| `inverted` | L'image ou le masque inversé. | `IMAGE ou MASK` |

> Cette documentation a été générée par IA. Si vous trouvez des erreurs ou avez des suggestions d'amélioration, n'hésitez pas à contribuer ! [Modifier sur GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageInvert/fr.md)
