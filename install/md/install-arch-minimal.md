# Installation minimal d'Arch ([retour](../INSTALL.md))

Une fois le partitionnement réalisé, il ne nous reste plus qu'à installer Arch.

La logique ici est de réaliser une installation minimal dans un premier temps, afin d'avoir au moins un système qui démarre sans le support d'installation, tout en ayant de quoi le configurer.

## Installation du système :

### Pour éviter des problèmes avec pacman/pacstrap :
```
pacman-key --init
pacman-key --populate
pacman -Sy archlinux-keyring
```

### Téléchargement minimal du système :
```
pacstrap -K /mnt base nano vi
```

## Configuration du système :

### Configuration des points de montage :
```
genfstab -U /mnt >> /mnt/etc/fstab
```

### Accès en chroot :
```
arch-chroot /mnt
```

### Installation des éléments de base :
```
pacman -S linux-<noyau> linux-<noyau>-headers linux-firmware networkmanager

# Si vous avez une carte bluetooth :
pacman -S bluez bluez-utils bluez-deprecated-tools

# Pour corriger le bootloader :
pacman -S gdisk efibootmgr

# Pour activer le secure boot :
pacman -S sbctl
```

> [!NOTE]
> Il existe différents noyaux supportés officiellement par Arch (Zen, Hardened, Linux, LTS, ...), ayant chacun leur propre fonctionnement, mais il est possible d'installer son propre noyau. Toutefois, il est conseillé de plutôt en utiliser un parmi ceux supportés. Vous trouverez plus d'informations dans la [documentation officiele](https://wiki.archlinux.org/title/Kernel).

### Mise à jour date/heure système :
```
ln -sf /usr/share/zoneinfo/Europe/Paris /etc/localtime
hwclock --systohc
```

### Configuration de /etc/locale.gen :
```
# Décommenter :
fr_FR.UTF-8 UTF-8

# Puis exécuter :
locale-gen
```

### Configuration de /etc/locale.conf :
```
LANG=fr_FR.UTF-8
```

### Configuration de /etc/vconsole.conf :
```
KEYMAP=fr-latin1
```

### Configuration de /etc/hostname :
```
<Nom de la machine>
```

### Configuration de /etc/mkinitcpio.conf :
```
...
HOOKS=(... block sd-encrypt lvm2 filesystems ...)
...
```

> [!WARNING]
> Il faut s'assurer que le paquer ```lvm2``` est bien installé.

## Installation et configuration du bootloader (systemd-boot) :

### Installation de systemd-boot :
```
bootctl install
```

### Configuration de /boot/loader/loader.conf :
```
default  arch.conf
timeout  4
console-mode max
editor   no
```

### Création des entrées :

Récupération de l'UUID de la partition chiffrée :
```
blkid | grep <partition chiffrée> | cut -d'"' -f 2 >> /boot/loader/entries/arch.conf
```

Configuration de l'entrée de base :
```
title   Arch Linux
linux   /vmlinuz-<noyau>
initrd  /initramfs-<noyau>.img
options rd.luks.name=<UUID>=cryptlvm root=/dev/PvGroup/root rw
```

> [!CAUTION] 
> Il ne faut pas mettre l'UUID de la partition déchiffré et ouverte, mais bel et bien celui de la partition accueillant le chiffrement !

Configuration de /etc/mkinitcpio.d/\<noyau>.preset :
```
ALL_config="/etc/mkinitcpio.conf"
#PRESETS=('default')
PRESETS=('default' 'fallback')
fallback_image="..."
```

Configuration de l'entrée (fallback) :
```
cp arch.conf arch-fallback.conf

# Modifier l'image initrd en :
initrd  /initramfs-<noyau>-fallback.img
```

## Installation et configuration du microcode pour le CPU :

### Téléchargement de l'image du microcode :

Si vous êtes chez AMD :
```
pacman -S amd-ucode
```

Si vous êtes chez Intel :
```
pacman -S intel-ucode
```

### Chargement du microcode :

Pour charger le microcode, deux solutions sont possibles.

Soit on réuni l'image du microcode, avec l'initramfs principal :
```
# Modifier /etc/mkinitcpio.conf :
HOOKS=(... microcode autodetect ...)
```

Soit on le garde dans un fichier séparé :

On modifie d'abord les entrées du bootloader :
```
...
linux   /vmlinuz-<noyau>
initrd  /amd-ucode.img
initrd  /initramfs-<noyau>.img
...
```

> [!CAUTION] 
> L'ordre est important !

Puis on retire "microcode" dans les HOOKS du fichier de configuration : ```/etc/mkinicpio.conf```.

On régénère les images :
```
mkinitcpio -P
```

> [!IMPORTANT] 
> Avec le chiffrement du disque, si jamais vous avec un processeur AMD, il se peut qu'un warning concernant le module 'qat_6xxx' puisse apparaître, ignorez le.

## Fin d'installation :

### On change le mot de passe de l'utilisateur root :
```
passwd
```

### On quitte le chroot :
```
exit
```

### On retire les points montés du support d'installation :
```
umount -R /mnt
swapoff /dev/PvGroup/swap
reboot
```