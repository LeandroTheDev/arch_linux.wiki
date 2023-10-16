# Download
> Desktop
- sudo pacman -S plasma-desktop konsole dolphin

# Drivers
### Display drivers
- kscreen
- kde-gtk-config
- > Enable in Startup and Shutdown -> Background Services -> GNOME/GTK...

### Sound Drivers
- pipewire
- pipewire-jack
- pipewire-pulse
- pipewire-alsa
- lib32-pipewire-jack
- wireplumber 
- plasma-pa
- systemctl --user enable wireplumber.service pipewire.service pipewire-pulse.service
- reboot

### KDE Drivers
- kwallet-pam
- breeze-gtk
- bluedevil
- > If you are using the bluetooth
- plasma-nm
- plasma-vault
- qt5-webview
- vulkan-tools
- noto-fonts-emoji

# [Display Managers](https://github.com/LeandroTheDev/arch_linux/wiki/Display-Managers)

# Finish
- Have Fun