#Notice de configuration 
Configuration du  Raspberry pour pouvoir héberger le site et utiliser motion

![](https://github.com/armen953/RaspiWatch/blob/master/images/RaspiWatchlogo.png)

## I-Configuration initiale

Avec la commande sudo raspi-config on va pouvoir régler des paramètres tels que la langue,le clavier, le fuseau horaire.

On va également pouvoir activer le serveur ssh , également changer les préférences de démarrages etc….


On va ensuite éditer le fichiers “interfaces” se trouvant dans “/etc/network” et rentrait les lignes suivantes :
* auto eth0 iface eth0 inet static 
* address 172.23.40.235
* gateway 172.23.1.1
* netmask 255.255.0.0

Cela nous permettra d’avoir une adresse locale fixe et ne perturbant pas les différents éléments connectés sur le même réseau

Etant données que nous somme sur un réseau possédant un proxy nous allons le régler en modifiant le fichier .profile de l’utilisateur se trouvant dans son répertoire initiale  

`# Proxy server (example: http://username:password@10.0.0.1:8080). User/pass optional.`

`export http_proxy=http://[user]:[pass]@[proxy_server_address]:[port]`


`# Proxy exclusions (don't use the proxy server for these hostnames and IP addresses).`

`export no_proxy=localhost,127.0.0.0/8`

## II - Installation des modules et mise à jour
Grâce à la commande “apt-get”, on va pouvoir installer des modules utile au bon fonctionnement du projet. 

Les différents modules installés: 
* apt-get motion
* apt-get apache2
* apt-get mysql-server
* apt-get phpmyadmin
* apt-get php5

Pour mettre à jour tous les fonctionnalités sur la Raspberry on utilise également “apt-get”
plus exactement “apt - get update” puis “apt-get upgrade”

A noter que “apt-get” permet également de mettre à jour une  fonctionnalité mais peut aussi la désinstaller de la Raspberry. Example : “apt-get remove motion” , “apt-get update motion

## III - Configuration des module
Pour éditer les différents fichiers des configurations, nous utilisons l’éditeur de texte nano.

Motion :

Motion possède un fichier de configuration qu’il est possible d’éditer en fonction de nos attentes. Ce dossier se trouve dans “/etc/motion”.
A noter que nous devons donner les droits en écriture pour que motion puis lire pour cela on exécute la commande “chmod 755 motion.conf” . Pour la capture d'éléments nous devons nous assurer que motion puisse accéder au répertoire correspondant

Nous modifierons la résolution et le framerate : 

`# Image width (pixels). Valid range: camera dependent, default: 352`

`width 320`

`# Image height (pixels). Valid range: Camera dependent, default: 288`

`height 240`

Les paramètres réseaux :

**(mettre la capture ecran)**

Les paramètres de gestion de la BDD : 


Apache2 :

Pour rendre nôtre site visible on doit modifier un fichier de configuration qui se trouve dans le sous dossiers “site-available” dans `/etc/apache2` se nommant `000-default.conf` .A noter que cela met à jour automatiquement le fichier de configuration `000-default.conf` dans `sites-enabled`.

**(mettre capture ecran)**

Etant donné que nous aurons besoin d'exécuter du code php nous installons le module php5
“apt-get install php5-common libapache2-mod-php5 php5-cli”, cette commande permet d’inclure le module php directement dans Apache2.

Il est possible de protéger le site par mot de passe grâce au .htaccess .

mysql-server:

Grâce à une invite graphique il suffit simplement de rentrer un mot de passe pour l’utilisateur root.
Une table “membre” sera créé pour pouvoir gérer les connexions utilisateur ainsi qu’une table “security” pour stocker le chemin d’images ou vidéos provenant de motion.

Code SQL pour créer la table membre : 

     CREATE TABLE membre (
        id int(11) NOT NULL,
        pseudo varchar(255) NOT NULL,
        pass varchar(255) NOT NULL,
        date_inscription date NOT NULL
        admin int(11) NOT NULL DEFAULT '0'
    ) ENGINE=InnoDB DEFAULT CHARSET=latin1; 

phpmyadmin : 

Grâce à une invite graphique, on sélectionne le serveur web où l’on veut installer le module phpmyadmin détecte alors le serveur mysql et le configure automatiquement /

Une fois l’installation faite il faut rajouter en fin de fichier de apache2.conf (se trouvant dans `/etc/apache2/`) “Include `/etc/phpmyadmin/apache.conf`”. Une fois apache redémarré on peut y accéder en tapant par exemple `“localhost/phpmyadmin” `

## IV - Commande utile

* ifconfig = utile pour observer les adresses réseau de la pi 
* nano = permet d’éditer différents fichiers
* ls = liste les fichiers ou répertoire du chemin courant
* ls -l = permet de lister les fichiers et répertoires avec les droit correspondant
* lsusb = permet de lister les appareils usb connecté sur la pi
* pwd = répertoire courant
* chmod = permet de changer les droits d’utilisation d’un fichier
* chown = changer le propriétaire du fichier
* apt-get = installer, supprimer, mettre à jour des modules 
* service = permet de démarrer, stopper, redémarrer des processus 
* adduser = permet d’ajouter un utilisateur

