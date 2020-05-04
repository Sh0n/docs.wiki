# Description

Le plugin Telnet vous permet d'envoyer à tout type d'appareil compatible une requête Telnet. 

# Utilisation

Après installation, vous pouvez créer vos équipements (pas de configuration spécifique pour le plugin, pas de dépendance ni de démon).

Lors de la création d'un équipement, deux champs sont nécessaires et obligatoires : 

* Adresse IP : adresse IP de l'appareil cible
* Port : port de communication utilisé pour le telnet
> Par défaut, le port Telnet classique est 23.

Trois autres champs sont disponibles, mais facultatifs à savoir :

* Login : identifiant si votre appareil dispose d'une authentification après connexion
* Mot de passe : mot de passe pour l'identifiant saisi dans le champ Login
* Mot à attendre après connexion : mot à attendre en retour de votre appareil après connexion avant de lancer une commande. Utile pour les appareils qui nécessite ou on ne peut lancer la commande directement après la connexion
# Ajout d'une nouvelle commande

Une fois l'équipement créé, vous pouvez ajouter des commandes.

Trois champs sont à paramétrer : 
* Nom : libellé que vous souhaitez donner à la commande (icône facultatif)
* Type : commande de type Action ou Info
* Commande : commande telnet à envoyer à l'appareil
> Toutes les commandes de type Info seront automatiquement mises à jour toutes les minutes grâce au cron du plugin (désactivante).
Elles peuvent également être mises à jour manuellement grâce à la commande Rafraichir présente par défaut dès la création de l'équipement.

# Bug report ou demande d'évolution ?
Pour tous problèmes rencontrés avec le plugin ou pour toute demande de modification/d'ajout de commande ou autre, vous pouvez écrire via le post dédié sur le forum Jeedom : [[Plugin Tiers][Sujet Principal] Telnet](https://community.jeedom.com/t/plugin-tiers-sujet-principal-plugin-telnet/12835).

Je m'efforcerais de répondre dans les meilleurs délais à vos requêtes :)