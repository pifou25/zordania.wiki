Vous voulez contribuer à améliorer le code de Zordania, mais vous êtes perdu car vous êtes un utilisateur de Mac ? Pas de panique, ce tuto est fait pour vous. Il est optimisé pour les petits néophytes pas familiarisés avec la configuration de leur Mac.

Pour cela vous pouvez très bien faire un bootcamp ou une machine virtuelle dirigeant sur Windows et suivre le tuto sur comment faire tourner Zordania sous Windows, mais si vous ne pouvez en installer un pour X raisons alors il vous faudra installer [MAMP](https://www.mamp.info/en/).

MAMP est un peu comme WAMPserver, un utilitaire de gestion de base de données et de serveur local.

Sur leur site, ils vous proposent une version basique gratuite et une version Pro. La version gratuite suffira très amplement pour ce que nous allons en faire.

Il vous faudra également vous procurer un éditeur de Code pour Mac, parmi deux exemples gratuits et fonctionnels, je peux citer [XCode](https://itunes.apple.com/fr/app/xcode/id497799835?mt=12) ou [Editra](http://editra.org/download).

Enfin, procurez vous le zip contenant toutes les ressources du jeu [ici](https://github.com/pifou25/zordania.git)

Une fois tout ceci installé, nous pouvons enfin commencer à démarrer tout cela.

**Étape 1 : Installation et configuration de MAMP**

Installez MAMP et ouvrez-le depuis le Finder ou dans le Launchpad (touche F4)

L'interface est relativement simple est est la suivante (Pour la version 4.3 en tout cas)

![](https://puu.sh/zdXgI/892bd5de36.png)

Il y a trois options qui s'offrent à vous.

-Préférences
-Open Webstart Page
-Démarrer/Arrêter les serveurs Apache/MySQL.

Vous pouvez déjà faire un test : cliquer sur Démarrer les serveurs et attentez que les deux cases soient cochées. Ensuite cliquez sur Open Webstart Page, le navigateur s'ouvrira avec une page précise, sur laquelle plusieurs informations sont disponibles, dont une particulièrement importante.

![](https://puu.sh/zdXv8/d1424c2b29.png)

Allez donc immédiatement dans MAMP et cliquer sur l'engrenage préférence, puis allez sur l'onglet numéro 2 pour "Ports" et cliquez sur le deuxième bouton "Set Web & MySQL Ports to 80 and 3306". En effet, si vous ne le faites pas, jamais votre futur virtual host ne pourra être reconnu.

![](https://puu.sh/zdXh5/6f244bd434.png)

**Étape 2 : Établissement du virtual host**

Cette étape est également cruciale, il va vous falloir définir un nom de serveur qui sera reconnu dans votre navigateur.

Pour commencer, il va falloir modifier la configuration Apache de MAMP, pour cela allez dans le Finder, Applications, et vous y trouverez un dossier nommé MAMP, ouvrez-le et aller dans le répertoire conf puis dans apache. Ouvrez ensuite le fichier httpd.conf avec le logiciel éditeur de code de votre choix et tout à la fin, ajouter la lignes suivante qui permettra au Apache d'identifier votre futur fichier Virtual host.

    Include /Applications/MAMP/conf/apache/virtualhost.conf

Sauvegardez.

Avec le même logiciel, créez un nouveau fichier et entrez-y les paramètres suivants.

    <VirtualHost *:80>  
    ServerName      zordlocal  
    DocumentRoot    "/Applications/MAMP/htdocs/zordania-dev/v2/www"  
    <Directory />  
          Options Indexes FollowSymLinks  
          AllowOverride All  
    </Directory>  
    </VirtualHost>

Server name : c'est lenom du server, j'ai choisi zordlocal mais libre à vous de le définir comme vous voulez.
DocumentRoot : c'est le dossier qui sera lu en amont, il s'agit du dossier de code **que vous avez téléchargé, dézippé, et placé dans le dossier htdocs de MAMP. Je l'ai appelé zordania-dev, mais encore une fois, appelez-le comme vous voulez la suite est V2 puis www (qui correspond au ressources web et divers paramètres du jeu)**

(Pour plus de facilités pour la suite de ce tuto, on considérera que vous avez gardé les mêmes noms que moi.)

Sauvegardez ensuite sous le nom virtualhost.conf et intégrez-le dans Applications/MAMP/conf/apache

Maintenant, il s'agit de faire reconnaître le virtualhost par votre machine, pour ce faire ouvrez le terminal dans le Launchpad, puis entrez la ligne de commande suivante : 

    sudo nano /etc/hosts

Si vous avez défini un mot de passe d'ouverture de session, il vous le demandera, entrez-le puis Enter.

![](https://puu.sh/zdYUP/11506dcd1d.png)

C'est cette fenêtre là que vous devriez obtenir. Avec les flèches faites en sorte de recopier la ligne suivante après la dernière (fe80 machin...)

    127.0.0.1       zordlocal

Ensuite sauvegardez ce paramètre en tapant ctrl+X puis Y puis Enter.
**(Notez qu'il s'agit bien de la touche ctrl du Mac et NON PAS la touche cmd⌘)**

Maintenant, nous allons pouvoir faire un petit test pour voir si tout s'est bien passé.

Commencez par aller sur MAMP puis éteindre et relancer vos serveurs.

Ensuite retournez sur le terminal et tapez:

    ping zordlocal

Si vous voyez des lignes s'afficher d'elles-même, tout est bon, vous pouvez fermer le terminal.

**Étape 3 : Paramétrage des ressources et import de la base de données.**

Lorsque vous êtes sur la page navigateur de MAMP, il existe une barre an haut de la page.

![](https://puu.sh/ze20o/870f291730.png)

Lorsque vous cliquez sur "Mon Site Web" vous devriez voir apparaître votre fichier racine dans un index, mais si vous cliquez dessus, plusieurs messages d'erreurs s'affichent, évoquant notamment un problème d'autologin.

À partir de ce moment là, il y a plusieurs choses à faire.

1. Allez dans votre fichier racine, puis dans le répertoire V2, créez un dossier vierge appelé "logs". Il sera reconnu par le MySQL afin de placer l'historique des connections nécessaire pour aller sur le site.

2. À présent, rendez-vous dans le répertoire v2/conf/secret_parameters.php.default

Renommez ce fichier en retirant l'extension .default et ouvrez le avec votre éditeur de code.

    <?php
    /* === Configuration BDD === */
    define('MYSQL_BASE', 'zordev');
    define('MYSQL_HOST', 'localhost');
    define('MYSQL_USER', 'root');
    define('MYSQL_PASS', 'root');
    define('MYSQL_PREBDD', 'zrd_');
    define('MYSQL_PREBDD_FRM', MYSQL_PREBDD.'frm_');
    define('MYSQL_CHARSET', 'utf8'); // latin1, utf8, ...

    /* === Configuration IRC === */
    define('IRC_SERVER', 'irc.quakenet.org');
    define('IRC_PORT', 6667);
    define('IRC_CHAN', '#zordania');
    define('IRC_PSEUDO', 'Barnabe');
    define('IRC_PASS', 'xxxxxx');
    define('IRC_USER', 'zordania');

Dans la première partie : Configuration BDD, le nom de la MYSQL BASE correspond au nom de votre base de données après import (voir ci après), pour ce qui est du host, vérifiez bien qu'ils sont similaires.

Sauvegardez.

Créez dans le dossier htdocs un répertoire nommé dump contenant le [dump](http://behodouble.free.fr/Download/dump.rar) qui contient la BDD importable.
Note : ce Dump n'est pas à jour, il manquera des séries de données, à remplacer donc.

Décompressez-le avec un outil permettant de traiter les RAR sur Mac, [UnRARX](https://unrarx.fr.uptodown.com/mac/telecharger) fait très bien le boulot.

Ensuite dans la page Web de MAMP, cliquer sur Outils puis sur PHP My Admin, vous devriez voir un onglet "Importer" et importez donc le fichier dump.sql.

Catastrophe ! Vous constatez qu'on ne peut importer plus de 32Mo.

Il va donc vous falloir ce ficher appelé [BigDump](http://www.ozerov.de/bigdump.zip)

Décompressez-le et placez-le BigDump.php dans le répertoire dump créé précédemment.

Maintenant, cliquez sur "Mon site Web" et sur l'index, sélectionnez BigDump va vous emmener vers une page où il faudra importer dump.sql. ce qui permettra de le partitionner et ainsi pouvoir l'importer dans PHPMyAdmin.

Retentez et Tadaaa, la base de données apparaît.

Redémarrez les serveurs MAMP et réessayez, normalement si vous avez appelé votre serveur "Zordlocal", alors dans la barre de votre navigateur tapez http://zordlocal/ et NORMALEMENT Vous devriez voir apparaître le site en bonne et due forme.
***


***

