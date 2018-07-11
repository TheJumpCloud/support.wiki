# Backing up JumpCloud Directory Information to CSV

All JumpCloud Directory information can be accessed via the [JumpCloud API](https://docs.jumpcloud.com). The JumpCloud PowerShell module is a wrapper for this API that can be used to access JumpCloud Directory information not readily available within the JumpCloud Admin console. Admins can use the native PowerShell command "Export-CSV" to easily generate backup reports from the results generated from commands within the JumpCloud PowerShell module.

[This script](https://github.com/TheJumpCloud/support/blob/master/scripts/windows/JumpCloudCSVBackup.ps1) uses commands within the JumpCloud PowerShell module to export user, system user, system, system group, and user group information to CSV files.

Need to install the JumpCloud PowerShell module? The module can be installed on Mac, Windows, and Linux in a [few quick steps](https://github.com/TheJumpCloud/support/wiki/Installing-the-JumpCloud-PowerShell-Module). 

By default the script will backup all users, system users, systems, user groups, system groups to separate CSV files.

If you wish to only back up specific items at the bottom of the script you will see this line

```
Invoke-JCBackup -Users -SystemUsers -Systems -UserGroups -SystemGroups
```

To remove an item from being backed up simply remove the parameter(s)

For example, this example would only backup users and user groups

```
Invoke-JCBackup -Users -UserGroups 
```

Find more information on how the [linked script](https://github.com/TheJumpCloud/support/blob/master/scripts/windows/JumpCloudCSVBackup.ps1) works with the following information which breaks down and explains each of the PowerShell commands used to back up items in the backup script.

### Backing up JumpCloud User Information

JumpCloud user information can be queried using the JumpCloud PowerShell module command [Get-JCUser](https://github.com/TheJumpCloud/support/wiki/Get-JCUser)

This command will by default return all JumpCloud user properties.

To export only the JumpCloud user information presented within the JumpCloud admin console ("First Name", "Last Name", "Username" and "Email") use the '-returnProperties' parameter of the Get-JCUser command as shown below.

**Note** JumpCloud unique IDs (_id) are always returned when using the Get-JCUser command. 

```PowerShell

Get-JCUser -returnProperties firstname, lastname, username, email | Export-CSV -Path "JumpCloudUsers_$(Get-Date -Format MMddyyyy).CSV" -NoTypeInformation 

```
This command will export all JumpCloud users first name, last name, username, id, and email to a CSV file named JumpCloudUsers_CurrentDate.CSV created within the directory where the command is run. 

If enforcing UID/GID consistency and you wish to export this information run the following command:

```PowerShell

Get-JCUser -returnProperties firstname, lastname, username, email, unix_uid, unix_guid | Export-CSV -Path "JumpCloudUsers_$(Get-Date -Format MMddyyyy).CSV" -NoTypeInformation 

```
This command will export all JumpCloud users first name, last name, username, id, email, unix_guid, and unix_uid to a CSV file named JumpCloudUsers_CurrentDate.CSV created within the directory where the command is run. 

To export all information describing JumpCloud users to CSV some additional object expansion must be done. 

The properties "attributes", "addresses", "phonenumbers" and "ssh_keys" of JumpCloud users are returned as nested objects via the JumpCloud PowerShell module.

This means that if the objects are not expanded before exporting to CSV they will simply display as a 'System.Object[]' in the output CSV file.

To account for this find the below example which expands each nested object using PowerShell calculated properties and converts the objects to the JSON format. 

**Note** the backtick '`' escape character is used to break this command into multiple lines for readability. 

```PowerShell

Get-JCUser | Select-Object * , `
@{Name = 'attributes'; Expression = {$_.attributes | ConvertTo-Json}}, `
@{Name = 'addresses'; Expression = {$_.addresses | ConvertTo-Json}}, `
@{Name = 'phonenumbers'; Expression = {$_.phonenumbers | ConvertTo-Json}}, `
@{Name = 'ssh_keys'; Expression = {$_.ssh_keys | ConvertTo-Json}} `
-ExcludeProperty attributes, addresses, phonenumbers, ssh_keys | Export-CSV -Path "JumpCloudUsers_$(Get-Date -Format MMddyyyy).CSV" -NoTypeInformation 

```

This command will gather and format all JumpCloud user information and export it to a CSV file named JumpCloudUsers_CurrentDate.CSV created within the directory where the command is run. If you wish to exclude certain user properties you can append the '-ExcludeProperty' list with the properties you wish to exclude. 

### Backing up JumpCloud System User Information

JumpCloud system user associations can be queried using the JumpCloud PowerShell module command [Get-JCSystemUser](https://github.com/TheJumpCloud/support/wiki/Get-JCUser)

The Get-JCSystemUser command will show all JumpCloud users associated with a specific JumpCloud System using the JumpCloud System ID. 

To export all JumpCloud system user information to CSV use the following example.

The property "BindGroups" is returned as a nested object via the JumpCloud PowerShell module.

This means that if the object is expanded before exporting to CSV it will simply display as a 'System.Object[]' in the output CSV file.

To account for this the "BindGroups" property is expanded using a PowerShell calculated property. 

```PowerShell

Get-JCSystem | Get-JCSystemUser | Select-Object -Property * , @{Name = 'BindGroups'; Expression = {$_.BindGroups | ConvertTo-Json}} -ExcludeProperty BindGroups | Export-CSV -Path "JumpCloudSystemUsers_$(Get-Date -Format MMddyyyy).CSV" -NoTypeInformation 

```
This command will gather and format all JumpCloud system user associations and export them to a CSV file named JumpCloudSystemUsers_CurrentDate.CSV created within the directory where the command is run. 

### Backing up JumpCloud System Information

JumpCloud system information can be queried using the JumpCloud PowerShell module command [Get-JCSystem](https://github.com/TheJumpCloud/support/wiki/Get-JCSystemUser)

This command will by default return all JumpCloud system properties.

**Note** The properties JumpCloud System ID (_id) and lastContact are always returned when using the Get-JCSystem command. 

To only return and export specific system properties to CSV use the '-returnProperties' parameter of the Get-JCSystem command. 

```PowerShell
Get-JCSystem -returnProperties hostname, os, version, serialNumber, remoteIP, systemTimezone | Export-CSV -Path "JumpCloudSystems_$(Get-Date -Format MMddyyyy).CSV" -NoTypeInformation 
```
This command will export all JumpCloud Systems hostname, os, version, serial number, remoteIP, system time zone, system id, and last conntect time to a CSV file named JumpCloudSystems_CurrentDate.CSV created within the directory where the command is run. 

The properties "networkInterfaces" and "sshdParams" of JumpCloud systems are returned as nested objects via the JumpCloud PowerShell module.

This means that if the objects are not expanded before exporting to CSV they will simply display as a 'System.Object[]' in the output CSV file.

To account for this find the below example which expands each nested object using PowerShell calculated properties and converts the objects to the JSON format. 

**Note** the back tick '`' escape character is used to break this command into multiple lines for readability. 

```PowerShell
Get-JCSystem | Select-Object *, `
@{Name = 'networkInterfaces'; Expression = {$_.networkInterfaces | ConvertTo-Json}}, `
@{Name = 'sshdParams'; Expression = {$_.sshdParams | ConvertTo-Json}} `
-ExcludeProperty networkInterfaces, sshdParams, connectionHistory | Export-CSV -Path "JumpCloudSystems_$(Get-Date -Format MMddyyyy).CSV" -NoTypeInformation 
```

This command will gather and format all JumpCloud system information and export it to a CSV file named JumpCloudSystems_CurrentDate.CSV created within the directory where the command is run. If you wish to exclude certain system properties you can append the '-ExcludeProperty' list with the properties you wish to exclude. 


### Backing up JumpCloud User Groups

JumpCloud user group membership can be queried using the JumpCloud PowerShell module command [Get-JCUserGroupMember](https://github.com/TheJumpCloud/support/wiki/Get-JCUserGroupMember)


```PowerShell
Get-JCGroup -Type User | Get-JCUserGroupMember | Export-CSV -Path "JumpCloudUserGroupMembers_$(Get-Date -Format MMddyyyy).CSV" -NoTypeInformation 
```
This command will save all JumpCloud user groups and the group members to a CSV file named JumpCloudUserGroupMember_CurrentDate.CSV created within the directory where the command is run.

### Backing up JumpCloud System Groups

JumpCloud system group membership can be queried using the JumpCloud PowerShell module command [Get-JCSystemGroupMember](https://github.com/TheJumpCloud/support/wiki/Get-JCSystemGroupMember)

```PowerShell
Get-JCGroup -Type System | Get-JCSystemGroupMember | Export-CSV -Path "JumpCloudSystemGroupMembers_$(Get-Date -Format MMddyyyy).CSV" -NoTypeInformation
``` 

This command will save all JumpCloud system groups and the group members to a CSV file named JumpCloudSystemGroupMember_CurrentDate.CSV created within the directory where the command is run.
