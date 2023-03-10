# RabbitMQ Plugin Setup

The *NetFusion.Integration.RabbitMq* plugin provides sending commands to queue and publishing domain-events to exchanges.

```bash
dotnet add package NetFusion.Integration.RabbitMQ
```

---

![IMAGE](./img/lightbulb-icon.png) *The same IMessagingService methods used to dispatch in-process commands and domain-events are used for dispatching to RabbitMQ.  This allows changing an application's behavior without having to change the calling code and provides a consistent API for all messaging implementations (RabbitMQ, Azure ServiceBus, Redis...). The responsibility of how a message is published is moved from the code dispatching the message to a routing based on the message's type.*

---

## Supported Features

- Sending Commands to work queues for asynchronous processing
- Sending Commands to work queues for processing having an asynchronous response returned on a reply queue
- Publishing of Domain-Events to Direct, Topic, and Fanout exchanges
- Sending RPC Commands between microservices
- Optional automatic creation of all Exchanges, Queues, Bindings, and Subscriptions

## Adding RabbitMQ Plugin to Microservice

The following assumes the Example template, provided by NetFusion, was used to create the initial microservice based solution.  Execute the following to create a solution using the template.  First, install the template by executing the following:

``` bash
dotnet new install NetFusion.Templates.Examples
```

Create a directory for the example:

``` bash
mkdir Examples.RabbitMQ
```

Execute the following to generate the solution:

``` bash
cd Examples.RabbitMQ
dotnet new netfusion-examples -p 5003
cd src/
dotnet build
```

The solution containing the completed RabbitMQ examples can be found here:  

``` bash
NetFusion-Examples/Examples/Source/Examples.RabbitMQ
```

### Add RabbitMQ Nuget Package

Since the use of *RabbitMQ* is an infrastructure concern, add a reference to the *NetFusion.Infrastructure.RabbitMQ* Nuget containing the plugin to the infrastructure project as follows:

``` bash
dotnet add ./src/Components/Examples.RabbitMQ.Infra/Examples.RabbitMQ.Infra.csproj package NetFusion.Integration.RabbitMQ
```

### Register Plugin

Edit the *Program.cs* file for the Microservice's WebApi project to add the plugin to the composite-application.  Add the following lines as shown below in the complete code listing:

``` C#
.AddRabbitMq()
.InitPluginConfig<RabbitMqConfig>(c => c.IsAutoCreateEnabled = true)
```

When routing messages to RabbitMQ queues and exchanges, they will be automatically created based on the properties specified by the route if the *IsAutoCreateEnabled* property is set to true.

### Add Serialization Nuget Package

The RabbitMQ plugin requires an implementation of *ISerializationManager* to be registered for serializing and deserializing sent and received messages based on content-type.  

``` C#
dotnet add ./src/Components/Examples.RabbitMQ.Infra/Examples.RabbitMQ.Infra.csproj package NetFusion.Services.Serialization
```

The registration can be done in the *Compose* method which is the last place services can be registered as shown below in the complete code listing.

### Complete Code Listing

``` C#
// Add Plugins to the Composite-Container:
builder.Services.CompositeContainer(builder.Configuration, new SerilogExtendedLogger())
    .AddSettings()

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

### Configuration Settings

Define the configuration section within app *settings.json* used by the plugin:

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

### RabbitMQ Router

When a command is sent or domain-event published, a class derived from *RabbitMqRouter* providing a fluent api is used to determine how the message is routed to RabbitMQ.  The microservice sending the message specifies the queue or exchanged to which the message will be delivered.  The subscribing microservice uses the same fluent api to specify how a received message is dispatched to an associated message handler.  

Create the following class named *RabbitMqBusRouter* within the *Examples.RabbitMq.Infra* project within the *Routers* directory:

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

The value passed to the base constructor (*testBus* in this case) is the name of the connection specified within the application settings to which the routing applies.

Each example, in the sections that follow, will add message routes to the above class.





