---
icon: lucide/home
---

**URL site Documentation** : https://optiq-2026.github.io/auto-pos-doc/

# Auto positionnement d'une fibre optique

L'expérience consiste à utiliser un laser femto pour graver, principalement dans du verre (plaquette posée ou fibre tendue), ce qui permet de modifier ses propriétés. On s'inspire de l'expérience de Xiao et al. (Opt. Lett. 47, 758, 2022). Une des étapes à réaliser est le déplacement de cette fibre via un moteur planaire (platine Zaber), et le contrôle visuel via une caméra de type IDS. 

Pour repérer la fibre sur l'image, on reprend la méthode de l'article : filtre DoG (différence de gaussiennes), puis profil d'intensité ligne par ligne ; les bords de la fibre sont les extrema du profil et le centre est leur moyenne.

Enfin pour convertir les pixels de la caméra en micromètres, on utilise 2 méthodes :

- une mire micrométrique : on clique sur deux graduations dont on connaît la distance 
- le diamètre connu de la fibre (125 µm), qui sert à caler le grossissement.


Améliorations possibles :

- Ajouter la prise en charge de l'axe z (expérimentalement)
- Passer d'un contrôle via le centre de l'image à un contrôle via le foyer laser
- Automatisation G code, axes synchro pour graver des formes plus rapidement.
- Utiliser un cristal non linéaire (doubleur de fréquence type MgO:PPLN ou BBO) pour améliorer la précision et le nombre de matériaux pris en charge (verre, métaux comme le cuivre). 


## Organisation du code

| Dossier | Rôle | Page |
|---|---|---|
| `main.py` | Lance les programmes et gère la mémoire partagée | ci dessous |
| `content/sources/shm` | Mémoire partagée entre les programmes | [SHM](shm.md) |
| `content/sources/camera` | Pilote de la caméra IDS | [Caméra](camera.md) |
| `content/sources/filtrage` | Mesure de la fibre sur l'image, étalonnage | [Filtrage](filtrage/index.md) |
| `content/sources/Reseau` | Entraînement du réseau et estimation de la position du cœur de la fibre | [Réseau de neurones](Reseau/reseau_fibre.md) |
| `content/sources/stepper` | Platines Zaber | [Platines](platines.md) |
| `content/sources/interface` | Interface NiceGUI et asservissement | [Interface](interface.md) |

## Installation

```bash
pip install numpy opencv-python matplotlib filelock nicegui zaber-motion
```

Pour la caméra il faut installer aussi IDS peak puis `pip install ids_peak ids_peak_ipl`.

## Lancement

```bash
python main.py interface
```

`main.py` crée la mémoire partagée, lance les programmes demandés (`camera`, `stepper`, `interface`)
et supprime tout quand le programme s'arrête

L'interface peut aussi être lancée seule : `python content/sources/interface/main_interface.py`,
puis ouvrir <http://localhost:8080>.

!!! note "Avancement"

    La mémoire partagée fonctionne, mais les fichiers `*_to_shm_header.py` gardent pour l'instant
    leurs variables en local. L'interface fait donc tout dans un seul programme
    (caméra, détection, platine)

## main.py

::: main
    options:
      show_root_heading: false
      heading_level: 3
      members:
        - initialize_shm
        - launch_program
        - monitor
        - stop_all
        - cleanup_shm
