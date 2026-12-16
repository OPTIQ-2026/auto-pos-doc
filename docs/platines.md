---
icon: lucide/move
---

# Platines Zaber

Deux platines (X et Y, course 0 à 25 mm) pilotées avec `zaber_motion` en protocole binaire,
sur le port série `COM6`.

Le script de test `stepper/platine zaber test 1.py` détecte les platines, limite leur course
entre 2 et 20 mm, règle la vitesse à 0,5 mm/s puis les envoie à une position cible.

```python title="stepper/platine zaber test 1.py"
--8<-- "content/sources/stepper/platine zaber test 1.py"
```

Dans l'interface, c'est la classe [`Stage`](Interface_Reseau/main_interface.md#101-protection-mecanique) qui pilote la platine.
