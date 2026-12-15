---
icon: lucide/database
---

# Communication avec la mémoire partagée

Le fichier `interface_to_shm_header.py` assure la communication entre l'interface graphique et les autres programmes du système de positionnement automatique de la fibre optique.

Cette communication repose sur un mécanisme de **mémoire partagée** (*Shared Memory*, SHM), qui permet à plusieurs programmes exécutés indépendamment d'échanger des informations.

L'interface peut ainsi récupérer les images de la caméra, les mesures du filtrage, les prédictions du réseau de neurones et l'état de la platine motorisée. Elle peut également transmettre des commandes et modifier certains paramètres du système.

## 1. Organisation du code

| Fichier | Rôle |
|---|---|
| `interface/interface_to_shm_header.py` | Fonctions d'accès à la mémoire partagée depuis l'interface. |
| `interface/main_interface.py` | Utilisation des variables SHM pour la supervision et la commande du système. |
| `interface/capture.py` | Lecture du mode de traitement actif pour identifier les captures. |
| `shm/shm_manager.py` | Gestion des opérations de lecture et d'écriture. |
| `shm/shm_config.py` | Déclaration des variables partagées. |

Le fichier `interface_to_shm_header.py` constitue une couche intermédiaire entre l'interface graphique et le gestionnaire de mémoire partagée.

Il ne crée pas lui-même la mémoire partagée et ne réalise aucun traitement d'image.

## 2. Principe de fonctionnement

Les différents programmes peuvent fonctionner indépendamment et échanger leurs données par l'intermédiaire de la SHM.

| Programme | Échanges avec l'interface |
|---|---|
| Caméra | Images acquises, paramètres d'acquisition et état de fonctionnement. |
| Filtrage | Décalage de la fibre et horodatage de la mesure. |
| Réseau de neurones | Position prédite du cœur de la fibre et activation de la prédiction. |
| Stepper | Position de la platine, état mécanique, commandes de déplacement et état de l'asservissement. |
| Capture | Identification du traitement actif. |

Cette organisation permet de séparer l'acquisition, le traitement des images, la commande mécanique et la supervision graphique.

## 3. Fonctions d'accès à la SHM

Le module importe deux fonctions du gestionnaire de mémoire partagée :

```python
from shm.shm_manager import _read, _write
```

Ces fonctions sont utilisées par `get()` et `set()`.

### 3.1. Lecture d'une variable

```python
def get(nom_variable):
    """Retourne la valeur d'une variable de la SHM."""
    return _read(nom_variable)
```

La fonction `get()` permet de récupérer la valeur actuelle d'une variable partagée à partir de son nom.

Exemple :

```python
import interface_to_shm_header as shm

position = shm.get("current_position")
prediction = shm.get("prediction_fibre")
```

### 3.2. Écriture d'une variable

```python
def set(nom_variable, new_value):
    """Modifie la valeur d'une variable de la SHM."""
    _write(nom_variable, new_value)
```

La fonction `set()` permet de modifier la valeur d'une variable partagée.

| Paramètre | Description |
|---|---|
| `nom_variable` | Nom de la variable à modifier. |
| `new_value` | Nouvelle valeur à enregistrer. |

Exemple :

```python
import interface_to_shm_header as shm

shm.set("traitement_profil_active", True)
shm.set("predict_active", False)
```

Dans cet exemple, le traitement par profil est activé et le traitement neuronal est désactivé.

!!! note "Déclaration des variables"

    Toutes les variables utilisées doivent être déclarées dans `SHARED_VARIABLES`, dans le fichier `shm/shm_config.py`.

## 4. Variables utilisées par l'interface

### 4.1. Acquisition des images

| Variable SHM | Accès | Description |
|---|---|---|
| `camera_frame` | Lecture / Écriture | Image et informations associées à la trame. |
| `frame_id` | Lecture / Écriture | Identifiant de la dernière image publiée. |
| `image_width` | Écriture | Largeur de l'image en pixels. |
| `image_height` | Écriture | Hauteur de l'image en pixels. |
| `is_image_ready` | Écriture | Indicateur de disponibilité d'une image. |
| `camera_running` | Lecture | Indique si l'acquisition de la caméra est active. |

Lorsque la source d'acquisition est configurée sur `shm`, l'interface récupère directement les images publiées par le programme caméra.

Lorsque l'interface utilise une autre source, elle peut publier elle-même les images dans la mémoire partagée pour permettre leur analyse par le réseau de neurones.

L'identifiant `frame_id` permet d'associer les résultats du traitement aux images correspondantes.

### 4.2. Réglages de la caméra

| Variable SHM | Accès | Description |
|---|---|---|
| `exposure_ms` | Lecture / Écriture | Temps d'exposition en millisecondes. |
| `gain` | Lecture / Écriture | Gain de la caméra. |
| `frame_rate` | Lecture / Écriture | Cadence d'acquisition en images par seconde. |
| `black_level` | Lecture / Écriture | Niveau du noir. |

Ces variables permettent à l'interface de transmettre les réglages au programme caméra et d'afficher les valeurs présentes dans la mémoire partagée.

### 4.3. Traitement par profil

| Variable SHM | Accès | Description |
|---|---|---|
| `traitement_profil_active` | Lecture / Écriture | Activation du traitement par profil dans l'interface. |
| `decalage` | Lecture | Décalage de la fibre calculé par le programme de filtrage, en millimètres. |
| `t_decalage` | Lecture | Horodatage de la mesure du décalage. |

L'interface utilise `t_decalage` pour vérifier que la mesure est suffisamment récente.

Lorsque la dernière mesure date de plus de deux secondes, le décalage transmis par le filtrage n'est plus affiché comme une mesure disponible.

### 4.4. Réseau de neurones

| Variable SHM | Accès | Description |
|---|---|---|
| `predict_active` | Lecture / Écriture | Activation de la prédiction neuronale. |
| `prediction_fibre` | Lecture | Résultat de la prédiction du réseau de neurones. |

Le résultat de la prédiction contient notamment les informations suivantes, utilisées par l'interface :

| Champ | Description |
|---|---|
| `frame_id` | Identifiant de l'image analysée. |
| `fiber_center` | Position verticale prédite du cœur, en pixels. |
| `error` | Information relative à une éventuelle erreur de prédiction. |

En mode Live, un retard maximal de 10 images est accepté. En mode Image, la prédiction doit correspondre à l'image publiée.

### 4.5. Platine motorisée

| Variable SHM | Accès | Description |
|---|---|---|
| `platine_active` | Lecture / Écriture | Autorisation générale des déplacements. |
| `connecte` | Lecture | État de connexion de la platine. |
| `current_position` | Lecture | Positions des axes de la platine, utilisées en µm par l'interface. |
| `commande_stepper` | Écriture | Commande transmise au programme stepper. |
| `etat_stepper` | Lecture | Informations relatives aux mouvements de la platine. |
| `etat_asservissement` | Lecture | État et informations de l'asservissement réalisé par le stepper. |
| `CIBLE_Y` | Écriture | Position cible, exprimée en millimètres. |
| `POS_y` | Écriture | Position de la platine, exprimée en millimètres. |

!!! warning "Unités des positions"

    L'interface graphique travaille principalement en micromètres, tandis que certaines variables de la mémoire partagée sont exprimées en millimètres.

    Une conversion est effectuée lors de l'écriture des variables `CIBLE_Y` et `POS_y`.

    1 mm = 1000 µm.

## 5. Exemples de communication

### 5.1. Sélection du traitement

L'interface propose trois modes de traitement.

| Mode | `traitement_profil_active` | `predict_active` |
|---|---|---|
| Profil | `True` | `False` |
| Réseau | `False` | `True` |
| Aucun | `False` | `False` |

Pour sélectionner le réseau de neurones :

```python
shm.set("traitement_profil_active", False)
shm.set("predict_active", True)
```

Les deux traitements sont mutuellement exclusifs dans l'interface graphique. Cette exclusivité est gérée par `main_interface.py`, et non par les fonctions `get()` et `set()`.

### 5.2. Récupération du décalage de la fibre

```python
import time
import interface_to_shm_header as shm

t = shm.get("t_decalage")

if t is not None and time.time() - t <= 2:
    decalage = shm.get("decalage")

    if decalage is not None:
        decalage_um = decalage * 1000
        print(f"Décalage : {decalage_um:.2f} µm")
```

Le décalage transmis par le programme de filtrage est converti en micromètres avant son affichage.

Un décalage positif indique que la fibre est située sous le centre de l'image.

### 5.3. Transmission d'une commande à la platine

Dans la configuration utilisant la SHM, la classe `StageShm` de `main_interface.py` transmet les commandes au programme stepper.

Une commande de déplacement relatif possède par exemple la structure suivante :

```python
{
    "id": time.time(),
    "action": "jog",
    "axe": "y",
    "um": 10.0
}
```

| Action | Rôle |
|---|---|
| `home` | Référencement de la platine. |
| `goto` | Déplacement vers une position absolue. |
| `jog` | Déplacement relatif. |
| `start` | Démarrage de l'asservissement. |
| `stop` | Arrêt de l'asservissement. |

L'identifiant `id` est construit à partir de l'heure courante.

L'axe utilisé est récupéré dans l'état de l'asservissement. Par défaut, l'interface utilise l'axe `y` lorsque cette information n'est pas disponible.

L'exécution effective des commandes est réalisée par le programme stepper.

## 6. Utilisation dans les autres modules de l'interface

### 6.1. Interface principale

Le fichier `main_interface.py` utilise les fonctions `get()` et `set()` pour :

- récupérer les images et les réglages de la caméra ;
- afficher les mesures du filtrage ;
- récupérer les prédictions du réseau ;
- transmettre les commandes à la platine ;
- suivre l'état de l'asservissement ;
- modifier le mode de traitement.

Voir [Interface principale](index.md).

### 6.2. Capture et enregistrement

Le fichier `capture.py` utilise uniquement la lecture des variables suivantes :

```python
shm.get("predict_active")
shm.get("traitement_profil_active")
```

Ces informations permettent de déterminer le traitement actif et de construire le nom des fichiers enregistrés.

En mode Profil, elles permettent également d'activer la création du fichier CSV associé à la vidéo.

Voir [Capture et enregistrement](capture.md).

## 7. Lancement

Le fichier `interface_to_shm_header.py` n'est pas destiné à être exécuté seul.

Il est importé par les autres fichiers du dossier `interface/` :

```python
import interface_to_shm_header as shm
```

La mémoire partagée doit être initialisée avant l'utilisation des fonctions de lecture et d'écriture.

Le lancement général des programmes est assuré par `main.py`, depuis la racine du projet.