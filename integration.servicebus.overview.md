# Azure Service Bus Plugin Overview

The **NetFusion.Azure.ServiceBus** plugin extends the main messaging pipeline defined by the core **NetFusion.Messaging** plugin. When a ***NetFusion*** based Microservice bootstraps, the *ServiceBus* plugin adds an implementation of the *IMessagePublisher* interface to the collection of processors invoked when a message is published. All messages, regardless of the implementation technology used to deliver the message, are published by injecting the *IMessagingService* contract into a dependent component such as a WebApi controller.

As with all other messaging delivery plugins, the *ServiceBus* plugin allows for easy configuration of different messaging pattern exchanges between publishers and consumers. The plugin when bootstrapped, finds all topic, queue, and subscription definitions to be created and issues commands to the *ServiceBus REST Management Api*. 

## Supported Messaging Patterns ##

The plugin allows for easy configuration of the following message exchange patterns:

- Publisher Service sends Command to Subscribing Service defined Queue and expects no Response.
- Publisher Service sends Command to Subscribing Service defined Queue and expects a Response to be placed on a corresponding Reply Queue sometime in the future that is correlated to the original sent Command.
- Publisher Service sends Command to Subscribing Service defined Queue and immediately expects a Response to be returned on a corresponding Reply queue (RPC).
- Publisher Service defines a Topic to which it publishes Domain-Events that other Subscribing Services can subscribe.

## NuGet Package ##

The following NuGet package provides an implementation of the ServiceBus plugin:

**NetFusion.Azure.ServiceBus**

The NuGet can be installed by using a development IDE or by issuing the following CLI command:

 ```bash
dotnet add ./Demo.WebApi.csproj package NetFusion.Azure.ServiceBus 
 ```
