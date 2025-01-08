Hôte Ubuntu 
2 machines virtuelles : UbuntuServer et RockyLinux

1. Préparation sur l'hôte (Ubuntu)

    Créer un dossier partagé :
mkdir ~/workspace
chmod 777 ~/workspace

2. Configurer le dossier partagé dans VirtualBox

Pour chaque machine virtuelle (Rocky Linux et Ubuntu Server) :

    Ouvrez VirtualBox :
        Sélectionnez la machine virtuelle dans la liste.
        Cliquez sur Paramètres > Dossiers Partagés.

3. Installer les "Additions Invité" dans les machines virtuelles

Les Additions Invité sont nécessaires pour activer les fonctionnalités de partage. Voici comment les installer sur chaque machine virtuelle :
Sur Rocky Linux et Ubuntu Server :

    Monter l'image des Additions Invité :
        Depuis VirtualBox, sélectionnez la machine virtuelle.
        Allez dans le menu Périphériques > Insérer l'image du CD des Additions Invité.

    Installer les dépendances nécessaires :
        Connectez-vous à la machine virtuelle.
        Installez les paquets requis :

Pour rockyLinux (ATTENTION rocky linux a planté et ne démarre plus)
sudo yum install -y epel-release    # Pour Rocky Linux
sudo yum install -y gcc make perl kernel-devel kernel-headers bzip2

Pour Ubuntu server
sudo apt update && sudo apt install -y gcc make perl linux-headers-$(uname -r)   # Pour Ubuntu Server

Lancer l'installation des Additions Invité :
Monter le CDROM
sudo mount /dev/cdrom /mnt

Lancer le script
sudo sh /mnt/VBoxLinuxAdditions.run

4. Accéder au dossier partagé dans les machines virtuelles
sudo mkdir /mnt/partage

Monter le dossier partagé
sudo mount -t vboxsf dossier_partagé /mnt/partage

Vérifier l'accès au dossier
ls /mnt/partage

5. Rendre le montage permanent (optionnel)
dossier_partagé /mnt/partage vboxsf defaults 0 0





