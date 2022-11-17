# Triggers

Triggers cause a function to run. A trigger defines how a function is invoked and a function must have exactly one trigger. Triggers have associated data, which is often provided as the payload of the function.

_**There are many types of triggers**_

* **HTTP Trigger**
* This trigger gets fired when the HTTP request comes.

* **Queue Trigger**
* This trigger gets fired when any new messages come in an Azure Storage Queue.

* **Generic Webhook**
* This trigger gets fired when the Webhook HTTP requests come from any service that supports Webhooks.

* **GitHub Webhook**
* This trigger is fired when an event occurs in your GitHub repositories. The GitHub repository supports events such as Branch created, delete branch, issue comment, and Commit comment.

* **Service Bus Trigger**
* This trigger is fired when a new message comes from a service bus queue or topic.
