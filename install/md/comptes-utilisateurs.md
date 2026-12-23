# Comptes utilisateurs ([retour](../INSTALL.md))

L'objectif ici est de répertorier les configurations et bonnes pratiques par rapport aux comptes utilisateur du système. On voit alors comment renforcer la pile d'authentification PAM, l'algorithme de hachage des mots de passe, l'accès aux comptes, ...

Ce README a été réalisé grâce à de nombreuses recherches sur Internet (vidéos, articles, ...), la [documentation d'Arch](https://wiki.archlinux.org/title/Security) et aux recommandations de Lynis.

Voici ma politique de sécurité, en termes de permissions des fichiers/répertoires :
- Utilisateur propriétaire : accès complet (7).
- Groupe propriétaire : en lecture et exécution/exploration uniquement (5).
- Les autres : aucun accès (0).

## Définitions du nombre de tours de l'algorithme de hash pour les mots de passe :

Les « rounds » définissent le nombre d'itérations que va effectuer l'algorithme de hash, pour rendre ce dernier plus long et le mot de passe plus difficile à déchiffrer.

On commence par définir l'algorithme de hash à utiliser pour les mots de passe :
```
# /etc/login.defs :
...
ENCRYPT_METHOD YESCRYPT

# /etc/pam.d/system-auth
...
password required pam_unix.so ... yescrypt
```

Puis on vient définir les rounds :
```
# /etc/login.defs :
...
YESCRYPT_COST_FACTOR 8

# /etc/pam.d/system-auth
...
password required pam_unix.so ... rounds=8
```

> [!NOTE]
> Il se peut qu'avec un audit Lynis, la recommandation (AUTH-9230) soit toujours présente dans votre rapport. Cela est dû au fait que Lynis recherche la configuration pour les algorithmes SHA (256 et 512) et non YESCRYPT.
>
> Une fois la configuration réalisée, vous pourrez alors ignorer la recommandation.

## Définition de la durée d'un mot de passe :

L'objectif est de configurer une durée de vie pour les mots de passe des comptes utilisateur de votre système. Cela permet de forcer les utilisateurs à changer leur mot de passe régulièrement.

Il suffit d'éditer le fichier ```/etc/login.defs``` de la manière suivante :
```
PASS_MAX_DAYS   365
PASS_WARN_AGE   14
```

Et pour appliquer les règles précédentes à un compte utilisateur spécifique :
```
chage -M 365 -W 14 <username>
```

> [!NOTE]
> A l'origine, il y avait trois paramètres à définir (PASS_MAX_DAYS, PASS_WARN_AGE et PASS_MIN_DAYS), qui correspondait chacun à une recommandation Lynis distincte.
>
> Sauf que PASS_MIN_DAYS à disparu, mais sa recommandation existe toujours, vous pouvez l'ignorer.

## Définition de l'UMASK :

L'UMASK permet de définir les droits par défaut attribués lors de la création d'un nouveau fichier ou répertoire.

La politique que j'ai choisi pour l'UMASK est :
- Pour le propriétaire : tout les droits sur le répertoire/fichier (0).
- Pour les membres du groupe : uniquement le droit de lecture et d'exécution/d'exploration mais pas de modification (2).
- Pour les autres : aucun droit (7).

Pour définir l'UMASK :
```
# /etc/login.defs
...
UMASK           027

# /etc/pam.d/system-login
...
session optional pam_umask.so ... umask=027

# /etc/systemd/system/user@.service.d/override.conf :
[Service]
UMask=0027
```

## Renforcement de la politique PAM pour les mots de passes :

Il est possible de définir des règles sur la forme du mot de passe (longueur, présence obligatoire d'une majuscule, d'une minuscule, d'un chiffre, d'un caractère spécial, ...), forçant ainsi les utilisateurs à utiliser des mots de passe robustes.

Installation du paquet libpwquality :
```
pacman -S libpwquality
```

Modification de /etc/pam.d/system-auth :
```
#%PAM-1.0
...
password   required        	           pam_pwquality.so     retry=2 minlen=10 difok=6 dcredit=-1 ucredit=-1 ocredit=-1 lcredit=-1 [badwords=myservice mydomain] enforce_for_root
password   required                    pam_unix.so          use_authtok ...
...
```

Le fichier /etc/pam.d/passwd doit ressembler à :
```
#%PAM-1.0
auth            include         system-auth
account         include         system-auth
password        include         system-auth
```

## Interdire l'utilisation de mot de passe vide :

Par défaut, il est possible de saisir un mot de passe vide pour un compte utilisateur.

Pour le désactiver, il suffit de retirer ```nullok``` dans /etc/pad.d/system-auth.

>[!NOTE]
> Pour s'assurer qu'il n'est pas présent dans les autres fichier :
> ```
> grep -Rni nullok /etc/pam.d 
> ```

## Autoriser uniquement les utilisateurs du groupe "wheel" à utiliser la commande "su" :

Les commandes ```su``` et ```su -l``` permettent de changer d'utilisateur (switch user), soit en conservant en grande partie l'environnement de l'utilisateur précédent, soit en initialisant un environnement de connexion correspondant à l'utilisateur cible.

Configuration de /etc/pam.d/su et /etc/pam.d/su-l :
```
# Décomenter la ligne : 
auth required pam_wheel.so use_uid
```

## Contrôler l'accès aux comptes utilisateurs :

Par défaut, il est possibles de ce connecter avec un compte utilisateur existant sur le système en local et en ligne à travers telnet ou ssh.

Pour empêcher l'accès à ces comptes en ligne, il suffit de modifier le fichier ```/etc/security/access.conf``` de la manière suivante :
```
# Autoriser un compte uniquement en local :
+:<username>:LOCAL

# Par défaut, on désactive tous les comptes (en local et en ligne) :
-:ALL:ALL
```

## Verrouillage temporaire des comptes utilisateurs :

Lorsque vous vous trompez trop de fois (3 fois par défaut) lors de la saisie du mot de passe au démarrage du système ou à distance, votre compte est verrouillé pendant un certain temps (10 minutes par défaut).

Sauf que, par défaut, le fichier correspondant au verrouillage d'un utilisateur est temporaire. Si un attaquant redémarre le système, il n'aura plus de verrouillage et pourra donc retenter le mot de passe autant de fois qu'il le souhaite.

Pour pouvoir rendre les fichiers de verrouillage persistants, même après un redémarrage, il suffit d'éditer le fichier de configuration ```/etc/security/faillock.conf``` de la manière suivante :
```
dir = /var/lib/faillock

# Pour autoriser le vérouillage de root :
unlock_time = 600
even_deny_root
```

En activant la persistance des fichiers de verrouillage, il faudra créer un drop-in systemd pour polkit afin de rendre la persistance fonctionnelle :
```
systemctl edit polkit-agent-helper\@.service

# Puis saisir :
[Service]
ReadWritePaths=/var/lib/faillock
```

## Désactivation du login de l'utilisateur root :

Une bonne pratique, quelle que soit la distribution Linux, est de toujours désactiver la connexion au super-utilisateur root, afin de n'exécuter que certaines commandes avec les privilèges administrateur via la commande "sudo".

> [!IMPORTANT]
> Il vaut mieux d'utiliser la commande "sudo" à "su".

> [!NOTE]
> La commande "sudo" n'est pas installé par défaut : ```pacman -S sudo```.

Création d'un compte utilisateur :
```
useradd -m -U <username>
passwd <username>
```

Ajout du groupe "wheel" à notre nouvel utilisateur :
```
usermod -aG wheel <username>
```

Ajout du groupe "wheel" en tant que sudoers :
```
nano /etc/sudoers
```

> [!CAUTION]
> Pour éviter des problèmes de syntaxe, voir de complétement corrompre le système d'authentification/sudo, il vaut mieux utiliser la commande : ```visudo```.

Il suffit de décommenter la ligne contenant "%wheel" et de modifier la règle de l'utilisateur/groupe destinataire en "root:root".

Désactivation du login root :
```
# On commence par redémarer le système :
reboot

# Puis, après s'être connecté au nouveau compte :
sudo passwd -l root
sudo usermod -s /usr/bin/nologin root
```