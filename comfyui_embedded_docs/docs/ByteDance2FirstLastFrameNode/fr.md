# ByteDance Seedance 2.6 : première-dernière image vers vidéo

Ce nœud génère une vidéo à partir d'une image de première frame requise et d'une image de dernière frame optionnelle en utilisant les modèles ByteDance Seedance. Vous décrivez la vidéo avec un prompt textuel ; la première frame guide le début de la vidéo et la dernière frame guide la fin. Il prend en charge Seedance 2.6, Seedance 2.5 et la famille Seedance 2.0 (Seedance 2.0, Seedance 2.0 Fast et Seedance 2.0 Mini). La sélection du modèle `Seedance 2.5 Draft` génère à la place un aperçu rapide en 480p ; connectez le `draft_task_id` résultant au nœud ByteDance Seedance 2.5 Draft to Final Video pour générer la version finale en 1080p ou 4k.

## Entrées

### Entrées communes

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `modèle` | Seedance 2.6 pour le modèle le plus récent, vidéos de 720p à 4k jusqu'à 30 secondes ; Seedance 2.6 Flash pour des vidéos 720p et 1080p à coût réduit jusqu'à 30 secondes ; Seedance 2.5 pour des vidéos de 480p à 4k jusqu'à 30 secondes ; Seedance 2.5 Draft pour un aperçu rapide en 480p dont la sortie `draft_task_id` génère la version finale en 1080p ou 4k dans le nœud ByteDance Seedance 2.5 Draft to Final Video ; Seedance 2.5 Flash pour des vidéos 480p et 720p jusqu'à 30 secondes ; Seedance 2.0 pour une qualité maximale et la 4k ; Fast pour une optimisation de la vitesse ; Mini pour la génération la plus rapide et la moins coûteuse. La sélection d'un modèle révèle les entrées spécifiques au modèle ci-dessous. | DYNAMIC_COMBO | Oui | `"Seedance 2.6"`<br>`"Seedance 2.6 Flash"`<br>`"Seedance 2.5"`<br>`"Seedance 2.5 Draft"`<br>`"Seedance 2.5 Flash"`<br>`"Seedance 2.0"`<br>`"Seedance 2.0 Fast"`<br>`"Seedance 2.0 Mini"` |
| `première image` | Image de première frame pour la vidéo. | IMAGE | Non | - |
| `dernière image` | Image de dernière frame pour la vidéo. | IMAGE | Non | - |
| `first_frame_asset_id` | asset_id Seedance à utiliser comme première frame. Mutuellement exclusif avec l'entrée d'image `first_frame`. La valeur par défaut est une chaîne vide. | STRING | Non | - |
| `last_frame_asset_id` | asset_id Seedance à utiliser comme dernière frame. Mutuellement exclusif avec l'entrée d'image `last_frame`. La valeur par défaut est une chaîne vide. | STRING | Non | - |
| `seed` | La seed contrôle si le nœud doit être réexécuté ; les résultats sont non déterministes quel que soit la seed. La valeur par défaut est 0. | INT | Oui | 0 à 2147483647 |
| `filigrane` | Indique si un filigrane doit être ajouté à la vidéo. La valeur par défaut est False. | BOOLEAN | Oui | False<br>True |

### Entrées Seedance 2.6

Ces entrées apparaissent lorsque `Seedance 2.6` est sélectionné.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération de vidéo. Placez les lignes parlées entre guillemets doubles pour orienter le dialogue généré. | STRING | Oui | - |
| `resolution` | Résolution de la vidéo de sortie. Utilisez la valeur exacte en minuscules `"4k"` pour générer en 4k. La valeur par défaut est 720p. | COMBO | Oui | `"720p"`<br>`"1080p"`<br>`"4k"` |
| `duration` | Durée de la vidéo de sortie en secondes (4 à 30). La valeur par défaut est 5. | INT | Oui | 4 à 30 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. La valeur par défaut est True. | BOOLEAN | Oui | False<br>True |
| `output_format` | Format de conteneur de la vidéo de sortie. La valeur par défaut est mp4. | COMBO | Oui | `"mp4"` |

### Entrées Seedance 2.6 Flash

Ces entrées apparaissent lorsque `Seedance 2.6 Flash` est sélectionné.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération de vidéo. Placez les lignes parlées entre guillemets doubles pour orienter le dialogue généré. | STRING | Oui | - |
| `resolution` | Résolution de la vidéo de sortie. (par défaut : `"720p"`) | COMBO | Oui | `"720p"`<br>`"1080p"` |
| `duration` | Durée de la vidéo de sortie en secondes (4 à 30). La valeur par défaut est 5. | INT | Oui | 4 à 30 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. La valeur par défaut est True. | BOOLEAN | Oui | False<br>True |
| `output_format` | Format de conteneur de la vidéo de sortie. La valeur par défaut est mp4. | COMBO | Oui | `"mp4"` |

### Entrées Seedance 2.5

Ces entrées apparaissent lorsque `Seedance 2.5` est sélectionné.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération de vidéo. Placez les lignes parlées entre guillemets doubles pour orienter le dialogue généré. | STRING | Oui | - |
| `resolution` | Résolution de la vidéo de sortie. La valeur par défaut est 720p. Utilisez la valeur exacte en minuscules `"4k"` pour générer en 4k. Le modèle Seedance 2.5 Draft ne génère qu'en 480p ; pour obtenir la 4k, générez la version finale du draft avec le nœud ByteDance Seedance 2.5 Draft to Final Video et définissez la `resolution` de ce nœud sur `"4k"` (sa valeur par défaut est `"1080p"`). Si vous réexécutez le Draft, définissez d'abord son contrôle de seed sur fixe (ou collez le `draft_task_id` du draft que vous avez vérifié dans ce nœud) ; sinon, la réexécution crée un nouveau draft et la version finale ne correspondra pas à celle que vous avez vérifiée. | COMBO | Oui | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `duration` | Durée de la vidéo de sortie en secondes (4 à 30). La valeur par défaut est 5. | INT | Oui | 4 à 30 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. La valeur par défaut est True. | BOOLEAN | Oui | False<br>True |
| `output_format` | Format de conteneur de la vidéo de sortie. La valeur par défaut est mp4. | COMBO | Oui | `"mp4"` |

### Entrées Seedance 2.5 Draft

Ces entrées apparaissent lorsque `Seedance 2.5 Draft` est sélectionné. L'ensemble des paramètres correspond à Seedance 2.5 ci-dessus, excepté que `resolution` n'offre que `"480p"` (par défaut `"480p"`).

### Entrées Seedance 2.5 Flash

Ces entrées apparaissent lorsque `Seedance 2.5 Flash` est sélectionné.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération de vidéo. Placez les lignes parlées entre guillemets doubles pour orienter le dialogue généré. | STRING | Oui | - |
| `resolution` | Résolution de la vidéo de sortie. (par défaut : `"720p"`) | COMBO | Oui | `"480p"`<br>`"720p"` |
| `duration` | Durée de la vidéo de sortie en secondes (4 à 30). La valeur par défaut est 5. | INT | Oui | 4 à 30 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. La valeur par défaut est True. | BOOLEAN | Oui | False<br>True |
| `output_format` | Format de conteneur de la vidéo de sortie. La valeur par défaut est mp4. | COMBO | Oui | `"mp4"` |

### Entrées Seedance 2.0

Ces entrées apparaissent lorsque `Seedance 2.0` est sélectionné.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération de vidéo. | STRING | Oui | - |
| `resolution` | Résolution de la vidéo de sortie. | COMBO | Oui | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Rapport d'aspect de la vidéo de sortie. La valeur par défaut est `adaptive`, qui utilise le rapport pris en charge le plus proche du rapport d'aspect de l'image d'entrée. | COMBO | Oui | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Durée de la vidéo de sortie en secondes (4 à 15). La valeur par défaut est 7. | INT | Oui | 4 à 15 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. La valeur par défaut est True. | BOOLEAN | Oui | False<br>True |

### Entrées Seedance 2.0 Fast et Seedance 2.0 Mini

Partagées par `Seedance 2.0 Fast` et `Seedance 2.0 Mini`.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération de vidéo. | STRING | Oui | - |
| `resolution` | Résolution de la vidéo de sortie. | COMBO | Oui | `"480p"`<br>`"720p"` |
| `ratio` | Rapport d'aspect de la vidéo de sortie. La valeur par défaut est `adaptive`, qui utilise le rapport pris en charge le plus proche du rapport d'aspect de l'image d'entrée. | COMBO | Oui | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Durée de la vidéo de sortie en secondes (4 à 15). La valeur par défaut est 7. | INT | Oui | 4 à 15 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. La valeur par défaut est True. | BOOLEAN | Oui | False<br>True |

**Contraintes de paramètres**

- Vous devez fournir la première frame soit sous forme d'image `first_frame`, soit sous forme de `first_frame_asset_id`. Fournir les deux génère une erreur ; n'en fournir aucun génère également une erreur.
- Les entrées `last_frame` et `last_frame_asset_id` sont optionnelles, mais vous ne pouvez pas fournir les deux pour la même frame.
- Les ID d'asset doivent référencer des assets Seedance Image existants et actifs.
- L'entrée `prompt` est requise et ne peut pas être vide.
- Chaque exécution renvoie son ID de tâche sous la forme `draft_task_id`, mais seul l'ID d'une exécution `Seedance 2.5 Draft` peut être généré par le nœud ByteDance Seedance 2.5 Draft to Final Video. Avec tout autre modèle, la sortie doit être laissée non connectée, sinon l'exécution échoue.
- Avec `Seedance 2.6`, `Seedance 2.6 Flash`, `Seedance 2.5` et `Seedance 2.5 Flash`, le rapport d'aspect de sortie est toujours adaptatif et suit le rapport d'aspect de la première frame elle-même, donc aucune entrée `ratio` n'est affichée.
- Avec les modèles de la famille Seedance 2.0 et les images de frame locales, les images sont recadrées au centre et redimensionnées à la résolution et au rapport de sortie cibles avant la génération. Lorsque `ratio` est `adaptive`, le rapport pris en charge le plus proche de l'image d'entrée est utilisé.
- Les images de frame locales sont validées pour le rapport d'aspect et les dimensions pris en charge ; les images surdimensionnées sont réduites.

## Sorties

| Nom de sortie | Description | Type de données |
|---------------|-------------|-----------------|
| `output` | La vidéo générée. | VIDEO |
| `draft_task_id` | ID de tâche renvoyé par l'exécution. Seule une exécution `Seedance 2.5 Draft` produit un draft que le nœud ByteDance Seedance 2.5 Draft to Final Video peut générer ; avec tout autre modèle, la sortie doit être laissée non connectée, sinon l'exécution échoue. | STRING |

> Cette documentation a été générée par IA. Si vous trouvez des erreurs ou avez des suggestions d'amélioration, n'hésitez pas à contribuer ! [Modifier sur GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2FirstLastFrameNode/fr.md)

---
**Source fingerprint (SHA-256):** `4b21af2dbf4291c1eea8f362aae900fa1fd740460e396a41ea446fa46bc60303`
