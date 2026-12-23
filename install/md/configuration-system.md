# Configuration du système (Sécurité) ([retour](../INSTALL.md))

Après le premier démarrage, nous allons configurer le système pour le renforcer d'un point de vue sécurité.

Ce README a été réalisé grâce à de nombreuses recherches sur Internet (vidéos, articles, ...), la [documentation d'Arch](https://wiki.archlinux.org/title/Security) et aux recommandations de Lynis.

Il faut savoir que, lors d'une nouvelle installation d'Arch, aucun élément de sécurité n'est installé, hormis les éléments de base proposés par le noyau (DAC, ...), ni configuré. 

Il faut alors décider soi-même d'une politique de sécurité en fonction de ses besoins et, donc, choisir, installer et configurer des solutions de sécurité.

## Désactivation des core dumps :

Les « core dumps » sous Linux sont des captures de la mémoire lors du crash d'un logiciel, permettant d'obtenir des informations, notamment lors du débogage.

Mais ces instantanés peuvent contenir des informations sensibles. Il est vivement conseillé, s'ils ne sont pas utilisés, de les désactiver.

Il suffit d'éditer le fichier ```/etc/security/limits.conf``` de la manière suivante :
```
*               soft    core            0
*               hard    core            0
```

## Désactivation de FireWire :

FireWire est une ancienne interface de connexion pour les périphériques externes, aujourd'hui pratiquement plus utilisée. Il est recommandé de la désactiver afin de réduire la surface d'attaque, notamment en empêchant d'éventuels accès non autorisés à la mémoire ou l'utilisation de périphériques FireWire.

Il suffit d'éditer le fichier ```/etc/modprobe.d/firewire.conf``` de la manière suivante :
```
blacklist firewire_core
blacklist firewire_ohci
```

Et de reconstruire les images initramfs :
```
mkinitcpio -P
```

## Désactiver les protocoles dccp, sctp, rds et tipc.

Il s'agit d'un ensemble de protocoles pour le transfert de données, à la manière de TCP/UDP. Si non utilisés, il vaut mieux les désactiver.

Il suffit d'éditer le fichier ```/etc/modprobe.d/disable-protocols.conf``` de la manière suivante :
```
install dccp /bin/false
install sctp /bin/false
install rds /bin/false
install tipc /bin/false
```

Puis de re-générer les images initramfs :
```
mkinitcpio -P
```

## Activation de la synchronisation automatique de la date et heure :

Il s'agit d'activer un service de synchronisation de l'heure afin de s'assurer que l'horloge du système reste correcte et à jour.

On commence par créer le répertoire qui permettra de contenir les fichiers de configuration de systemd-timesyncd :
```
mkdir -p /etc/systemd/timesyncd.conf.d
```

Puis d'éditer le fichier ```/etc/systemd/timesyncd.conf.d/60-lynis.conf``` de la manière suivante :
```
[Time]
PollIntervalMinSec=32s
PollIntervalMaxSec=15min
```

De configurer les permissions et le propriétaire du fichier de la manière suivante :
```
chown root:root /etc/systemd/timesyncd.conf.d/60-lynis.conf
chmod 644 /etc/systemd/timesyncd.conf.d/60-lynis.conf
chmod 755 /etc/systemd/timesyncd.conf.d
```

Et enfin, d'activer et de lancer le service tinysyncd :
```
systemctl enable --now systemd-timesyncd
```

Pour vérifier que tout fonctionne :
```
timedatectl status|timesync-status
```

## Configuration du nom de domaine local :

Il s'agit de définir un nom de domaine local (FQDN) pour votre système.

Attribution du domaine au système :
```
hostnamectl set-hostname <hostname>.localdomain
```

Enfin, il faut éditer le fichier ```/etc/hosts``` de la manière suivante :
```
127.0.1.1 <hostname>.localdomain <hostname>
```

## Configuration d'OpenSSH :

OpenSSH est une solution remplaçant Telnet, permettant l'accès à distance à un shell sur un système, de manière sécurisée. Pour installer le client, il faut installer le paquet : ```openssh```, mais ce dernier installe aussi le serveur.

> [!NOTE]
> Tant que le service sshd n'est pas lancé, le serveur ne l'est pas non plus et le port 22 est libre.

La configuration suivante permet d'utiliser l'accès par clé, plutôt que par mot de passe.

Le principe est qu'un client va créer une paire de clés (privée/publique) avec la commande suivante :
```
ssh-keygen -t ed25519
```

Deux fichiers sont alors créés :
```
# Clé privée :
~/.ssh/id_ed25519

# Clé publique :
~/.ssh/id_ed25519.pub
```

Dès lors, le client devra transmettre sa clé publique à l'administrateur système, qui créera un fichier : ```/etc/ssh/authorized_keys/<nom de l'utilisateur cible>```, lequel contiendra alors la clé transmise.

L'avantage d'utiliser ce procédé est d'empêcher les attaques par force brute visant à trouver le mot de passe contenu côté serveur. Si jamais une clé privée est compromise, il suffit alors de supprimer la clé publique correspondante de ses clés autorisées.

Un autre avantage de cette configuration est que seul l'administrateur peut ajouter des clés publiques autorisées. Il est impossible pour le client d'en ajouter dans sa configuration SSH, présente dans son répertoire personnel.

Configuration de /etc/ssh/sshd_config
```
# Modifier les lignes :
PubkeyAuthentication yes
AuthenticationMethods publickey
AuthorizedKeysFile /etc/ssh/authorized_keys/%u
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PermitEmptyPasswords no
UsePAM yes
```

## Configuration de la bannière à afficher lors du login (local et OpenSSH) :

L'objectif est de créer une bannière affichant un message lors du login, en local ou à distance, permettant de dissuader toute personne accédant au système de tout comportement non autorisé.

Il suffit d'ajouter après une nouvelle ligne au fichier ```/etc/issue``` et ```/etc/issue.net``` :
```

WARNING: Unauthorized access to this system is prohibited.
By continuing to use this system, you consent to monitoring and logging.
All activity may be recorded and audited.

```

Et de modifier le fichier ```/etc/ssh/sshd_config``` de la manière suivante :
```
...
Banner /etc/issue.net
```

## Configuration des paramètres du noyau :

L'objectif est de renforcer la sécurité du noyau et du système, en modifiant la valeur de certains paramètres du noyau via sysctl.

Configuration de /etc/sysctl.d/99-security.conf :
```
# Protection réseau
# IPv4
net.ipv4.ip_forward=0

net.ipv4.conf.all.accept_redirects=0
net.ipv4.conf.default.accept_redirects=0

net.ipv4.conf.all.send_redirects=0
net.ipv4.conf.default.send_redirects=0

net.ipv4.conf.all.secure_redirects=0
net.ipv4.conf.default.secure_redirects=0

net.ipv4.conf.all.accept_source_route=0

net.ipv4.conf.all.rp_filter=1
net.ipv4.conf.default.rp_filter=1

net.ipv4.tcp_syncookies=1

# IPv6
net.ipv6.conf.all.accept_redirects=0
net.ipv6.conf.default.accept_redirects=0

# Protection mémoire
kernel.randomize_va_space=2

# Logs kernel
kernel.dmesg_restrict=1
kernel.kptr_restrict=2

# Protection symlink
fs.protected_symlinks=1
fs.protected_hardlinks=1

# BPF
net.core.bpf_jit_harden=2
kernel.unprivileged_bpf_disabled=1

# Restrict Module Loading
module.sig_enforce=1

# Disable kexec
kernel.kexec_load_disabled=1

# Flatpak namespace
kernel.unprivileged_userns_clone=1

# Hardening Lynis
dev.tty.ldisc_autoload=0
fs.protected_fifos=2
fs.protected_regular=2
net.ipv4.conf.all.log_martians=1
net.ipv4.conf.default.log_martians=1
net.ipv4.conf.<interface>.log_martians=1
kernel.sysrq=0
fs.suid_dumpable=0
```

> [!NOTE]
> Pour obtenir le nom de votre interface, il suffit d'exécuter la commande : ```ip link``` et de regarder la ligne de l'interface qui a comme état : ```UP```.

Mise à jour des règles sysctl :
```
sysctl --system
```

Dans mon cas, j'ai dû créer un service (```/etc/systemd/system/reload-sysctl-values-on-start.service```) pour recharger les valeurs de certains paramètres, bien qu'elles fussent précisées dans le fichier précédent, car elles étaient changées par un autre processus (c'était le cas pour "log_martians") :
```
[Unit]
Description=Reload sysctl configurations on start
After=sys-subsystem-net-devices-<interface>.device NetworkManager-wait-online.service
Wants=sys-subsystem-net-devices-<interface>.device NetworkManager-wait-online.service

[Service]
Type=oneshot
ExecStart=/usr/bin/sysctl --system
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

> [!NOTE]
> Si jamais ```/usr/bin/sysctl --system``` ne fonctionne pas, vous pouvez remplacer cette commande dans ```ExecStart=``` par : ```/usr/bin/sysctl -w <nom.du.paramètre>=<valeur>```.
>
> En sachant que vous pouvez mettre plusieurs lignes ```ExecStart=<commande>```.

Actualisation de la liste des services présents sur le système, activation et lancement du service précédent :
```
systemctl daemon-reload
systemctl enable --now reload-sysctl-values-on-start
```

## Configuration du logging centralisé :

Cette configuration permet de rendre persistants les logs accessibles via systemd-journald, en les conservant sur le disque et en n'autorisant que 500 Mo d'utilisation du stockage. Dès lors, si les 500 Mo sont occupés, les anciens logs seront supprimés.

Configuration de /etc/systemd/journald.conf :
```
# Modifier les lignes :
Storage=persistent
SystemMaxUse=500M
```

Relancer le service journald :
```
systemctl restart systemd-journald
```

## Modification des entrées du bootloader :

L'objectif est de renforcer la sécurité du noyau dès son démarrage, notamment en durcissant la gestion de la mémoire et en activant les mitigations contre certaines vulnérabilités matérielles du processeur.

À Ajouter dans les options du noyau :
```
loglevel=3
slab_nomerge
init_on_alloc=1
init_on_free=1
mitigations=auto,nosmt
```