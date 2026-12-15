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

### Avant de commencer

Si `donnees.npz` est déjà disponible et qu’on souhaite réentraîner le réseau sur les mêmes exemples, on passe directement à l’étape 2. Si on souhaite seulement tester une image avec le modèle déjà entraîné, on passe à la section « Prédiction ».

Pour exécuter les commandes ci-dessous, ouvrir PowerShell à la racine d’`auto-pos`, puis se placer dans le dossier qui contient les scripts :

```powershell
cd .\content\sources\Reseau\Entrainement
```

### Étape 1 : reconstruire les données à partir des vidéos

Cette étape n’est nécessaire que si on souhaite créer un fichier de données à partir de vidéos et de leur suivi. `preparer.py` utilise FFmpeg pour lire les vidéos trame par trame. Le script calcule le profil de luminosité de chaque trame et l’associe à la hauteur du cœur indiquée dans le CSV, lorsqu’elle est disponible. Il ne repère pas le cœur et n’entraîne pas le réseau.

Pour utiliser deux nouveaux extraits à la place de V1 et V2 :

1. Enregistrer le suivi au même format que `Suivi.csv`, par exemple sous le nom `Suivi_nouveau.csv`. Il faut une ligne par trame : d’abord celles du premier extrait (`video=1`), puis celles du second (`video=2`). La numérotation des trames repart à 1 pour chaque extrait. Si la position du cœur n’est pas exploitable, laisser la case correspondante vide.
2. Installer FFmpeg si nécessaire, puis vérifier qu’il est accessible dans PowerShell avec `ffmpeg -version`. Dans la commande suivante, indiquer le nom du CSV, puis le chemin du premier extrait et celui du second. Les vidéos n’ont pas besoin de s’appeler V1 ou V2 : c’est leur ordre dans la commande qui compte.

```powershell
python .\preparer.py .\Suivi_nouveau.csv "C:\Videos\extrait_1.mp4" "C:\Videos\extrait_2.mp4" --sortie .\donnees_nouvelles.npz
```

Le script crée `donnees_nouvelles.npz` sans modifier `donnees.npz`. On passe ensuite à l’étape 2 en utilisant `donnees_nouvelles.npz`.

### Étape 2 : entraîner le réseau

Pour réentraîner sur le jeu déjà fourni :

```powershell
python .\entrainer.py --donnees .\donnees.npz --sortie .\resultats_candidat
```

- `--donnees` indique le fichier d’exemples que le réseau va utiliser. Si on utilise les exemples préparés à l’étape 1, remplacer `donnees.npz` par `donnees_nouvelles.npz` dans la commande.
- `--sortie` indique où enregistrer le nouveau `modele_fibre.npz`. Le dossier `resultats_candidat/` permet de garder les poids actuels dans `resultats/` pour comparer les deux modèles.

Dans la version actuelle, `entrainer.py` répartit les trames de V1 et V2 en trois groupes :

- **Entraînement (V1, avant 18 s)** : le réseau ajuste ses poids à partir de ces trames.
- **Validation (V1, à partir de 20 s)** : on retient la version des poids qui donne le plus faible écart sur ces trames, sans les utiliser pour l’apprentissage.
- **Test final (V2)** : on compare les prédictions du modèle retenu aux positions indiquées par le suivi, sans modifier les poids.

Si on utilise de nouveaux extraits et que ce découpage ne convient plus, adapter les conditions `train` (ligne 28), `valid` (ligne 29) et `test` (ligne 32) dans [`entrainer.py`](https://github.com/OPTIQ-2026/auto-pos/blob/main/content/sources/Reseau/Entrainement/entrainer.py#L28-L32) avant de lancer l’entraînement.

```python
train=(vid==1)&(t<18)&known
valid=(vid==1)&(t>=20)&known
test=(vid==2)&(abs(t-2.8)>1.00001)&known
```

`vid` désigne le numéro de l’extrait, `t` le temps en secondes et `known` indique qu’une position du cœur est disponible dans le suivi. Pour V2, on laisse de côté les trames à environ une seconde de part et d’autre du repère manuel, placé à 2,8 s dans l’extrait d’origine.

Ce découpage a été choisi pour les extraits d’origine. Si les nouveaux extraits ne permettent pas cette répartition, il faudra adapter le découpage dans `entrainer.py` avant de lancer l’entraînement.

### Ajouter ses propres images

1. Placer dans `images_entrainement/` des PNG bruts de 1920 × 1200 px, sans traits incrustés.
2. Pour chaque image retenue, noter le nom du fichier et le *y* du cœur dans l’image d’origine. Choisir des positions variées et garder des images d’une prise séparée pour le test.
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

1. Pour la configuration actuelle avec la caméra IDS, ouvrir PowerShell à la racine d’`auto-pos` et lancer :

   ```powershell
   python .\main.py camera main_interface reseau
   ```

2. Dans l’interface, sélectionner **Réseau** pour activer la prédiction.

| Fichier | Rôle |
| --- | --- |
| `Entrainement/predire.py` | Charge les poids et contient la fonction de prédiction, que le direct réutilise. |
| `predire_temps_reel.py` | Lit la dernière trame disponible quand le réseau est activé, estime le cœur et publie le résultat. Il n’ouvre pas la caméra et ne pilote pas la platine. |
| `reseau_to_shm_header.py` | Définit les échanges en mémoire partagée (SHM). Le réseau lit `camera_frame`, `frame_id`, `predict_active` et écrit uniquement `prediction_fibre`. |

 En direct, le réseau estime la hauteur du cœur en pixels sur la dernière trame disponible du flux vidéo. Le résultat est associé au numéro de cette trame. Il enregistre aussi les heures de capture et de calcul, si elles sont disponibles. Si le calcul ne peut pas aboutir, par exemple si l’image n’a pas les dimensions attendues, le programme indique la cause au lieu de renvoyer une position.

Pour utiliser un modèle réentraîné, fermer la session, faire une copie des poids actuels, remplacer le fichier `modele_fibre.npz`, puis relancer la session.

[Limite observée](limite_observee.md)

</div>
