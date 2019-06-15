# Description
Le plugin Heos vous permet le contrôle des appareils comptable avec le protocol Heos.

Ce protocole fonctionne via une connexion Telnet sur le port 1255 des appareils compatible.

# Utilisation
Après installation, renseignez dans la configuration du plugin le port telnet pour le protocol Heos ainsi que le port par défaut telnet de votre appareil. En effet certaines commandes ne sont pas inclues dans les commandes Heos et seront donc envoyées via le port telnet classique.

> Par défaut, le port Telnet Heos est normalement 1255.

> Par défaut, le port Telnet classique est 23.

Une fois les deux ports renseignés, le daemon démarre. Rendez-vous dans les équipements.

# Ajout d'un équipement
Lors de l'ajout d'un équipement, plusieurs choses sont nécessaires : 
![](https://github.com/Sh0n/docs/blob/master/heosCLI/plugin_screenshot11.png)
* Adresse IP : adresse IP de l'appareil
* PID : PID de l'appareil
> Voir ci-dessous pour la récupération du PID (manuelle ou automatique)
* Le pas de modification du volume
> Valeur par défaut : 1
* La couleur de l'image par défaut du widget
> Valeurs possibles : Blanche (valeur par défaut) ou Noire
* La luminosité par défaut de l'afficheur du player
> Valeurs possibles : 25% (valeur par défaut), 50%, 75%, 100%
* Identifiant HEOS
> Les identifiant Heos permettent au plugin d'accéder à certaines fonctions nécessitant l'enregistrement de son compte comme par exemple l'accès aux favoris Heos. Pour créer un identifiant Heos, consulter la notice de votre appareil.

### Récupération du PID
Le plugin propose la récupération automatique du PID en un clic :
* Renseigner l'adresse IP du player cible
* Cliquer sur le bouton **Récupérer le PID**

![](https://github.com/Sh0n/docs/blob/master/heosCLI/plugin_screenshot3.png)

Si tout est ok, le champ PID se remplira automatiquement avec la valeur renvoyée par le player à l'adresse IP indiquée.

Le PID peut également être récupéré manuellement via telnet à l'aide de la commande **heos://player/get_players**.

# Widget
Le plugin dispose d'un widget personnalisé. 

Celui-ci contient toutes les commandes actuellement fonctionnelles.
![Screenshot](https://github.com/Sh0n/docs/blob/master/heosCLI/plugin_screenshot10.png)

Le widget mobile est en cours.

# Bug report ou demande d'évolution ?
Pout tous problèmes rencontrés avec le plugin ou pour toute demande de modification/d'ajout de commande ou autre, vous pouvez écrire via le post dédié sur le forum Jeedom : [[Plugin Tiers][Sujet Principal] HEOS (Marantz/Denon)](https://www.jeedom.com/forum/viewtopic.php?f=142&t=45585).

Je m'efforcerais de répondre dans les meilleurs délais à vos requêtes :)