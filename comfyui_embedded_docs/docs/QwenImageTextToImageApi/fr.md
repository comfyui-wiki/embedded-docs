# Qwen Image 3 Texte vers Image

Qwen Image 3 Text to Image génère une ou plusieurs images à partir d'un prompt textuel en utilisant les modèles Qwen-Image 3.5 et 3.0. Vous sélectionnez un modèle et fournissez un prompt, et le nœud renvoie les images générées sous forme de lot.

## Entrées

### Entrées communes

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `modèle` | Modèle à utiliser (par défaut : "qwen-image-3.0-pro"). Ce sélecteur composite fournit également le prompt, la largeur et la hauteur spécifiques au modèle ; `qwen-image-3.5` ajoute une option d'arrière-plan et ne dispose pas de prompt négatif. | DYNAMIC_COMBO | Oui | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `n` | Nombre d'images à générer, renvoyées sous forme de lot (par défaut : 1). | INT | Non | 1 à 6 |
| `graine` | Graine à utiliser pour la génération (par défaut : 42). Peut être configurée pour se mettre à jour automatiquement après chaque génération. | INT | Non | 0 à 2147483647 |
| `extension de prompt` | Indique s'il faut améliorer le prompt à l'aide de l'IA (par défaut : true). Option avancée. | BOOLEAN | Non | true<br>false |
| `filigrane` | Indique s'il faut ajouter un filigrane généré par IA au résultat (par défaut : false). Option avancée. | BOOLEAN | Non | true<br>false |

### Entrées qwen-image-3.5

Affiché lorsque le modèle `qwen-image-3.5` est sélectionné.

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `prompt` | Prompt décrivant l'image. Prend en charge l'anglais et le chinois. Doit contenir au moins 1 caractère. | STRING | Oui | Texte libre |
| `background` | Gestion de l'arrière-plan (par défaut : "auto"). `"transparent"` renvoie une image avec un canal alpha et fonctionne au mieux lorsque le prompt décrit un sujet isolé ; `"auto"` suit le prompt. | COMBO | Oui | `"auto"`<br>`"transparent"` |
| `width` | La surface totale en pixels doit être comprise entre 512x512 et 2560x2560 ; tout rapport d'aspect dans cette surface convient. (par défaut : 1024) | INT | Non | 256 à 2560 (pas 16) |
| `height` | La surface totale en pixels doit être comprise entre 512x512 et 2560x2560 ; tout rapport d'aspect dans cette surface convient. (par défaut : 1024) | INT | Non | 256 à 2560 (pas 16) |

### Entrées qwen-image-3.0-pro et qwen-image-3.0

Partagé entre qwen-image-3.0-pro et qwen-image-3.0.

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `prompt` | Prompt décrivant l'image. Prend en charge l'anglais et le chinois. Doit contenir au moins 1 caractère. | STRING | Oui | Texte libre |
| `negative_prompt` | Prompt négatif décrivant ce qu'il faut éviter (par défaut : ""). | STRING | Non | Texte libre |
| `width` | La surface totale en pixels doit être comprise entre 512x512 et 2560x2560 ; tout rapport d'aspect dans cette surface convient. (par défaut : 1024) | INT | Non | 256 à 2560 (pas 16) |
| `height` | La surface totale en pixels doit être comprise entre 512x512 et 2560x2560 ; tout rapport d'aspect dans cette surface convient. (par défaut : 1024) | INT | Non | 256 à 2560 (pas 16) |

Remarque : l'entrée `model` est un sélecteur composite comportant les sous-champs `model` (ID du modèle), `prompt` (obligatoire, doit contenir au moins 1 caractère), `negative_prompt` (facultatif, modèles 3.0 uniquement), `background` (`qwen-image-3.5` uniquement), `width` et `height`. La surface combinée en pixels de `width` et `height` doit être comprise entre 262 144 pixels (512x512) et 6 553 600 pixels (2560x2560), et le rapport d'aspect doit rester entre 1:8 et 8:1. Lorsque `background` vaut "transparent", le prompt est envoyé avec une instruction finale demandant un arrière-plan transparent et l'image est demandée en RGBA.

## Sorties

| Nom de sortie | Description | Type de données |
|---------------|-------------|-----------------|
| `image` | L'image ou les images générées, renvoyées sous forme de lot. | IMAGE |

> Cette documentation a été générée par IA. Si vous trouvez des erreurs ou avez des suggestions d'amélioration, n'hésitez pas à contribuer ! [Modifier sur GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageTextToImageApi/fr.md)

---
**Source fingerprint (SHA-256):** `47459c09cb46f262de0cf4ad452c7ce30faf145ccb906d5eacd0cb9d50be282e`
