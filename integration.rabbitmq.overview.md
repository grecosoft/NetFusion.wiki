# RabbitMq Overview

The *NetFusion.RabbitMq* plugin provides the publishing and receiving of messages from *RabbitMq* queues.  The same service and methods used to dispatch in-process commands and domain-events are used to send messages to *RabbitMq*.  This allows changing an application's behavior without having to change the calling code.  All that is required is to define an exchange/queue for the associated message type.

The *NetFusion.RabbitMq* plugin is build on the [EasyNetQ](http://easynetq.com/) open-source project.  This open-source project implements features such as connection management and subscription threading on top of the official .NET *RabbitMq* library.  So these concerns don't need to be replicated within the plug-in implementation, the *EasyNetQ* library is used.  This library was selected since it provides interfaces at multiple levels of abstraction.  It provides a high level interface that will created exchanges and queues based on .NET types and an lower level advanced interface.  The lower level interface provides connection management and queue subscription threading but does not define exchanges and queues based on .NET types.

the *NetFusion.RabbitMq* plugin utilizes the higher level connection and subscription interfaces but uses the lower level interface for declaring the exchanges and queues.  This decision was based on implementing a design that is more declarative based so the consuming code simply sends a command or publishes a domain-event without regards to the delivery details.  For example, a domain-event might be initially handled in-process but to increase throughput, it is changed to be published to *RabbitMq* for asynchronous processing by a consuming application.

## Design Features

The following lists of the the details of the implemented design.

* As mentioned above, the responsibility of how a message is published is moved from the code dispatching the message to a configuration based on the message's type.
* The core *NetFusion.Messaging* plugin is delegated to find the associated message handlers and dispatching a received message to the associated in-process handler.
* One issue with message based applications is the discovering of the message types and how they are handled.  The plugin, as part of the bootstrap process, logs all message types and how they are delivered with their associated exchange/queue if broker based.
* Within a microservice based architecture, it is considered a best practice to share message serialization formats and not shared types between services.  For this reason, JSON is the default message serialization.  When publishing a message, the type of the message is used to determine if there is an associated exchange/queue.  On the receiving end of a message, the message parameter type for the subscribed handler method is used to determine the type into which the message is deserialized.

## Message Publisher

The *NetFusion.RabbitMq* plugin extends the base *NetFusion.Messaging* plugin by providing an implementation of the base *IMessagePublisher* interface.  When configured, the modules within this plugin will determine the message types for which there are associated exchanges and queues.  Also, the plugin will prepare the needed broker connections by reading a section from the application's configuration file.  Lastly, there is a subscription module that finds the message handlers that should be subscribed to queues and invoked when a message arrives within the queue.  The following two steps are required to configure the plugin:

### Add Configuration Section

The following shows an example configuration for an application using a single broker instance:

``` JSON
{
    "netfusion":
    {
        "rabbitMQ": {
            "connections": [
                {
                    "busName": "testBus",
                    "userName": "guest",
                    "password": "guest",
                    "vHostName": "netfusion",

                    "hosts": [{
                        "hostName": "localhost"
                    }],

                    "queueSettings": [
                        {
                            "queueName": "SweetishAutos",
                            "routeKeys": ["SAAB.*", "VOLVO.*", "NEVS.*"]
                        }
                    ]
                }
            ]
        }
    }
}
```

The configuration file for both the publishing and subscribing applications are the same.

### Register RabbitMq Message publisher

For messages with corresponding exchanges and queues to be published, the *RabbitMqPublisher* class must be registered during the bootstrapping of the *NetFusion* application container.  The following shows the publisher being added:

```C#
// Creates a NetFusion application container used to populate the service-collection
// for a set of discovered plug-ins.
private static IBuiltContainer CreateAppContainer(IServiceCollection services,
    IConfiguration configuration, 
    ILoggerFactory loggerFactory)
{
    // Creates an instance of a type resolver that will look for plug-ins within
    // the assemblies matching the passed patterns.
    var typeResolver = new TypeResolver(
        "Demo.WebApi",
        "Demo.*");

    return services.CreateAppBuilder(
            configuration,
            loggerFactory,
            typeResolver)

        .Bootstrap(c => {
            c.WithConfig((MessageDispatchConfig mc) => {
                mc.AddMessagePublisher<RabbitMqPublisher>();
            });

            c.WithConfig((RabbitMqLoggerConfig config) => {
                config.SetLogFactory(loggerFactory);
            });
        })
        .Build();
}
```

If exchanges and queues are defines without having the publisher registered, the following warning will be logged:

![IMAGE](./img/rabbitmq/missing.config.warning.png)

## Exchange Registries

Applications specify which messages are published to an exchange by defining one or more *IExchangeRegistry* implementations.  Implementations of this type are discovered and instantiated during the plug-in bootstrap process.  The *ExchangeRegistryBase* class provides a base abstract implementation of this class.  Registry class definitions are used to specify the exchange for messages that are to be published to *RabbitMq*.  The following is an example:

```C#
public class ExchangeRegistry : ExchangeRegistryBase
{
    protected override void OnRegister()
    {
        DefineTopicExchange<TestDomainEvent>("AutoSales", "testBus");

        DefineWorkQueue<TestCommand>("GeneratePdf", "testBus");
        DefineFanoutExchange<NotificationDomainEvent>("PartRequested", "testBus");
        DefineRpcExchange<GetPropertyTaxCommand>("RpcRequests", "CalculatePropertyTax", "testBus");
    }
}
```

Note the following about the above registry class:

* The base class has methods used to associate a message type with a type of exchange.
* Based on the type of the exchange, the associated message is either a Command or Domain-Event.
* The string value "testBus" in the above example corresponds to the *RabbitMQ* configuration specified within the application's configuration.
* An application can specified multiple exchange registry classes.

## General Constraints

When defining the exchange for different message types, the following are the constraints that must be follows.  If these constraints are not satisfied, an exception will be raised during the bootstrap process.

* A message type can only be associated with one type of exchange.
* The specified exchange/queue names must be unique to a given message broker.
* The exchange to which RPC style message are published do not have to be unique per broker.

The following is an invalid exchange definition:

```C#
public class ExchangeRegistry : ExchangeRegistryBase
{
    protected override void OnRegister()
    {
        DefineTopicExchange<TestDomainEvent>("AutoSales", "testBus", 
            c => c.ContentType = SerializerTypes.MessagePack);

        DefineTopicExchange<TestDomainEvent>("AutoSales", "testBus");
    }
}
```

The above will result in the following error log message:

![IMAGE](./img/rabbitmq/duplicate.exchange-name.error.png)

However, for a RPC style message exchange, the following is valid:

```C#
public class ExchangeRegistry : ExchangeRegistryBase
{
    protected override void OnRegister()
    {
        DefineRpcExchange<GetPropertyTaxCommand>("RpcRequests", "CalculatePropertyTax", "testBus");
        DefineRpcExchange<GetSalesTaxCommand>("RpcRequests", "CalculateSalesTax", "testBus");
    }
}
```

The details of RPC style messages will be discussed within message type specific documentation.  

## Serialization

Multiple message serializers can be registered and used at the same time.  This allows the serialization format of a message to change without having to republish any pending queued messages.  The content-type is specified at the exchange definition level.  By default, JSON message serialization is used.  However, this can be changed at the application and exchange levels within the application's configuration.  The following shows the *Message Pack* serializer being specified for a specific exchange:

```JSON
{
    "netfusion":
    {
        "rabbitMQ": {
            "connections": [
                {
                    "busName": "testBus",
                    "userName": "guest",
                    "password": "guest",
                    "vHostName": "netfusion",

                    "hosts": [{
                        "hostName": "localhost"
                    }],
                    "exchangeSettings":[
                        {
                            "exchangeName": "AutoSales",
                            "contentType": "application/x-msgpack"
                        }
                    ],

                    "queueSettings": [
                        {
                            "queueName": "SweetishAutos",
                            "routeKeys": ["SAAB.*", "VOLVO.*", "NEVS.*"]
                        }
                    ]
                }
            ]
        }
    }
}
```

When a message is published to an exchange, the associated content-type is set as a *RabbitMQ* message property.  The value of this property is then used on the receiving end to deserialize the message before dispatching the associated in-process message handler.

The serialization type for an exchange can also be specified within code when defining the exchange.  The following shows an example:

```C#
public class ExchangeRegistry : ExchangeRegistryBase
{
    protected override void OnRegister()
    {
        DefineTopicExchange<TestDomainEvent>("AutoSales", "testBus",
            c => c.ContentType = SerializerTypes.MessagePack);
    }
}
```

The first serialization type specified is used by searching in the following order:

* Application Configuration
* Exchange Definition
* Defaults to JSON Serialization

## Message Publishing

Domain-Events and commands are published to exchanges the same as messages handled in-process.  The *IMessagingService* interface is used.  The below shows an example of publishing a domain-event:

```C#
public async Task DomainEvent()
{
    var e = new TestDomainEvent("AUDI", "A4");
    await _messaging.PublishAsync(e);
}
```

## Message Subscribers

Subscribers specify that a message handler should be bound to a queue by decorating the method with an attribute deriving from: *SubscriberQueueAttribute*.  Each of the derived attributes will be discussed within the documentation specific to a given type of exchange.  The following shows an example of a message handler being bound to a *Topic* exchange queue:

```C#
TopicQueue("GermanAutos", "AutoSales",
           "AUDI.*", "BMW.*", BusName = "testBus")]
public void GermanAutoSold(TestDomainEvent evt)
{
    Console.WriteLine(evt.ToIndentedJson());
}

```

Now that the common configurations and setup have been detailed, each type of exchange will be discussed with a provided example.