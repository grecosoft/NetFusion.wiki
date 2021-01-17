# RabbitMq - Work Queues

Unlike the previous discussed exchanges and queues, work queues do not have a concept of an exchange.  

---

![IMAGE](./img/lightbulb-icon.png) *In RabbitMQ terms, work queues are created on the default exchange.  Also, commands and not domain-events are sent to work queues.*

---

Unlike the Direct, Topic, and Fan-Out exchanges, where the consumers are not directly known, the publisher knows of the specific consumer that will process the command.  Where the other exchanges are used to allow one microservice to integrate with another by publishing domain-events, a command is used to explicitly tell a microservice to take an action.  Commands are sent to work queues to preform longer running tasks that can be completed asynchronously.

---

![IMAGE](./img/lightbulb-icon.png)Given that this style of communication does not define an exchange, the route-key specified as a message property is used to identify the queue to which it should be published.  If multiple consumers are bound to the queue, the command will be delivered round-robin.

---

## Overview

The route-key specified as a message property is used to determine the queue to which the command is sent.  A given work-queue can only be associated with a single type of command.  

![IMAGE](./img/rabbitmq/workqueue_exchange.png)

The following is an example of a command that will be associated with a work queue.

```bash
touch ./src/Components/Demo.Domain/Commands/SendEmail.cs
nano ./src/Components/Demo.Domain/Commands/SendEmail.cs
```

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Commands
{
    public class SendEmail : Command
    {
        public string Subject { get; set; }
        public string FromAddress { get; set; }
        public string[] ToAddresses { get; set; }
        public string Message { get; set; }
    }
}
```

Using the sample application as a reference, this class is contained within the *Commands* directory of the *Demo.Domain* project.

## Publisher

***Before starting, add the application settings and needed project NuGet packages shown within the RabbitMQ Overview section if not already completed.***

For the above command, the publisher defines a registry entry indicating the queue to which it should be sent.  This registry can be found within the *Demo.Infra* project of the sample application.  The file is named *ExchangeRegistry* and contains the following topic exchange declaration.  Add the call to the *DefineWorkQueue* method as follows:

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
            DefineWorkQueue<SendEmail>("GenerateAndSendEmail", "testBus");
        }
    }
}
```

This indicates that when the *SendEmail* command is sent, it should be delivered to the "GenerateAndSendEmail" work queue defined on the broker referenced by the "testBus" application configuration setting.

The following is an example of the command being published from an WebApi controller:

```bash
touch ./src/Demo.WebApi/Controllers/SampleWorkQueueController.cs
nano ./src/Demo.WebApi/Controllers/SampleWorkQueueController.cs
```

```C#
using System;
using System.Threading.Tasks;
using Demo.Domain.Commands;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class SampleWorkQueueController : ControllerBase
    {
        private readonly IMessagingService _messaging;

        public SampleWorkQueueController(
            IMessagingService messaging)
        {
            _messaging = messaging ?? throw new ArgumentNullException(nameof(messaging));
        }

        [HttpPost("send/email")]
        public Task SendEmail([FromBody]SendEmail command)
        {
            return _messaging.SendAsync(command);
        }
    }
}
```

## Subscriber

Subscribing microservices declare message handlers for the commands they understand how to process.  When defining the message handler, the *WorkQueueAttribute* is used to specify the queue's name.  Since this type of handler is bound to a queue on the default exchanged, an exchange name is not specified.  The *WorkQueueAttribute* is used to specify the following:

* The name used to identify the broker configuration on which the queue should be created.
* The queue name to which publishers can send commands.
* Any command messages with a route-key value matching the queue name will be dispatched to the message handler.
* Since a work queue is a means of allowing a microservice to define commands it knows how to process, the queue name needs to be communicated to publishers that will be sending commands.
* No identifier is appended to the queue name.

The following is the command definition used by the subscriber:

```bash
mkdir ./src/Demo.Subscriber/Commands
touch ./src/Demo.Subscriber/Commands/SendEmail.cs
nano ./src/Demo.Subscriber/Commands/SendEmail.cs
```

```C#
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Commands
{
    public class SendEmail : Command
    {
        public string Subject { get; set; }
        public string FromAddress { get; set; }
        public string[] ToAddresses { get; set; }
        public string Message { get; set; }
    }
}
```

The following shows a handler subscribing to a work queue:

```bash
touch ./src/Demo.Subscriber/SampleWorkQueueHandler.cs
nano ./src/Demo.Subscriber/SampleWorkQueueHandler.cs
```

```C#
using System;
using Demo.Subscriber.Commands;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Subscriber;

namespace Demo.Subscriber
{
    public class SampleWorkQueueHandler : IMessageConsumer
    {
    [WorkQueue("testBus", "GenerateAndSendEmail")]
        public void GenerateEmail(SendEmail email)
        {
            Console.WriteLine(email.ToIndentedJson());
        }
    }
}
```

## Notes

* If a command is published for which there are no connected clients the message will be stored in the queue.
* The command message is sent to the queue with the name matching the message's route-key value.
* Since the queue name is not unique for each running consumer, command messages will be delivered round-robin to executing clients.
* Work-queues are defined on the default exchange.
* When the publisher sends a command, the command message's route-key is automatically set.

## Example

Then following shows an example posting a command with two application client subscribers executing.  Note how the messages are delivered round-robin between the two.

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

![IMAGE](./img/rabbitmq/workqueue.exchange.post.png)

The following is the queue on the default exchange:

![IMAGE](./img/rabbitmq/workqueue.created.queue.png)

The following are the details for the queue:

![IMAGE](./img/rabbitmq/workqueue.details.png)

The following shows two clients running and messaging being received:

![IMAGE](./img/rabbitmq/workqueue.running.clients.gif)
