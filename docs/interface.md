---
icon: lucide/monitor
---

# Interface

# Système automatisé de détection et de positionnement d'une fibre optique

## 1. Présentation générale

### 1.1. Contexte et objectif

Cette section met en valeur le dispositif développé assurer le positionnement automatique d'une fibre optique à partir de son observation par caméra. Il repose sur l'association d'un système d'acquisition d'images, d'un algorithme de traitement d'image, d'une platine de translation motorisée et d'un système de commande en boucle fermée.

L'objectif principal est de déterminer la position transversale de la fibre dans le champ de vision de la caméra, puis de corriger son déplacement afin de faire coïncider son centre géométrique, ou celui de son cœur, avec le centre de l'image.

L'ensemble est piloté par une interface graphique développée avec la bibliothèque Python NiceGUI.

### 1.2. Principe général de fonctionnement

Le principe peut être résumé par la chaîne fonctionnelle suivante :

**Acquisition → Détection → Mesure → Calcul de l'erreur → Commande de la platine → Nouvelle acquisition.**

---

## 2. Architecture générale du système

### 2.1. Organisation logicielle

Le programme principal repose sur plusieurs modules indépendants, chacun assurant une fonction spécifique.

| Module | Fonction principale |
|---|---|
| `main_interface.py` | Gestion générale du système, interface graphique et asservissement |
| `filtrage.py` | Acquisition et traitement des images, détection géométrique de la fibre |
| `camera_connection.py` | Communication avec la caméra IDS, selon la configuration de la source |
| `interface_to_shm_header.py` | Gestion des échanges de données en mémoire partagée |
| Module de prédiction | Exécution du réseau de neurones et publication des prédictions |
| `zaber_motion` | Communication et commande de la platine motorisée Zaber |

Le programme principal assure la coordination de ces différents éléments. Il centralise les informations issues de la caméra, du traitement d'image et de la platine, puis les transmet à l'interface graphique.

### 2.2. Architecture fonctionnelle

Le système peut être décomposé en quatre sous-ensembles :

**1. Sous-système d'acquisition**

Il assure la récupération des images provenant de la caméra. Le programme peut également fonctionner à partir d'une vidéo enregistrée ou d'une image importée.

**2. Sous-système de traitement et de détection**

Il estime la position de la fibre à partir de l'image acquise. Deux méthodes de détection peuvent être sélectionnées :
- la détection par analyse du profil d'intensité lumineuse ;
- la détection par réseau de neurones.

**3. Sous-système de commande**

Il assure le pilotage de la platine Zaber. Il comprend les commandes de déplacement manuel, de positionnement absolu et de référencement, ainsi que l'algorithme de correction automatique.

**4. Sous-système de supervision**

Il repose sur l'interface graphique NiceGUI. Il permet de visualiser les images, de sélectionner les méthodes de détection, de modifier les paramètres expérimentaux et de suivre les grandeurs mesurées.

### 2.3. Communication par mémoire partagée (SHM)

La communication entre le programme principal et le module de prédiction repose sur un mécanisme de mémoire partagée (*Shared Memory*, SHM).

Le programme principal publie notamment les informations suivantes :

| Variable SHM | Description |
|---|---|
| `camera_frame` | Image acquise, horodatage et identifiant de trame |
| `image_width` | Largeur de l'image en pixels |
| `image_height` | Hauteur de l'image en pixels |
| `is_image_ready` | Indicateur de disponibilité d'une image |
| `frame_id` | Identifiant de la dernière image publiée |
| `predict_active` | Activation du traitement neuronal |
| `prediction_fibre` | Résultat de la prédiction du réseau |
| `traitement_profil_active` | Activation du traitement par profil |
| `platine_active` | Autorisation générale de déplacement de la platine |
| `POS_y` | Position mesurée de la platine, exprimée en millimètres |
| `CIBLE_Y` | Position cible, exprimée en millimètres |

L'identifiant `frame_id` permet d'associer une prédiction à l'image qui lui correspond. Il est ainsi possible de vérifier que le résultat du réseau neuronal n'est pas trop ancien par rapport à l'image actuellement affichée.

Cette précaution est particulièrement importante en acquisition vidéo, où les images sont produites en continu.

---

## 3. Méthodes de détection de la fibre optique

Le programme permet de sélectionner deux approches de détection. Elles sont mutuellement exclusives dans l'interface graphique.

### 3.1. Panneau de commande

Le panneau droit regroupe les commandes mécaniques et les paramètres de l'asservissement.

Il permet :
- d'autoriser ou d'interdire les déplacements ;
- de commander la platine manuellement ;
- de choisir la méthode de détection ;
- de sélectionner la cible de centrage ;
- d'inverser le sens de correction ;
- de démarrer ou d'arrêter l'asservissement.

### 3.2. Suivi temporel des mesures

L'interface conserve les 150 dernières valeurs de l'erreur et de la position de la platine.

Ces données sont représentées sous forme de courbes temporelles.

La visualisation permet notamment d'observer :
- la convergence vers la position de référence ;
- les oscillations éventuelles ;
- la stabilité de la position finale ;
- l'évolution de la position mécanique pendant le centrage.

Une statistique de l'erreur sur les dernières mesures est également calculée sous la forme :

\[
\overline e=
\frac{1}{N}\sum_{i=1}^{N}e_i
\]

et :

\[
\sigma_e=
\sqrt{
\frac{1}{N}\sum_{i=1}^{N}
(e_i-\overline e)^2
}
\]

Elle permet d'apprécier l'erreur moyenne et sa dispersion sur la fenêtre temporelle considérée.

---

## 4. Sécurité et gestion des erreurs

Plusieurs mécanismes sont prévus afin de limiter les situations de fonctionnement anormal.

### 4.1. Protection mécanique

Les déplacements absolus et relatifs sont soumis à des limites définies dans la classe `Stage`.

L'autorisation générale des déplacements doit également être activée.

### 4.2. Protection de l'asservissement

Le programme interrompt l'asservissement :
- lorsque les déplacements de la platine sont interdits ;
- lorsqu'une erreur de commande mécanique survient ;
- lorsque l'erreur de centrage augmente de manière répétée.

### 4.3. Gestion des erreurs d'acquisition et de détection

En cas d'absence d'image, d'échec d'acquisition ou d'erreur pendant le traitement, un message d'état est transmis à l'interface.

Le programme tente de maintenir l'application graphique opérationnelle, même lorsque certaines opérations ne peuvent pas être réalisées.

### 4.4. Synchronisation des accès matériels

Un verrou (`threading.Lock`) est utilisé pour protéger les accès à la caméra et à la platine.

Cette précaution évite que plusieurs opérations concurrentes sollicitent simultanément les mêmes ressources matérielles.

La boucle principale fonctionne dans un thread distinct de celui utilisé par l'interface graphique.

---

## 5. Paramètres principaux du système

Les valeurs ci-dessous correspondent aux valeurs par défaut définies dans le code. Elles ne constituent pas nécessairement les paramètres optimaux du dispositif expérimental.

| Paramètre | Valeur initiale | Rôle |
|---|---:|---|
| `kp` | 0,7 | Gain proportionnel |
| `deadband_um` | 1 µm | Tolérance de centrage |
| `max_step_um` | 50 µm | Déplacement maximal par correction |
| `CONTROL_DT` | 0,3 s | Intervalle minimal entre corrections |
| `FRAME_DT` | 0,03 s | Temporisation de la boucle d'acquisition |
| `NEURAL_MAX_LAG` | 10 images | Retard maximal accepté en mode Live |
| Vitesse du stage | 1,5 mm/s | Vitesse nominale de déplacement |
| Position minimale | 1000 µm | Limite basse de déplacement absolu |
| Position maximale | 24000 µm | Limite haute de déplacement absolu |
| Déplacement relatif maximal | 100 µm | Limite d'une commande manuelle relative |

---

## 6. Limites actuelles et perspectives d'amélioration

### 6.1. Intégration de la détection neuronale dans l'asservissement

La prédiction du réseau neuronal est actuellement indépendante de la boucle de commande.

Une évolution importante consisterait à utiliser directement la position prédite pour calculer l'erreur de centrage et commander la platine.

Il serait alors possible de comparer expérimentalement les performances des deux méthodes de détection dans des conditions identiques.

### 6.2. Caractérisation de l'asservissement

Les paramètres proportionnels sont actuellement définis par défaut.

Une étude expérimentale pourrait être menée pour déterminer leur influence sur :
- le temps de convergence ;
- la précision finale ;
- les oscillations autour de la position de référence ;
- la sensibilité aux fluctuations de détection.

### 6.3. Validation de l'étalonnage spatial

La précision des mesures géométriques dépend directement de la valeur du coefficient \(\mu m/px\).

Une procédure d'étalonnage devrait être mise en place et documentée afin de quantifier l'incertitude associée aux mesures.

### 6.4. Amélioration de la robustesse de la détection

Les performances de la détection pourraient être étudiées en fonction :
- de l'exposition ;
- du gain de la caméra ;
- du contraste ;
- de la qualité de l'image ;
- de l'inclinaison de la fibre ;
- des variations de position et d'éclairage.

### 6.5. Évaluation expérimentale des performances

Une validation complète nécessiterait de comparer la position estimée par le système avec une référence indépendante.

Les indicateurs pertinents seraient notamment :
- l'erreur absolue de positionnement ;
- la répétabilité du centrage ;
- le temps nécessaire à la convergence ;
- la stabilité de la position finale ;
- le taux de détection correcte ;
- la robustesse aux perturbations.

---
