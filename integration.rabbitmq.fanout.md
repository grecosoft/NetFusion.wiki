# RabbitMq - Fan-Out Exchanges

Unlike the direct an topic exchanges, a fan-out message exchange does not use the RouteKey to determine which queues a message should be delivered.  Domain-events are published to fan-out exchanges and are often used for microservice notifications.  When publishing a message to a fan-out exchange, the round-robin distribution pattern is not used.  Instead, the message is delivered to all queues bound to the exchange.  Domain-events with associated direct and topic exchanges are often used for microservice integration.  In this case, it is mandatory that the domain-event published by one microservice is received and processed by the other microservice.  Also, these type of domain-events are filtered and subscribed to by other microservices needing to integrate with the publishing service.  Such integration domain-events are used to update or synchronize the microservice's state.  

## Overview

Domain-events associated with a fan-out exchange do not utilize the route-key.  Also, the subscribers are only notified of the domain-events when they are connected to the exchange and bound to a queue.  Since these type of domain-events are used for broadcasting notifications, subscribers are only concerned about the notifications occurring when connected.

The following is an example of a domain-event used for sending a notification:

```C#
using NetFusion.Messaging.Types;

namespace Demo.App.DomainEvents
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

Using the sample application as a reference, this class is contained within the *DomainEvents* directory of the *Demo.App* project.

## Publisher

For the above domain-event, the publisher defines a registry indicating the exchange to which it should be published.  This registry can be found within the *Demo.Infra* project of the sample application.  The file is named *ExchangeRegistry* and contains the following topic exchange declaration:

```C#
using Demo.App.DomainEvents;
using NetFusion.RabbitMQ.Publisher;

namespace Demo.Infra
{
    public class ExchangeRegistry : ExchangeRegistryBase
    {
        protected override void OnRegister()
        {
            DefineFanOutExchange<TemperatureReading>("TemperatureReading", "testBus");
        }
    }
}
```

This indicates that when the *TemperatureReading* domain event is published, it should be sent to the "TemperatureReading"* exchange defined on the broker referenced by the "testBus" rabbitmq application configuration.

The following is an example of the domain-event being published from an WebApi controller:

```C#
using System;
using System.Threading.Tasks;
using Demo.App.DomainEvents;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    public class SampleFanOutController : Controller
    {
        private readonly IMessagingService _messaging;

        public SampleFanOutController(IMessagingService messaging)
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

Subscribing microservices declare message handlers for the domain-events that are of interest.  When defining the message handler, the *FanOutQueueAttribute* is used to specify the exchange name.  Since this type of exchange does not specify any criteria, for filtering messages that are to be received, a queue name is not specified to describe the queue.  Instead, the exchange name will be used as the queue name (see note below).  The *FanOutQueueAttribute* is used to specify the following:

* The associated exchange name.
* A queue name will be the same as the exchange name but will have an unique GUID value appended.
* The name used to identify the broker bus within the application configuration.

The following shows a handler subscribing to a fan-out exchange:

```C#
using System;
using Demo.Client.DomainEvents;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Subscriber;

namespace Demo.Client.Handlers
{
    public class SampleFanOutHandler : IMessageConsumer
    {
        [FanOutQueue("TemperatureReading", BusName = "testBus")]
        public void OnPriceDifference(TemperatureReading reading)
        {
            Console.WriteLine(reading.ToIndentedJson());
        }
    }
}
```

## Notes

* The exchange and queues are configured to be auto-deleted and not to be durable.  When a consumer disconnects, all fan-out based queues are deleted.  Likewise, when all publishers disconnect, the exchange will be removed.  
* If a message is published for which there are no connected clients (thus no queues), the message is discarded.
* The name of the created queue on the exchange is the same as the exchange name with an unique GUID value appended.  This naming convention is by design and allows multiple instance of the consuming application to be executed at once.  When multiple instances of the same application are executing, the messages are delivered to all client instances.
* Route-keys are not used for this type of exchange.

## Example

Then following shows an example posting a domain event with two application client subscribers executing.  Note how the messages are delivered to both of the running instances.

* Start both the Client and Web applications.
* Use an HTTP client to issue a POST.
* View the messages being delivered to each of the clients at the same time.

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

![IMAGE](./img/rabbitmq/fan.running.clients.gif)
