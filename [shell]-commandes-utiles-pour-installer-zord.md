# Linux
archiver tous les fichiers *.php dans un fichier tar.gz:
[CODE]tar czfv zorddev.tar.gz `find . -name '*.php' -print`
[/CODE]

convertir tous les fichiers *.tpl vers UTF-8:
[CODE]for i in `find . -name "*.tpl"`; do echo $i; iconv --to-code=utf-8 $i
> /tmp/iconv.tmp; cp /tmp/iconv.tmp $i; done[/CODE]

importer un dump au format .sql.gz compressé dans une bdd mysql (2 choix possibles)
[CODE] mysql -h localhost -u zordania -p zordania < zordv2.dump.06.22.10.sql
gunzip < [backupfile.sql.gz] | mysql -u [uname] -p[pass] [dbname][/CODE]

exporter une bdd mysql dans un fichier *.sql.gz compressé:
[CODE] mysqldump -u zorddev -p zorddev_dev | gzip -9 > zorddev.27.07.2010.sql.gz
[/CODE]

install zord, commandes de droits pour le serveur
[CODE]
sudo chmod -R 770 /var/www/zordania 
sudo chgrp -R www-data /var/www/zordania[/CODE]

# Windows
exporter une bdd mysql dans un fichier *.sql (non compressé)
C:\ProgramData\wamp64\bin\mysql\mysql5.7.14\bin>mysqldump -u root -p zordania > zordania.empty.sql
importer : 
mysql -u root -p -f zordania.empty.sql