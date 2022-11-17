### Introduction

Triggers cause a function to run. A trigger defines how a function is invoked and a function must have exactly one trigger. Triggers have associated data, which is often provided as the payload of the function.

![azure function triggers](https://user-images.githubusercontent.com/92291258/202390774-61c9ee08-f67c-4329-a27c-38ab19981336.png)

_**There are many types of triggers**_

![azure function triggers](https://user-images.githubusercontent.com/92291258/202393455-6f33239e-8c15-48aa-93f2-2485f2ccac64.gif)


    Azure Functions provides triggers/templates to get you started with key scenarios, including the following: 
* **HTTPTrigger** -Trigger the execution of your code by using an HTTP request.

* **TimerTrigger** – Execute clean up or other batch tasks on a predefined schedule.

* **CosmosDBTrigger** - Process Azure Cosmos DB documents when they are added or updated in collections in a NoSQL database.

* **BlobTrigger** - Process Azure Storage blobs when they are added to containers. You might use this function for image resizing.

* **QueueTrigger** - Respond to messages as they arrive in an Azure Storage queue.

* **EventGridTrigger** - Respond to events delivered to a subscription in Azure Event Grid. Supports a subscription-based model for receiving events, which includes filtering. A good solution for building event-based architectures.

* **EventHubTrigger** - Respond to events delivered to an Azure Event Hub. Particularly useful in application instrumentation, user experience or workflow processing, and internet-of-things (IoT) scenarios.

* **ServiceBusQueueTrigger** - Connect your code to other Azure services or on-premises services by listening to message queues.

* **ServiceBusTopicTrigger** - Connect your code to other Azure services or on-premises services by subscribing to topics.

