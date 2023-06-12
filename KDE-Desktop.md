# Downloads
> Desktop
- sudo pacman -S plasma-desktop konsole dolphin

# Display
> Select one displaymanager


> sddm
- sudo pacman -S sddm
- systemctl enable sddm
- reboot

> lightdm
- sudo pacman -S lightdm lightdm-slick-greeter numlockx
- sudo systemctl enable lightdm.service
- sudo vim /etc/lightdm/lightdm.conf
- [Seat:*]
- #greeter-session=lightdm-yourgreeter-greeter
- #greeter-setup-script=/usr/bin/numlockx on
- //remove the # and change the final
- reboot

# Finish
- Have Fun