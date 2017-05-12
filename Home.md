Bienvenu sur le wiki zordania!

# Informations utiles pour bien débuter 👍 
Ces pages sont directement issues du forum de Zordania, où les développeurs partageaient leurs connaissances. Evidemment ça date un peu aussi mais rassurez vous le jeu n'a pas bougé des masses depuis 6 ans! (liens à droite)

* [config] paramétrer les différentes races du jeu
* [tuto] Ajax inclu dans zordania
* [tuto] Installer zordania sur windows
* [tuto] le template made in zordania

# Requirements

Pour faire fonctionner le jeu il faut au minimum: wamp ou lamp, aujourd'hui a tourne sous win8.1

versions en cours: apache v2.4.23 - php 5.6.25 - mysql 5.7.14

jquery inclu v1.9

# Contenu
* v2 / contient tout le jeu, voici l'organisation des scripts et images*
* /cache : contient des fichiers de cache. à ignorer
* /conf : tous les fichiers de configuration, par race, commun, les constantes, tout.
* /crons : divers scripts PHP à exécuter en ligne de commande, en particulier pour le passage des tours
* /include : stats.php
* /lib : regroupe toutes les fonctions et classes communes à un module
* /logs : à ignorer pour le code, contient les logs d'exécution (php, sql, cron)
* /modules : 1 rep par module, contient le code PHP spécifique à chaque module. page.php requis, admin.php optionnel
* /scripts : divers scripts shell en lien avec les scripts php dans /crons
* /templates : les templates sont des fichiers txt (extention *.tpl) compilés par des regex. voir le tuto dédié. 1 rep par langue prise en charge, puis dans /module, 1 rep par module
* /tools ! la R&D, pas utilisé en jeu
* /www : la racine du serveur HTTP : contient entre autre les images et les scripts JS / jQuery / ...