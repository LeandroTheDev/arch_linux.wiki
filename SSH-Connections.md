## Installing OPEN SSH
> Install openssh
- sudo pacman -S openssh
- systemctl enable sshd
> To start the sshd
- systemctl start sshd
- > Better configure before starting
## Configuring
> Open the configurations file
- sudo vim /etc/ssh/sshd_config
- Remove the # on necessary configurations lines.
- ``Simple Setup:``
```
Port
AddressFamily
ListenAddress
```


![image](https://user-images.githubusercontent.com/106118473/209449004-ff9bd5a3-0080-43fe-8c53-f904212838f5.png)

# Security using rsa keys
Increasing the security is very important so...

> Create the keypair to share with ``SERVER``
- ssh-keygen -t rsa -b 2048
> This will create 2 keys the private ``CLIENT`` and the public (.pub) ``SERVER`` in your profile ``.ssh/id_rsa``, send the public to the server if the server doesn't have any, you can send manually via pendrive or you can create a temporary login to share with ``scp`` command

> If the server already have a pub key you should to add a new line to it
- vim ~/.ssh/authorized_keys
> otherwise just change the name of id_rsa.pub to authorized_keys
- mv ~/.ssh/id_rsa.pub ~/.ssh/authorized_keys

``New Line``
```
ssh-rsa AABBB3NzaC2...
ssh-rsa AAAAB3NzaC1...
```
> Edit some configurations to disable other types of login
- sudo vim /etc/ssh/sshd_config

``Uncomment and Change``
```
HostKey /etc/ssh/ssh_host_rsa_key
PermitRootLogin no
MaxAuthTries 2
HostbasedAuthentication no
IgnoreUserKnownHosts yes
IgnoreRhosts yes
PasswordAuthentication no
PermitEmptyPasswords no
PubkeyAuthentication yes
```

# Port forwarding with ssh security
- sudo vim /etc/ssh/sshd_config

``Check if this 3 options is marked as yes``
```
PermitTunnel yes
GatewayPorts yes
AllowTcpForwarding yes
```
You can forward a port by tunnelling in the ssh
- ssh -p P1 -L P2:IP1:P3-N user@IP2
- P1 = the ports for acessing ssh
- P2 = the ports for redirect in ``YOUR`` machine
- P3 = the ports for access in ``SERVER``
- IP1 = ``YOUR`` machine address
- IP2 = ``SERVER`` address
- ssh -p 22 -L 6200:localhost:5900 -N admin@123.123.12.12
- > If i try to connect into localhost:6200 i will receive the message from the server listening in 123.123.12.12:5900

If everthing works no messages will prompt, the port will be forwarded and now you can access freely what you want

## Remote Desktop (Xorg) Option 1 (Don't work)
> Downloading xorg
- sudo pacman -S xorg
> Creating permission for profile
- touch ~/.Xauthority
- chmod 600 ~/.Xauthority
> Enabling X11 forwarding for ssh connection
- sudo vim /etc/ssh/sshd_config
``Uncoment and Change`
```
AllowTcpForwarding yes
X11Forwarding yes
X11DisplayOffset 10
X11UseLocalhost yes
```
> Client connection
- ssh -X user@host
- Download a desktop and start it

## Remote Desktop (Xorg, Low Performance, Easy) Option 2
> Downloading dependencies
- sudo pacman -S lsof pwgen sshfs inetutils xorg-fonts-misc perl-dbd-sqlite perl-capture-tiny perl-config-simple perl-file-basedir perl-file-which perl-switch perl-try-tiny
- auracle clone nxagent
> Downloading the server
- auracle clone x2goserver
> Creating database for the server
- sudo x2godbadmin --createdb
> Check if fuse module kernel is on
- lsmod | grep fuse 
> Start server
- systemctl start/enable x2goserver.service
> Client
- auracle clone x2goclient
> Connecting
- x2goclient (GUI Interface)

## Remote Desktop (Xorg/Wayland, Old, Unsuported) Option 3
- sudo pacman -S virtualgl
- auracle clone turbovnc
- sudo vim /usr/bin/xstartup.turbovnc

``Add to final``
```
exec startplasma-x11/startxfce4/startyourdesktop
```
- vncserver -rfbport 2456 <- server ports
- > Consider adding it to [boot loader](https://github.com/LeandroTheDev/arch_linux/wiki/Arch-Linux-Commands-&-Helpful-Content#run-program-after-boot) to open the server everytime you boot the system
- > Forwarding ports needs to forward the servers ports and + display number for example in a server with display 1 and ports 2456 forward: 2456/2457
- > You can view the log file in vim /home/user/.vnc/``computer_name``:``1``.log
- Connect to it using the turbovnc-viewer
- Everytime you open a application with gpu you need to use this command
- /opt/VirtualGL/bin/vglrun [vglrun options] myapplication {arguments}

## Remote Desktop (Xorg/Wayland, Best, High Performance) Option 4
Observations: use this with a different user than you normally use in your computer, the user to be in the remote share will cannot use the gpu locally, so no display for sessions, only for remote connections.

- sudo pacman -S virtualgl tigervnc
> Set up password for remote connection
- vncpasswd
- sudo vim /etc/tigervnc/vncserver.users

``Add``
```
:1=username
```
- vim ~/.vnc/config

``Add``
```
session=vglrun startplasma-x11/startxfce4/startyourdesktop
geometry=1920x1080
localhost
alwaysshared
#rfbport = 3020
```

> press 1, and no to groups and yes to disable XTEST
- vglserver_config

> Starting the server in boot load
- sudo systemctl enable vncserver@:1.service
> the number ``1`` is the display number configured in vncserver.users

> Increasing the performance
- sudo vim /etc/X11/xorg.conf.d/10-vnc.conf

``Add``
```
Section "Module"
Load "vnc"
EndSection

Section "Screen"
Identifier "Screen0"
Option "UserPasswdVerifier" "VncAuth"
Option "PasswordFile" "/root/.vnc/passwd"
EndSection
```

> Controlling the remote connection
- vim ~/.xprofile

``Add``
```
x0vncserver -rfbauth ~/.vnc/passwd &
```

> At this point the server is ready to receive connection use the tigervnc-viewer
- sudo systemctl start vncserver@:1.service