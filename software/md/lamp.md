# LAMP ([retour](../SOFTWARE.md))

LAMP désigne un serveur Web Linux avec Apache, MySQL/MariaDB et PHP. L'objectif de ce ReadMe est d'installer un serveur Web local.

> [!NOTE]
> Dans le cadre de Arch Linux, seul MariaDB est disponible. Il s'agit d'un fork MySQL.

## Installation d'Apache :

Installation du serveur Apache :
```
sudo pacman -S apache
```

Activation et démarrage du serveur Apache :
```
sudo systemctl enable --now httpd
```

Configuration de /etc/httpd/conf/httpd.conf :
```
ServerName localhost

LoadModule php_module modules/libphp.so

<IfModule php_module>
    AddHandler php-script .php
    Include conf/extra/php_module.conf
</IfModule>

Include conf/extra/phpmyadmin.conf

#LoadModule mpm_event_module modules/mod_mpm_event.so
#LoadModule mpm_worker_module modules/mod_mpm_worker.so
LoadModule mpm_prefork_module modules/mod_mpm_prefork.so

<IfModule mpm_prefork_module>
        LoadModule cgi_module modules/mod_cgi.so
</IfModule>
```

Test de la configuration :
```
sudo apachectl configtest
```

S'il n'y a pas d'erreur, il suffit de redémarrer le serveur Apache :
```
sudo systemctl restart httpd
```

## Installation de MariaDB :

### Installation et configuration :

Installation du serveur MariaDB :
```
sudo pacman -S mariadb
```

Configuration du serveur MariaDB (création des tables systèmes, ...) :
```
sudo mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

Activation et démarrage du serveur MariaDB :
```
sudo systemctl enable --now mariadb
```

Sécurisation du serveur :
```
sudo mysql_secure_installation

root password (laisser vide) > 
Switch to unix_socket authentication : n > 
Change root password : n > 
Remove anonymous users ? : Y > 
Disallow root login remotely ? : Y >
Remove test database and access to it ? : Y >
Reload privilege tables now ? : Y
```

Création de l’utilisateur root :
```
# Accès au serveur :
sudo mariadb

# Requête SQL à exécuter dans MariaDB :
ALTER USER 'root'@'localhost' IDENTIFIED BY 'mdp';
```

### Accès sur le réseau local :

Si vous souhaitez autoriser l'accès au serveur MariaDB à votre réseau local, veuillez suivre la procédure suivante.

Autorisation du port de MariaDB pour le réseau local dans le pare-feu (UFW) :
```
sudo ufw allow from 192.168.1.0/24 to any port 3306 proto tcp
sudo ufw reload
```

Création d'un utilisateur utilisable sur le réseau local :
```
sudo mariadb

CREATE USER 'user'@'192.168.1.%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON database.* TO 'user'@'192.168.1.%';
FLUSH PRIVILEGES;
```

## Installation de PHP :

Installation :
```
sudo pacman -S php php-apache php-cgi php-gd
```

Configuration de /etc/php/php.ini :
```
extension=curl
extension=zip
extension=mysqli
extension=pdo_mysql
extension=gd
expose_php = Off
allow_url_fopen = Off
```

## Installation de PHPMyAdmin :

Installation :
```
sudo pacman -S phpmyadmin
```

Configuration de /etc/httpd/conf/extra/phpmyadmin.conf :
```
Alias /phpmyadmin "/usr/share/webapps/phpMyAdmin"

<Directory "/usr/share/webapps/phpMyAdmin">
    DirectoryIndex index.php
    AllowOverride All
    Require all granted
</Directory>
```

Génération d'une clé pour Blowfish :
```
openssl rand -hex 16
```

Configuration de /etc/webapps/phpmyadmin/config.inc.php :
```
$cfg['blowfish_secret'] = 'clé';

$cfg['Servers'][$i]['pmadb'] = 'phpmyadmin';
$cfg['Servers'][$i]['controluser'] = 'pma';
$cfg['Servers'][$i]['controlpass'] = 'motdepasse'; 
```

Création du répertoire temporaire :
```
sudo mkdir -p /usr/share/webapps/phpMyAdmin/tmp
sudo chown -R http:http /usr/share/webapps/phpMyAdmin/tmp
sudo chmod 700 /usr/share/webapps/phpMyAdmin/tmp
```

Exécution du script de création des tables PHPMyAdmin :
```
sudo mariadb -u root -p < /usr/share/webapps/phpMyAdmin/sql/create_tables.sql
```

Création de l'utilisateur PMA :
```
sudo mariadb -u root -p

CREATE USER 'pma'@'localhost' IDENTIFIED BY 'motdepasse';

GRANT SELECT, INSERT, UPDATE, DELETE ON phpmyadmin.* TO 'pma'@'localhost';

FLUSH PRIVILEGES;
```

Redémarrage du serveur Apache :
```
sudo systemctl restart httpd
```

## Gestion du répertoire Web (/srv/http) :  

Modification du groupe propriétaire et des droits du répertoire qui contiendra les projets web (http) :
```
sudo chown root:wheel /srv/http
sudo chmod g+w /srv/http
```

Création d'un lien symbolique vers le répertoire http :
```
ln -s /srv/http ~/Bureau/www
```

## Installation de Modsecurity :

ModSecurity est un pare-feu applicatif permettant de filtrer les requêtes HTTP. Il fonctionne, comme tout pare-feu, sur la base de règles que l'on pourra définir.

Par défaut, il n'y a aucune règle. Nous pouvons soit les définir, soit installer des règles préconçues. Pour ce dernier cas, nous installerons OWASP CRS.

Installation des prérequis :
```
sudo pacman -S --needed \
    apache \
    git \
    gcc \
    cmake \
    make \
    automake \
    autoconf \
    libtool \
    pcre2 \
    yajl \
    curl \
    lmdb \
    geoip \
    lua \
    pkgconf
```

Build et installation du moteur :
```
git clone --depth 1 https://github.com/owasp-modsecurity/ModSecurity

cd ModSecurity

git submodule init
git submodule update

sudo ./build.sh

sudo ./configure

# Si vous avez une erreur en rapport avec Mbed TLS :
git submodule update --init --recursive

sudo make -j$(nproc)

sudo make install
```

Build et installation du connecteur pour le serveur Apache :
```
git clone --depth 1 https://github.com/owasp-modsecurity/ModSecurity-apache

cd ModSecurity-apache

./autogen.sh

sudo ./configure \
    --with-apxs=/usr/bin/apxs \
    --with-libmodsecurity=/usr/local/modsecurity

sudo make -j$(nproc)

sudo make install
```

Configuration de modsecurity, dans le fichier ```/etc/httpd/conf/extra/modsecurity.conf``` :
```
LoadModule security3_module modules/mod_security3.so

<IfModule security3_module>
    modsecurity on
    modsecurity_rules_file /etc/httpd/modsecurity/modsecurity.conf
</IfModule>
```

Configuration du serveur Apache, pour inclure la configuration de modsecurity, dans le fichier ```/etc/httpd/conf/httpd.conf``` :
```
...

Include conf/extra/modsecurity.conf
```

Création du répertoire qui va contenir la configuration principale de modsecurity et les règles :
```
sudo mkdir -p /etc/httpd/modsecurity
```

Copie des fichiers de configuration :
```
sudo cp \
~/Téléchargements/modsec/ModSecurity/modsecurity.conf-recommended \
/etc/httpd/modsecurity/modsecurity.conf

sudo cp ~/Téléchargements/modsec/ModSecurity/unicode.mapping \
    /etc/httpd/modsecurity/unicode.mapping
```

Modification du fichier ```/etc/httpd/modsecurity/modsecurity.conf``` :
```
sudo sed -i \
's/SecRuleEngine DetectionOnly/SecRuleEngine On/' \
/etc/httpd/modsecurity/modsecurity.conf

# Puis dans le fichier, il faut ajouter :
SecAuditEngine RelevantOnly
SecAuditLog /var/log/httpd/modsec_audit.log
```

Enfin, on vient créer le fichier de logs :
```
sudo touch /var/log/httpd/modsec_audit.log
```

Comment nous l'avons dit précédemment, il n'y a aucune règle par défaut, nous installerons alors OWASP CRS qui permet d'en avoir.

Installation :
```
cd /etc/httpd

sudo git clone https://github.com/coreruleset/coreruleset.git crs

sudo -s

cd /etc/httpd/crs

cp crs-setup.conf.example crs-setup.conf
```

Il suffit ensuite d'inclure les fichiers dans la configuration principale de modsecurity, c'est-à-dire le fichier ```/etc/httpd/modsecurity/modsecurity.conf``` :
```
...

Include /etc/httpd/crs/crs-setup.conf
Include /etc/httpd/crs/rules/*.conf
```

Enfin, nous réactualisons le serveur Apache :
```
sudo httpd -t
```

> [!IMPORTANT]
> À chaque mise à jour, il faudra refaire le build et la configuration.

## Installation de mod_evasive :

mod_evasive est une extension pour les serveurs web Apache, permettant de protéger le serveur Web contre les attaques DoS.

Téléchargement et installation de l'extension :
```
git clone https://github.com/jvdmr/mod_evasive.git
cd mod_evasive
git --no-pager tag --sort=-version:refname

# Choix de la version :
git checkout 2.4.0

sudo apxs -i -a -c mod_evasive24.c
```

Actualisation du serveur Apache :
```
sudo httpd -t
```

Pour vérifier que l'extension est bien prise en compte :
```
sudo httpd -M | grep -i evasive
```

Configuration de l'extension via le fichier ```/etc/httpd/conf/extra/mod_evasive.conf``` :
```
<IfModule evasive_module>
    DOSEnabled true

    DOSHashTableSize 3097

    DOSPageCount 10
    DOSPageInterval 1

    DOSSiteCount 100
    DOSSiteInterval 1

    DOSBlockingPeriod 10

    DOSLogDir "/var/log/httpd/mod_evasive"

    DOSWhitelist 127.0.0.1
    DOSWhitelist ::1
</IfModule>
```

Création du répertoire de logs :
```
sudo install -d -o http -g http -m 750 \
    /var/log/httpd/mod_evasive
```

Inclusion du fichier précédent dans la configuration du ```/etc/httpd/conf/httpd.conf``` :
```
...

Include conf/extra/mod_evasive.conf
```

Actualisation du serveur Apache :
```
sudo httpd -t
```

> [!IMPORTANT]
> À chaque mise à jour, il faudra refaire le build et la configuration.