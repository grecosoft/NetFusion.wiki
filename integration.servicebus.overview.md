# Azure Service Bus Plugin Overview

The *NetFusion.AzureServiceBus* plugin provides the publishing and receiving of messages from *Azure Service Bus* namespaces.

| nuget    | NetFusion.AzureServiceBus                                    |
| -------- | ------------------------------------------------------------ |
| register | services.CompositeAppBuilder().AddAzureServiceBus().Compose(); |
| types    | NamespaceRegistryBase, IMessageConsumer, [QueueSubscription], [TopicSubscription], [RpcQueueSubscription], IMessagingService |
|sample code | NetFusion-Examples/Examples/Source/ServiceBus |
|            | NetFusion-Examples/Examples/Source/ServiceBusSubscriber |

```bash
dotnet add package NetFusion.AzureServiceBus
```

---

![IMAGE](./img/lightbulb-icon.png) *The same service and methods used to dispatch in-process commands and domain-events are used to send messages to Azure Service Bus.  This allows changing an application's behavior without having to change the calling code.  All that is required is to define an exchange/queue for the associated message type.*

---

The *NetFusion.Azure.ServiceBus* plugin extends the main messaging pipeline defined by the core *NetFusion.Messaging* plugin. When a *NetFusion* based microservice bootstraps, the *ServiceBus* plugin adds an implementation of the *IMessagePublisher* interface to the collection of processors invoked when a message is published. All messages, regardless of the implementation technology used to deliver the message, are published by injecting the *IMessagingService* contract into a dependent component such as a WebApi controller.

As with all other messaging delivery plugins, the *ServiceBus* plugin allows for easy configuration of different messaging pattern exchanges between publishers and consumers. The plugin when bootstrapped, finds all topic, queue, and subscription definitions to be created and issues commands to the *ServiceBus REST Management Api*. 

## Supported Messaging Patterns ##

The plugin allows for easy configuration of the following message exchange patterns:

- Publisher Service sends Command to Subscribing Service defined Queue and expects no Response.
- Publisher Service sends Command to Subscribing Service defined Queue and expects a Response to be placed on a corresponding Reply Queue sometime in the future that is correlated to the original sent Command.
- Publisher Service sends Command to Subscribing Service defined Queue and immediately expects a Response to be returned on a corresponding Reply queue (RPC).
- Publisher Service defines a Topic to which it publishes Domain-Events that other Subscribing Services can subscribe.