Welcome to the microservices-iot-azure wiki!

#Known Issues
##Set the Azure Mode to Azure Resource Manager Globally
Version 0.9.8 of the Azure PowerShell CmdLets requires you to switch between CmdLet libraries using the 'Switch-AzureMode' CmdLet. This command is being deprecated. In order to avoid sprinkling this deprecated command throughout the scripts, you will need to set the Azure Mode to Azure Resource Manager globally. To do that run this command from your PowerShell console running as Administrator: 

>Switch-AzureMode -Name AzureResourceManager -Global

##Service Fabric Code Sample
I am re-building and re-testing the Service Fabric sample and will redeploy as soon as possible.