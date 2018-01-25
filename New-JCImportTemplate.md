# New-JCImportTemplate

## SYNOPSIS

A guided walkthrough that creates a JumpCloud User Import .csv file on the local machine

## SYNTAX

```PowerShell
New-JCImportTemplate
```

## DESCRIPTION

The New-JCImportTemplate is a menu driven function that guides end users and creates a custom JumpCloud User Import .csv file on the local machine for populating with user information for importing into JumpCloud using the Import-JCUsersFromCSV function.

If users wish to bind users to existing JumpCloud systems the function will also output a .csv file containing all existing JumpCloud machines to the users $Home directory. The user will need this file to associate SystemIDs with new users.

## EXAMPLES

### Video Tutorials 

[Basic User Import](https://youtu.be/WSE5_uGYcIc)

[Advanced User Import](https://youtu.be/L2hP-XtUJH8)

### Example 1

```PowerShell
PS C:\> New-JCImportTemplate
```

Launches the New-JCImportTemplate menu

## PARAMETERS

## INPUTS

### None

## OUTPUTS

### System.Object

## NOTES

## RELATED LINKS
