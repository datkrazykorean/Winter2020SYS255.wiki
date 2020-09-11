Make sure to always wire the servers that you are using to the correct VM or workstation.

Active directory is a server that holds data that can be shared between two or more users at the same time.

Ctrl + Alt + Del does not work in vsphere, instead, there is a button in the top right corner if a VM asks for it

Server Manager for Windows server opens automatically on startup. Otherwise, just search for it in the search bar.

To configure network adapter settings, you should be able to access the properties of them from Server Manager. It should be where Ethernet0 or other subsequent adapters are shown.

Changing the name of the server requires a restart

Because the user has been an administrator, the output of "whoami" should have /administrator at the end of the name

To add the Active Directory Domain Service, click on the manage button in the top right corner of Server manager and click "Add Roles and Features". From there, use the wizard to configure until you get to the server roles section. This is where you can add services to this particular server.

After it has been added to the server, you should see a flag in the top right hand corner. Click on that to configure the forest for the AD DS.

Windows Server does not configure DNS out of the box. To configure DNS manually, right click on the server name in the DNS menu within Server Manager. Then, select DNS Manager.

Naming is important, and making sure you use the correct name is even more important. Make sure that when you are configuring anything that you use the correct hostname and domain.

Understand that every module on the server is going to run through Active Directory. 

The way that this is set up currently is that there is a DNS server inside of the Active Directory. This will make looking up things by name rather than its IP possible on the local server. We already configured the firewall to use the Google DNS (8.8.8.8). Meaning, if the DNS server inside active directory does not find what it is looking for, the request goes then to the firewall which then goes to the Google DNS. This is how you get to internet sites.

You can add a user to a domain by going through the same settings to change the computer name.


Terms:

Active Directory - A system originating in Windows Server that allows network admins to create and manage domains, users and other network objects. This allows a network admin to create groups for users as well and select access controls for individual users or groups of them.
https://techterms.com/definition/active_directory

Promotion - Refers to making a server into a domain controller. The controller itself controls the domain through domain services like active directory for example.
Source: Joe Eastman

Forest - A forest basically is a bunch of domain trees (file hierarchy) that do not form a contiguous namespace. All of the trees in the metaphorical forest share similar configurations.
https://docs.microsoft.com/en-us/windows/win32/ad/forests#:~:text=A%20forest%20is%20a%20set,transitive%20hierarchical%20Kerberos%20trust%20relationships.
