# Direct Exchanges

A direct message exchange is based on a string value comparison used to determine the associated queues to which the message should be delivered.  Domain-Events are published to direct exchanges and are often used for microservice integration.  

Note that this is very similar to a topic exchange but the string value is not based on a pattern comparison.   A domain-event will be delivered to a queue if a binding route-key exactly matches the route-key associated with the published message.

## Overview

Domain events published to direct exchanges are often used for microservice integrations.  The publisher defines the exchange to which a given domain-event will be published.  However, the publisher does not know of all the consumers of the exchange.  The consumers, knowing the exchange name, defines queues to which events will be received matching specified route-keys.  If a consumer is not executing, the message will be queued and delivered the next the subscriber is started.

---

![IMAGE](./img/lightbulb-icon.png)*The message publisher specifies a RouteKey containing a simple string value based on an agreed convention between the publisher and subscriber.*  

---

For example, the following could be a *RouteKey* for a domain-event used to update other Microservices that an auto sale has been completed for a given make:  WV

![IMAGE](./img/rabbitmq/direct_exchange.png)



---

![IMAGE](./img/lightbulb-icon.png)*While the publisher and subscriber are usually two different microservices, these examples will only use a single microservice solution acting as both the publisher and consumer .  This allows the examples to focus on a single solution and only one process must be executed.  However, in a production environment, the publisher and consumer would be separate microservices.  The example code is separated into Publishing and Subscribing sections indicating which microservice the code would be placed.*  

---

### Define Domain-Event

Add the following domain-event class to the Examples.RabbitMQ.Domain/Events directory:

``` C#
using NetFusion.Messaging.Types;

namespace Examples.RabbitMQ.Domain.Events;

public class PropertySold : DomainEvent
{
    public string Address { get; }
    public string City { get; }
    public string State { get; }
    public string Zip { get; }
    public decimal AskingPrice { get; init; }
    public decimal SoldPrice { get; init; }

    public PropertySold(string address, string city, string state, string zip)
    {
        Address = address;
        City = city;
        State = state;
        Zip = zip;
    }
}
```

### Define Exchange (Publishing Microservice)

Add the following code to the *RabbitMqBusRouter* *OnDefineEntities* method to specify when a *PropertySold* domain-event is published that it should be delivered to the *RealEstate* direct exchange:

``` C#
DefineExchange<PropertySold>(exchange =>
{
    exchange.ExchangeType = ExchangeType.Direct;
    exchange.ExchangeName = "RealEstate";
    exchange.RouteKey(e => e.State);
    exchange.WhenDomainEvent(e => e.Zip != "15068");
});
```

The above routing completes the following:

- Creates a direct exchange named RealEstate
- Specifies that the value of the state property should be used as the route key
- Specifies a predicate so any published domain-event with a zip code of 15068 will not be delivered to the exchange.

### Define Subscription (Subscribing Microservice)

The subscribing microservice defines a route, specifying the method to be called, when a domain-event is published to the exchange having a matching routing key(s).  Define the following handler:

``` C#
using System;
using System.Threading;
using System.Threading.Tasks;
using Examples.RabbitMQ.Domain.Events;
using NetFusion.Common.Extensions;

namespace Examples.RabbitMQ.App.Handlers;

public class RealEstateHandler
{
    public async Task OnNorthEastProperty(PropertySold domainEvent, CancellationToken token)
    {
        Console.WriteLine(nameof(OnNorthEastProperty));
        
        await Task.Delay(TimeSpan.FromMilliseconds(1), token);
        Console.WriteLine(domainEvent.ToIndentedJson());
        
        token.ThrowIfCancellationRequested();
    }
    
    public void OnSouthEastProperty(PropertySold domainEvent, CancellationToken token)
    {
        Console.WriteLine(nameof(OnSouthEastProperty));
        Console.WriteLine(domainEvent.ToIndentedJson());
    }
}
```

Define the following routes to dispatch the received domain-events to the above handler methods when received a specific queue:

``` C#
protected override void OnDefineEntities()
{
    SubscribeToExchange<PropertySold>("RealEstate", 
        new []{ "CT", "NY", "NH", "ME" }, 
        route => route.ToConsumer<RealEstateHandler>(
            c => c.OnNorthEastProperty,
            queue =>
            {
                queue.QueueName = "NorthEastProperties";
            }));

    SubscribeToExchange<PropertySold>("RealEstate", 
        new []{ "NC", "SC", "FL" }, 
        route => route.ToConsumer<RealEstateHandler>(
            c => c.OnSouthEastProperty,
            queue =>
            {
                queue.QueueName = "SouthEastProperties";
            }));
}
```

### Define Api Model

Add a corresponding model to the following directory:  Examples.RabbitMQ.WebApi/Models

``` C#
using System.ComponentModel.DataAnnotations;

namespace Examples.RabbitMQ.WebApi.Models;

public class PropertySoldModel
{
    [Required] public string Address { get; set; } = string.Empty;
    [Required] public string City { get; set; } = string.Empty;
    [Required] public string State { get; set; } = string.Empty;
    [Required] public string Zip { get; set; } = string.Empty;
    
    public decimal AskingPrice { get; init; }
    public decimal SoldPrice { get; init; }
}
```

### Define Api Controller

``` C#
using Examples.RabbitMQ.Domain.Events;
using Examples.RabbitMQ.WebApi.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Examples.RabbitMq.WebApi.Controllers;

[ApiController, Route("api/[controller]")]
public class ExampleController : ControllerBase
{
    private readonly IMessagingService _messaging;

    public ExampleController(IMessagingService messaging)
    {
        _messaging = messaging;
    }

    [HttpPost("properties/sold")]
    public async Task<IActionResult> PropertySold(PropertySoldModel model)
    {
        if (!ModelState.IsValid)
        {
            return BadRequest(ModelState);
        }

        var domainEvent = new PropertySold(model.Address, model.City, model.State, model.Zip)
        {
            AskingPrice = model.AskingPrice,
            SoldPrice = model.SoldPrice
        };

        await _messaging.PublishAsync(domainEvent);
        return Ok();
    }
}
```

## Execute Example

Complete the following to run the example microservice and send a HTTP Post method to the example controller:

### Execute Microservice

``` bash
cd ./Example.RabbitMQ/src/Examples.RabbitMQ.WebApi/
dotnet run
```

### Send Requests

Post the following requests to:  http://localhost:5000/api/example/properties/sold

``` JSON
{
    "address": "444 Main Street",
    "city": "Cheshire",
    "state": "CT",
    "zip": "06410",
    "askingPrice": 560000,
    "soldPrice": 555000
}
```

![IMAGE](./img/rabbitmq/direct.exchange.post.ct.png)

![IMAGE](./img/rabbitmq/direct.exchange.northeast.png)
``` json
{
    "address": "143 West Franklyn Street",
    "city": "Chapel Hill",
    "state": "NC",
    "zip": "27516",
    "askingPrice": 460000,
    "soldPrice": 455000
}
```

![IMAGE](./img/rabbitmq/direct.exchange.post.nc.png)

![MAGE](./img/rabbitmq/direct.exchange.southeast.png)

- When a domain-event is published for the state of *CT*, the log shows the message was delivered to the *NorthEastProperties* queue. 
- Likewise, when a domain-event is published for the state of *NC*, the log shows the message was delivered to the *SouthEastProperties* queue.

### RabbitMQ Configurations

Since the *IsAutoCreateEnabled* configuration property was set within the *Program.cs* file when bootstrapping the microservice, the specified exchange and queues are automatically created:

![IMAGE](./img/rabbitmq/direct.created.exchange.png)

![IMAGE](./img/rabbitmq/direct.created.queue.northeast.png)

![IMAGE](./img/rabbitmq/direct.created.queue.southeast.png)

## Notes

* If a message is published for which there are no queues matching the *RouteKey*, the message is discarded.
* The name of the created queue on the exchange is appended with the identity value of the plug-in representing the subscribing host application.  This naming convention is by design and allows multiple instances of the consuming Microservice to be executed at once.  When multiple instances of the same microservice are executing, the messages are delivered round-robin.
* Multiple route-keys can be specified for a single handler/queue binding.
* The route keys can be specified externally within the application configuration.



