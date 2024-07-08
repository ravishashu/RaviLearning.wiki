
**Topics and Subscriptions ![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.030.png)**

Topics extend the messaging features provided by Queues with the addition of **Publish-Subscribe** Mechanism. Senders submit messages to a topic in the same way that they submit messages to a queue, and those messages look the same as with queues. 

**Based on the filter a subscribing application specifies, it can receive some or all of the messages sent to a Service Bus topic.** 

Unlike queues, however, a single message sent to a topic can be received by multiple subscriptions. This approach, commonly called *publish and subscribe* (or *pub/sub*), is useful whenever multiple applications are interested in the same messages. 

![](https://github.com/ravishashu/Domain-Driven-Design/blob/master/Images/Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.031.png)

![](https://github.com/ravishashu/Domain-Driven-Design/blob/master/Images/Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.032.png)

**Very Important ![](https://github.com/ravishashu/Domain-Driven-Design/blob/master/Images/Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.033.png)**

A message is submitted from topic into all the **subscription queues** based on filter condition.  

Receiver App will receive messages from Subscription and not directly from Topic. ![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.034.png)

From every subscription (**queue)**, the message will be received by only one application at any point of time (even if multiple application instances are running). 

For message to be handled by multiple applications, create a separate subbsciber for each application. 

**Sample to Create Queue, Topic and Subscriptions Programmatically: ![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.035.png)[https://github.com/Azure-Samples/service-bus-dotnet- management/blob/a55185bef30d1763c1a8182a3361dbb548bad436/src/service-bus-dotnet- management/ServiceBusManagementSample.cs ](https://github.com/Azure-Samples/service-bus-dotnet-management/blob/a55185bef30d1763c1a8182a3361dbb548bad436/src/service-bus-dotnet-management/ServiceBusManagementSample.cs)**

**About Filters: [https://docs.microsoft.com/en-us/azure/service-bus-messaging/topic-filters ](https://docs.microsoft.com/en-us/azure/service-bus-messaging/topic-filters)** 

**Publisher Console Application: (.NET Core Console Application)** using System; 
```csharp
using System.Threading.Tasks; 

using Azure.Messaging.ServiceBus; 

class ProgramToSentInTopic 

{ 

`    `static string connectionString = "Endpoint=sb://dssdemo.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedA ccessKey=t0P0CtA3PhEZLmzsEHSFijxFmXH4Uk8JYXhbMqoK+JM="; 

`    `static string topicName = "courses"; 

`    `static ServiceBusClient client; 

`    `static ServiceBusSender sender; 

`    `static async Task Main() 

`    `{ 

`        `client = new ServiceBusClient(connectionString); 

`        `sender = client.CreateSender(topicName); 

`        `while (true) 

`        `{ 

`            `Console.WriteLine("Enter Message (exit to terminate): "); 

`            `string m = Console.ReadLine(); ![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.036.png)

`            `if (m == "exit") 

`                `break; 

`            `var msg = new ServiceBusMessage(m); 

`            `Console.WriteLine("Enter Author of message: "); 

`            `string author = Console.ReadLine(); 

`            `msg.ApplicationProperties.Add("Author", author); 

`            `msg.ApplicationProperties.Add("CreatedAt", DateTime.Now);             msg.ApplicationProperties.Add("Source", "DemoApp"); 

`            `msg.TimeToLive = new TimeSpan(0, 0, 5); 

`            `msg.MessageId = msg.GetHashCode().ToString();             await sender.SendMessageAsync(msg); 

`            `Console.WriteLine("Sent..."); 

`        `} 

`        `await sender.DisposeAsync(); 

`        `await client.DisposeAsync(); 

`    `} 

} 
```
**All Author Subscriber Console Application (.NET Core)** 
```csharp
using System; 

using System.Threading.Tasks; 

using Azure.Messaging.ServiceBus; 

class Program 

{ 

`    `static string connectionString = "<NAMESPACE CONNECTION STRING>"; 

`    `static string topicName = "<SERVICE BUS TOPIC NAME>"; 

`    `static string subscriptionName = "<SERVICE BUS - TOPIC SUBSCRIPTION NAME>"; //AllSubscription or SandeepSubscription 

`    `static ServiceBusClient client; 

`    `static ServiceBusProcessor processor; 

`    `static async Task **MessageHandler**(ProcessMessageEventArgs args) ![ref1]

`    `{ 

`        `string body = args.Message.Body.ToString(); 

`        `Console.WriteLine($"Received: {body} from subscription: {subscriptionName}");         await args.CompleteMessageAsync(args.Message); 

`    `} 

`    `static Task **ErrorHandler**(ProcessErrorEventArgs args) 

`    `{ 

`        `Console.WriteLine(args.Exception.ToString()); 

`        `return Task.CompletedTask; 

`    `} 

`    `static async Task Main() 

`    `{ 

`        `client = new **ServiceBusClient**(connectionString); 

`        `var options = new ServiceBusProcessorOptions(); 

`        `options.ReceiveMode = ServiceBusReceiveMode.PeekLock; 

`        `processor = client.**CreateProcessor**(topicName, subscriptionName, options);         

`        `try 

`        `{ 

`            `processor.ProcessMessageAsync += MessageHandler; 

`            `processor.ProcessErrorAsync += ErrorHandler; 

`            `await processor.StartProcessingAsync(); 

`            `Console.WriteLine("Wait for a minute and then press any key to end the processing");             Console.ReadKey(); 

`            `Console.WriteLine("\nStopping the receiver..."); 

`            `await processor.StopProcessingAsync(); 

`            `Console.WriteLine("Stopped receiving messages"); 

`        `} 

`        `finally 

`        `{ 

`            `await processor.DisposeAsync(); 

`            `await client.DisposeAsync(); ![ref2]        } 

`    `} 

} 
```
**AuthorSandeep** Subscription (Author = Sandeep) ![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.037.png)

![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.038.jpeg)

**Session Service Bus** 

Service Bus sessions enable joint and ordered handling of unbounded sequences of related messages. To realize a **FIFO  guarantee**  in  Service  Bus  you  need  to  use  **Sessions**.  Any  sender  can  create  a  session  when  submitting messages into a topic or queue by setting the[ SessionId ](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.servicebus.message.sessionid#Microsoft_Azure_ServiceBus_Message_SessionId)broker property to some application-defined identifier that is unique to the session. 

![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.039.png)

**To send messages in a session. message.SessionId = "abcd";** 

**To Receive Messages:**  
![](https://github.com/ravishashu/Domain-Driven-Design/blob/master/Images/Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.040.png)
```csharp
using System; 
using System.Threading.Tasks; using Azure.Messaging.ServiceBus; 

class Program ![ref1]

{ 

`    `static string connectionString = "<NAMESPACE CONNECTION STRING>"; 

`    `static string queueName = "<QUEUE NAME>"; 

`    `static ServiceBusClient client; 

`    `static ServiceBusSessionProcessor processor; 

`    `static async Task **MessageHandler**(**ProcessSessionMessageEventArgs** args)     { 

`        `string body = args.Message.Body.ToString(); 

`        `Console.WriteLine($"Received: {body}"); 

`        `await args.CompleteMessageAsync(args.Message); 

`    `} 

`    `static Task ErrorHandler(ProcessErrorEventArgs args) 

`    `{ 

`        `Console.WriteLine(args.Exception.ToString()); 

`        `return Task.CompletedTask; 

`    `} 

`    `static async Task Main() 

`    `{ 

`        `client = new ServiceBusClient(connectionString); 

`        `var options = new **ServiceBusSessionProcessorOptions**()         { 

`            `**SessionIds** = { "abcd" } 

`        `}; 

processor = client.**CreateSessionProcessor**(queueName, options); 

processor.ProcessMessageAsync += MessageHandler; processor.ProcessErrorAsync += ErrorHandler; 

await processor.StartProcessingAsync(); 

Console.WriteLine("Wait for a minute and then press any key to end the processing"); 

Console.ReadKey(); ![](https://github.com/ravishashu/Domain-Driven-Design/blob/master/Images/Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.041.png)

// stop processing  

Console.WriteLine("\nStopping the receiver..."); await processor.StopProcessingAsync(); Console.WriteLine("Stopped receiving messages"); 

`        `await processor.DisposeAsync();         await client.DisposeAsync(); 

`    `} 

} 
```
**Transactions in Brokered Messaging** 

Transaction support in Service Bus Brokered Messaging allows message operations to be performed within a transactional scope; however there are some limitations around what operations can be performed within the transaction. 

In the current release, only one top level messaging entity, such as a **only one queue** or or **only one topic** can participate in a transaction, and the transaction cannot include any other transaction resource managers, **making transactions spanning a messaging entity (multiple queues or topic) and a database not possible.** 

**Sending Transactional Messages:** 

When sending messages, the send operations can participate in a transaction allowing multiple messages to be sent within a transactional scope. This allows for “**all or nothing**” delivery of a series of messages to a single queue or topic. 

![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.042.png)

An example of the code used to send 10 messages to a queue as a single transaction from a console application is shown below. 

Messages that are sent as part of a transaction must specify a partition key. The key can be one of the following properties: session ID, partition key, or message ID.  **All messages in a given transaction must be in same partition key.** 

**Note: Partition Key in order of Priority** 

1. SessionId 
1. PartitionKey 
1. MessageId 

**To the project add reference to System.Transactions.** 



|using Microsoft.Azure.ServiceBus; |
| - |
|using Microsoft.Azure.ServiceBus.Management; |
|using System; |
|using System.Linq; |
|using System.Threading.Tasks; |
|**using System.Transactions;** |
||
|class Program |
|{ |
|static void Main(string[] args) |
|{ |
|var queueName = "tranqueue"; |
|var connectionString = "Endpoint=sb://dssdemo.servicebus.windows.net/;SharedAccessKeyName=RootManag|
|eSharedAccessKey;SharedAccessKey=fXbUbJTu7hhrQO93ZslGSgV+L0l9PA3bxBV4ZOtbIpg="; |
|var queueClient = new QueueClient(connectionString, queueName);  |
|using (TransactionScope scope = new TransactionScope()) |
|{ |
|for (int i = 0; i < 10; i++) |
|{ |
|// Send a message |
|Message msg = new Message(System.Text.Encoding.UTF8.GetBytes("Message" + i)); |
|msg.**PartitionKey** = "demopartition"; |
|queueClient.SendAsync(msg).Wait(); |
|Console.Write("."); |
|} |
| - |
|Console.WriteLine("Done!"); |
|Console.WriteLine(); |
||
|// Should we commit the transaction? |
|Console.WriteLine("Commit sent 10 messages? (yes or no)"); |
|string reply = Console.ReadLine(); |
|if (reply.ToLower().Equals("yes")) |
|scope.**Complete**(); |
|} |
|Console.WriteLine(); |
|} |
|} |

Receive is not part of transaction. Only operations which actually do something with the message on the broker are part of the transaction. ![](https://github.com/ravishashu/Domain-Driven-Design/blob/master/Images/Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.043.png)

These are: Send, Complete, Deadletter, Defer. Receive itself already utilizes the peeklock concept on the broker. 

**Note: Partitioned queues and topics aren't supported in the Premium messaging tier. Sessions are supported in the premier tier by using SessionId.** 




