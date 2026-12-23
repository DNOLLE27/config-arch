# Outils d'audit ([retour](../INSTALL.md))

Il s'agit d'un ensemble d'outils permettant de surveiller le comportement de votre système et, donc, de réaliser des audits de celui-ci afin de résoudre certains problèmes.

> [!NOTE]
> Ces outils servent à remonter des informations. Ils n'effectuent aucune résolution automatiquement, ce sera à vous de les résoudre.

Ce README a été réalisé grâce à de nombreuses recherches sur Internet (vidéos, articles, ...), la [documentation d'Arch](https://wiki.archlinux.org/title/Security) et aux recommandations de Lynis.

## Installation d'Aide :

L'objectif est d'installer un outil qui va permettre de surveiller les modifications apportées aux fichiers présents sur le système.

Aide est un outil qui permet de surveiller les fichiers en conservant, dans une base de données locale, la signature des fichiers.

Nous pourrons configurer les fichiers à surveiller et indiquer quels changements doivent être pris en compte (modification du contenu, ...).

Installation des prérequis :
```
pacman -S --needed \
    base-devel git wget gnupg \
    openssl zlib pcre2 libgcrypt \
    libcap acl
```

Téléchargement des fichiers sources et de la signature :
```
wget https://github.com/aide/aide/releases/download/v0.19.3/aide-0.19.3.tar.gz
wget https://github.com/aide/aide/releases/download/v0.19.3/aide-0.19.3.tar.gz.asc
```

Vérification de la signature :
```
gpg --keyserver hkps://keys.openpgp.org \
    --recv-keys 5495CDA17C9AC17AB23841A718EE86386022EF57

gpg --fingerprint 5495CDA17C9AC17AB23841A718EE86386022EF57

gpg --verify aide-0.19.3.tar.gz.asc aide-0.19.3.tar.gz
```

Build :
```
tar -xf aide-0.19.3.tar.gz

cd aide-0.19.3

./configure \
    --prefix=/usr/local \
    --sysconfdir=/etc \
    --localstatedir=/var \
    --with-config_file=/etc/aide.conf \
    --without-nettle \
    --with-gcrypt

make -j"$(nproc)"

make check

make install
```

Création des répertoires pour la base de données et les logs :
```
install -d -o root -g root -m 700 /var/lib/aide
install -d -o root -g root -m 700 /var/log/aide
```

Création du fichier de configuration ```/etc/aide.conf``` :
```
database_in=file:/var/lib/aide/aide.db.gz
database_out=file:/var/lib/aide/aide.db.new.gz
database_new=file:/var/lib/aide/aide.db.new.gz

gzip_dbout=yes

report_url=stdout
report_level=changed_attributes

NORMAL = p+i+n+u+g+s+m+c+sha512
BOOT = p+n+u+g+s+m+c+sha512
DIR = p+i+n+u+g
LOG = p+u+g+n

/boot                       BOOT
/etc                        NORMAL
/usr/bin                    NORMAL
/usr/sbin                   NORMAL
/usr/lib                    NORMAL
/usr/lib64                  NORMAL
/usr/local/bin              NORMAL
/usr/local/sbin             NORMAL
/usr/local/lib              NORMAL
/root                       NORMAL

!/proc
!/sys
!/dev
!/run
!/tmp
!/var/tmp
!/var/cache
!/var/log
!/home/.cache
```

Génération de la base de données :
```
/usr/local/bin/aide --init

mv /var/lib/aide/aide.db.new.gz \
             /var/lib/aide/aide.db.gz
```

Pour lancer une vérification :
```
/usr/local/bin/aide --check
```

Pour mettre à jour la base de données, si un changement est légitime :
```
/usr/local/bin/aide --update

mv /var/lib/aide/aide.db.new.gz \
             /var/lib/aide/aide.db.gz
```

Création d'un timer pour exécuter une vérification toutes les 30 minutes :
```
# /etc/systemd/system/aide-check.service :
[Unit]
Description=AIDE file integrity check
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/aide --check
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
SuccessExitStatus=1 2 3 4 5 6 7

# /etc/systemd/system/aide-check.timer :
[Unit]
Description=Daily AIDE integrity check

[Timer]
OnCalendar=daily
Persistent=true
RandomizedDelaySec=30m

[Install]
WantedBy=timers.target
```

Activation du timer :
```
systemctl daemon-reload
systemctl enable --now aide-check.timer
```

Pour lancer manuellement une vérification via le service :
```
systemctl start aide-check.service
journalctl -u aide-check.service
```

> [!IMPORTANT]
> À chaque mise à jour, il faudra refaire le build et la configuration.

## Installation d'ACCT :

L'objectif est d'installer un outil qui permettra de garder un historique des commandes exécutées sur le système. Ainsi, en cas de problème, nous pourrons connaître l'ensemble des commandes qui y ont mené.

> [!IMPORTANT]
> ACCT n'enregistre que les commandes issues d'un binaire, il ne prend donc pas en compte les commandes internes au langage du terminal.

Installation des prérequis :
```
pacman -S --needed base-devel wget gnupg
```

Téléchargement des fichiers sources et vérification de la signature :
```
wget https://ftp.gnu.org/gnu/acct/acct-6.6.4.tar.gz
wget https://ftp.gnu.org/gnu/acct/acct-6.6.4.tar.gz.sig

gpg --keyserver hkps://keyserver.ubuntu.com \
    --recv-keys 747774305F9DCC9504703CEFB73CBC7708FA8C10

gpg --verify ./acct-6.6.4.tar.gz.sig ./acct-6.6.4.tar.gz

gpg --fingerprint 747774305F9DCC9504703CEFB73CBC7708FA8C10
```

Build :
```
# Extraction : 
tar -xf acct-6.6.4.tar.gz
cd acct-6.6.4

# Configuration et build :
./configure \
    --prefix=/usr/local \
    --sysconfdir=/etc \
    --localstatedir=/var

make -j"$(nproc)"
```

Si jamais vous avez une erreur de cast sur la méthode qsort(), il faut se rendre dans le répertoire du build/des sources (où se trouve le fichier ```sa.c```) et créer une copie du fichier ```sa.c``` :
```
cp sa.c sa.c.bak
```

Puis exécuter :
```
sed -i \
  -e 's/(int (\*)()) compare_user_entry/compare_user_entry/' \
  -e 's/(int (\*)()) compare_sum_entry/compare_sum_entry/' \
  sa.c
```

Et dans ```sa.c```, remplacer :
```
int compare_user_entry(struct hashtab_elem **s1, struct hashtab_elem **s2)
{
  struct user_data *ud1 = hashtab_get_value (*s1);
  struct user_data *ud2 = hashtab_get_value (*s2);

  return compare_stats_entry (&(ud1->s), &(ud2->s));
}

int compare_sum_entry(struct hashtab_elem **s1, struct hashtab_elem **s2)
{
  struct command_data *ud1 = hashtab_get_value (*s1);
  struct command_data *ud2 = hashtab_get_value (*s2);

  return compare_stats_entry (&(ud1->s), &(ud2->s));
}
```

Par :
```
int compare_user_entry(const void *p1, const void *p2)
{
  const struct hashtab_elem * const *s1 = p1;
  const struct hashtab_elem * const *s2 = p2;

  struct user_data *ud1 = hashtab_get_value(*s1);
  struct user_data *ud2 = hashtab_get_value(*s2);

  return compare_stats_entry(&(ud1->s), &(ud2->s));
}

int compare_sum_entry(const void *p1, const void *p2)
{
  const struct hashtab_elem * const *s1 = p1;
  const struct hashtab_elem * const *s2 = p2;

  struct command_data *ud1 = hashtab_get_value(*s1);
  struct command_data *ud2 = hashtab_get_value(*s2);

  return compare_stats_entry(&(ud1->s), &(ud2->s));
}
```

Et :
```
int compare_sum_entry (struct hashtab_elem **, struct hashtab_elem **);
int compare_user_entry (struct hashtab_elem **,
                        struct hashtab_elem **);
```

Par :
```
int compare_sum_entry(const void *, const void *);
int compare_user_entry(const void *, const void *);
```

Puis il suffit de nettoyer le build et de le relancer :
```
make clean
make -j$(nproc)
```

Enfin, de lancer les tests sur le build et de l'installer :
```
make check
make install
```

Pour tester si l'installation c'est bien déroulé :
```
/usr/local/sbin/accton --version
/usr/local/bin/lastcomm --version
```

On vient créer les répertoires pour les logs :
```
install -d -m 0700 -o root -g root /var/log/account
install -m 0600 -o root -g root /dev/null /var/log/account/pacct
```

Ensuite, on vient s'assurer que les chemins vers les commandes utilisés dans le service ```/etc/systemd/system/acct.service``` sont les bons, pour cela, il suffit d'utiliser la commande suivante pour connaître le chemin réel :
```
command -v accton
```

On obtient alors le service suivant :
```
[Unit]
Description=GNU process accounting
Documentation=man:accton(8)
After=local-fs.target
ConditionPathIsReadWrite=/var/log/account

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/sbin/accton /var/log/account/pacct
ExecStop=/usr/local/sbin/accton off

[Install]
WantedBy=multi-user.target
```

Il suffit ensuite d'actualiser la liste des services, d'activer et lancer le service d'ACCT :
```
systemctl daemon-reload
systemctl enable --now acct
```

Pour lancer manuellement ACCT :
```
accton on
```

Afin d'alléger le stockage des logs de ACCT, nous allons activer la rotation de logs.

Installation des prérequis :
```
pacman -S logrotate
```

Activation et lancement du service :
```
systemctl enable --now logrotate.timer
```

Pour attribuer des règles aux logs d'ACCT, il suffit d'éditer ```/etc/logrotate.d/acct``` de la manière suivante :
```
/var/log/account/pacct {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0600 root root
    sharedscripts
    prerotate
        /usr/local/sbin/accton off
    endscript
    postrotate
        /usr/local/sbin/accton /var/log/account/pacct
    endscript
}
```

Pour tester manuellement la rotation de logs :
```
logrotate --force|--debug /etc/logrotate.d/acct
```

> [!IMPORTANT]
> À chaque mise à jour, il faudra refaire le build et la configuration.

## Limiter l'accès aux compilateurs

L'objectif est de renforcer l'accès aux compilateurs présents sur le système, de manière à l'autoriser uniquement à l'utilisateur root et au groupe compilers.

Il faut d'abord créer un nouveau groupe qui contiendra les utilisateurs autorisés à utiliser les compilateurs présents sur le système :
```
groupadd compilers
usermod -aG compilers <username>
```

Puis, il faut changer les droits et l'utilisateur/le groupe propriétaire des binaires des compilateurs :
```
chown root:compilers /usr/bin/ar \
               /usr/bin/as \
               /usr/bin/ld \
               /usr/bin/nm \
               /usr/bin/objcopy \
               /usr/bin/objdump \
               /usr/bin/strip \
               /usr/bin/g++ \
               /usr/bin/c++ \
               /usr/bin/gcc

chmod 750 /usr/bin/ar \
               /usr/bin/as \
               /usr/bin/ld \
               /usr/bin/nm \
               /usr/bin/objcopy \
               /usr/bin/objdump \
               /usr/bin/strip \
               /usr/bin/g++ \
               /usr/bin/c++ \
               /usr/bin/gcc
```

Création du répertoire pour les hooks pacman :
```
mkdir -p /etc/pacman.d/hooks
```

Création d'un hook permettant de réattribuer les permissions sur les compilateurs lors de la mise à jour de ces derniers (```/etc/pacman.d/hooks/harden-compilers.hook```) :
```
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = gcc
Target = binutils

[Action]
Description = Restrict compilers permissions
When = PostTransaction
Exec = /usr/local/bin/restrict-compilers
```

Création du script /usr/local/bin/restrict-compilers :
```
#!/bin/sh

DIR=/usr/bin

chown root:compilers $DIR/ar \
    $DIR/as \
    $DIR/ld \
    $DIR/nm \
    $DIR/objcopy \
    $DIR/objdump \
    $DIR/strip \
    $DIR/g++ \
    $DIR/c++ \
    $DIR/gcc

chmod 750 $DIR/ar \
    $DIR/as \
    $DIR/ld \
    $DIR/nm \
    $DIR/objcopy \
    $DIR/objdump \
    $DIR/strip \
    $DIR/g++ \
    $DIR/c++ \
    $DIR/gcc
```

Puis changement des droits du script :
```
chown root:root /usr/local/bin/restrict-compilers
chmod 755 /usr/local/bin/restrict-compilers
```

## Installation d'arch-audit :

L'objectif est d'installer un outil qui permettra de détecter les paquets installés sur le système présentant des vulnérabilités.

Installation d'arch-audit :
```
pacman -S arch-audit
```

Lancer un audit :
```
arch-audit
```

## Installation de sysstat :

Il s'agit d'installer un outil qui va permettre de recueillir des données sur le système et de réaliser des statistiques pour la résolution de problèmes.

Installation de sysstat :
```
pacman -S sysstat
```

Activation et lancement du service :
```
systemctl enable --now sysstat
```

## Installation de Lynis :

Linys est un outil permettant de réaliser des audits de sécurité, principalement conçu pour les serveurs, mais qui peut être utilisé sur n'importe quelle machine.

Le principe est qu'il réalise un ensemble de tests sur le système et forme un rapport avec les « Warnings » (vulnérabilités importantes qu'il faut absolument résoudre) et les « Suggestions » (ensemble d'éléments que l'on peut mettre en place pour renforcer son système), avec, pour chacun, des liens vers des articles pour expliquer le principe du test et comment le résoudre. 

Nous avons aussi un score en pourcentage nommé le « Hardening Index », permettant d'avoir une idée du niveau de sécurité de son système (l'objectif étant d'avoir au moins 80 à 85 %).

Installation :
```
pacman -S lynis fakeroot net-tools bind-tools inetutils
```

Utilisation :

Pour lancer un audit du système :
```
lynis audit system
```

Pour obtenir les logs d'un test spécifique :
```
lynis show details [identifiant du test, par exemple : KRNL-6000]
```

Pour désactiver des tests, il suffit d'éditer le fichier ```/etc/lynis/custom.prf``` de la manière suivante :
```
skip-test=<ID du test>
```

## Installation de rkHunter :

Il s'agit d'une solution permettant de détecter la présence de rootkits sur votre système.

> [!IMPORTANT]
> rkhunter ne supprime pas les rootkits, il les détecte uniquement.

Installation de rkhunter et mise à jour des propriétés/configurations :
```
pacman -S rkhunter
rkhunter --propupd
rkhunter --update
rkhunter --propupd
```

Lancer une analyse avec rkhunter :
```
rkhunter --check --sk
rkhunter --config-check
```

Pour lancer une analyse régulièrement, il faut commencer par installer Cronie qui permet de lancer des tâches à intervalles réguliers :
```
pacman -S cronie
```

Puis d'activer le service de Cronie :
```
systemctl enable --now cronie
```

Création du script ```av-scan.sh``` :
```
#!/bin/bash

export DISPLAY=:0
export DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/$(id -u)/bus"

DATE=$(date +'%Y-%m-%d-%H-%M-%S')
DIR=~/logs/av-scan
RKH=rkhunter-scan.log
RKHC=rkhunter-complete.log

if [ ! -d $DIR  ]; then
	mkdir -p $DIR
fi

notify-send -u critical -i dialog-warning -a AV-SCAN "Analyse en cours... Veuillez ne pas éteindre votre système !"

mkdir $DIR/$DATE

echo "___ Analyse du : $DATE ___" | tee $DIR/$DATE/$RKH

sudo rkhunter --check --sk | tee -a $DIR/$DATE/$RKH
sudo rkhunter --check-config | tee -a $DIR/$DATE/$RKH

echo "___ Analyse du : $DATE ___" | tee $DIR/$DATE/$RKHC
sudo cat /var/log/rkhunter.log | tee -a $DIR/$DATE/$RKHC

notify-send -u critical -i dialog-warning -a AV-SCAN "Analyse terminé, résultats dans : \"$DIR/$DATE\"."
```

> [!IMPORTANT]
> Pour fonctionner correctement, il faut s'assurer d'avoir la bibliothèque : ```libnotify``` d'installée.

> [!TIP]
> Pour utiliser ce script comme une commande, lorsque vous voulez manuellement lancer un scan, il suffit d'ajouter dans PATH le chemin du répertoire où se trouve le script dans le fichier et un alias dans ```~/.bashrc```.

Rendre le script exécutable :
```
chmod +x /chemin/vers/av-scan.sh
```

Ajout d'une règle dans le crontab :
```
crontab -e

# Format d'une ligne :
<minute> <heure> <jour_du_mois> <mois> <jour_de_la_semaine> <commande>

# Valeur possible :
<minute> : 0 à 59.
<heure> : 0 à 23.
<jour_du_mois> : 1 à 31.
<mois> : 1 à 12.
<jour_de_la_semaine> : 0 à 6 (0 équivaut à dimanche).

# wildcard :
* : permet de spécifier tous les intervales de temps possibles.
, : permet de spécifier une liste de valeur.
- : permet de spécifier un intervale.
/ : permet de spécifier une période/fréquence.

# Exemple (Exécuter un script tous les dimmanches, à 18h30) :
30 18 * * 6 <commande>
```

## Changement des droits de certains fichiers :

L'accès à certains fichiers peut être limité au seul utilisateur propriétaire.

Changements des permissions sur les fichiers de configurations :
```
chmod 600 /etc/cron.deny
chmod 600 /etc/crontab
chmod 600 /etc/ssh/sshd_config
chmod 700 /etc/cron.d
chmod 700 /etc/cron.daily
chmod 700 /etc/cron.hourly
chmod 700 /etc/cron.weekly
chmod 700 /etc/cron.monthly
```

## Surveiller les ports ouverts :

Il est essentiel de savoir comment vérifier quels ports sont utilisés et donc ouverts sur votre système.

### netstat/ss :

Il s'agit de commandes permettant d'analyser les sockets et les connexions existant sur la machine.

Options :
```
-t : TCP.
-u : UDP.
-a : tous les sockets.
-l : uniquement les sockets en écoute.
-p : information sur les processus utilisant le socket (nom + PID).
-n : adresse IP et port sous forme numérique.
```

> [!NOTE]
> netstat est déprécié, ss est la commande à utiliser aujourd'hui.

### lsof :

Contrairement à netstat/ss, lsof est une commande qui permet d'afficher les descripteurs de fichiers ouverts par les processus. Puisque les sockets réseau sont accessibles aux processus au travers de ces descripteurs de fichiers, cette commande permet alors d'identifier les sockets et les connexions réseau utilisés par chaque processus.

Pour l'installer :
```
pacman -S lsof
```

Options :
```
-i : Permet de lister les processus, ayant un socket réseau d'ouvert dans leur 
     descripteur de fichiers.
-nP : éviter la résolution des IP/Ports en noms DNS/de services.
-iTCP:<port> : sans ":<port>", permet de lister les sockets TCP uniquement,
               avec ":<port>", permet de rechercher les processus utilisant
               un socket TCP sur un port spécifique.
-iUDP:<port> : sans ":<port>", permet de lister les sockets UDP uniquement,
               avec ":<port>", permet de rechercher les processus utilisant
               un socket UDP sur un port spécifique.
-sTCP:<état> : permet de lister les processus utilisant un socket TCP, dans
               un état spécifique (par exemple : LISTEN).
-sUDP:<état> : permet de lister les processus utilisant un socket UDP, dans
               un état spécifique (par exemple : LISTEN).
```

### nmap :

Il est donc plus intéressant d'exécuter Nmap depuis une autre machine pour tester une machine spécifique. Contrairement aux commandes précédentes, qui partent de la machine en interrogeant le noyau pour trouver les sockets et les connexions ouvertes, Nmap, lui, va venir effectuer du trafic réseau pour interroger les différents ports d'une machine.

> [!NOTE]
> Il est donc plus intéressant d'exécuter Nmap depuis une autre machine pour tester une machine spécifique.

Pour l'installer :
```
pacman -S nmap
```

Utilisation de la commande :
```
nmap <options> <ip>
```

Options :
```
-sS : permet d'analyser les ports TCP.
-sU : permet d'analyser les ports UDP.
-p : permet de préciser les ports à tester : - (tous les ports), n (le port n),
n,m (les ports n et m), n-m (tous les ports compris entre n et m), T:n,U:m,o,p
(le port TCP n et les ports UDB m, o et p).
-sV : permet de résoudre le nom du service qui utilise les ports.
```

Pour fermer un port, nous avons deux solutions :
- Fermer le processus utilisant le port et faire en sorte qu'il ne se lance pas au démarrage.
- Interdire la communication sur le port via le pare-feu.

> [!NOTE]
> Cette dernière solution n'empêche pas un processus d'écouter sur un port bloqué par le pare-feu, mais toutes les communications entrantes n'atteindront pas celui-ci.