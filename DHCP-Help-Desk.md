To add DHCP to the file server rather than its own DHCP box, you must do the following:

First you must add the feature and service to the FS01 box through Active directory server manager. You would have to add the features DHCP Server. This will install the files to FS01.

You then need to configure a few things on server manager up at the flag icon. All you would have to do is add a user account you would like to use with it.

Then you can switch to FS01 and you want to put yourself in powershell by inputting "powershell" into the console window.

From here, you want to use the command "Add-DhcpServerv4Scope". This will open a couple options where you can set the start range and the end range of the DHCP settings. In this case, I used 10.0.5.150 to 10.0.5.200 as from the assessment. I then set the subnet mask to 255.255.255.0

Finally, you want to configure the service to work with the DNS server. All you have to do is use the command: "Set-DhcpServerv4OptionalValue -DnsServer 10.0.5.6" to set the DNS server and then the command "Add-DhcpServerInDC -DNSName joseph.local" to configure this correctly.

Once this is all set, you can then go to WKS and reconfigre the network adapter settings to then use DHCP automatically. The DNS server setting should still be set to 10.0.5.6

Make sure that DHCP server tools are installed on AD01

Commands:

powershell - makes a Command line window into a powershell.

Add-DhcpServerv4Scope - Allows the user to set the subnet mask and range of DHCP

Set-DhcpServerv4OptionalValue -DnsServer 10.0.5.6 - This sets the DNS server for the DHCP service

Add-DhcpServerInDC -DNSName joseph.local - This sets the DNS hostname to the DHCP service



