---
icon: lucide/monitor
---

# Interface

Interface web (NiceGUI) qui réunit la caméra, la détection de `filtrage.py`, la platine Zaber
et l'asservissement en boucle fermée.

```bash
python main_interface.py
```

puis ouvrir <http://localhost:8080>.

## Réglages

Ils se trouvent à la fin de `main_interface.py`, dans le bloc `if __name__ == ...`.

| Variable | Rôle |
|---|---|
| `SOURCE` | `"filtrage"` (réglage `VIDEO` de `filtrage.py`), `"camera"`, `"video"` ou `"none"` (mode Image seul) |
| `TEST_VIDEO` | Vidéo utilisée quand `SOURCE = "video"` |
| `USE_STAGE` | `True` : vraie platine Zaber ; `False` : platine simulée |
| `STAGE_PORT` | Port série de la platine (`"COM6"`, ou `"/dev/ttyUSB0"` sous Linux) |
| `STAGE_AXIS` | Platine (0 ou 1) qui déplace la fibre verticalement dans l'image |

Sans platine, la vidéo est décalée selon la position de la platine simulée :
on peut donc tester toute la boucle sans matériel.

`interface-v2.py` et `fiber_auto_positioning_layout.py` sont deux variantes de mise en page du même programme.

## Référence du code

::: main_interface
    options:
      show_root_heading: false
      heading_level: 3
      members:
        - Stage
        - FakeStage
        - SimulatedCamera
        - NoSource
        - FiberController
        - FiberGUI
