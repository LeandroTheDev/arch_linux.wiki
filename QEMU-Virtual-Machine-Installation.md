# Downloading
- sudo pacman -S qemu-full virt-manager virt-viewer dnsmasq vde2 bridge-utils openbsd-netcat
- sudo pacman -S ebtables iptables
> Confirm overwrite
- sudo pacman -S libguestfs
# Enabling
- sudo systemctl enable libvirtd
- sudo systemctl start libvirtd
- sudo usermod -a -G libvirt $(whoami)
- sudo systemctl restart libvirtd

- Open Virtual Machine Manager