# Partitionnement ([retour](../INSTALL.md))

Le partitionnement est l'une des étapes les plus importantes, car elle va permettre de définir comment le système va accueillir Arch et conditionner son fonctionnement.

Modèle de partitionnement classique :

![Partitionnement classique pour Arch.](../Images/arch-partitions-standard.png)

Nous avons 3 partitions principales :
- **Boot** : correspond à la partition où sera installé le bootloader (1G).
- **Swap** : correspond à un espace de stockage utilisé en cas de dépassement lors de l'utilisation de la mémoire RAM (au moins 4G).
- **Racine** : correspond à la partition racine du système.

Cette dernière partition peut être décomposée, d'après les recommandations Lynis, en plusieurs sous-partitions : 
- une pour la racine (tous les fichiers systèmes),
- une pour ```/var``` (tout ce qui est caches/logs),
- et une pour ```/home``` (les répertoires personnelles des utilisateurs).

Nous pouvons également chiffrer les partitions (sauf la partition Boot, puisqu'il faut qu'elle soit accessible pour le BIOS/UEFI). Il existe deux types de chiffrement de stockage :
- **Persistant** : Luks (Racine, Var, Home, ...).
- **Volatile** : dm-crypt plane (Swap).

Un autre élément intéressant à utiliser est le gestionnaire de volumes logiques LVM. Ce dernier permet de gérer les supports de stockage physiques, notamment en offrant la possibilité de les regrouper pour ne former qu'un seul espace de stockage commun. Il facilite également la gestion des volumes logiques, en offrant davantage de flexibilité que les partitions classiques.

Les principaux éléments manipulés par LVM sont les suivants :

- **PV (Physical Volume)** : définit un volume physique utilisable par LVM. Il peut, par exemple, correspondre à un disque entier ou à une partition classique spécifique.
- **VG (Volume Group)** : définit un groupe constitué d'un ou plusieurs PV. La capacité de stockage des différents PV est alors regroupée au sein d'un espace de stockage commun. Par exemple, si deux PV de 500 Go chacun sont regroupés dans un même VG, celui-ci disposera d'environ 1 To d'espace de stockage.
- **LV (Logical Volume)** : définit un volume logique créé à partir de l'espace de stockage disponible dans un VG. Un VG peut ainsi être découpé en plusieurs LV.

D'après la [documentation d'Arch](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system), nous avons deux modèles de partitionnement, incluant LVM et le chiffrement des partitions.

## Luks on LVM :

![Modèle de partitionnement Luks on LVM.](../Images/arch-partitions-luks-on-lvm.png)

Le principe est que l'on utilise LVM comme support principal pour nos partitions chiffrées.

L'avantage est que l'on conserve l'un des principaux intérêts de LVM : la possibilité de pouvoir regrouper plusieurs supports de stockage physiques.

En revanche, la configuration de ce modèle est plus complexe, car il faut prévoir un chiffrement distinct pour tous les LV existants.

Par exemple, si nous avons une partition Swap, et que nous décomposons la partition principale en Racine, Var et Home, il faut alors prévoir un chiffrement volatil pour le Swap et plusieurs chiffrements persistants pour les autres.

## LVM on Luks :

![Modèle de partitionnement LVM on Luks.](../Images/arch-partitions-lvm-on-luks.png)

Il s'agit du principe inverse du modèle de partitionnement précédent. Cette fois-ci, nous avons une partition chiffrée comme support principal pour la couche LVM.

L'avantage est que nous n'avons qu'une seule partition chiffrée à gérer, tout en conservant la flexibilité du découpage en LV de LVM.

En revanche, on perd la possibilité de regroupement des PV.

Ce modèle est à utiliser uniquement lorsque vous n'avez qu'un seul disque sur votre système.

## Choix du modèle de partitionnement :

Puisque je ne compte pas ajouter de disque à mon système, je vais partir sur le modèle LVM on Luks, avec un découpage en fonction des recommandations Lynis.

### Nettoyage du disque :

L'objectif de cette partie est de supprimer proprement toutes les données présent sur le disque, notamment la table de partitions, les entêtes Luks, ...

Si votre disque est nouveau et donc n'a jamais été utilisé, vous pouvez passer à l'étape suivante.

Pour réaliser le nettoyage du disque, tout dépend du type de celui-ci (HDD, SSD-SATA, NVMe, ...). Dans mon cas, il s'agit d'un disque SSD NVMe, nous aurons juste à interroger le contrôleur (```/dev/nvmeX```) pour réaliser le formatage.

Tout d'abord, il faut déterminer si on va réaliser le nettoyage avec la commande ```format``` ou ```sanitize```, pour cela il suffit d'exécuter la commande :
```
nvme id-ctrl /dev/nvmeX -H | grep -E 'Format |Crypto Erase|Sanitize'
```

Dans mon cas :
```
# La commande format est suportée :
Format NVM Supported

# La commande sanitize n'est pas supportée :
Overwrite Sanitize Operation Not Supported
Block Erase Sanitize Operation Not Supported
Crypto Erase Sanitize Operation Not Supported

# La commande format avec l'option -s 2 n'est pas supportée :
Crypto Erase Not Supported as part of Secure Erase
```

La seule commande que je peux exécuter est :
```
nvme format /dev/nvme0 -n 1 -s 1
```

> [!NOTE]
> Pour vérifier qu'il s'agit du bon contrôleur et du bon namespace, il faut vérifier avec les commandes : ```nvme list``` et ```nvme list-ns /dev/nvmeX```.

Pour vérifier que le nettoyage c'est bien passé, il suffit d'exécuter les commandes :
```
# Pour vérifier qu'il n'y a plus aucun FSTYPE, UUID ou partition :
lsblk -f

# Pour vérifier qu'il n'y ait plus de partition, ni de table de partitions :
fdisk -l /dev/<disque>

# Pour s'assurer qu'il n'y ait plus de signature de système de fichiers :
wipefs /dev/<disque>
```

### Création de la table GPT :
```
fdisk /dev/<disque>
g
w
```

### Création des partitions classiques :
```
cfdisk /dev/<disque>
```

Nous allons créer deux partitions :
- La partition Boot (1G).
- Le reste pour le système.

### Création de la partition chiffrée :
```
cryptsetup -v luksFormat /dev/<partition système>
cryptsetup open /dev/<partition système> cryptlvm
```

### Création de la couche LVM :
```
pvcreate /dev/mapper/cryptlvm
vgcreate PvGroup /dev/mapper/cryptlvm
```

### Création des volumes logiques :
```
lvcreate -L 4G -n swap PvGroup
lvcreate -L 100G -n var PvGroup
lvcreate -L 400G -n root PvGroup
lvcreate -l 100%FREE -n home PvGroup
lvreduce -L -256M PvGroup/home
```

### Attribution des systèmes de fichiers :
```
mkfs.fat -F 32 /dev/<partition boot>
mkfs.ext4 /dev/PvGroup/root
mkfs.ext4 /dev/PvGroup/var
mkfs.ext4 /dev/PvGroup/home
mkswap /dev/PvGroup/swap
```

### Montage des partitions sur le support d'installation :
```
mount /dev/PvGroup/root /mnt
mount --mkdir /dev/<partition boot> /mnt/boot
mount --mkdir /dev/PvGroup/var /mnt/var
mount --mkdir /dev/PvGroup/home /mnt/home
swapon /dev/PvGroup/swap
```

## Élément(s) supplémentaire(s) :

### Tester l'espace de SWAP :

Il peut être intéressant de vérifier que la configuration de votre espace de swap est bien fonctionnelle. Pour cela, il suffit de réaliser un stress-test sur votre mémoire RAM.

> [!NOTE]
> Ce test est à réaliser une fois que vous aurez démarré pour la première fois ([INSTALL#Premier démarrage](./premier-demarrage.md)).

Installation de stress-ng :
```
pacman -S stress-ng
```

Pour regarder en temps réel l'utilisation de la RAM et de l'espace Swap :
```
watch -n 0.5 'free -h; echo; swapon --show'
```

Pour lancer un stress test sur la RAM :
```
stress-ng --vm 1 --vm-bytes <taille à utiliser (En Go)>G --vm-keep --timeout 30s
```