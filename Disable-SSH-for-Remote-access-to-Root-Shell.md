In order to do this, you must access the /etc/ssh/sshd_config file with vi

Edit the line that says "#PermitRootLogin yes" to "PermitRootLogin no". (YOU MUST GET RID OF THE HASHTAG)

From there, execute the command ":wq" from vi

After this, execute the command systemctl restart sshd

If you now try to access the root shell from another computer using SSH, the connection will be closed immediately or you will be denied permission.

To access the root shell, you must use another user.

This doesn't really help keeping someone from getting root shell, but it prevents them from getting in directly using the root shell. 

Use id -u [username, root, _] to see the UID of a specific user account on the machine.

**Deliverable 2.  Figure out how to determine what roots uid (user id is).  What is it and based on the logs, what logic is used to prevent root's login?**

The User id for the root user is 0. The logic behind this is that now that the root shell is no longer accessible from ssh, the UID required to access the machine through SSH is 1000 and above. To explain this further, the user that I created for this machine so I don’t have to use the default password every time I log in has a user ID of 1000. This meets the requirements whereas a UID of 0 does not meet the requirements.