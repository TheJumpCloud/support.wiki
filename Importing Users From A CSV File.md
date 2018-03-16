## Importing Users From a CSV File

The JumpCloud PowerShell Module gives JumpCloud admins full control over their JumpCloud Directory.

 * Need to install the module? The module can be installed on Mac, Windows and Linux in a [few quick steps](https://github.com/TheJumpCloud/support/wiki/Installing-the-JumpCloud-PowerShell-Module).

When used in tandem the commands [New-JCImportTemplae](https://github.com/TheJumpCloud/support/wiki/New-JCImportTemplate)
and [Import-JCUsersFromCSV](https://github.com/TheJumpCloud/support/wiki/Import-JCUsersFromCSV) provide JumpCloud admins with a easy to use guided workflow with (or without) data validation for importing an unlimited number of users into JumpCloud from a CSV import file.

Using this import workflow JumpCloud admins can:
* create JumpCloud users
* add  custom attributes to JumpCloud users
* bind JumpCloud users to JumpCloud systems with either standard or admin system permissions
* add JumpCloud users to JumpCloud user groups

By adding JumpCloud users to JumpCloud user groups during import admins can:

  * grant JumpCloud users access to JumpCloud SSO applications
  * add JumpCloud users to JumpCloud LDAP
  * add JumpCloud users to the JumpCloud Office 365 or G Suite directory level integrations
    * provision user accounts in Office 365 or G Suite
    * set user account passwords in Office 365 or G Suite


All from a **single** .CSV import file.

### Step 1 : Creating the CSV import file

The command [New-JCImportTemplae](https://github.com/TheJumpCloud/support/wiki/New-JCImportTemplate) creates a blank CSV import file on a JumpCloud admins local machine.

When JumpCloud admins run the command [New-JCImportTemplae](https://github.com/TheJumpCloud/support/wiki/New-JCImportTemplate) they will be asked a series of interactive questions in their terminal that will define the CSV column headers of the blank CSV import file created as an output their local machine.

Import questions:



Standard output:


### Step 2 : Populating the CSV import file


JumpCloud admins then populate this CSV import file with their end user information and fill in the related fields for custom attributes, JumpCloud system associations, or JumpCloud groups.

Administrators can populate this .CSV file with user information gathered from a external directory.  

Have an external directory like Active Directory, Office 365, or G Suite?
  * [Click here for examples for how to export user information to a .CSV file from an external directory.]()



### Step 3 : Importing the CSV import file


which includes feedback and user validation for importing users into the JumpCloud platform.

The benefits of using the JumpCloud PowerShell module for

 user verification for importing users into a JumpCloud tenant.

The command

In addition to th
