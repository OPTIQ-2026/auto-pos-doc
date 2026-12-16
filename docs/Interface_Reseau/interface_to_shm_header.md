---
icon: lucide/database
---

# Communication avec la mémoire partagée

Le fichier `interface_to_shm_header.py` assure la communication entre l'interface graphique et les autres programmes du système par l'intermédiaire de la mémoire partagée (*Shared Memory*, SHM).

L'interface peut ainsi récupérer les images de la caméra, les mesures du filtrage, les prédictions du réseau de neurones et l'état de la platine motorisée, mais également transmettre des commandes.

## 1. Organisation du code

| Fichier | Rôle |
|---|---|
| `interface/interface_to_shm_header.py` | Fonctions d'accès à la SHM depuis l'interface. |
| `interface/main_interface.py` | Supervision et commande du système. |
| `interface/capture.py` | Lecture du traitement actif. |
| `shm/shm_manager.py` | Gestion des opérations de lecture et d'écriture. |
| `shm/shm_config.py` | Déclaration des variables partagées. |

Le module constitue une couche intermédiaire entre l'interface graphique et le gestionnaire de mémoire partagée.

## 2. Fonctions d'accès à la SHM

Le module importe les fonctions `_read` et `_write` du gestionnaire de mémoire partagée.

```python
from shm.shm_manager import _read, _write
```

Deux fonctions permettent d'accéder aux variables partagées :

| Fonction | Rôle |
|---|---|
| `get(nom_variable)` | Retourne la valeur d'une variable partagée. |
| `set(nom_variable, new_value)` | Modifie la valeur d'une variable partagée. |

### 2.1. Exemple d'utilisation

```python
import interface_to_shm_header as shm

position = shm.get("current_position")

shm.set("predict_active", False)
shm.set("traitement_profil_active", True)
```

Dans cet exemple, la position de la platine est récupérée et le traitement par profil est activé.

### 2.2. Déclaration des variables

Toutes les variables utilisées doivent être déclarées dans `SHARED_VARIABLES`, dans le fichier `shm/shm_config.py`.

Le module `interface_to_shm_header.py` ne crée pas directement les variables. Les opérations de lecture et d'écriture sont réalisées par `shm_manager.py`.

## 3. Variables SHM

### 3.1. Caméra

| Variable | Accès | Description |
|---|---|---|
| `camera_frame` | Lecture / Écriture | Image et informations associées à la trame. |
| `frame_id` | Lecture / Écriture | Identifiant de la dernière image publiée. |
| `image_width` | Écriture | Largeur de l'image en pixels. |
| `image_height` | Écriture | Hauteur de l'image en pixels. |
| `is_image_ready` | Écriture | Indicateur de disponibilité d'une image. |
| `camera_running` | Lecture | État de l'acquisition. |
| `exposure_ms` | Lecture / Écriture | Temps d'exposition en ms. |
| `gain` | Lecture / Écriture | Gain de la caméra. |
| `frame_rate` | Lecture / Écriture | Cadence d'acquisition en images/s. |
| `black_level` | Lecture / Écriture | Niveau du noir. |

Dans la configuration SHM, l'interface lit les images publiées par le programme caméra.

Lorsqu'une autre source est utilisée, l'interface peut publier elle-même les images pour permettre leur analyse par le réseau de neurones.

### 3.2. Filtrage et réseau de neurones

| Variable | Accès | Description |
|---|---|---|
| `traitement_profil_active` | Lecture / Écriture | Activation du traitement par profil. |
| `decalage` | Lecture | Décalage de la fibre calculé par le filtrage, en mm. |
| `t_decalage` | Lecture | Horodatage de la mesure du décalage. |
| `predict_active` | Lecture / Écriture | Activation du réseau de neurones. |
| `prediction_fibre` | Lecture | Résultat de la prédiction neuronale. |

Le résultat `prediction_fibre` contient notamment les champs suivants :

| Champ | Description |
|---|---|
| `frame_id` | Identifiant de l'image analysée. |
| `fiber_center` | Position verticale prédite du cœur, en pixels. |
| `error` | Information relative à une éventuelle erreur. |

L'identifiant de trame permet de vérifier que la prédiction correspond à une image suffisamment récente.

Le décalage publié par le filtrage n'est plus considéré comme disponible lorsque sa dernière mesure date de plus de deux secondes.

### 3.3. Platine motorisée

| Variable | Accès | Description |
|---|---|---|
| `platine_active` | Lecture / Écriture | Autorisation générale des déplacements. |
| `connecte` | Lecture | État de connexion de la platine. |
| `current_position` | Lecture | Positions des axes, utilisées en µm par l'interface. |
| `commande_stepper` | Écriture | Commande transmise au stepper. |
| `etat_stepper` | Lecture | Informations relatives aux mouvements. |
| `etat_asservissement` | Lecture | État de l'asservissement. |
| `CIBLE_Y` | Écriture | Position cible en mm. |
| `POS_y` | Écriture | Position de la platine en mm, publiée par l'interface hors commande SHM. |

### 3.4. Unités et conversions

L'interface graphique travaille principalement en micromètres, tandis que les variables `decalage`, `CIBLE_Y` et `POS_y` sont exprimées en millimètres.

La conversion utilisée est :

\[
1\ \mathrm{mm}=1000\ \mu\mathrm{m}
\]

Cette distinction doit être respectée lors des échanges de données entre les programmes.

## 4. Échanges entre les programmes

### 4.1. Sélection du traitement

L'interface utilise deux variables pour sélectionner le traitement de la vue.

| Mode | `traitement_profil_active` | `predict_active` |
|---|---|---|
| Profil | `True` | `False` |
| Réseau | `False` | `True` |
| Aucun | `False` | `False` |

L'exclusivité des traitements est gérée par `main_interface.py`, et non par les fonctions `get()` et `set()`.

Le module `capture.py` lit également ces variables pour identifier le traitement utilisé lors des enregistrements.

### 4.2. Commandes de la platine

La classe `StageShm` de `main_interface.py` transmet les commandes au programme stepper.

Une commande de déplacement relatif possède par exemple la structure suivante :

```python
{
    "id": time.time(),
    "action": "jog",
    "axe": "y",
    "um": 10.0
}
```

Les différentes actions utilisées par l'interface sont :

| Action | Rôle |
|---|---|
| `home` | Référencement de la platine. |
| `goto` | Déplacement absolu. |
| `jog` | Déplacement relatif. |
| `start` | Démarrage de l'asservissement. |
| `stop` | Arrêt de l'asservissement. |

L'identifiant `id` est construit à partir de l'heure courante.

L'axe est récupéré dans l'état de l'asservissement. Par défaut, l'axe `y` est utilisé lorsque cette information n'est pas disponible.

L'exécution effective des commandes est réalisée par le programme stepper.

## 5. Utilisation

Le fichier `interface_to_shm_header.py` n'est pas destiné à être exécuté seul. Il est importé par les autres modules du dossier `interface/` :

```python
import interface_to_shm_header as shm
```

La mémoire partagée doit être initialisée avant l'utilisation des fonctions de lecture et d'écriture. Le lancement général est assuré par `main.py`.

Voir également :

- [Interface principale](main_interface.md)
- [Capture et enregistrement](capture.md)