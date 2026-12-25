# Environnement de bureau ([retour](../INSTALL.md))

Par défaut, Arch est en CLI uniquement, pour avoir un environnement de bureau graphique, il faut alors installer tous les éléments nécessaires.

KDE Plasma, en plus d'être adapté pour le gaming, permet d'installer tout le nécessaire en un seul paquet.

Par défaut, KDE Plasma utilise Wayland, mais il est possible d'utiliser Xorg en installant le serveur graphique et tout le nécessaire.

> [!IMPORTANT]
> À partir de la version 6.8, KDE Plasma abandonnera la prise en charge de Xorg (X11).

## Personnaliser l'écran de boot :

Par défaut, lors du démarrage de l'OS, Arch affiche les boot logs. Pour pouvoir le remplacer avec un splash (animation de démarrage) personnalisé, on peut utiliser Plymouth.

> [!NOTE]
> Même si Plymouth est activé, vous pourrez toujours accéder aux logs de démarrage avec la touche "echap".

Téléchargement de Plymouth :
```
pacman -S plymouth
```

Configuration de /etc/mkinitcpio.conf :
```
modules=(amdgpu)

...

hooks=(... kms plymouth ...)
```

Paramètres du noyau (à ajouter dans les entrées du bootloader):
```
quiet splash amdgpu.modeset=1
```

> [!CAUTION]
> Les deux étapes précédentes sont à adapter en fonction de la carte graphique que vous utilisez (NVidia, Intel ou AMD).

Régénération des images initramfs :
```
sudo mkinitcpio -P
```

Pour installer un thème, il suffit d'extraire le contenu de l'archive dans :
```
/usr/share/plymouth/themes
```

Puis d'activer le thème par défaut :
```
sudo plymouth-set-default-theme -R <nom du thème>
```

## Installation de KDE Plasma : 

Installation de KDE Plasma :
```
sudo pacman -S plasma
```

Activation du display manager :
```
sudo systemctl enable --now sddm
```

Installation des logiciels systèmes :
```
sudo pacman -S dolphin konsole kjournald kalk kclock sweeper partitionmanager spectacle kfind kwalletmanager kinfocenter kmenuedit kweather filelight
```

## Configurations de KDE Plasma:

### Passer SDDM en Azerty :

Pour passer SDDM en Azerty, on commence par exécuter la commande suivante :
```
sudo localectl set-x11-keymap fr
``` 

Puis on configure ```/etc/sddm.conf``` de la manière suivante :
``` 
[General]
InputMethod=

[Keyboard]
Layout=fr
``` 

### Activer numlock par défaut :

Pour activer numlock sur le bureau et sur l'authentification, il faut d'abord privilégier SDDM à Plasma Login Manager, puis il faut configurer /etc/sddm.conf :
```
[General]
...
Numlock=on
```

Puis dans "Configuration du système" :
```
Entrées & Sorties > Clavier > Verrouillage numérique au démarrage : Activer > Appliquer
```

> [!IMPORTANT]
> Pour que cela fonctionne, il faut que le service "Démons du clavier" soit activé et démarré. Pour vérifier si c'est le cas, il faut exécuter la commande : ```kcmshell6 kcm_kded```.

### Désactivation du verrouillage automatique lors de la mise en veille :

Depuis le logiciel "Configuration du système" :
```
Système > Système de gestion de l'énergie

# Pour "Sur secteur", "Sur batterie" et "Sur batterie faible" :

Lorsque inactif > Ne rien faire

Sécurité & Confidentialité > Verouillage de l'écran > Verrouiller l'écran 
automatiquement > Jamais > Décocher "Verrouiller après une sortie de veille"
```

## Sandbox :

Par défaut, lorsqu'un logiciel installé depuis les dépôts officiels avec pacman est exécuté, celui-ci s'exécute avec les permissions de l'utilisateur qui l'a lancé. Un logiciel compromis peut alors accéder aux ressources auxquelles cet utilisateur a lui-même accès.

L'utilisation d'une sandbox permet d'isoler davantage le logiciel en contrôlant les ressources du système auxquelles il peut accéder, ajoutant ainsi une couche de protection.

> [!WARNING]
> Une sandbox n'est pas infaillible. Sa protection dépend de sa configuration et des mécanismes d'isolation utilisés. Une vulnérabilité permettant de contourner la sandbox peut compromettre cette isolation.
>
> De plus, la sandbox ne protège que les processus qui y sont effectivement confinés. Par exemple, si un fichier ou un script malveillant est téléchargé depuis un navigateur exécuté dans une sandbox, puis exécuté manuellement en dehors de celle-ci, il ne sera pas soumis aux restrictions de la sandbox du navigateur.
>
> Une sandbox vise donc à limiter les actions et les ressources accessibles au logiciel exécuté, y compris lorsqu'il est compromis.

Dès lors, il faut déterminer quand utiliser une sandbox pour un logiciel. Pour cela, il suffit de se poser trois questions :
- Est-ce que le logiciel peut être amené à exécuter du code malveillant ou traiter du contenu non fiable ?
- Quelle est la probabilité pour que cela arrive (dépend de notre utilisation) ?
- Quel impacte cela aurait si ce logiciel était compromis ?

Comme solution de sandboxing, j'ai retenu Flatpak :

```
sudo pacman -S flatpak
```

Utiliser Flatpak présente plusieurs avantages :

- Il s'agit d'un gestionnaire de paquets qui utilise notamment Bubblewrap (bwrap) pour isoler les applications installées. Chaque application Flatpak s'exécute ainsi dans une sandbox dont les permissions déterminent les ressources du système auxquelles elle peut accéder.
- Avec KDE Plasma, Flatpak peut être intégré à Discover grâce à son backend Flatpak, ce qui facilite notamment l'installation et la mise à jour des applications.
- Bubblewrap peut également être utilisé indépendamment de Flatpak. Il est donc possible de créer ses propres wrappers utilisant bwrap pour exécuter dans une sandbox certains logiciels installés autrement, par exemple avec pacman ou compilés manuellement.

Lors de l'installation d'applications à travers Flatpak depuis Flathub, il est préférable de vérifier si l'application possède le statut "Vérifiée".

Ce statut indique que Flathub a pu vérifier que l'application est publiée par son développeur d'origine ou par une partie autorisée, notamment grâce à la vérification de la propriété de son identifiant d'application.

Exemples d'applications validées :
- Obsidian :
![Page flathub pour Obsidian.](../Images/flathub-obsidian.png)
- Mozilla Firefox :
![Page flathub pour Firefox.](../Images/flathub-firefox.png)
- Konsole :
![Page flathub pour Konsole.](../Images/flathub-konsole.png)

Exemples d'applications non validées :
- VLC :
![Page flathub pour VLC.](../Images/flathub-vlc.png)
- Deluge :
![Page flathub pour Deluge.](../Images/flathub-deluge.png)

Lorsqu'un logiciel n'est pas disponible via Flatpak (du moins pas de manière officielle), il est possible de développer soi-même un wrapper Bubblewrap pour isoler un logiciel installé depuis n'importe quelle autre source.

Mais pour cela, il faut d'abord comprendre le fonctionnement de Bubblewrap :

Par défaut, en exécutant la commande suivante :
```
bwrap <commande>
```

Un nouveau namespace de montage est créé, permettant au processus exécuté de disposer d'une vue du système de fichiers distincte de celle de l'hôte (par défaut elle est vide). Toutefois, les autres ressources du processus, comme les variables d’environnement, les processus visibles ou le réseau, ne sont pas nécessairement isolées : leur isolation dépend des options utilisées avec bwrap.

Pour pouvoir gérer l'isolation, il suffit d'utiliser les options suivantes :

- Créer une nouvelle session pour le processus, afin de séparer ce dernier et la session du processus parent. Ce qui permet entre autre d'éviter l'injection d'entrée dans le terminal extérieur (TIOCSTI) : ```--new-session```.

- Retirer toutes les capacités Linux (capabilities), correspondant à des privilèges spécifiques accordés au processus sandboxé : ```--cap-drop ALL```.

- Vider les variables d'environnement du processus sandboxé (par défaut, celles-ci sont héritées du processus parent) : ```--clearenv```.

- Créer un nouvel espace de noms PID, isolant la visibilité et la numérotation des processus de ceux de l'hôte : ```--unshare-pid```.

- Créer un nouvel espace de noms utilisateur, isolant les identifiants utilisateurs (UID), les identifiants de groupes (GID) et les capacités Linux de ceux de l'hôte : ```--unshare-user```.

- Empêcher le processus sandboxé de créer de nouveaux espaces de noms utilisateur (user namespaces) : ```--disable-userns```.

- Séparer la configuration réseau du processus sandboxé de l'hôte : ```--unshare-net```.

- Créer un nouvel espace de noms IPC, isolant certaines ressources de communication interprocessus (mémoire partagée, sémaphores, files de messages) de celles de l'hôte : ```--unshare-ipc```.

- Créer un nouvel espace de noms UTS, isolant le nom d'hôte (hostname) et le nom de domaine NIS du processus sandboxé de ceux de l'hôte : ```--unshare-uts```.

- Créer un nouvel espace de noms Cgroup, isolant la vue de la hiérarchie des groupes de contrôle (cgroups) du processus sandboxé de celle de l'hôte : ```--unshare-cgroup```.

Pour choisir les options, tout dépend de ce dont le logiciel a besoin pour fonctionner. Par exemple, pour un logiciel qui nécessite Internet pour fonctionner, il ne vaut mieux pas utiliser l'option ```--unshare-net```.

> [!TIP]
> Il vaut mieux mettre toutes les options dans un premier temps, puis retirer, une à une, les options empêchant le fonctionnement du logiciel.

Ensuite, il faut pouvoir recréer l'environnement du logiciel pour qu'il puisse s'exécuter correctement.

Pour manipuler l'environnement sandboxé :

- Création des répertoires de base (propres à l'environnement sandboxé, donc séparés de l'hôte) : ```--proc /proc```, 
```--tmpfs /tmp``` et ```--dev /dev```.

- Création de variables d'environnement propres à la sandbox :  ```--setenv <nom> <valeur>```

- Montage d'un répertoire ou d'un fichier du système de fichiers de l'hôte dans le namespace de la sandbox : ```--bind <chemin hôte> <chemin destination namespace>```.

- Montage d'un répertoire ou d'un fichier du système de fichiers de l'hôte dans le namespace de la sandbox en lecture seule : ```--ro-bind <chemin hôte> <chemin destination namespace>```.

- Création d'un lien symbolique dans le namespace : ```--symlink <source> <destination>```.

- Création d'un répertoire dans le namespace : ```--dir <destination>```.

- Attribuer des permissions : ```--perms <permission (Octal)> <option cible (Exemples : --dir, ...)>```.

> [!TIP]
> Pour pouvoir naviguer dans l'environnement sandboxé à travers un terminal, vous pouvez remplacer la commande exécutée avec bwrap par : ```/usr/bin/script -q -c /usr/bin/bash /dev/null```.

Pour pouvoir recréer l'environnement d'exécution, il faut déterminer ce dont le logiciel a besoin :
- Pour déterminer les bibliothèques partagées nécessaires à l'exécution d'un binaire : ```ldd </chemin/vers/binaire>```.

- Pour déterminer l'interpréteur d'un binaire : ```file </chemin/vers/binaire>```.

- Pour déterminer le chemin d'un binaire : ```which <commande>```.

- Pour déterminer le chemin absolu d'un lien symbolique : ```readlink -f </chemin/vers/lien/symbolique>```.

- Pour déterminer quelles ressources/fichiers sont utilisés : ```strace -f -yy -o <chemin/fichier/log> <commande>``` (Quelques options pratiques (à utiliser avec ```-e trace=[...], [...]```) : ```%file```, ```%network```, ```ioctl```, ...) et ```grep -E '/bus|/.X11-unix|/wayland-|/pulse/native|pipewire-|/dev/dri' </chemin/fichier/log>```.

- Pour analyser les communications via D-Bus : ```busctl <--user|--system> <monitor|list>```.

> [!IMPORTANT]
> Pour utiliser certaines commandes comme ```strace``` ou ```which```, il faudra penser à les installer.

Quelques ressources utilisées par les logiciels avec interface graphique :

- Compositeur Wayland :

    Options à ajouter pour la commande bwrap :
    ```
    --tmpfs "$XDG_RUNTIME_DIR"
    --setenv WAYLAND_DISPLAY "$WAYLAND_DISPLAY" 
    --ro-bind "$XDG_RUNTIME_DIR/$WAYLAND_DISPLAY" "$XDG_RUNTIME_DIR/$WAYLAND_DISPLAY"
    ```

- D-Bus (avec proxy) :

    Création du répertoire qui va contenir les sockets des proxys D-Bus :
    ```
    mkdir $XDG_RUNTIME_DIR/xdg-dbus-proxy
    ```

    Création du socket :
    ```
    xdg-dbus-proxy \
    "$DBUS_SESSION_BUS_ADDRESS" \
    "$XDG_RUNTIME_DIR/xdg-dbus-proxy/<nom du fichier (socket)>" \
    --filter \
    --log \
    --own=<nom MPRIS>
    ```
    
    Options à ajouter pour la commande bwrap :
    ```
    --setenv DBUS_SESSION_BUS_ADDRESS unix:path="$XDG_RUNTIME_DIR"/bus 
    --bind "$XDG_RUNTIME_DIR"/xdg-dbus-proxy/<nom du fichier (socket)> "$XDG_RUNTIME_DIR"/bus
    ```

- Serveur X :

    Options à ajouter pour la commande bwrap :
    ```
    --setenv DISPLAY "$DISPLAY" 
    --ro-bind /tmp/.X11-unix /tmp/.X11-unix
    ```

- Pulseaudio/PipeWire : 

    Options à ajouter pour la commande bwrap :
    ```
    --ro-bind "$XDG_RUNTIME_DIR/pulse/native" "$XDG_RUNTIME_DIR/pulse/native"
    --ro-bind-try ~/.config/pulse/cookie ~/.config/pulse/cookie
    --ro-bind-try "$XDG_RUNTIME_DIR/pipewire-0" "$XDG_RUNTIME_DIR/pipewire-0"
    ```

- GPU :

    Options à ajouter pour la commande bwrap :
    ```
    --dev-bind /dev/dri /dev/dri 
    --ro-bind /sys /sys
    ```

Les logiciels avec interface graphique peuvent nécessiter de partager certaines variables d'environnement de l'hôte :
```
--setenv HOME "$HOME" 
--setenv PATH "$PATH" 
--setenv LANG "$LANG" 
--setenv TERM "$TERM" 
--setenv XDG_RUNTIME_DIR "$XDG_RUNTIME_DIR" 
--setenv XDG_SESSION_TYPE "$XDG_SESSION_TYPE"
```

> [!NOTE]
> Bubblewrap est un outil complexe, la gestion de la sandbox dépend du processus que vous tentez d'exécuter. Si vous souhaitez avoir plus d'informations, vous pouvez consulter les sources qui m'ont permis de construire cette documentation : [Documentation officiel d'Arch sur Bwrap](https://man.archlinux.org/man/extra/bubblewrap/bwrap.1.en), [Journal de Moonz sur Bwrap (1)](https://linuxfr.org/users/moonz/journaux/sandboxer-des-applications-avec-bubblewrap-1-3-un-shell-basique) et [Journal de Moonz sur Bwrap (2)](https://linuxfr.org/users/moonz/journaux/sandboxer-des-applications-avec-bubblewrap-2-3-applications-de-bureau).