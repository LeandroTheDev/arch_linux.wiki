# Downloads
> Desktop
- sudo pacman -S plasma konsole
> Display Manager
- sudo pacman -S lightdm lightdm-slick-greeter

# Configuring start
- sudo systemctl enable lightdm.service
- sudo vim /etc/lightdm/lightdm.conf
- [Seat:*]
- #greeter-session=lightdm-yourgreeter-greeter
- //remove the # and change the final

- reboot

# Finish
- Have Fun