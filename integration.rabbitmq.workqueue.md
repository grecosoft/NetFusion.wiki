# RabbitMq - Work Queues

Unlike the previous discussed exchanges and queues, work queues do not have a concept of an exchange.  In *RabbitMQ* terms, work queues are created on the default exchange.  Also, commands and not domain-events are published to work queues. Unlike the Direct, Topic, and Fan-Out exchanges, where the consumers are not directly known, the publisher knows of the specific consumer that will process the command.  Where the other exchanges are used to allow one microservice to integrate with the microservice publishing the domain-event, a command is used to explicitly tell a microservice to take an action.  Commands are sent to work queues to preform longer running tasks that can be completed asynchronously.

Given that this style of communication does not define an exchange, the route-key specified as a message property is used to identify the queue to which it should be published.  If multiple consumers are bound to the queue, the command will be delivered round-robin.

## Overview

The route-key specified as a message property is used to determine the queue to which the command is sent.  A given work-queue can only be associated with a single type of command.  

Domain-events associated with a fan-out exchange do not utilize the route-key.  Also, the subscribers are only notified of the domain-events when they are connected to the exchange and bound to a queue.  Since these type of domain-events are used for broadcasting notifications, subscribers are only concerned about the notifications occurring when connected.

The following is an example of a command that will be associated with a work queue.

```C#
using NetFusion.Messaging.Types;

namespace Demo.App.Commands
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

Using the sample application as a reference, this class is contained within the *Commands* directory of the *Demo.App* project.

## Publisher

For the above command, the publisher defines a registry entry indicating the queue to which it should be sent.  This registry can be found within the *Demo.Infra* project of the sample application.  The file is named *ExchangeRegistry* and contains the following topic exchange declaration:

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
            DefineWorkQueue<SendEmail>("GeneratedAndSendEmail", "testBus");
        }
    }
}
```

This indicates that when the *SendEmail* command is published, it should be sent to the "GeneratedAndSendEmail" work queue defined on the broker referenced by the "testBus" rabbitmq application configuration.

The following is an example of the command being published from an WebApi controller:

```C#
using System;
using System.Threading.Tasks;
using Demo.App.Commands;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    public class SampleWorkQueueController : Controller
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

Subscribing microservices declare message handlers for the commands they understand how to process.  When defining the message handler, the *WorkQueueAttribute* is used to specify the queue name.  Since this type of handler is bound to a queue on the default exchanged, an exchange name is not specified.  The *FanOutQueueAttribute* is used to specify the following:

* The queue name to which publishers can send commands.
* Any command messages with a route-key value matching the queue name will be dispatched to the message handler.
* Since a work queue is a means of allowing a microservice to define commands it knows how to process, the queue name needs to be communicated to publishers that will be sending commands.
* No identifier is appended to the queue name.

The following shows a handler subscribing to a fan-out exchange:

```C#
using Demo.Client.Commands;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Subscriber;

namespace Demo.Client.Handlers
{
    public class SampleWorkQueueHandler : IMessageConsumer
    {
        [WorkQueue("GeneratedAndSendEmail", BusName = "testBus")]
        public void GenerateEmail(SendEmail email)
        {
            email.ToIndentedJson();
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

* Start both the Client and Web applications.
* Use an HTTP client to issue a POST.
* View the messages being delivered to each of the clients at the same time.

Following is the example data posted to the controller:

![IMAGE](./img/rabbitmq/workqueue.exchange.post.png)

The following is the queue on the default exchange:

![IMAGE](./img/rabbitmq/workqueue.created.queue.png)

The following are the details for the queue:

![IMAGE](./img/rabbitmq/workqueue.details.png)

The following shows two clients running and messaging being received:

![IMAGE](./img/rabbitmq/workqueue.running.clients.gif)
