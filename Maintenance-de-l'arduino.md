![Photo du dessus de l'arduino Uno R3](https://dl.dropboxusercontent.com/u/41771140/Image-climso-auto/arduino.jpg)
# L'arduino a t-il un problème ?

L'arduino est bien branché, LED _ON_ est allumée sur le dessus du micro-contrôleur, mais impossible de le faire fonctionner :

## Vérifier que la connexion USB est opérationnelle

On lancera la commande sous Linux :

	lsusb

Et, si cela fonctionne, l'un des périphériques doit correspondre à l'arduino.

## Chercher le nom du fichier système lié à l'arduino

Si l'arduino est bien reconnu en tant que périphérique USB, la commande suivante permettra de révéler le fichier système correspondant au canal série avec le micro-contrôleur :

	ls /dev/tty*

permettra d'afficher les fichiers systèmes qui peuvent correspondre à celui de l'arduino. Ainsi, les noms peuvent être

* `ttyACM0` (sous Linux)
* `ttyUSBO` (sous Linux)
* `tty.usbmodemfa131`, `tty.usbmodemfd111` (sous MacOS)

Souvent, les noms changent lorsqu'on connecte et reconnecte l'appareil. Le nom `ttyACM0` passera à `ttyACM1`... Mais cela est géré par le logiciel.

## Vérifier qu'on a les droits sur ce fichier

À partir de maintenant, appelons le fichier système trouvé `ttyACM0`. Ce fichier appartient au groupe `dialout`, et il faut appartenir à ce groupe pour pouvoir lire et écrire sur ce fichier.

L'ordinateur d'origine a été configuré à cet effet, mais  un nouvel utilisateur sur la machine ou encore une nouvelle machine devra être reconfigurée.

On vérifiera d'abord à quels groupes l'utilisateur est associé :

	groups

Si `dialout` en fait partie, l'utilisateur a les droits sur le fichier système d'arduino.

Sinon, il faut le rajouter (`nom-utilisateur` peut se trouver avec la commande `echo $USER`) :
	
	su
	useradd -G dialout nom-utilisateur

Redémarrez et vérifiez l'appartenance de l'utilisateur au groupe `dialout`.

## Communiquer avec l'arduino pour le debugger

Si l'accès en lecture et en écriture au fichier système lié à l'arduino est possible, nous allons nous y connecter grâce à la commande  `screen` :

	screen /dev/ttyACM0 9600

Dès que `screen` s'ouvre, la LED _L_ de l'arduino clignotera 2 fois puis 1 fois.

Toutes les touches tapées sont envoyées directement. On ne voit donc pas les touches tapées. Pour envoyer une commande du genre 

	allumer le pin 13 pendant 1 seconde

tappez rapidement 

	13,1000 (entrée)

Normalement, un message devrait apparaître, du genre 

	Cmd ok
ou si la commande est incorrecte :
	
	Duree incorrecte: 0


Pour quitter `screen`, il faut tapper `ctrl+a` puis `k` puis valider avec `y`. 

Un autre moyen de tester l'arduino est de télécharger l'utilitaire fourni par www.arduino.cc : l'[Arduino IDE](http://arduino.cc/en/Main/Software). On l'ouvre, puis `outils > port série` et on choisit le bon fichier système, puis `outils > moniteur série`. À partir de là on peut envoyer la même commande.

Si l'un des messages pré-cités n'apparait pas, alors l'arduino a un problème. Il faut donc soit réinitialiser sa mémoire EEPROM contenant le programme (opération possible à travers l'interface utilisateur du guidage automatique), soit changer d'arduino.


# Réinitialiser le micro-programme de l'arduino

L'opération nécessite [Arduino IDE](http://arduino.cc/en/Main/Software) et le fichier [`arduino.ino`](http://gist.github.com/maelvalais/b2b2e67395e6c45ad814)

Le fichier `arduino.ino` devrait s'ouvrir avec l'Arduino IDE. Appuyez ensuite sur le bouton _Téléverser_. Réessayez ensuite les étapes précédentes.

Si, après cette étape, l'arduino ne semble toujours pas avoir un comportement compréhensible, il faudra essayer sur un autre ordinateur puis éventuellement changer l'arduino. Le modèle que nous avions acheté était l'_Arduino Uno R3_.

# Comportements de l'arduino
## Note sur la LED 13 "L"

À chaque fois que le fichier `/dev/ttyUSB0` (par exemple) est initialisé du point de vue de ses paramètres terminal (9600 bauds, parité, bits de stop...), l'Arduino relance le programme chargé. La même chose se passe lorsque le bouton `RESET` (près du connecteur USB type B) est appuyé.

Et à chaque fois que le programme est chargé, la LED "L" (qui correspond aussi au pin 13) clignote 2 fois rapidement puis une fois brièvement.

Ce comportement est normal et témoigne du chargement du micro-code interne.

