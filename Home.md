Welcome to the microservices-iot-azure wiki!

#Known Issues
##Azure Mode
Version 0.9.8 of the Azure PowerShell CmdLets requires you to switch between The Azure (Classic) and Azure Resource Manager (New-Shiny) CmdLet libraries using the 'Switch-AzureMode' CmdLet. This command is being deprecated. In order to avoid sprinkling this deprecated command throughout the scripts, you will need to set the Azure Mode to Azure Resource Manager globally. The scripts will load the classic cmdlets when needed. 

To set the Azure mode globally, start the PowerShell console as an administrator and run this command.

>Switch-AzureMode -Name AzureResourceManager -Global

Close the PowerShell console and restart. Run this command to see what mode you are in:

>Get-Module

IF the output says 'Azure' you are in classic mode, not what you want. If it says Azure Resource Manager, you are all set.

##Service Fabric Code Sample
I am re-building and re-testing the Service Fabric sample and will redeploy as soon as possible.

##Azure PowerShell 1.0
I will be migrating the automation scripts from 0.9.8 to 1.0 over the coming weeks. I will post an update when that update is ready.