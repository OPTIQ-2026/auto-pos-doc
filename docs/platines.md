---
icon: lucide/move
---

# Platines Zaber

Deux platines linéaires Zaber (X et Y, course 0 à 25 mm), pilotées avec `zaber_motion` en protocole binaire.
Seul l'axe y déplace la fibre dans l'image.

## Branchement

Les platines passent par un adaptateur USB-série (FTDI). Le port est réglé en haut de `stepper/main_stepper.py`
(`PORT = "COM8"` sur le PC du banc). Son numéro change selon la prise USB : le vérifier dans le
Gestionnaire de périphériques avant chaque séance.

## Boucle de centrage : `main_stepper.py`

::: main_stepper
    options:
      show_root_heading: false
      members: false

Principaux réglages, en haut du fichier :

| Réglage | Valeur | Rôle |
|---|---|---|
| `PORT` | `"COM8"` | Port série des platines |
| `AXE_IMPOSE` | `"y"` | Seul axe qui déplace la fibre dans l'image |
| `GAIN_BOUCLE` | 0,6 | Fraction de l'erreur corrigée à chaque cycle |
| `ZONE_MORTE_UM` | 0,5 µm | En dessous, on ne bouge pas |
| `PAS_MAX_UM` | 50 µm | Déplacement maximal par correction |
| `DEPLACEMENT_MAX_UM` | 2000 µm | Déplacement total maximal depuis le départ |
| `NB_MESURES` | 3 | Images par cycle (on garde la médiane) |

L'interface ne pilote pas la platine elle-même : elle envoie ses commandes (start, stop, déplacements manuels)
à `main_stepper.py` par la variable `commande_stepper`.

## Résultat sur le banc

![Erreur de centrage à chaque cycle](images/boucle_convergence.png)

Journal du 15/12 (`stepper/journal/journal_20261215_143719.csv`) : 373 cycles en 5 min 30.
Pendant les 220 premières secondes, l'erreur fait des sauts de 50 à 100 µm ; chacun est ramené près de zéro
en quelques cycles, puisque le gain de 0,6 divise l'erreur par environ 2,5 à chaque correction.
Ensuite, l'erreur reste centrée sur 0 : 0,5 µm en moyenne quadratique, et 80 % des cycles dans la zone morte.
Entre la capture de l'image et la fin de la correction, il faut environ 350 ms.

## Script de test

`stepper/platine zaber test 1.py` détecte les platines, limite leur course entre 2 et 20 mm,
règle la vitesse à 0,5 mm/s puis les envoie à une position cible. Son port (`COM5`) est réglé à part : l'adapter au besoin.

```python title="stepper/platine zaber test 1.py"
--8<-- "content/sources/stepper/platine zaber test 1.py"
```
