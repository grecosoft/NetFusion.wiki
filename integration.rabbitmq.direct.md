# RabbitMq - Direct Exchanges

A direct message exchange is based on a string value consisting used to determine the associated queues to which the message should be delivered.  Domain-Events are published to direct exchanges and are often used for microservice integration.  

Note that this is very similar to a topic exchange but the string value is not based on a pattern comparison.  If a queue is bound to a direct exchange, using a value exactly matching that associated with the message, the message will be delivered to the queue.

## Overview

Domain events published to direct exchanges are often used for microservice integrations.  The publisher defines the exchange to which a given domain-event will be published.  However, the publisher does not know of all the consumers of the exchange.  The consumers, knowing the exchange name, define queues to which events will be received matching the specified route-keys.  If a consumer is not executing, the message will be queued and delivered the next the is starts.

The message publisher specifies a *RouteKey* containing simple string value based on an agreed convention between the publisher and subscriber.  For example, the following could be a *RouteKey* for a domain-event used to update other microservices that an property sale has been completed in a given state:  CT

The following is an example of a domain-event.  Note that for this example, the domain-event will be directly bound to the posted HTTP state and published.  The route-key will specified within the Web controller.  This is a developer decision, however, most resources suggest making domain-events non-mutable.

```C#
using NetFusion.Messaging.Types;

namespace Demo.App.DomainEvents
{
    public class PropertySold : DomainEvent
    {
        public string Address { get; set; }
        public string City { get; set; }
        public string State { get; set; }
        public string Zip { get; set; }
        public decimal AskingPrice { get; set; }
        public decimal SoldPrice { get; set; }
    }
}
```

Using the sample application as a reference, this class is contained within the *DomainEvents* directory of the *Demo.App* and *Demo.Client* projects.

## Publisher

For the above domain-event, the publisher defines a registry indicating the exchange to which it should be published.  This registry can be found within the *Demo.Infra* project of the sample application.  The file is named *ExchangeRegistry* and contains the following direct exchange declaration:

```C#
using Demo.App.Commands;
using Demo.App.DomainEvents;
using NetFusion.RabbitMQ.Publisher;

namespace Demo.Infra
{
    public class ExchangeRegistry : ExchangeRegistryBase
    {
        protected override void OnRegister()
        {
            DefineDirectExchange<PropertySold>("RealEstate", "testBus");
        }
    }
}
```

This indicates that when the *PropertySold* domain event is published, it should be sent to the "RealEstate"* exchange defined on the broker referenced by the "testBus" broker application configuration.

The following is an example of the domain-event being published from an WebApi controller:

```C#
using System;
using System.Threading.Tasks;
using Demo.App.DomainEvents;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;
using NetFusion.Messaging.Types;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    public class SampleDirectController : Controller
    {
        private readonly IMessagingService _messaging;

        public SampleDirectController(
            IMessagingService messaging)
        {
            _messaging = messaging ?? throw new ArgumentNullException(nameof(messaging));
        }

        [HttpPost("property/sales")]
        public Task RecordPropertySale([FromBody]PropertySold propertyEvent)
        {
            propertyEvent.SetRouteKey(propertyEvent.State);
            return _messaging.PublishAsync(propertyEvent);
        }
    }
}
```

## Subscriber

Subscribing microservices declare message handlers for the domain-events that are of interest.  When defining the message handler, the *DirectQueueAttribute* is used to specify the route-key(s) used with the binding.  The *DirectQueueAttribute* is used to specify the following:

* The name used to identify the broker configuration on which the exchange and queue should be created.
* The name of the queue to be created that will be bound to the message handler.
* The associated exchange name.
* The value of the *RouteKey(s)* used to determine which messages should delivered to the queue when published to the exchange.

The following shows two different event handlers being specified for the same exchanged but for different queues bound by a set of route-key values:

```C#
using System;
using Demo.Client.DomainEvents;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Subscriber;

namespace Demo.Client.Handlers
{
    public class SampleDirectHandler : IMessageConsumer
    {
        [DirectQueue("testBus", "NorthEast", "RealEstate",
            "CT", "NY", "NH", "ME")]
        public void NorthEast(PropertySold propertySold)
        {
            Console.WriteLine(propertySold.ToIndentedJson());
        }

        [DirectQueue("testBus", "SouthEast", "RealEstate",
            "NC", "SC", "FL")]
        public void SouthEast(PropertySold propertySold)
        {
            Console.WriteLine(propertySold.ToIndentedJson());
        }
    }
}
```

## Notes

* If a message is published for which there are no queues with matching the *RouteKey*, the message is discarded.
* The name of the created queue on the exchange is appended with the identity value of plug-in representing the subscribing host application.  This naming convention is by design and allows multiple instances of the consuming application to be executed at once.  When multiple instances of the same application are executing, the messages are delivered round-robin.
* Multiple route-keys can be specified for a single handler/queue binding.
* The route keys can be specified externally within the application configuration.

## Example

Then following shows an example posting a domain event with two application client subscribers executing.  Note how the messages are delivered round-robin between the two instances.

* Start both the Client and Web applications.
* Use an HTTP client to issue a POST.
* View the messages being delivered to each of the clients round-robin.

Following is the example data posted to the controller:

![IMAGE](./img/rabbitmq/direct.exchange.post.png)

The following shows the exchanges and queues created within RabbitMQ for this example.

Following are the details of the created direct exchange:

![IMAGE](./img/rabbitmq/direct.created.exchange.png)

And the following are the list of created queues on the exchange with their associated details:

![IMAGE](./img/rabbitmq/direct.created.queues.png)

![IMAGE](./img/rabbitmq/direct.northeast.queue.png)

![IMAGE](./img/rabbitmq/direct.southeast.queue.png)

The following shows two clients running and messaging being round-robin between them:

![IMAGE](./img/rabbitmq/direct.running.clients.gif)
