# Projet Java

## Contexte du projet 

Création d’un jeu multijoueur inspiré du jeu de carte  Memory connu sous le nom de « jeu des paires ». 

## Problématique 

Le client aimerait avoir une application pour jouer à Memory avec un ami. 

## Contraintes techniques 

 * Le jeu doit être écrit avec le langage JAVA et implémenté selon le pattern MVC.  
 * L’application doit permettre l’interaction entre les joueurs. 
 *  L’application doit s’exécuter sur une interface graphique

## Description des besoins fonctionnels

Le jeu doit comporter maximum 2 joueurs et 16 cartes. 
Au début de la partie, les cartes sont mélangées et disposées en rangées, face cachée sur un plateau. 
Chacun joue à son tour . Le joueur 1 commence par retourner les deux cartes. 
Si les cartes ne sont pas identiques (ce n'est pas une paire), il les retourne et c'est ensuite au tour du joueur 2 de retourner les 2 nouvelles cartes. Cependant, si les 2 cartes sont identiques, c'est une paire ! Le joueur garde les cartes et a le droit de rejouer.
Quand les joueurs ont trouvé toutes les paires du jeu, la partie est terminée. 
Le joueur qui a le plus de cartes a gagné ! 

## Users Stories

 * En tant qu’utilisateur, je souhaiterai jouer un jeu de Memory avec au moins 2 joueurs afin d’avoir de l’interaction.
 * En tant qu’utilisateur, je souhaiterai lancer la partie afin commencer à joueur.
 * En tant qu’utilisateur, je veux que les cartes soient mélangées à chaque début de partie afin de faire des parties différentes à chaque fois.
 * En tant qu’utilisateur, je veux que le joueur qui a trouvé la paire continue de jouer afin de trouver d’autres paires.
 * En tant qu’utilisateur, j’aimerai que le joueur qui n’a pas trouvé la paire, passe la main afin que le joueur suivant puisse jouer.
 * En tant qu’utilisateur, je veux voir le score de chaque joueur à la fin de partie afin de voir le vainqueur.

**** 