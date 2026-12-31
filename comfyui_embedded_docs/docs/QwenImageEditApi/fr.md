# Qwen Image 3 Édition

Ce nœud utilise les modèles Qwen-Image 3.5 et 3.0 pour modifier ou combiner des images de référence guidées par un prompt textuel. Les modèles 3.0 acceptent jusqu'à 3 images de référence, tandis que `qwen-image-3.5` en accepte jusqu'à 10 et ajoute un `mode` d'édition. Vous sélectionnez un modèle, fournissez le prompt et les images de référence, et le nœud renvoie une ou plusieurs images générées.

## Entrées

### Entrées communes

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `modèle` | Modèle à utiliser. Cette sélection inclut également le prompt textuel, les entrées d'images de référence et les options propres au modèle, telles qu'un prompt négatif facultatif. | DYNAMIC_COMBO | Oui | "qwen-image-3.5"<br>"qwen-image-3.0-pro"<br>"qwen-image-3.0" |
| `taille` | Résolution de sortie. "match input" réutilise la taille de la première image de référence, "auto" laisse le modèle choisir une taille ayant le même rapport d'aspect, "custom" définit une largeur et une hauteur explicites. | DYNAMIC_COMBO | Oui | "match input"<br>"auto"<br>"custom" |
| `n` | Nombre d'images à générer, renvoyées sous forme de lot. (par défaut : 1) | INT | Non | 1 à 6 |
| `graine` | Graine à utiliser pour la génération. (par défaut : 42) | INT | Non | 0 à 2147483647 |
| `extension de prompt` | Indique s'il faut améliorer le prompt avec l'aide de l'IA. (par défaut : True) | BOOLEAN | Non | True<br>False |
| `filigrane` | Indique s'il faut ajouter un filigrane généré par IA au résultat. (par défaut : False) | BOOLEAN | Non | True<br>False |

### Entrées qwen-image-3.5

Affiché lorsque le modèle `qwen-image-3.5` est sélectionné.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `images` | Emplacement extensible : connectez 1 à 10 images de référence (`image_1` à `image_10`). Faites-y référence dans le prompt sous la forme @Image1, @Image2, etc., numérotées dans l'ordre des entrées ; une entrée en lot compte une fois par image. | IMAGE | Oui | 1 à 10 |
| `prompt` | Instructions d'édition. Prend en charge l'anglais et le chinois, ainsi que les références de style @Image1 aux images d'entrée. (par défaut : "") | STRING | Oui | - |
| `mode` | Mode d'édition (par défaut : "standard"). `"standard"` effectue une édition normale. `"consistent"` tente de conserver inchangé tout ce qui se trouve en dehors de la modification demandée et ne peut pas supprimer l'arrière-plan ; avec plusieurs images, le prompt décide laquelle est modifiée, et lorsque `prompt_extend` est désactivé, c'est toujours la première image. `"transparent"` renvoie une image avec un canal alpha. | COMBO | Oui | `"standard"`<br>`"consistent"`<br>`"transparent"` |

### Entrées qwen-image-3.0-pro et qwen-image-3.0

Les deux modèles partagent les mêmes sous-paramètres.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Instructions d'édition. Prend en charge l'anglais et le chinois, ainsi que les références de style @Image1 aux images d'entrée. (par défaut : "") | STRING | Oui | - |
| `negative_prompt` | Prompt négatif décrivant ce qu'il faut éviter. (par défaut : "") | STRING | Non | - |

### Entrées de référence (qwen-image-3.0-pro et qwen-image-3.0)

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `images` | Emplacement extensible : connectez 1 à 3 images de référence (`image_1`, `image_2`, `image_3`). Faites-y référence dans le prompt sous la forme @Image1, @Image2, @Image3, numérotées dans l'ordre des entrées ; une entrée en lot compte une fois par image. | IMAGE | Oui | 1 à 3 |

### Entrées de taille personnalisée

Affiché lorsque `size` est défini sur "custom".

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `width` | Largeur de sortie. La surface totale en pixels doit être comprise entre 512x512 et 2448x2448 ; n'importe quel rapport d'aspect dans cette surface convient. (par défaut : 1024) | INT | Oui (lorsque `size` est "custom") | 256 à 2560, pas 16 |
| `height` | Hauteur de sortie. La surface totale en pixels doit être comprise entre 512x512 et 2448x2448 ; n'importe quel rapport d'aspect dans cette surface convient. (par défaut : 1024) | INT | Oui (lorsque `size` est "custom") | 256 à 2560, pas 16 |

### Contraintes

- Le prompt textuel est obligatoire et doit contenir au moins un caractère.
- Le nombre maximal d'images de référence dépend du modèle : 3 pour `qwen-image-3.0-pro` et `qwen-image-3.0`, 10 pour `qwen-image-3.5`. Une erreur est levée si davantage d'images sont fournies (une entrée en lot compte une fois par image).
- Lorsque `size` est défini sur "custom", des valeurs explicites de largeur et de hauteur doivent être fournies et sont validées : la surface totale en pixels doit être comprise entre 262,144 (512x512) et 5,992,704 (2448x2448) pixels, et le rapport d'aspect doit être compris entre 1:8 et 8:1.
- Lorsque `size` est défini sur "match input", au moins une image de référence est requise, car les dimensions de la première image de référence sont utilisées ; ces dimensions sont mises à l'échelle pour tenir dans la surface et la plage de rapports d'aspect prises en charge.
- Lorsque `size` est défini sur "auto", le modèle choisit la taille de sortie (1.9-4.2 mégapixels) tout en préservant le rapport d'aspect de l'entrée.
- Les références dans le prompt utilisent @Image1, @Image2, etc., numérotées dans l'ordre des entrées ; une référence à un index supérieur au nombre d'images connectées déclenche une erreur. Les balises ne sont reconnues qu'aux frontières de mots, de sorte que des adresses comme user@image1.com restent inchangées.
- Avec `qwen-image-3.5`, chaque image de référence est envoyée sous forme de fichier en conservant son canal alpha : l'image est réduite pour tenir dans 2448x2448 pixels au format PNG, puis dans 2048x2048 pixels au format PNG, puis dans 2048x2048 pixels au format WebP, en utilisant la première forme respectant la limite de 10 Mo de l'API. Les modèles 3.0 envoient chaque image sous forme d'URI de données en ligne, réduite à 2048x2048 pixels au maximum et ré-encodée en JPEG si le PNG dépasse la limite de taille de l'API.
- Avec `qwen-image-3.5`, `mode` sélectionne le comportement d'édition : "standard" effectue une édition normale ; "consistent" tente de conserver inchangé tout ce qui se trouve en dehors de la modification demandée et ne peut pas supprimer l'arrière-plan (les images de référence possédant un canal alpha sont d'abord aplaties sur du blanc, et avec plusieurs images le prompt décide laquelle est modifiée, ou la première image lorsque `prompt_extend` est désactivé) ; "transparent" renvoie une image avec un canal alpha et envoie le prompt accompagné d'une instruction finale demandant un arrière-plan transparent.

## Sorties

| Nom de sortie | Description | Type de données |
|---------------|-------------|-----------------|
| `IMAGE` | L'image ou les images générées, renvoyées sous forme de lot. Jusqu'à `n` images sont renvoyées. | IMAGE |

> Cette documentation a été générée par IA. Si vous trouvez des erreurs ou avez des suggestions d'amélioration, n'hésitez pas à contribuer ! [Modifier sur GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/QwenImageEditApi/fr.md)

---
**Source fingerprint (SHA-256):** `070635495e3545d339a1cbd0b2e6f0c4ef4af22d26175778ae9e120fb30f549d`
