# ByteDance Seedance 2.6 : référence vers vidéo

ByteDance Seedance 2.5 Reference to Video génère, modifie ou étend des vidéos à l'aide des modèles ByteDance Seedance (Seedance 2.6, 2.5, 2.5 Draft, 2.0, 2.0 Fast et 2.0 Mini), guidés par un prompt textuel et éventuellement par des images, vidéos, audios de référence ou des actifs de bibliothèque déjà téléversés. Il téléverse les références, soumet une tâche de génération, attend la fin de l'exécution et renvoie le fichier vidéo terminé. La sélection de `Seedance 2.5 Draft` produit à la place un aperçu rapide en 480p ; connectez le `draft_task_id` résultant au nœud ByteDance Seedance 2.5 Draft to Final Video pour générer le rendu final en 1080p ou 4k.

## Entrées

### Entrées communes

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `model` | Sélecteur de modèle. Seedance 2.6 pour le modèle le plus récent, vidéos de 720p à 4k jusqu'à 30 secondes ; Seedance 2.6 Flash pour des vidéos 720p et 1080p à coût réduit jusqu'à 30 secondes ; Seedance 2.5 pour des vidéos de 480p à 4k jusqu'à 30 secondes ; Seedance 2.5 Draft pour un aperçu rapide en 480p dont la sortie `draft_task_id` génère le rendu final en 1080p ou 4k dans le nœud ByteDance Seedance 2.5 Draft to Final Video ; Seedance 2.5 Flash pour des vidéos 480p et 720p jusqu'à 30 secondes ; Seedance 2.0 pour une qualité maximale et la 4k ; Fast pour l'optimisation de la vitesse ; Mini pour la génération la plus rapide et la moins coûteuse. La sélection d'un modèle modifie les widgets d'entrée affichés ci-dessous. | DYNAMIC_COMBO | Oui | "Seedance 2.6"<br>"Seedance 2.6 Flash"<br>"Seedance 2.5"<br>"Seedance 2.5 Draft"<br>"Seedance 2.5 Flash"<br>"Seedance 2.0"<br>"Seedance 2.0 Fast"<br>"Seedance 2.0 Mini" |
| `seed` | La graine contrôle si le nœud doit s'exécuter à nouveau ; les résultats sont non déterministes quel que soit la graine. Par défaut : 0. | INT | Oui | 0 à 2147483647 |
| `watermark` | Indique s'il faut ajouter un filigrane à la vidéo. Par défaut : False. Paramètre avancé. | BOOLEAN | Oui | true<br>false |

### Entrées Seedance 2.6

Ces entrées apparaissent lorsque `model` est défini sur « Seedance 2.6 ».

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération vidéo. Placez les répliques parlées entre guillemets doubles pour orienter le dialogue généré. Par défaut : chaîne vide. | STRING | Oui | Texte multiligne |
| `resolution` | Résolution de la vidéo de sortie. Par défaut : 720p. Utilisez la valeur exacte en minuscules `"4k"` pour effectuer le rendu en 4k. | COMBO | Oui | "720p"<br>"1080p"<br>"4k" |
| `ratio` | Rapport d'aspect de la vidéo de sortie. Par défaut : 16:9. | COMBO | Oui | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | Durée de la vidéo de sortie en secondes (4-30). Par défaut : 5. | INT | Oui | 4 à 30 |
| `generate_audio` | Active la génération audio pour la vidéo de sortie. Par défaut : True. | BOOLEAN | Oui | true<br>false |
| `task_type` | Que faire avec le média de référence. Toutes les valeurs sauf auto sont validées lors de la soumission de la tâche, de sorte que les paramètres incohérents échouent avant le début de la génération.<br>auto : le modèle déduit la tâche à partir du prompt et des entrées, et les paramètres en conflit avec son interprétation échouent seulement une fois la génération commencée.<br>reference : générer une nouvelle vidéo guidée par les images, vidéos et audios de référence.<br>edit : modifier une vidéo de référence connectée (ajouter, supprimer, remplacer) ; la sortie conserve la durée et le rapport d'aspect propres à la séquence source, et les widgets `duration` et `ratio` sont ignorés.<br>extend : prolonger une vidéo de référence connectée vers l'avant ou l'arrière ; le prompt doit indiquer « extend forward », « extend backward » ou « continue », le rapport d'aspect suit la séquence source, et la sortie contient uniquement le segment nouvellement généré correspondant à la durée définie, pas la séquence source. Par défaut : auto. | COMBO | Oui | "auto"<br>"reference"<br>"edit"<br>"extend" |
| `output_format` | Format de conteneur de la vidéo de sortie. Par défaut : mp4. | COMBO | Oui | "mp4" |

### Entrées Seedance 2.6 Flash

Ces entrées apparaissent lorsque `model` est défini sur « Seedance 2.6 Flash ».

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération vidéo. Placez les répliques parlées entre guillemets doubles pour orienter le dialogue généré. Par défaut : chaîne vide. | STRING | Oui | Texte multiligne |
| `resolution` | Résolution de la vidéo de sortie. (par défaut : `"720p"`) | COMBO | Oui | "720p"<br>"1080p" |
| `ratio` | Rapport d'aspect de la vidéo de sortie. Par défaut : 16:9. | COMBO | Oui | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | Durée de la vidéo de sortie en secondes (4-30). Par défaut : 5. | INT | Oui | 4 à 30 |
| `generate_audio` | Active la génération audio pour la vidéo de sortie. Par défaut : True. | BOOLEAN | Oui | true<br>false |
| `task_type` | Que faire avec le média de référence. Toutes les valeurs sauf auto sont validées lors de la soumission de la tâche, de sorte que les paramètres incohérents échouent avant le début de la génération.<br>auto : le modèle déduit la tâche à partir du prompt et des entrées, et les paramètres en conflit avec son interprétation échouent seulement une fois la génération commencée.<br>reference : générer une nouvelle vidéo guidée par les images, vidéos et audios de référence.<br>edit : modifier une vidéo de référence connectée (ajouter, supprimer, remplacer) ; la sortie conserve la durée et le rapport d'aspect propres à la séquence source, et les widgets `duration` et `ratio` sont ignorés.<br>extend : prolonger une vidéo de référence connectée vers l'avant ou l'arrière ; le prompt doit indiquer « extend forward », « extend backward » ou « continue », le rapport d'aspect suit la séquence source, et la sortie contient uniquement le segment nouvellement généré correspondant à la durée définie, pas la séquence source. Par défaut : auto. | COMBO | Oui | "auto"<br>"reference"<br>"edit"<br>"extend" |
| `output_format` | Format de conteneur de la vidéo de sortie. Par défaut : mp4. | COMBO | Oui | "mp4" |

### Entrées Seedance 2.5

Ces entrées apparaissent lorsque `model` est défini sur « Seedance 2.5 ».

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération vidéo. Placez les répliques parlées entre guillemets doubles pour orienter le dialogue généré. Par défaut : chaîne vide. | STRING | Oui | Texte multiligne |
| `resolution` | Résolution de la vidéo de sortie. Par défaut : 720p. Utilisez la valeur exacte en minuscules `"4k"` pour effectuer le rendu en 4k. Le modèle Seedance 2.5 Draft ne produit que du 480p ; pour obtenir de la 4k, générez le rendu final du brouillon avec le nœud ByteDance Seedance 2.5 Draft to Final Video et définissez le `resolution` de ce nœud sur `"4k"` (sa valeur par défaut est `"1080p"`). Si vous réexécutez le Draft, réglez d'abord son contrôle de graine sur fixe (ou collez le `draft_task_id` du brouillon que vous avez examiné dans ce nœud) ; sinon, la réexécution crée un nouveau brouillon et le rendu final ne correspondra pas à celui que vous avez examiné. | COMBO | Oui | "480p"<br>"720p"<br>"1080p"<br>"4k" |
| `ratio` | Rapport d'aspect de la vidéo de sortie. Par défaut : 16:9. | COMBO | Oui | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | Durée de la vidéo de sortie en secondes (4-30). Par défaut : 5. | INT | Oui | 4 à 30 |
| `generate_audio` | Active la génération audio pour la vidéo de sortie. Par défaut : True. | BOOLEAN | Oui | true<br>false |
| `task_type` | Que faire avec le média de référence. Toutes les valeurs sauf auto sont validées lors de la soumission de la tâche, de sorte que les paramètres incohérents échouent avant le début de la génération.<br>auto : le modèle déduit la tâche à partir du prompt et des entrées, et les paramètres en conflit avec son interprétation échouent seulement une fois la génération commencée.<br>reference : générer une nouvelle vidéo guidée par les images, vidéos et audios de référence.<br>edit : modifier une vidéo de référence connectée (ajouter, supprimer, remplacer) ; la sortie conserve la durée et le rapport d'aspect propres à la séquence source, et les widgets `duration` et `ratio` sont ignorés.<br>extend : prolonger une vidéo de référence connectée vers l'avant ou l'arrière ; le prompt doit indiquer « extend forward », « extend backward » ou « continue », le rapport d'aspect suit la séquence source, et la sortie contient uniquement le segment nouvellement généré correspondant à la durée définie, pas la séquence source. Par défaut : auto. | COMBO | Oui | "auto"<br>"reference"<br>"edit"<br>"extend" |
| `output_format` | Format de conteneur de la vidéo de sortie. Par défaut : mp4. | COMBO | Oui | "mp4" |

### Entrées Seedance 2.5 Draft

Ces entrées apparaissent lorsque `model` est défini sur « Seedance 2.5 Draft ». L'ensemble des paramètres correspond à Seedance 2.5 ci-dessus, sauf que `resolution` ne propose que `"480p"` (par défaut `"480p"`).

### Entrées Seedance 2.5 Flash

Ces entrées apparaissent lorsque `model` est défini sur « Seedance 2.5 Flash ».

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération vidéo. Placez les répliques parlées entre guillemets doubles pour orienter le dialogue généré. Par défaut : chaîne vide. | STRING | Oui | Texte multiligne |
| `resolution` | Résolution de la vidéo de sortie. (par défaut : `"720p"`) | COMBO | Oui | "480p"<br>"720p" |
| `ratio` | Rapport d'aspect de la vidéo de sortie. Par défaut : 16:9. | COMBO | Oui | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | Durée de la vidéo de sortie en secondes (4-30). Par défaut : 5. | INT | Oui | 4 à 30 |
| `generate_audio` | Active la génération audio pour la vidéo de sortie. Par défaut : True. | BOOLEAN | Oui | true<br>false |
| `task_type` | Que faire avec le média de référence. Toutes les valeurs sauf auto sont validées lors de la soumission de la tâche, de sorte que les paramètres incohérents échouent avant le début de la génération.<br>auto : le modèle déduit la tâche à partir du prompt et des entrées, et les paramètres en conflit avec son interprétation échouent seulement une fois la génération commencée.<br>reference : générer une nouvelle vidéo guidée par les images, vidéos et audios de référence.<br>edit : modifier une vidéo de référence connectée (ajouter, supprimer, remplacer) ; la sortie conserve la durée et le rapport d'aspect propres à la séquence source, et les widgets `duration` et `ratio` sont ignorés.<br>extend : prolonger une vidéo de référence connectée vers l'avant ou l'arrière ; le prompt doit indiquer « extend forward », « extend backward » ou « continue », le rapport d'aspect suit la séquence source, et la sortie contient uniquement le segment nouvellement généré correspondant à la durée définie, pas la séquence source. Par défaut : auto. | COMBO | Oui | "auto"<br>"reference"<br>"edit"<br>"extend" |
| `output_format` | Format de conteneur de la vidéo de sortie. Par défaut : mp4. | COMBO | Oui | "mp4" |

### Entrées Seedance 2.0

Ces entrées apparaissent lorsque `model` est défini sur « Seedance 2.0 ».

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération vidéo. Par défaut : chaîne vide. | STRING | Oui | Texte multiligne |
| `resolution` | Résolution de la vidéo de sortie. | COMBO | Oui | "480p"<br>"720p"<br>"1080p"<br>"4k" |
| `ratio` | Rapport d'aspect de la vidéo de sortie. Par défaut : adaptive. | COMBO | Oui | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | Durée de la vidéo de sortie en secondes (4-15). Par défaut : 7. | INT | Oui | 4 à 15 |
| `generate_audio` | Active la génération audio pour la vidéo de sortie. Par défaut : True. | BOOLEAN | Oui | true<br>false |

### Entrées Seedance 2.0 Fast et Seedance 2.0 Mini

Ces entrées apparaissent lorsque `model` est défini sur « Seedance 2.0 Fast » ou « Seedance 2.0 Mini ». Les deux modèles partagent le même ensemble d'entrées.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `prompt` | Prompt textuel pour la génération vidéo. Par défaut : chaîne vide. | STRING | Oui | Texte multiligne |
| `resolution` | Résolution de la vidéo de sortie. | COMBO | Oui | "480p"<br>"720p" |
| `ratio` | Rapport d'aspect de la vidéo de sortie. Par défaut : adaptive. | COMBO | Oui | "16:9"<br>"4:3"<br>"1:1"<br>"3:4"<br>"9:16"<br>"21:9"<br>"adaptive" |
| `duration` | Durée de la vidéo de sortie en secondes (4-15). Par défaut : 7. | INT | Oui | 4 à 15 |
| `generate_audio` | Active la génération audio pour la vidéo de sortie. Par défaut : True. | BOOLEAN | Oui | true<br>false |

### Entrées de référence

Ces emplacements de référence extensibles sont disponibles pour tous les modèles. Le nombre maximal d'emplacements varie selon le modèle : Seedance 2.6 et Seedance 2.5 prennent en charge jusqu'à 30 images, 10 vidéos, 10 audios et 30 actifs ; Seedance 2.6 Flash et Seedance 2.5 Flash prennent en charge jusqu'à 10 images, 5 vidéos, 5 audios et 10 actifs ; Seedance 2.0, 2.0 Fast et 2.0 Mini prennent en charge jusqu'à 9 images, 3 vidéos, 3 audios et 9 actifs. Seedance 2.5 Draft partage les limites de Seedance 2.5.

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `reference_images` | Emplacement extensible : connectez 1..N images de référence qui guident la sortie. La limite de nombre dépend du modèle (voir les sections par modèle). Les images sont validées pour leur rapport d'aspect (0,4 à 2,5) et automatiquement réduites à une dimension maximale de 6000 pixels. | IMAGE | Non | 1..9 emplacements (famille Seedance 2.0)<br>1..30 emplacements (Seedance 2.6 / 2.5 / 2.5 Draft)<br>1..10 emplacements (Seedance 2.6 Flash / 2.5 Flash) |
| `reference_videos` | Emplacement extensible : connectez 1..N vidéos de référence. La limite de nombre dépend du modèle (voir les sections par modèle). Chaque vidéo doit durer au moins 1,8 seconde et respecter les limites en pixels du modèle et de la résolution sélectionnés. | VIDEO | Non | 1..3 emplacements (famille Seedance 2.0)<br>1..10 emplacements (Seedance 2.6 / 2.5 / 2.5 Draft)<br>1..5 emplacements (Seedance 2.6 Flash / 2.5 Flash) |
| `reference_audios` | Emplacement extensible : connectez 1..N pistes audio de référence. La limite de nombre dépend du modèle (voir les sections par modèle). Chaque audio doit durer au moins 1,8 seconde. | AUDIO | Non | 1..3 emplacements (famille Seedance 2.0)<br>1..10 emplacements (Seedance 2.6 / 2.5 / 2.5 Draft)<br>1..5 emplacements (Seedance 2.5 Flash) |
| `reference_assets` | Emplacement extensible : connectez 1..N chaînes d'ID d'actif pour des médias déjà téléversés dans la bibliothèque virtuelle Seedance. Chaque actif doit être à l'état Active. Vous pouvez faire référence à un actif dans le prompt avec des jetons tels que `asset1` ou `asset 1` ; le nœud les remplace par le libellé positionnel de l'actif (par exemple « Image 2 » ou « Video 1 »). | STRING | Non | 1..9 emplacements (famille Seedance 2.0)<br>1..30 emplacements (Seedance 2.6 / 2.5 / 2.5 Draft)<br>1..10 emplacements (Seedance 2.5 Flash) |
| `auto_downscale` | Réduit automatiquement l'échelle des vidéos de référence qui dépassent le budget en pixels du modèle pour la résolution sélectionnée. Le rapport d'aspect est préservé ; les vidéos déjà dans les limites ne sont pas modifiées. Par défaut : True. | BOOLEAN | Non | true<br>false |
| `auto_upscale` | Augmente automatiquement l'échelle des vidéos de référence dont le nombre de pixels est inférieur au minimum du modèle pour la résolution sélectionnée. Le rapport d'aspect est préservé ; les vidéos satisfaisant déjà le minimum ne sont pas modifiées. Remarque : l'augmentation de l'échelle d'une source basse résolution n'ajoute pas de vrai détail et peut produire des générations de qualité inférieure. Par défaut : False. Paramètre avancé. | BOOLEAN | Non | true<br>false |

**Remarque :** Au moins une image, une vidéo ou un actif de référence est requis pour exécuter le nœud (Seedance 2.6, Seedance 2.6 Flash, Seedance 2.5 et Seedance 2.5 Flash acceptent aussi les références audio seules). Chaque vidéo et chaque audio de référence doit durer au moins 1,8 seconde, et la durée cumulée de toutes les vidéos de référence (et séparément, de tous les audios de référence) ne doit pas dépasser le nombre maximal total de secondes du modèle sélectionné. Les images de référence doivent avoir un rapport d'aspect compris entre environ 2:5 et 5:2 (0,4 à 2,5), mesurer au moins 300x300 pixels et sont automatiquement réduites à une dimension maximale de 6000 pixels. Les options `task_type` « edit » et « extend » ne sont disponibles qu'avec Seedance 2.6, Seedance 2.6 Flash, Seedance 2.5 et Seedance 2.5 Flash, et les deux exigent au moins une vidéo de référence ; lorsque « edit » est utilisé, la sortie conserve la durée et le rapport d'aspect propres à la séquence source et les widgets `duration` et `ratio` sont ignorés, et lorsque « extend » est utilisé, la sortie contient uniquement le segment nouvellement généré à la durée que vous avez définie. Les actifs référencés doivent être à l'état Active, sinon la tâche échoue. Chaque exécution renvoie son ID de tâche via `draft_task_id`, mais seul l'ID d'une exécution `Seedance 2.5 Draft` peut être rendu par le nœud ByteDance Seedance 2.5 Draft to Final Video ; ainsi, avec tout autre modèle, la sortie doit rester non connectée, sinon l'exécution échoue.

## Sorties

| Nom de sortie | Description | Type de données |
|---------------|-------------|-----------------|
| `video` | La vidéo générée, téléchargée depuis le fournisseur une fois la tâche de génération terminée. Contient de l'audio lorsque la génération audio est activée. | VIDEO |
| `draft_task_id` | ID de tâche renvoyé par l'exécution. Seule une exécution `Seedance 2.5 Draft` produit un brouillon que le nœud ByteDance Seedance 2.5 Draft to Final Video peut rendre ; avec tout autre modèle, la sortie doit rester non connectée, sinon l'exécution échoue. | STRING |

> Cette documentation a été générée par IA. Si vous trouvez des erreurs ou avez des suggestions d'amélioration, n'hésitez pas à contribuer ! [Modifier sur GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDance2ReferenceNodeV2/fr.md)

---
**Source fingerprint (SHA-256):** `e87f82060e3aa58ae70c06b4bc07cbecc0a7485e43699d9d7dc2e38997c7061f`
