To create a new user, use the command useradd and then the name

To set a password for a user, use the command passwd [name].

To create a group, use the command groupadd and then the name.

To add a user to a group, use the command usermod -aG [group] [user]

ls -ld [directory] will display the files within a directory or for a single file as well as the permissions and the owner/groups.

id -nG [name] will display the groups that a user is a part of.

chmod is the command to use to change permissions for a file or directory. Syntax: chmod [xxx] [file/directory]

chgrp is the command to use to change a file's assigned group. Syntax: chgrp [group] [directory/file]

If you don't want anybody other than the group and the root user to be able to access a file or directory, make sure that the last octal number when setting chmod is 0.

Remember to use Octal when setting permissions for a file or directory



