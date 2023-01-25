# Connect to the internet
- iwctl
- device list
- station wlan0 scan
> This will show the intenets in your area.
- station wlan0 get-networks
- station wlan0 connect "INTERNET NAME"

> Test internet connectivity
- ping google.com
> Update time date
- timedatectl set-ntp true
- timedatectl status

# Partitions

> Creating the partition
> fdisk -l will show the hard disks connected
> Select the one you want install arch
- fdisk -l

> The "1" is the disk you want to install arch
- fdisk /dev/sd1
- o
> Creating Linux
- n
- default
- default
- default

> Save
- w
> Active linux on the partition
- mkfs.ext4 /dev/sda1
- mount /dev/sda1 /mnt

# Installing Arch Linux
- pacman -Sy archlinux-keyring
- pacstrap /mnt base-devel base linux linux-firmware vim

> Putting the system in the partition
- genfstab -U /mnt >> /mnt/etc/fstab
- arch-chroot /mnt

> Creating Swap
- fallocate -l 4GB /swapfile
- chmod 600 /swapfile
- mkswap /swapfile
- swapon /swapfile
- vim /etc/fstab
- /swapfile none swap defaults 0 0 // add new line

> Changing timezone
- ln -sf /usr/share/zoneinfo/AMERICA/Sao_Paulo /etc/localtime
- hwclock --systohc

> To use VIM press I to edit, "CTRL O" :wq to save
- vim /etc/locale.gen
- en_US.UTF-8 -> remove the #

> Install the language
- locale-gen

> Naming the machine
- sudo vim /etc/hostname

> Configuring localhost
- sudo vim /etc/hosts
- 127.0.0.1	  localhost
- ::1         localhost
- 127.0.1.1	  machinename.localdomain	machinename

> Change root password
- passwd
> Create user
- useradd -m username
> Create user password
- passwd username
> Give access to user
- usermod -aG wheel username

> Download sudo for admin actions
- pacman -S sudo

> Edit visudo to grant previleges to users
- visudo
> Remove the #
- #%wheel ALL=(ALL) ALL

> Download the detectors of S.O
- pacman -S grub dosfstools os-prober mtools ntfs-3g

> Install the detector
- vim /usr/sbin/update-grub
- // add
- #!/bin/sh
- set -e
- exec grub-mkconfig -o /boot/grub/grub.cfg "$@"
> Run script
- grub-install /dev/sda

> Update settings
- chown root:root /usr/sbin/update-grub
- chmod 755 /usr/sbin/update-grub
- update-grub /dev/sda1

> Install a network manager to use internet
- pacman -S networkmanager
- systemctl enable NetworkManager

> Finishing installing
- exit
- umount /mnt -l
- reboot

# Configuring Arch Linux
> Connect to the internet
- sudo nmcli device wifi connect "INTRNETNAME" password "password"

> Active some Librarys for pacman
- sudo vim /etc/pacman.conf
- #[multilib]
- #Include = /etc/pacman blablablabla
> Remove the #

> Active multilib
- sudo vim /etc/pacman.conf
- #[multilib]
- #Include = /etc/pacman.d/mirrolist
- // Remove the #

> Install drivers for monitor and processors
- lspci -v | grep -A1 -e VGA -e 3D
- sudo pacman -Sy xorg
> For intel Users
- sudo pacman -Sy xf86-video-intel mesa lib32-mesa
> For Nvidia Users
> Nvidia Arch Drivers
- sudo pacman -Sy nvidia nvidia-utils lib32-nvidia-utils
> Nvidia official site // If you use a desktop install desktop first
- [Nvidia](https://www.nvidia.com.br/Download/index.aspx?lang=br)
- sudo pacman -S linux-headers
- sudo ./DRIVERNAME

# Extras
> Change grub order
- sudo vim /etc/default/grub
- GRUB_DEFAULT="2"

- update-grub
> Show Windows in grub
- sudo vim /etc/default/grub
- #GRUB_DISABLE_OS_PROBER=false

- update-grub
- // delete #

> Give permissions to a disk
- chmod o=rwx *
> Give folder owner
- sudo chown -R Person *
- sudo chgrp -R Person *

> Install Driver TP LINK tl-wn821n v6
- sudo pacman -S git dkms
- git clone https://github.com/Mange/rtl8192eu-linux-driver.git
- cd rtl8192eu-linux-driver
- sudo dkms add .
- sudo dkms install rtl8192eu/1.0
- echo "blacklist rtl8xxxu" | sudo tee /etc/modprobe.d/rtl8xxxu.conf
- echo -e "8192eu\n\nloop" | sudo tee /etc/modules
- echo "options 8192eu rtw_power_mgnt=0 rtw_enusbss=0" | sudo tee /etc/modprobe.d/8192eu.conf

# Finish
- Have Fun