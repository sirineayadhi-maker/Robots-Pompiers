Projet – Simulation de Robots Pompiers
Présentation générale

Ce projet consiste à développer une application de simulation permettant de modéliser l’intervention de robots pompiers autonomes chargés d’éteindre des incendies.
La simulation permet de créer des robots, de déclencher des feux et d’observer le comportement des robots lors de leurs missions, aussi bien via une interface en ligne de commande que via une interface graphique.

L’objectif principal est de mettre en œuvre une logique de gestion des tâches, une machine à états pour les robots, ainsi qu’un moteur de simulation simple et compréhensible.

Fonctionnalités implémentées
1. Gestion des robots

Création de robots avec un identifiant, un type, un nom et une vitesse

Position initiale à la base

Gestion d’un niveau d’eau

États successifs du robot :

            - À la base

	    - Remplissage du réservoir

	    - Déplacement vers un incendie

	    - Extinction

             - Retour à la base

Machine à états intégrée dans la classe Robot

2. Gestion des incendies

Création de feux avec :

         - un identifiant

	  - une intensité

	  - des coordonnées

Déclenchement et extinction des feux

Suppression automatique du feu une fois éteint

3. Gestion des affectations

Calcul de la distance entre robots et feux

Sélection du robot disponible le plus proche

Affectation automatique d’un feu à un robot libre

Coordination des actions via un gestionnaire (Manager)

4. Simulation

Centralisation des robots et feux

Exécution continue jusqu’à extinction de tous les feux

Gestion du déroulement temporel de la simulation

5. Interfaces utilisateur

Interface console :

Menu interactif

Ajout de robots et de feux

Lancement et arrêt de la simulation

Interface graphique (Tkinter) :

Visualisation des robots et feux

Placement des feux par clic

Animation des déplacements

Contrôle de la vitesse et de la pause


////////////////////////////////////////////////////////////////////////////////////////////////////////

Prérequis

Python 3.x

Système compatible avec Tkinter

Dépendances

Certaines bibliothèques sont incluses par défaut avec Python, d’autres doivent être installées :

pip install pillow

/////////////////////////////////////////////////////////////////////////////////////////////////////
Les modules suivants sont utilisés :

    - tkinter

    - threading

    - time

    - math

    - PIL (Pillow)

/////////////////////////////////////////////////////////////////////////////////////////////////////
Lancement du programme
Mode console

Pour utiliser l’interface texte :

python main.py

Fonctionnalités disponibles :

Ajouter un robot

Ajouter un feu

Démarrer la simulation

Quitter le programme
////////////////////////////////////////////////////////////////////////////////////////////////////////////

Mode graphique

Pour lancer l’interface graphique :

python MainGraphique.py

/////////////////////////////////////////////////////////////////////////////////////////////////////////////

Remarque : Ce dossier contient deux vidéos de démonstration du projet : l’une présente l’exécution en mode console, et l’autre présente l’exécution en mode graphique.

//////////////////////////////////////////////////////////////////////////////////////////////////////////////

/////////////////// État des tests et fonctionnement
                            Fonctionnel

Création et gestion des robots

Création et extinction des feux

Machine à états du robot

Simulation complète jusqu’à extinction des feux

Interface console opérationnelle

Interface graphique fonctionnelle


//////////////////////////// Limites actuelles/////////////

Déplacement simplifié (pas de pathfinding réel)

Carte non exploitée pour le calcul des coûts

Manager partiellement intégré dans l’interface graphique

///////////////////////////// Pistes d’amélioration //////////////

Implémentation d’un algorithme de plus court chemin (Dijkstra)

Différenciation avancée des types de robots

Exploitation réelle de la carte et des terrains

Statistiques de simulation (temps, efficacité, consommation)

Meilleure synchronisation logique entre GUI et moteur de simulation



///////////////////////////////////////////////////////////////////////////////

Travail réalisé par AYADHI SIRINE et CHNITI hadil
