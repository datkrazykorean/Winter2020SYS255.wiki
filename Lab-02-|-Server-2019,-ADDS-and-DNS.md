Make sure to always wire the servers that you are using to the correct VM or workstation.

Active directory is a server that holds data that can be shared between two or more users at the same time.

Ctrl + Alt + Del does not work in vsphere, instead, there is a button in the top right corner if a VM asks for it

Server Manager for Windows server opens automatically on startup. Otherwise, just search for it in the search bar.

To configure network adapter settings, you should be able to access the properties of them from Server Manager. It should be where Ethernet0 or other subsequent adapters are shown.

Changing the name of the server requires a restart

Because the user has been an administrator, the output of "whoami" should have /administrator at the end of the name

To add the Active Directory Domain Service, click on the manage button in the top right corner of Server manager and click "Add Roles and Features". From there, use the wizard to configure until you get to the server roles section. This is where you can add services to this particular server.


