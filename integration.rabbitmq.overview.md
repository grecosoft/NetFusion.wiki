# RabbitMQ Plugin Setup

The *NetFusion.Integration.RabbitMq* plugin provides sending commands to queue and publishing domain-events to exchanges.

```bash
dotnet add package NetFusion.Integration.RabbitMQ
```

---

![IMAGE](./img/lightbulb-icon.png) *The same IMessagingService methods used to dispatch in-process commands and domain-events are used for dispatching to RabbitMQ.  This allows changing an application's behavior without having to change the calling code and provides a consistent API for all messaging implementations (RabbitMQ, Azure ServiceBus, Redis...). The responsibility of how a message is published is moved from the code dispatching the message to a routing based on the message's type.*

---

## Supported Features

- Sending a Command to work queue for asynchronous processing
- Sending a Command to work queue for processing having an asynchronous response returned on a reply queue
- Publishing of Domain-Events to Direct, Topic, and Fanout exchanges
- Sending a RPC Commands between microservices
- Optional automatic creation of all Exchanges, Queues, Bindings, and Subscriptions

## Adding RabbitMQ Plugin to Microservice

The following assumes the Microservice template, provided by NetFusion, was used to create the initial microservice based solution as was done for the examples.  The following shows the structure of a microservice solution generated from the template and used for the RabbitMQ examples:

![MAGE](./img/rabbitmq/example.solution.png)

The examples can be following by making a copy of the Example microservice found here:

``` bash
NetFusion-Examples/Examples/Source/Example
```

The solution containing the completed RabbitMQ examples is here:  

``` bash
NetFusion-Examples/Examples/Source/Examples.RabbitMQ
```

Since the use of *RabbitMQ* is an infrastructure decision, add a reference to the *NetFusion.Infrastructure.RabbitMQ* NuGet containing the plugin to the infrastructure project as follows:

``` bash
dotnet add ./src/Components/Demo.Infra/Demo.Infra.csproj package NetFusion.Infrastructure.RabbitMQ 
```

Edit the Program.cs file for the Microservice's WebApi project to add the plugin to the composite-application:

``` {#numCode C# .numberLines}
// Add Plugins to the Composite-Container:
builder.Services.CompositeContainer(builder.Configuration, new SerilogExtendedLogger())
    .AddSettings()
    .AddMessaging()
  
    .AddRabbitMq()
    .InitPluginConfig<RabbitMqConfig>(c => c.IsAutoCreateEnabled = true)

    .AddPlugin<InfraPlugin>()
    .AddPlugin<AppPlugin>()
    .AddPlugin<DomainPlugin>()
    .AddPlugin<WebApiPlugin>()
    .Compose(s =>
    { 
        s.AddSingleton<ISerializationManager, SerializationManager>();
    });
```

---

![IMAGE](./img/lightbulb-icon.png) *Note that the RabbitMQ plugin requires an implementation of ISerializationManager to be registered for serializing and deserializing sent and received messages based on content-type.  This is done above in the Compose method which is the last place services can be registered.*

---


Define the configuration section within app settings.json used by the plugin:

``` json
{
  "logging": {
    "seqUrl": "http://localhost:5341"
  },
  "netfusion": {
    "rabbitMq": {
      "connections": {
        "testBus" : {
          "username": "demo",
          "password": "papillion",
          "vHostName": "/netfusion",
          "hosts": [
            {
              "hostname": "localhost",
              "port": "5682"
            }
          ]
        }
      }
    }
  }
}

```

When a command is sent or domain-event published, a class derived from *RabbitMqRouter* providing a fluent api is used to determine how the message is routed to RabbitMQ.  The microservice sending the message specifies the queue or exchanged to which the message will be delivered.  The subscribing microservice uses the same fluent api to specify how a received message is dispatched to an associated message handler.  

Create the following class named *RabbitMqBusRouter* within the *Examples.RabbitMq.Infra* project:

``` C#
using NetFusion.Integration.RabbitMQ;

namespace Examples.RabbitMq.Infra;

public class RabbitMqBusRouter : RabbitMqRouter
{
    public RabbitMqBusRouter() : base("testBus")
    {
    }

    protected override void OnDefineEntities()
    {
       
    }
}
```

Each example, in the sections that follow, will add message routes to the above class.



- Mention testBus in router corresponds to configuration
- Mention the IsAutoCreateEnabled property





