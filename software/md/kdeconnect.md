# KDE Connect ([retour](../SOFTWARE.md))

Il s'agit d'un logiciel permettant de connecter des appareils entre eux, son principal intérêt est de connecter votre téléphone à votre PC, à la manière du logiciel "Mobile connecté" sous Windows.

> [!IMPORTANT]
> Il y a plus de fonctionnalités avec un appareil sous Android qu'iOS.

## Installation :

### Installation des prérequis et de KDE Connect :  
```
sudo pacman -S net-tools kdeconnect qt6-declarative qt6-wayland kirigami qqc2-desktop-style kcmutils tcpdump nmap
```

### Activation et démarrage du service avahi (mDNS) :
```
sudo systemctl enable avahi-daemon
sudo systemctl start avahi-daemon
```

### Redémarrage et configuration de kdeconnectd :
```
killall kdeconnectd
rm -rf ~/.config/kdeconnect
rm -rf ~/.local/share/kdeconnect
rm -rf ~/.cache/kdeconnect*

mkdir -p ~/.config/kdeconnect
chmod 700 ~/.config/kdeconnect

sudo setcap cap_net_admin+eip /usr/bin/kdeconnectd
```

### Ban de votre appareil par Fail2Ban :

Il faut savoir que KDE Connect peut faire énormément de requêtes, il se peut que votre appareil ait été banni par Fail2Ban si vous l'avez installé. Il faut donc débannir manuellement votre appareil :
```
sudo fail2ban-client unban <ip de votre appareil>
```

Autorisation des ports utilisés par KDE Connect via le par-feu :
```
sudo ufw allow from 192.168.1.0/24 to any port 1714:1764 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 1714:1764 proto udp
sudo ufw reload
```

Modification de la configuration de Fail2Ban (/etc/fail2ban/jail.local) :
```
[DEFAULT]
...
ignoreip = ... 192.168.1.0/24
```

### Redémarrage du daemon de KDE Connect :
```
QT_LOGGING_RULES="kdeconnect*=true" kdeconnectd --replace
```