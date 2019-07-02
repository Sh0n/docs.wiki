# Description

Le plugin Telnet vous permet d'envoyer à tout type d'appareil compatible une requête Telnet. 

# Utilisation

Après installation, vous pouvez créer vos équipements (pas de configuration spécifique pour le plugin, pas de dépendance ni de démon).

Lors de la création d'un équipement, deux champs sont nécessaires et obligatoires : 

* Adresse IP : adresse IP de l'appareil cible
* Port : port de communication utilisé pour le telnet
> Par défaut, le port Telnet classique est 23.

Trois autres champs sont également disponibles mais optionnels :
* Login
* Mot de passe
* Délai (en millisecondes)
> Le délai correspond au temps à attendre entre l'envoi du login et l'envoi du mot de passe, et/ou entre l'envoi du mot de passe et l'envoi de la commande. Il est exprimé en millisecondes et doit être un entier positif. Si un mot de passe et/ou un login sont renseignés, le champ délai est obligatoire. 

# Ajout d'une nouvelle commande

Une fois l'équipement créé, vous pouvez ajouter des commandes.

Deux champs sont obligatoires : 
* Nom : libellé que vous souhaitez donner à la commande (icône facultatif)
* Commande : commande telnet à envoyer à l'appareil

# Bug report ou demande d'évolution ?
Pout tous problèmes rencontrés avec le plugin ou pour toute demande de modification/d'ajout de commande ou autre, vous pouvez écrire via le post dédié sur le forum Jeedom : [[Plugin Tiers][Sujet Principal] Telnet](https://www.jeedom.com/forum/viewtopic.php?f=135&t=45796).

Je m'efforcerais de répondre dans les meilleurs délais à vos requêtes :)