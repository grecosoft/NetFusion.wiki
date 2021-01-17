# RabbitMq - Topic Exchanges

A topic message exchange is based on a string value consisting of a pattern used to determine the associated queues to which the message should be delivered.  Domain-events are published to topic exchanges and are often used for microservice integration.  The values within the *RouteKey* are often based on property values of the associated domain-event.

## Overview

The publisher defines the exchange to which a given domain-event will be published.  However, the publisher does not know all the consumers of the exchange.  The consumers, knowing the exchange name, define queues to which events will be received matching the specified route-key patterns.  If a consumer is not executing, the message will be queued and delivered when the subscriber is started.

---

![IMAGE](./img/lightbulb-icon.png)*The message publisher specifies a RouteKey containing a period delimited value based on an agreed pattern between the publisher and subscriber.*  

---

For example, the following could be a *RouteKey* for a domain-event used to update other microservices that an automobile has been sold:  VW.AllTrack.2017

For the above example route-key, the following are valid matching patterns:  

* VW.\*.2017
* VW.AllTrack.\* (for all years of the same make and model)

![IMAGE](./img/rabbitmq/topic_exchange.png)

The following is an example of a domain-event:

```bash
touch ./src/Components/Demo.Domain/Events/AutoSalesCompleted.cs
nano ./src/Components/Demo.Domain/Events/AutoSalesCompleted.cs
```

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class AutoSaleCompleted : DomainEvent
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public int Year { get; set; }
        public string Color { get; set; }
        public bool IsNew { get; set; }
    }
}
```

Using the sample application as a reference, this class is contained within the *Events* directory of the *Demo.Domain* project.

## Publisher

***Before starting, add the application settings and needed project NuGet packages shown within the RabbitMQ Overview section if not already completed.***

For the above domain-event, the publisher defines a registry indicating the exchange to which it should be published.  This registry can be found within the *Demo.Infra* project of the sample application.  The file is named *ExchangeRegistry* and contains the following topic exchange declaration.  Add the call to the *DefineTopicExchange* method:

```bash
nano ./src/Components/Demo.Infra/ExchangeRegistry.cs
```

```C#
using Demo.App.DomainEvents;
using NetFusion.RabbitMQ.Publisher;

namespace Demo.Infra
{
    public class ExchangeRegistry : ExchangeRegistryBase
    {
        protected override void OnRegister()
        {
            DefineTopicExchange<AutoSaleCompleted>("CompletedAutoSales", "testBus");
        }
    }
}
```

This indicates that when the *AutoSaleCompleted* domain event is published, it should be sent to the "CompletedAutoSales" exchange defined on the broker referenced by the "testBus" application configuration setting.

The following is an example of the domain-event being published from an WebApi controller:

```bash
touch ./src/Demo.WebApi/Controllers/SampleTopicController.cs
nano ./src/Demo.WebApi/Controllers/SampleTopicController.cs
```

```bash
using System;
using System.Threading.Tasks;
using Demo.Domain.Events;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;
using NetFusion.Messaging.Types.Attributes;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class SampleTopicController : ControllerBase
    {
        private readonly IMessagingService _messaging;

        public SampleTopicController(
            IMessagingService messaging)
        {
            _messaging = messaging ?? throw new ArgumentNullException(nameof(messaging));
        }

        [HttpPost("auto/sales")]
        public Task RecordAutoSale([FromBody]AutoSaleCompleted salesCompleted)
        {
            salesCompleted.SetRouteKey(
                salesCompleted.Make,
                salesCompleted.Model,
                salesCompleted.Year);

            return _messaging.PublishAsync(salesCompleted);
        }
    }
}
```

## Subscriber

Subscribing Microservices declare message handlers for domain-events that are of interest.  When defining the message handler, the *TopicQueueAttribute* is used to specify the pattern for the binding.  The *TopicQueueAttribute* is used to specify the following:

* The name used to identify the broker configuration on which the exchange and queue should be created.
* The name of the queue to be created that will be bound to the message handler.
* The associated exchange name.
* The pattern, based on the *RouteKey* value, used to determine which messages should be placed within the queue when delivered to the exchange.

Define the event that will be used by the subscriber's event handlers:

```
touch ./src/Demo.Subscriber/Events/AutoSalesCompleted.cs
nano ./src/Demo.Subscriber/Events/AutoSalesCompleted.cs
```

```C#
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Events
{
    public class AutoSaleCompleted : DomainEvent
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public int Year { get; set; }
        public string Color { get; set; }
        public bool IsNew { get; set; }
    }
}
```

The following shows two different event handlers being specified for the same queue but for different patterns:

```bash 
touch ./src/Demo.Subscriber/SampleTopicHandler.cs
nano ./src/Demo.Subscriber/SampleTopicHandler.cs
```

```C#
using System;
using Demo.Subscriber.Events;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Subscriber;

namespace Demo.Subscriber
{
    public class SampleTopicHandler : IMessageConsumer
    {
        [TopicQueue("testBus", "GermanAutosSales", "CompletedAutoSales",
            "VW.*.2017", "BMW.*.2018")]
        public void GermanAutoSales(AutoSaleCompleted completedSale)
        {
            Console.WriteLine(completedSale.ToIndentedJson());
        }

        [TopicQueue("testBus", "AmericanAutosSales", "CompletedAutoSales",
            "Chevy.*.2017", "Buick.*.2019")]
        public void AmericanAutoSales(AutoSaleCompleted completedSale)
        {
            Console.WriteLine(completedSale.ToIndentedJson());
        }
    }
}
```

## Notes

* If a message is published and there are no queues with patterns matching the *RouteKey*, the message is discarded.
* The name of the created queue on the exchange is appended with the identity value of the plug-in representing the subscribing host application.  This naming convention is by design and allows multiple instances of the consuming Microservice to be executed at once.  When multiple instances of the same Microservice are executing, the messages are delivered round-robin.
* Multiple patterns can be specified for a single handler/queue binding.
* The route key patterns can be specified externally within the application configuration.

## Example

Then following shows an example posting a domain event with two client subscribers executing.  Note how the messages are delivered round-robin between the two instances.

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
* View the messages being delivered to each of the clients round-robin.

Following is the example data posted to the controller:

![IMAGE](./img/rabbitmq/topic.exchange.post.png)

The following shows the exchanges and queues created within RabbitMQ for this example.

Following are the details of the created topic exchange:

![IMAGE](./img/rabbitmq/topic.created.exchange.png)

And the following are the list of created queues on the exchange with their associated details:

![IMAGE](./img/rabbitmq/topic.created.queues.png)

The following is the queue defined for German brands:

![IMAGE](./img/rabbitmq/topic.german.queue.png)

And the following is the queue defined for American brands:

![IMAGE](./img/rabbitmq/topic.american.queue.png)

The following shows two clients running and messaging being round-robin between them:

![IMAGE](./img/rabbitmq/topic.running.clients.gif)
