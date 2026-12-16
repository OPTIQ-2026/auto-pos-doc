---
icon: lucide/users
---

# Organisation

Le projet a été fait à neuf, en se répartissant par parties : chaque partie a son dossier dans `content/sources`
et sa page dans cette documentation. Au départ, chacun a développé sa partie de son côté ; l'intégration s'est
faite ensuite à plusieurs, sur le banc. Le projet est rendu et évalué en commun.

| Partie | Qui | Rôle | Dossier | Page |
|---|---|---|---|---|
| Architecture et mémoire partagée | Emilien | Définir comment les programmes échangent leurs données, lancer le tout avec `main.py` | `shm`, `main.py` | [Architecture](shm/architecture_cible.md), [SHM](shm/shm_documentation.md) |
| Caméra | Agathe | Piloter la caméra IDS et publier les images | `camera`, `filtrage/camera_connection.py` | [Caméra](camera.md) |
| Traitement d'image : filtre DoG et profil | Sevim | Mesurer la position de la fibre, étalonner pixels → µm | `filtrage` | [Filtrage](filtrage/index.md) |
| Traitement d'image : réseau de neurones | Shaden | Estimer la position du cœur à partir du profil | `Reseau` | [Réseau](Reseau/reseau_fibre.md) |
| Platines | Louis | Piloter les Zaber et faire la boucle de centrage | `stepper` | [Platines](platines.md) |
| Interface | Miriam, Mérédith, Benjamin | Afficher l'image et les mesures, commander la platine | `interface` | [Interface](Interface/main_interface.md) |
| Documentation | Philippe | Rassembler les pages de chacun et publier le site | dépôt `auto-pos-doc` | cette documentation |

## Comment on a travaillé

Au début, on a fixé un contrat commun : toutes les données échangées entre les programmes sont déclarées
dans `shm/shm_config.py`, et chaque partie a son fichier `*_to_shm_header.py` pour lire et écrire dans la mémoire
partagée. Ça permettait à chacun d'avancer sur sa partie sans attendre les autres.

Comme le banc n'était pas toujours disponible, chaque partie a aussi été testée sans : vidéo de test pour le filtrage,
caméra et platine simulées dans l'interface (`SimulatedCamera`, `FakeStage`), images enregistrées pour le réseau.

Le code et la documentation sont dans deux dépôts GitHub de l'organisation OPTIQ-2026, `auto-pos` et `auto-pos-doc`.
Le site est mis à jour automatiquement à chaque push.

Enfin les séances sur le banc ont servi à brancher les parties ensemble, puis à régler l'étalonnage, le port des
platines et la boucle.

Les difficultés d'intégration et ce qu'il faudrait faire autrement sont détaillées dans le [Bilan](shm/bilan.md).
