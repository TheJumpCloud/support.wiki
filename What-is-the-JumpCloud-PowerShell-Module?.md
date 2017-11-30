## What is the JumpCloud PowerShell Module?

If you read the article on 'Link What PowerShell is' then you know that PowerShell is is a task automation and configuration management framework from Microsoft that was made **open-source** and **cross-platform** on August 18th 2016.

A PowerShell module is a set of related PowerShell commands that are grouped together and can be installed on a machine running PowerShell.


The [JumpCloud PowerShell Module](https://www.powershellgallery.com/packages/JumpCloud/) is a set of PowerShell commands that allow JumpCloud administrators to interact with their JumpCloud directory.

The JumpCloud PowerShell module is at its core a wrapper for the [JumpCloud API](https://docs.jumpcloud.com/) and communicates with the JumpCloud API using the [Invoke-RestMethod](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-restmethod?view=powershell-5.1) PowerShell command over HTTPS. 

Common administrative tasks that can be automated or scripted using the JumpCloud PowerShell module include

* Importing JumpCloud users from a .csv file
* Creating and removing JumpCloud users
* Resetting a JumpCloud user password
* Unlocking or locking a JumpCloud user account
* Disabling and enabling JumpCloud user accounts
* Adding or removing members from a JumpCloud Group
* Triggering JumpCloud Commands
* Reading the output of JumpCloud Commands


### Sold? 
Check out [[Installing the JumpCloud PowerShell Module]]