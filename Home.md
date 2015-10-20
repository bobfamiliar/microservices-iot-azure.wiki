Welcome to the microservices-iot-azure wiki!

Known Issues
- Set the Azure Mode to Azure Resource Manager Globally
-- Version 0.9.8 of the Azure PowerShell CmdLets requires you to switch between CmdLet libraries using the Switch-AzureMode command. In order to avoid sprinkling this deprecated command throughout the scripts, you will need to set the Azure Mode to Azure Resource Manager globally. To do that run this command from your PowerShell console running as Administrator: 
---Switch-AzureMode -Name AzureResourceManager -Global
- You may receive an error creating the classic storage account when running the shared services provisioning script. This error can be ignored as the storage account is created correctly. The error is related to switch-azuremode cmdlet which is being deprecated. As soon as the new cmdlet libraries are release, I will update the scripts to use the new cmdlets.
- I am re-building and re-testing the Service Fabric sample and will redeploy when it is healthy