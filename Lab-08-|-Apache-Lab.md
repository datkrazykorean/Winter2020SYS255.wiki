To disable root ssh access, VI into etc/ssh/sshd_config file and set permitrootlogin to no.

To change the hostname of a Linux server, find /etc/hostname and edit the host name in VI.

Remember to add a DNS record afterwords

NMTUI will allow you to change network configuration in CENTOS.

IP: 10.0.5.4

To install HTTPD on Linux, use the command "yum install httpd"

You must configure the firewall on the web01 machine to work with ports 80 and 443 (HTTP / HTTPS). To do this, you must use the commands: "firewall-cmd --permanent --ad-service=[http/https]" with the command "firewall-cmd --reload". This will add the services to the firewall and then restart the firewall with updated rules.

After you subsequently change the IP on wks01-joseph to something that works with the AD, given that someone stole the DHCP box, you can then use the wks machine to connect to HTTP://web01-joseph to get to the apache web server.

You have to remove /etc/httpd/conf.d/welcome.conf in order for a HTML file to be read by Apache.

You can put HTML files that you intend to work on the web server by using the directory /var/www/html. Here, you can put any HTML file.

You can also put PHP files in that same folder once it is installed using "yum install PHP". 

In order to join the web01 box to the active directory, you must first run the command, "sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd". This will install realmd and all the necessary components in order for realmd to work. Once that is installed, you can then execute the command, "realm join --user=joseph.mccormack-adm@joseph.local joseph.local" to then add the domain as well as a domain user. This will now allow you to log into this web server with an active directory user.

Commands:

yum install httpd - installs packages for Apache server

yum install PHP - installs PHP

sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd - installs realmd and all modules needed for it to work.

systemctl restart [httpd/network/etc] - Best friend command, used to restart services running on server.

nmtui - Configures network connection and hostname for CentOS

rm - remove file



