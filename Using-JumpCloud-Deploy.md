## Using JumpCloud Deploy

**JumpCloud Deploy is in beta... Contact your JumpCloud account manager if you are interested in learning more**

JumpCloud Deploy (JCDeploy) is an GUI driven tool built in PowerShell that leverages the [JumpCloud REST API](https://docs.jumpcloud.com/) to interact with JumpCloud commands, command results, systems, and system groups. 

JCDeploy can be used to deploy JumpCloud commands to targeted systems, create and update existing JumpCloud system groups and command targets, and create detailed reports on JumpCloud command deployments. Additionally, by modifying JumpCloud system group membership, JumpCloud admins can add JumpCloud systems to exiting JumpCloud policies.


JCDeploy includes a 'Smart System Group Tool' which allows admins to filter and locate specific systems based on criteria like operating system, JumpCloud agent install date, displayName, remoteIP, and more.

Once systems are targeted in JCDeploy the targeted systems can be added to or removed from specific JumpCloud system groups or have JumpCloud commands send to them.

Find a high-level overview of JumpCloud Deploy and its main use cases in the diagram below.

JumpCloud deploy is launched by calling the single command in the PowerShell module JCDeploy 'Invoke-JCDeploy'.

Admins authenticate to JCDeploy using their JumpCloud API key found within the JumpCloud admin console.

![alt text](https://github.com/TheJumpCloud/support/blob/master/PowerShell/JumpCloud%20Commands%20Gallery/Files/JCDeploy_SuperHighLevel.svg "JC Deploy workflow")


### New Deployment

Find the basic workflow and decision tree for MAIN MENU Option 1: "New Deployment" in the below diagram. 

![alt text](https://github.com/TheJumpCloud/support/blob/master/PowerShell/JumpCloud%20Commands%20Gallery/Files/JCDeploy_NewDeployment.svg "New Deployment workflow")

Admins first select a deployment type. Deployments are operating system specific.

After selecting a deployment type admins then select the target systems for the deployment.

Options include:

- System Search
  - [Using the System Search Utility](https://github.com/TheJumpCloud/support/wiki/Using-JumpCloud-Deploy/_edit#using-the-system-search-utility)
- Existing JumpCloud System Groups
- Target Systems CSV File

Once the target systems have been selected admins choose to either deploy a JumpCLoud command to the targeted systems or simply add the targeted systems to an existing JumpCloud command.

Admins select a command from within their command library to deploy to the target systems or to add the target systems to.

If deploying the command admins can choose to schedule the command to run it in the future or run the command on demand.

If run on demand admins will be presented with a post-deployment menu where they can choose to build detailed deployment reports or delete the successful deployment.

Deployments are created as JumpCloud commands and named 'JCDeploy_date: Target Command Name'.

### Generate Deployment Report

MAIN MENU Option 2: "Generate Deployment Report" can be used by admins to create basic or detailed reports on past JumpCloud command deployments.

Deployment reports contain the output of JumpCloud command results in a CSV file.

Detailed reports contain both command results exitCodes and command result output when basic reports only contain command result exitCodes.

Admins can search for past deployments run outside of JCDeploy using the name of the JumpCloud commands.

Alternatively, JumpCloud admins can specifically target and generate reports on deployments run in the past by entering the JumpCloud command trigger into the input field

```PowerShell
====== New Deployment Report =========== 

Enter the name or the trigger name of the command you would like to create a report for

Enter command name or trigger name:

```

Once admins have located the command results they then decide if they want a detailed report of a basic report.

Detailed reports contain both exitCodes and command result output when basic reports only contain command result exitCodes.

Note detailed reports can be time-consuming as an API call must be completed for each result to locate the command result output.

Command result output is also limited to 1MB in size per command result. 

Deployment reports are saved on the local system in the running users $HOME folder.

### Smart System Group Tool

MAIN MENU Option 3: "Smart System Group Tool" can be used to create or modify the membership of JumpCloud system groups.

After selecting MAIN MENU Option 3 admins are presented with the System Search tool.

This tool can be used to generate a target list of systems that match certain criteria.

See [Using the System Search Utility](https://github.com/TheJumpCloud/support/wiki/Using-JumpCloud-Deploy/_edit#using-the-system-search-utility)

After a target list has been created admins are then presented with a list of options.

```PowerShell
========= System Group Options =========

1. Create and add target systems to a NEW JumpCloud System Group

2. Add target systems to an EXISTING JumpCloud System Group

3. Remove target systems from an EXISTING JumpCloud System Group

4. Cancel and return to MAIN MENU

========================================

```

Admins are presented with a loading screen after making their selection. 

Note large system group modifications can be time-consuming as an API call must be completed for each system group modification.

Admins are presented with a progress bar when making modifications.

### Using the System Search Utility

The System Search Utility is a GUI interface for interacting with the JumpCloud PowerShell command [Get-JCSystem](https://github.com/TheJumpCloud/support/wiki/Get-JCSystem).

```PowerShell
============ Current Search ============

SEARCH FIELD : VALUE

os : *Windows*

===========  Search Fields ==============

1. displayName
2. remoteIP
3. version
4. active
5. created

Enter the NUMBER of the search field to add

Enter 'E' to clear current search and start over

Enter 'S' to execute the search
```

The 'Current Search' section denotes the search items populated for the current search.

If this search was run it would return all the 'Windows' systems within the organization. 

Admins can add search criteria by selecting the search item to add from the 'Search Fields' numbered list and populating the requested information.

For the fields **os, displayName, remoteIP, and version** the wildcard character '*' can be used at the beginning or end of the search.

```PowerShell
============ Current Search ============

SEARCH FIELD : VALUE

os : *Windows*

===========  Search Fields ==============

1. displayName
2. remoteIP
3. version
4. active
5. created

Enter the NUMBER of the search field to add

Enter 'E' to clear current search and start over

Enter 'S' to execute the search

Select an above action: 4

Enter T to return active systems 

Enter F to return  inactive systems 

Enter T or F: t
```
After adding a search item the option will be removed from the 'Search Fields' numbered list and the search parameters will display under the 'Current Search' heading.

```PowerShell

============ Current Search ============

SEARCH FIELD : VALUE

os : *Windows*
active : True

===========  Search Fields ==============

1. displayName
2. remoteIP
3. version
4. created

Enter the NUMBER of the search field to add

Enter 'E' to clear current search and start over

Enter 'S' to execute the search

Select an above action:


```

Admins can choose to execute the current search by entering 'S'

```PowerShell
============ Search Results ============ 

Total Results: 2

@{_id=5a398a592271a4ba2dad1c21; os=Windows; active=True}
@{_id=5b06e82419a2d5305d7455fd; os=Windows; active=True}

Do you want to add these 2 systems to target list?

Enter Y add systems to target list

Enter N to cancel and return to system search

Enter Y or N: 
```

If a search yield results admins can choose to add the systems to the current target list.

```
Do you want to add any additional systems to the target list?

Enter Y to return to the system search to add additional systems

Enter N to continue

Enter Y or N: 
```
Admins can choose to add additional systems to the target list and add systems found from multiple searches to the target list.