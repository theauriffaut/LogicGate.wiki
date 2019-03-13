# L'objectif et le compteur de portes
* L'objectif est représenté par le voyant rouge en haut de la zone bleue. Il s'active lorsque le courant arrive jusqu'à lui. Lorsqu'il est activé, le niveau est terminé et l'animation de fin est déclenchée (fusée qui décolle, ...).

![objectif_on](https://user-images.githubusercontent.com/36412504/49873307-d7a09e80-fe1b-11e8-8f36-2715c23bea71.png)

* Dans certains niveaux, l'objectif peut être bloqué en amont par un compteur de portes qui oblige le joueur à placer ET activer le nombre de portes indiqué par le compteur (Tout les socles doivent être remplis et activé, mais il peut rester des portes dans le menu déroulant).

![frame_10_delay-1s](https://user-images.githubusercontent.com/36412504/49873236-af18a480-fe1b-11e8-92fc-6efe9c4f3c2f.gif)

# Le Chronomètre
* Chaque niveau est à temps limité, le compte à rebours en haut de l'écran affiche le temps restant avant que le niveau soit perdu. Si le niveau est perdu, le joueur peut retourner au menu ou choisir de recommencer le niveau.

![chrono](https://user-images.githubusercontent.com/36412504/49879333-0887d000-fe2a-11e8-8aa4-cbd948b56c48.png)

# Menu déroulant
* En touchant la boîte à outils en bas de l'écran, le menu déroulant s'ouvre et affiche la liste des portes disponibles pour compléter le niveau.

![boiteoutilclose](https://user-images.githubusercontent.com/36412504/49873352-ee46f580-fe1b-11e8-94d8-c883435f52d2.png)


# Les portes logiques

![porteand_down](https://user-images.githubusercontent.com/36412504/49873136-6c56cc80-fe1b-11e8-99fa-7469b024e6ac.png)
![porteor_up](https://user-images.githubusercontent.com/36412504/49873370-fb63e480-fe1b-11e8-8d4a-868aca715020.png)

* Porte AND : Nécessite deux courants en entrée pour s'activer.
* Porte OR : Nécessite un ou deux courants en entrée pour s'activer.
* Les portes peuvent être bloquées, c'est à dire qu'elles ne peuvent pas être déplacées ou swap par le joueur.

![porteand_blocked_on](https://user-images.githubusercontent.com/36412504/49877012-cc9e3c00-fe24-11e8-88e9-7102b2872da7.png)

# Les câbles
* Les câbles ne disposent d'aucune interaction pour l'utilisateur, ils s'activent ou se désactivent en fonction de l'état qui leur est transmis.

![cabledroitvertical_on](https://user-images.githubusercontent.com/36412504/49876481-c9ef1700-fe23-11e8-839c-7cab779221b3.png)
![cabledroitvertical_off](https://user-images.githubusercontent.com/36412504/49876483-cbb8da80-fe23-11e8-9aa3-5942a5f0354e.png)

# Les interrupteurs

![interrupteur_off](https://user-images.githubusercontent.com/36412504/49873395-09b20080-fe1c-11e8-8a0e-446dd72a2b8b.png)
![interrupteur_on](https://user-images.githubusercontent.com/36412504/49873400-0b7bc400-fe1c-11e8-91e3-888137d4e452.png)

* Les interrupteurs peuvent être bloqués sur un état activé ou désactivé. Le courant ne peut donc pas être changé.
* S'ils ne sont pas bloqués, le joueur peut les toucher pour activer ou désactiver le courant.

# Les socles NOT

![soclenoton](https://user-images.githubusercontent.com/36412504/49873407-0e76b480-fe1c-11e8-8fe0-6d4bf8fc7978.png)

* Les socles NOT inverse la sortie de la porte posée dessus. Si la porte est censée être activé, le courant ne passe pas, et inversement.
* Les socles NOT peuvent être bloqués sur l'état activé ou être munis d'un interrupteur pour désactiver cette fonctionnalité et avoir le comportement d'un socle normal.

# La radio

![frame_00_delay-0 25s](https://user-images.githubusercontent.com/36412504/49873564-762cff80-fe1c-11e8-9a9d-5ffa4f8eee2f.gif)

* Toucher la radio dans un niveau permet de changer la musique actuelle par une nouvelle choisit aléatoirement dans la liste.
