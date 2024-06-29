# Download
> Desktop
- sudo pacman -S xfce4

# Drivers
### Sound Drivers
- ``Pipewire``
- libcanberra
- xfce4-pulseaudio-plugin
- pavucontrol
- pipewire
- pipewire-jack
- pipewire-pulse
- pipewire-alsa
- lib32-pipewire-jack


- ``Pulseaudio``
- libcanberra
- pulseaudio
- pulseaudio-alsa
- pulseaudio-bluetooth
- pulseaudio-equalizer
- pulseaudio-jack
- pulseaudio-lirc
- pulseaudio-zeroconf
- xfce4-pulseaudio-plugin
- pavucontrol

### XFCE Drivers
- xfce4-screenshooter
- xfce4-mount-plugin
- xfce4-screensaver
- displaycal
- gvfs
- thunar-archive-plugin
- thunar-media-tags-plugin
- thunar-volman
- tumbler
- ffmpegthumbnailer

# Themes
### Qt fix
- vim ~/.config/Trolltech.conf
- ``Add``
```
[Qt]
style=GTK+
```
- qt5-styleplugins ``auracle``
- vim /etc/environment
- ``Add``
```
QT_QPA_PLATFORMTHEME=gtk2
```

### XFCE Plugin
- xfce4-docklike-plugin ``auracle``

### Interface
- [MarkSparrow-Xfwm4](https://www.xfce-look.org/p/2030057)
- [MX3-Theme](https://www.xfce-look.org/p/1991912)
- [XFWaita-dark](Xfwaita-dark)
- [Inspired Desktheme](https://www.xfce-look.org/p/1585133)
- [Desert dark](https://www.xfce-look.org/p/1508004)
- [Xfmw4-breeze](xfwm4-breeze)

### Cursors
- [Windows 11](https://www.xfce-look.org/p/2053680)
- [Breeze Dark](https://www.xfce-look.org/p/1538515)
- [Oreo](https://www.xfce-look.org/p/1360254)

### Icons
- [Colloide](https://www.xfce-look.org/p/1661983)
- [Tela Circle](https://www.xfce-look.org/p/1359276)
- [Reversal](https://www.xfce-look.org/p/1340791)
- [Kuyen](https://www.xfce-look.org/p/1290492)

# Security
### Lock on startup
> Startup
- xfce4-screensaver-command --lock
### Disable Mouse Acceleration
> Add
- sudo vim /etc/X11/xorg.conf.d/50-mouse-acceleration.conf
```
Section "InputClass"
	Identifier "My Mouse"
	MatchIsPointer "yes"
	Option "AccelerationProfile" "-1"
	Option "AccelerationScheme" "none"
	Option "AccelSpeed" "-1"
EndSection
```
### Auto Mount Disk
> Startup
- udisksctl mount -b /dev/sd??