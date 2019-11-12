# Redis Overview

The *NetFusion.Redis* plugin is based on the *StackExchange.Redis* Nuget package.  This plugin provides the following features:

* Consistent configuration.
* Exposes the configured underlying database and subscriber interfaces provided by *StackExchange.Redis*.
* Provides an implementation of the *IMessagePublisher* interface allowing domain-events to be published to *Redis* channels.
* Implements subscribing in-process domain-event handlers to *Redis* channels that will be invoked when a message matching the specified channel pattern is published.

Beyond configuration, this plugin does not extend the already provided *StackExchange.Redis* database and subscriber interfaces.  Most of the extensions are centered around providing a declarative approach for specifying which *Redis* channel a domain-event should be published and allowing subscribers to bind in-process event handlers.

| nuget    | NetFusion.Redis                                              |
| -------- | ------------------------------------------------------------ |
| register | services.CompositeAppBuilder().AddRedis().Compose();           |
| types    | IMessagingService, IRedisService, IDatabase, ISubscriber, ChannelRegistry, IMessageConsumer, [ChannelSubscription] |

Note that the *StackExchange.Redis* NuGet package is also used by Microsoft for providing an implementation of the *IDistributedCache* interface for caching data to *Redis*.

## Configuration

Configuring the *NetFusion.Redis* plugin is similar to the other plugins.  This section will discuss the *Redis* specific configuration settings.  

Add the *NetFusion.Redis* plugin nuGet package to the *Demo.Infra* project as follows:

```bash
dotnet add ./src/Components/Demo.Infra/Demo.Infra.csproj package NetFusion.Redis
```

Next, add the *NetFusion.Redis* plugin to the composite-container by updating the host's *Startup* class:
```bash
nano ./src/Demo.WebApi/Startup.cs
```

```C#
public void ConfigureServices(IServiceCollection services)
{        
    services.CompositeContainer(_configuration)

        .AddRedis()

        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddMvc();
}
```

The following shows an abbreviated configuration file:

```bash
nano ./src/Demo.WebApi/appsettings.json
```



```JSON
{
  "netfusion": {
    "redis": {
      "connections": [
        {
          "name": "testdb",
          "defaultDatabaseId": 1,
          "endPoints": [
            { "host": "localhost", "port": "6389"}
          ]
        }
      ]
    }
  }
}
```

For a complete list of the settings that can be configured, reference the following application setting class definitions:

* [RedisSettings]()
* [DbConnection]()
* [DbEndPoint]()

---

![IMAGE](./img/lightbulb-icon.png)*Each database is identified by a name and used within code to reference a specific database.  Redis uses numbers to identify and partition the server into separate databases.  While this is optional in Redis it is required by the plugin.  The above indicates that the database named 'testdb' will be associated with the database having an identifier of 1.*

---

The database name is used when invoking the *GetDatabase* and *GetSubscriber* methods of the *IRedisService* interfaces from within a component.  Examples are shown in the next section.

## Accessing the IDatabase and ISubscriber Interfaces

Once the *Redis* plug-in is configured, the *IDatabase* and *IPublisher* interfaces provided by *StackExchange* can be referenced.  An application component registered within the *Service Collection* can inject an instance of the *IRedisService* interface.  This interface provides the *GetDatabase* and *GetSubscriber* methods used to obtain references.  Since these are the interfaces provided by the *StackExchange.Redis* library, the following documentation can be used as a reference:

* [Basic Usage](https://stackexchange.github.io/StackExchange.Redis/Basics.html)

The following shows a WebApi controller injecting a *IRedisService* reference used to access references to the *IDatabase* and *ISubscriber* interface implementations:

```C#
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Redis;
using StackExchange.Redis;

namespace Demo.WebApi.Controllers 
{
    [Route("api/[controller]")]
    [ApiController]
    public class RedisExampleController : ControllerBase
    {
        private readonly IRedisService _redis;
        private readonly IDatabase _database;
        private readonly ISubscriber _subscriber;

        public DatabaseExampleController(
            IRedisService redis
        )
        {
            _redis = redis ?? throw new System.ArgumentNullException(nameof(redis));
            _database = redis.GetDatabase("testdb");
            _subscriber = redis.GetSubscriber("testdb");
        }
    }
}
```

## Redis Pub/Sub

The following example shows the extensions for publishing and subscribing to domain-events published to *Redis* channels.

### Publishing Domain-Events

The following code is an example publisher implemented as a *WebApi Service*.  The *WebApi* host application should have an *appsettings.json* file containing the settings shown in the *Configuration* sections above.

---

![IMAGE](./img/lightbulb-icon.png)*The same IMessagingService interface used to publish in-process domain-events is used to publish domain-events to Redis.  This approach removes the specifics of how a domain-event will be delivered from the caller and moves it to the Redis message publisher.* 

---

Publishing a domain-event in-process, to RabbitMQ, or to Redis is exactly the same from the perspective of the calling code.  A domain-event may start out being delivered to subscribers using *RabbitMQ* but can be easily changed or extended to use *Redis* without having to change any of the calling code.  Additionally, the same domain-event can be delivered using multiple implementation technologies.

A publisher specifies that a domain-event should be published to a *Redis* channel by declaring one or more derived *ChannelRegistryBase* classes.  The derived class overrides the *OnRegister* method and calls the *AddChannel* method specifying the channel metadata for a specific domain-event type.  The following is an example:

And the following is the definition of the domain-event:

```bash
touch ./src/Components/Demo.Domain/Events/OrderSubmitted.cs
nano ./src/Components/Demo.Domain/Events/OrderSubmitted.cs
```

```C#
using System;
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class OrderSubmitted : DomainEvent
    {
        public string PartNumber { get; set; }
        public string State { get; set; }
        public int Quantity { get; set; }
        public DateTime? NeededBy { get; set; }
    }
}
```

```bash
touch ./src/Components/Demo.Infra/ChannelRegistry.cs
nano ./src/Components/Demo.Infra/ChannelRegistry.cs
```

```C#
using Demo.Domain.Events;
using NetFusion.Base;
using NetFusion.Redis.Publisher;

namespace Demo.Infra
{
    public class ChannelRegistry : ChannelRegistryBase
    {
        protected override void OnRegister()
        {
            AddChannel<OrderSubmitted>("testdb", "Orders")
                .SetEventData(o => $"{o.PartNumber}.{o.State}")
                .AppliesWhen(o => o.Quantity > 5)
                .UseContentType(ContentTypes.MessagePack);
        }
    }
}
```

The above call to the *AddChannel* method specifies that when a domain-event of type *OrderSubmitted* is published, it should be delivered to the *Redis* channel named Orders.  If the *SetEventData* method is called as in the above example, the returned string based on the domain-event's data will be appended to the channel name.  In the above example, "Orders.2342342.CT" would be the channel name for a domain-event with a part number of "2342342" and state of "CT".  By default, messages published to *Redis* are serialized as JSON but can be overridden by calling the *UseContentType* method as shown above.  Also optional is the call the the *AppliesWhen* method specifying a predicate indicating if the domain-event should be published to the channel.  Domain-events are published using the common *IMessagingService* contract implementation as follows:

```bash
touch ./src/Demo.WebApi/Controllers/RedisExamplePubController.cs
nano ./src/Demo.WebApi/Controllers/RedisExamplePubController.cs
```

```C#
using System.Threading.Tasks;
using Demo.Domain.Events;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/publisherexample")]
    [ApiController]
    public class RedisExamplePubController : ControllerBase
    {
        private static IMessagingService _messaging;

        public RedisExamplePubController(
            IMessagingService messaging)
        {
            _messaging = messaging;
        }

        [HttpPost("order/submitted")]
        public Task SubmitOrder([FromBody] OrderSubmitted order)
        {
            return _messaging.PublishAsync(order);
        }
    }
}
```

### Subscribing to Domain-Events

The following is an example of a subscriber implemented as a *Console* application.  The *appsettings.json* file should contain the settings shown in the above *Configuration* section.  Also, as shown in the configuration section, add the *Netfusion.Redis* plugin to the composite-container by calling the *AddRedis* method.

```bash
dotnet add ./src/Demo.Subscriber/Demo.Subscriber.csproj package NetFusion.Redis
```

A subscriber decorates domain-event handler methods with the *ChannelSubscription* attribute specifying the *Redis* channel associated with the handler.  When a domain-event is published to the channel, it is deserialized into the domain-event type and the handler method invoked.  The following shows an example handler method.

First create a domain-event for the subscriber matching the contract of the publisher:

```bash
touch ./src/Demo.Subscriber/Events/OrderSubmitted.cs
nano ./src/Demo.Subscriber/Events/OrderSubmitted.cs
```

```C#
using System;
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Events
{
    public class OrderSubmitted : DomainEvent
    {
        public string PartNumber { get; set; }
        public string State { get; set; }
        public int Quantity { get; set; }
        public DateTime? NeededBy { get; set; }
    }
}
```

Next, add a handler to subscribe to the event:

```bash
touch ./src/Demo.Subscriber/OrderSubmittedHandler.cs
nano ./src/Demo.Subscriber/OrderSubmittedHandler.cs
```

```C#
using System;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.Redis.Subscriber;
using Demo.Subscriber.Events;

namespace Demo.Subscriber
{
    public class OrderSubmittedHandler : IMessageConsumer
    {
        [ChannelSubscription("testdb", "Orders.*.CT")]
        public void OnSubmission(OrderSubmitted orderEvt)
        {
            Console.WriteLine(orderEvt.ToIndentedJson());
        }
    }
}
```

The above handler will be called for all published order domain-events submitted from "CT" for all part numbers.  As with in-process message handlers, the class must be marked with the *IMessageConsumer* interface.

### Testing Pub/Sub Example Code

The following will publish a domain-event to the *WebApi* controller and show the domain-event being received by the console application and Redis CLI subscribers.  

First start the WebApi service:

```bash
# The following assumes Demo is your working directory:
cd ./src/Demo.WebApi
dotnet run
```

Then run an instance of the subscribing console applications:

```bash
cd ./src/Demo.Subscriber
dotnet run
```

You can also run the redis-cli executable and type "PSUBSCRIBE Orders.*.CT".  Next, after running both the WebApi host and console application send a POST to the controller as shown below:

As shown in the following screen shot, the domain-event is delivered to both the console application and Redis Cli client:

![IMAGE](./img/redis/pubsub.gif)

## Saving Data to Redis

The following shows an example of sending data to *Redis* using the *IDatabase* interface implementation provided by *StackExchange*.  This example will set and pop data from a *Redis* set.

```bash
touch ./src/Demo.WebApi/Controllers/RedisExampleDataController.cs
nano ./src/Demo.WebApi/Controllers/RedisExampleDataController.cs
```

```C#
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Redis;
using StackExchange.Redis;

namespace Demo.WebApi.Controllers 
{
    [Route("api/databaseexample")]
    [ApiController]
    public class RedisExampleDataController : ControllerBase
    {
        private readonly IDatabase _database;

        public RedisExampleDataController(
            IRedisService redis
        )
        {
            _database = redis.GetDatabase("testdb");
        }

        [HttpPost("set/add")]
        public Task SetAddValue([FromBody] SetValue setValue)
        {
            return _database.SetAddAsync("autos", setValue.Value);
        }

        [HttpGet("set/pop")]
        public async Task<string> SetPop()
        {
            var result = await _database.SetPopAsync("autos");
            return result;
        }

        public class SetValue
        {
            public string Value {get; set;}
        }
    }
}
```

### Testing Database Example Code

The example can be tested by first running the WebApi host.  

```bash
# The following assumes Demo is your working directory:
cd ./src/Demo.WebApi
dotnet run
```

As shown in the below example, call the API method to add data to the "autos" Redis data set.  The example shown in the screen shot makes three calls.

![IMAGE](./img/redis/database.add.data.gif)

Next, call the URL three times to pop the added data:

![IMAGE](./img/redis/database.pop.data.gif)