# Récupérer le dépôt git
* Cloner le projet à partir de l'URL : https://github.com/theauriffaut/LogicGate.wiki.git
* (Optionnel) Cloner le wiki localement : https://github.com/TheoFRASSI/LogicGate-2018.wiki.git

# Installer Unity
* Télécharger l'installateur sur le site : https://unity3d.com/fr/get-unity/download
* Il faut soit prendre la dernière version publique, soit la dernière version beta pour avoir les packages nécessaire à l'ECS préinstallés.
* Si vous téléchargez la version publique, il faut installer les packages requis vous-mêmes.
* Optionnel : Télécharger le Unity Hub à la place permet de gérer les versions d'Unity avec une application de bureau.

# Travailler sur le projet
* Ouvrir le projet sur Unity.
* Configurer le Scripting Runtime Version à .Net 4.x Equivalent (Build Settings / Player Settings / Other Settings), Unity devrait redémarrer.
* Aller dans "File/BuildSettings", choisir la plateforme "Android" et cliquer sur "Switch plateform".
* Si ce n'est pas déjà fait, télécharger les SDK Android.

# Installer les packages requis pour ECS
## Ils seront installés de base lorsque que vous importerez le projet.
## Si vous partez d'un nouveau projet sur une version d'Unity publique.
* Créer un nouveau projet avec Unity version 2018.1.0+
* Fermer Unity
* Aller dans le répertoire VotreProjet/Packages et ouvrir le fichier manifest.json avec un éditeur de texte.
* Remplacer le contenu par :
`{
    "dependencies": {
        "com.unity.entities": "0.0.12-preview.5"
    }, 
    "registry": "https://packages.unity.com", 
   "testables": [
        "com.unity.collections", 
        "com.unity.entities", 
        "com.unity.jobs"
    ]
}`
* Enregistrer le fichier.
* Ré-ouvrir le projet avec Unity.
* Configurer le Scripting Runtime Version à .Net 4.x Equivalent (Build Settings / Player Settings / Other Settings)
![Image Player Settings](https://discourse-cdn-sjc1.com/business5/uploads/gamedev/original/3X/f/a/fab4115d79abd7123d9aa2290190e4545b80a4f3.png)
* Unity devrait redémarrer de lui-même.