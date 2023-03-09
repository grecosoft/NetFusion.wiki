# Work Queue

Unlike the previous discussed exchanges and queues, work queues do not have a concept of an exchange.  

---

![IMAGE](./img/lightbulb-icon.png) *In RabbitMQ terms, work queues are created on the default exchange.  Also, commands and not domain-events are sent to work queues.*

---

Unlike the Direct, Topic, and Fan-Out exchanges, where the consumers are not directly known, the publisher knows of the specific consumer that will process the command.  Where exchanges are used to allow one microservice to integrate with another by publishing domain-events, a command is used to explicitly tell a microservice to take an action.  Commands are sent to work queues to preform longer running tasks that can be completed asynchronously.

## Overview

The route-key specified as a message property is used to determine the queue to which the command is sent.  A given work-queue can only be associated with a single type of command.  

![IMAGE](./img/rabbitmq/workqueue_exchange.png)

---

![IMAGE](./img/lightbulb-icon.png)*While the publisher and subscriber are usually two different microservices, these examples will only use a single microservice solution acting as both the publisher and consumer .  This allows the examples to focus on a single solution and only one process must be executed.  However, in a production environment, the publisher and consumer would be separate microservices.  The example code is separated into Publishing and Subscribing sections indicating which microservice the code would be placed.*  

---

### Define Command

Add the following command class to the Examples.RabbitMQ.Domain/Commands directory:

``` C#
using NetFusion.Messaging.Types;

namespace Examples.RabbitMQ.Domain.Commands;

public class SendEmail : Command
{
    public string Subject { get; }
    public string FromAddress { get; }
    public string[] ToAddresses { get; }
    public string Message { get; }

    public SendEmail(string subject, string fromAddress, string[] toAddresses, string message)
    {
        Subject = subject;
        FromAddress = fromAddress;
        ToAddresses = toAddresses;
        Message = message;
    }
}
```

### Define Queue (Subscribing Microservice)

The subscribing microservice defines queue and a route specifying the method to be called when a command is sent to the queue.  Define the following handler:

``` C#
using System;
using Examples.RabbitMQ.Domain.Commands;
using NetFusion.Common.Extensions;

namespace Examples.RabbitMQ.App.Handlers;

public class EmailHandler
{
    public void OnSendEmail(SendEmail command)
    {
        Console.WriteLine(nameof(OnSendEmail));
        Console.WriteLine(command.ToIndentedJson());
    }
}
```

Define the following route to dispatch the received command to the above handler method when received on the associated queue:

``` C#
protected override void OnDefineEntities()
{   
    DefineQueue<SendEmail>(route =>
    {
        route.ToConsumer<EmailHandler>(c => c.OnSendEmail, queue =>
        {
            queue.QueueName = "ProcessEmails";
        });
    });
}
```

The above routing completes the following:

- Define a queue named ProcessEmails.
- When a command is received on the ProcessEmails queue, it should be dispatched to the *OnSendEmail* method of the *EmailHandler* class.

### Define Route (Publishing Microservice)

Add the following code to the *RabbitMqBusRouter* *OnDefineEntities* method to specify when a *SendEmail* command is sent that it should be delivered to the *ProcessEmails* queue:

``` C#
protected override void OnDefineEntities()
{
    RouteToQueue<SendEmail>("ProcessEmails");
}
```

The above routing completes the following:

- Todo

### Define Api Model

Add a corresponding model to the following directory:  Examples.RabbitMQ.WebApi/Models:

``` C#
using System.ComponentModel.DataAnnotations;

namespace Examples.RabbitMQ.WebApi.Models;

public class SendEmailModel
{
    [Required] public string Subject { get; set; } = string.Empty;
    [Required] public string FromAddress { get; set; } = string.Empty;
    [Required] public string[] ToAddresses { get; set; } = Array.Empty<string>();
    [Required] public string Message { get; set; } = string.Empty;
}
```

### Define Api Controller

``` C#
[HttpPost("send/email")]
public async Task<IActionResult> SendEmail(SendEmailModel model)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }

    var command = new SendEmail(model.Subject, model.FromAddress, model.ToAddresses, model.Message);

    await _messaging.SendAsync(command);
    return Ok();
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

``` Json
{
    "subject": "Out of Coffee",
    "fromAddress": "john.smith@gmail.com",
    "toAddresses": ["amy.white@gmail.com", "mark.smith@yahoo.com"],
    "message": "More is needed ASAP!"
}
```

## Notes

* If a command is published for which there are no connected clients the message will be stored in the queue.
* The command message is sent to the queue with the name matching the message's route-key value.
* Since the queue name is not unique for each running consumer, command messages will be delivered round-robin to executing clients.
* Work-queues are defined on the default exchange.
* When the publisher sends a command, the command message's route-key is automatically set.






