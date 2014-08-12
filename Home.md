Bienvenue dans les pages wiki du projet climso-auto. Ces pages sont destinées à la compréhension et à la maintenance. Les différentes pages sont listées dans `Pages` sur la droite.

# Les pages de wiki
À droite de cette page d'accueil, vous trouverez différentes sections expliquant le projet.

# Introduction au projet climso-auto

## Schéma du système climso-auto
![Schéma simplifié du système](https://dl.dropboxusercontent.com/u/41771140/Image-climso-auto/arch-materielle.jpg)

La lisaison entre la caméra SBIG et l'ordinateur se fait à travers une rallonge USB par UTP.

## Schéma de fonctionnement de l'algorithme de guidage
![Schéma de fonctionnement de l'algorithme de détection du soleil](https://dl.dropboxusercontent.com/u/41771140/Image-climso-auto/algo-guidage.jpg)

Le schéma ne présente pas l'interface utilisateur ni les intéractions possibles.
Il s'agissait du programme de test lors des premières phases du projet.

## Objectifs du projet
Les observateurs associés, par équipes de deux, viennent opérer la coupole des coronographes pendant une semaine. Dans l'état actuel, un suivi automatique à gain constant permet de suivre le déplacement du soleil. Mais celui-ci ne suffit souvent pas et un repositionnement plus précis doit être effectué avant la prise d'image, toutes les cinq minutes.

Rendre ce _repositionnement précis_ automatique permettra donc de simplifier les procédures des observateurs et garder un centrage constant (rendant ainsi les films post-produits moins chaotiques).

## Performances et limitations du système

* Au niveau des performances, le logiciel échantillonne tous les 1000 à 1200ms et envoie des commandes tous les 5 échantillons. Les commandes sont calculées par simple moyenne.
* La caméra SBIG STF-8300M ne semble pas être adaptée à la capture de plusieurs images par seconde. Cela réduit le taux d'échantillonnage à une image par seconde maximum.

# En savoir plus
[Site du système CLIMSO](http://www.climso.fr/index.php/fr/climso/le-projet) pour comprendre le contexte du projet vis à vis des équipements CLIMSO.