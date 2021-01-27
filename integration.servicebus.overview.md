# Azure Service Bus Plug-in Overview

The *NetFusion.AzureServiceBus* plug-in provides the publishing and receiving of messages from *Azure Service Bus* namespaces.

| NuGet Package | NetFusion.AzureServiceBus                                    |
| -------- | ------------------------------------------------------------ |
| Registrations | services.CompositeAppBuilder().AddAzureServiceBus().Compose(); |
| Types | NamespaceRegistryBase, IMessageConsumer, [QueueSubscription], [TopicSubscription], [RpcQueueSubscription], IMessagingService |
|Sample Code | NetFusion-Examples/Examples/Source/ServiceBus<br />NetFusion-Examples/Examples/Source/ServiceBusSubscriber |

```bash
dotnet add package NetFusion.AzureServiceBus
```

---

![IMAGE](./img/lightbulb-icon.png) *The same service and methods used to dispatch in-process commands and domain-events are used to send messages to Azure Service Bus.  This allows changing an application's behavior without having to change the calling code.  All that is required is to define an exchange/queue for the associated message type.*

---

The *NetFusion.Azure.ServiceBus* plug-in extends the main messaging pipeline defined by the core *NetFusion.Messaging* plug-in. When a *NetFusion* based microservice bootstraps, the *ServiceBus* plug-in adds an implementation of the *IMessagePublisher* interface to the collection of processors invoked when a message is published. All messages, regardless of the implementation technology used to deliver the message, are published by injecting the *IMessagingService* contract into a dependent component such as a WebApi controller.

As with all other messaging delivery plug-ins, the *ServiceBus* plug-in allows for easy configuration of different messaging pattern exchanges between publishers and consumers. The plug-in when bootstrapped, finds all topic, queue, and subscription definitions to be created and issues commands to the *ServiceBus REST Management Api*. 

## Supported Messaging Patterns ##

The plug-in allows for easy configuration of the following message exchange patterns:

- Publisher Service sends Command to Subscribing Service defined Queue and expects no Response.
- Publisher Service sends Command to Subscribing Service defined Queue and expects a Response to be placed on a corresponding Reply Queue sometime in the future that is correlated to the original sent Command.
- Publisher Service sends Command to Subscribing Service defined Queue and immediately expects a Response to be returned on a corresponding Reply queue (RPC).
- Publisher Service defines a Topic to which it publishes Domain-Events that other Subscribing Services can subscribe.