# Documentation technique - Orchestrateur `main.py`

- **Projet :** `auto-pos` - Master OPTIQ
- **Fichier décrit :** `auto-pos/main.py`
- **Référence :** contenu de l’archive `projet.zip` fournie avec le projet.
- **Auteur :** Emilien Lecron--Devauchelle

## 1. Rôle

`main.py` initialise la mémoire partagée, lance les scripts demandés comme processus enfants indépendants, surveille leur état, puis arrête les processus restants et supprime la SHM. Il ne contient pas la logique métier de la caméra, du filtrage ou des platines.

L’indépendance des processus est donc assurée au niveau du lancement. Elle ne garantit pas que chaque interface respecte effectivement les responsabilités prévues ni que toutes les variables qu’elle utilise soient raccordées au contrat SHM.

## 2. Programmes enregistrés

`launch_program` convertit le nom fourni en minuscules et retire un suffixe `.py` éventuel avant de le rechercher dans le registre.

| Identifiant | Script lancé | Argument ajouté |
|---|---|---|
| `camera` | `content/sources/filtrage/camera_connection.py` | `--shm` |
| `filtrage` | `content/sources/filtrage/main_filtrage.py` | — |
| `reseau` | `content/sources/Reseau/predire_temps_reel.py` | — |
| `stepper` | `content/sources/stepper/main_stepper.py` | — |
| `interface_emilien` | `content/sources/interface_test_emilien/main_interface.py` | — |
| `interface` | `content/sources/interface/main_interface.py` | — |
| `interface_reseau` | `content/sources/interface_reseau/main_interface.py` | — |
| `main_interface_new` | `content/sources/interface_reseau/main_interface_new.py` | — |
| `interface_reseau_2` | `content/sources/interface_reseau_saved/main_interface.py` | — |

Le chemin caméra actuellement enregistré se trouve dans le dossier `filtrage`. Le choix du script `interface` ou d’une de ses variantes n’est pas automatique : il faut fournir l’identifiant correspondant.

## 3. Démarrage

Lancer la commande depuis le dossier racine `auto-pos/`, après installation des dépendances nécessaires :

```powershell
python main.py camera filtrage stepper interface_reseau
```

Exemple pour démarrer uniquement la caméra et le filtrage :

```powershell
python main.py camera filtrage
```

Le programme attend au moins un identifiant. Les noms ne sont pas fournis à `argparse` comme choix prédéfinis : un nom inconnu déclenche une erreur lors du lancement, affichée par le bloc de gestion d’erreur de `main()`.

## 4. Séquence d’exécution

1. Le répertoire `content/sources` est ajouté au chemin d’import Python.
2. `initialize_shm()` vérifie la présence du répertoire SHM puis appelle `_initialize()`.
3. Pour chaque identifiant fourni, `launch_program()` vérifie que le script existe, prépare `PYTHONPATH`, définit le répertoire de travail sur `content/sources`, puis lance le script avec `subprocess.Popen`.
4. Seul le programme `camera` reçoit l’argument `--shm` via `PROGRAM_ARGUMENTS`.
5. `monitor()` vérifie périodiquement les processus. Dès qu’un processus se termine, quel que soit son code de sortie, la surveillance s’arrête.
6. Le bloc `finally` appelle `stop_all()`, puis `cleanup_shm()`.

## 5. Arrêt et gestion des erreurs

- `CTRL+C` interrompt la surveillance et déclenche l’arrêt des processus enfants.
- `stop_all()` envoie d’abord une demande de terminaison à chaque processus encore actif. Après cinq secondes, un processus toujours actif est arrêté de force.
- La SHM est supprimée après l’arrêt des enfants, si son initialisation a abouti.
- Une exception est imprimée par `main()`, puis le nettoyage est tenté. Le code ne relaie pas explicitement un code d’échec non nul à l’appelant.
- Si un enfant termine de lui-même, `monitor()` ne redémarre pas cet enfant et n’attend pas les autres : il passe directement au nettoyage de l’ensemble.

Il faut donc surveiller les messages de chaque module et ne pas interpréter le simple lancement de `main.py` comme une validation de la chaîne complète. Les essais avec les platines doivent être réalisés dans les conditions définies par l’équipe et avec l’autorisation requise.

## 6. Remarque sur le périmètre fonctionnel

L’orchestrateur permet de démarrer plusieurs programmes séparés, mais la compatibilité des échanges est définie ailleurs, dans `shm_config.py` et dans les adaptateurs des modules. Par exemple, la caméra publie `camera_frame`; une interface utilisant le nom non déclaré `current_image` n’est pas rendue compatible par le seul fait qu’elle soit lancée comme processus séparé.

Consulter [shm_documentation.md](./shm_documentation.md) pour le registre des variables et les écarts d’intégration observés.

Pour la séparation des responsabilités et les flux de données prévus entre processus, consulter [architecture_cible.md](./architecture_cible.md).
