# Set-JCUserGroupLDAP

## SYNOPSIS

The Set-JCUserGroupLDAP command adds or removes a JumpCloud user group and the members to/from the JumpCloud LDAP directory.

## SYNTAX

```
Set-JCUserGroupLDAP [-GroupName] <String> -LDAPEnabled <Boolean> [<CommonParameters>]
```

## DESCRIPTION

By default a JumpCloud user group and it's members are not added to the JumpCloud LDAP directory. To add a JumpCloud user group and its members to JumpCloud LDAP from within the admin console this can be toggled via the checkmark under the 'directories tab' for each user group.

Alternatively this can be done using the 'Set-JCUserGroupLDAP' command and by leveraging this command with the 'Get-JCGroup -type User' command modifying JumpCloud User Group LDAP membership can be done in bulk.


## EXAMPLES

### Example 1
```powershell
Set-JCUserGroupLDAP -GroupName Developers -LDAPEnabled $true
```
Adds the JumpCloud group 'Developers' (**Group names are case sensitive**) and the members of this group to JumpCloud LDAP directory.

### Example 2
```powershell
Set-JCUserGroupLDAP -GroupName Developers -LDAPEnabled $False
```
Removes the JumpCloud group 'Developers' (**Group names are case sensitive**) and the members of this group from the JumpCloud LDAP directory.

### Example 3
```powershell
Get-JCGroup -Type User | Set-JCUserGroupLDAP -LDAPEnabled $true
```
This command users the 'Get-JCGroup -Type User' command to pass all JumpCloud user groups to the 'Set-JCUserGroupLDAP' command and enables JumpCloud LDAP for all user groups within a JumpCloud tenant.

### Example 4
If you wish to turn off JumpCloud LDAP for all groups for troubleshooting purposes it is best practice to keep the JumpCloud users within the LDAP directory through a single group and then exclude this group from the batch turn off.

In this example the JumpCloud user group 'ldap' (**Group names are case sensitive**) contains all JumpCloud users and is bound to the LDAP directory.

The JumpCloud user group named 'ldap' is excluded from the LDAP 'turn off' which preserves all users UUIDs and LDAP attributes.

To create this group run the below commands


```PowerShell

New-JCUserGroup -GroupName 'ldap'

```

Creates the JumpCloud user group 'ldap'

```PowerShell

Get-JCUser | Add-JCUserGroupMember -GroupName ldap

```

Adds all JumpCloud users to the JumpCloud group 'ldap' (This may take up to 1 minute per 100 users)

```PowerShell

Set-JCUserGroupLDAP -GroupName 'ldap' -LDAPEnabled $true

```

Enables LDAP for the JumpCloud user group named 'ldap'

```PowerShell

Get-JCGroup -Type User | Where-Object Name -ne 'ldap' | Set-JCUserGroupLDAP -LDAPEnabled $false
```

Turns off LDAP for all groups except the JumpCloud user group 'ldap'

## PARAMETERS

### -GroupName

The JumpCloud GroupName

```yaml
Type: String
Parameter Sets: (All)
Aliases: name

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -LDAPEnabled

A boolean $true/$false value to enable or disable LDAP for a group


```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```
