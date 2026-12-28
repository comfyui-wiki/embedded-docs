# Hunyuan3D : Partie 3D

Ce nœud utilise l'API Tencent Hunyuan3D pour identifier et générer automatiquement les composants d'un modèle 3D en fonction de sa structure. Il accepte un modèle GLB ou FBX, le traite et renvoie un nouveau fichier GLB. Le GLB contient un objet par pièce, chacun avec sa propre couleur. Les textures et le rigging d'origine ne sont pas conservés.

## Entrées

| Paramètre | Description | Type de données | Requis | Plage |
|-----------|-------------|-----------------|--------|-------|
| `modèle_3d` | Modèle 3D au format GLB ou FBX. Le modèle doit comporter moins de 30 000 faces. | FILE3D | Oui | GLB, FBX, Any |
| `graine` | Le seed contrôle si le nœud doit se relancer ; les résultats sont non déterministes quel que soit le seed. (par défaut : 0) | INT | Oui | 0 à 2147483647 |

**Remarque :** L'entrée `model_3d` ne prend en charge que les fichiers au format GLB ou FBX. Si un autre format de fichier 3D est fourni, le nœud générera une erreur.

## Sorties

| Nom de sortie | Description | Type de données |
|---------------|-------------|-----------------|
| `FBX` | Le modèle 3D traité, renvoyé sous forme de fichier GLB. | FILE3DGLB |

> Cette documentation a été générée par IA. Si vous trouvez des erreurs ou avez des suggestions d'amélioration, n'hésitez pas à contribuer ! [Modifier sur GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/fr.md)

---
**Source fingerprint (SHA-256):** `54b5b9a1185fc061712385c0668f29df168ed5beefcd2ed16598bb5c71a4c37d`
