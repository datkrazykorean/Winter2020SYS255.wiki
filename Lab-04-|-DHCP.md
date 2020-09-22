When using powershell to SSH into the Linux machine, its easier to use the hostname that we set up rather than the IP address: joseph@dhcp01-joseph

sudo yum install dhcp will install dhcp package on Linux machine.

When using vi, there is a distinct difference between insert mode and command mode. In order to enter command mode, press the esc key a couple times. Once you are there, commands start with a colon. In order to save the file and exit, use the command :wq

The command, systemctl, is a great way to access services running on a server. This can be to change configuration to restarting the service. For this lab, we used systemctl start dhcpd, systemctl status dhcpd, and systemctl enable dhcpd.

Those previous commands will start the service, check the status of the service, and enable the service to start when the system as a whole boots. This insures that the service wont have to manually be enabled.

firewall-cmd gives you access to the firewall that is built into Centos. You can use different options to add the DHCP service to the server. The command I used was "firewall-cmd --add-service=dhcp --permanent.

Using systemctl status -l dhcpd will show the log of DHCP requests within the domain.

For the dhcp config files, you must have a semi-colon at the end of every option otherwise it will not work properly.

Add this code to DHCP config in /etc/dhcp/dhcpd.config in order to set up a minimum and maximum lease time

ddns-update-style none;
ignore client-updates;

lease-file-name "/var/lib/dhcpd/dhcpd.leases";
authoritative;

option domain-name "domain.local";
default-lease-time [time in seconds];
max-lease-time [time in seconds];


Terms:

Yum: Stands for yellowwdog updater modified. It is an open source package-management utility for Linux where you can install packages from the internet.

Lease: In terms of DHCP, this is to assign an IP address to a machine for a given amount of time.

In vi, :w will write to the file all the changes you made. :q will quit the editor. :q! will quit the editor and disregard any changes you made to the file. Finally, :wq will write to the file and then quit the editor.

DHCP, as shown in Wireshark, requires 4 packets to assign an IP address to a machine. The first is:
* DHCP Discover: This packet is fairly empty, but does request from the DHCP server an IP address using UDP.
* DHCP Offer: This packet is sent from the DHCP server to give a possible IP address to the machine
* DHCP Request: This packet is sent from the client machine that takes the offered IP address and requests to lease it.
* DHCP ACK: Assigns the IP to the machine.
