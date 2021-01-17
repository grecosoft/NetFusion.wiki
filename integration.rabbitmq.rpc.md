# RabbitMq - RPC

Unlike the previous discussed exchanges and queues, that are completely asynchronous, the RPC message style requires the publisher sending the command to wait until the RPC command response is returned.  However, the publisher can preform other non-dependent tasks while waiting for the response.

## Overview

This message pattern is more complex since it utilizes two queues.  One queue defined by the consumer is used to receive command message requests.  The other queue is dynamically created by the publisher and is used to receive replies to sent commands.  Ten seconds is the default time out that the client will wait for a reply to the command.  A different timeout value can be specified within the application's configuration settings.

The service processing the command defines the name of queue on which they will receive commands.  The publisher then sends a command to the queue by setting the route-key of the command to the name of the queue.  This is also how a command is sent to a work-queue but for a RPC command, the publisher also specifies an *action-namespace*.  

---

![IMAGE](./img/lightbulb-icon.png) *An action-namespace is just a string used to uniquely identify the action associated with the command within the queue.   When defining a RPC command message handler, the subscriber can use the same queue name for multiple command types having different namespaces.*

---

This allows the subscriber to group related commands into the same queue.  When the request arrives in the queue, the *action namespace* is used to determine which handler should be used to process the command.  This allows for an efficient use of queues since a group of related commands, identified by namespace, can be processed on a single queue.

---

![IMAGE](./img/lightbulb-icon.png)*The publisher configures the queue and action-namespace for each command on which the subscriber will receive commands.  When a command is published, the message is sent to the specified queue and tagged with the namespace.*

---

Also, the correlation id is set if not already present on the command.  For each RPC command queue, an underlying client is created that listens for replays to commands.  When the reply is received, the response message has the correlation id corresponding its associated command.  The correlation id is used to lookup the pending task and, based on the state of the response message, the task is either completed or placed in an error state.  If the response message is marked as being an error, the task is configured to throw an exception using the error information contained within the response message.

![IMAGE](./img/rabbitmq/rpc_exchange.png)

The following is an example of a command that will be associated with a work queue.

```bash
touch ./src/Components/Demo.Domain/Entities/TaxCalc.cs
nano ./src/Components/Demo.Domain/Entities/TaxCalc.cs
```

```C#
using System;

namespace Demo.Domain.Entities
{
    public class TaxCalc
    {
        public decimal Amount { get; set; }
        public DateTime DateCalculated { get; set; }
    }
}
```

```bash
touch ./src/Components/Demo.Domain/Commands/CalculateAutoTax.cs
nano ./src/Components/Demo.Domain/Commands/CalculateAutoTax.cs
```

```C#
using Demo.Domain.Entities;
using NetFusion.Messaging.Types;

namespace Demo.Domain.Commands
{
    public class CalculateAutoTax : Command<TaxCalc>
    {
        public string Vin { get; set; }
        public string ZipCode { get; set; }
    }
}
```

```bash
touch ./src/Components/Demo.Domain/Commands/CalculatePropertyTax.cs
nano ./src/Components/Demo.Domain/Commands/CalculatePropertyTax.cs
```

```C#
using Demo.Domain.Entities;
using NetFusion.Messaging.Types;

namespace Demo.Domain.Commands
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

Using the sample application as a reference, these classes are contained within the *Commands* and *Entities* directories of the *Demo.Domain* project.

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
touch ./src/Demo.WebApi/Controllers/SampleRpcController.cs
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
* Since a queue and action-namespaces are a means of allowing a micro-service to define commands it knows how to process, the queue name and namespaces need to be communicated to publishers that will be sending commands.
* No identifier is appended to the queue name.

To keep the subscriber decoupled from the publisher, define the following commands and domain entity:

```bash
touch ./src/Demo.Subscriber/Commands/CalculateAutoTax.cs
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
touch ./src/Demo.Subscriber/Commands/CalculatePropertyTax.cs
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
touch ./src/Demo.Subscriber/Entities/TaxCalc.cs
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
touch ./src/Demo.Subscriber/SampleRpcHandler.cs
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

Following is the example data posted to the controller:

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
