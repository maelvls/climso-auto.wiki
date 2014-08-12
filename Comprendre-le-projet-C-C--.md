Pour maintenir le projet, il est nécessaire de comprendre la structure du projet que j'ai choisi.

![Schéma de structure du projet](https://dl.dropboxusercontent.com/u/41771140/Image-climso-auto/structure-fichiers.png)

### Lire les fichiers très commentés
Ces fichiers sont très commentés, les lire permettra sans doute de comprendre la structure choisie :

* `Makefile.am` contenant les fichiers à compiler
* `configure.ac` permettant de comprendre le fonctionnement de `./configure`

### Les fichiers source contenus (dans src/)
 
* Les fichiers pour le traitement des images :
 * `src/convol.c` (écrit par Laurent Koechlin, pour la corrélation)
 * `src/fcts_LK3.c` (écrit par LK, utilisé par convol.c)
 * `src/interpol.c` (écrit par LK, pour l'interpolation)
 * `src/diametre_soleil.c` (écrit par moi, permet de calculer le diamètre apparent du soleil en radians)
 * `src/image.cpp` (écrit par moi, utilisant les fichiers précédents)
 * `src/exceptions.cpp` (écrit par moi, gère les exceptions de la classe Image – amené à disparaitre car je pense que c'est inutile)


* Les fichiers pour l'Arduino :
 * `src/arduino.cpp` (écrit par moi, pour envoyer des commandes à l'arduino)


* Les fichiers pour la caméra SBIG :
 * `src/csbigcam.cpp` (fourni par le fabriquant)
 * `src/csbigimg.cpp` (fourni par le constructeur)

 
* Les fichiers gérant à proprement-dit l'interface
 * `src/main_qt_gui.cpp` (écrit par moi, permet de lancer l'application)
 * `src/fenetreprincipale.cpp` (écrit par moi, gère l'affichage des éléments et lance les deux autres processus légers (threads)
 * `src/widgetimage.cpp` (écrit par moi, gère l'affichage de l'image du soleil dans l'application)
 * 	`src/fenetreprincipale.ui` (est géré par QtDesigner et permet de dessiner la fenêtre de l'application – est transformé en `fenetreprincipale_ui.h` par _uic_. **Pour modifier l'interface, il faut ouvrir fenetreprincipale.ui avec QtDesigner ou QtCreator**)

* Les fichiers contrôlant l'interface (avec l'algorithme de guidage, la corrélation...)
 * `src/capture.cpp` (écrit par moi, est placé dans un thread différent, gère la capture de l'image SBIG, la corrélation et le diamètre du soleil. Envoie les résultats à guidage.cpp)
 * `src/guidage.cpp` (écrit par moi, gère la position de consigne, les envois des commandes à l'Arduino et l'affichage de l'image et des indicateurs gris/jaune/vert/rouge permettant de repérer le soleil)

* Les fichiers "à côté" :
 * les fichiers `*.moc.cpp` sont générés par _moc_ et permettent, pour toutes les classes implémentant un Q_OBJECT, de produire du méta-code.

