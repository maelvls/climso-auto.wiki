# Problèmes avec la caméra

Tout d'abord, il faut s'assurer que l'utilisateur possède les droits pour ouvrir la caméra.

On vérifie que la caméra est bien branchée :

	lsusb
On note le numéro de bus et de device de la caméra.

Si la caméra et bien présente, on crée un fichier `51-mes-regles-climso.rules` :

	su 
	cd /etc/udev/rules.d/
	vim 51-mes-regles-climso.rules
	
Et on écrit dans le fichier la règle suivante :

	ACTION=="add", SUBSYSTEM=="usb", ATTRS{idVendor}==="0x97", ATTRS{idProduct}=="0102", MODE="0666"

Rappel : `:wq` pour sauver et quitter vim. On redémarre et on vérifie que ça a bien marché grâce aux commandes :

	lsusb
	
(chercher le numéro de bus et de device de la caméra)
	
	ls -l /dev/bus/usb/(numDeBus)/(numDuDevice)

Et normalement, les droits seront en rwxrw-rw.
