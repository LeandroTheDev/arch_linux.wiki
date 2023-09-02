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

> Opens partition
- cfdisk
> Select the disk you wanted
> The first partition needs 300 MB is the EFI system partition
- 300M / EFI System
> Swap partition recommended 4GB 
- 4GB / Linux swap
> Linux system
- Default / Linux filesystem
> Save
- write
- quit

> The ? means the disk letter you formated, the number is the partition
> Active the UEFI boot partition
- mkfs.fat -F32 /dev/sd?1
> Active de swap on the partition
- mkswap /dev/sd?2
- swapon /dev/sd?2
> Active linux partition
- mkfs.ext4 /dev/sd?3
- mount /dev/sd?3 /mnt

> Downloading linux
- pacman -Sy archlinux-keyring
- pacstrap -i /mnt base-devel base linux linux-firmware vim

> Installing System Detection boot
- genfstab -U /mnt >> /mnt/etc/fstab
- arch-chroot /mnt

> Changing timezone
- ln -sf /usr/share/zoneinfo/AMERICA/Sao_Paulo /etc/localtime
- hwclock --systohc

> Language
- vim /etc/locale.gen
- en_US.UTF-8 -> remove the #

> Install the language
- locale-gen

> Naming the machine
- vim /etc/hostname

> Configuring localhost
- vim /etc/hosts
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

> Download the grub for boot manager
- pacman -S grub efibootmgr dosfstools os-prober mtools ntfs-3g
- mkdir /boot/EFI
- mount /dev/sd?1 /boot/EFI
> Installing
- grub-install --target=x86_64-efi --bootloader-id=grub_uefi --recheck
- cp /usr/share/locale/en\@quot/LC_MESSAGES/grub.mo /boot/grub/locale/en.mo
- grub-mkconfig -o /boot/grub/grub.cfg

> Script for updating grub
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
- update-grub

> Install a network manager to use internet
- pacman -S networkmanager
- systemctl enable NetworkManager

> Finishing installing
- exit umount -R /mnt
- reboot

# Configuring Arch Linux
> Connect to the internet
- sudo nmcli device wifi connect "INTRNETNAME" password "password"

> Active some Librarys for pacman
- sudo vim /etc/pacman.conf
- #[multilib]
- #Include = /etc/pacman blablablabla
> Remove the #

# Drivers
> For old processor for monitor and processors if needed
- lspci -v | grep -A1 -e VGA -e 3D
> For Intel Users
- sudo pacman -Sy xf86-video-intel mesa lib32-mesa
> For Nvidia Users
- sudo pacman -Sy nvidia nvidia-utils lib32-nvidia-utils
> Nvidia official site // If you use a desktop install desktop first and Steam for max compatibility
- [Nvidia](https://www.nvidia.com/Download/index.aspx?lang=en)
- sudo pacman -S linux-headers
- sudo vim /etc/modprobe.d/nouveau.conf
- //add
- blacklist nouveau
- sudo mkinitcpio -p linux
- reboot
- chmod +x NVIDIA-DRIVER...
- sudo ./NVIDIA-DRIVER...

> Freezes and Improvements Workaround
- sudo pacman -S amd-ucode earlyoom
- sudo update-grub
> add to startup command
- earlyoom -m 5,5
- reboot
> CPU Improvements
- linux-cachyos-bore ``auracle``
- > Only for terminal uses
- ananicy-git ``auracle``
- > systemctl enable ananicy.service
- cfs-zen-tweaks ``auracle``
- > systemctl enable set-cfs-tweaks.service

# Finish
- Have Fun