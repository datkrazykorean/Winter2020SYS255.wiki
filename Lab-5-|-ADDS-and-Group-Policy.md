To create an organizational unit within Active Directory, go to Local Server and open the Users and Computers menu. From there, right click where you would like to create the Ou and select new and then to Organizational Unit. From there, follow the wizard.

You can then move other objects into these OUs in order to create policies for the group rather than the user individually.

To create a group policy, usually you want to make them in the groups folder, like the one we made for this lab. From there, right click and create a new group.

To add users to a group policy, right click on a newly made policy and go to properties. From there, you can go to the "Members" ribbon and add the users.

It might be in your best interest to name the group policies to what they do as you could have multiple ones on the same active directory.

Setting group policies on the AD is domain-level. You can define user-level policies by clicking on Tools in Server Manager and going to Group Policy Management.

When in this window, it may look like a mirror of the User and Computer settings we configured before. The takeaway is that the actual accounts and computers are not in this hierarchy but will let you apply policies to the OUs.

To create a group policy, right click on the OU that you wanna apply it to and click on the first option.

You must add the group policy to the Security filtering section of the GPO in order for it to be linked. For this lab, we did this to sys255-desktop and linked custom-desktop to the Security filtering section. We then took out Authenticated users to only apply this to a select few (Alice, Bob).

To edit individual policies, you have to edit the GPO we made. You can do this by editing the policy within Group Policy Management.

If we wanted to get rid of something on the desktop for the user, go to user configuration and go to policies. In that tree, get to Desktop under Administrative Template and find the one you want to edit. Or, you can create one. For recycle bin removal, it is already made.

alice password for WKS-01: Au274327!!

In order to disable Window's "Last Login Feature", where the users that have already signed on the computer's accounts are still listed, you must create a GPO in the Computers OU. You then have to add Domain Computer's group and remove the Authenticated User's Group

You can then edit this policy to disable this feature by editing it and going to ComputerConfiguration>Policies>WindowsSettings>SecuritySettings>LocalPolicies>SecurityOptions

Joseph McCormack administrator account: joseph.mccormack-adm@joseph2.local 

Terms:

Ou: Ou stands for Organizational Unit. This is a way to classify objects (or users) in an Active Directory. Normally, you see this as folders.
Source - Joe Eastman

Group Policy Objects (GPOs): A collection of policy settings in an Active Directory or file system.
Source - https://docs.microsoft.com/en-us/previous-versions/windows/desktop/policy/group-policy-objects

Commands:
* gpresult (/scope computer /r): Will show the group policy that is applicable to the one you put in the command.

* gpupdate (/force): updates the group policies for a machine

+++++++++

Plan to prepare for assessment:

* Observe the PowerPoint for this week as to what to study
* Take a look at the tech journals for the past week to make sure that there are instructions as to how to do things
* Know certain commands and their syntax's to quickly get things done.
* Possibly write out a plan ahead of time to ensure that time does not elapse too quickly.
* Look through all the lecture powerpoints to make sure my info is consistent with Joe's info.
* Cry

