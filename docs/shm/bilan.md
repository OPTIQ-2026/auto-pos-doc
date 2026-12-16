# Retour d’expérience technique - Architecture et intégration

- **Projet :** `auto-pos` - Master OPTIQ
- **État du livrable :** prototype expérimental, avec des fonctions partiellement opérationnelles
- **Périmètre :** architecture, contrats inter-modules, processus de développement et état du code livré
- **Auteur :** Emilien Lecron--Devauchelle

## 1. Architecture prévue et critères d’évaluation

Le travail était réparti entre neuf membres. Une architecture transverse fondée sur des processus indépendants et une mémoire partagée (SHM) a été définie pour permettre le développement parallèle des modules. Le gestionnaire SHM, ses adaptateurs, la documentation et une procédure de raccordement étaient disponibles dès le démarrage. Le suivi transverse devait notamment permettre de vérifier les dépendances entre modules et de faire remonter les difficultés d’intégration avant les séances sur le matériel.

Le rôle d’architecture transverse consistait à maintenir ce contrat commun, suivre les dépendances et faciliter la résolution des blocages sans se substituer aux responsables de module. Le mécanisme de communication et les modalités de raccordement étaient donc définis; les difficultés principales sont apparues dans leur mise en œuvre et dans le retour tardif des problèmes d’interface.

Le présent bilan compare ce cadre aux livrables et au code disponible. Il distingue les fonctions présentes dans le dépôt, les incompatibilités et les difficultés de coordination rencontrées pouvant donner sens à certaines intégrations. Il vise à établir la documentation sur le travail au delà du produit du dit travail.

## 2. Déroulement des jalons d’intégration

| Jalon prévu | État observé | Conséquence pour le projet |
|---|---|---|
| **Période initiale de développement** : disposer de modules exécutables et tester leurs contrats avant la première séance sur le matériel. | À l’issue des deux semaines précédant cette séance, aucun ensemble de modules intégrés n’était disponible. Les premiers éléments sont arrivés dans la soirée la veille : il s’agissait de fragments de scripts, sans boucle autonome et sans raccordement opérationnel à la SHM. | Les incompatibilités ont été découvertes au moment prévu pour les essais matériels plutôt que lors de tests indépendants. Le temps de banc a dû servir au développement et à l’intégration. |
| **Première séance matérielle** : intégrer des modules préparés et valider le fonctionnement de la chaîne. | La séance n’était pas organisée autour d’un plan partagé d’intégration et d’essais. Le banc a été principalement mobilisé pour assembler des portions de code en un programme monolithique. Un assistant IA de VS Code a été utilisé abondament pour certains codes durant cette phase. Le résultat fonctionnait partiellement et plusieurs parties ne pouvaient pas être expliquées ou déboguées de manière satisfaisante pendant la séance. | La génération et l’assemblage tardifs ont remplacé la validation incrémentale. Faute de tests hors banc et de contrats vérifiés, les défauts de conception et de raccordement communiqués ont été traités dans un environnement contraint. |
| **Période entre les deux séances** : corriger les blocages remontés et stabiliser les interfaces. | La nécessité de respecter le contrat SHM a été rappelée à plusieurs reprises et un appui à l’intégration était disponible. Les problèmes de compatibilité n’ont pas été remontés assez tôt. Des modifications de fichiers SHM ont également été effectuées sans validation avec la responsabilité de l’architecture, puis annulées pour rétablir l’état de référence. | Les changements de l’infrastructure commune n’étaient pas encadrés. Les blocages d’interface sont restés ouverts jusqu’à la séance suivante. |
| **Seconde séance et dépôt** : vérifier un prototype stable, reproductible et démontrable. | Les scripts sont arrivés la veille de la seconde séance, tenue la veille du dépôt, et restaient incompatibles avec la SHM. La séance a montré un fonctionnement intermittent, sans validation documentée de bout en bout. Le non respect du contrat a été assumé par des parties mais rejeté et accepté comme exigeance par le groupe. | Les problèmes d’intégration ont persisté jusqu’à la dernière échéance de travail utile. Le fonctionnement ponctuel observé ne permet pas de conclure à une chaîne reproductible ou à un produit finalisé. |
|
## 3. Écarts d’architecture et de contrat logiciel

### 3.1 Séparation des responsabilités

- **Acquisition caméra :** `main.py` associe l’identifiant `camera` à `content/sources/filtrage/camera_connection.py`. Ce programme importe `filtrage_to_shm_header` et des constantes/fonctions de `filtrage.py`. Un autre point d’entrée existe dans `content/sources/camera/main_camera.py`, mais il n’est pas celui sélectionné par l’orchestrateur. Le placement et les dépendances de l’acquisition créent ainsi un couplage avec le module de traitement.
- **Traitement d’image :** `filtrage/main_filtrage.py` consomme les trames, exécute la mesure de fibre et de profil, calcule le décalage, journalise les résultats et peut afficher les images. Il ne se limite donc pas à un filtre d’image au sens strict. Le nom du module et sa proximité avec le programme caméra rendent moins lisible la frontière entre acquisition et mesure.
- **Interface et prédiction :** `content/sources/interface/main_interface.py` importe directement `charger_modele`, `prediction` et `profil_image` depuis le code d’entraînement. La boucle de rafraîchissement appelle `update_prediction()`, qui effectue l’inférence à partir de l’image, alors qu’un processus distinct, `content/sources/Reseau/predire_temps_reel.py`, est prévu pour la prédiction. La responsabilité de calcul n’est donc pas identique selon l’interface sélectionnée.
- **Variantes de l’interface réseau :** `content/sources/interface_reseau/main_interface.py` propose par défaut `SOURCE = "shm"` et consomme les images du processus caméra dans ce mode. Le même fichier contient également des chemins de sources locales, une caméra simulée et l’interface d’enregistrement `capture.py`. Ces modes sont utiles pour les essais simulés, mais rendent nécessaire l’identification explicite du mode actif lors d’une démonstration.

### 3.2 Incompatibilités SHM

| Échange prévu | Écart constaté | Effet |
|---|---|---|
| La caméra publie l’image dans `camera_frame`; les consommateurs utilisent le même nom et le même format. | `interface/main_interface.py` lit et écrit `current_image`, absent de `SHARED_VARIABLES`. Son adaptateur `interface_to_shm_header.py` vérifie les noms dans ses variables globales au lieu de consulter le registre SHM; ses appels ne raccordent donc pas correctement cette interface aux segments déclarés. | L’image n’est pas échangée avec la caméra via le contrat établi. Le format publié par la caméra est un dictionnaire contenant notamment l’image et ses métadonnées, pas un tableau brut sous le nom `current_image`. |
| Le filtrage publie des données que l’interface et le stepper peuvent lire. | `mesure_fibre` et `arret_demande` ne sont pas déclarées dans `SHARED_VARIABLES`. `filtrage_to_shm_header.py` les conserve en variables globales locales au processus. | La mesure détaillée et la demande d’arrêt ne sont pas transmises aux autres processus par ces clés. En revanche, `decalage` et `t_decalage` sont déclarées et partagées. |
| Les valeurs de position et les consignes ont des unités et une représentation cohérentes. | Le contrôleur publie `current_position` en µm et `POS_x`/`POS_y` en mm. Les interfaces utilisent aussi `CIBLE_X`/`CIBLE_Y` et `commande_stepper`, selon des chemins différents. | Plusieurs représentations coexistent. Sans contrat d’unités et de responsabilités explicite pour chaque échange, les consommateurs doivent connaître les conventions particulières de leur variante. |

## 4. Organisation du code et maintenabilité

Les points d’entrée de l’interface représentent environ 1 100 à 1 230 lignes (`interface/main_interface.py` : 1 132; `interface_reseau/main_interface.py` : 1 231). `stepper/main_stepper.py` en compte 527. Ces fichiers regroupent plusieurs responsabilités : logique métier, interactions SHM, interface graphique, conversions d’images, accès au matériel, simulation ou journalisation.

Quelques éléments concrets illustrent les coûts de cette organisation :

- `interface/main_interface.py` contient trois fonctions de conversion d’image (`decode_image`, `as_image`, `as_gray_image`) et une extraction de mesures acceptant plusieurs alias de clés (anglais/français). Cette tolérance permet d’accepter des formes différentes, mais masque aussi l’absence d’un format d’échange unique.
- Cette même interface contient le chargement du modèle et l’inférence réseau, ainsi que l’accès à l’état caméra et stepper. La séparation entre présentation, acquisition et calcul est donc incomplète dans cette variante.
- `stepper/main_stepper.py` fixe notamment `PORT = "COM8"` et `AXE_IMPOSE = "y"` dans le code. L’interface réseau définit aussi ses propres paramètres pour les modes hors SHM (`STAGE_PORT = "COM6"`). Ces réglages doivent être vérifiés selon le mode et le matériel utilisés; ils ne constituent pas une configuration centralisée, pas exportable.
- Plusieurs interfaces et versions sauvegardées sont enregistrées par `main.py`. Sans choix documenté d’une combinaison de référence, une démonstration peut exécuter des chemins fonctionnels différents.

Le volume et la structure de certains fichiers proviennent directement d'une par IA. La maîtrise de ces parties n'est pas assurées et ces dernières n'ont pas étaient relues en profondeur. La longueur des codes correspondants ne permet pas une maintenance solide.

## 5. Éléments fonctionnels et limites de validation

Le dépôt constitue une base de prototype réelle :

- le gestionnaire SHM crée des segments par variable et protège les accès par des verrous;
- le processus caméra publie `camera_frame`, puis `frame_id`;
- le filtrage consomme les trames et publie `decalage` et `t_decalage`;
- le contrôleur stepper lit `commande_stepper` et publie des positions et états;
- l’interface réseau utilise la SHM comme source par défaut et le fonctionnement a été observé partiellement sur le banc.

Ces éléments ne couvrent toutefois pas la validation de la chaîne complète. Dans `main.py`, la fin d’un processus enfant met fin à la surveillance et déclenche l’arrêt des autres.

L’usage d’un assistant IA pendant l’assemblage sur banc a fait partie du processus de développement. Les difficultés de fonctionnement, de raccordement et de débogage observées ne doivent pas être attribuées à l’IA seule : elles sont également liées à l’absence d’intégration incrémentale, de revue humaine ou de complétion de contexte pour la génération et de validation du code lors des séances.

## 6. Bilan et suite proposée

Le projet a produit plusieurs briques fonctionnelles et une infrastructure de communication, mais le contrat d’architecture n’a pas été appliqué de façon suffisamment homogène pour garantir leur intégration. Les retards de livraison, l’absence de remontée précoce des blocages, les modifications non coordonnées et le recours au banc pour assembler le système ont concentré les risques sur les dernières séances.

La qualification proportionnée est celle d’un **prototype opérationnel dont l’intégration reste à stabiliser**, plutôt que celle d’un produit fini. Il faut distinguer les fonctionnalités démontrées des fonctions encore expérimentales d'où l'exposition des limites techniques.

Pour poursuivre le développement :

1. Retenir et documenter une seule combinaison de programmes comme chemin de référence.
2. Stabiliser les noms, formats, unités et propriétaires des variables SHM; corriger les adaptateurs qui ne consultent pas le registre.
3. Séparer clairement les modes de production, de simulation et d’acquisition.
4. Ajouter des tests de contrat SHM et des essais d’intégration avec caméra et stepper simulés.
5. Centraliser ou documenter les paramètres matériels et vérifier les ports/axes avant les essais.
6. Utiliser des jalons d’intégration, une revue des changements et une validation par les responsables de module, y compris pour le code assisté par IA.
