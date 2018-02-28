# Get-JCUser

## SYNOPSIS

Returns all JumpCloud Users within a JumpCloud tenant or searches for a JumpCloud User by 'username', 'firstname', 'lastname', or 'email'.

## SYNTAX

### ReturnAll (Default)
```
Get-JCUser [<CommonParameters>]
```

### Username
```
Get-JCUser [-Username] <String> [<CommonParameters>]
```

### FirstName
```
Get-JCUser -FirstName <String> [<CommonParameters>]
```

### LastName
```
Get-JCUser -LastName <String> [<CommonParameters>]
```

### Email
```
Get-JCUser -Email <String> [<CommonParameters>]
```

### UserID
```
Get-JCUser -UserID <String> [<CommonParameters>]
```

## DESCRIPTION

The Get-JCUser function returns all information describing a JumpCloud user. By default it will return all Users.

## EXAMPLES

### Example 1

```PowerShell
PS C:\> Get-JCUser
```

Returns all JumpCloud Users and the information describing these users.

### Example 2

```PowerShell
PS C:\> Get-JCUser -Username cclemons
```

Returns the information describing the JumpCloud User with Username cclemons

### Example 3

```PowerShell
PS C:\> Get-JCUser | Where-Object account_locked -EQ $true
```

Returns all JumpCloud users that are currently in an locked out state

### Example 4

```PowerShell
PS C:\> Get-JCUser | Where-Object created -gt (Get-Date).AddDays(-7)
```

Returns all JumpCloud users that were created in the last seven days.

### Example 5

```PowerShell
PS C:\> Get-JCUser | Select-Object username, @{name='Attribute Name'; expression={$_.attributes.name}} | Where-Object 'Attribute Name' -Like *Department*
```

Returns all JumpCloud users that have an Custom Attribute with the name 'Department' using the pipeline, Parameter Binding, and a calculated property.

## PARAMETERS

### -UserID

The _id of the User which you want to modify.

To find a JumpCloud UserID run the command:

PS C:\> Get-JCUser | Select username, _id

The UserID will be the 24 character string populated for the _id field.

UserID has an Alias of _id. This means you can leverage the PowerShell pipeline to populate this field automatically.

```yaml
Type: String
Parameter Sets: UserID
Aliases: _id, id

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Username

The Username of the JumpCloud user you wish to search for.

```yaml
Type: String
Parameter Sets: Username
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Email
The Email of the JumpCloud user you wish to search for.

```yaml
Type: String
Parameter Sets: Email
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -FirstName
The First Name of the JumpCloud user you wish to search for.

```yaml
Type: String
Parameter Sets: FirstName
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -LastName
The Last Name of the JumpCloud user you wish to search for.

```yaml
Type: String
Parameter Sets: LastName
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.String

## OUTPUTS

### System.Object

## NOTES

## RELATED LINKS