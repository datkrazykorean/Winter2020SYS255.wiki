You can find the VM for the DHCP CentOS in the same place as the other VMs.

Honestly, its getting to the point where the mistakes you make are dumb as hell. Whenever you set up a new system or client on Vsphere, make sure to "physically" connect them to the active directory or the LAN that was set up otherwise the configs that you make in the OS won't work.

nmtui gets you into the network configuration in CentOS

This UI is based in keyboard shortcuts so use tab and enter

The host name can be changed once you are finished configuring the network adapter

To create a new user with root privileges you must first be a root user on the machine. Then you have to use the command "useradd yourname" followed by "passwd [enter here]"

From there, you want to use the command "usermod -aG wheel yourname" and then the command "exit" to login to the new user.

After this, run the command sudo -i to then give yourself root access.

Make sure that whenever you change a service in Linux, you restart it. You can do this with the command "systemctl restart [service]". In this case, it was network.

You must create DNS records manually in AD. Without doing this will not allow the other systems or devices to recognize each other by name.

SSH is accessible from PowerShell natively in windows. In order to do access another device that has been added on the AD and has a record in the DNS server, use the command "ssh user@devicename". In this case, the command for my system is joseph@dhcp01-joseph. There is a good chance that it will ask you for a password given that you would be logging in without root privileges.



Terms:

DHCP: AKA dynamic host configuration protocol, is a network protocol that IP networks use to give addresses to every host on the network automatically so that they can communicate correctly and efficiently. This also assigns subnet masks, default gateways, DNS server addresses, etc. 

https://www.networkworld.com/article/3299438/dhcp-defined-and-how-it-works.html

Wheel: wheel is the admin group name for CentOS.

Source: Joe Eastman / Devin

command: man - use this command with any Linux command to show the options and/or how to use it.

command: sudo - add this before any command to run it with root permissions. You must have the root password.

command: systemctl restart [network] - this command will restart any service running on CentOS (and presumably other distros of Linux)

Distro - A term used to refer to distributions of linux

command: sudo i - adding the "i" for this will give the user root permissions until they decide to exit

command: exit - this command will take the user out of root or log them out

command: nmtui - this command in CentOS will bring up a GUI (kinda) to configure the network settings in CentOS.

command: useradd - will add a user to the Linux machine

command: passwd [username] - adds a password for a specific user

command: usermod -aG wheel [username] - adds the user to the Linux equivalent to root or administrator



