# Welcome to the batailleNavale wiki!

## Présentation du projet
Dans le cadre du cours de Développement informatique II (Python), il nous est demandé
de réaliser une application utilitaire ou bien un jeu qui se présente a la fois sous forme
d’interface utilisateur en console et interface utilisateur graphique.
Nous avons opté pour la réalisation d’un jeu très connu, la bataille navale. Notre jeu se base
sur les mêmes règles du jeu d’origine.
L’interface du jeu se présente également comme la bataille navale basique, c’est-à-dire
une grille qui, dans notre jeu, varie selon le niveau de difficulté choisi par le joueur (facile,
normal, difficile).
## Objectif
L’objectif a travers ce projet est de réaliser le jeu de la bataille navale afin de montrer
nos compétences en matière de programmation Python. Mais également de divertir les potentiels joueurs.

## Intervenants
Ikram Jaujate Ouldkhala et Julie Fino (2TL2 - EPHEC)

## Cible/utilisateur
Toute personne souhaitant jouer à la bataille navale.

## Besoins fonctionnels
* Une interface console sur laquelle l’utilisateur peut jouer (qui peut être adaptable à une interface graphique).
* La taille de la grille de jeu qui varie selon le niveau de difficulté choisi par le joueur.
* Le joueur ne peut placer un bateau en dehors des limites de la grille, sinon un message d’erreur s’affichera.
* Les bateaux ne peuvent être superpositionnés sinon un message d’erreur apparaitra.
* Le programme doit permettre au joueur de rejouer à la fin de la partie s'il le souhaite.
* L’utilisateur aura sa grille affichée avec ses bateaux placés ainsi que la grille de son adversaire (bateaux cachés) afin d’attaquer les bateaux.
* Les attaques de l’ordinateur seront visibles sur la grille du joueur.
* Un nombre de tours est définit au préalable afin de ne pas éterniser la partie, ce dernier dépendra du niveau choisi par l'utilisateur.
* Dès que le joueur touche un navire, il gagne un point, de même pour l'ordinateur. Le gagnant sera celui qui possède le plus de points (les égalités sont possible).
* Si un tir est raté, un message sera affiché en console, de même lorsque le joueur tire à un endroit où il a déjà tiré.

### Définition des 3 niveaux de difficulté et des bateaux pour chaque niveaux : 
* Facile (6x6) : The Dying Gull (1x2), HMS Intercepteur (1x3)
* Normal (8x8) : The Dying Gull (1x2), HMS Intercepteur (1x3), Silent Mary(1x3)
* Difficile (11x11) : The Dying Gull (1x2), HMS Intercepteur (1x3), Silent Mary(1x3), Queen Anne’s Revenge(1x4), Black Pearl (1x5)

## Contraintes techniques
* Le programme doit être écrit en Python.
* Le code doit être particulièrement conçu avec soin et une documentation adéquate.
* Le jeu doit pouvoir être joué via une interface graphique et une interface en console.

### Déroulement d’une partie :
1. Le joueur rentre son prénom afin de l’identifier.
2. Il choisit le niveau de difficulté du jeu (facile, normal, difficile)
3. Selon le niveau choisi, le joueur place le nombre de bateau qu’il a sur la grille (sans qu’ils se touchent) qu’il a a sa disposition en respectant les limites de la grille.
4. La grille de l’adversaire (l’ordinateur) est générée aléatoirement.
5. Une fois les bateaux placés, la partie peut commencer, le joueur choisit les coordonnées de la grille là où il souhaite attaquer.
6. S’il touche un bateau adversaire, il gagne un point.
7. C'est ensuite au tour de l'ordinateur.
8. La partie se termine quand les quand les tours définit par le programmeur sont écoulés. Un message est affiché indiquant qui a gagné la partie.
9. Il sera ensuite demandé au joueur s’il souhaite rejouer ou non. Selon sa réponse, une partie est relancée ou non.

![Voici l'UML du Projet](https://github.com/ikramjaujate/batailleNavale/blob/main/images/UML.jpg)

## Conclusion sur la méthode de travail
Pour réaliser ce projet, nous avons utilisé différents outils de communication (Teams, Discord, ...). Nous réalisions plusieurs réunions par semaine (au départ de façon aléatoire) via ces outils pendant lesquels nous travaillons ensemble sur l'avancement du projet. Le contexte de la pandémie nous a un peu restreint car les réunions se faisaient seulement virtuellement il était donc parfois compliqué de partager nos idées. Malgré ceci, nous avons appris à s'organiser (planification des réunions) et à travailler à distance ce qui nous a permis de programmer de manière plus assidue.
Si nous devrions refaire un projet dans ce contexte-ci, nous préparerions mieux nos réunions (horaires définis sur la semaine).