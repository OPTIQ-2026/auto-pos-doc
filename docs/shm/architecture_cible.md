# Architecture cible - Système d’auto-positionnement

- **Projet :** `auto-pos` - Master OPTIQ
- **Nature du document :** description de l’architecture visée au démarrage
- **Important :** cette architecture décrit la cible fonctionnelle, pas la garantie que tous ses éléments sont présents ou validés dans le dépôt livré.
- **Auteur :** Emilien Lecron--Devauchelle
  
## 1. Objectif architectural

Le système est organisé en cinq programmes Python indépendants : l’interface, l’acquisition caméra, le contrôle des platines, le filtrage et la prédiction. Chaque programme porte une responsabilité fonctionnelle et communique avec les autres au moyen d’un contrat de variables défini dans `SHARED_VARIABLES`.

Le découplage recherché repose sur trois règles :

1. Aucun des cinq programmes ne pilote directement l’implémentation interne d’un autre.
2. Les échanges de données et de commandes entre eux passent par la SHM, avec des noms, structures et unités communs.
3. Le filtrage et le réseau sont deux approches indépendantes pour estimer le centre de la fibre à partir des images de la caméra. Ils ne s’appellent pas directement et ne sont pas l’un le contrôleur de l’autre.
4. L’interface commande et observe le système via la SHM; elle n’intègre ni le pilote caméra, ni le contrôle des platines, ni les calculs des modules de traitement.

```text
                         main.py
          initialise la SHM et démarre les processus
                           │
        ┌──────────┬───────┼───────┬──────────┐
        │          │       │       │          │
        ▼          ▼       ▼       ▼          ▼
    Interface   Caméra  Filtrage Réseau   Contrôle des
                                        platines (stepper)
        │          │       │       │          │
        └──────────┴───────┴───────┴──────────┘
                           ↕
                     SHM partagée
```

`main.py` initialise la SHM et lance les cinq programmes comme processus frères qui s’exécutent en parallèle. Il n’achemine pas les données entre eux. Chaque processus lit et publie les variables dont il est responsable dans la SHM; aucune flèche ne représente un appel direct d’un programme métier vers un autre.

Le filtrage et le réseau proposent chacun, indépendamment, une estimation du centre de la fibre. Le mode utilisé par l’asservissement doit être sélectionné au moyen d’un contrat explicite. Le réseau n’est pas, par défaut, le pilote du stepper.

L’isolation des processus a également un objectif de sûreté opérationnelle. Une défaillance de l’interface ou d’un traitement ne doit pas faire planter le processus qui possède le matériel ni interrompre implicitement sa séquence de commandes. Cette isolation réduit la propagation des pannes; elle ne remplace pas les règles d’arrêt sûr nécessaires lorsque la caméra ou une mesure devient indisponible.

## 2. Responsabilités des processus

| Processus | Responsabilité cible | Échanges SHM principaux |
|---|---|---|
| **Orchestrateur (`main.py`)** | Initialiser les segments et lancer les cinq processus indépendants. Surveiller les défaillances et ne pas arrêter automatiquement les processus non concernés par la panne d’un autre module. Réserver la suppression de la SHM à l’arrêt coordonné du système. | Cycle de vie et supervision; aucune logique métier. |
| **Interface utilisateur** | Afficher les images, résultats et états; publier les réglages, choix de méthode et commandes opérateur. | Lit les variables d’état et de résultat; écrit les commandes et réglages prévus au contrat. Ne possède pas les pilotes ni les boucles des autres modules. |
| **Acquisition caméra** | Être l’unique propriétaire du pilote caméra, acquérir les trames et publier chaque nouvelle image avec son identifiant et ses métadonnées. | Écrit `camera_frame`, puis `frame_id`; publie l’état caméra; lit les réglages de caméra demandés par l’interface. |
| **Filtrage** | Consommer les trames et estimer le centre de la fibre par l’approche de traitement classique. | Lit `camera_frame`; publie sa propre estimation et son horodatage, notamment via `decalage` et `t_decalage`. |
| **Prédiction** | Consommer les mêmes trames indépendamment et estimer le centre de la fibre par l’approche réseau de neurones. | Lit `camera_frame` et son indicateur d’activation; publie son résultat distinct, notamment via `prediction_fibre`. |
| **Contrôle des platines (stepper)** | Être l’unique propriétaire des connexions aux platines, de l’exécution des séquences et de l’asservissement. Conserver l’état de ses commandes dans son propre processus, indépendamment de la disponibilité de l’interface et des traitements. | Lit les commandes et la mesure de retour sélectionnée; publie les positions, `etat_stepper`, `etat_asservissement` et l’état de connexion. |

Un module peut disposer d’un mode simulé pour les essais hors matériel. Ce mode doit être identifié et isolé du chemin normal, afin qu’une source de test ne publie pas simultanément ses images avec le processus caméra réel.

## 3. Flux de données

### 3.1 Acquisition vers les traitements

1. La caméra produit une trame.
2. Elle publie le paquet `camera_frame`, qui contient l’image et les métadonnées requises par les consommateurs.
3. Elle met à jour `frame_id` après la publication du paquet. Le numéro sert à repérer une nouvelle trame.
4. Le filtrage et le processus de prédiction lisent indépendamment les mêmes trames. Ce sont deux méthodes de mesure distinctes du centre de la fibre; leurs résultats ne doivent pas être confondus ou écrasés dans une seule variable sans sélection explicite.

Le contrat d’image doit préciser au minimum le type et la forme de l’image, les champs du paquet, le sens des horodatages, l’unité des mesures et la taille maximale admissible.

### 3.2 Traitement classique et prédiction

- Le **filtrage** publie son estimation de position et le temps associé. Une mesure sans horodatage ne permet pas au contrôleur de vérifier si elle est encore assez récente.
- Le **réseau neuronal** publie séparément son estimation et les métadonnées permettant de la rattacher à une trame. Il ne modifie pas directement l’interface et ne commande pas directement les moteurs.
- L’interface sélectionne ou affiche la méthode et les résultats via les indicateurs prévus. La règle de sélection entre les deux estimations doit être définie dans le contrat fonctionnel, plutôt que réimplémentée différemment dans plusieurs modules.

### 3.3 Commande et retour des platines

1. L’opérateur donne une commande dans l’interface.
2. L’interface publie une commande structurée dans `commande_stepper` et, si nécessaire, met à jour l’autorisation `platine_active`.
3. Le contrôleur stepper lit et traite la commande.
4. Le contrôleur publie la position et l’état d’exécution; l’interface affiche ce retour.
5. Pour l’asservissement, le contrôleur consomme la variable de mesure choisie, accompagnée de son horodatage, puis publie l’état de la boucle.

Les anciennes consignes scalaires telles que `CIBLE_X`/`CIBLE_Y` ne doivent pas constituer un second protocole implicite si le contrôleur attend des commandes structurées. Un seul format de commande doit être retenu et documenté.

Les séquences de déplacement et leur état d’exécution appartiennent au processus stepper. La perte ou le redémarrage de l’interface, du filtrage ou du réseau ne doit ni réinitialiser cette séquence ni fermer la connexion matérielle détenue par le stepper. Lorsque la boucle fermée dépend d’une mesure devenue absente ou périmée, le contrôleur doit appliquer une politique définie (par exemple refuser une nouvelle correction et signaler l’état), plutôt que d’utiliser silencieusement une ancienne mesure.

## 4. Contrat de données commun

Pour chaque variable de `SHARED_VARIABLES`, le contrat devrait préciser :

| Propriété | Question à documenter |
|---|---|
| Nom | Quel identifiant exact tous les processus utilisent-ils? |
| Producteur | Quel processus est autorisé à écrire la valeur? |
| Consommateur(s) | Quels processus peuvent la lire? |
| Type et structure | Valeur scalaire, tableau ou dictionnaire? Quels champs obligatoires? |
| Unité | Pixels, µm, mm, secondes ou millisecondes? |
| Temporalité | Quelle trame ou quelle commande la valeur décrit-elle? |
| Taille maximale | La valeur sérialisée tient-elle dans le segment alloué? |
| Valeur initiale et invalidité | Que signifie `None`, `False` ou une valeur par défaut? |
| Synchronisation | Une variable suffit-elle, ou plusieurs valeurs doivent-elles être cohérentes ensemble? |

L’accès doit se faire via un adaptateur de module offrant `get(nom)` et `set(nom, valeur)`. Les adaptateurs peuvent proposer un mode local pour les tests unitaires, mais une variable qui doit traverser les processus doit obligatoirement passer par `_read`/`_write` et être déclarée dans `SHARED_VARIABLES`.

Pour la sémantique exacte des adaptateurs et la comparaison avec la template, consulter [shm_interface.md](./shm_interface.md). Le registre et le cycle de vie des segments sont décrits dans [shm_documentation.md](./shm_documentation.md).

## 5. Cycle d’exécution cible

1. `main.py` initialise les segments SHM puis démarre chaque programme dans son propre processus.
2. Les cinq processus exécutent leurs responsabilités indépendamment et échangent les données ou commandes par la SHM.
3. La défaillance d’un processus est détectée et signalée sans arrêt automatique des processus non concernés.
4. Le processus stepper conserve la responsabilité de ses séquences et applique les règles prévues si une nouvelle mesure de retour n’est plus disponible.
5. Lors d’un arrêt global demandé ou requis, les processus sont arrêtés de manière coordonnée avant la suppression de la SHM.

Les traitements ne doivent pas démarrer en supposant qu’une donnée est déjà disponible. Ils doivent distinguer un état initial (`None`, identifiant de trame initial) d’une mesure valide, gérer l’absence de nouvelles trames et publier leurs états d’erreur selon le contrat.

## 6. Isolation des pannes et protection du matériel

L’exécution dans des processus séparés vise à limiter la propagation d’une panne logicielle. La défaillance de l’interface ou d’une méthode d’analyse ne doit pas faire terminer le processus caméra ni le processus stepper. Le stepper reste seul propriétaire de la connexion aux platines et de l’état de ses commandes; une interface qui se ferme ne doit pas interrompre implicitement une commande déjà prise en charge.

| Processus en panne | Comportement attendu des autres processus | Comportement attendu du stepper |
|---|---|---|
| Interface | Caméra et traitements continuent; le processus stepper reste actif. | Conserve l’état des commandes déjà acceptées; aucune nouvelle commande opérateur n’est reçue tant que l’interface est indisponible. |
| Filtrage | Caméra, réseau, interface et stepper ne terminent pas du seul fait de cette panne. | Reste actif; n’utilise pas une mesure de filtrage périmée. Le comportement de la boucle fermée à la perte de sa source de mesure doit être défini. |
| Réseau | Caméra, filtrage, interface et stepper ne terminent pas du seul fait de cette panne. | Continue selon la source de mesure sélectionnée; ne dépend pas du processus réseau si le mode classique est actif. |
| Caméra | L’interface, le stepper et les traitements restent actifs et signalent l’absence de nouvelles trames. | Reste actif; aucune nouvelle correction ne doit utiliser silencieusement une mesure devenue périmée. |
| Stepper | Les autres processus restent actifs et peuvent signaler l’indisponibilité du contrôleur. | Comme ce processus possède la connexion matérielle, sa propre panne ne peut pas être compensée par l’isolation des autres modules. L’état matériel sûr, la perte de connexion et la reprise doivent être spécifiés et testés. |

Cette architecture améliore le cloisonnement logiciel, mais ne constitue pas à elle seule une garantie de sécurité fonctionnelle. Les platines et séquences réelles exigent une stratégie explicite pour les commandes en cours, les pertes de retour, les délais de surveillance et la reprise après erreur.

**Écart avec l’orchestrateur livré :** dans la version décrite par `main_documentation.md`, `main.py` cesse la surveillance dès qu’un processus enfant se termine, puis arrête les autres. Ce comportement est différent de l’objectif d’isolation ci-dessus; le démarrage de processus distincts ne suffit donc pas, dans l’état actuel, à garantir qu’une panne reste limitée au module concerné.

## 7. Critères d’intégration de l’architecture cible

L’architecture peut être considérée comme intégrée lorsque les vérifications suivantes sont reproductibles :

1. Chacun des cinq programmes peut être lancé dans son propre processus et échange avec les autres uniquement par la SHM.
2. Une trame écrite par la caméra est lue par au moins un autre processus sous le même nom et avec la structure documentée.
3. Les sorties de filtrage et de prédiction sont visibles par leurs consommateurs avec l’identifiant de trame et l’horodatage attendus.
4. Une commande publiée par l’interface est traitée par le stepper et un état de retour est lu par l’interface.
5. Les tests de communication passent avec des sources simulées avant les essais sur les appareils réels.
6. La panne d’un programme non matériel ne fait pas terminer les autres processus; l’état et le traitement de l’erreur sont signalés.
7. La perte de trames ou de mesures n’interrompt pas inopinément le processus stepper; les règles de poursuite, de refus de commande ou d’arrêt sont documentées et testées.
8. L’arrêt global du système et les erreurs d’accès à la SHM ont un comportement connu et documenté.

Cette architecture décrit la séparation et les flux visés; l’état d’implémentation et les écarts observés sont traités séparément dans [bilan.md](./bilan.md).
