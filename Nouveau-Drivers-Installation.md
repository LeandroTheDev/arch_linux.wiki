### Check if this packages exists and remove it
- sudo pacman -R nvidia nvidia-open nvidia-lts nvidia-beta nvidia-settings nvidia-utils egl-wayland
### Downloading
sudo pacman -S mesa lib32-mesa xf86-video-nouveau vulkan-nouveau lib32-vulkan-nouveau
### Enabling the NVK Vulkan Drivers
- sudo vim /etc/default/grub

``Add``

```
GRUB_CMDLINE_LINUX_DEFAULT="nouveau.config=NvGspRm=1"
```
