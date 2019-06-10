# Plugin Heos (heosCLI)

## Description
Le plugin Heos vous permet le contrôle des appareils comptable avec le protocol Heos.

Ce protocole fonctionne via une connection Telnet sur le port 1255 des appareils compatible.

## Utilisation
Après installation, renseignez dans la configuration du plugin le port telnet pour le protocol Heos ainsi que le port par défaut telnet de votre appareil. En effet certaines commandes ne sont pas inclus dans les commandes Heos et seront donc envoyées via le port telnet classique.

> Par défaut, le port Telnet Heos est normalement 1255.

> Par défaut, le port Telnet classique est 23.

Une fois les deux ports renseignés, le daemon démarre. Rendez-vous dans les équipements.

## Ajout d'un équipement
Lors de l'ajout d'un équipement, plusieurs choses sont nécessaires : 
* IP : adresse IP de l'appareil
* PID : PID de l'appareil
> Le PID s'obtient en exécutant le commande suivante via Telnet : heos://player/get_players
* Le pas de modification du volume (1 par défaut)
* La couleur de l'image par défaut du widget
* La luminosité par défaut de l'afficheur du player

**`NOTE : Dans une prochaine version, la découverte des players se fera de façon automatique`**

## Widget
Le plugin dispose d'un widget personnalisé. 

Celui-ci contient toutes les commandes actuellement fonctionnelles.
