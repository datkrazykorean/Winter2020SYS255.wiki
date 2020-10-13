NTFS = Local Permissions

Server core refers to a stripped down version of Windows Server. For the most part, it has the same functionality minus the GUI

To set IP address and other network settings, use the sconfig command. Through this window, you can change most server settings within one menu

Remember the domain admin account is joseph.mccormack-adm

Remember the domain is joseph.mccormack

You must restart the server to finalize all the settings you configured; specifically the domain once it is added.

It should be mentioned that the server is ready for the domain even though the lab would say otherwise. This is because once the server joins the domain joseph.local, DHCP assigns an IP address to it so that it initially works.

In order to change the network adapter settings, it should just be option 8 and all the options are available as if you went to the IPv4 settings in regular GUI.

To add RSAT tools, you must go to manage in the Active Directory machine. From manage, add roles and features. After that, you can use the defaults until you get to features. In features, find the Remote Server Administration tools section and make sure that File Service Tools/File Server Resource Manager Tools is enabled. Finally, install the features.

After the tools have been installed. You must join FS01 with the active directory. To do this, you have to right click on All Servers within active directory and search for FS. Once it has found the server, assuming that it is configured for the domain, you can add it to the active directory.

Refer to the last tech journal entry for organizational units and security groups.

You can create OUs in the Active Directory Users and Computers window in AD01. For this lab, we created a SYS-255 OU. Inside that, we have the OUs Computers, Users, and Groups. We then created a new group within Groups making it a global security group. Then, we added Bob and Alice as users within the Users OU. Alice was then joined to the new global security group.

Now that FS01 is configured and joined to AD01, you can then right click on FS01 in the All Servers tab in Server manager to then add role and features from AD01. For the lab, we added File server Resource Manager role to FS01.

On FS01, run the command netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes. This command will add and enable a new firewall rule on FS01 for the server role that we just installed.

To test if this works, go to the File and Storage Services tab on the far left of Server Manager. Go to the Servers tab and right click on FS01 to then get into the File Server Resource Manager. If this works, then the firewall is allowing a remote connection. Cool

Now we must create a share drive to use on the active directory. To do this, go to the shares tab of the File and Storage Services tab that we were just in and right click on white space. You pretty much want to select the server FS01 and then create the name of the share drive.

Make sure in the permissions section, you add just the group that you want access to the drive. In this case, the Sales-Users will only allow Alice to see the drive and Bob will not.

In order to map the drive using the Security Group, Sales-Users, you must go to Group Policy Management in AD01. From there, you have to go to Forest: joseph.local>Domains>joseph.local>SYS-255>Groups, and then create a new GPO (Group Policy Object). IN this wizard, name it and then create it. From there, right click and edit the policy. You want to then navigate to User Configuration>Preferences>WIndows Settings>Drive Maps, and then right click to create a new mapped drive. Keep everything at default except for the location of the drive. You should be able to put in the shared location into the location box to map the drive. You also want to change the drive letter to something. In this case, it was S:. After this, click on the common tab at the top of the window and select "Run in logged-on user's security context" and Item-Level targeting. Then, click Targeting. From there, right click and add a targeting item. SInce we are adding the Sales-Users security group, click security group. Map the Sales-Users group and it should be all set. Reset the AD and profit.

You want to make sure that the policy applies to the users and the group at the same time otherwise the policy wont work. This can be done by adding the GPO to the folder with both in it. In this case, SYS-255.



_**Commands and Terms:**_

**sconfig** - allows the user to set most network configurations including the IP, Subnet Mask, Default Gateway, DNS Server, and the server/host name, within server core.

**gpresult /r** will show the group policy info for the user currently logged in. Here you can see that the policy was applied and the drive has been mapped.

**gpupdate /force** will force the group policies on the AD to update.

**RSAT** - Remote Server Administration Tools - This is a component for Windows Server that allows you to manipulate other computers that also happen to run the same OS.

https://searchwindowsserver.techtarget.com/definition/RSAT-Microsoft-Remote-Server-Administration-Tools#:~:text=RSAT%20(Remote%20Server%20Administration%20Tools,also%20running%20that%20operating%20system.&text=RSAT%20allows%20administrators%20to%20run,features%2C%20roles%20and%20role%20services.

**netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes**:
This command will update the firewall rules to add and enable the Remote File Server Resource Manager Management server role to FS01.

Local Path To Share: C:\Shares\Sales
Remote path to share: \\FS01-joseph\Sales



