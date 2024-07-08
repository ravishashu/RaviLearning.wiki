**Azure Service Bus** 

- Service Bus Basics Introduction 
- Relayed Messaging. 
- Service Bus  Queues. 
- Topics and Subscriptions. 
- Handling Transactions. ![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.002.png)
- FIFO using Sessions 

**Azure Service Bus Introduction** 

- Whether an application or service runs in the cloud or on-premises, it often needs to interact with other applications or services. To provide a broad communication channel between different applications, Azure provides a **secure infrastructure** called as Service Bus. 
- Service Bus allows communication between **on-premises solutions to Microsoft Azure solutions**, and even Microsoft Azure solutions to other solutions within the cloud.  
- It  provides  connectivity  options  for  Windows  Communication  Foundation  (WCF),  which  includes  REST endpoints.  
- It provides “**Relayed**” and “**Brokered**” messaging capabilities and uses ACS (Access Control Service) to grant or deny access to the services it exposes. 
- ***Relayed  Messaging**:*  It  helps  disparate  applications  and  services  communicate  through  firewalls,  NAT gateways  and  other  network  boundaries.  It  supports  direct  one-way  messaging,  request/response messaging, and peer-to-peer messaging. It is only possible when the message sender and receiver **are both online at the same time**. 
- **Brokered Messaging**: It is asynchronous communication in which sender and receiver **do not have to be online at the same time**. Messaging infrastructure stores messages in a “broker” (such as queue) until receiver application is ready to receive them. This allows the various components of application to be disconnected. 
- Service Bus is a multi-tenant cloud service, which means that the service is shared by multiple users. Each user, such as an application developer, creates a ***namespace***, then defines the communication mechanisms she needs within that namespace. 
- Within a namespace, you can use one or more instances of three different communication mechanisms, each of which connects applications in a different way.  

**The choices are:** 

1. ***Relays***, which provide bi-directional communication. Unlike queues and topics, a relay doesn't store in-flight messages-it's not a broker. Instead, it just passes them on to the destination application. 
1. ***Queues***, which allow one-directional communication. Each queue acts as an intermediary (sometimes called a *broker*) that stores sent messages until they are received. Each message is received by a single recipient. 
1. ***Topics***, which provide one-directional communication using *subscriptions*-a single topic can have multiple subscriptions. Like a queue, a topic acts as a broker, but each subscription can optionally use a filter to receive ![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.003.png)only messages that match specific criteria. 

**Namespaces** 

- Namespaces serve as a basic **logical grouping** of Service Bus service instances. 
- When you create a queue, topic, or relay, you give it a name. The instance name is then combined the name of your namespace to create a **unique identifier** for the object. Applications can provide this name to Service Bus, and then use that queue, topic, or relay to communicate with one another. 
- Service Bus namespaces can also contain **management credentials**, or shared keys, that your client applications can use to connect to Service Bus.** 

To create a queue in Azure Service Bus and send a message using C#, follow these steps:

### Step 1: Create a Service Bus Namespace

1. Go to the [Azure portal](https://portal.azure.com/).
2. Select **Create a resource**.
3. Search for **Service Bus** and select **Service Bus**.
4. Click **Create**.
5. Fill in the required fields:
   - **Subscription**: Choose your Azure subscription.
   - **Resource group**: Create a new resource group or select an existing one.
   - **Namespace Name**: Enter a unique name for the namespace.
   - **Location**: Select a location.
   - **Pricing tier**: Choose a pricing tier.

6. Click **Review + create** and then **Create**.

### Step 2: Create a Queue in the Service Bus Namespace

1. In the Azure portal, navigate to your Service Bus namespace.
2. In the left-hand menu, select **Queues**.
3. Click **+ Queue**.
4. Fill in the required fields:
   - **Name**: Enter a name for the queue.
   - Adjust any additional settings as needed (like Max Size, Message Time to Live, etc.).
5. Click **Create**.

### Step 3: Send a Message to the Queue Using C#

First, ensure you have the Azure Service Bus SDK for .NET installed. You can install it via NuGet Package Manager:

```sh
dotnet add package Azure.Messaging.ServiceBus
```

Then, you can use the following C# code to send a message:

```csharp
using System;
using System.Threading.Tasks;
using Azure.Messaging.ServiceBus;

class Program
{
    // Connection string to your Service Bus namespace
    const string connectionString = "your_service_bus_connection_string";
    // Name of your Service Bus queue
    const string queueName = "your_queue_name";

    static async Task Main(string[] args)
    {
        // Create a Service Bus client
        await using var client = new ServiceBusClient(connectionString);

        // Create a sender for the queue
        ServiceBusSender sender = client.CreateSender(queueName);

        // Create a message to send
        ServiceBusMessage message = new ServiceBusMessage("Hello, Service Bus!");

        // Send the message
        await sender.SendMessageAsync(message);
        Console.WriteLine("Message sent.");

        // Close the sender
        await sender.DisposeAsync();
        // Close the client
        await client.DisposeAsync();
    }
}
```

### Detailed Explanation:

1. **Install the Azure Service Bus SDK**:
   ```sh
   dotnet add package Azure.Messaging.ServiceBus
   ```

2. **Import the Required Namespace**:
   ```csharp
   using Azure.Messaging.ServiceBus;
   ```

3. **Define Connection String and Queue Name**:
   Replace `"your_service_bus_connection_string"` and `"your_queue_name"` with your actual Service Bus connection string and queue name.

4. **Create a Service Bus Client**:
   ```csharp
   await using var client = new ServiceBusClient(connectionString);
   ```

5. **Create a Sender for the Queue**:
   ```csharp
   ServiceBusSender sender = client.CreateSender(queueName);
   ```

6. **Create and Send a Message**:
   ```csharp
   ServiceBusMessage message = new ServiceBusMessage("Hello, Service Bus!");
   await sender.SendMessageAsync(message);
   Console.WriteLine("Message sent.");
   ```

7. **Dispose of the Sender and Client**:
   ```csharp
   await sender.DisposeAsync();
   await client.DisposeAsync();
   ```

### Additional Resources:

- [Azure Service Bus Documentation](https://docs.microsoft.com/en-us/azure/service-bus-messaging/)
- [Azure Service Bus .NET SDK Documentation](https://docs.microsoft.com/en-us/dotnet/api/overview/azure/messaging.servicebus-readme?view=azure-dotnet)

By following these steps, you can create a queue in Azure Service Bus and send messages to it using C#.

To receive messages from an Azure Service Bus queue using C#, you'll need to use the Azure Service Bus SDK for .NET. Here's a step-by-step guide on how to do this:

### Step 1: Ensure You Have the SDK Installed

If you haven't already installed the Azure Service Bus SDK for .NET, you can install it via the NuGet Package Manager:

```sh
dotnet add package Azure.Messaging.ServiceBus
```

### Step 2: Write the Code to Receive Messages

Below is a sample C# code to receive messages from the Service Bus queue:

```csharp
using System;
using System.Threading.Tasks;
using Azure.Messaging.ServiceBus;

class Program
{
    // Connection string to your Service Bus namespace
    const string connectionString = "your_service_bus_connection_string";
    // Name of your Service Bus queue
    const string queueName = "your_queue_name";

    static async Task Main(string[] args)
    {
        // Create a Service Bus client
        await using var client = new ServiceBusClient(connectionString);

        // Create a processor that we can use to process the messages
        ServiceBusProcessor processor = client.CreateProcessor(queueName, new ServiceBusProcessorOptions());

        // Add handler to process messages
        processor.ProcessMessageAsync += MessageHandler;

        // Add handler to process any errors
        processor.ProcessErrorAsync += ErrorHandler;

        // Start processing
        await processor.StartProcessingAsync();

        Console.WriteLine("Press any key to end the processing");
        Console.ReadKey();

        // Stop processing
        await processor.StopProcessingAsync();
        await processor.DisposeAsync();
        await client.DisposeAsync();
    }

    // Handle received messages
    static async Task MessageHandler(ProcessMessageEventArgs args)
    {
        string body = args.Message.Body.ToString();
        Console.WriteLine($"Received: {body}");

        // Complete the message. Messages are removed from the queue only if they are completed.
        await args.CompleteMessageAsync(args.Message);
    }

    // Handle any errors when receiving messages
    static Task ErrorHandler(ProcessErrorEventArgs args)
    {
        Console.WriteLine(args.Exception.ToString());
        return Task.CompletedTask;
    }
}
```

### Detailed Explanation:

1. **Install the Azure Service Bus SDK**:
   ```sh
   dotnet add package Azure.Messaging.ServiceBus
   ```

2. **Import the Required Namespace**:
   ```csharp
   using Azure.Messaging.ServiceBus;
   ```

3. **Define Connection String and Queue Name**:
   Replace `"your_service_bus_connection_string"` and `"your_queue_name"` with your actual Service Bus connection string and queue name.

4. **Create a Service Bus Client**:
   ```csharp
   await using var client = new ServiceBusClient(connectionString);
   ```

5. **Create a Processor for the Queue**:
   ```csharp
   ServiceBusProcessor processor = client.CreateProcessor(queueName, new ServiceBusProcessorOptions());
   ```

6. **Add Handlers for Message Processing and Error Handling**:
   ```csharp
   processor.ProcessMessageAsync += MessageHandler;
   processor.ProcessErrorAsync += ErrorHandler;
   ```

7. **Start Processing**:
   ```csharp
   await processor.StartProcessingAsync();
   ```

8. **Wait for Messages**:
   The `Console.ReadKey()` line is used to keep the application running to receive messages. You can press any key to stop processing.

9. **Stop Processing and Dispose of Resources**:
   ```csharp
   await processor.StopProcessingAsync();
   await processor.DisposeAsync();
   await client.DisposeAsync();
   ```

10. **Message Handler**:
    The `MessageHandler` method processes incoming messages. It reads the message body and completes the message to remove it from the queue.
    ```csharp
    static async Task MessageHandler(ProcessMessageEventArgs args)
    {
        string body = args.Message.Body.ToString();
        Console.WriteLine($"Received: {body}");

        // Complete the message. Messages are removed from the queue only if they are completed.
        await args.CompleteMessageAsync(args.Message);
    }
    ```

11. **Error Handler**:
    The `ErrorHandler` method handles any errors that occur during message processing.
    ```csharp
    static Task ErrorHandler(ProcessErrorEventArgs args)
    {
        Console.WriteLine(args.Exception.ToString());
        return Task.CompletedTask;
    }
    ```

### Additional Resources:

- [Azure Service Bus Documentation](https://docs.microsoft.com/en-us/azure/service-bus-messaging/)
- [Azure Service Bus .NET SDK Documentation](https://docs.microsoft.com/en-us/dotnet/api/overview/azure/messaging.servicebus-readme?view=azure-dotnet)

By following these steps, you can receive messages from an Azure Service Bus queue using C#.


**Service Bus Queues** 

Queues represent a persistent sequenced buffer into which **one or more senders** / **producer** send messages to **one or more receivers / consumer.** They are based on the first in first out (FIFO) model. They provide various methods to indicate for example time visibility of messages on the queue and the ability of messages to reappear on the queue, duplicate detection, deferred messaging etc. 

![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.022.jpeg)

***Load Balancing***: If the load in queue increases, more worker process can be added to read messages from queue. Each message will be processed by **only one** of the consumer. Consumer computer may differ in processing power, as they will pull messages from queue depending on their own capability/processing power, this pattern is often termed as “**competing consumer**” pattern. 

Azure supports two types of queue mechanisms: **Storage queues and Service Bus queues**.  This table provides a summary. 

|**Comparison Criteria** |**Storage Queues** |**Service Bus Queues** |
| - | - | - |
|Ordering (FIFO) guarantee |No |Yes (Sessions) |
|Delivery guarantee |At-Least-Once |At-Least-Once (PeekLock) At-Most-Once (ReceiveAndDelete) |
|Batch receive |Yes |Yes |
|Batch send |No |Yes |
|Scheduled delivery |Yes |Yes |
|Max TTL |7 days |1,06,75,199 days |
|Automatic dead lettering |No |Yes |
|Message auto-forwarding |No |Yes |
|Message groups |No |Yes |
|Duplicate detection |No |Yes |
|Transaction |No |Yes |
|Max Size of Message |64 KB |256 KB (Standard Pricing) 1024 KB (Premium Pricing) |
|Queue Size  |500TB |80 GB (Premium Pricing)  5GB (Standard Pricing), |

**Walkthrough: ![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.023.png)**

1. Create Service Bus namespace: 
1. Topics/subscriptions are not supported in the **Basic pricing** tier. 
1. The **Premium pricing tier** provides resource isolation at the CPU and memory level so that each workload runs in isolation. This resource container is called a messaging unit.  



|**Premium** |**Standard** |
| - | - |
|High throughput |Variable throughput |
|Predictable performance |Variable latency |
|Fixed pricing |Pay as you go variable pricing |
|Ability to scale workload up and down |N/A |
|Message size up to 1 MB. |Message size up to 256 KB |



2. Azure Portal à Service Bus à Select Namespace à Queue Tab à Create a New Queue à Quick Create 
2. Queue Name = DemoQueueà. . . à OK 
- **Message time to live**. Determines how long a message will stay in the queue before it expires and is removed or dead lettered. This default will be used for all messages in the queue which do not specify a time to live for themselves. 
- **Lock duration**. Sets the amount of time a message is locked from other receivers. After its lock expires, a message is pulled by one receiver before being available to be pulled by other receivers. The default is 30 seconds, with a maximum of 5 minutes. ![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.024.png)
- **Enable duplicate detection**. Configures your queue to keep a history of all messages sent to the queue during a configurable amount of time. During that interval, your queue will not accept any duplicate messages. 
- **Enable dead lettering**. Enables holding messages that cannot be successfully delivered to any receiver. The messages are held in a separate queue after they expire. You can inspect this queue. 
- **Enable sessions**. Allows ordered handling of unbound sequences of related messages. This guarantees first-in-first-out delivery of messages. 
- **Enable Partitions**. Partitions a queue across multiple message brokers and message stores. Partitioning means that the overall throughput of a partitioned entity is no longer limited by the performance of a single message broker or messaging store. In addition, a temporary outage of a messaging store does not render a partitioned queue or topic unavailable. 

**Dead Letter Queue Messages** 

- Messages that expire before being received are called as Dead Letter Messages.  
- Expiring a message can be useful in scenarios where the message has no meaning after certain period of time. For example Weather forecasting website may not be interested in updating yesterday’s weather forecast. 
- Setting expiration on  messages that are not relevant to consumer will reduce the  size of queue and will prevent  the  application  with  additional  burdon  of  receiving  and  discarding  those  messages.  Thus  overall improving the performance of the system. 
- While creating a queue it is possible to specify **default message time to live**, also we can specify that the expired messages will be dead-lettered instead of getting ignored.** 

**Get Message Counters:** 

![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.025.png)

|**Counter** |**Description** |
| - | - |
|ActiveMessageCount |Number of messages in the queue or subscription that are in the active state and ready for delivery. |
|ScheduledMessageCount |Number of messages in the scheduled state. |
|DeadLetterMessageCount |Number of messages in the dead-letter queue. |
|TransferMessageCount |Number of messages pending transfer into another queue or topic. |
|TransferDeadLetterMessageCount |Number of messages that failed to transfer into another queue or topic and have been moved into the transfer dead- letter queue. |

Azure Service Bus sessions enable you to group and process messages in a FIFO (First In, First Out) order. This is particularly useful for workflows where message order is crucial. Here's an example of how to send and receive session messages using C#.

### Step 1: Ensure You Have the SDK Installed

If you haven't already installed the Azure Service Bus SDK for .NET, you can install it via the NuGet Package Manager:

```sh
dotnet add package Azure.Messaging.ServiceBus
```

### Step 2: Send Session Messages

Here's an example of how to send messages to a session-enabled queue:

```csharp
using System;
using System.Threading.Tasks;
using Azure.Messaging.ServiceBus;

class Program
{
    // Connection string to your Service Bus namespace
    const string connectionString = "your_service_bus_connection_string";
    // Name of your Service Bus queue
    const string queueName = "your_queue_name";

    static async Task Main(string[] args)
    {
        // Create a Service Bus client
        await using var client = new ServiceBusClient(connectionString);

        // Create a sender for the queue
        ServiceBusSender sender = client.CreateSender(queueName);

        // Define the session ID
        string sessionId = "my-session";

        // Create messages with the session ID
        ServiceBusMessage[] messages = new ServiceBusMessage[]
        {
            new ServiceBusMessage("First message") { SessionId = sessionId },
            new ServiceBusMessage("Second message") { SessionId = sessionId }
        };

        // Send the messages
        await sender.SendMessagesAsync(messages);
        Console.WriteLine("Messages sent.");

        // Close the sender
        await sender.DisposeAsync();
        // Close the client
        await client.DisposeAsync();
    }
}
```

### Step 3: Receive Session Messages

Here's an example of how to receive messages from a session-enabled queue:

```csharp
using System;
using System.Threading.Tasks;
using Azure.Messaging.ServiceBus;

class Program
{
    // Connection string to your Service Bus namespace
    const string connectionString = "your_service_bus_connection_string";
    // Name of your Service Bus queue
    const string queueName = "your_queue_name";

    static async Task Main(string[] args)
    {
        // Create a Service Bus client
        await using var client = new ServiceBusClient(connectionString);

        // Create a session processor for the queue
        ServiceBusSessionProcessor processor = client.CreateSessionProcessor(queueName, new ServiceBusSessionProcessorOptions());

        // Add handler to process messages
        processor.ProcessMessageAsync += MessageHandler;

        // Add handler to process any errors
        processor.ProcessErrorAsync += ErrorHandler;

        // Start processing
        await processor.StartProcessingAsync();

        Console.WriteLine("Press any key to end the processing");
        Console.ReadKey();

        // Stop processing
        await processor.StopProcessingAsync();
        await processor.DisposeAsync();
        await client.DisposeAsync();
    }

    // Handle received messages
    static async Task MessageHandler(ProcessSessionMessageEventArgs args)
    {
        string body = args.Message.Body.ToString();
        Console.WriteLine($"Received from session {args.Message.SessionId}: {body}");

        // Complete the message. Messages are removed from the queue only if they are completed.
        await args.CompleteMessageAsync(args.Message);
    }

    // Handle any errors when receiving messages
    static Task ErrorHandler(ProcessErrorEventArgs args)
    {
        Console.WriteLine(args.Exception.ToString());
        return Task.CompletedTask;
    }
}
```

### Detailed Explanation:

1. **Install the Azure Service Bus SDK**:
   ```sh
   dotnet add package Azure.Messaging.ServiceBus
   ```

2. **Send Session Messages**:
   - **Define Connection String and Queue Name**:
     Replace `"your_service_bus_connection_string"` and `"your_queue_name"` with your actual Service Bus connection string and queue name.
   - **Create a Service Bus Client**:
     ```csharp
     await using var client = new ServiceBusClient(connectionString);
     ```
   - **Create a Sender**:
     ```csharp
     ServiceBusSender sender = client.CreateSender(queueName);
     ```
   - **Define Session ID**:
     ```csharp
     string sessionId = "my-session";
     ```
   - **Create Messages with Session ID**:
     ```csharp
     ServiceBusMessage[] messages = new ServiceBusMessage[]
     {
         new ServiceBusMessage("First message") { SessionId = sessionId },
         new ServiceBusMessage("Second message") { SessionId = sessionId }
     };
     ```
   - **Send Messages**:
     ```csharp
     await sender.SendMessagesAsync(messages);
     Console.WriteLine("Messages sent.");
     ```

3. **Receive Session Messages**:
   - **Create a Session Processor**:
     ```csharp
     ServiceBusSessionProcessor processor = client.CreateSessionProcessor(queueName, new ServiceBusSessionProcessorOptions());
     ```
   - **Add Message and Error Handlers**:
     ```csharp
     processor.ProcessMessageAsync += MessageHandler;
     processor.ProcessErrorAsync += ErrorHandler;
     ```
   - **Start Processing**:
     ```csharp
     await processor.StartProcessingAsync();
     ```
   - **Message Handler**:
     The `MessageHandler` method processes incoming messages and completes them.
     ```csharp
     static async Task MessageHandler(ProcessSessionMessageEventArgs args)
     {
         string body = args.Message.Body.ToString();
         Console.WriteLine($"Received from session {args.Message.SessionId}: {body}");

         await args.CompleteMessageAsync(args.Message);
     }
     ```
   - **Error Handler**:
     The `ErrorHandler` method handles any errors that occur during message processing.
     ```csharp
     static Task ErrorHandler(ProcessErrorEventArgs args)
     {
         Console.WriteLine(args.Exception.ToString());
         return Task.CompletedTask;
     }
     ```

### Additional Resources:

- [Azure Service Bus Documentation](https://docs.microsoft.com/en-us/azure/service-bus-messaging/)
- [Azure Service Bus .NET SDK Documentation](https://docs.microsoft.com/en-us/dotnet/api/overview/azure/messaging.servicebus-readme?view=azure-dotnet)

By following these steps, you can send and receive session messages in an Azure Service Bus queue using C#.


