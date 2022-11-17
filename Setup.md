### Azure Queue Storage queues in .NET

Azure Queue Storage implements cloud-based queues to enable communication between components of a distributed application. Each queue maintains a list of messages that can be added by a sender component and processed by a receiver component. With a queue, your application can scale immediately to meet demand.

### Steps:
1. Create an [Azure Storage Account](https://github.com/NeoSOFT-Technologies/azure-functions-queue-storage-poc/wiki/Azure-Storage-Account) with the help of Azure Portal.
1. Create [Storage Queue](https://github.com/NeoSOFT-Technologies/azure-functions-queue-storage-poc/wiki/Storage-Queue) in Azure Storage Account.
1. Create a .NET Core application. For simplicity, this app will both send and receive messages through the queue.
 In a console window (such as cmd, PowerShell, or Azure CLI), use the dotnet new command to create a new console app with the any name as you want.
 Example:
 ``` bash
   dotnet new console -n QueueApp
  ```
4. Add the Azure client libraries.
 ```bash
 dotnet add package Azure.Storage.Queues
 ```