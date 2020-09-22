In order to do this, you must access the /etc/ssh/sshd_config file with vi

Edit the line that says "#PermitRootLogin yes" to "PermitRootLogin no". (YOU MUST GET RID OF THE HASHTAG)

From there, execute the command ":wq" from vi

After this, execute the command systemctl restart sshd

If you now try to access the root shell from another computer using SSH, the connection will be closed immediatly.

To access the root shell, you must use another user.

This doesn't really help keeping someone from getting root shell, but it prevents them from getting in directly using the root shell. 