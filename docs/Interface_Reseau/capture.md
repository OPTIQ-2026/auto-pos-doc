---
icon: lucide/camera
---

# Capture et enregistrement

Le fichier `capture.py` permet de prendre des photos et d'enregistrer des vidéos directement depuis l'interface graphique.

Les captures correspondent à la vue affichée, avec les lignes de détection, les annotations et le profil d'intensité selon le traitement sélectionné.

En mode Profil, chaque enregistrement vidéo est accompagné d'un fichier CSV contenant les mesures géométriques et les déplacements de la fibre au cours du temps.

L'objectif est de conserver une trace des expériences réalisées afin de pouvoir analyser les déplacements de la fibre et les performances de l'asservissement.

## 1. Organisation du code

| Classe ou fonction | Rôle |
|---|---|
| `TableDeplacements` | Enregistrement des mesures et des déplacements de la fibre dans un fichier CSV. |
| `Enregistreur` | Gestion des captures de photos et des enregistrements vidéo. |
| `carte(enregistreur)` | Construction du panneau Capture dans l'interface NiceGUI. |

Le module utilise le contrôleur `FiberController` de `main_interface.py` pour récupérer :

- `latest_jpeg` : dernière vue générée par le contrôleur ;
- `state` : dernières mesures disponibles ;
- `mode` : source d'acquisition sélectionnée.

Un seul enregistreur est créé par contrôleur et partagé entre les différentes pages ouvertes dans le navigateur.

## 2. Utilisation depuis l'interface

La carte **Capture**, située dans le panneau gauche de l'interface, permet de choisir entre la prise de photos et l'enregistrement de vidéos.

### 2.1. Prendre une photo

1. Sélectionner la source d'acquisition (`Live` ou `Image`).
2. Sélectionner le traitement souhaité (`Profil`, `Réseau` ou `Aucun`).
3. Sélectionner **Photo**.
4. Cliquer sur **Prendre une photo**.

La vue actuelle est enregistrée au format JPEG (`.jpg`).

### 2.2. Enregistrer une vidéo

1. Sélectionner la source et le traitement souhaités.
2. Sélectionner **Vidéo**.
3. Cliquer sur **Enregistrer une vidéo**.
4. Cliquer sur **Arrêter** pour terminer l'enregistrement.

Pendant l'enregistrement, le bouton affiche la durée écoulée en secondes.

!!! note "Contenu des captures"

    Les captures correspondent à la vue générée par le contrôleur, et non à l'image brute du capteur dans sa résolution d'origine. Les boutons, les panneaux de commande et les graphiques de l'interface ne sont pas enregistrés.

## 3. Fichiers enregistrés

Les captures sont automatiquement enregistrées dans le dossier utilisateur :

```text
Videos/auto-pos/captures/
```

Le dossier est créé automatiquement s'il n'existe pas. Son chemin est construit à partir de `Path.home()` afin de ne pas dépendre du nom de l'utilisateur.

### 3.1. Nommage des fichiers

Les fichiers suivent la convention suivante :

```text
<type>_<date>_<heure>_<source>_<traitement>.<extension>
```

| Élément | Valeurs possibles |
|---|---|
| Type | `photo`, `video` |
| Date | Année, mois, jour (`AAAAMMJJ`) |
| Heure | Heure, minute, seconde (`HHMMSS`) |
| Source | `live`, `image` |
| Traitement | `profil`, `reseau`, `brut` |
| Extension | `.jpg`, `.avi`, `.csv` |

Exemple :

```text
captures/
├── photo_20261215_143000_live_profil.jpg
├── video_20261215_143100_live_profil.avi
├── video_20261215_143100_live_profil.csv
└── video_20261215_143200_live_reseau.avi
```

Lorsqu'un fichier du même nom existe déjà, un suffixe numérique est ajouté afin d'éviter son écrasement.

### 3.2. Fichiers produits selon le traitement

| Traitement | Photo | Vidéo | Fichier de mesures associé à la vidéo |
|---|---|---|---|
| Profil | `.jpg` | `.avi` | `.csv` |
| Réseau | `.jpg` | `.avi` | Non |
| Aucun (brut) | `.jpg` | `.avi` | Non |

## 4. Fonctionnement de l'enregistrement vidéo

L'enregistrement repose sur la bibliothèque OpenCV, qui construit un fichier vidéo à partir des images successives générées par le contrôleur.

Le principe peut être résumé par la chaîne suivante :

**Vue JPEG du contrôleur → Décodage OpenCV → Écriture vidéo → Fichier AVI.**

L'enregistrement fonctionne dans un thread indépendant afin de ne pas bloquer la boucle principale d'acquisition et de traitement des images.

La cadence d'enregistrement est fixée à 10 images par seconde, indépendamment de la cadence d'acquisition de la caméra.

Lorsque la boucle d'enregistrement prend du retard, la dernière vue disponible peut être répétée. Si ce retard dépasse une seconde, la référence temporelle d'écriture est réinitialisée.

### 4.1. Changement de mode pendant un enregistrement

Il est possible de changer de source ou de méthode de traitement sans arrêter manuellement l'enregistrement.

Lorsqu'un changement de mode ou de dimensions de l'image est détecté, le programme :

- attend que la nouvelle vue soit stable pendant 0,6 seconde ;
- ferme le fichier vidéo précédent et son éventuel fichier CSV ;
- crée un nouveau fichier correspondant au nouveau mode ;
- poursuit automatiquement l'enregistrement.

Cette séparation permet de distinguer les différentes méthodes de traitement utilisées au cours d'une même expérience.

### 4.2. Paramètres d'enregistrement

Les paramètres suivants sont définis au début du fichier `capture.py`.

| Paramètre | Valeur par défaut | Rôle |
|---|---|---|
| `DOSSIER` | `~/Videos/auto-pos/captures/` | Dossier de destination des captures. |
| `VIDEO_FPS` | 10 images/s | Cadence d'enregistrement vidéo. |
| `CODEC` | `XVID` | Codec de compression vidéo. |
| `ESPACE_MIN_MO` | 300 Mo | Espace disque libre minimal autorisé. |
| `TRANSITION_S` | 0,6 s | Temps de stabilisation après un changement de mode. |

Le format AVI associé au codec XVID a été choisi pour limiter les risques de perte de lisibilité de la vidéo en cas d'arrêt brutal du programme.

## 5. Enregistrement des déplacements de la fibre

### 5.1. Principe

La classe `TableDeplacements` enregistre les mesures issues du traitement par profil pendant un enregistrement vidéo.

Le fichier CSV porte le même nom que la vidéo associée et utilise le point-virgule (`;`) comme séparateur.

Une ligne est ajoutée lorsqu'un nouvel état du contrôleur contenant une mesure d'inclinaison est disponible. Un même état n'est pas enregistré plusieurs fois.

La cadence d'enregistrement des mesures n'est donc pas nécessairement identique à celle de la vidéo.

### 5.2. Colonnes du fichier CSV

| Colonne | Unité | Description |
|---|---|---|
| `heure` | HH:MM:SS.mmm | Heure locale d'enregistrement de la mesure. |
| `t_s` | s | Temps écoulé depuis la création du fichier CSV. |
| `decalage_um` | µm | Écart entre le centre de la cible sélectionnée et le centre de l'image. |
| `deplacement_um` | µm | Variation du décalage par rapport à la première mesure fiable. |
| `fiable` | 0 ou 1 | Indicateur de fiabilité de la détection de la fibre et de disponibilité du décalage. |
| `diametre_um` | µm | Diamètre mesuré de la fibre. |
| `inclinaison_deg` | ° | Inclinaison de la fibre dans l'image. |
| `platine_um` | µm | Position de la platine motorisée, lorsqu'elle est disponible. |

Les valeurs numériques sont enregistrées avec trois décimales. Lorsqu'une mesure est indisponible (`NaN`), la case correspondante reste vide.

### 5.3. Calcul du déplacement

Le décalage est calculé par le contrôleur à partir de la position verticale du centre sélectionné dans l'interface :

\[
e(t)=\left(y_{\mathrm{cible}}(t)-\frac{H}{2}\right)\times C
\]

avec :

- \(y_{\mathrm{cible}}\) : position verticale du centre sélectionné, en pixels ;
- \(H\) : hauteur de l'image, en pixels ;
- \(C\) : coefficient d'étalonnage spatial, en µm/px.

Un décalage positif indique que le centre sélectionné se trouve sous le centre de l'image.

La première mesure fiable du fichier CSV est utilisée comme référence. Le déplacement relatif est alors calculé par :

\[
d(t)=e(t)-e_{\mathrm{ref}}
\]

Le déplacement est donc mesuré par rapport à la position initiale de référence, et non directement par rapport au centre de l'image.

Par exemple, si le décalage initial est de 25 µm et que le décalage final est de 5 µm, le déplacement relatif est de −20 µm.

!!! note "Position de référence"

    La référence est réinitialisée à chaque création d'un nouveau fichier CSV. Avant l'obtention d'une première mesure fiable, la colonne `deplacement_um` reste vide.

!!! warning "Fiabilité des mesures"

    Les mesures peu fiables peuvent également être enregistrées. Pour une analyse quantitative, il est recommandé de sélectionner les lignes pour lesquelles `fiable = 1`.

    Dans la version actuelle, cet indicateur repose sur la fiabilité de la détection de la fibre, même lorsque le centre du cœur est sélectionné comme cible.

## 6. Fonctions principales

### 6.1. Classe `Enregistreur`

| Méthode | Rôle |
|---|---|
| `mode()` | Détermine la source et le traitement actifs. |
| `photo()` | Enregistre la vue actuelle et renvoie le chemin du fichier. |
| `demarrer()` | Démarre l'enregistrement vidéo dans un thread indépendant. |
| `arreter()` | Arrête l'enregistrement et attend la fin du thread pendant trois secondes au maximum. |
| `duree()` | Renvoie la durée écoulée depuis le démarrage de l'enregistrement actif. |
| `_chemin()` | Construit le nom du fichier et vérifie l'espace disque disponible. |
| `_image_disponible()` | Vérifie la disponibilité de l'image à partir du message d'état du contrôleur. |
| `_boucle()` | Assure l'écriture des images et des mesures ainsi que la gestion des changements de mode. |

### 6.2. Classe `TableDeplacements`

| Méthode | Rôle |
|---|---|
| `__init__(chemin)` | Crée le fichier CSV et initialise les références temporelle et spatiale. |
| `ecrire(etat)` | Enregistre une nouvelle mesure et calcule le déplacement relatif. |
| `close()` | Ferme le fichier CSV. |

### 6.3. Intégration dans l'interface

Le module est directement utilisé dans `main_interface.py` :

```python
import capture

# Création de l'enregistreur
controller.enregistreur = capture.Enregistreur(controller)

# Ajout de la carte Capture
capture.carte(controller.enregistreur)
```

L'arrêt de l'enregistreur est associé à la fermeture de l'application :

```python
app.on_shutdown(controller.enregistreur.arreter)
```

Le fichier `capture.py` n'est pas destiné à être exécuté seul.

Voir [Interface principale](index.md).

## 7. Communication avec la mémoire partagée

Le module lit deux variables de la mémoire partagée pour déterminer le traitement actif.

| Variable SHM | Rôle |
|---|---|
| `traitement_profil_active` | Activation du traitement par profil. |
| `predict_active` | Activation de la prédiction par réseau de neurones. |

Si aucune des deux variables n'est active, l'enregistrement est identifié comme brut (`brut`).

Si les deux variables sont actives simultanément, la méthode `mode()` donne la priorité au réseau de neurones.

Le module ne modifie aucune variable de la mémoire partagée et ne commande pas directement la caméra ou la platine.

Voir [Communication SHM](interface_shm.md).

## 8. Problèmes possibles

L'espace disque disponible est vérifié avant et pendant l'enregistrement. Si celui-ci devient inférieur à 300 Mo, l'enregistrement est interrompu.

En cas d'erreur dans la boucle d'enregistrement, le programme ferme les fichiers vidéo et CSV ouverts et affiche un message dans l'interface.

| Problème | Cause probable | Solution |
|---|---|---|
| `Pas d'image à capturer` | Aucune image disponible ou erreur d'acquisition. | Vérifier la caméra ou importer une image. |
| `Disque presque plein` | Espace disponible inférieur à 300 Mo. | Libérer de l'espace disque. |
| `Impossible de créer la vidéo` | Codec indisponible ou problème d'écriture. | Vérifier OpenCV, le codec XVID et les droits d'accès au dossier. |
| Aucun fichier CSV | Enregistrement effectué en mode Réseau ou Aucun. | Sélectionner le mode Profil. |
| Certaines cases du CSV sont vides | Mesures indisponibles ou absence de référence fiable. | Vérifier la détection et la connexion de la platine. |
| Plusieurs vidéos pour un seul enregistrement | Changement de mode ou de dimensions de l'image. | Fonctionnement normal du programme. |

## 9. Améliorations possibles

- Ajouter l'enregistrement des positions et des déplacements prédits par le réseau de neurones dans un fichier CSV.
- Permettre l'enregistrement des images brutes dans leur résolution d'origine, notamment pour constituer de nouvelles données d'entraînement.
- Associer les mesures aux identifiants des trames afin d'améliorer la synchronisation entre les images, les mesures et les déplacements de la platine.