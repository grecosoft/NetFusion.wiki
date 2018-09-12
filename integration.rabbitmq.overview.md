# RabbitMq Overview

The *NetFusion.RabbitMq* plugin provides the publishing and receiving of messages from *RabbitMq* queues.  The same service and methods used to dispatch in-process commands and domain-events are used to send messages to *RabbitMq*.  This allows changing an application's behavior without having to change the calling code.  All that is required is to define an exchange/queue for the associated message type.

The *NetFusion.RabbitMq* plugin is build on the [EasyNetQ](http://easynetq.com/) open-source project.  This open-source project implements features such as connection management and subscription threading on top of the official .NET *RabbitMq* library.  So these concerns don't need to be replicated within the plug-in implementation, the *EasyNetQ* library is used.  This library was selected since it provides interfaces at multiple levels of abstraction.  It provides a high level interface that will create exchanges and queues based on .NET types and an lower level advanced interface.  The lower level interface provides connection management and queue subscription threading but does not define exchanges and queues based on .NET types.

the *NetFusion.RabbitMq* plugin utilizes the higher level connection and subscription interfaces but uses the lower level interface for declaring the exchanges and queues.  This decision was based on implementing a design that is more declarative based so the consuming code simply sends a command or publishes a domain-event without regards to the delivery details.  For example, a domain-event might be initially handled in-process but to increase throughput, it i
s changed to be published to *RabbitMq* for asynchronous processing by consuming applications.

## Design Features

The following lists of the the details of the implemented design.

* As mentioned above, the responsibility of how a message is published is moved from the code dispatching the message to a configuration based on the message's type.
* The *NetFusion.RabbitMQ* plugin delegates to the core *NetFusion.Messaging* plugin to find the associated message handler to which a received messaged should be dispatched.
* One issue with message based applications is the discovering of the message types and how they are handled.  The plugin, as part of the bootstrap process, logs all message types and how they are delivered with their associated exchange/queue.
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

For messages with corresponding exchanges and queues to be published, the *RabbitMqPublisher* class must be registered during the bootstrapping of the *NetFusion* application container.  This class is contained within the *NetFusion.RabbitMQ* Nuget package.   The following shows the publisher being added along with the *RabbitMqLoggerConfig* configuration specifying the logger to which the underlying *EasyNetQ* library should log.

The following *Nuget* packages need to be added to the application host (normally a Web Api project):

* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.RabbitMQ
* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Serialization

```C#
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using System;
using NetFusion.Bootstrap.Configuration;
using NetFusion.Messaging.Config;
using NetFusion.RabbitMQ.Publisher;
using NetFusion.RabbitMQ.Logging;
using NetFusion.Base.Serialization;
using NetFusion.Serialization;

namespace Demo.WebApi
{
    // Configures the HTTP request pipeline and bootstraps the NetFusion 
    // application container.
    public class Startup
    {
        private readonly IConfiguration _configuration;
        private readonly ILoggerFactory _loggerFactory;

        public Startup(IConfiguration configuration, ILoggerFactory loggerFactory)
        {
            _configuration = configuration ?? throw new ArgumentNullException(nameof(configuration));
            _loggerFactory = loggerFactory ?? throw new ArgumentNullException(nameof(loggerFactory)); 
        }

        public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            // Support REST/HAL based API responses.
            services.AddMvc(options => {

            });

            // Create and NetFusion application container based on Microsoft's abstractions:
            var builtContainer = CreateAppContainer(services, _configuration, _loggerFactory);

            // Start all modules in the application container and return created service-provider.
            // If an open-source DI container is needed, this is where it would be populated and returned.
            builtContainer.Start();
            return builtContainer.ServiceProvider;
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            IApplicationLifetime applicationLifetime)
        {
            // This registers a method to be called when the Web Application is stopped.
            // In this case, we want to delegate to the NetFusion AppContainer so it can
            // safely stopped.
            applicationLifetime.ApplicationStopping.Register(OnShutdown);

            app.UseAuthentication();
            app.UseMvc();
        }

        // Creates a NetFusion application container used to populate the service-collection 
        // for a set of discovered plug-ins.
        private IBuiltContainer CreateAppContainer(IServiceCollection services, IConfiguration configuration, ILoggerFactory loggerFactory)
        {
            // Creates an instance of a type resolver that will look for plug-ins within 
            // the assemblies matching the passed patterns.
            var typeResolver = new TypeResolver(
                "Demo.WebApi",
                "Demo.*");

            return services.CreateAppBuilder(configuration, loggerFactory, typeResolver)
                .Bootstrap(c => {
                    c.WithConfig((MessageDispatchConfig mc) => {
                        mc.AddMessagePublisher<RabbitMqPublisher>();
                    });

                    c.WithConfig((RabbitMqLoggerConfig config) => {
                        config.SetLogFactory(loggerFactory);
                    });

                    c.WithServices(reg =>
                     {
                        reg.AddSingleton<ISerializationManager, SerializationManager>();
                     });
                })
                .Build();
        }

        private static void OnShutdown()
        {
            AppContainer.Instance.Dispose();
        }
    }
}
```

Also, the implementation to use for the *ISerializationManager* must be specified as a *singleton* service withing the service-collection.

If exchanges and queues are defined without having this publisher registered, the following warning will be logged:

![IMAGE](./img/rabbitmq/missing.config.warning.png)

## Exchange Registries

Applications specify which messages are published to an exchange by defining one or more *IExchangeRegistry* implementations.  Implementations of this type are discovered and instantiated during the plugin bootstrap process.  The *ExchangeRegistryBase* class provides a base implementation of this class.  The following is an example:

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

* A message type can only be associated with one type of exchange.
* The specified exchange/queue names must be unique to a given message broker.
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

However, for a RPC style message exchange, the following is valid since the specified action names are different.  RPC styles messages will be discussed within their respective section.  But in summary, a RPC style command is sent to a work-queue defined by the consumer of the command (RpcRequests in the below code).  When the command is send to this exchanged on the client, the command is tagged with the associated action name (in the below example this is the second argument being passed.)  The consumer uses this action name to invoke the correct handler.  This allows a single work-queue to be use for several related commands for increased efficiency.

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

Domain-Events and commands are published/sent to exchanges utilizing the same service used to dispatch in-process handled messages.  The same *IMessagingService* interface and methods are used used.  The below shows an example of publishing a domain-event:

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
TopicQueue("GermanAutos", "AutoSales",
           "AUDI.*", "BMW.*", BusName = "testBus")]
public void GermanAutoSold(TestDomainEvent evt)
{
    Console.WriteLine(evt.ToIndentedJson());
}

```

Now that the common configurations and setup have been discussed, each type of exchange will be discussed with a provided example.