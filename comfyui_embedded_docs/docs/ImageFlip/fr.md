# Retournement d'image

Le nœud ImageFlip retourne les images ou les masques le long de différents axes. Il peut retourner une image ou un masque verticalement le long de l'axe x ou horizontalement le long de l'axe y. Si l'entrée est un masque, un masque est renvoyé. Le nœud utilise les opérations torch.flip pour effectuer le retournement en fonction de la méthode sélectionnée.

## Entrées

| Paramètre | Description | Type de données | Requis | Plage |
| --- | --- | --- | --- | --- |
| `image` | L'image ou le masque d'entrée à retourner | IMAGE ou MASK | Oui | - |
| `méthode_de_retournement` | La direction de retournement à appliquer (par défaut : "x-axis: vertically") | STRING | Oui | "x-axis: vertically"<br>"y-axis: horizontally" |

## Sorties

| Nom de sortie | Description | Type de données |
| --- | --- | --- |
| `flipped` | L'image ou le masque retourné en sortie | IMAGE ou MASK |

> Cette documentation a été générée par IA. Si vous trouvez des erreurs ou avez des suggestions d'amélioration, n'hésitez pas à contribuer ! [Modifier sur GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/fr.md)

---
**Source fingerprint (SHA-256):** `4d05f40e5198c221859d3cfb7b61c6ffdf8a240134a66295fde0d3d05ac30554`
