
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

![](Aspose.Words.c2595aa5-fc84-41ac-8cb0-9ae3a6ffaafa.004.png)

**Relayed Messaging** 

Suppose your applications need to both send and receive messages, or perhaps you want a direct link between them and you don't need a broker to store messages. To address scenarios such as this, Service Bus provides relays. 

- Relays  are  the  right  solution  when  you  need  direct  communication  between  applications.  For  example, consider an airline reservation system running in an on-premises datacenter that must be accessed  from check-in kiosks, mobile devices, and other computers. Applications running on all of these systems could rely on Service Bus relays in the cloud to communicate, wherever they might be running. 
- The **Azure Relay service** enables you to securely expose services that run in your corporate network to the public cloud. You can do so without opening a port on your firewall, or making intrusive changes to your corporate network infrastructure. 
