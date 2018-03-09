## Installing PowerShell
[Already have PowerShell installed? Jump straight to installing the JumpCloud PowerShell module](https://github.com/TheJumpCloud/support/wiki/Installing-the-JumpCloud-PowerShell-Module#installing-the-jumpcloud-powershell-module)
#### Visual learner?

| YouTube Installation Tutorials | 
| ------------- | 
|[Windows - Installing the JumpCloud PowerShell Module](https://youtu.be/bWYTcMwQFgw)|
|[Mac - Installing PowerShell AND the JumpCloud PowerShell Module](https://youtu.be/d0SHQ2Ji4HY)|
|[Linux - Installing PowerShell AND the JumpCloud PowerShell Module](https://youtu.be/K4cSyXUOwlE)|

If you're on a Windows machine Windows PowerShell comes preinstalled and can be accessed by typing 'PowerShell' into the Windows search bar and selecting the PowerShell application.

In order to install the JumpCloud module from the PowerShell gallery on Windows, you must be running Windows Powershell version 5.0 or greater and have your Execution Policy set to at least RemoteSigned. 

The PowerShell command $PSVersionTable will show what version of PowerShell is installed on a local machine. The 'PSVersion' will reveal the version number when using this command.

```PowerShell

PS C:\Users\buster> $PSVersionTable

Name                           Value
----                           -----
PSVersion                      5.1.16299.64
PSEdition                      Desktop
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0...}
BuildVersion                   10.0.16299.64
CLRVersion                     4.0.30319.42000
WSManStackVersion              3.0
PSRemotingProtocolVersion      2.3
SerializationVersion           1.1.0.1



```

On Windows Machines the 'Execution Policy' must be set to at least 'RemoteSigned' in order to load the module. The module will install if the Execution Policy is set to 'Unrestricted' or 'ByPass' as well. To see the Execution Policy run the command 'Get-ExecutionPolicy'. To set the Execution Policy run the following command in a Windows PowerShell session launched with Administrator permissions:

```
Set-ExecutionPolicy RemoteSigned
```

**If you are on Mac or Linux** follow [this link](https://github.com/PowerShell/PowerShell#get-powershell) to download the installation package for your desired platform by clicking on the hyperlink for the installation media under the 'Downloads' header of the linked table.

If you wish to install PowerShell via the command line find steps for competing this on Mac using Homebrew [here](https://github.com/PowerShell/PowerShell/blob/master/docs/installation/linux.md#macos-1012).

Once PowerShell is installed PowerShell can be accessed within the terminal application on Mac or Linux system by typing: **pwsh**

```PowerShell

MBP-d3v:~ scottd3v$ pwsh                                                                

PowerShell v6.0.0-rc
Copyright (c) Microsoft Corporation. All rights reserved.

https://aka.ms/pscore6-docs

Type 'help' to get help.

PS /Users/scottd3v>
```

You will be able to tell you are running PowerShell because the root of your terminal command line will switch to *PS* as seen below.

Before calling PowerShell using the ***pwsh*** command:


```PowerShell
MBP-d3v:~ scottd3v$
```

After

```PowerShell
PS /Users/scottd3v> 
```

## Installing the JumpCloud PowerShell Module

From a Windows PowerShell window or a terminal window on Mac and Linux which you have launched PowerShell by calling **pwsh** run the command:

```PowerShell
PS /Users/sreed> Install-Module JumpCloud -Scope CurrentUser
```

**Press Y at the prompt to install**

```PowerShell
Untrusted repository
You are installing the modules from an untrusted repository. If you trust this repository, change its InstallationPolicy value by running the Set-PSRepository
cmdlet. Are you sure you want to install the modules from 'PSGallery'?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N"):

```

To see the available commands in the JumpCloud Module run:

```PowerShell
PS /Users/sreed/Git/support> Get-Command -Module JumpCloud                                                       

CommandType     Name                                               Version    Source                            
-----------     ----                                               -------    ------                            
Function        Add-JCSystemGroupMember                            1.1.0      JumpCloud                         
Function        Add-JCSystemUser                                   1.1.0      JumpCloud                         
Function        Add-JCUserGroupMember                              1.1.0      JumpCloud                         
Function        Connect-JCOnline                                   1.1.0      JumpCloud                         
Function        Get-JCCommand                                      1.1.0      JumpCloud                         
Function        Get-JCCommandResult                                1.1.0      JumpCloud                         
Function        Get-JCGroup                                        1.1.0      JumpCloud                         
Function        Get-JCSystem                                       1.1.0      JumpCloud                         
Function        Get-JCSystemGroupMember                            1.1.0      JumpCloud                         
Function        Get-JCSystemUser                                   1.1.0      JumpCloud                         
Function        Get-JCUser                                         1.1.0      JumpCloud                         
Function        Get-JCUserGroupMember                              1.1.0      JumpCloud                         
Function        Import-JCUsersFromCSV                              1.1.0      JumpCloud                         
Function        Invoke-JCCommand                                   1.1.0      JumpCloud                         
Function        New-JCImportTemplate                               1.1.0      JumpCloud                         
Function        New-JCSystemGroup                                  1.1.0      JumpCloud                         
Function        New-JCUser                                         1.1.0      JumpCloud                         
Function        New-JCUserGroup                                    1.1.0      JumpCloud                         
Function        Remove-JCCommandResult                             1.1.0      JumpCloud                         
Function        Remove-JCSystem                                    1.1.0      JumpCloud                         
Function        Remove-JCSystemGroup                               1.1.0      JumpCloud                         
Function        Remove-JCSystemGroupMember                         1.1.0      JumpCloud                         
Function        Remove-JCSystemUser                                1.1.0      JumpCloud                         
Function        Remove-JCUser                                      1.1.0      JumpCloud                         
Function        Remove-JCUserGroup                                 1.1.0      JumpCloud                         
Function        Remove-JCUserGroupMember                           1.1.0      JumpCloud                         
Function        Set-JCSystem                                       1.1.0      JumpCloud                         
Function        Set-JCSystemUser                                   1.1.0      JumpCloud                         
Function        Set-JCUser                                         1.1.0      JumpCloud  

```

#### To learn about the commands

PowerShell has a built in help system. To use this system type' Help 'The Command' -full' to see the full help inside the terminal

Example:
```PowerShell
PS /Users/sreed> Help Get-JCUser -Full
```
Or run Help 'The Command' -online' to see the help in a web browser

Example:
```PowerShell
PS /Users/sreed> Help Get-JCUser -Online
```

If you get stuck inside the help press 'Q' to exit

```PowerShell
<U+FEFF>
(END)
```
### [Using the JumpCloud PowerShell module](https://github.com/TheJumpCloud/support/wiki/Using-the-JumpCloud-PowerShell-Module)
