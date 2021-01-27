# RabbitMQ Overview

The *NetFusion.RabbitMq* plugin provides the publishing and receiving of messages from *RabbitMq* exchanges.

| NuGet Package | NetFusion.RabbitMQ                                           |
| ------------- | ------------------------------------------------------------ |
| Registration  | services.CompositeAppBuilder().AddRabbitMq().Compose();      |
| Types         | ExchangeRegistryBase, IMessageConsumer, [DirectQueue], [FanOutQueue], [RpcQueue], [ToppicQueue], [WorkQueue], IMessagingService |
| Sample Code   | NetFusion-Examples/Examples/Source/ServiceBus<br/>NetFusion-Examples/Examples/Source/ServiceBusSubscriber |

```bash
dotnet add package NetFusion.RabbitMQ
```

---

![IMAGE](./img/lightbulb-icon.png) *The same service and methods used to dispatch in-process commands and domain-events are used to send messages to RabbitMQ.  This allows changing an application's behavior without having to change the calling code.  All that is required is to define an exchange/queue for the associated message type.*

---

The *NetFusion.RabbitMq* plug-in is build on the [EasyNetQ](http://easynetq.com/) open-source project.  This library was selected since it provides interfaces at multiple levels of abstraction.  The *NetFusion.RabbitMq* plug-in utilizes the higher level connection and subscription interfaces but uses the lower level interface for declaring the exchanges and queues.

## Design Features

The following lists the details of the implemented design.

* As mentioned above, the responsibility of how a message is published is moved from the code dispatching the message to a configuration based on the message's type.
* The *NetFusion.RabbitMQ* plug-in delegates to the core *NetFusion.Messaging* plug-in to find the associated message handler to which a received message should be dispatched.
* One issue with message based applications is the discovering of the message types and how they are handled.  The plug-in, as part of the bootstrap process, logs all message types and how they are delivered with their associated exchange/queue.
* Within a microservice based architecture, it is considered a best practice to share message serialization formats and not types between services.  For this reason, JSON is the default message serialization.  When publishing a message, the type of the message is used to determine if there is an associated exchange/queue.  On the receiving end of a message, the message parameter type for the subscribed handler method is used to determine the type into which the message is deserialized.

## Message Publisher

The *NetFusion.RabbitMq* plug-in extends the base *NetFusion.Messaging* plug-in by providing an implementation of the base *IMessagePublisher* interface.  When configured, the modules within this plug-in will determine the message types for which there are associated exchanges and queues.  Also, the plug-in will prepare the needed broker connections by reading a section from the application's configuration file.  Lastly, there is a subscription module that finds the message handlers that should be subscribed to queues and invoked when a message arrives within the queue.  The following two steps are required to configure the plug-in:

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
                    "userName": "demo",
                    "password": "papillion",
                    "vHostName": "/netfusion",

                    "hosts": [{
                        "hostName": "localhost",
                        "port": "5682"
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

The configuration file for both the publishing and subscribing applications are mostly the same.

### Register RabbitMq Message publisher

For message types with corresponding exchanges and queues to be published, the *RabbitMqPublisher* class must be registered with the base *NetFusion.Messaging* plug-in.  When the *RabbitMQ* plug-in is added to the composite-container, this registration automatically happens.

Since the use of *RabbitMQ* is an infrastructure decision, the following will add the corresponding NuGet package to the following projects:

```bash
dotnet add ./src/Components/Demo.Infra/Demo.Infra.csproj package NetFusion.RabbitMQ 
dotnet add ./src/Components/Demo.Domain/Demo.Domain.csproj package NetFusion.Messaging.Types 
dotnet add ./src/Components/Demo.App/Demo.App.csproj package NetFusion.Messaging 
```

Next, add the *RabbitMQ* plug-in to the composite-container by calling the *AddRabbitMq* extension methods defined on *ICompositeContainerBuilder*.

```bash
nano ./src/Demo.WebApi/Startup.cs
```

```C#
public void ConfigureServices(IServiceCollection services)
{
    services.CompositeContainer(_configuration, new SerilogExtendedLogger())

        .AddRabbitMq()

        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddControllers(); 
}
```

## Exchange Registries

Applications specify which messages are published to an exchange by defining one or more *IExchangeRegistry* implementations.  Implementations of this type are discovered and instantiated during the plug-in bootstrap process.  The *ExchangeRegistryBase* class provides a base implementation of this interface.  The following is an example:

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
* An application can specify multiple exchange registry classes.

## General Constraints

When defining the exchange for different message types, the following are the constraints that must be followed.  If these constraints are not satisfied, an exception will be raised during the bootstrap process.

* A message type can only be associated with only one type of exchange.
* The specified exchange/queue names must be unique to a given message broker virtual-host.
* The queue to which RPC style message are published do not have to be unique per broker.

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

However, for a RPC style message exchange, the following is valid since the specified action names are different.  RPC styles messages will be discussed within their respective section.  In summary, a RPC style command is sent to a work-queue defined by the consumer of the command (RpcRequests in the below code).  When the command is sent to this exchange, the command is tagged with the associated action name (in the below example this is the second argument being passed.)  The consumer uses this action name to invoke the correct handler.  This allows a single work-queue to be use for several related commands for increased efficiency.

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
                    "userName": "demo",
                    "password": "papillion",
                    "vHostName": "/netfusion",

                    "hosts": [{
                        "hostName": "localhost",
                        "port": "5682"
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

---

![IMAGE](./img/lightbulb-icon.png)*When a message is published to an exchange, the associated content-type is set as a RabbitMQ message property.  The value of this property is then used on the receiving end to deserialize the message before dispatching the associated in-process message handler.*

---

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

Domain-Events and Commands are published/sent to exchanges utilizing the same service used to dispatch in-process handled messages.  The same *IMessagingService* interface and methods are used.  The below shows an example of publishing a domain-event:

```C#
public async Task DomainEvent()
{
    var e = new TestDomainEvent("AUDI", "A4");
    await _messaging.PublishAsync(e);
}
```

## Message Subscribers

Subscribers specify that a message handler should be bound to a queue by decorating the method with an attribute deriving from: *SubscriberQueueAttribute*.  Each of the derived attributes will be discussed within the documentation specific to a given type of exchange/queue.  The following shows an example of a message handler being bound to a *Topic* exchange queue:

```C#
[TopicQueue("GermanAutos", "AutoSales",
           "AUDI.*", "BMW.*", BusName = "testBus")]
public void GermanAutoSold(TestDomainEvent evt)
{
    Console.WriteLine(evt.ToIndentedJson());
}

```

Now that the common configurations and overall design have been discussed, each type of exchange will be discussed with a provided example.
