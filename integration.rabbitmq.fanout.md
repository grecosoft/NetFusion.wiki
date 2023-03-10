# Fan-Out Exchanges

Unlike the direct and topic exchanges, a fan-out message exchange does not use the RouteKey to determine which queues a message should be delivered.  Instead, the queue dispatches the message to all bound queues.  

## Overview

Domain-events associated with a fan-out exchange do not utilize the route-key. 

![IMAGE](./img/rabbitmq/fanout_exchange.png)

---

![IMAGE](./img/lightbulb-icon.png)*While the publisher and subscriber are usually two different microservices, these examples will only use a single microservice solution acting as both the publisher and consumer .  This allows the examples to focus on a single solution and only one process must be executed.  However, in a production environment, the publisher and consumer would be separate microservices.  The example code is separated into Publishing and Subscribing sections indicating which microservice the code would be placed.*  

---

### Define Domain-Event

Add the following domain-event class to the Examples.RabbitMQ.Domain/Events directory:

``` C#
using NetFusion.Messaging.Types;

namespace Examples.RabbitMQ.Domain.Events;

public class ConfigurationUpdated : DomainEvent
{
    public string MinLogLevel { get; }
    public bool ClearStatistics { get; }
    public int RestoreAfterSeconds { get; }

    public ConfigurationUpdated(string minLogLevel, bool clearStatistics, int restoreAfterSeconds)
    {
        MinLogLevel = minLogLevel;
        ClearStatistics = clearStatistics;
        RestoreAfterSeconds = restoreAfterSeconds;
    }
}
```

### Define Exchange (Publishing Microservice)

Add the following code to the *RabbitMqBusRouter* *OnDefineEntities* method to specify when a *ConfigurationUpdated* domain-event is published that it should be delivered to the *ConfigurationUpdates* direct exchange:

``` C#
DefineExchange<ConfigurationUpdated>(exchange =>
      {
          exchange.ExchangeType = ExchangeType.Fanout;
          exchange.ExchangeName = "ConfigurationUpdates";
          exchange.IsDurable = false;
      });
```

The above routing completes the following:

- todo

### Define Subscription (Subscribing Microservice)

The subscribing microservice defines a route, specifying the method to be called, when a domain-event is published to the exchange.  Define the following handler:

``` C#
using System;
using Examples.RabbitMQ.Domain.Events;
using NetFusion.Common.Extensions;

namespace Examples.RabbitMQ.App.Handlers;

public class ConfigurationHandler
{
    public void OnConfigurationUpdate(ConfigurationUpdated domainEvent)
    {
        Console.WriteLine(nameof(OnConfigurationUpdate));
        Console.WriteLine(domainEvent.ToIndentedJson());
    }
}
```

Define the following routes to dispatch the received domain-events to the above handler method when received a specific queue:

``` C#
SubscribeToFanOutExchange<ConfigurationUpdated> ("ConfigurationUpdates", 
    route => route.ToConsumer<ConfigurationHandler>(
        c => c.OnConfigurationUpdate, queue =>
        {
            queue.QueueName = "UpdateServiceConfiguration";
            queue.IsAutoDelete = true;
        }), isPerServiceInstance: false);
```

### Define Api Model

Add a corresponding model to the following directory:  Examples.RabbitMQ.WebApi/Models

``` C#
using System.ComponentModel.DataAnnotations;

namespace Examples.RabbitMQ.WebApi.Models;

public class ConfigurationModel
{
    [Required] public string MinLogLevel { get; set; } = string.Empty;
    public bool ClearStatistics { get; set; }
    public int RestoreAfterSeconds { get; set; }
}
```

### Define Api Controller

``` C#
[HttpPost("services/configuration")]
public async Task<IActionResult> UpdateConfiguration(ConfigurationModel model)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }

    var domainEvent = new ConfigurationUpdated(model.MinLogLevel, model.ClearStatistics, model.RestoreAfterSeconds);
    await _messaging.PublishAsync(domainEvent);
    return Ok();
}
```

## Execute Example

Complete the following to run the example microservice and send a HTTP Post method to the example controller:

### Execute Microservice

``` bash

```

### Send Requests

Post the following requests to:  http://localhost:5000/api/example/properties/sold

``` json
{
    "minLogLevel": "Debug",
    "clearStatistics": true,
    "restoreAfterSeconds": 60
}
```























The following is an example of a domain-event used for sending a notification:

```bash
nano ./src/Components/Demo.Domain/Events/TemperatureReading.cs
```

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class TemperatureReading : DomainEvent
    {
        public string Zip { get; set; }
        public decimal Reading { get; set; }
        public Coordinates Coordinates { get; set; }
    }

    public class Coordinates
    {
        public decimal North { get; set; }
        public decimal West { get; set; }
    }
}
```

Using the sample application as a reference, this class is contained within the *Events* directory of the *Demo.Domain* project.

## Publisher

***Before starting, add the application settings and needed project NuGet packages shown within the RabbitMQ Overview section if not already completed.***

For the above domain-event, the publisher defines a registry indicating the exchange to which it should be published.  This registry can be found within the *Demo.Infra* project of the sample application.  The file is named *ExchangeRegistry* and contains the following topic exchange declaration.  Add the call to the *DefineFanoutExchange* method as follows:

```bash
nano ./src/Components/Demo.Infra/ExchangeRegistry.cs
```

```C#
using Demo.Domain.Events;
using NetFusion.RabbitMQ.Publisher;

namespace Demo.Infra
{
    public class ExchangeRegistry : ExchangeRegistryBase
    {
        protected override void OnRegister()
        {
            DefineFanoutExchange<TemperatureReading>("TemperatureReading", "testBus");
        }
    }
}
```

This indicates that when the *TemperatureReading* domain event is published, it should be sent to the "TemperatureReading" exchange defined on the broker referenced by the "testBus" application configuration setting.

The following is an example of the domain-event being published from an WebApi controller:

```bash
nano ./src/Demo.WebApi/Controllers/SampleFanoutController.cs
```

```C#
using System;
using System.Threading.Tasks;
using Demo.Domain.Events;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class SampleFanoutController : ControllerBase
    {
        private readonly IMessagingService _messaging;

        public SampleFanoutController(
            IMessagingService messaging)
        {
            _messaging = messaging ?? throw new ArgumentNullException(nameof(messaging));
        }

        [HttpPost("temp/reading")]
        public Task TempReading([FromBody]TemperatureReading reading)
        {
            return _messaging.PublishAsync(reading);
        }
    }
}
```

## Subscriber

Subscribing Microservices declare message handlers for the domain-events that are of interest.  When defining the message handler, the *FanOutQueueAttribute* is used to specify the exchange name.  Since this type of exchange does not specify any criteria for filtering messages that are to be received, a queue name is not specified to describe the queue.  Instead, the exchange name will be used as the queue name (see note below).  The *FanOutQueueAttribute* is used to specify the following:

* The name used to identify the broker configuration on which the exchange and queue should be created.
* The associated exchange name.
* A queue name will be the same as the exchange name but will have an unique GUID value appended.

The following is the definition for the domain-event used by the subscriber:

```bash
nano ./src/Demo.Subscriber/Events/TemperatureReader.cs
```

```C#
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Events
{
    public class TemperatureReading : DomainEvent
    {
        public string Zip { get; set; }
        public decimal Reading { get; set; }
        public Coordinates Coordinates { get; set; }
    }

    public class Coordinates
    {
        public decimal North { get; set; }
        public decimal West { get; set; }
    }
}
```

The following shows a handler subscribing to a fan-out exchange:

```bash
touch ./src/Demo.Subscriber/SampleFanoutHandler.cs
nano ./src/Demo.Subscriber/SampleFanoutHandler.cs
```

```C#
using System;
using Demo.Subscriber.Events;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Subscriber;

namespace Demo.Subscriber
{
    public class SampleFanoutHandler : IMessageConsumer
    {
        [FanoutQueue("testBus", "TemperatureReading")]
        public void OnPriceDifference(TemperatureReading reading)
        {
            Console.WriteLine(reading.ToIndentedJson());
        }
    }
}
```

## Notes

* The exchange and queues are configured to be auto-deleted and not durable.  When a consumer disconnects, all fan-out based queues are deleted.  Likewise, when all publishers disconnect, the exchange will be removed.  
* If a message is published for which there are no connected clients (thus no queues), the message is discarded.
* The name of the created queue on the exchange is the same as the exchange name with an unique GUID value appended.  This naming convention is by design and allows multiple instance of the consuming application to be executed at once.  When multiple instances of the same application are executing, the messages are delivered to ***all*** client instances.
* Route-keys are not used for this type of exchange.

## Example

Then following shows an example posting a domain event with two application client subscribers executing.  Note how the messages are delivered to both of the running instances.

* Start the WebApi service:

```bash
cd ./src/Demo.WebApi
dotnet run
```

* Start both subscribing clients:

```bash
cd ./src/Demo.Subscriber
dotnet run
```

```bash
cd ./src/Demo/Demo.Subscriber
dotnet run
```

* Use an HTTP client to issue a POST.
* View the messages being delivered to all the clients.

Following is the example data posted to the controller:

![IMAGE](./img/rabbitmq/fanout.exchange.post.png)

The following shows the exchanges and queues created within RabbitMQ for this example.

Following are the details of the created fan-out exchange:

![IMAGE](./img/rabbitmq/fanout.created.exchange.png)

And the following are the list of created queues on the exchange with their associated details:

![IMAGE](./img/rabbitmq/fanout.created.queues.png)

The following are the details for one of the created fan-out queues:

![IMAGE](./img/rabbitmq/fanout.queue.png)

The following shows two clients running and messaging being received:

![IMAGE](./img/rabbitmq/fanout.running.clients.gif)
