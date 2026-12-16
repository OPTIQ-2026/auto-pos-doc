# Interface des modules avec la mémoire partagée

- **Projet :** `auto-pos` - Master OPTIQ
- **Périmètre :** adaptateurs `*_to_shm_header.py` et leur utilisation par les modules
- **Référence de conception :** [shm-framework](https://github.com/EmilienL-D/shm-framework)
- **Auteur :** Emilien Lecron--Devauchelle

Ce document précise le rôle de l’interface entre un programme métier et `shm_manager.py`. Il décrit à la fois le modèle de la template et l’état des adaptateurs présents dans le projet. Ces deux éléments ne sont pas strictement identiques.

## 1. Rôle de l’adaptateur

Chaque module utilise un fichier `*_to_shm_header.py` pour accéder aux variables par leur nom au moyen de deux fonctions :

| Fonction | Rôle |
|---|---|
| `get(nom)` | Lit et retourne la valeur associée au nom demandé. |
| `set(nom, valeur)` | Publie une nouvelle valeur sous ce nom. |

Le programme métier devrait dépendre de cet adaptateur plutôt que de connaître le fonctionnement interne des segments. Le nom, le format et les unités d’une donnée doivent rester identiques chez son producteur et chez ses consommateurs.

Le trajet d’une lecture ou d’une écriture en mode partagé est :

```text
Programme métier
       |
       v
adaptateur du module : get(nom) / set(nom, valeur)
       |
       v
shm_manager : _read(nom) / _write(nom, valeur)
       |
       v
SHARED_VARIABLES -> segment correspondant -> processus consommateur
```

`shm_manager` n’accepte que les noms déclarés dans `SHARED_VARIABLES`. Il ne crée pas une nouvelle variable à la première écriture. La création des segments et leur initialisation sont faites au préalable par `main.py`.

## 2. Modèle de la template `shm-framework`

La template distingue deux phases :

1. **Développement local :** chaque adaptateur déclare ses variables globales. `get` et `set` consultent ou modifient ces variables dans le processus courant.
2. **Connexion à la SHM :** les fonctions d’accès de l’adaptateur sont modifiées pour appeler `_read` et `_write`. Les noms doivent alors également exister dans `SHARED_VARIABLES`.

Exemple simplifié du mode local :

```python
position = 0.0

def get(nom):
    if nom not in globals():
        raise NameError(f"Variable inconnue : {nom}")
    return globals()[nom]

def set(nom, valeur):
    if nom not in globals():
        raise NameError(f"Variable inconnue : {nom}")
    globals()[nom] = valeur
```

Exemple d’accès strict au registre SHM :

```python
from shm.shm_manager import _read, _write
from shm.shm_config import SHARED_VARIABLES

def get(nom):
    if nom not in SHARED_VARIABLES:
        raise KeyError(f"Variable non déclarée : {nom}")
    return _read(nom)

def set(nom, valeur):
    if nom not in SHARED_VARIABLES:
        raise KeyError(f"Variable non déclarée : {nom}")
    _write(nom, valeur)
```

Une variable globale ordinaire n’est pas une variable partagée. Les valeurs d’un module Python ne sont pas visibles depuis un autre processus, même si les deux programmes importent un fichier portant le même nom. Pour échanger une donnée entre processus, les deux côtés doivent accéder au même segment via un nom déclaré.

## 3. Adaptateurs présents dans le projet

Les adaptateurs livrés n’implémentent pas tous le même comportement. Il est donc nécessaire de vérifier le fichier réellement importé par chaque programme.

| Adaptateur | Comportement observé | Conséquence |
|---|---|---|
| `camera/camera_to_shm_header.py` | Les fonctions `get` et `set` lisent et modifient les variables globales locales; les appels à `_read` et `_write` sont commentés. | Ce fichier ne permet pas, dans son état actuel, d’échanger ses variables avec un autre processus. |
| `filtrage/filtrage_to_shm_header.py` | Si le nom est dans `SHARED_VARIABLES`, `get` et `set` appellent `_read` et `_write`. Sinon, ils utilisent une variable globale du module. | Certaines valeurs circulent dans la SHM et d’autres restent locales. Les noms non déclarés ne sont pas automatiquement partagés. |
| `interface/interface_to_shm_header.py` | `get` et `set` vérifient d’abord la présence du nom dans `globals()`, puis appellent `_read` ou `_write`. Aucune variable métier SHM n’est déclarée dans ce fichier et il n’importe pas `SHARED_VARIABLES`. | Les appels avec les noms employés par l’interface échouent à la vérification `globals()` avant d’atteindre le gestionnaire. L’interface ne peut donc pas accéder correctement au registre par cet adaptateur. |
| `interface_reseau/interface_to_shm_header.py` | Délègue directement `get` à `_read` et `set` à `_write`. | L’accès fonctionne pour les noms déclarés et initialisés; un nom inconnu est rejeté par le gestionnaire. |
| `stepper/stepper_to_shm_header.py` | Utilise la SHM pour les noms du registre, les variables globales locales pour les autres. Si l’import du paquet SHM échoue, il adopte un mode local en fixant `SHARED_VARIABLES` à un dictionnaire vide. | Le mode de fonctionnement dépend de la présence du paquet et de la déclaration de chaque nom. Le fallback ne transforme pas les variables locales en données inter-processus. |

Le fichier `camera/camera_to_shm_header.py` n’est pas utilisé par le programme `camera` enregistré dans `main.py`. Celui-ci lance `filtrage/camera_connection.py`, qui importe `filtrage_to_shm_header.py`. Le comportement effectif de l’acquisition doit donc être évalué à partir de cet adaptateur, et non du seul fichier `camera_to_shm_header.py`.

### Point particulier : interface générale

`interface_to_shm_header.py` conserve la garde de la template qui vérifie qu’un nom est déclaré comme variable globale. Dans la template, cette garde est cohérente avec les variables d’exemple définies en tête du fichier. Dans l’adaptateur livré, la section des variables est vide : aucun des noms tels que `camera_connecter`, `current_image` ou `CIBLE_Y` n’est donc présent dans `globals()`.

Les appels `get` et `set` sont par conséquent rejetés avant l’accès au gestionnaire. Dans `interface/main_interface.py`, certains appels sont entourés de gestionnaires d’erreurs; cela peut laisser l’interface afficher une valeur par défaut ou signaler un échec d’écriture plutôt que rendre le raccordement valide.

Il existe en outre un écart distinct de nommage : l’interface demande `current_image`, mais le processus caméra publie `camera_frame`. Corriger seulement l’adaptateur ne corrigerait pas cette différence de contrat.

## 4. Données locales et données partagées

Dans `filtrage_to_shm_header.py`, les déclarations suivantes sont des variables globales locales :

```python
arret_demande = False
current_position = 0.0
mesure_fibre = {}
```

Elles ne figurent pas dans `SHARED_VARIABLES`. L’adaptateur les retourne ou les modifie dans la mémoire du processus de filtrage; un autre processus ne voit pas ces changements.

À l’inverse, les opérations sur `decalage`, `t_decalage`, `camera_frame`, `frame_id` ou `commande_stepper` passent par la SHM quand le nom est déclaré et que l’adaptateur choisi délègue au gestionnaire.

La règle de diagnostic est donc :

```text
nom déclaré dans SHARED_VARIABLES
    + adaptateur déléguant à _read/_write
    + segments initialisés par main.py
    = échange entre processus

variable globale seulement
    = état local au processus
```

## 5. Contrats d’échange observés

| Producteur | Nom partagé | Consommateur(s) | Contrat ou limite |
|---|---|---|---|
| `camera_connection.py` | `camera_frame`, puis `frame_id` | Filtrage; interface réseau en mode `SOURCE = "shm"` | `camera_frame` est un dictionnaire contenant notamment l’image et ses métadonnées. Le producteur écrit la trame avant le nouvel identifiant. |
| `main_filtrage.py` | `decalage`, `t_decalage` | `main_stepper.py`, interfaces qui lisent ces mesures | Le décalage et son horodatage sont partagés. |
| `main_filtrage.py` | `mesure_fibre` | Aucun consommateur inter-processus via cet adaptateur | Nom absent du registre; la valeur reste locale au filtrage. |
| Interface réseau | `commande_stepper` | `main_stepper.py` | La commande est un dictionnaire contenant un identifiant, une action et, selon l’action, des paramètres. |
| `main_stepper.py` | `current_position`, `POS_x`, `POS_y`, `etat_stepper`, `etat_asservissement` | Interfaces et filtrage selon la variable | Les positions utilisent plusieurs représentations : `current_position` en µm et `POS_x`/`POS_y` en mm. |

Les clés exactes, la structure des dictionnaires, les unités et le rôle de chaque producteur doivent être traités comme un contrat d’API. La présence d’une clé dans `SHARED_VARIABLES` ne suffit pas à garantir que tous les consommateurs l’emploient.

## 6. Sémantique des lectures et écritures

- `_read` et `_write` valident le nom dans `SHARED_VARIABLES`, puis ouvrent le segment associé si nécessaire.
- Les valeurs sont sérialisées avec `pickle`. Les données lues sont désérialisées en objets Python indépendants du contenu courant du segment.
- Modifier un dictionnaire ou un tableau retourné par `get` ne publie pas la modification. Il faut appeler `set` avec la valeur modifiée.
- Chaque appel est verrouillé par variable. Une séquence `get`, modification locale, `set` n’est pas une transaction atomique : un autre processus peut écrire entre la lecture et la publication.
- La taille inscrite dans `shm_config.py` inclut les données sérialisées et l’en-tête du segment. Une valeur trop volumineuse provoque une `ValueError`.
- Lire avant l’initialisation par `main.py`, ou après suppression du segment, provoque une erreur d’attachement. L’adaptateur ne doit pas créer ou supprimer les segments.

Exemple de mise à jour correcte d’une structure :

```python
etat = shm.get("etat_asservissement") or {}
etat["message"] = "Prêt"
shm.set("etat_asservissement", etat)
```

## 7. Vérification d’un raccordement

Pour chaque échange entre deux modules :

1. Vérifier que le nom existe dans `SHARED_VARIABLES`.
2. Vérifier que l’adaptateur réellement importé délègue ce nom à `_read` et `_write`, et ne le conserve pas dans `globals()`.
3. Vérifier que `main.py` initialise la SHM avant le lancement des modules.
4. Écrire une valeur depuis le processus producteur, puis la lire depuis le processus consommateur.
5. Vérifier le type, les champs d’un éventuel dictionnaire, les unités, la taille et la valeur initiale.
6. Vérifier le comportement d’erreur pour un nom inconnu et pour une donnée trop volumineuse.

Un essai `get`/`set` dans un seul processus peut vérifier une partie de l’adaptateur, mais ne démontre pas à lui seul que la valeur est visible depuis un autre processus.

## 8. Relation avec la template

Le dépôt `shm-framework` fournit la structure de référence : registre central, gestionnaire commun et adaptateur par programme avec `get`/`set`. La variante Python de la template commence en mode local, puis connecte ces fonctions à la SHM.

Le projet `auto-pos` conserve ce principe général, mais les adaptateurs ont évolué différemment selon les modules : certains utilisent un mode hybride local/SHM, certains sont restés locaux, et d’autres appellent directement le gestionnaire. Cette différence de comportement est la raison pour laquelle l’interface doit être documentée et vérifiée module par module, et non supposée uniforme.

Pour le registre complet, les tailles des segments et le cycle de vie, consulter [shm_documentation.md](./shm_documentation.md).
