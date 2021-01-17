# RabbitMq - Fan-Out Exchanges

Unlike the direct and topic exchanges, a fan-out message exchange does not use the RouteKey to determine which queues a message should be delivered.  Domain-events published to fan-out exchanges are often used for microservice notifications.  

---

![IMAGE](./img/lightbulb-icon.png) *When publishing a message to a fan-out exchange, the round-robin distribution pattern is not used.  Instead, the message is delivered to all queues bound to the exchange.*

---

## Overview

Domain-events associated with a fan-out exchange do not utilize the route-key.  Also, the subscribers are only notified of the domain-events when they are connected to the exchange and bound to a queue.  Since these type of domain-events are used for broadcasting notifications, subscribers are only concerned about the notifications occurring when connected.

![IMAGE](./img/rabbitmq/fanout_exchange.png)

The following is an example of a domain-event used for sending a notification:

```bash
touch ./src/Components/Demo.Domain/Events/TemperatureReading.cs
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
touch ./src/Demo.WebApi/Controllers/SampleFanoutController.cs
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
touch ./src/Demo.Subscriber/Events/TemperatureReader.cs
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
# Enter the following at shell to start the WebApi service:
cd ./src/Demo.WebApi
dotnet run
```

* Start both subscribing clients:

```bash
# Start another shell and enter the following:
cd ./src/Demo.Subscriber
dotnet run
```

```bash
# Start another shell and enter the following:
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
