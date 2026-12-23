# Premier démarrage ([retour](../INSTALL.md))

Lors du premier démarrage, un certain nombre d'éléments sont à configurer avant d'entreprendre quoi que ce soit.

## Correction du bootloader :

Il se peut qu'en exécutant les commandes : ```bootctl status``` ou ```bootctl list```, vous obtenez une erreur du type : ```Couldn't find EFI system partition```.

Correction du type de la partition :
```
gdisk /dev/<disque (sans la partition)>
t
<numéro de la partition boot>
ef00
w
```

Réinstallation de systemd-boot :
```
bootctl --esp-path=/boot install
```

Il faut ensuite régénérer l'entrée du boot manager :

Si elle existe :
```
efibootmgr
efibootmgr -b XXXX -B
```

Puis :
```
efibootmgr --create --disk /dev/<disque (sans la partition)> --part <numéro de la partition boot> --label "Linux Boot Manager" --loader '\EFI\systemd\systemd-bootx64.efi'
efibootmgr
```

Enfin, on donne la priorité à notre nouvelle entrée et on redémarre le système :
```
efibootmgr -o XXXX
reboot
```

## Sécurisation du bootloader :

En regardant le journal de systemd-boot, vous pouvez tomber sur ces deux warnings :

![Screenshot journalctl systemd-boot](../Images/bootctl-security-hole.png)

Cela est dû au fait que le répertoire "/boot" et le fichier "random-seed" ont des permissions pour les autres et le groupe propriétaire. Or, seul le propriétaire (qui doit être root), doit avoir les permissions sur ces deux éléments.

Cette erreur est due aux masques (fmask (fichiers) et dmask (répertoire), ou umask (global)) qui sont mal configurés dans le fstab.

Il suffit de modifier ```/etc/fstab``` :
```
UUID=XXXX-XXXX  /boot  vfat  ...,fmask=0177,dmask=0077,...  0  2
```

Puis de remonter la partition et de redémarrer le daemon et le système :
```
mount -o remount /boot
systemctl daemon-reload
reboot
```

## Activation du secure boot :

Par défaut, nous devons désactiver le Secure Boot afin de démarrer sur le support d'installation et sur Arch, alors installé.

Pour pouvoir le réactiver, il faut alors signer les images représentant le noyau et le bootloader.

Pour simplifier le processus de signature, nous utiliserons l'outil : sbctl.

Création des clés :
```
sbctl create-keys
sbctl enroll-keys -m
```

> [!CAUTION]
> Lors de cette étape, il faut que le Secure Boot soit en mode Setup, c'est-à-dire que toutes les clés soient supprimées (en règle générale, dans le cadre des BIOS UEFI modernes, nous avons un bouton "Reset to Setup Mode" de disponible). 
>
> Attention à bien s'assurer que votre Secure Boot ne soit pas automatiquement alimenté au démarrage, car cela peut empêcher de passer en Setup Mode (il suffit de désactiver une option du type "Factory Key Provision") !

Signature des images :
```
sbctl sign -s /boot/vmlinuz-<noyau>
sbctl sign -s /boot/EFI/BOOT/BOOTX64.EFI
sbctl sign -s /boot/EFI/systemd/systemd-bootx64.efi
sbctl sign -s -o /usr/lib/systemd/boot/efi/systemd-bootx64.efi.signed /usr/lib/systemd/boot/efi/systemd-bootx64.efi
```

Puis redémarrage du système :
```
reboot
```

## Activation du TPM pour la partition chiffrée :

Création des clés de récupération et enrôlement du TPM :
```
systemd-cryptenroll /dev/<partition chiffrée> --recovery-key
systemd-cryptenroll /dev/<partition chiffrée> --wipe-slot=empty --tpm2-device=auto --tpm2-pcrs=7+15:sha256=0000000000000000000000000000000000000000000000000000000000000000
```

> [!CAUTION]
> il faut bien prendre la partition disque et non celle ouverte ! 

Puis redémarrage du système :
```
reboot
```

## Configuration de l'accès WiFi et Bluetooth :

Par défaut, une nouvelle installation d'Arch n'est pas connectée à Internet et, si vous avez une carte Bluetooth (intégrée ou non), celle-ci est désactivée.

### Configuration de NetworkManager :

Afin de permettre au système d'accéder à internet, il faut activer et lancer le service "networkmanager" :
```
systemctl enable --now NetworkManager
```

Puis il suffit de se connecter à votre réseau :

Si vous êtes en filaire, il suffit de brancher votre cable RJ45.

Sinon, si vous êtes en Wi-Fi :
```
nmcli device wifi list
nmcli device wifi connect <SSID> password <mdp>
```

### Première mise à jour du système :

Pour toute nouvelle installation, et ce, quelle que soit la distribution, il faut toujours vérifier qu'il n'y a pas de mise à jour, sinon il faut les installer : 
```
pacman -Syu
```

### Activer le Bluetooth :

Pour activer et utiliser votre carte Bluetooth, il faut activer et lancer le service "bluetooth" (issu de Bluez) :
```
systemctl enable --now bluetooth
```