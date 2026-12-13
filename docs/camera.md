---
icon: lucide/camera
---

# Caméra

Deux pilotes existent pour la caméra IDS (bibliothèque IDS peak) :

- `camera/main_camera.py` : la classe `Camera`, avec tous les réglages (exposition, gain, images/s, niveau de noir, contraste) ;
- `filtrage/Camera.py` : la classe `CameraPeak`, utilisée par le filtrage et l'interface.

IDS peak Cockpit doit être fermé pendant l'utilisation.

::: main_camera.Camera
