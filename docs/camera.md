---
icon: lucide/camera
---

# Caméra

La partie caméra fournit le **pilote de la caméra IDS** : la classe `Camera` du fichier `camera/main_camera.py`. Elle permet de se connecter à la caméra, de lancer et de mettre en pause la vidéo, de lire les images et de régler l'exposition, le gain, la cadence, le niveau du noir et le contraste.

Les images sont des tableaux numpy en **niveaux de gris** (`uint8`, de 0 à 255), de forme `(1200, 1920)` : 1200 lignes (hauteur) × 1920 colonnes (largeur).

## Fichiers

| Fichier | Rôle |
|---|---|
| `camera/main_camera.py` | Classe `Camera` : pilote de la caméra IDS. |
| `camera/camera_to_shm_header.py` | État et réglages de la caméra. |
| `filtrage/camera_connection.py` | Programme lancé par `python main.py camera` : il utilise `Camera` et publie les images dans la mémoire partagée. |

## Matériel

| Caractéristique | Valeur |
|---|---|
| Caméra | IDS uEye+ USB3, U3-3260CP-C-HQ Rev.2.2 |
| Résolution | 1920 × 1200 pixels (largeur × hauteur) |
| Taille d'un pixel | 5,86 µm |
| Images fournies | Niveaux de gris 8 bits |
| Bibliothèque | IDS peak (`ids_peak`, `ids_peak_ipl`) |

## Installation

1. Installer le logiciel **IDS peak** (site d'IDS). Il contient le pilote de la caméra et *IDS peak Cockpit*.
2. Installer les bibliothèques Python :

```bash
pip install numpy opencv-python ids_peak ids_peak_ipl
```

Attention : "Fermer IDS peak Cockpit"
    Un seul programme à la fois peut utiliser la caméra : il faut fermer IDS peak Cockpit avant de lancer un programme Python.

## Réglages

| Réglage | Méthode | Attribut | Plage mesurée sur notre caméra | Effet |
|---|---|---|---|---|
| Exposition | `set_exposure(ms)` | `exposure_ms` | 0,031 à 2000 ms (limitée par la cadence) | Temps de pose : plus long = image plus claire. |
| Gain | `set_gain(g)` | `gain` | 1 à 31,6 | Amplifie le signal, mais aussi le bruit. |
| Cadence | `set_frame_rate(fps)` | `frame_rate` | 0,5 à 46,7 images/s | Fixe l'exposition maximale : à 10 images/s, 100 ms au plus. |
| Niveau du noir | `set_black_level(n)` | `black_level` | 0 à 31,9 | Valeur ajoutée à tous les pixels. |
| Contraste | `set_contrast(c)` | `contrast` | 0 et plus (1 = image inchangée) | Calculé par le programme sur chaque image, autour du gris moyen. |


## Étapes d'utilisation

| Étape | Méthode | Remarque |
|---|---|---|
| 1. Connexion | `connect()` | Repart des réglages d'usine de la caméra, puis applique les réglages demandés. |
| 2. Vidéo | `start()` | Indispensable avant de lire des images. |
| 3. Lecture | `get_frame()` ou `take_photo()` | Attend la prochaine image de la vidéo. |
| 4. Pause | `pause()` | La caméra reste connectée ; `start()` relance la vidéo. |
| 5. Fin | `close()` | Libère la caméra pour les autres programmes. |

## Exemple d'utilisation

```python
from main_camera import Camera

cam = Camera(exposure_ms=5, gain=1)
cam.connect()                       # connexion + réglages
cam.start()                         # lancement de la vidéo

image = cam.take_photo("photo.png") # lit une image et l'enregistre
print(image.shape, image.max())     # (1200, 1920) ...

cam.close()                         # toujours fermer à la fin
```

Attention : "Images en retard"
    `get_frame()` renvoie la **prochaine** image de la file d'attente de la caméra, pas forcément la plus récente. Si le traitement d'une image est plus long que l'intervalle entre deux images, les images s'accumulent et le programme prend du retard. Il faut alors lire les images en continu dans un thread, ou baisser la cadence.

## Variables SHM

Les variables de la caméra dans la mémoire partagée sont déclarées dans `shm/shm_config.py` :

| Variable | Contenu |
|---|---|
| `camera_connecter` | `True` si la caméra est connectée. |
| `camera_running` | `True` si la vidéo tourne. |
| `camera_error` | Dernière erreur liée à la caméra. |
| `exposure_ms`, `gain`, `frame_rate`, `black_level`, `contrast` | Réglages de la caméra. |
| `um_per_pixel` | Taille d'un pixel dans le plan de la fibre (µm). |
| `camera_frame` | Dernière image et ses informations (numéro, horodatages, réglages, saturation). |
| `frame_id` | Numéro de la dernière image publiée (-1 : aucune image). |
| `image_width`, `image_height` | Taille des images (pixels). |

## Problèmes possibles

| Problème | Cause probable | Solution |
|---|---|---|
| `IndexError` dans `connect()` | Aucune caméra trouvée : câble débranché, ou caméra utilisée par IDS peak Cockpit ou un autre programme | Fermer Cockpit, vérifier le câble USB3, relancer. |
| `ModuleNotFoundError` (`numpy`, `ids_peak`…) | Le programme tourne avec un autre Python que celui où les bibliothèques sont installées | Choisir le bon interpréteur dans VS Code (`Ctrl+Shift+P` → *Python: Select Interpreter*). |
| `get_frame()` bloque puis renvoie une erreur | La vidéo n'est pas lancée | Appeler `start()` avant de lire des images. |
| Image entièrement noire | Pas de lumière (cache, caméra retournée) ou exposition trop courte | Vérifier l'éclairage, augmenter l'exposition. |
| Image uniforme (grise ou blanche), sans détail | Pas d'objectif devant le capteur | Monter l'objectif ou le microscope. |
| Erreur sur `GainSelector` dans `connect()` | Le modèle de caméra n'a pas l'option `AnalogAll` | Remplacer `"AnalogAll"` par `"All"` dans `connect()`. |
