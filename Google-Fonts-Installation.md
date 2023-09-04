# Downloading Dependencies
- auracle clone ttf-merriweather
- auracle clone ttf-merriweather-sans
- auracle clone ttf-oswald
- auracle clone ttf-quintessential
- auracle clone ttf-signika

# Installing Dependencies
> Use that command in each folder you downloaded
- makepkg -sic
> Download and install from official libraries
- sudo pacman -S noto-fonts-extra ttf-fira-sans ttf-fira-mono ttf-ubuntu-font-family ttf-croscore ttf-roboto ttf-inconsolata ttf-opensans noto-fonts-emoji
# Installing Google Fonts
- auracle clone ttf-google-fonts-git
- makepkg -sic

# Emojis
- Download [Segoe UI Emoji](https://github.com/LeandroTheDev/arch_linux/blob/main/Fonts/seguiemj.ttf)
- sudo mkdir -p /usr/local/share/fonts
- sudo mkdir -p /usr/local/share/fonts/ttf
- sudo mkdir -p /usr/local/share/fonts/ttf/segoeemoji
- sudo chmod 555 /usr/local/share/fonts
- sudo chmod 555 /usr/local/share/fonts/ttf
- sudo chmod 555 /usr/local/share/fonts/segoeemoji
- sudo mv seguiemj.ttf /usr/local/share/fonts/ttf/segoeemoji
- sudo chmod 444 /usr/local/share/fonts/segoeemoji/seguiemj.ttf