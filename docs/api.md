---
icon: lucide/code
---

# API du code

Cette page reprend directement les docstrings du code, programme par programme, dans l'ordre où les données circulent :
caméra → mémoire partagée → filtrage → stepper → interface. Le bouton « Source » sous chaque fonction affiche son code.

Le filtrage et l'étalonnage ont leurs propres pages : [filtrage.py](filtrage/filtrage.md) et [etalonnage.py](filtrage/etalonnage.md).

## Lancement : `main.py`

Crée la mémoire partagée, lance les programmes et arrête tout si l'un d'eux s'arrête.

::: main
    options:
      show_root_heading: false
      heading_level: 3

## Mémoire partagée : `shm/shm_manager.py`

Partie critique : tous les programmes échangent leurs données par ces fonctions.
Chaque variable est sérialisée avec `pickle`, précédée d'un en-tête de 8 octets donnant sa taille, et protégée par un verrou de fichier.

::: shm.shm_manager
    options:
      show_root_heading: false
      heading_level: 3
      filters: ["!^__"]   # les fonctions commencent par _ : on les affiche quand même

## Caméra

::: main_camera.Camera
    options:
      heading_level: 3

::: camera_connection
    options:
      heading_level: 3

## Filtrage en direct : `filtrage/main_filtrage.py`

::: main_filtrage
    options:
      show_root_heading: false
      heading_level: 3

## Boucle de centrage : `stepper/main_stepper.py`

Partie critique : c'est elle qui déplace la platine. Les sécurités (pas maximal, déplacement total limité,
autorisation depuis l'interface) sont dans `Controle` et `deplacer`.

::: main_stepper
    options:
      show_root_heading: false
      heading_level: 3

## Réseau de neurones : `Reseau/predire_temps_reel.py`

::: predire_temps_reel
    options:
      show_root_heading: false
      heading_level: 3

## Interface : `interface/main_interface.py`

Seules les classes principales sont reprises ici ; le fonctionnement complet est décrit dans [Interface principale](Interface/main_interface.md).

::: main_interface
    options:
      show_root_heading: false
      heading_level: 3
      members:
        - CameraShm
        - StageShm
        - Stage
        - FiberController

::: capture
    options:
      heading_level: 3
