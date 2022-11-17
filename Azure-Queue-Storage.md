## Adding messages to storage queue

_Here we will add messages to queue using our dotnet application._

* We need connection string to access queue storage from our application

to get connection string go to your storage account and click access keys

![queuestorage connstring](https://user-images.githubusercontent.com/92291258/202378239-3de2bf4e-4474-492e-8e8e-d172e26aedfa.png)

add this connection string to your app setting file along with queue name

```bash 
 "ConnectionStrings": {
"StorageAccount":"DefaultEndpointsProtocol=https;AccountName=myqueuestore;AccountKey=Ckelao1/BLb1lIKvGQciSzAujoNWth9V+olC7xM7hUyvtb4Tl7Bqj4eExFPNYuvANu5/aa/f+leU+AStRy8O1A==;EndpointSuffix=core.windows.net,"
 "QueueName": "order-queue"
  },
```
* In _**program.cs**_ add this configuration

```bash
builder.Services.AddAzureClients(builder =>
{
    builder.AddClient<QueueClient, QueueClientOptions>((options,_ ,_ ) =>
    {
        options.MessageEncoding = QueueMessageEncoding.Base64;
        return new QueueClient(configuration.GetConnectionString("StorageAccount"), configuration.GetConnectionString("QueueName"), options);
    });
});
```

* Now you can use this queue client to send messages to queue storage

```bash
 await _client.SendMessageAsync(JsonSerializer.Serialize(order));
```

here is the complete code of controller where we are sending messages to queue storage

```bash
 public class OrderController : ControllerBase
    {
        private readonly ILogger<OrderController> _logger;
        private readonly QueueClient _client;

        public OrderController(QueueClient client, ILogger<OrderController> logger)
        {
            _client = client;
            _logger = logger;
        }

        [HttpPost("PlaceOrder")]
        public async Task<IActionResult> Create(Order order)
        {
            _logger.LogInformation($"PlaceOrder Action executed in controller for user:- {order.UserId}");
            await _client.SendMessageAsync(JsonSerializer.Serialize(order));
            return Ok("Order Initiated");
        }
    }
 ```
## Retrieving messages from storage queue

Here we are trying to retrieve messages using azure functions

as soon as a message is sent to the queue the function gets triggered and message is retrieved

```bash
 public class ProcessOrder
    {
        private readonly IOrder _order;
        private readonly ILogger<ProcessOrder> _logger;

        public ProcessOrder(IOrder order, ILogger<ProcessOrder> logger)
        {
           _order = order;
           _logger = logger;
        }
        [FunctionName("ProcessOrder")]
        public void Run([QueueTrigger("order-queue", Connection = "OrderQueueConnection")]string message)
        {
              _logger.LogInformation($"C# Queue trigger function processed: {message}");
            var order = JsonSerializer.Deserialize<Order>(message);
            _order.ExecuteOrder(order);
        }
    }
```