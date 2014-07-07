# Résolution de problèmes avec la caméra
## Connexion avec l'ordinateur

On vérifie que la caméra est bien branchée :

	lsusb

On gardera de côté le numéro de bus et de device de la caméra.

## Droits sur la caméra

Il faut s'assurer que l'utilisateur possède les droits pour ouvrir la caméra. En utilisant les numéros de bus et de device, on peut connaitre les droits de la caméra :

	ls -l /dev/bus/usb/(numDeBus)/(numDuDevice)
Si c'est du type `--- --- ---` (aucun droit pour l'utilisateur), il faudra ajouter une règle `udev`. 

## Ajout des droits par `udev`

Nous allons créer le fichier `51-mes-regles-climso.rules` :

	su 
	cd /etc/udev/rules.d/
	vim 51-mes-regles-climso.rules
	
Et on écrit dans le fichier la règle suivante :

	ACTION=="add", SUBSYSTEM=="usb", ATTRS{idVendor}==="0x97", ATTRS{idProduct}=="0102", MODE="0666"

Rappel : `:wq` pour sauver et quitter vim. On redémarre et on vérifie que ça a bien marché grâce 

Et normalement, les droits seront en `rwx rw- rw-`.