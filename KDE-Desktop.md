# Downloads
> Desktop
- sudo pacman -S plasma konsole dolphin 
> Display Manager
- sudo pacman -S lightdm lightdm-slick-greeter numlockx

# Configuring start
- sudo systemctl enable lightdm.service
- sudo vim /etc/lightdm/lightdm.conf
- [Seat:*]
- #greeter-session=lightdm-yourgreeter-greeter
- #greeter-setup-script=/usr/bin/numlockx on
- //remove the # and change the final

- reboot

# Finish
- Have Fun