---
icon: lucide/scan-line
---

# Filtrage : mesurer la fibre dans l'image

Le filtrage trouve les deux bords de la fibre dans chaque image de la caméra. Il en déduit le **diamètre** de la fibre et son **décalage** par rapport au milieu de l'image. C'est ce décalage que la platine corrige pour centrer la fibre.

<figure markdown="span">
  ![Image de la fibre avec les deux bords détectés, le centre de la fibre et le milieu de l'image](images/resultat.png)
  <figcaption>Résultat sur une image du banc : la fibre est 4,3 µm trop haut.</figcaption>
</figure>

!!! abstract "En bref"
    - **Méthode** : repérer les deux bords de la fibre sur le profil de luminosité de l'image.
    - **Répétabilité** : 0,05 µm sur la position quand la fibre est immobile, soit environ 0,15 pixel.
    - **Vitesse** : 35 ms de calcul par image, et un résultat disponible 77 ms après la prise de vue.
    - **Limite principale** : l'échelle est calée sur le diamètre supposé de la fibre, pas encore sur une mire.

## Vue d'ensemble

```mermaid
flowchart LR
  A[Image de<br>la caméra] --> B[Lissage et<br>profil vertical]
  B --> C[Correction de<br>l'inclinaison]
  C --> D[Recherche<br>des bords]
  D --> E[Diamètre]
  D --> F[Décalage]
  F --> G[Platine]
```

## 1. L'image de départ

La fibre est presque horizontale. Le fond est clair et les bords de la fibre sont sombres. En descendant dans l'image, on passe donc de clair à sombre au bord haut, puis de sombre à clair au bord bas.

<figure markdown="span">
  ![Image brute de la fibre, avec ses deux bords et une échelle de 100 µm](images/image_brute.png)
  <figcaption>Image brute. Les petites taches grises sont sans doute des poussières sur l'optique.</figcaption>
</figure>

## 2. Du profil aux bords

La fibre est presque identique d'une colonne à l'autre. On peut donc résumer l'image par une seule courbe, son **profil** :

1. un léger flou gaussien (σ = 2 px) réduit le bruit ;
2. on fait la moyenne des pixels de chaque ligne, ce qui atténue aussi les poussières ;
3. on calcule la variation de cette luminosité quand on descend dans l'image.

Un bord est l'endroit où la luminosité change le plus vite. Avec le signe choisi (− dérivée), le bord haut devient le **maximum** de la courbe et le bord bas son **minimum**.

<figure markdown="span">
  ![Image, luminosité moyenne et variation, alignées sur le même axe vertical](images/profil.png)
  <figcaption>Les trois vues partagent le même axe vertical : chaque pic de droite correspond à un bord de la fibre.</figcaption>
</figure>

Le bord bas est cherché entre 110 et 140 µm sous le bord haut, car une fibre standard mesure 125 µm. Un autre objet de l'image a ainsi peu de chances d'être pris pour un bord.

## 3. Corriger l'inclinaison

La fibre n'est jamais parfaitement horizontale. Sans correction, la moyenne sur toute la largeur étale les bords.

On coupe l'image en 16 bandes verticales et on repère le bord haut dans chacune. La droite qui passe par ces points donne l'inclinaison, puis chaque bande est décalée pour remettre la fibre à l'horizontale.

<figure markdown="span">
  ![Position du bord haut dans les 16 bandes, et pic du bord avec et sans correction](images/inclinaison.png)
  <figcaption>Même une inclinaison de 0,13° décale le bord de 4 pixels d'un côté à l'autre. Après correction, le pic est plus haut et plus net.</figcaption>
</figure>

L'inclinaison utilisée est la médiane des 15 dernières images, pour éviter les sauts. Elle sert aussi à mesurer le diamètre perpendiculairement à la fibre.

## 4. Plus précis que le pixel

Un pixel représente 0,30 µm. Pour faire mieux, on fait passer une parabole par le point le plus haut du pic et ses deux voisins. Le sommet de la parabole donne la position du bord.

<figure markdown="span">
  ![Parabole passant par les trois points les plus hauts du pic](images/sous_pixel.png){ width="600" }
  <figcaption>Le bord est placé à 378,93 px, et pas simplement à 379 px.</figcaption>
</figure>

## 5. Diamètre et décalage

L'échelle vient de la taille d'un pixel de la caméra et du grossissement :

**5,86 µm ÷ 19,31 = 0,3035 µm par pixel**

- **Diamètre** : distance entre les deux bords, corrigée de l'inclinaison.
- **Décalage** : centre de la fibre moins milieu de l'image. Il est positif si la fibre est trop basse.

Le décalage est envoyé au programme `stepper`, qui déplace la platine. **Aucun décalage n'est envoyé** quand la mesure n'est pas sûre :

- un des bords n'est pas assez contrasté ;
- l'image est saturée (au moins un pixel à 255) ;
- la platine bouge, ou vient de s'arrêter (0,1 s) ;
- aucune image n'est arrivée depuis 1 s.

## 6. Le cœur de la fibre

Le cœur apparaît comme deux fines lignes sombres autour du centre. Elles sont beaucoup moins contrastées que les bords, donc on utilise un autre filtre, la **différence de gaussiennes** : l'image peu floue (σ = 2 px) moins l'image très floue (σ = 10 px). Le fond disparaît et les lignes fines restent.

<figure markdown="span">
  ![Lignes du cœur repérées sur la vidéo de test et sur le profil filtré](images/coeur.png)
  <figcaption>Vidéo de test, avec un autre grossissement et un autre éclairage que le banc : le bord haut y est une ligne claire et le bord bas une ligne sombre.</figcaption>
</figure>

On obtient la distance entre les deux lignes et le **décentrage**, c'est-à-dire l'écart entre le centre du cœur et celui de la fibre.

!!! warning "Dépend de la mise au point"
    Sur le banc, les lignes du cœur ne sont pas toujours visibles, sans doute à cause de la mise au point ou de l'éclairage. Dans ce cas, le programme affiche « coeur : mesure peu fiable ». Le centrage continue de fonctionner, car il n'utilise que les bords.

## 7. D'une image à l'autre

La fibre bouge peu entre deux images. On cherche donc chaque bord près de sa position précédente, ce qui évite de sauter sur un autre objet :

- **bord haut** : à ± 50 px (15 µm) ;
- **bord bas et lignes du cœur** : à ± 10 px (3 µm).

Si le bord haut est perdu pendant 3 images de suite, on le recherche dans toute l'image. On fait de même quand la platine bouge, car la fibre peut alors sauter plus loin que ces zones.

## Résultats sur le banc

| Essai | Images | Bords détectés | Diamètre moyen | Écart-type |
|---|---|---|---|---|
| Fibre presque immobile | 1334 | 100 % | 125,8 µm | 0,03 µm |
| Essai de 3 min 30 | 3368 | 97,5 % | 125,0 µm | 0,5 µm |

<figure markdown="span">
  ![Position de la fibre et diamètre mesuré pendant l'essai de 3 min 30](images/mesure_temps.png)
  <figcaption>Essai de 3 min 30. Le diamètre est stable quand la fibre l'est ; les pics apparaissent aux moments où sa position varie.</figcaption>
</figure>

### Répétabilité de la position

Pour centrer la fibre, c'est la position qui compte le plus. Pendant cet essai, la fibre est restée immobile entre 75 et 125 s. Sur ces 906 images, la position varie de **0,05 µm** (écart-type), soit environ 0,15 pixel. Ce chiffre comprend aussi les petits mouvements réels de la fibre.

### Vitesse

| Essai de 3 min 30 | Médiane | 95 % des images |
|---|---|---|
| Calcul sur une image | 35 ms | moins de 50 ms |
| Délai entre la prise de vue et le résultat | 77 ms | moins de 115 ms |

Le programme traite toujours l'image la plus récente. S'il est plus lent que la caméra, il saute des images au lieu de prendre du retard : ici, 15 % ont été sautées. Le délai dépend des conditions de l'essai : sa médiane va de 53 à 164 ms sur l'ensemble des essais enregistrés.

!!! note "Ce que ces chiffres montrent"
    L'échelle a été réglée sur la gaine de la fibre, supposée égale à 125 µm. La moyenne proche de 125 µm ne prouve donc pas que la mesure est exacte. L'écart-type montre en revanche que la mesure est **répétable**. Pour une échelle indépendante, il faut utiliser une mire avec [`etalonnage.py`](etalonnage.md).

## Utilisation

Avec la caméra, depuis le dossier du projet :

```bash
python main.py camera filtrage
```

Une fenêtre montre les mesures en direct. `q` pour arrêter.

<figure markdown="span">
  ![Fenêtre du filtrage en direct](images/vue_direct.png)
  <figcaption>Rouge : bord haut. Bleu : bord bas. Magenta : milieu de l'image. Une ligne grise n'est pas fiable (ici, le cœur).</figcaption>
</figure>

| Fichier créé | Contenu |
|---|---|
| `filtrage/mesures/mesures_<date>.csv` | Une ligne par image mesurée |
| `Vidéos/auto-pos/video_derniere.avi` | Vidéo de la fenêtre, remplacée à chaque lancement |

## Réglages

Ils sont au début de `filtrage.py`.

| Réglage | Valeur | Rôle |
|---|---|---|
| `GROSSISSEMENT` | 19,31 | Échelle. À refaire si on change d'objectif ou de zoom |
| `EXPOSITION_MS` | 17 ms | Temps de pose quand `filtrage.py` est lancé seul |
| `SIGMA1`, `SIGMA2` | 2 et 10 px | Petit et gros flou |
| `DIAMETRE_ATTENDU_UM`, `TOLERANCE_UM` | 125 et 15 µm | Zone où chercher le bord bas |
| `SEUIL_HAUT`, `SEUIL_BAS` | 3,0 et 1,5 | Contraste minimal des bords |
| `SEUIL_COEUR` | 0,8 | Contraste minimal des lignes du cœur |
| `ASPECT_BORDS` | `"marches"` | `"lignes"` pour la vidéo de test |

## En cas de problème

| Ce qu'on voit | Cause possible | À faire |
|---|---|---|
| Aucune fenêtre ne s'ouvre | Le filtrage ne reçoit pas d'image | Lancer aussi `camera` dans la même commande |
| « mesure peu fiable », bord haut gris | Fibre hors de l'image, à moins de 30 px du bord de l'image, ou floue | Recentrer la fibre, refaire la mise au point |
| Bord haut rouge, bord bas gris | Bord bas flou, ou échelle fausse : il n'est cherché qu'entre 110 et 140 µm | Refaire la mise au point, vérifier `GROSSISSEMENT` |
| Diamètre stable mais loin de 125 µm | Échelle fausse | Refaire l'étalonnage avec [`etalonnage.py`](etalonnage.md) |
| Bords bien détectés, mais la platine ne corrige pas | Image saturée : aucun décalage n'est envoyé | Baisser l'exposition |

## Code

- [filtrage.py](filtrage.md) : les fonctions de la mesure
- [etalonnage.py](etalonnage.md) : l'étalonnage de l'échelle avec une mire
