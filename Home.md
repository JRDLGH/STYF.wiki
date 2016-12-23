# Welcome to the STYF wiki!

**EPHEC PROJET JAVA**

## Constitution du groupe:
 Notre groupe pour ce projet est composé de deux membres( Jordan Lagache & Cédric Lambin).

## Choix du sujet:
 Une application de communication/de messagerie permettant à des utilisateurs de communiquer entre eux via le réseau.

## Nom du projet : 
 STYF (speak to your friend).

## Objectif : 
 Créer une application capable de transiter des messages entre différents utilisateurs via internet.

## Cahier des charges :+1: 
-	Quoi ? Une application de communication par réseau 
-	But ? Communication entre utilisateurs via le réseau, la communication serait plutôt basique, donc principalement du texte, avec peut-être quelques bonus ( smileys, images, fichiers, …).
-	Avec quels outils allons-nous le fabriquer ? Avec Eclipse et sûrement avec des outils de gestions de base de données pour le stockage des membres, etc … 
-	Fonctions
-	Prises en charges des membres, communication entre différents membres.

## Outils utilisés

### Eclispe
A été utilisé pour coder l'intégralité du code
### Postgresql et pgAdmin III
A été utilisé pour la gestion de la base de donnée
Nécéssite le driver postgresql pour l'utiliser.

## Manuel de fonctionnement
### Le serveur
Acces: https://github.com/JRDLGH/STYF/tree/master/STYFServerFinal/STYFServer/src
Le serveur à une fonction primordiale dans cette application. C'est lui qui s'occupera d'accepter les clients, de les identifiers, des les gérer et de gérer les conversations dans lesquelles ils se trouvent.

Voici différentes fonctions qu'assure le serveur:
-Accepte et identifie le client.
-Gestions des conversations(creation,ajout,supprimer,distribuer).
-Gestions des clients (ex: déconnecter le client, envoyer un message à un client précis).
-Distribution des messages entre conversations et isolement total entre les conversations.
-Stoper le serveur et déconnecter tous les clients.
####Console
L'interface console est la version la plus complète et permet de choisir le port sur lequel vous voulez démarrer le serveur.

Il est possible d'effectuer des commandes, tapez help pour voir la liste de commande et leur utilisation.
####Graphique
L'interface graphique est moins complète mais permet toutefois de fournir à l'administrateur une interface graphique
simple et éfficace!

Pour lancer le serveur appuyé sur start, celui-ci se lancera par défaut sur le port prédéfini: 1500.

Une fois le serveur lancer vous pouvez executer des commandes dans le petite zone de texte à gauche du bouton send.
Tapez help pour avoir accès à la liste de commande disponible et leurs fonctions.

###Le client
acces:https://github.com/JRDLGH/STYF/tree/master/STYFClientFinal/src/client
Le client est identifié via un pseudo(username) et un mot de passe(password), ces informations lui sont demandés au démarrage. Si le client n'est pas inscrit, il peut choisir de s'inscrire en tant que membre, sinon il peut se connecter, choisir sa conversation et discuter avec ses amis.

####Console
Le mode console demande à l'utilisateur de rentrer ses informations afin de se connecter ou s'inscrire. Une fois le client 
identifié/logé celui-ci doit entrer la conversation dont il veut faire partie, l'ip du serveur (qu'il doit connaitre) ainsi que le port sur lequel le serveur écoute.

Une fois ses informations correctement rentré, l'utilisateur peut discuter avec ses amis et quand celui-ci désire s'en aller il lui suffira de taper "stop" comme message. 

####Graphique
Le mode graphique est plus léger et donc plus simple, rentrer vos informations afin de vous connecter/inscrire. Une fois logé, entrez les informations serveur(port,ip) et connectez vous en appuyant sur le bouton start en bas a gauche.

Une fois le bouton start cliqué, vous serez connecté à la discussion sélectionner. Pour quitter la conversation cliquer sur le bouton stop en bas à droite.

# Diagramme UML
## Client
http://hpics.li/d5160eb
## Serveur
http://hpics.li/fe67796