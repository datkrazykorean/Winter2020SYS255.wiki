Powershell specifically uses CMDlets. CMDlets are similar to commands that are used on Windows as well as Linux but is unique to Powershell. This is an object-oriented language.

You can use loops within Powershell. To invoke it, just start writing a loop on the command line and powershell will allow you to add properties to the loop. I believe that this is designated by {}. 

Alias's are really useful in powershell. They allow the user to define a command with their own string and allow it to call another command. We did this to set "ifconfig" to pull up ipconfig as an example. So, as long as the session is open, you can use the string ifconfig to pull up the cmdlet ipconfig like you are in Linux.

When scripting in Powershell, $ designates a new variable. This becomes very useful when using things like foreach loops so you can move through records or lists. 

Parameters allow the user to script in options to the syntax so that you can further add more functionality to the cmdlet.

To set more than one parameter in a script, you can use the syntax: param ([String] $param1, [String] $param2)

When scripting, and especially with parameters, it is crucial to use the correct syntax as Powershell absolutely hates things that arent correct.

Enter-PSSession will allow you to connect to an active directory computer using Powershell and invoke powershell on that machine using the current AD user.

ScriptBlocks help with adding scripts to other cmdlets on PS



Terms and commands:

CMDLet - A command used in Powershell that allows for object-oriented programming
Joe Eastman

Alias - An alias is a way in Powershell to set a user-specified string as a command in powershell during a session.
Joe Eastman

Set-Alias: allows the user to create and set an alias with a specified name to execute a value. 

notepad - This command in Powershell allows you to create a text file in notepad. 

Set-ExecutionPolocy -Scope CurrentUser RemoteSigned: This cmdlet will allow the user to execute local powershell scripts.

New-ADUser - Adds a user to the current active directory

Get-ADGroup -Identity: Shows properties of a particular AD group

Add-ADUser -Name: Adds a new user to the active directory. You can find the users in the User's folder of your Active directory by default.

