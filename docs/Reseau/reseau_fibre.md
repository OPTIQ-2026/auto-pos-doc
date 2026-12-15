---
icon: lucide/brain
---

# Réseau de neurones pour le suivi du cœur de la fibre

<div class="reseau-fibre-justifie" markdown="1">

Cette documentation présente uniquement le dossier `content/sources/Reseau/` d’auto-pos. Elle explique comment le modèle a été entraîné, comment le réentraîner et comment l’utiliser sur une image ou en direct.

## Pourquoi utiliser un réseau de neurones ?

Pour aligner une fibre optique, il faut d’abord repérer son cœur dans l’image et suivre ses déplacements. En complément de la méthode de traitement d’image classique, nous avons développé un réseau qui apprend, à partir d’exemples, à relier le profil de luminosité à la position du cœur.

À long terme, l’objectif est de repérer le cœur sur différentes fibres et différents montages, sans avoir à refaire les réglages de détection à la main pour chaque montage. Il faudra le vérifier sur des fibres et des montages que le réseau n’a jamais vus pendant l’entraînement. Aujourd’hui, il estime une position en pixels ; si cette estimation devient suffisamment fiable, elle pourra servir à guider automatiquement la platine.

Dans le temps imparti, nous avons obtenu des résultats encourageants pour un premier prototype, sans dépasser la méthode classique sur la comparaison disponible. Des acquisitions plus variées, avec des positions du cœur mieux vérifiées, pourraient améliorer le modèle. Les scripts restent dans le projet pour que l’entraînement puisse être repris à mesure que de nouvelles données sont disponibles.

## Qu’est-ce qu’un réseau de neurones ?

Un réseau de neurones est un modèle composé de plusieurs couches de petites unités de calcul. Dans notre cas, deux couches de *24* puis *8 neurones* combinent *150* valeurs de luminosité pour estimer une seule valeur : la hauteur *y* du cœur.

### Comment le réseau repère le cœur

![Les quatre étapes : image de la fibre, profil de luminosité, réseau de neurones et position prédite.](images/schema_reseau_fibre.png)

Pendant l’entraînement, le réseau apprend en comparant sa prédiction à une position de référence. Il ajuste ses **poids** pour réduire l’écart. Une fois le modèle entraîné, les poids restent fixes : le réseau les réutilise pour prédire la position du cœur sur une nouvelle image. Les poids sont enregistrés dans le fichier `Entrainement/resultats/modele_fibre.npz` du dossier réseau.

## Comment les fichiers sont-ils reliés ?

![Les scripts de préparation et d’entraînement produisent un fichier de poids commun à la prédiction sur PNG et en direct.](images/organisation_reseau.svg)

Le lien entre les deux parcours est **`modele_fibre.npz`** : l’entraînement le produit et les deux modes de prédiction le chargent. Si les poids sont déjà fournis, on peut tester une image **sans réentraîner**.

## 1. Entraînement

### D’où viennent les exemples ?

Notre enseignant nous a fourni une vidéo de la fibre. Nous l’avons découpée en deux extraits pour faciliter l’analyse : V1 (première partie) et V2 (seconde partie).

Sur une capture de référence, nous avons repéré à la main les bords supérieur et inférieur de la fibre et la zone où chercher le cœur.

![Annotation manuelle de la fibre avec des flèches vers ses deux bords et la zone où chercher le cœur.](images/annotation_fibre.svg)

*Exemple tiré de V2, trame 15. Le cadre vert indique la zone de recherche du cœur, pas la position exacte de son axe.*

À partir de ce repère, un suivi automatique a proposé des positions du cœur sur les autres trames. `Suivi.csv` contient une ligne par trame : son numéro, son temps et, quand le suivi donne un résultat exploitable, la hauteur estimée du cœur en pixels et le bord supérieur. Si une position n’est pas trouvée, la case correspondante reste vide.

**Entrée du réseau : le profil de luminosité.**  
La caméra mesure les niveaux de gris. Le code réduit l’image à 960 × 600 px, résume la luminosité ligne par ligne dans plusieurs bandes, puis les combine. Il lisse le profil obtenu et conserve 150 valeurs dans une fenêtre fixe.

**Réponse à apprendre : la hauteur du cœur dans l’image d’origine, en pixels.**  
Le profil fournit les indices ; la position candidate indiquée dans `Suivi.csv` donne la cible à retrouver.

### Comment les poids ont-ils été appris ?

**59 trames** de V1 (première partie) ont servi à l’apprentissage. Le script crée aussi des variantes de ces exemples avec de petits décalages et des changements d’éclairage. **11 autres trames** de V1 servent à choisir les poids, puis **61 trames** de V2 (seconde partie) servent à la comparaison, sans entraîner le réseau sur elles.

L’écart absolu moyen est la moyenne des valeurs `|y_prédit − y_référence|`. Sur V2, il est de *9,1 px* pour le réseau contre *5,6 px* pour l’estimation « bord + décalage ». La référence est une position candidate issue du suivi classique : ce test ne donne pas une précision physique en µm.

### Les fichiers d’entraînement

| Dans `Entrainement/` | Rôle |
| --- | --- |
| `01_reperes/`, `Annotation_fibre/02_test/` | Captures de V1 et V2. Dans `Annotation_fibre/`, `captures.csv` indique l’origine des images ; `Fibre_annotee/` rassemble les repères visuels et leur légende. |
| `Suivi.csv` | Associe chaque trame à son temps et, si disponibles, à un axe candidat du cœur et à un bord supérieur. |
| `profils.py` | Extrait le profil vertical et le normalise pour limiter l’effet de la luminosité et du contraste. |
| `preparer.py` | Lit les deux extraits vidéo avec FFmpeg. Pour chaque trame, il extrait le profil de luminosité et l’associe à la position du cœur indiquée dans `Suivi.csv`, puis enregistre le tout dans `donnees.npz`. |
| `donnees.npz` | Contient les exemples prêts à entraîner : profils, cibles et métadonnées. |
| `entrainer.py` | Apprend à prédire le centre du cœur et enregistre le modèle retenu. |
| `resultats/modele_fibre.npz` | Contient les poids appris, leurs biais et les paramètres de remise à l’échelle. |
| `resultats/Predictions.csv`, `Courbe_validation.csv`, `Resultats.json` | Prédictions par trame, évolution de l’erreur de validation et bilan final. |

### Réentraîner avec les données déjà disponibles

**Si `donnees.npz` est déjà présent, passe directement à l’entraînement.** Tu n’as besoin ni des vidéos, ni de FFmpeg, ni de lancer `preparer.py`. Une fois les dépendances du projet installées, ouvre PowerShell à la racine d’`auto-pos` :

```powershell
cd .\content\sources\Reseau\Entrainement
python .\entrainer.py --donnees .\donnees.npz --sortie .\resultats_candidat
```

Le nouveau fichier de poids est enregistré dans `resultats_candidat/modele_fibre.npz`. Celui déjà utilisé par le projet reste dans `resultats/` et n’est pas remplacé.

### Reconstruire les données à partir des vidéos

Cette étape sert seulement à recréer un fichier de données. Elle **n’entraîne pas** le réseau.

1. Réunis les extraits V1 et V2 et le CSV qui leur correspond. Le CSV doit contenir une ligne par trame, dans l’ordre des vidéos, avec le numéro de trame et la hauteur du cœur en pixels si elle est connue. Laisse la position vide si elle n’est pas exploitable.
2. Vérifie que FFmpeg est disponible avec `ffmpeg -version`. Dans le dossier `Entrainement/`, lance la commande ci-dessous. Remplace les chemins proposés par ceux de tes extraits : d’abord V1, ensuite V2.

```powershell
python .\preparer.py .\Suivi.csv "C:\chemin\V1.mp4" "C:\chemin\V2.mp4" --sortie .\donnees_reconstruites.npz
```

`preparer.py` extrait le profil de luminosité de chaque trame et y associe la position déjà notée dans le CSV. Le résultat est `donnees_reconstruites.npz` : pour l’utiliser, remplace `donnees.npz` par ce nom dans la commande d’entraînement ci-dessus.

### Ajouter ses propres images

1. Place dans `images_entrainement/` des PNG bruts de 1920 × 1200 px, sans traits incrustés.
2. Pour chaque image retenue, note le nom du fichier et le *y* du cœur dans l’image d’origine. Choisis des positions variées et garde des images d’une prise séparée pour le test.
3. Avant de relancer l’entraînement, il faut convertir ces images et leurs annotations en exemples dans le fichier `.npz`, puis indiquer à `entrainer.py` quels nouveaux exemples utiliser. Le dossier `images_entrainement/` sert à rassembler les captures : le script ne le lit pas automatiquement.

## 2. Prédiction

### Tester une ou plusieurs images

Depuis `Entrainement/`, placer les PNG bruts de **1920 × 1200 px** dans `images_test/` à côté de `predire.py`.

```powershell
python .\predire.py ".\images_test\capture.png"
```

Pour tester tous les PNG du dossier, un par un :

```powershell
Get-ChildItem .\images_test -Filter *.png | ForEach-Object {
    Write-Host $_.Name
    python .\predire.py $_.FullName
}
```

Pour tester de nouveaux poids sans changer le modèle par défaut :

```powershell
python .\predire.py ".\images_test\capture.png" --modele ".\resultats_candidat\modele_fibre.npz"
```

L’origine de `y` est en haut de l’image. Avec l’option `--reference`, le réseau estime la hauteur du cœur sur les deux images et affiche l’écart entre ces deux prédictions, en pixels. Un écart positif indique que le cœur est estimé plus bas dans l’image testée. Une conversion en micromètres demande un étalonnage du montage.

### Utiliser le réseau en direct

1. Pour la configuration actuelle avec la caméra IDS, ouvre PowerShell à la racine d’`auto-pos` et lance :

   ```powershell
   python .\main.py camera main_interface_new reseau
   ```

2. Dans l’interface, sélectionne **Réseau** pour activer la prédiction.

| Fichier | Rôle |
| --- | --- |
| `Entrainement/predire.py` | Charge les poids et contient la fonction de prédiction, que le direct réutilise. |
| `predire_temps_reel.py` | Lit la dernière trame disponible quand le réseau est activé, estime le cœur et publie le résultat. Il n’ouvre pas la caméra et ne pilote pas la platine. |
| `reseau_to_shm_header.py` | Définit les échanges en mémoire partagée (SHM). Le réseau lit `camera_frame`, `frame_id`, `predict_active` et écrit uniquement `prediction_fibre`. |
| `requirements-direct.txt` | Dépendances pour utiliser le modèle déjà entraîné en direct. |

En direct, le réseau indique la hauteur estimée du cœur en pixels et le numéro de l’image correspondante. Il enregistre aussi les heures de capture et de calcul, si elles sont disponibles. Si le calcul ne peut pas aboutir, par exemple si l’image n’a pas les dimensions attendues, le programme indique la cause au lieu de renvoyer une position.

Pour utiliser un modèle réentraîné, sauvegarde les poids actuels, ferme la session, remplace le fichier `modele_fibre.npz` et relance.

</div>
