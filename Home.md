#Release Notes
##Azure Mode
Version 0.9.8 of the Azure PowerShell CmdLets requires you to switch between The Azure (Classic) and Azure Resource Manager (New-Shiny) CmdLet libraries using the 'Switch-AzureMode' CmdLet. This command is being deprecated. In order to avoid sprinkling this deprecated command throughout the scripts, I have developed the scripts such that you will need to set the Azure Mode to Azure Resource Manager globally. The scripts will then load the classic CmdLets as needed. 

To set the Azure mode globally, start the PowerShell console as an administrator and run this command.

>Switch-AzureMode -Name AzureResourceManager -Global

Close the PowerShell console and restart. Run this command to see what mode you are in:

>Get-Module

If the output says 'Azure' you are in classic mode, not what you want. If it says Azure Resource Manager, you are all set.

##Testing the Biometrics Dashboard

The instructions on testing the Biometrics Dashboard were not included in Chapter 5. An exercise 11 should have been included. Once you have completed exercise 10, you can follow the instructions below to test the dashboard. Note that making these changes will increase the cost of what you have running in Azure. To avoid extensive additional cost, you can dial back the scale settings to free once the test is complete.

1. Navigate to the Biometrics_RG Resource Group. Expand so that you can see all the resources listed as part of the group. 
2. Click on either the biometrics dashboard or the biometrics API web site.
3. Click Settings and select App Service Plan.
4. Click on Pricing Tier, set the level to B1 and save.
5. Go back to the Settings blade and select Scale. Note that this may take a minute or two to update.
7. Navigate to the Biometrics Dashboard. 

As long as the BioMax Simulator is running, the dashboard application will continue to retrieve the most recent events by calling the Biometrics API and update the dashboard using SignalR. You should see the three maps update with device locations and the sliders move up and down as the aggregate measurements change over time.

##Service Fabric Code Sample
The ServiceFabric sample is now called RefMService. To test it you will need the Service Fabric Developer Preview SDK and a running cluster. You will also need to update the RefMController class with your DocumentDb and Redis connection string information.

##Azure PowerShell 1.0
I will be migrating the automation scripts from 0.9.8 to 1.0 over the coming weeks. I will post an update when that update is ready. If you are looking for version 0.9.,8, you can download it from here: https://github.com/Azure/azure-powershell/releases/tag/v0.9.8.1-October2015

##Hands-On Labs for IoT Hub
I have added a set of Hands-On Labs that leverage the reference implementation and use modified automation scripts to create a version of the solution that uses IoT Hub. These labs are offered as a 1-day seminar by BlueMetal if you are interested.