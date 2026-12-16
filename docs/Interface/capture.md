---
icon: lucide/camera
---

# Capture et enregistrement

Le fichier `capture.py` permet de prendre des photos et d'enregistrer des vidéos depuis l'interface graphique.

Les captures correspondent à la vue affichée, avec les lignes de détection, les annotations et le profil d'intensité selon le traitement sélectionné.

En mode Profil, chaque vidéo est accompagnée d'un fichier CSV contenant les mesures géométriques et les déplacements de la fibre au cours du temps.

## 1. Organisation du code

| Classe ou fonction | Rôle |
|---|---|
| `TableDeplacements` | Enregistrement des mesures et des déplacements dans un fichier CSV. |
| `Enregistreur` | Gestion des captures de photos et des enregistrements vidéo. |
| `carte(enregistreur)` | Construction du panneau Capture dans l'interface NiceGUI. |

Le module récupère les informations suivantes auprès du contrôleur `FiberController` :

- `latest_jpeg` : dernière vue générée ;
- `state` : dernières mesures disponibles ;
- `mode` : source d'acquisition sélectionnée.

Un seul enregistreur est créé par contrôleur et partagé entre les différentes pages ouvertes dans le navigateur.

## 2. Utilisation

La carte **Capture**, située dans le panneau gauche de l'interface, permet de choisir entre deux types d'enregistrement.

| Mode | Utilisation |
|---|---|
| Photo | Sélectionner Photo, puis cliquer sur Prendre une photo. |
| Vidéo | Sélectionner Vidéo, puis cliquer sur Enregistrer une vidéo. Cliquer sur Arrêter pour terminer. |

Pendant l'enregistrement vidéo, le bouton affiche la durée écoulée en secondes.

Les captures correspondent à la vue générée par le contrôleur, et non à l'image brute du capteur dans sa résolution d'origine. Les panneaux de commande et les graphiques de l'interface ne sont pas enregistrés.

## 3. Fichiers enregistrés

Les fichiers sont automatiquement enregistrés dans le dossier utilisateur :

```text
Videos/auto-pos/captures/
```

Le dossier est créé automatiquement s'il n'existe pas. Son chemin est construit à partir de `Path.home()` afin de ne pas dépendre du nom de l'utilisateur.

### 3.1. Nommage des fichiers

```text
<type>_<date>_<heure>_<source>_<traitement>.<extension>
```

| Élément | Valeurs possibles |
|---|---|
| Type | `photo`, `video` |
| Date | `AAAAMMJJ` |
| Heure | `HHMMSS` |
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

| Traitement | Photo | Vidéo | Mesures associées à la vidéo |
|---|---|---|---|
| Profil | `.jpg` | `.avi` | `.csv` |
| Réseau | `.jpg` | `.avi` | Non |
| Aucun | `.jpg` | `.avi` | Non |

## 4. Fonctionnement de l'enregistrement vidéo

L'enregistrement repose sur la bibliothèque OpenCV et fonctionne dans un thread indépendant de la boucle principale.

**Vue JPEG du contrôleur → Décodage OpenCV → Écriture vidéo → Fichier AVI.**

La cadence d'enregistrement est fixée à 10 images par seconde, indépendamment de la cadence d'acquisition de la caméra.

En cas de retard, la dernière vue disponible peut être répétée. Si le retard dépasse une seconde, la référence temporelle d'écriture est réinitialisée.

### 4.1. Changement de mode

Il est possible de changer de source ou de traitement pendant un enregistrement.

Lorsque le mode ou les dimensions de l'image changent, le programme attend 0,6 seconde de stabilisation, ferme les fichiers précédents et poursuit l'enregistrement dans un nouveau fichier.

### 4.2. Paramètres

| Paramètre | Valeur par défaut | Rôle |
|---|---|---|
| `DOSSIER` | `~/Videos/auto-pos/captures/` | Dossier de destination. |
| `VIDEO_FPS` | 10 images/s | Cadence vidéo. |
| `CODEC` | `XVID` | Codec de compression vidéo. |
| `ESPACE_MIN_MO` | 300 Mo | Espace disque libre minimal. |
| `TRANSITION_S` | 0,6 s | Temps de stabilisation après un changement de mode. |

Le format AVI associé au codec XVID a été choisi pour limiter les risques de perte de lisibilité en cas d'arrêt brutal du programme.

## 5. Enregistrement des déplacements

### 5.1. Fichier CSV

La classe `TableDeplacements` enregistre les mesures issues du traitement par profil dans un fichier CSV portant le même nom que la vidéo.

Le séparateur utilisé est le point-virgule (`;`).

Une ligne est ajoutée lorsqu'un nouvel état contenant une mesure d'inclinaison est disponible. La cadence des mesures n'est donc pas nécessairement identique à celle de la vidéo.

| Colonne | Unité | Description |
|---|---|---|
| `heure` | HH:MM:SS.mmm | Heure locale d'enregistrement de la mesure. |
| `t_s` | s | Temps écoulé depuis la création du CSV. |
| `decalage_um` | µm | Écart entre le centre sélectionné et le centre de l'image. |
| `deplacement_um` | µm | Déplacement relatif à la première mesure fiable. |
| `fiable` | 0 ou 1 | Indicateur de fiabilité de la détection de la fibre et de disponibilité du décalage. |
| `diametre_um` | µm | Diamètre de la fibre. |
| `inclinaison_deg` | ° | Inclinaison de la fibre. |
| `platine_um` | µm | Position de la platine. |

Les mesures et le temps écoulé sont enregistrés avec trois décimales. Les valeurs indisponibles (`NaN`) sont remplacées par des cases vides.

### 5.2. Calcul du déplacement

Le décalage est récupéré auprès du contrôleur dans l'attribut `state.error_um`. Il correspond à l'écart entre la position verticale de la cible sélectionnée et le centre de l'image.

\[
e(t)=\left(y_{\mathrm{cible}}(t)-\frac{H}{2}\right)C
\]

avec :

- \(e(t)\) : décalage mesuré, en µm ;
- \(y_{\mathrm{cible}}(t)\) : position verticale de la cible, en pixels ;
- \(H\) : hauteur de l'image, en pixels ;
- \(C\) : coefficient d'étalonnage spatial, en µm/px.

Un décalage positif indique que la cible se trouve sous le centre de l'image.

La première mesure fiable est utilisée comme référence. Le déplacement relatif est alors calculé par :

\[
d(t)=e(t)-e_{\mathrm{ref}}
\]

Par exemple, si le décalage passe de 25 µm à 5 µm, le déplacement relatif est de −20 µm.

La référence est réinitialisée à chaque création d'un fichier CSV. Avant l'obtention d'une première mesure fiable, la colonne `deplacement_um` reste vide.

### 5.3. Fiabilité des mesures

Les mesures peu fiables peuvent également être enregistrées dans le fichier CSV.

| Valeur de `fiable` | Signification |
|---|---|
| `1` | Détection de la fibre fiable et décalage disponible. |
| `0` | Détection peu fiable ou décalage indisponible. |

Pour une analyse quantitative, il est recommandé de sélectionner les lignes pour lesquelles `fiable = 1`.

Cet indicateur repose sur la fiabilité de la détection de la fibre, même lorsque le cœur est sélectionné comme cible. Il ne garantit donc pas à lui seul la fiabilité de la détection du cœur.

## 6. Fonctions principales

| Méthode | Rôle |
|---|---|
| `Enregistreur.mode()` | Détermine la source et le traitement actifs. |
| `Enregistreur.photo()` | Enregistre la vue actuelle au format JPEG. |
| `Enregistreur.demarrer()` | Démarre l'enregistrement vidéo. |
| `Enregistreur.arreter()` | Arrête l'enregistrement. |
| `Enregistreur.duree()` | Renvoie la durée de l'enregistrement actif. |
| `TableDeplacements.ecrire(etat)` | Enregistre une mesure et calcule le déplacement relatif. |
| `TableDeplacements.close()` | Ferme le fichier CSV. |

Le module est intégré dans `main_interface.py` :

```python
import capture

controller.enregistreur = capture.Enregistreur(controller)
capture.carte(controller.enregistreur)
```

L'arrêt de l'enregistreur est associé à la fermeture de l'application :

```python
app.on_shutdown(controller.enregistreur.arreter)
```

Le fichier `capture.py` n'est pas destiné à être exécuté seul.

Voir [Interface principale](main_interface.md).

## 7. Communication avec la mémoire partagée

Le module utilise `interface_to_shm_header.py` pour lire les variables suivantes :

| Variable SHM | Rôle |
|---|---|
| `traitement_profil_active` | Activation du traitement par profil. |
| `predict_active` | Activation du réseau de neurones. |

Ces variables permettent de déterminer le traitement actif et de nommer les fichiers.

Si aucune variable n'est active, le traitement est identifié comme brut. Si les deux sont actives simultanément, le réseau est prioritaire pour déterminer le mode d'enregistrement.

Le module ne modifie aucune variable de la mémoire partagée.

Voir [Communication SHM](interface_to_shm_header.md).

## 8. Problèmes possibles

L'espace disque disponible est vérifié avant et pendant l'enregistrement. En dessous de 300 Mo, l'enregistrement est interrompu.

En cas d'erreur dans la boucle d'enregistrement, les fichiers ouverts sont fermés et un message est affiché dans l'interface.

| Problème | Cause probable | Solution |
|---|---|---|
| Pas d'image à capturer | Image indisponible ou erreur d'acquisition. | Vérifier la caméra ou importer une image. |
| Disque presque plein | Moins de 300 Mo disponibles. | Libérer de l'espace disque. |
| Impossible de créer la vidéo | Problème de codec ou d'écriture. | Vérifier OpenCV, XVID et les droits d'accès. |
| Aucun fichier CSV | Mode Réseau ou Aucun. | Sélectionner le mode Profil. |
| Cases vides dans le CSV | Mesures indisponibles. | Vérifier la détection et la connexion de la platine. |
| Plusieurs fichiers vidéo | Changement de mode ou de dimensions. | Fonctionnement normal du programme. |