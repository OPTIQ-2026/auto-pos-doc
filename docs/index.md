---
icon: lucide/home
---

**État des objectifs :** [Bilan.md](./shm/bilan.md) ***(à lire avant toute utilisation)***

# Auto positionnement d'une fibre optique


L'expérience consiste à utiliser un laser femto pour graver, principalement dans du verre (plaquette posée ou fibre tendue), ce qui permet de modifier ses propriétés. On s'inspire de l'expérience de Xiao et al. (Opt. Lett. 47, 758, 2022). Une des étapes à réaliser est le déplacement de cette fibre via un moteur planaire (platine Zaber), et le contrôle visuel via une caméra de type IDS. 

Pour repérer la fibre sur l'image, on reprend la méthode de l'article : filtre DoG (différence de gaussiennes), puis profil d'intensité ligne par ligne ; les bords de la fibre sont les extrema du profil et le centre est leur moyenne.

Enfin pour convertir les pixels de la caméra en micromètres, on utilise 2 méthodes :

- une mire micrométrique : on clique sur deux graduations dont on connaît la distance 
- le diamètre connu de la fibre (125 µm), qui sert à caler le grossissement.


## Organisation du code

L'architecture est détaillée dans [architecture.md](./shm/architecture_cible.md).

Cette dernière peut être résumée par le tableau suivant :

| Dossier | Rôle | Page |
|---|---|---|
| `main.py` | Lance les programmes et gère la mémoire partagée | [Usage de main.py](shm/main_documentation.md) |
| `content/sources/shm` | Mémoire partagée entre les programmes | [SHM](shm/shm_documentation.md) |
| `content/sources/camera` | Pilote de la caméra IDS | [Caméra](camera.md) |
| `content/sources/filtrage` | Programme caméra (`camera_connection.py`), mesure de la fibre, étalonnage | [Filtrage](filtrage/index.md) |
| `content/sources/Reseau` | Entraînement du réseau et estimation de la position du cœur de la fibre | [Réseau de neurones](Reseau/reseau_fibre.md) |
| `content/sources/stepper` | Platines Zaber et boucle de centrage | [Platines](platines.md) |
| `content/sources/interface` | Interface NiceGUI et asservissement | [Interface](Interface/main_interface.md) |

## Installation

Testé sous Windows 11 avec Python 3.12.

1. **Caméra** : installer IDS peak (site d'IDS, rubrique Downloads). Brancher la caméra en USB 3 et vérifier qu'elle
   apparaît dans IDS peak Cockpit, puis **fermer Cockpit** : sinon la caméra est déjà prise et le programme ne la trouve pas.
2. **Bibliothèques Python**, depuis le dossier `auto-pos` :

    ```bash
    python -m pip install -r requirements.txt
    ```

3. **Platines** : brancher l'adaptateur USB, Windows installe seul le pilote (FTDI). Relever le port dans le
   Gestionnaire de périphériques (« Ports (COM et LPT) ») et le mettre dans `PORT`, en haut de
   `content/sources/stepper/main_stepper.py` (`COM8` sur le PC du banc). Si le port est faux, le stepper s'arrête
   et `main.py` arrête tout.
4. **Réglages du banc**, en haut de `content/sources/filtrage/filtrage.py` : `GROSSISSEMENT = 19.31` et
   `ASPECT_BORDS = "marches"` correspondent au banc ; à refaire si on change d'objectif (voir [Réglages du filtrage](filtrage/index.md#reglages)).

Les problèmes courants et leurs solutions sont dans les pages [Caméra](camera.md) et [Filtrage](filtrage/index.md#en-cas-de-probleme).

## Lancement

`main.py` crée la mémoire partagée, lance les programmes demandés en arguments et supprime tout quand on l'arrête (++ctrl+c++). Depuis le dossier `auto-pos` :

```bash
python main.py camera filtrage reseau stepper interface
```

puis ouvrir <http://localhost:8080>. `reseau` est facultatif.

L'interface ne se lance pas seule : elle a besoin de la mémoire partagée créée par `main.py`.
Si un programme s'arrête (par exemple platine non branchée), tous les autres s'arrêtent aussi.

La description complète se trouve dans [Usage de main.py](./shm/main_documentation.md).

## Améliorations possibles

Ce sont des pistes pour la suite de l'expérience. Les corrections du code sont dans le [bilan](./shm/bilan.md#6-bilan-et-suite-proposee).

- Ajouter la prise en charge de l'axe z (expérimentalement)
- Passer d'un contrôle via le centre de l'image à un contrôle via le foyer laser
- Automatisation G code, axes synchro pour graver des formes plus rapidement.
- Utiliser un cristal non linéaire (doubleur de fréquence type MgO:PPLN ou BBO) pour améliorer la précision et le nombre de matériaux pris en charge (verre, métaux comme le cuivre). 
