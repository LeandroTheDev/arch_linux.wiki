- sudo pacman -S cryptsetup parted e2fsprogs util-linux
- Get the disk you want to full encrypt: ``lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINTS``
```
sudo parted /dev/sd? --script mklabel gpt
sudo parted /dev/sd? --script mkpart primary 1MiB 100%
```
- Password Recommendation: [Diceware](https://diceware.dmuth.org/)
```
sudo cryptsetup luksFormat \
  --type luks2 \
  --cipher aes-xts-plain64 \
  --key-size 512 \
  --pbkdf argon2id \
  /dev/sd?1
```
```
sudo cryptsetup open /dev/sd?1 files
sudo mkfs.ext4 -L Files /dev/mapper/files
sudo mkdir -p /mnt/files
sudo mount /dev/mapper/files /mnt/files
sudo chown "$USER":"$(id -gn)" /mnt/files
```

- Umount
```
sudo umount /mnt/files
sudo cryptsetup close files
```

- Mount
```
sudo cryptsetup open /dev/sd?1 files
sudo mkdir -p /mnt/files
sudo mount /dev/mapper/files /mnt/files
```