---
icon: lucide/monitor
---

# Interface

## 1. Présentation générale

### 1.1. Contexte et objectif

Cette section présente l'interface graphique développée pour assurer le positionnement automatique d'une fibre optique à partir de son observation par caméra.

Le dispositif repose sur l'association d'un système d'acquisition d'images, d'algorithmes de traitement d'image, d'une platine de translation motorisée et d'un système de commande en boucle fermée.

![Interface de positionnement automatique](../photos/fibre_interface.png)

L'objectif principal est de déterminer la position transversale de la fibre dans le champ de vision de la caméra, puis de corriger son déplacement afin de faire coïncider son centre avec le centre de l'image.

L'interface graphique est développée en Python avec la bibliothèque NiceGUI. Elle permet de centraliser les commandes et les mesures des différents programmes du projet.

### 1.2. Principe général de fonctionnement

Le principe du positionnement automatique peut être résumé par la chaîne fonctionnelle suivante :

**Acquisition → Détection → Mesure → Calcul de l'erreur → Commande de la platine → Nouvelle acquisition.**

L'interface permet également d'observer les déplacements du cœur de la fibre à l'aide d'un réseau de neurones, indépendamment de l'asservissement mécanique.

---

## 2. Organisation du code

### 2.1. Fichiers

| Fichier | Fonction principale |
|---|---|
| `interface/main_interface.py` | Gestion générale du système, interface graphique et commande de l'asservissement. |
| `interface/capture.py` | Capture de photos, enregistrement vidéo et sauvegarde des mesures. |
| `interface/interface_to_shm_header.py` | Communication avec les autres programmes par mémoire partagée. |
| `filtrage/filtrage.py` | Traitement des images, détection et mesures géométriques de la fibre. |
| `filtrage/camera_connection.py` | Communication avec la caméra IDS selon la source sélectionnée. |
| Module réseau | Estimation de la position du cœur de la fibre. |
| Module stepper | Pilotage de la platine motorisée et gestion de l'asservissement. |

Les deux modules complémentaires de l'interface sont détaillés dans les pages suivantes :

- [Capture et enregistrement](capture.md)
- [Communication avec la mémoire partagée](interface_shm.md)

### 2.2. Classes principales

Le fichier `main_interface.py` repose sur plusieurs classes permettant de séparer la gestion du matériel, le traitement des données et l'affichage graphique.

| Classe | Rôle |
|---|---|
| `Stage` | Pilotage direct d'une platine Zaber. |
| `FakeStage` | Simulation d'une platine motorisée. |
| `SimulatedCamera` | Simulation du déplacement de la fibre dans une vidéo. |
| `CameraShm` | Récupération des images et transmission des réglages de la caméra via la SHM. |
| `StageShm` | Transmission des commandes au programme stepper via la SHM. |
| `NoSource` | Permet de lancer l'interface sans source d'acquisition en direct. |
| `State` | Regroupe les mesures et l'état courant du système. |
| `FiberController` | Gestion de l'acquisition, de la détection et de la commande. |
| `FiberGUI` | Construction et actualisation de l'interface graphique NiceGUI. |

La séparation entre `FiberController` et `FiberGUI` permet de distinguer le fonctionnement du système de sa représentation graphique.

### 2.3. Communication entre les programmes

Dans la configuration par défaut, l'interface utilise la mémoire partagée (*Shared Memory*, SHM) pour communiquer avec les autres programmes.

| Programme | Fonction |
|---|---|
| Caméra | Acquisition et publication des images. |
| Filtrage | Calcul du décalage de la fibre utilisé par le stepper. |
| Réseau | Prédiction de la position du cœur. |
| Stepper | Commande de la platine et réalisation de l'asservissement. |
| Interface | Supervision, affichage, traitement de la vue et transmission des commandes. |

L'interface n'ouvre donc pas directement la caméra et la platine lorsque la source `shm` est sélectionnée.

Elle effectue également son propre traitement par profil pour construire la vue annotée et afficher les mesures géométriques.

Les variables échangées sont détaillées dans la page [Communication avec la mémoire partagée](interface_shm.md).

---

## 3. Installation et lancement

### 3.1. Installation

Les principales bibliothèques Python utilisées par l'interface sont :

```bash
pip install numpy opencv-python nicegui fastapi zaber-motion
```

Les dépendances propres à la caméra, au filtrage et à la mémoire partagée doivent également être installées.

Pour une utilisation directe de la caméra IDS, il est nécessaire d'installer IDS peak et les bibliothèques Python associées.

### 3.2. Lancement

Depuis la racine du projet, la commande indiquée dans `main_interface.py` est :

```bash
python main.py camera filtrage reseau stepper interface_reseau
```

Une fois les programmes lancés, ouvrir un navigateur à l'adresse suivante :

<http://localhost:8080>

Le serveur NiceGUI utilise par défaut le port 8080.

Une seule instance du contrôleur est créée, même lorsque plusieurs pages de l'interface sont ouvertes dans le navigateur.

---

## 4. Sources d'acquisition et simulation

### 4.1. Configuration de la source

La source d'acquisition est définie à la fin du fichier `main_interface.py`, dans la variable `SOURCE`.

| Valeur de `SOURCE` | Fonctionnement |
|---|---|
| `"shm"` | Récupération des images publiées par le programme caméra et commande de la platine via le stepper. |
| `"filtrage"` | Utilisation de la source définie dans `filtrage.py`. |
| `"camera"` | Utilisation directe de la caméra IDS. |
| `"video"` | Lecture d'une vidéo enregistrée. |
| `"none"` | Fonctionnement uniquement à partir d'images importées. |

La configuration actuelle est la suivante :

```python
SOURCE = "shm"
TEST_VIDEO = "test-video-1.avi"
USE_STAGE = False
STAGE_PORT = "COM6"
STAGE_AXIS = 0
```

| Paramètre | Rôle |
|---|---|
| `SOURCE` | Sélection de la source d'acquisition. |
| `TEST_VIDEO` | Chemin de la vidéo utilisée lorsque `SOURCE = "video"`. |
| `USE_STAGE` | Sélection d'une platine réelle ou simulée hors configuration SHM. |
| `STAGE_PORT` | Port série de la platine réelle en commande directe. |
| `STAGE_AXIS` | Indice du dispositif Zaber sélectionné en commande directe. |

!!! note "Configuration SHM"

    Lorsque `SOURCE = "shm"`, le programme utilise automatiquement les classes `CameraShm` et `StageShm`.

    Les paramètres `USE_STAGE`, `STAGE_PORT` et `STAGE_AXIS` ne déterminent alors pas la configuration matérielle utilisée par l'interface.

### 4.2. Modes d'acquisition

Deux modes sont disponibles depuis l'interface graphique.

| Mode | Fonctionnement |
|---|---|
| Live | Acquisition continue depuis la source configurée. |
| Image | Analyse d'une image importée par l'utilisateur. |

En mode Live, les images sont acquises et traitées en continu.

En mode Image, le traitement est effectué lors de l'importation d'une nouvelle image ou lorsqu'un paramètre nécessitant une actualisation de la vue est modifié.

Les commandes de déplacement de la platine sont désactivées dans l'interface en mode Image.

### 4.3. Simulation du déplacement de la fibre

Les classes `FakeStage` et `SimulatedCamera` permettent de tester le fonctionnement de la boucle de commande sans utiliser le matériel expérimental.

La platine simulée possède une position de référence de 12 500 µm.

Lorsqu'une vidéo est utilisée avec cette platine, chaque image est décalée verticalement en fonction de la position simulée.

Le déplacement appliqué à l'image est calculé par :

\[
\Delta y_{\mathrm{px}} =
\frac{P-P_{\mathrm{ref}}+D}{C}
\]

avec :

- \(P\) : position actuelle de la platine simulée, en µm ;
- \(P_{\mathrm{ref}}\) : position de référence, en µm ;
- \(D\) : décalage initial simulé, en µm ;
- \(C\) : coefficient d'étalonnage spatial, en µm/px.

| Paramètre | Valeur par défaut |
|---|---:|
| Position de référence | 12 500 µm |
| Position minimale | 0 µm |
| Position maximale | 25 000 µm |
| Décalage initial simulé | 30 µm |

La transformation de l'image est réalisée avec la fonction `cv2.warpAffine()` d'OpenCV.

Pour tester la simulation, modifier la configuration :

```python
SOURCE = "video"
TEST_VIDEO = "test-video-1.avi"
USE_STAGE = False
```

Cette simulation permet de vérifier le comportement de la commande sans déplacer une platine réelle. Elle ne reproduit cependant pas l'ensemble des phénomènes mécaniques et optiques du dispositif expérimental.

---

## 5. Méthodes de détection de la fibre optique

Trois modes de traitement sont disponibles dans l'interface.

| Mode | Fonction |
|---|---|
| Profil | Détection géométrique de la fibre et du cœur par analyse de l'intensité lumineuse. |
| Réseau | Estimation de la position verticale du cœur par le réseau de neurones. |
| Aucun | Affichage de l'image sans traitement de détection. |

Les traitements Profil et Réseau sont mutuellement exclusifs dans l'interface graphique.

### 5.1. Détection par profil d'intensité

La détection par profil repose sur les fonctions importées depuis `filtrage.py`.

La fonction `mesurer_image()` permet notamment de déterminer :

- les positions des bords supérieur et inférieur de la fibre ;
- la position des lignes associées au cœur ;
- le diamètre de la fibre ;
- le décentrage du cœur ;
- l'inclinaison de la fibre ;
- les indicateurs de fiabilité de la détection.

La fonction `dessiner_vue()` construit ensuite une représentation de l'image comprenant les résultats de la détection et le profil d'intensité.

La classe `Suivi` conserve les positions précédemment détectées afin de faciliter la recherche de la fibre sur les images suivantes.

Lorsque la platine se déplace, les positions mémorisées peuvent être réinitialisées afin d'effectuer une nouvelle recherche sur l'image.

### 5.2. Calcul de l'erreur de centrage

Le centre géométrique de la fibre est obtenu à partir de la moyenne des positions de ses deux bords :

\[
y_{\mathrm{fibre}} =
\frac{y_{\mathrm{haut}}+y_{\mathrm{bas}}}{2}
\]

Le centre du cœur est calculé de manière analogue à partir des deux lignes détectées :

\[
y_{\mathrm{cœur}} =
\frac{y_{\mathrm{cœur,1}}+y_{\mathrm{cœur,2}}}{2}
\]

L'erreur de centrage correspond à l'écart entre le centre de la cible sélectionnée et le centre de l'image :

\[
e =
\left(y_{\mathrm{cible}}-\frac{H}{2}\right)
\times C
\]

avec :

- \(e\) : erreur de centrage, en µm ;
- \(y_{\mathrm{cible}}\) : position verticale du centre sélectionné, en pixels ;
- \(H\) : hauteur de l'image, en pixels ;
- \(C\) : coefficient d'étalonnage spatial `UM_PAR_PIXEL`, en µm/px.

L'origine des coordonnées étant située en haut de l'image, une erreur positive indique que la cible est située sous le centre de l'image.

Dans le cas d'un asservissement réalisé directement par `FiberController`, la cible peut être le centre de la fibre ou celui du cœur.

Dans la configuration SHM, le choix de la cible de l'asservissement est géré par le programme stepper.

### 5.3. Détection par réseau de neurones

Le réseau de neurones fonctionne dans un programme distinct de l'interface.

L'interface récupère le résultat de la prédiction dans la variable SHM `prediction_fibre`.

La position du cœur est exprimée en pixels dans l'image d'origine. Elle est représentée sur la vue par une ligne horizontale magenta.

Afin d'éviter l'affichage d'une prédiction trop ancienne, le programme vérifie l'identifiant de la trame analysée.

| Mode d'acquisition | Retard maximal accepté |
|---|---|
| Live | 10 images |
| Image | 0 image |

La position prédite doit également être finie et comprise dans les dimensions verticales de l'image.

Lorsqu'aucune prédiction exploitable n'est disponible, un message d'état est affiché.

!!! note "Prédiction sur une image importée"

    Pour utiliser le réseau de neurones sur une image importée, l'acquisition du programme caméra doit être arrêtée.

    Cette précaution évite que les images de la caméra et l'image importée soient publiées simultanément dans la mémoire partagée.

### 5.4. Mise à zéro du cœur

Le bouton **Mettre le cœur à zéro** permet de définir une position de référence à partir de la dernière prédiction valide du réseau.

Cette position est conservée dans la variable `neural_zero_px` et représentée par une ligne horizontale jaune discontinue.

Le déplacement relatif du cœur est ensuite calculé par :

\[
\Delta y_{\mathrm{cœur}} =
y_{\mathrm{prédit}}-y_{\mathrm{référence}}
\]

Le résultat est affiché en pixels.

Une valeur positive correspond à un déplacement vers le bas de l'image par rapport à la position de référence.

La référence est réinitialisée lors d'un changement de mode d'acquisition entre Live et Image.

Cette fonctionnalité permet de suivre visuellement les déplacements du cœur, sans commander directement la platine à partir de la prédiction neuronale.

---

## 6. Interface graphique

La classe `FiberGUI` organise l'interface en trois panneaux principaux.

### 6.1. Panneau gauche : acquisition et réglages

Le panneau gauche regroupe les commandes liées à l'acquisition.

Il permet :

- de sélectionner le mode Live ou Image ;
- d'importer une image ;
- de prendre des photos et d'enregistrer des vidéos ;
- de modifier les réglages de la caméra ;
- de consulter le coefficient d'étalonnage spatial.

Les réglages proposés dans l'interface sont les suivants :

| Réglage | Valeur initiale affichée | Plage de saisie | Unité |
|---|---:|---:|---|
| Exposition | 10 | 0,1 à 50 | ms |
| Gain | 1 | 1 à 10 | — |
| Contraste | 1 | 0,1 à 3 | — |
| Cadence | 30 | 1 à 60 | images/s |
| Niveau du noir | 0 | 0 à 100 | — |

Ces plages correspondent aux valeurs définies dans l'interface graphique et non nécessairement aux limites physiques de la caméra.

Un réglage est désactivé lorsque la source sélectionnée ne fournit pas la méthode correspondante.

En particulier, le réglage du contraste n'est pas pris en charge par la classe `CameraShm` dans la version actuelle.

Pour les caractéristiques de la caméra, voir [Caméra](../camera.md).

### 6.2. Panneau central : visualisation et mesures

Le panneau central permet de visualiser l'image acquise et les résultats du traitement.

La vue est transmise au navigateur sous forme d'un flux d'images JPEG accessible à l'adresse `/video`.

Les images affichées sont réduites à la moitié de leurs dimensions d'origine.

Les mesures géométriques sont regroupées dans la classe `State`.

| Attribut | Description | Unité |
|---|---|---|
| `status` | État courant du traitement. | — |
| `error_um` | Erreur de centrage de la cible sélectionnée. | µm |
| `diameter_um` | Diamètre de la fibre. | µm |
| `core_um` | Distance entre les deux lignes détectées du cœur. | µm |
| `core_offset_um` | Décentrage du cœur par rapport à la fibre. | µm |
| `tilt_deg` | Inclinaison de la fibre. | ° |
| `stage_um` | Position de la platine. | µm |
| `neural_y_px` | Position verticale prédite du cœur. | px |
| `fibre_fiable` | Indicateur de fiabilité de la détection de la fibre. | Booléen |
| `coeur_fiable` | Indicateur de fiabilité de la détection du cœur. | Booléen |

Les mesures indisponibles sont représentées par un tiret dans l'interface.

Les mesures géométriques peuvent également être affichées avec la mention « peu fiable » lorsque les critères de détection ne sont pas satisfaits.

### 6.3. Décalage transmis au stepper

L'interface affiche séparément le décalage calculé par le programme de filtrage et publié dans la variable SHM `decalage`.

Cette valeur est utilisée par le programme stepper pour son asservissement.

Elle est exprimée en millimètres dans la mémoire partagée, puis convertie en micromètres pour son affichage.

L'horodatage `t_decalage` permet de vérifier que la mesure date de moins de deux secondes.

Cette mesure est distincte de l'erreur calculée localement par `FiberController` pour la vue affichée.

### 6.4. Suivi temporel des mesures

L'interface conserve les 150 dernières valeurs de l'erreur de centrage et de la position de la platine.

Les historiques sont actualisés toutes les 0,2 seconde, ce qui correspond à environ 30 secondes de mesures.

Les courbes sont actualisées toutes les 0,5 seconde.

L'interface calcule également la moyenne et l'écart-type des valeurs valides de l'erreur sur les 25 derniers points, soit environ cinq secondes.

Ces informations permettent notamment d'observer :

- la convergence vers la position de référence ;
- les oscillations éventuelles ;
- la stabilité de la position finale ;
- l'évolution de la position mécanique pendant le centrage.

### 6.5. Panneau droit : commande de la platine

Le panneau droit regroupe les commandes mécaniques et les paramètres de l'asservissement.

| Commande | Fonction |
|---|---|
| Autoriser les déplacements | Active ou désactive l'autorisation générale de déplacement. |
| Step | Sélection du pas de déplacement manuel. |
| `−` / `+` | Déplacement relatif de la platine. |
| Go | Déplacement vers une position absolue. |
| Home | Référencement de la platine. |
| Profil / Réseau / Aucun | Sélection du traitement de la vue. |
| Mettre le cœur à zéro | Définition d'une référence pour le suivi neuronal. |
| Centre de la fibre / Centre du cœur | Sélection de la cible pour l'asservissement local. |
| Inverser le sens de la correction | Modification du signe de la correction locale. |
| Start | Démarrage de l'asservissement. |
| Stop | Arrêt de l'asservissement. |

Les pas de déplacement manuel disponibles sont de 1, 5, 10, 50 et 100 µm.

Le pas sélectionné par défaut est de 10 µm.

---

## 7. Asservissement automatique

### 7.1. Asservissement par le programme stepper

Dans la configuration par défaut (`SOURCE = "shm"`), l'asservissement est réalisé par le programme stepper.

L'interface transmet les commandes de démarrage et d'arrêt par l'intermédiaire de la variable `commande_stepper`.

Elle récupère ensuite l'état de l'asservissement dans la variable `etat_asservissement`.

La classe `StageShm` permet également de transmettre les commandes de déplacement manuel et de référencement.

Dans cette configuration, la sélection de la cible et l'inversion manuelle du sens de correction sont désactivées dans l'interface, car ces éléments sont gérés par le programme stepper.

Le choix du traitement affiché dans l'interface est indépendant de l'asservissement réalisé par le stepper.

### 7.2. Asservissement local

Lorsque la platine est pilotée directement par l'interface ou lorsqu'une platine simulée est utilisée, l'asservissement est réalisé par la classe `FiberController`.

Il repose sur une correction proportionnelle à l'erreur de centrage.

Le déplacement appliqué à la platine est calculé par :

\[
\Delta P =
\operatorname{clip}
\left(-sK_p e,-P_{\max},P_{\max}\right)
\]

avec :

- \(\Delta P\) : déplacement commandé, en µm ;
- \(s\) : signe de correction, égal à +1 ou −1 ;
- \(K_p\) : gain proportionnel ;
- \(e\) : erreur de centrage, en µm ;
- \(P_{\max}\) : déplacement maximal autorisé par correction.

La fonction `np.clip()` limite l'amplitude de la correction afin d'éviter des déplacements trop importants.

Lorsque l'erreur absolue devient inférieure ou égale à la tolérance définie, aucune nouvelle correction n'est appliquée.

L'asservissement reste actif afin de pouvoir corriger une éventuelle variation ultérieure de la position.

### 7.3. Paramètres de l'asservissement local

Les valeurs ci-dessous correspondent aux paramètres définis par défaut dans `FiberController`.

| Paramètre | Valeur initiale | Rôle |
|---|---:|---|
| `kp` | 0,7 | Gain proportionnel. |
| `deadband_um` | 1 µm | Tolérance de centrage. |
| `max_step_um` | 50 µm | Déplacement maximal par correction. |
| `CONTROL_DT` | 0,3 s | Intervalle minimal entre deux corrections. |
| `FRAME_DT` | 0,03 s | Temporisation de la boucle d'acquisition. |
| `direction` | +1 | Sens initial de la correction. |

Ces paramètres concernent l'asservissement local et ne correspondent pas nécessairement aux paramètres utilisés par le programme stepper.

### 7.4. Étapes d'utilisation

Pour lancer le positionnement automatique dans la configuration SHM :

1. Vérifier que les programmes caméra, filtrage et stepper sont lancés.
2. Sélectionner le mode Live.
3. Vérifier que la fibre est visible et que le décalage transmis au stepper est disponible.
4. Autoriser les déplacements de la platine.
5. Cliquer sur **Start**.
6. Observer l'évolution du décalage et de la position de la platine.
7. Cliquer sur **Stop** pour arrêter l'asservissement.

Pour un asservissement local, il faut également sélectionner le mode Profil, choisir la cible de centrage et vérifier le sens de correction.

---

## 8. Organisation des tâches et actualisation de l'interface

### 8.1. Boucle principale

La méthode `_loop()` de `FiberController` assure le fonctionnement continu du contrôleur dans un thread indépendant.

En mode Live, elle récupère les images, effectue le traitement sélectionné et actualise les mesures.

En mode Image, elle analyse l'image importée lorsque cela est nécessaire.

Cette séparation permet de maintenir l'interface graphique accessible pendant l'acquisition et le traitement des images.

### 8.2. Publication des images dans la SHM

Lorsque l'interface doit transmettre elle-même une image au réseau de neurones, elle utilise un thread distinct.

La méthode `_send_image_to_shm()` prépare l'image et ses informations associées.

La méthode `_send_loop()` assure leur publication dans la mémoire partagée.

Si l'écriture prend du retard, seule la dernière image en attente est conservée. Cette organisation évite l'accumulation d'images anciennes à transmettre.

L'identifiant de la trame est publié après l'écriture de l'image et de ses informations.

### 8.3. Fonctions principales du contrôleur

| Méthode | Fonction |
|---|---|
| `set_mode()` | Sélection du mode Live ou Image. |
| `load_image_bytes()` | Chargement d'une image importée. |
| `set_camera()` | Modification d'un réglage de la caméra. |
| `set_target()` | Sélection de la cible de centrage local. |
| `tare_neural()` | Définition de la position de référence du cœur. |
| `reset_prediction()` | Écarte les prédictions correspondant à la source ou au mode précédent. |
| `jog()` | Déplacement relatif de la platine. |
| `move_abs()` | Déplacement absolu de la platine. |
| `home()` | Référencement de la platine. |
| `start()` | Démarrage de l'asservissement. |
| `stop()` | Arrêt de l'asservissement. |
| `close()` | Arrêt des threads et fermeture des ressources matérielles utilisées directement. |
| `_live_step()` | Acquisition et traitement d'une image en mode Live. |
| `_analyze_image()` | Analyse d'une image importée. |
| `_evaluate()` | Calcul du centre sélectionné et de l'erreur de centrage. |
| `_control()` | Calcul et application d'une correction proportionnelle locale. |
| `_publish()` | Actualisation des mesures et de la vue annotée. |
| `_publish_raw()` | Affichage de l'image brute ou de la prédiction neuronale. |

---

## 9. Capture et enregistrement

L'interface intègre une carte Capture permettant de conserver les images et les mesures obtenues pendant les expériences.

| Fonction | Format |
|---|---|
| Capture d'une photo | JPEG (`.jpg`) |
| Enregistrement d'une vidéo | AVI (`.avi`) |
| Enregistrement des mesures en mode Profil | CSV (`.csv`) |

Les fichiers sont enregistrés dans le dossier utilisateur :

```text
Videos/auto-pos/captures/
```

Les captures correspondent à la vue affichée dans l'interface, avec les annotations associées au traitement sélectionné.

Le fonctionnement de ce module, les paramètres d'enregistrement et les colonnes du fichier CSV sont détaillés dans la page [Capture et enregistrement](capture.md).

---

## 10. Sécurité et gestion des erreurs

### 10.1. Protection mécanique

Les déplacements manuels nécessitent l'activation de l'autorisation générale de déplacement de la platine.

Les commandes manuelles de l'interface sont désactivées pendant l'asservissement.

Dans le cas d'une commande directe de la platine Zaber, les déplacements sont soumis aux limites définies dans la classe `Stage`.

| Paramètre | Valeur par défaut |
|---|---:|
| Vitesse de déplacement | 1,5 mm/s |
| Position minimale | 1 000 µm |
| Position maximale | 24 000 µm |
| Déplacement relatif maximal | 100 µm |

Dans la configuration SHM, l'exécution des commandes et l'application des protections mécaniques relèvent du programme stepper.

### 10.2. Protection de l'asservissement local

Plusieurs mécanismes permettent de limiter les situations de fonctionnement anormal.

L'asservissement local est interrompu :

- lorsque les déplacements de la platine sont interdits ;
- lorsqu'une erreur de commande mécanique survient ;
- lorsque l'erreur absolue de centrage augmente de manière répétée.

Si l'erreur augmente au-delà de la tolérance pendant trois corrections consécutives, le programme arrête l'asservissement local et propose de vérifier le sens de correction.

Lorsqu'une détection n'est pas suffisamment fiable, aucune nouvelle correction locale n'est calculée à partir de cette mesure.

### 10.3. Gestion des erreurs d'acquisition et de prédiction

En cas d'absence d'image, d'échec de détection ou d'erreur de prédiction, un message d'état est transmis à l'interface.

Le programme tente de maintenir l'application graphique opérationnelle, même lorsque certaines opérations ne peuvent pas être réalisées.

Si une source d'acquisition directe ne peut pas être ouverte, l'interface peut démarrer en mode Image uniquement.

### 10.4. Synchronisation des accès matériels

Un verrou (`threading.Lock`) est utilisé dans le contrôleur afin de protéger les opérations d'accès à la caméra et à la platine réalisées par celui-ci.

Une condition de synchronisation (`threading.Condition`) est également utilisée pour gérer la transmission des images vers la mémoire partagée.

### 10.5. Problèmes possibles

| Problème | Cause probable | Solution |
|---|---|---|
| Aucune image disponible | Caméra non connectée ou programme caméra non lancé. | Vérifier la connexion et le lancement du programme. |
| Aucun décalage transmis au stepper | Programme de filtrage non lancé, mesure trop ancienne ou fibre non détectée. | Vérifier le filtrage et la visibilité de la fibre. |
| En attente du réseau | Programme réseau non lancé ou prédiction trop ancienne. | Vérifier le lancement du réseau. |
| Impossible de prédire sur une image importée | Acquisition caméra toujours active. | Arrêter l'acquisition du programme caméra. |
| Platine non connectée | Programme stepper non lancé ou problème de connexion matérielle. | Vérifier le stepper et la connexion de la platine. |
| Commandes de déplacement désactivées | Mode Image, déplacements interdits ou asservissement actif. | Vérifier le mode et les autorisations. |
| Erreur de centrage croissante en asservissement local | Sens de correction incorrect. | Vérifier puis inverser le sens de correction si nécessaire. |
| Mesures indiquées comme peu fiables | Détection géométrique insuffisamment fiable. | Vérifier l'éclairage, le contraste et la position de la fibre. |

---

## 11. Limites actuelles et perspectives d'amélioration

### 11.1. Intégration de la détection neuronale dans l'asservissement

La prédiction du réseau de neurones permet actuellement de visualiser la position du cœur et de mesurer son déplacement relatif en pixels.

Elle n'est pas directement utilisée par l'interface pour calculer les commandes de déplacement de la platine.

Une évolution consisterait à intégrer cette prédiction dans la boucle d'asservissement, après validation de sa fiabilité et de sa précision.

Il serait alors possible de comparer expérimentalement les performances des deux méthodes de détection dans des conditions identiques.

### 11.2. Caractérisation de l'asservissement

Une étude expérimentale pourrait être menée afin de déterminer l'influence des paramètres de commande sur :

- le temps de convergence ;
- la précision finale ;
- les oscillations autour de la position de référence ;
- la stabilité du positionnement.

Les fichiers CSV produits par le module de capture peuvent notamment être utilisés pour réaliser ces analyses.

### 11.3. Validation de l'étalonnage spatial

La précision des mesures géométriques dépend directement du coefficient `UM_PAR_PIXEL`.

Une validation expérimentale de l'étalonnage permettrait de quantifier l'incertitude associée aux mesures de position et de déplacement.

### 11.4. Synchronisation des mesures

Dans la configuration SHM, l'interface affiche à la fois les mesures calculées localement et le décalage publié par le programme de filtrage.

Ces valeurs ne sont pas nécessairement calculées sur la même image.

L'association systématique des mesures à un identifiant de trame commun permettrait de faciliter leur comparaison et leur exploitation expérimentale.

### 11.5. Évaluation expérimentale des performances

Une validation complète du dispositif nécessiterait de comparer les positions estimées avec une référence indépendante.

Les principaux indicateurs seraient :

- l'erreur absolue de positionnement ;
- la répétabilité du centrage ;
- le temps nécessaire à la convergence ;
- la stabilité de la position finale ;
- la robustesse aux variations d'éclairage et aux perturbations mécaniques.

---