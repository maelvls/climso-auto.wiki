# Eclipse, Xcode, Git et outils pour le projet

### Ouvrir ce projet _autotools_ (Makefile.am, configure.ac...) avec QtCreator
Il faut aller dans Aide > Plugins > et cocher AutotoolsProjectManager.

Ensuite on peut ouvrir le projet avec QtCreator en faisant Ouvrir fichier ou projet > on choisit le premier Makefile.am du projet et c'est bon.
Par contre seuls les fichiers donnés dans le Makefile.am seront affichés dans QtCreator, ce qui est une bonne chose pour ne pas se perdre !
Concernant le fichier .ui, je ne sais pas comment faire en sorte qu'il soit affiché dans QtCreator autrement qu'en l'ajoutant dans les `_SOURCES` de `Makefile.am`.

### Ouvrir le projet _autotools_ avec Xcode

Xcode n'a pas de fonctionnalité gérant directement le système _autotools_. En revanche, grâce à un système de cibles (targets), il est possible de développer sous Xcode.

On peut par exemple utiliser le binaire par défaut comme cible des sources, mais des problèmes de framework et librairies manquantes risquent d'empêcher d'utiliser pleinement l'IDE. 

### Ouvrir le projet _autotools_ avec Eclipse CDT
Eclipse est un IDE très élaboré sur lequel j'ai choisi de m'appuyer pour la plupart du développement de ce logiciel. De plus, un plugin _autotools_ existe. 

__Installer le plugin C/C++ Autotools support :__
Menu Help > Install new software > work with : -- All available sites-- > filtrer par "autotools" puis installez le.

__Importer le projet :__ Import > Existing code as Makefile project > GNU Autotools toolchain.

### Utiliser Git avec Eclipse CDT
Pour éviter de devoir taper un mot de passe, il faut d'abord avoir son propre certificat et l'avoir ajouté dans les préférences de son compte sur Github.
Il y a une différence lorsqu'on accède en https et en ssh.
En ssh, il suffit (si on a bien suivi https://help.github.com/articles/generating-ssh-keys) de changer l'url remote : https://help.github.com/articles/changing-a-remote-s-url

### Passer en mode debug
./configure CPPFLAGS="-DDEBUG=1"
