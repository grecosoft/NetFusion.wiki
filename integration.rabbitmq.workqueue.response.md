# Work Queue - with Response

This messaging pattern is similar to Work Queue pattern, however, the publishing Microservice expects an asynchronous response on a replay queue.  When the response is received, it can be correlated by the the original request.

## Overview

When the handler of the microservice defining the Queue returns a response, it will be routed back to the publishing microservice on the specified replay queue.

---

![IMAGE](./img/lightbulb-icon.png)*While the publisher and subscriber are usually two different microservices, these examples will only use a single microservice solution acting as both the publisher and consumer .  This allows the examples to focus on a single solution and only one process must be executed.  However, in a production environment, the publisher and consumer would be separate microservices.  The example code is separated into Publishing and Subscribing sections indicating which microservice the code would be placed.*  

---

### Define Command

Add the following command class to the Examples.RabbitMQ.Domain/Commands directory:

``` C#
using NetFusion.Messaging.Types;

namespace Examples.RabbitMQ.Domain.Commands;

public class GenerateCarFaxReport : Command<CarFaxReport>
{   
    public string Vin { get; }
    public string State { get; }

    public GenerateCarFaxReport(string vin, string state)
    {
        Vin = vin;
        State = state;
    }
}
```

The above command is defined is defined to return a CarFaxReport command as defined as follows:

``` C#
using NetFusion.Messaging.Types;

namespace Examples.RabbitMQ.Domain.Commands;

public class CarFaxReport : Command
{
    public string Make { get; }
    public string Model { get; }
    public int Year { get; }
    public int Score { get; }
    
    public CarFaxReport(string make, string model, int year, int score)
    {
        Make = make;
        Model = model;
        Year = year;
        Score = score;
    }
}
```

### Define Queue (Subscribing Microservice)

The subscribing microservice defines queue and a route specifying the method to be called when a command is sent to the queue.  Once the message is received by the handler, the method returns an object of the command's response type.  This response command will be delivered back to the publishing microservice on the specified replay queue.  Define the following handler:

``` C#
using System;
using Examples.RabbitMQ.Domain.Commands;
using NetFusion.Common.Extensions;

namespace Examples.RabbitMQ.App.Handlers;

public class CarFaxGenerationHandler
{
    public CarFaxReport GenerateCarFax(GenerateCarFaxReport command)
    {
        Console.WriteLine(nameof(CarFaxReportHandler));
        Console.WriteLine(command.ToIndentedJson());
        
        return command.State switch
        {
            "CT" => new CarFaxReport("Volvo", "970", 1989, 100),
            "NC" => new CarFaxReport("Audi", "R8", 2017, 350),
            _ => new CarFaxReport("Yugo", "GL", 1987, 1)
        };
    }
}
```

Define the following route to dispatch the received command to the above handler method when received on the associated queue:

``` C#
DefineQueueWithResponse<GenerateCarFaxReport, CarFaxReport>(route =>
{
    route.ToConsumer<CarFaxGenerationHandler>(c => c.GenerateCarFax, queue =>
    {
        queue.QueueName = "GenerateCarFaxReports";
    });
});
```

The above routing completes the following:

- Defines a queue named GenerateCarFaxReports.
- When a command is received on the GenerateCarFaxReports queue, it should be dispatched to the *GenerateCarFax* method of the *CarFaxGenerationHandler* class.

---

![IMAGE](./img/lightbulb-icon.png)*Often the subscribing microservice might not be able to return a response directly from the handler method.  In a business application, the microservice's handler might save the received command message and return a response after a certain business process takes place.  In this case, the IQueueResponseService can be used to send a response once it is ready.  An example of using the IQueueResponseService will be shown in an upcoming example* 

---

### Define Route (Publishing Microservice)

Define the following handler:

``` C#
using System;
using Examples.RabbitMQ.Domain.Commands;
using NetFusion.Common.Extensions;

namespace Examples.RabbitMQ.App.Handlers;

public class CarFaxReportHandler
{
    public void ReportGenerated(CarFaxReport command)
    {
        Console.WriteLine(nameof(CarFaxReportHandler));
        Console.WriteLine(command.ToIndentedJson());
    }
}
```

Add the following code to the *RabbitMqBusRouter* *OnDefineEntities* method to specify when a *GenerateCarFaxReport* command is sent it should be delivered to the *GenerateCarFaxReports* queue.  

``` C#
RouteToQueueWithResponse<GenerateCarFaxReport, CarFaxReport>("GenerateCarFaxReports", route =>
{
    route.ToConsumer<CarFixReportHandler>(c => c.ReportGenerated, queue =>
    {
        queue.QueueName = "CompletedCarFaxReports";
    });
});
```

The above routing completes the following:

- Instead of calling the *RouteToQueue* method, the *RouteToQueueWithResponse* method is called to indicate a command of type *GenerateCarFaxReport* should be delivered to the *GenerateCarFaxReports* queue when sent.
- Specifies that a queue named *CompletedCarFaxReports* should be created to receive the response message of type *CarFaxReport* and dispatched to the *ReportGenerated* method of the *CarFaxReportHandler* when received.

---

![IMAGE](./img/lightbulb-icon.png)*When the publishing microservice sends a command with an expected response, it must specify a MessageId or CorrelationId so that it can match the response back the to the original published command.*  This can be done manually in code or as the follows shows, a message enricher can be added to automatically mark each published message with these identity values. 

---

### Add Enrichers to Message Pipeline

Complete the following to add enrichers that will set message attributes and every published messages:

Add the following Nuget packages to the Examples.RabbitMQ.Infa project:

``` bash
dotnet add ./src/Components/Examples.RabbitMQ.Infra/Examples.RabbitMQ.Infra.csproj  package NetFusion.Services.Messaging
```

Add the following code to the Program.cs file of the host microservice:

``` bash
.AddRabbitMq()
.InitPluginConfig<RabbitMqConfig>(c => c.IsAutoCreateEnabled = true)
.InitPluginConfig<MessageDispatchConfig>(c =>
{
    c.AddEnricher<CorrelationEnricher>();
    c.AddEnricher<DateOccurredEnricher>();
    c.AddEnricher<HostEnricher>();
})
```

The above enrichers do the following:

- CorrelationEnricher - Adds MessageId and CorrelationId Guid values to every published message.
- DateOccurredEnricher - Adds the date the message was published.
- HostEnricher - Adds information about the host microservice. 

When the message is written to the console when executing this example, the attributes will be present containing all of the above information.

### Define Api Controller

``` C#
[HttpPost("generate/carfax/{vin}/{state}")]
public async Task<IActionResult> GenerateCarFax(string vin, string state)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }

    var command = new GenerateCarFaxReport(vin, state);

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

Post the following requests to:  http://localhost:5000/api/example/generate/carfax/V234SDS234/FL

## Notes

* If a command is published for which there are no connected clients the message will be stored in the queue.
* The command message is sent to the queue with the name matching the message's route-key value.
* Since the queue name is not unique for each running consumer, command messages will be delivered round-robin to executing clients.
* Work-queues are defined on the default exchange.
* When the publisher sends a command, the command message's route-key is automatically set.





