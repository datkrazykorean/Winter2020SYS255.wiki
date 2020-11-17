clone 1 - 10.0.5.70/24

clone 2 - 10.0.5.71/24

clone 3 - 10.0.5.72/24

Even if the hosts are on their own, you still need to connect the systems to the DNS in order to look up the system by name.

joseph.local must be added when SSH'ing from one of the clones to another.

yum is installed on centos by default

Make sure that the ssh agent is correctly added to the master system so that it can be used throughout all the connections with the key.

In /etc/ssh/sshd_config, you can set the password authentication to no and change the permitrootlogin setting to without password.

After you do this, make sure to use system ctl restart sshd

Commands

adduser - creates user

passwd - sets password for a user

nmtui - network configuration

systemctl restart - restart service (network)

usermod - modifies the user's group (wheel)


