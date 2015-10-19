Welcome to the microservices-iot-azure wiki!

Known Issues
- You may receive an error creating the classic storage account when running the shared services provisioning script. This error can be ignored as the storage account is created correctly. The error is related to switch-azuremode cmdlet which is being deprecated. As soon as the new cmdlet libraries are release, I will update the scripts to use the new cmdlets.