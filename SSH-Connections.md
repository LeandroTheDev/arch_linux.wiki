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
- Remove the # on all configurations lines.
- Example:


![image](https://user-images.githubusercontent.com/106118473/209449004-ff9bd5a3-0080-43fe-8c53-f904212838f5.png)

> Open the host configurations file
- sudo vim /etc/ssh/sshd_config
- Remove the # on all configurations lines
- Example:

![image](https://user-images.githubusercontent.com/106118473/209449097-a2aef014-93db-46cf-8d8f-66ba985f1673.png)

