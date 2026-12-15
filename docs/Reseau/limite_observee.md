---
icon: lucide/triangle-alert
---

# Limite observée

<div class="reseau-fibre-justifie" markdown="1">

**Quand la fibre se déplace, la prédiction du réseau peut rester presque fixe.** On le voit sur deux trames de la vidéo brute du 15 décembre.

![À 14,6 s et 24,6 s, le milieu des bords passe d’environ 240 à 350 px et la prédiction de 292,95 à 296,03 px.](images/limite_trames.png)

*On mesure la hauteur depuis le haut de l’image. Le milieu des bords descend d’environ 110 px, la prédiction de seulement 3,09 px.*

## Ce qu’on a testé hors ligne

Sur les 936 trames du brut, on a comparé le réseau initial, le même réseau avec recentrage et une estimation à partir des seuls bords.

Le réseau initial lit toujours les lignes 220 à 369 du profil de luminosité. Pour le recentrer, on déplace cette fenêtre de 150 valeurs pour que la ligne 295 corresponde au milieu des bords. On garde les mêmes poids. Pour afficher le résultat sur la vidéo (960 × 600 px), on divise la sortie du réseau par deux, puis on ajoute le déplacement de la fenêtre.

## Ce qu’on observe

On a réservé **200 trames** en deux blocs, de 26 à 30 s et de 59 à 75 s, avec deux secondes de marge de chaque côté. On prend comme référence le **milieu géométrique des bords**, mesuré dans les colonnes centrales de l’image. Pour le recentrage et le suivi par les bords seuls, on utilise les colonnes latérales.

![Écart absolu moyen sur les 200 trames réservées. Réseau initial 26,73 px, réseau recentré 4,84 px, bords seuls 0,57 px.](images/limite_ecarts.png)

Après correction d’un décalage constant estimé hors test, on obtient presque le même écart avec le réseau recentré (0,253 px) et les bords seuls (0,256 px).

## Ce qu’on en conclut

On suit mieux la fibre, mais on ne distingue pas assez bien son cœur pour l’annoter. On n’a donc pas réentraîné le réseau. Ces écarts ne donnent aucune précision en micromètres. Les deux blocs proviennent d’une seule prise. On ne peut pas comparer directement le brut aux vidéos Profil et Réseau, enregistrées séparément.

## Comment poursuivre

1. **Ne rien remplacer dans le direct.** Avec les vidéos actuelles, s’en tenir au suivi géométrique. Garder le recentrage dans un script séparé et conserver l’échelle de sortie du modèle.
2. **Si des trames où le cœur est visible deviennent disponibles**, l’annoter à plusieurs hauteurs sans afficher les prédictions. Écarter les cas ambigus.
3. **Réserver des blocs entiers** avant l’entraînement et, si possible, une prise indépendante.
4. **Comparer le réseau initial, le repère « bord + décalage » et le candidat** aux mêmes annotations indépendantes. Estimer le décalage sur le lot d’entraînement. N’adopter le candidat que si le gain sur les deux autres méthodes dépasse l’incertitude d’annotation et se confirme sur les passages réservés.

</div>
