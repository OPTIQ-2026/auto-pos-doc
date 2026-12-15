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

Un réseau de neurones est un modèle composé de plusieurs couches de petites unités de calcul. Dans notre cas, deux couches de **24 puis 8 neurones** combinent **150 valeurs de luminosité** pour estimer une seule valeur : la hauteur **y** du cœur.

### Comment le réseau repère le cœur

![Les quatre étapes : image de la fibre, profil de luminosité, réseau de neurones et position prédite.](images/schema_reseau_fibre.png)

Pendant l’entraînement, le réseau apprend en comparant sa prédiction à une position de référence. Il ajuste ses **poids** pour réduire l’écart. Une fois le modèle entraîné, les poids restent fixes : le réseau les réutilise pour prédire la position du cœur sur une nouvelle image.

## Comment les fichiers sont-ils reliés ?

![Les scripts de préparation et d’entraînement produisent un fichier de poids commun à la prédiction sur PNG et en direct.](images/organisation_reseau.svg)

Le lien entre les deux parcours est **`modele_fibre.npz`** : l’entraînement le produit et les deux modes de prédiction le chargent. Si les poids sont déjà fournis, on peut tester une image **sans réentraîner**.

## 1. Entraînement

### D’où viennent les exemples ?

Nous sommes partis des deux vidéos de la fibre qui nous ont été fournies. Nous en avons extrait des captures et repéré à la main, sur des images de référence, les bords supérieur et inférieur ainsi que la zone où chercher le cœur. Le suivi classique a ensuite fourni les positions candidates du cœur utilisées comme cibles dans `Suivi.csv`. Toutes les trames n’ont pas été annotées à la main.

- **Entrée du réseau :** le profil de luminosité. La caméra mesure le niveau de gris ; le code résume ces valeurs ligne par ligne et combine plusieurs bandes de l’image. À partir de l’image réduite à 960 × 600, il lisse le profil et conserve 150 valeurs dans une fenêtre fixe.
- **Réponse à apprendre :** la coordonnée verticale du cœur, en pixels dans l’image d’origine. Le profil fournit les indices ; la position candidate donne la cible à retrouver.

### Comment les poids ont-ils été appris ?

**59 trames** de V1 ont servi à l’apprentissage. Le script crée aussi des variantes de ces exemples avec de petits décalages et des changements d’éclairage. **11 autres trames** de V1 servent à choisir les poids, puis **61 trames** de V2 servent à la comparaison, sans entraîner le réseau sur elles.

L’**écart absolu moyen** est la moyenne des valeurs `|y_prédit − y_référence|`. Sur V2, il est de **9,1 px** pour le réseau contre **5,6 px** pour l’estimation « bord + décalage ». La référence est une position candidate issue du suivi classique : ce test ne donne pas une précision physique en µm.

### Les fichiers d’entraînement

| Dans `Entrainement/` | Rôle |
| --- | --- |
| `01_reperes/`, `Annotation_fibre/02_test/` | Captures de V1 et V2. Dans `Annotation_fibre/`, `captures.csv` indique l’origine des images ; `Fibre_annotee/` rassemble les repères visuels et leur légende. |
| `Suivi.csv` | Associe chaque trame à son temps et, si disponibles, à un axe candidat du cœur et à un bord supérieur. |
| `profils.py` | Extrait le profil vertical et le normalise pour limiter l’effet de la luminosité et du contraste. |
| `preparer.py` | Décode les deux vidéos avec FFmpeg et associe chaque profil aux données de sa trame. |
| `donnees.npz` | Contient les exemples prêts à entraîner : profils, cibles et métadonnées. |
| `entrainer.py` | Apprend à prédire le centre du cœur et enregistre le modèle retenu. |
| `resultats/modele_fibre.npz` | Contient les poids appris, leurs biais et les paramètres de remise à l’échelle. |
| `resultats/Predictions.csv`, `Courbe_validation.csv`, `Resultats.json` | Prédictions par trame, évolution de l’erreur de validation et bilan final. |
| `requirements.txt`, `README.txt` | Dépendances Python d’entraînement et notice du prototype. `__pycache__/` est généré par Python. |

### Réentraîner à partir des données fournies

Depuis la racine d’auto-pos, dans PowerShell :

```powershell
cd .\content\sources\Reseau\Entrainement
python -m pip install -r requirements.txt
python .\entrainer.py --donnees .\donnees.npz --sortie .\resultats_candidat
```

Le nouveau modèle est écrit dans `resultats_candidat/`, sans écraser les poids actuels. FFmpeg ne sert que si l’on doit reconstruire le jeu d’origine à partir des deux vidéos associées à `Suivi.csv` :

```powershell
python .\preparer.py Suivi.csv "V1.mp4" "V2.mp4" --sortie donnees_reconstruites.npz
```

Remplacer `V1.mp4` et `V2.mp4` par les chemins réels, dans le même ordre que dans le CSV.

### Ajouter ses propres images

1. Créer un dossier `images_entrainement/` à côté d’`entrainer.py`. Y placer des PNG bruts de **1920 × 1200 px** sans traits incrustés.
2. Associer à chaque image annotée son nom de fichier et le **y du cœur en pixels**, relevé sur l’image d’origine. Une image suffit pour vérifier cette préparation ; il faut plusieurs exemples différents pour réentraîner et une prise séparée pour évaluer.
3. Intégrer ces exemples au jeu `.npz` et adapter la sélection des lots dans `entrainer.py` avant de relancer. **Il n’existe pas encore de commande qui entraîne directement depuis un dossier de PNG.** Déposer les fichiers dans le dossier ne suffit pas : le découpage actuel entraîne sur V1 seulement.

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

Avec la caméra IDS et la configuration SHM actuelle, lance depuis la racine d’`auto-pos` :

```powershell
python .\main.py camera main_interface_new reseau
```

Dans l’interface, sélectionne **Réseau** pour activer la prédiction.

| Fichier | Rôle |
| --- | --- |
| `Entrainement/predire.py` | Charge les poids et contient la fonction de prédiction, que le direct réutilise. |
| `predire_temps_reel.py` | Lit la dernière trame disponible quand le réseau est activé, estime le cœur et publie le résultat. Il n’ouvre pas la caméra et ne pilote pas la platine. |
| `reseau_to_shm_header.py` | Définit les échanges en mémoire partagée (SHM). Le réseau lit `camera_frame`, `frame_id`, `predict_active` et écrit uniquement `prediction_fibre`. |
| `requirements-direct.txt` | Dépendances pour utiliser le modèle déjà entraîné en direct. |

En direct, le réseau indique la hauteur estimée du cœur en pixels et le numéro de l’image correspondante. Il enregistre aussi les heures de capture et de calcul, si elles sont disponibles. Si le calcul ne peut pas aboutir, par exemple si l’image n’a pas les dimensions attendues, le programme indique la cause au lieu de renvoyer une position.

Pour utiliser un modèle réentraîné, sauvegarde les poids actuels, ferme la session, remplace le fichier `modele_fibre.npz` et relance.

</div>
