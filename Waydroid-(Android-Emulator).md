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

- sudo waydroid shell
- type this in the shell``ANDROID_RUNTIME_ROOT=/apex/com.android.runtime ANDROID_DATA=/data ANDROID_TZDATA_ROOT=/apex/com.android.tzdata ANDROID_I18N_ROOT=/apex/com.android.i18n sqlite3 /data/data/com.google.android.gsf/databases/gservices.db "select * from main where name = \"android_id\";"``
- copy the id only example: 14561451532241
- go to [android uncertified](https://www.google.com/android/uncertified)
- place your android id there and wait a fell minutes to update

### Using
- waydroid show-full-ui
- > To open a full android screen
- app launch com.android.calculator2
- > To launch a specific application

### Wifi not working
- Restart the system

### Stop waydroid
- sudo waydroid session stop
- sudo waydroid container stop

### ARM Packages compatible
- python3 main.py install libndk 
- python3 main.py install libhoudini