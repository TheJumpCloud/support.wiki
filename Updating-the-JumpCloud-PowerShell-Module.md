## Updating the JumpCloud PowerShell Module

To manually update the JumpCloud PowerShell module when a new version is avaliable run the below commands

```PowerShell

PS > Uninstall-Module JumpCloud

PS > Install-Module JumpCloud -scope currentuser 

```

When asked if you're sure you wish to install the module enter '**Y**'

IMPORTANT: After updating the module you must close and then reopen your PowerShell session to access the updated module.

## How to see what version of the module you have installed

To see what version of the JumpCloud PowerShell module you have installed run the below command: 

```PowerShell

PS > Get-InstalledModule -Name JumpCloud 
```

## What is the current version of the module?

To query the current version of the JumpCloud PowerShell module reference the [JumpCloud Module Change Log](https://github.com/TheJumpCloud/support/blob/master/PowerShell/ModuleChangelog.md)
