# Commands
> Uncompress
- tar -xvf
> Packages Installations
- makepkg -sic

# Give folder permissions
- chmod o=rwx *
> Give folder owner
- sudo chown -R Person *
- sudo chgrp -R Person *

# Change grub order
- sudo vim /etc/default/grub
- GRUB_DEFAULT="2"

# Update-grub
> Show Windows in grub
- sudo vim /etc/default/grub
- #GRUB_DISABLE_OS_PROBER=false
- update-grub

# Updating discord
> Download the update
- tar -xvf discord.tar.gz
- sudo cp -r Discord/* /opt/discord/
- chmod +rwx /opt/discord/discord.desktop