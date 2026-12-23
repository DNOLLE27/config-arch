# Solutions de sécurité ([retour](../INSTALL.md))

Contrairement aux outils d'audit, il s'agit cette fois-ci de solutions de sécurité actives, agissant chacune sur différents niveaux (réseau, local, ...).

Ce README a été réalisé grâce à de nombreuses recherches sur Internet (vidéos, articles, ...), la [documentation d'Arch](https://wiki.archlinux.org/title/Security) et aux recommandations de Lynis.

## Installation d'un pare-feu :

Par défaut, aucun pare-feu n'est installé, il faut donc en installer un et le configurer.

Téléchargement de UFW :
```
pacman -S ufw
```

Activation et lancement du service :
```
systemctl enable --now ufw
```

Règles du parfeu :
```
ufw limit 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw default deny incoming
ufw default allow outgoing

ufw enable
```

> [!WARNING]
> Toute connexions entrantes, en dehors des protocoles HTTP, HTTPS et SSH, seront automatiquement bloqués. En fonction des logiciels/jeux, il faudra alors autoriser le port, en fonction du protocole de communication (TCP/UDP).

## Installation de Fail2Ban :

Il s'agit d'un service qui va analyser les logs d'autres services (HTTP, SSH, ...), afin de détecter des comportements anormaux et de réaliser un ban IP.

Ce service est surtout pratique dans le cadre où vous souhaiterez réaliser de l'hébergement.

Téléchargement de fail2ban :
```
pacman -S fail2ban
```

Configuration de /etc/fail2ban/jail.local :
```
[DEFAULT]
banaction = ufw
banaction_allports = ufw[type=allports]
ignoreip = 127.0.0.1/8 ::1
bantime = 3600
findtime = 600
maxretry = 5

[ufw]
enabled = true
filter = ufw.aggressive
action = ufw[type=allports]
backend = systemd
journalmatch = _TRANSPORT=kernel
maxretry = 5
bantime = 3600

[sshd]
enabled = true
backend = systemd
filter = sshd
mode = normal
port = 22
protocol = tcp
maxretry = 3
bantime = -1
```

Configuration de /etc/fail2ban/filter.d/ufw.aggressive.conf :
```
[Definition]
failregex = ^.*\[UFW BLOCK\].*SRC=<HOST> DST=.*$
ignoreregex = 
```

Activation et lancement du service :
```
systemctl enable --now fail2ban
```

## Installation d'AppArmor :

AppArmor est un service implémentant le système Mandatory Access Control (MAC). 

Le principe est que nous allons avoir des profils pour chaque programme, qui vont permettre de limiter l'accès aux ressources du système de manière plus restreinte que le système par défaut sur Linux : Discretionary Access Control (DAC).

> [!IMPORTANT]
> Il ne s'agit pas d'un système qui va complétement remplacer le DAC, mais plutôt ajouter une couche de sécurité par-dessus.

Installation d'AppArmor :
```
pacman -S apparmor python-notify2 python-psutil tk
```

Modification du boot loader :
```
# Ajouter dans les options du noyau :
lsm=landlock,lockdown,yama,integrity,apparmor,bpf 
apparmor=1 
security=apparmor 
audit=1
```

Activation du service AppArmor :
```
systemctl enable --now apparmor
```

Activation du service auditd :
```
systemctl enable --now auditd
```

Création du groupe "audit" et ajout de votre compte utilisateur dans ce groupe :
```
groupadd -r audit
gpasswd -a $USER audit
```

Modification de /etc/audit/auditd.conf :
```
log_group = audit
```

Modification de /etc/tmpfiles.d/audit.conf :
```
z /var/log/audit 750 root audit - -
```

Attribution de règles par défaut pour auditd (```/etc/audit/rules.d/hardening.rules```) :
```
# Comptes
-a always,exit -F path=/etc/passwd -F perm=wa -F key=identity
-a always,exit -F path=/etc/shadow -F perm=wa -F key=identity
-a always,exit -F path=/etc/group -F perm=wa -F key=identity
-a always,exit -F path=/etc/gshadow -F perm=wa -F key=identity

# Sudo
-a always,exit -F path=/etc/sudoers -F perm=wa -F key=sudo
-a always,exit -F dir=/etc/sudoers.d/ -F perm=wa -F key=sudo

# PAM
-a always,exit -F dir=/etc/pam.d/ -F perm=wa -F key=pam

# Audit
-a always,exit -F dir=/var/log/audit/ -F perm=wa -F key=auditlog

# Hostname
-a always,exit -F path=/etc/hostname -F perm=wa -F key=hostname
-a always,exit -F path=/etc/hosts -F perm=wa -F key=hostname

# Modules noyau
-a always,exit -F dir=/usr/lib/modules/ -F perm=wa -F key=modules
```

Réactualisation des règles prises en compte par Audit :
```
augenrules --load
auditctl -l
```

Création du fichier ~/.config/autostart/apparmor-notify.desktop :

Au besoin, il faut créer le répertoire "autostart" :
```
mkdir -p ~/.config/autostart
```

Puis créer le fichier "apparmor-notify.desktop" :
```
[Desktop Entry]
Type=Application
Name=AppArmor Notify
Comment=Receive on-screen notifications of AppArmor denials
TryExec=aa-notify
Exec=aa-notify -p -s 1 -w 10 -f /var/log/audit/audit.log
StartupNotify=false
NoDisplay=true
```

## Installation d'USBGuard :

Il s'agit d'un service permettant de bloquer les supports USB non reconnu, branché sur le système. Il se base sur une whitelist, que l'on devra mettre à jour pour autoriser de nouveau support.

> [!WARNING]
> Lorsque vous arriverez à l'étape d'activation et de démarrage du service, il faudra au préalable générer la liste de tous les supports présents sur le système. Sinon, cela peut bloquer le clavier, la souris et la carte Bluetooth.

### Installation :

Téléchargement d'USBGuard :
```
pacman -S usbguard usbutils
```

Configuration de /etc/usbguard/usbguard-daemon.conf :
```
IPCAllowedUsers=<username1> <username2> ...
```

Activation du service :
```
systemctl enable --now usbguard
```

### Utilisation :

Autoriser un appareil USB de manière temporaire :
```
# Lister les appareils USB actuellement connectés (permet d'obtenir leur id) :
lsusb

# Autoriser un appareil :
usbguard allow-device <ID>
```

Autoriser un appareil USB de manière persistante :
```
usbguard generate-policy > ./rules.conf
mv ./rules.conf /etc/usbguard/
chmod 600 /etc/usbguard/rules.conf
```

## Configuration DNS-over-HTTPS :

Les systèmes Unix utilisent généralement une configuration du résolveur DNS située dans le fichier /etc/resolv.conf, permettant ainsi de définir les serveurs DNS à utiliser.

Dans une configuration classique, soit un service peut automatiquement alimenter ce fichier (par exemple NetworkManager à partir des informations obtenues via DHCP), soit il peut être configuré manuellement, en renseignant les adresses IP des serveurs DNS à utiliser.

Le problème de cette configuration classique est que les requêtes DNS ne sont pas chiffrées : elles transitent en clair sur le réseau. Un attaquant en position d'intercepter le trafic (Man-in-the-Middle) peut donc observer les requêtes DNS émises par le système et, dans certaines conditions, tenter de falsifier les réponses (DNS spoofing).

Il existe notamment deux solutions permettant de chiffrer le transport des requêtes DNS : DNS-over-TLS (DoT) et DNS-over-HTTPS (DoH).

Dans les deux cas, le principe est similaire : les communications DNS sont protégées à l'aide de TLS.

La différence réside principalement dans la manière dont les requêtes DNS sont transportées. Dans le cas de DoT, elles sont transportées via une connexion TLS utilisant par défaut le port TCP 853. Le problème est que, si ce port est bloqué sur le réseau, il devient impossible d'utiliser directement le résolveur DNS via cette configuration DoT.

Dans le cas de DoH, les requêtes DNS sont transportées via HTTPS, généralement sur le port 443. Elles utilisent donc le même port que le trafic Web HTTPS. Il devient ainsi difficile de bloquer DoH en bloquant simplement le port 443 sans bloquer également une grande partie de la navigation Web sécurisée.

De ce fait, ces deux solutions permettent d'assurer la confidentialité des communications DNS effectuées par votre système. Un autre élément à prendre en compte est l'utilisation de DNSSEC, permettant de vérifier l'authenticité et l'intégrité des données DNS reçues et ainsi de s'assurer qu'une réponse DNS protégée par DNSSEC n'a pas été falsifiée.

En temps normal, cette validation peut être effectuée par un résolveur DNS qui prend en charge DNSSEC. Cependant, il peut être intéressant d'effectuer cette validation directement sur son propre système, afin de ne pas dépendre uniquement de la validation effectuée par le résolveur DNS distant.

Nous configurons comme serveur DNS le résolveur Cloudflare Security (Malware Blocking Only), qui permet notamment de filtrer les domaines identifiés comme malveillants.

> [!WARNING]
> DNSSEC ne protège que les zones DNS qui sont correctement signées et pour lesquelles une chaîne de confiance DNSSEC peut être établie. Une zone légitimement non signée sera considérée comme insecure : sa réponse DNS pourra tout de même être acceptée, mais elle ne bénéficiera pas de l'authentification fournie par DNSSEC. 
>
> En revanche, lorsqu'une zone est censée être protégée par DNSSEC mais que sa validation échoue (bogus), le résolveur validant doit rejeter la réponse.

> [!IMPORTANT]
> Le DoH sera utilisé pour les requêtes DNS provenant des logiciels qui utilisent la configuration DNS du système (```/etc/resolv.conf```).
>
> Certains logiciels peuvent toutefois embarquer leur propre résolveur DNS ou leur propre mécanisme de DNS chiffré (par exemple Firefox). Ils peuvent alors contourner la configuration DNS du système. Il est néanmoins généralement possible de les configurer afin qu'ils utilisent le résolveur DNS du système.

### Tester si votre système prend en charge l'IPv6 :

Avant de continuer la configuration du DoH, il faut vérifier si l'IPv6 est bien pris en charge par votre système et si vous pouvez communiquer sur Internet avec ce protocole.

Cela va permettre de déterminer si vous pouvez réaliser une configuration IPv4 + IPv6 ou IPv4 uniquement.

Pour vérifier la prise en charge et l'activation de l'IPv6 au niveau du noyau :
```
sysctl net.ipv6.conf.all.disable_ipv6
sysctl net.ipv6.conf.default.disable_ipv6
sysctl net.ipv6.conf.<interface>.disable_ipv6
```

Si la valeur de ces trois paramètres est ```0```, alors l'IPv6 n'est pas désactivé au niveau du système et de l'interface concernée.

Il faut ensuite vérifier si une adresse IPv6 globale est attribuée à votre interface, c'est-à-dire une adresse qui n'est notamment pas une adresse link-local (commençant généralement par ```fe80::```) :
```
ip -6 addr
```

Il faut également vérifier que vous disposez d'une route IPv6 par défaut (```default via```) :
```
ip -6 route 
```

Enfin, le test le plus décisif consiste à vérifier si vous pouvez communiquer avec une adresse IPv6 accessible depuis Internet :
```
ping -6 -c 4 2606:4700:4700::1112
```

### Installation et configuration de dnscrypt-proxy :

Il s'agit du service qui va permettre l'utilisation du DoH et qui va contenir la configuration des serveurs DNS à interroger.

Installation :
```
pacman -S dnscrypt-proxy
```

Configuration de ```/etc/dnscrypt-proxy/dnscrypt-proxy.toml``` (IPv4) :
```
listen_addresses = ['127.0.0.1:5300']

server_names = ['cloudflare-security']

ipv4_servers = true
ipv6_servers = false

dnscrypt_servers = false
doh_servers = true
odoh_servers = false
```

Configuration de ```/etc/dnscrypt-proxy/dnscrypt-proxy.toml``` (IPv6) :
```
# Il faut reprendre la configuration précédente en apportant les modifications suivantes :

listen_addresses = [... , '[::1]:5300']

server_names = [... , 'cloudflare-security-ipv6']

ipv6_servers = true
```

Activation et lancement du service :
```
sudo systemctl enable --now dnscrypt-proxy
```

### Installation et configuration de unbound :

Il s'agit du service qui va permettre la validation DNSSEC côté système.

Installation :
```
sudo pacman -S unbound
```

Configuration de ```/etc/unbound/unbound.conf``` (IPv4) :
```
server:
    interface: 127.0.0.1
    port: 53

    do-ip4: yes
    do-ip6: no

    do-not-query-localhost: no

    trust-anchor-file: "/etc/unbound/trusted-key.key"

forward-zone:
    name: "."
    forward-addr: 127.0.0.1@5300
```

Configuration de ```/etc/unbound/unbound.conf``` (IPv6) :
```
# Il faut reprendre la configuration précédente en apportant les modifications suivantes :

server:
    ...
    interface: ::1
    ...
    do-ip6: yes
    ...

forward-zone:
    ...
    forward-addr: ::1@5300
```

Activation et lancement du service :
```
sudo systemctl enable --now unbound
```

### Configuration du résolveur DNS système :

Il faut savoir que NetworkManager remplit automatiquement le fichier de configuration du résolveur (```/etc/resolv.conf```), il faut alors empécher que celui-ci le fasse.

Pour cela, il faut configurer le fichier ```/etc/NetworkManager/conf.d/dns.conf``` de la manière suivante :
```
[main]
dns=none
```

Puis de relancer le service :
```
sudo systemctl restart NetworkManager
```

Enfin, on supprime le fichier de configuration du resolveur :
```
sudo rm -f /etc/resolv.conf
```

Et de le recréer de la manière suivante :
```
nameserver 127.0.0.1
options edns0 trust-ad
```

Pour prendre en compte l'IPv6, il suffit d'ajouter la ligne suivante au fichier de configuration du résolveur :
```
...
nameserver ::1
...
```

### Tests :

Pour tester la validation DNSSEC :

\- Cas DNSSEC valide : 
```
dig test.dnscheck.tools
```

Vous devez obtenir en status : ```NOERROR``` et dans les flags : ```ad```.

![Résultat 1 pour le test valide.](../Images/test-dnssec-valide-1.png)

```
unbound-host -vDr -t A test.dnscheck.tools
```

Vous devez obtenir en status : ```secure```.

![Résultat 2 pour le test valide.](../Images/test-dnssec-valide-2.png)

\- Cas DNSSEC non valide :
```
dig badsig.test.dnscheck.tools
```

Vous devez obtenir en status : ```SERVFAIL```.

![Résultat 1 pour le test invalide.](../Images/test-dnssec-non-valide-1.png)

```
unbound-host -vDr -t A badsig.test.dnscheck.tools
```

Vous devez obtenir en status : 
```
BOGUS (security failure)
validation failure ... signature crypto failed
```

![Résultat 2 pour le test invalide.](../Images/test-dnssec-non-valide-2.png)

Pour tester le filtre du DNS Cloudflare :
```
dig malware.testcategory.com
```

Vous devez obtenir dans la section réponse : ```malware.testcategory.com. ... IN A 0.0.0.0```.

![Résultat 1 pour le test du filtre Cloudflare.](../Images/test-cloudflare-filter-1.png)

```
unbound-host -vDr -t A malware.testcategory.com
```

Vous devez obtenir en status : ```insecure```.

![Résultat 2 pour le test du filtre Cloudflare.](../Images/test-cloudflare-filter-2.png)
