# L'ECS Hybride
Au début du projet nous avions décidé d'utiliser une méthode de développement appelée hybride. Les premières classes suivront donc le formalisme inhérent à cette méthodologie. Cependant, la méthode étant en bêta, les tutoriels et la documentation se référent en grande majorité à la méthode "Classique" que nous avons donc utilisée pour des fonctionnalités plus complexes (Ex: Drag and drop).
Pour plus d'information sur la méthode ECS et hybride, vous pouvez consulter notre présentation et son antisèche disponible sur Google Drive : 
* Slides https://drive.google.com/open?id=1wb14JSDes2-sprFNhC1KXi4ACe5yFc6oBZTPA_pl8NU
* Antisèche https://drive.google.com/open?id=1OG0R_wNgDU8PK9U9TFV0MB6LHZLRmMfHXaRiU2H3e9I

#  Les différentes classes
## Les classes d'objets
Les classes dont le nom finit par "Script" (Ex: CableScript) représentent les données d'un objet de jeu (GameObject) et celles finissant par "System" (Ex: InterrupteurSimpleSystem) décrivent le comportement de cet objet. Tout deux sont et doivent être placés sur le prefab correspondant dans l'éditeur d'Unity.

## Les classes "Manager" 
Elles s'occupent de gérer des fonctionnalités importantes du jeu (Ex: musique, niveau du jeu, ...).

# Les prefabs et la construction d'un niveau
Les prefabs permettent de sauvegarder un objet de jeu dans son état initial pour pouvoir le réutiliser.

## Les objets de jeu
### Les socles, portes et câbles
* Les portes AND et OR reçoivent les états des câbles en entrée et selon leur type retourne en sortie TRUE ou FALSE si le "courant" doit passer ou non.
* Les socles reçoivent le "courant" des deux câbles d'entrées et transmet leur état à la porte. Les socles NOT ont en plus la particularité d'inverser la sortie de la porte.
* Les câbles vérifient l'état de leur prédécesseur (un autre câble, interrupteur, socle, ...) pour s'activer ou non.

### Les interrupteurs
* Les interrupteurs peuvent être activés ou désactivés par le joueur en le touchant sur l'écran.
* Les interrupteurs peuvent être bloqués dans un des deux états.

### L'objectif
* L'objectif vérifie l'état de son câble d'entrée pour déterminer si le niveau est terminé ou non.
* L'objectif peut être bloqué en amont par le CompteurPorte qui permet de vérifier que TOUTES les socles soient ACTIFS.

### Autres
* La radio contient permet au toucher de changer la musique par une autre choisit aléatoirement dans la liste.
* L'objet EcranFinDeNiveau contient le panel qui s'affiche quand un niveau est terminé (victoire ou défaite).
* L'objet écran de dialogue permet d'afficher une boîte de dialogue avec un personnage au début du niveau (ou à la fin mais s'affiche en même temps que l'animation de fin, voir section "Bugs connus").

## Les niveaux
* Il faut instancier les GameObject qui serviront à créer le niveaux.
* Prendre comme base le niveau 1 pour récupérer les objets essentiels (zone de jeu, levelManager, etc).
* Modifier les attributs de ces objets (numéro du niveau, dialogues, musiques, etc).
* Créer les câbles, socles et portes et les placer dans la zone bleue.