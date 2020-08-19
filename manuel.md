# Manuel d'installation 

Pour pouvoir utiliser l'application il faut que la dernière version de JAVA soit installée.
-> https://www.java.com/fr/download/

Une fois Java installée il faudra installer la dernière version d'éclipse afin de pouvoir exécuter le projet.
-> https://www.eclipse.org/downloads/

Ensuite, la base de données tourne via WampServer, il faut également posséder la dernière version pour que le programme fonctionne.
-> https://www.wampserver.com/

Dès que tous les logiciels ci-dessus seront téléchargés la première étape sera d'ouvrir le projet sur eclipse.

la deuxième étape est de lancer WampServer, ouvrir phpMyAdmin et d’exécuter les scripts suivants :

`CREATE DATABASE java`

`CREATE TABLE `ustilisateurs `( `id` INT NOT NULL AUTO_INCREMENT , `Nom` VARCHAR(30) NOT NULL , `Prénom` VARCHAR(30) NOT NULL , `Pseudo` VARCHAR(30) NOT NULL , `Password` VARCHAR(30) NOT NULL , PRIMARY KEY (`id`)) ENGINE = MyISAM;`

`CREATE TABLE `classement` ( `Score_id` INT NOT NULL AUTO_INCREMENT , `Pseudo` VARCHAR(30) NOT NULL , `Score` INT(30) NOT NULL , PRIMARY KEY (`Score_id`)) ENGINE = MyISAM;`

Ces scripts créeront la base de données ainsi que les tables nécessaires.

Une fois finit l'application est prête à être exécuté.

