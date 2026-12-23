# ByteDance Seedance 2.6 : texte vers vidéo

Ce nœud génère une vidéo à partir d’un prompt texte en utilisant les modèles Seedance 2.6, 2.5 ou 2.0 de ByteDance. Il envoie le prompt au modèle sélectionné, attend la fin du traitement de la vidéo et renvoie le fichier vidéo résultant. La sélection du modèle `Seedance 2.5 Draft` produit à la place un aperçu 480p rapide ; connectez le `draft_task_id` résultant au nœud ByteDance Seedance 2.5 Draft to Final Video pour générer le rendu final 1080p ou 4k.

## Entrées

### Entrées communes

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `modèle` | Le modèle Seedance à utiliser pour la génération vidéo. Seedance 2.6 est le modèle le plus récent, prenant en charge les vidéos de 720p à 4k jusqu’à 30 secondes et une sortie mp4 ; Seedance 2.6 Flash est destiné aux vidéos 720p et 1080p à coût réduit jusqu’à 30 secondes ; Seedance 2.5 prend en charge les vidéos de 480p à 4k jusqu’à 30 secondes et une sortie mp4 ; Seedance 2.5 Draft produit un aperçu 480p rapide dont la sortie `draft_task_id` permet le rendu final 1080p ou 4k dans le nœud ByteDance Seedance 2.5 Draft to Final Video ; Seedance 2.5 Flash est destiné aux vidéos 480p et 720p jusqu’à 30 secondes ; Seedance 2.0 est destiné à une qualité maximale et à la 4k ; Seedance 2.0 Fast est destiné à l’optimisation de la vitesse ; Seedance 2.0 Mini est destiné à la génération la plus rapide et la moins coûteuse. La sélection d’un modèle révèle des entrées supplémentaires pour le prompt, la résolution, le ratio d’aspect, la durée et la génération audio. | DYNAMIC_COMBO | Oui | `"Seedance 2.6"`<br>`"Seedance 2.6 Flash"`<br>`"Seedance 2.5"`<br>`"Seedance 2.5 Draft"`<br>`"Seedance 2.5 Flash"`<br>`"Seedance 2.0"`<br>`"Seedance 2.0 Fast"`<br>`"Seedance 2.0 Mini"` |
| `seed` | Contrôle si le nœud doit s’exécuter à nouveau ; les résultats ne sont pas déterministes quel que soit le seed. (par défaut : 0) | INT | Non | 0 à 2147483647 |
| `filigrane` | Indique s’il faut ajouter un filigrane à la vidéo. (par défaut : False) Il s’agit d’un paramètre avancé. | BOOLEAN | Non | True / False |

### Entrées Seedance 2.6

Ces entrées apparaissent lorsque `Seedance 2.6` est sélectionné.

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `prompt` | Prompt texte pour la génération vidéo. Placez les répliques parlées entre guillemets doubles pour orienter le dialogue généré. | STRING | Oui | — |
| `resolution` | Résolution de la vidéo de sortie. Utilisez la valeur exacte en minuscules `"4k"` pour effectuer un rendu en 4k. (par défaut : `"720p"`) | COMBO | Oui | `"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Ratio d’aspect de la vidéo de sortie. (par défaut : `"16:9"`) | COMBO | Oui | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Durée de la vidéo de sortie en secondes. (par défaut : 5) | INT | Oui | 4 à 30 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. (par défaut : True) | BOOLEAN | Oui | True / False |
| `output_format` | Format de conteneur de la vidéo de sortie. (par défaut : `"mp4"`) | COMBO | Oui | `"mp4"` |

### Entrées Seedance 2.6 Flash

Ces entrées apparaissent lorsque `Seedance 2.6 Flash` est sélectionné.

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `prompt` | Prompt texte pour la génération vidéo. Placez les répliques parlées entre guillemets doubles pour orienter le dialogue généré. | STRING | Oui | — |
| `resolution` | Résolution de la vidéo de sortie. (par défaut : `"720p"`) | COMBO | Oui | `"720p"`<br>`"1080p"` |
| `ratio` | Ratio d’aspect de la vidéo de sortie. (par défaut : `"16:9"`) | COMBO | Oui | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Durée de la vidéo de sortie en secondes. (par défaut : 5) | INT | Oui | 4 à 30 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. (par défaut : True) | BOOLEAN | Oui | True / False |
| `output_format` | Format de conteneur de la vidéo de sortie. (par défaut : `"mp4"`) | COMBO | Oui | `"mp4"` |

### Entrées Seedance 2.5

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `prompt` | Prompt texte pour la génération vidéo. Placez les répliques parlées entre guillemets doubles pour orienter le dialogue généré. | STRING | Oui | — |
| `resolution` | Résolution de la vidéo de sortie. Utilisez la valeur exacte en minuscules `"4k"` pour effectuer un rendu en 4k. Le modèle Seedance 2.5 Draft ne produit que du 480p ; pour obtenir du 4k, effectuez le rendu final du brouillon avec le nœud ByteDance Seedance 2.5 Draft to Final Video et définissez le champ `resolution` de ce nœud sur `"4k"` (sa valeur par défaut est `"1080p"`). Si vous relancez le Draft, définissez d’abord son contrôle de seed sur fixe (ou collez le `draft_task_id` du brouillon que vous avez examiné dans ce nœud) ; sinon, la relance crée un nouveau brouillon et le final ne correspondra pas à celui que vous avez examiné. (par défaut : `"720p"`) | COMBO | Oui | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Ratio d’aspect de la vidéo de sortie. (par défaut : `"16:9"`) | COMBO | Oui | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Durée de la vidéo de sortie en secondes. (par défaut : 5) | INT | Oui | 4 à 30 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. (par défaut : True) | BOOLEAN | Oui | True / False |
| `output_format` | Format de conteneur de la vidéo de sortie. (par défaut : `"mp4"`) | COMBO | Oui | `"mp4"` |

### Entrées Seedance 2.5 Draft

Ces entrées apparaissent lorsque `Seedance 2.5 Draft` est sélectionné. L’ensemble des paramètres correspond à celui de Seedance 2.5 ci-dessus, sauf que `resolution` ne propose que `"480p"` (par défaut `"480p"`).

### Entrées Seedance 2.5 Flash

Ces entrées apparaissent lorsque `Seedance 2.5 Flash` est sélectionné.

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `prompt` | Prompt texte pour la génération vidéo. Placez les répliques parlées entre guillemets doubles pour orienter le dialogue généré. | STRING | Oui | — |
| `resolution` | Résolution de la vidéo de sortie. (par défaut : `"720p"`) | COMBO | Oui | `"480p"`<br>`"720p"` |
| `ratio` | Ratio d’aspect de la vidéo de sortie. (par défaut : `"16:9"`) | COMBO | Oui | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Durée de la vidéo de sortie en secondes. (par défaut : 5) | INT | Oui | 4 à 30 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. (par défaut : True) | BOOLEAN | Oui | True / False |
| `output_format` | Format de conteneur de la vidéo de sortie. (par défaut : `"mp4"`) | COMBO | Oui | `"mp4"` |

### Entrées Seedance 2.0

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `prompt` | Prompt texte pour la génération vidéo. | STRING | Oui | — |
| `resolution` | Résolution de la vidéo de sortie. | COMBO | Oui | `"480p"`<br>`"720p"`<br>`"1080p"`<br>`"4k"` |
| `ratio` | Ratio d’aspect de la vidéo de sortie. (par défaut : `"16:9"`) | COMBO | Oui | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Durée de la vidéo de sortie en secondes. (par défaut : 7) | INT | Oui | 4 à 15 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. (par défaut : True) | BOOLEAN | Oui | True / False |

### Entrées Seedance 2.0 Fast et Seedance 2.0 Mini

Partagées par Seedance 2.0 Fast et Seedance 2.0 Mini ; les deux modèles exposent les mêmes paramètres.

| Paramètre | Description | Type de données | Obligatoire | Plage |
|-----------|-------------|-----------------|-------------|-------|
| `prompt` | Prompt texte pour la génération vidéo. | STRING | Oui | — |
| `resolution` | Résolution de la vidéo de sortie. | COMBO | Oui | `"480p"`<br>`"720p"` |
| `ratio` | Ratio d’aspect de la vidéo de sortie. (par défaut : `"16:9"`) | COMBO | Oui | `"16:9"`<br>`"4:3"`<br>`"1:1"`<br>`"3:4"`<br>`"9:16"`<br>`"21:9"`<br>`"adaptive"` |
| `duration` | Durée de la vidéo de sortie en secondes. (par défaut : 7) | INT | Oui | 4 à 15 |
| `generate_audio` | Activer la génération audio pour la vidéo de sortie. (par défaut : True) | BOOLEAN | Oui | True / False |

**Remarque :** Le sélecteur `model` est dynamique ; les entrées affichées dans chaque section de modèle apparaissent lorsque ce modèle est sélectionné. Le prompt doit comporter au moins 1 caractère après suppression des espaces. Les limites de résolution et de durée dépendent du modèle sélectionné : Seedance 2.5 prend en charge 480p/720p/1080p/4k et 4 à 30 secondes, Seedance 2.0 prend en charge 480p/720p/1080p/4k et 4 à 15 secondes, et Seedance 2.0 Fast ainsi que Seedance 2.0 Mini ne prennent en charge que 480p/720p et 4 à 15 secondes ; Seedance 2.5 Draft ne prend en charge que 480p et 4 à 30 secondes. Seedance 2.5 Flash prend en charge 480p/720p et 4 à 30 secondes. Seedance 2.6 prend en charge 720p/1080p/4k et 4 à 30 secondes. Seedance 2.6 Flash prend en charge 720p/1080p et 4 à 30 secondes. Chaque exécution renvoie son ID de tâche sous la forme `draft_task_id`, mais seul l’ID d’une exécution `Seedance 2.5 Draft` peut être rendu par le nœud ByteDance Seedance 2.5 Draft to Final Video ; ainsi, avec tout autre modèle, la sortie doit rester non connectée, sinon l’exécution échoue. La valeur `seed` contrôle uniquement si le nœud s’exécute à nouveau ; elle ne rend pas les résultats déterministes.

## Sorties

| Nom de sortie | Description | Type de données |
|---------------|-------------|-----------------|
| `video` | Le fichier vidéo généré. | VIDEO |
| `draft_task_id` | ID de tâche renvoyé par l’exécution. Seule une exécution `Seedance 2.5 Draft` produit un brouillon que le nœud ByteDance Seedance 2.5 Draft to Final Video peut rendre ; avec tout autre modèle, la sortie doit rester non connectée, sinon l’exécution échoue. | STRING |

> Cette documentation a été générée par IA. Si vous trouvez des erreurs ou avez des suggestions d'amélioration, n'hésitez pas à contribuer ! [Modifier sur GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2TextToVideoNode/fr.md)

---
**Source fingerprint (SHA-256):** `642d6e52163473566b9013804d026d3fc2e435aa870532923c5ab684e0fc9f62`
