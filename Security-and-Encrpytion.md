# Git Deploy Keys
> Genereta the keys
- ssh-keygen -t ed25519 -a 100
- Copy the keys generated in /home/user/.ssh/id_ed25519... to a location that you prefer
- Go to the git website that you are hosting your repository and find for deploy keys
- Use the id_ed25519.pub contents in the website, and allow write access
- Now go to the repository and open your terminal and type:
```sh
git init
git remote -v
git remote set-url origin WEBSITEADDRESS:USERNAME/REPOSITORYNAME.git
```
``EXAMPLE:``
```sh
git remote -v

git remote add origin git@github.com:LeandroTheDev/arch_linux.git
OR for enterprises
git remote add origin git@github.com:EnterpriseName/repository.git

# Change ``add`` to ``set-url`` if the repository already exists
```

### Project only
- move the key to the repository ``.git`` folder: ``.git/repository_key``
- git config core.sshCommand "ssh -i .git/repository_key -F /dev/null"
- git pull

### (Global) Custom location for deploy keys
```sh
eval $(ssh-agent -s)
ssh-add /path/to/desired/location/id_rsa
```
- > This needs to be called every system reset, so add it to .bashrc or whatever system you use

# Local 2Factor
- sudo pacman -S keepassxc
- keepassxc
##
- > ![image](https://github.com/user-attachments/assets/cf537dd1-96e1-4e43-8284-ab562cc2897d)
- > ![image](https://github.com/user-attachments/assets/141970e2-3260-4984-8215-c6a00fa093c7)
##
- Press the left button in the new entry
##
- > ![image](https://github.com/user-attachments/assets/0bfd5572-899e-4cb6-b49d-af5c198b55f1)
- > ![image](https://github.com/user-attachments/assets/90d5ca49-3ac3-454c-9f79-7289540cb25e)
##
- Now you can get the code
- > ![image](https://github.com/user-attachments/assets/ae279e97-c12e-419a-95cf-330d976bd238)