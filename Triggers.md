# Triggers

Triggers cause a function to run. A trigger defines how a function is invoked and a function must have exactly one trigger. Triggers have associated data, which is often provided as the payload of the function.

![azure function triggers](https://user-images.githubusercontent.com/92291258/202390774-61c9ee08-f67c-4329-a27c-38ab19981336.png)

_**There are many types of triggers**_

![azure function triggers](https://user-images.githubusercontent.com/92291258/202393455-6f33239e-8c15-48aa-93f2-2485f2ccac64.gif)

* **HTTP Trigger** - This trigger gets fired when the HTTP request comes.

* **Queue Trigger** - This trigger gets fired when any new messages come in an Azure Storage Queue.

* **Service Bus Trigger** - This trigger is fired when a new message comes from a service bus queue or topic.

* **Timer** - A scheduled job reads Blob Storage contents and creates a new Azure Cosmos DB document.

* **Event Grid** - The Event Grid is used to read an image from Blob Storage and a document from Azure Cosmos DB to send an email.
