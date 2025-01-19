### Dependencies
- sudo pacman -S lxc python-gobject dnsmasq dbus-python nftables
- auracle clone libglibutil
- auracle clone libgbinder
- auracle clone python-gbinder
- > ``makepkg -sic`` in all dependencies downloaded with auracle

### Installation
- auracle clone waydroid

### Configuration
- sudo systemctl enable waydroid-container.service --now
- waydroid init -s GAPPS
- > Android with google playstore support
- waydroid session start
- waydroid prop set persist.waydroid.multi_windows true
