$PATH is important because it tells the bash interpreter which directories to scan for applications that are represented by the command you use.

to create file, use the touch command.

using the .sh file extension allows the file you create to be run by bash.

By piping things in commands like | grep, you can search for entries in a file that have a specific string within it. This is useful for finding things like groups in log files.

Scripting with one line can produce many pieces of information in one command.

To install "tree", use the command, sudo yum install tree.

You can use {} to execute the command multiple times for different things. For instance, in the lab we used it to create 3 different directories that have 2 subfolders. "mkdir -p bashstuff/{dira,dirb,dirc}/sub1/sub2

When looping in a script, (seq 1 10) will initialize the loop and use the variable in the loop depending on how you choose to use it.

You can define variables in a bash script using $. This will allow the user to input their own parameters into your script.



Commands and terms:

env - lists all environment variables

ls -la - shows all hidden files of a directory

history - shows the last commands used by the shell.

/etc/passwd - This location on Linux lists all the user login accounts for the system and can be used to map user IDs.
https://linux.die.net/man/5/passwd

bash - shell for GNU operating system. Can be used to execute .sh scripts in a command line and natively works with Linux.
https://www.gnu.org/software/bash/manual/html_node/What-is-Bash_003f.html#:~:text=Bash%20is%20the%20shell%2C%20or,Labs%20Research%20version%20of%20Unix.






