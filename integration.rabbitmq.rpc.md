# ![IMAGE](./img/netfusion-nuget.png) RabbitMQ: RPC

Unlike the previous discussed exchanges and queues, that are completely asynchronous, the RPC message style requires the publisher sending the command to wait until the RPC command response is returned.  However, the publisher can preform other non-dependent tasks while waiting for the response.

## Overview

This message pattern is more complex since it utilizes two queues.  One queue defined by the subscriber is used to receive command message requests.  The other queue is dynamically created by the publisher and is used to receive replies to sent commands.  5 seconds is the default time out that the client will wait for a reply to the command.  A different timeout value can be specified within the application's configuration settings or when defining the route.

The service processing the command defines the name of queue on which they will receive commands.  The publisher then sends a command to the queue by setting the route-key of the command to the name of the queue.  This is also how a command is sent to a work-queue but for a RPC command, the publisher also specifies a *message-namespace*.  

---

![IMAGE](./img/lightbulb-icon.png) *An message-namespace is a string used to uniquely identify the action associated with the command within the queue.   When defining a RPC command message handler, the subscriber can use the same queue name for multiple command types having different namespaces.*

---

This allows the subscriber to group related commands into the same queue.  When the request arrives in the queue, the *message-namespace* is used to determine which handler should be used to process the command.  This allows for an efficient use of queues since a group of related commands, identified by namespace, can be processed on a single queue.

---

![IMAGE](./img/lightbulb-icon.png)*The publisher configures the queue and message-namespace for each command to be used when sending a command to the subscribing microservice.  When a command is published, the message is sent to the specified queue and tagged with the namespace.*

---

Also, the message id is set if not already present on the command.  For each RPC command queue, a pending-request task is created that listens for replays to commands.  When the reply is received, the message id of the response message is used to find the corresponding pending-request task associated with the original command.  Based on the state of the response message, the task is either completed or placed in an error state.  If the response message is marked as being an error, the task is configured to throw an exception using the error information contained within the response message.

![IMAGE](./img/rabbitmq/rpc_exchange.png)

### Define RPC Commands

The following two commands will be published to the same RPC queue and differentiated based on their assigned message-namespace.  The commands calculate auto and property taxes and both return the same response.  Define the following response class and the two commands within the following directory:  Examples.RabbitMQ.Domain/Commands

```C#
using System;

namespace Examples.RabbitMQ.Domain.Commands;

public class TaxCalc
{
    public decimal Amount { get; }
    public DateTime DateCalculated { get; }

    public TaxCalc(decimal amount, DateTime dateCalculated)
    {
        Amount = amount;
        DateCalculated = dateCalculated;
    }
}
```

```C#
using NetFusion.Messaging.Types;

namespace Examples.RabbitMQ.Domain.Commands;

[MessageNamespace("Accounting.AutoTax")]
public class CalculateAutoTax : Command<TaxCalc>
{
    public string Vin { get; } 
    public string ZipCode { get; }

    public CalculateAutoTax(string vin, string zipCode)
    {
        Vin = vin;
        ZipCode = zipCode;
    }
}
```

```C#
using NetFusion.Messaging.Types;

namespace Examples.RabbitMQ.Domain.Commands;

[MessageNamespace("Accounting.PropertyTax")]
public class CalculatePropertyTax : Command<TaxCalc>
{
    public string Address { get; }
    public string City { get; }
    public string State { get; }
    public string Zip { get; }

    public CalculatePropertyTax(string address, string city, string state, string zip)
    {
        Address = address;
        City = city;
        State = state;
        Zip = zip;
    }
}
```

### Subscribing Microservice

The subscribing microservice defines the queue on which it will receive incoming RPC requests. 

Add the following handler to the Examples.RabbitMQ/App/Handlers directory:

``` C#
using System;
using System.Threading;
using System.Threading.Tasks;
using Examples.RabbitMQ.Domain.Commands;

namespace Examples.RabbitMQ.App.Handlers;

public class TaxCalculationHandler
{
    public async Task<TaxCalc> CalculatePropertyTax(CalculatePropertyTax command, CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();

        Console.WriteLine(command.State);

        if (command.State == "CT")
        {
            await Task.Delay(TimeSpan.FromSeconds(8), cancellationToken);
        }
        
        return command.State == "CT" ? new TaxCalc(20_500, DateTime.UtcNow)
            : new TaxCalc(3_000, DateTime.UtcNow);
    }
    
    public TaxCalc CalculateAutoTax(CalculateAutoTax command)
    {
        Console.WriteLine(command.ZipCode);

        return command.ZipCode == "06410" ? new TaxCalc(1_000, DateTime.UtcNow)
            : new TaxCalc(200, DateTime.UtcNow);
    }
}
```

 Add the following to the Examples.RabbitMQ.Infra/Routers/RabbitMqBusRouter.cs

``` C#
DefineRpcQueue("TaxCalculations", meta => { meta.PrefetchCount = 5; });
```

Next, add the following routes to dispatch the two commands based on their message-namespaces to their corresponding handler methods:

``` C#
DefineRpcQueueRoute<CalculateAutoTax, TaxCalc>("TaxCalculations", route =>
{
    route.ToConsumer<TaxCalculationHandler>(c => c.CalculateAutoTax);
});

DefineRpcQueueRoute<CalculatePropertyTax, TaxCalc>("TaxCalculations", route =>
{
    route.ToConsumer<TaxCalculationHandler>(c => c.CalculatePropertyTax);
});
```

The above completes the following:

- Each RPC command has their associated message-namespace specific by using the *MessageNamespace* attribute.
- The handler is the same as all other handers but the command type and its associated message-namespace is used to determine the called handler method.
- A queue named TaxCalculations is defined on which the commands will be received with a pre-fetch count of 5.
- The *DefineRpcQueueRoute* method is called to specify the handler methods to be invoked when each type of command is received.
- **NOTE**:  The message-namespace has to be specified using the MessageNamespace or can be specified when calling the *DefineRpcQueueRoute* method as a parameter.  If specified in both places, the parameter specified value will be used.

### Publishing Microservice

The publishing microservice specifies the RPC queue to which each command should be sent and its associated message-namespace.  As with the subscriber, the message-namespace can be specified using the MessageNamespace attribute or directly when calling the *RouteToRpcQueue* method below.  Add the following two routes:

``` C#
RouteToRpcQueue<CalculateAutoTax>("TaxCalculations");
RouteToRpcQueue<CalculatePropertyTax>("TaxCalculations");
```

NOTE:  The publishing microservice does not specify a message handler class since the response is returned directly from the *Send* method of *IMessagingService* when sending the command:

``` bash
var command = new CalculatePropertyTax(model.Address, model.City, model.State, model.Zip);
var result = await _messaging.SendAsync(command);
```

### Define Api Model

Add a corresponding model to the following directory:  Examples.RabbitMQ.WebApi/Models

``` C#
using System.ComponentModel.DataAnnotations;

namespace Examples.RabbitMQ.WebApi.Models;

public class AutoTax
{
    [Required]
    public string Vin { get; set; }  = string.Empty;
    
    [Required]
    public string ZipCode { get; set; }  = string.Empty;
}
```

``` C#
using System.ComponentModel.DataAnnotations;

namespace Examples.RabbitMQ.WebApi.Models;

public class PropertyTax
{
    [Required]
    public string Address { get; set; } = string.Empty;
    
    [Required]
    public string City { get; set; } = string.Empty;
    
    [Required]
    public string State { get; set; } = string.Empty;
    
    [Required]
    public string Zip { get; set; } = string.Empty;
}
```

### Define Api Controller

``` C#
[HttpPost("calculations/auto/tax")]
public async Task<IActionResult> CalculateAutoTax([FromBody] AutoTax model)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }

    var command = new CalculateAutoTax(model.Vin, model.ZipCode);
    var result = await _messaging.SendAsync(command);
    return Ok(result);
}

[HttpPost("calculations/property/tax")]
public async Task<IActionResult> CalculatePropertyTax([FromBody] PropertyTax model)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }

    var command = new CalculatePropertyTax(model.Address, model.City, model.State, model.Zip);
    var result = await _messaging.SendAsync(command);
    return Ok(result);
}
```

## Execute Example

Complete the following to run the example microservice and send a HTTP Post request to the example controller:

### Execute Microservice

``` bash
cd ./Example.RabbitMQ/src/Examples.RabbitMQ.WebApi/
dotnet run
```

### Send Requests

Post the following requests to:  http://localhost:5000/api/example/calculations/auto/tax

``` JSON
{
    "vin": "VW32423DFDFG23423",
    "zipCode": "06410"
}
```

![IMAGE](./img/rabbitmq/rpc.exchange.post1.png)

Post the following requests to:  http://localhost:5000/api/example/calculations/property/tax

``` json
{
    "address": "334 5th Avenue",
    "city": "New Kensington",
    "state": "PA",
    "zip": "15068"
}
```

![IMAGE](./img/rabbitmq/rpc.exchange.post2.png)

## RabbitMQ Configuration

The following shows the queue created by the subscribing microservice on which the RPC command are received (green arrow).  Also, the reply queue on which the publishing microservice receives its replies is shown by the blue arrow.

![IMAGE](./img/rabbitmq/rpc.created.queues.png)



















## Publisher

***Before starting, add the application settings and needed project NuGet packages shown within the RabbitMQ Overview section if not already completed.***

For the above commands, the publisher defines the queue to which they should be delivered and their associated *action-namespace*.  For this example, both commands will be delivered to the same queue.  Add the following two entries to the *ExchangeRegistry* class within the *Domain.Infra* project.

```bash
nano ./src/Components/Demo.Infra/ExchangeRegistry.cs
```

```C#
using Demo.Domain.Commands;
using NetFusion.RabbitMQ.Publisher;

namespace Demo.Infra
{
    public class ExchangeRegistry : ExchangeRegistryBase
    {
        protected override void OnRegister()
        {
            DefineRpcQueue<CalculatePropertyTax>("TaxCalculations", "Business.Calcs.Taxes.Property", "testBus");
            DefineRpcQueue<CalculateAutoTax>("TaxCalculations", "Business.Calcs.Taxes.Auto", "testBus");
        }
    }
}
```

The following is an example of the commands being published from an WebApi controller:

```bash
nano ./src/Demo.WebApi/Controllers/SampleRpcController.cs
```

```C#
using System;
using System.Threading.Tasks;
using Demo.Domain.Commands;
using Demo.Domain.Entities;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class SampleRpcController : ControllerBase
    {
        private readonly IMessagingService _messaging;

        public SampleRpcController(
            IMessagingService messaging)
        {
            _messaging = messaging ?? throw new ArgumentNullException(nameof(messaging));
        }

        [HttpPost("taxes/property")]
        public async Task<TaxCalc> CalculatePropertyTax([FromBody]CalculatePropertyTax command)
        {
            return await _messaging.SendAsync(command);
        }

        [HttpPost("taxes/auto")]
        public async Task<TaxCalc> CalculateAutoTax([FromBody]CalculateAutoTax command)
        {
            return await _messaging.SendAsync(command);
        }
    }
}
```

## Subscriber

Subscribing Microservices declare message handlers for the commands they understand how to process.  When defining the message handler, the *RpcQueue* attribute is used to specify the queue name and associated command namespace.  Since this type of handler is bound to a queue on the default exchanged, an exchange name is not specified.  The *RpcQueueAttribute* is used to specify the following:

* The name used to identify the broker configuration on which the queue should be created.
* The queue name to which publishers can send commands.
* The action-namespace to which publishers can send a command.
* Any command messages with a route-key value matching the queue name will be dispatched to the message handler with the matching namespace.
* Since a queue and action-namespaces are a means of allowing a microservice to define commands it knows how to process, the queue name and namespaces need to be communicated to publishers that will be sending commands.
* No identifier is appended to the queue name.

To keep the subscriber decoupled from the publisher, define the following commands and domain entity:

```bash
nano ./src/Demo.Subscriber/Commands/CalculateAutoTax.cs
```

```C#
using Demo.Subscriber.Entities;
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Commands
{
    public class CalculateAutoTax : Command<TaxCalc>
    {
        public string Vin { get; set; }
        public string ZipCode { get; set; }
    }
}
```

```bash
nano ./src/Demo.Subscriber/Commands/CalculatePropertyTax.cs
```

```C#
using Demo.Subscriber.Entities;
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Commands
{
    public class CalculatePropertyTax : Command<TaxCalc>
    {
        public string Address { get; set; }
        public string City { get; set; }
        public string State { get; set; }
        public string Zip { get; set; }
    }
}
```

```bash
mkdir ./src/Demo.Subscriber/Entities
nano ./src/Demo.Subscriber/Entities/TaxCalc.cs
```

```C#
using System;

namespace Demo.Subscriber.Entities
{
    public class TaxCalc
    {
        public decimal Amount { get; set; }
        public DateTime DateCalculated { get; set; }
    }
}
```

The following shows a handler subscribing to a RPC queue:

```bash
nano ./src/Demo.Subscriber/SampleRpcHandler.cs
```

```C#
using System;
using Demo.Subscriber.Commands;
using Demo.Subscriber.Entities;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Subscriber;

namespace Demo.Subscriber
{
    public class SampleRpcHandler : IMessageConsumer
    {
        [RpcQueue("testBus", "TaxCalculations", "Business.Calcs.Taxes.Property")]
        public TaxCalc CalculatePropertyTax(CalculatePropertyTax command)
        {
            Console.WriteLine(command.State);

            return command.State == "CT" ? new TaxCalc { Amount = 20_500 }
                : new TaxCalc { Amount = 3_000 };
        }

        [RpcQueue("testBus", "TaxCalculations", "Business.Calcs.Taxes.Auto")]
        public TaxCalc CalculateAutoTax(CalculateAutoTax command)
        {
            Console.WriteLine(command.ZipCode);

            return command.ZipCode == "06410" ? new TaxCalc { Amount = 1_000 }
                : new TaxCalc { Amount = 200 };
        }
    }
}
```

## Notes

* If a command is published for which there are no connected clients the message will be discarded.
* If there are no connected clients, the publisher will timeout after the specified number of seconds.  The default timeout value is for 10 seconds.
* The command is sent to the queue with the name matching the message's route-key value.
* Since the queue name is not unique for each running consumer, command messages will be delivered round-robin to executing clients.
* When the command is received, the the associated action-namespace is used to search for a dispatch entry associated with the queue.  The entry will contain the information needed to call the matching in-process handler.  If the namespace is not found for the queue, an exception is raised.
* When the publisher sends a command, the command message's route-key and action-namespace are automatically set.

## Example

The following shows an example posting a RPC command with two application client subscribers executing.  Note how the commands are delivered round-robin between the two.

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

Following is example data posted to the controller:

![IMAGE](./img/rabbitmq/rpc.exchange.post1.png)
![IMAGE](./img/rabbitmq/rpc.exchange.post2.png)

The following are the two created queues for this example:
![IMAGE](./img/rabbitmq/rpc.created.queues.png)

The following is the queue on the default exchange to which the commands can be sent for processing.
![IMAGE](./img/rabbitmq/rpc.command.queue.png)

The following are the details for the queue created by the publisher used to receive replies.

![IMAGE](./img/rabbitmq/rpc.reply.queue.png)

The following shows two clients running and messaging being received:

![IMAGE](./img/rabbitmq/rpc.running.clients.gif)
