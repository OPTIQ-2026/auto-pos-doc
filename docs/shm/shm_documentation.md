# Documentation technique - Mémoire partagée (SHM)

- **Projet :** `auto-pos` - Master OPTIQ
- **Périmètre décrit :** `content/sources/shm/` et adaptateurs `*_to_shm_header.py`
- **Référence :** contenu de l’archive `projet.zip` fournie avec le projet.
- **Auteur :** Emilien Lecron--Devauchelle

## 1. Rôle et limites

La SHM fournit un mécanisme d’échange de données entre processus Python. Le processus orchestrateur initialise les variables avant de lancer les programmes enfants. Chaque variable déclarée est stockée dans son propre segment de mémoire partagée.

L’architecture visée sépare l’acquisition, le filtrage, la prédiction, le pilotage des platines et l’interface. La description des rôles et des flux prévus est présentée dans [architecture_cible.md](./architecture_cible.md). La présence de l’infrastructure SHM ne garantit toutefois pas, à elle seule, que tous les programmes respectent le contrat : les noms de variables doivent être déclarés et les adaptateurs de chaque module doivent les utiliser correctement. Des écarts constatés dans l’archive sont détaillés à la section 7.

La SHM est locale à la machine. Elle ne constitue ni un mécanisme réseau, ni une base de données persistante. Les valeurs sont sérialisées à chaque lecture et écriture.

## 2. Fichiers et responsabilités

| Fichier | Responsabilité |
|---|---|
| `content/sources/shm/shm_config.py` | Registre `SHARED_VARIABLES` : noms, valeurs initiales et tailles des segments. |
| `content/sources/shm/shm_manager.py` | Création, attachement, lecture, écriture et suppression des segments. |
| `content/sources/<module>/*_to_shm_header.py` | Adaptateur utilisé par un module pour appeler le gestionnaire. Son comportement dépend de son implémentation. |
| `main.py` | Initialise la SHM avant le lancement des processus et la supprime après leur arrêt. |

## 3. Registre des variables

`DEFAULT_SHM_SIZE` vaut `1024 * 1024` octets (1 Mio). Sauf exception indiquée ci-dessous, chaque variable reçoit un segment de cette taille. Les types et descriptions sont indicatifs : le registre ne vérifie pas le type de chaque valeur écrite.

### Caméra et images

| Nom | Valeur initiale | Taille | Usage prévu |
|---|---:|---:|---|
| `camera_connecter` | `False` | 1 Mio | État de connexion de la caméra. |
| `camera_running` | `False` | 1 Mio | Indique qu’une acquisition est en cours. |
| `camera_error` | `""` | 1 Mio | Message d’erreur caméra. |
| `exposure_ms` | `0.0` | 1 Mio | Temps d’exposition en millisecondes. |
| `gain` | `0.0` | 1 Mio | Gain caméra. |
| `black_level` | `0.0` | 1 Mio | Niveau de noir. |
| `contrast` | `0.0` | 1 Mio | Réglage de contraste. |
| `um_per_pixel` | `0.0` | 1 Mio | Étalonnage spatial en µm/pixel. |
| `frame_rate` | `0.0` | 1 Mio | Cadence d’acquisition. |
| `is_image_ready` | `False` | 1 Mio | Indicateur de disponibilité déclaré dans le registre. |
| `camera_frame` | `None` | **10 Mio** | Trame publiée sous forme de valeur Python (dans le chemin caméra observé : dictionnaire contenant notamment l’image et ses métadonnées). |
| `frame_id` | `-1` | 1 Mio | Identifiant de la dernière trame publiée. |
| `image_width` | `0` | 1 Mio | Largeur de l’image. |
| `image_height` | `0` | 1 Mio | Hauteur de l’image. |

### Traitement et mesure

| Nom | Valeur initiale | Taille | Usage prévu |
|---|---:|---:|---|
| `traitement_profil_active` | `False` | 1 Mio | Sélection du traitement classique par profil. |
| `fiber_center` | `None` | 1 Mio | Centre de fibre, si publié par le module concerné. |
| `fiber_fit` | `None` | **10 Mio** | Résultat géométrique destiné notamment à la visualisation. |
| `decalage` | `None` | 1 Mio | Écart mesuré entre fibre et centre image, documenté en mm. |
| `t_decalage` | `None` | **1024 octets** | Horodatage associé à la mesure de décalage. |

### Platines et asservissement

| Nom | Valeur initiale | Taille | Usage prévu |
|---|---:|---:|---|
| `connecte` | `False` | 1 Mio | État de connexion des platines. |
| `platine_active` | `False` | 1 Mio | Autorisation de mouvement. |
| `CIBLE_X`, `CIBLE_Y` | `0.0` | 1 Mio chacune | Consignes de position. |
| `POS_x`, `POS_y` | `0.0` | 1 Mio chacune | Positions publiées en mm. |
| `offset_x`, `offset_y` | `0.0` | 1 Mio chacune | Décalages de consigne. |
| `VITESSE` | `0.0` | 1 Mio | Vitesse de déplacement. |
| `X_MIN`, `X_MAX`, `Y_MIN`, `Y_MAX` | `0.0` | 1 Mio chacune | Limites logicielles déclarées. |
| `current_position` | `None` | 1 Mio | Position publiée sous forme de dictionnaire; le contrôleur actuel publie les positions en µm. |
| `etat_asservissement` | `None` | 1 Mio | État et message de la boucle d’asservissement. |
| `etat_stepper` | `None` | 1 Mio | État et horodatages du dernier mouvement. |
| `commande_stepper` | `None` | 1 Mio | Commande structurée destinée au contrôleur. |

### Réseau de neurones

| Nom | Valeur initiale | Taille | Usage prévu |
|---|---:|---:|---|
| `predict_active` | `False` | 1 Mio | Activation de la prédiction. |
| `prediction_fibre` | `None` | **4096 octets** | Résultat de prédiction et métadonnées associées. |

## 4. Fonctionnement du gestionnaire

### Nommage

Le nom système du segment est construit à partir du préfixe `auto-pos-shm` et des 16 premiers caractères de l’empreinte SHA-256 du nom de variable. Le calcul est déterministe : deux processus qui utilisent le même nom accèdent au même segment.

### Sérialisation et synchronisation

`shm_manager.py` sérialise les objets Python avec `pickle`. Chaque segment commence par un en-tête de 8 octets indiquant la taille des données sérialisées. Une lecture ou une écriture est protégée par un verrou `FileLock` propre à la variable; les fichiers de verrouillage sont conservés dans le répertoire temporaire `physproj_locks`.

Les appels sont synchronisés variable par variable, pas comme une transaction portant sur plusieurs variables. Par exemple, la trame et son numéro sont deux écritures distinctes. Le code caméra publie le contenu de `camera_frame` avant de mettre à jour `frame_id`, afin que le consommateur ne voie pas un nouvel identifiant avant la trame correspondante.

La taille allouée est une limite, non une taille ajustée automatiquement. Une valeur sérialisée trop volumineuse provoque une `ValueError`. Une variable absente du registre provoque une `KeyError` au niveau du gestionnaire.

### Cycle de vie

1. `main.py` appelle `_initialize()` avant de créer les processus enfants.
2. `_initialize()` crée un segment par entrée de `SHARED_VARIABLES` et y écrit sa valeur initiale. Un segment déjà existant est signalé comme erreur plutôt que réutilisé.
3. Les processus accèdent aux segments par `_read()` et `_write()`.
4. Après l’arrêt des processus enfants, `_unlink_all()` supprime les segments créés par l’orchestrateur et ferme ses connexions.

Le gestionnaire désactive le suivi automatique des segments lorsque la version de Python propose le paramètre `track`. Le nettoyage reste sous la responsabilité de l’orchestrateur.

## 5. Utilisation par un module

Depuis un processus enfant démarré par `main.py`, un adaptateur correctement configuré s’utilise généralement ainsi :

```python
import filtrage_to_shm_header as shm

frame = shm.get("camera_frame")
shm.set("decalage", 0.0)
```

Le nom passé à `get` ou `set` doit correspondre à une entrée de `SHARED_VARIABLES` pour que la valeur soit partagée. Il faut également s’assurer que l’adaptateur choisi délègue effectivement au gestionnaire pour cette variable.

Pour le fonctionnement précis des adaptateurs, les différences entre le mode local et le mode partagé, ainsi que l’analyse de chaque interface livrée, consulter [shm_interface.md](./shm_interface.md).

## 6. Structures échangées par les modules observés

- **Caméra :** `camera_connection.py` publie `camera_frame`, puis `frame_id`. Le filtrage lit ces deux variables. La trame est un dictionnaire et non un tableau image brut.
- **Filtrage :** `main_filtrage.py` publie `decalage` et `t_decalage`, lus par le stepper. Il publie également une mesure plus détaillée sous le nom `mesure_fibre`.
- **Stepper :** `main_stepper.py` lit `commande_stepper`, publie `current_position`, `POS_x`, `POS_y`, `etat_stepper` et `etat_asservissement`.
- **Interface réseau :** la variante `interface_reseau/main_interface.py` lit/écrit plusieurs variables du registre, dont `commande_stepper`, les indicateurs de mode, les positions et les mesures.

Ces échanges décrivent les chemins présents dans les fichiers consultés, pas une garantie de fonctionnement de bout en bout.

## 7. Écarts et précautions d’intégration constatés

Les points suivants sont vérifiables dans l’archive fournie et doivent être pris en compte avant de présenter la SHM comme un contrat pleinement respecté :

1. **`mesure_fibre` et `arret_demande` ne figurent pas dans `SHARED_VARIABLES`.** L’adaptateur du filtrage les conserve dans des variables globales locales au processus. Une autre application ne peut donc pas lire la mesure détaillée ou demander l’arrêt par ces noms via cet adaptateur. En revanche, `decalage` et `t_decalage` sont bien déclarées et passent par la SHM.
2. **L’adaptateur de l’interface principale n’est pas raccordé au registre.** `interface_to_shm_header.py` vérifie les noms dans ses variables globales, mais ne déclare pas les variables SHM et ne consulte pas `SHARED_VARIABLES`. Ses appels `get`/`set` échouent donc avant l’accès au gestionnaire pour les noms utilisés par l’interface. De plus, `interface/main_interface.py` demande `current_image`, alors que la caméra publie `camera_frame`; même une correction de l’adaptateur ne suffirait pas à résoudre ce décalage de nom.
3. **Les adaptateurs ne sont pas équivalents.** Certains délèguent les variables déclarées au gestionnaire et conservent les autres localement; d’autres appellent directement `_read`/`_write`. Il faut vérifier l’adaptateur du module concerné plutôt que supposer qu’un nom inconnu devient automatiquement partagé.
4. **Il existe plusieurs variantes d’interface.** Elles n’utilisent pas toutes les mêmes sources d’image ni les mêmes chemins de traitement. La sélection du programme à lancer doit donc être explicite.

Pour corriger ces écarts, l’équipe doit convenir d’un contrat unique (noms, types, unités, format des dictionnaires, propriétaire en lecture/écriture), le déclarer dans `shm_config.py`, puis vérifier les échanges entre processus avant une séance sur le matériel.
