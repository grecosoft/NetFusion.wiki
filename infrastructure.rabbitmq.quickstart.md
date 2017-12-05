# RabbitMQ Quick-Start

The following quick-start will show the declarations of each RabbitMQ exchange Type:

* Direct
* Topic
* FanOut
* WorkQueue
* RPC

## Consuming Client
The consumer of the published RabbitMQ messages will be a .NET Core console application.  Complete the following instructions to create the shell for this application:

[.NET Console Client](./common.tutorials.client)

After the client console application is created, add the following NuGet packages:
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package NetFusion.Messaging.Types
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package NetFusion.Messaging
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package NetFusion.RabbitMQ

This console application will subscribe to messages published by the *WebApiHost* Web application.

Add the following to the client's appsettings.json:

```JSON
{
  "netfusion": {

    "plugins": {
      
      "rabbitMQ": {
        "connections": [
          {
            "BrokerName": "StarterAppBroker",
            "HostName": "localhost",
            "UserName": "papillon",
            "Password": "bestdog"
          }
        ]
      }
    }
  }
}
```

## Publishing Client
Add the following to the appsettings.json file of the WebApiHost project:

```JSOn
{
  "netfusion": {

    "plugins": {
      
      "rabbitMQ": {
        "connections": [
          {
            "BrokerName": "StarterAppBroker",
            "HostName": "localhost",
            "UserName": "papillon",
            "Password": "bestdog"
          }
        ]
      }
    }
  }
}
```

Add the following NuGet package to the WebApiHost project:
* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.Messaging
* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.RabbitMQ

For messages to be delivered to RabbitMQ exchanges, the following message publisher needs to be configured when the **AppContainer** is bootstrapped:
Add the following to the *AppContainerSetup* file contained within the *Bootstrap* directory of the WebApiHost project:

```C#
    ...

    .WithConfig((MessagingConfig config) => {
        config.AddMessagePublisher<RabbitMqMessagePublisher>();
    }

    ...
```

## Direct Exchange
Scenario:  When an automobile is sold publish a domain event named EngineSelection to a Direct Exchange where the route-key is one of the following values:
    * 4CYL
    * 4CYL-Turbo
    * V6
    * Inline6
    * V8 
    * Inline8

The consumer will then subscribe to each of the following queues created by the publisher:
    * 4CYL
    * 6CYL
    * 8CYL

### Publisher
Define the following model within the Demo.Api project to be populated by the HTTP post:

* $ mkdir ./src/Demo.Api/Models
* $ > ./src/Demo.Api/Models/EngineSelection.cs
* $ nano ./src/Demo.Api/Models/EngineSelection.cs

```C#
namespace Demo.Api.Models
{
    public class EngineSelection
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public string EngineType { get; set; }
    }
}
```

Define the following domain-event within the Demo.Domain project:
* $ mkdir ./src/Demo.Domain/Events
* $ > ./src/Demo.Domain/Events/EngineOptionSelected.cs
* $ nano ./src/Demo.Domain/Events/EngineOptionSelected.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class EngineOptionSelected : DomainEvent
    {
        public string Make { get; private set; }
        public string Model { get; private set; }
        public string Engine { get; private set; }

        public EngineOptionSelected(
            string make,
            string model,
            string engine)
        {
            Make = make;
            Model = model;
            Engine = engine;

            this.SetRouteKey(engine);
        }
    }
}
```

Define the following exchange within the Demo.Infra project:
* $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.Messaging
* $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.RabbitMQ
* 
* $ mkdir ./src/Demo.Infra/Exchanges
* > ./src/Demo.Infra/Exchanges/ManfactureEngineExchange.cs

```C#
using Demo.Domain.Events;
using NetFusion.RabbitMQ.Exchanges;

namespace Demo.Infra.Exchanges
{
    public class ManufactureEngineExchange : DirectExchange<EngineOptionSelected>
    {
       protected override void OnDeclareExchange()
       {
            Settings.BrokerName = "StarterAppBroker";
            Settings.ExchangeName = "ManufactureEngine";

            QueueDeclare("4CYL", config =>
            {
                config.RouteKeys = new[] { "4CYL", "4CYL-Turbo" };
            });

            QueueDeclare("6CYL", config =>
            {
                config.RouteKeys = new[] { "V6", "Inline6" };
            });

            QueueDeclare("8CYL", config =>
            {
                config.RouteKeys = new[] { "V8", "Inline8" };
            });
       }
    }
}
```

Define to following ASP.NET controller to publish a domain event from the received HTTP request:
* $ > ./src/WebApiHost/Controllers/EngineController.cs
* $ nano ./src/WebApiHost/Controllers/EngineController.cs

```C#
using System.Threading.Tasks;
using Demo.Api.Models;
using Demo.Domain.Events;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace WebApiHost.Controllers
{
    public class EngineController : Controller
    {
        private IMessagingService _messagingSrv;
        public EngineController(IMessagingService messagingSrv)
        {
            _messagingSrv = messagingSrv;
        }

        public Task SelectEngine(EngineSelection selection)
        {
            var engineOption = new EngineOptionSelected(
                selection.Make, 
                selection.Model, 
                selection.EngineType);

            return _messagingSrv.PublishAsync(engineOption);
        }
    }    
}
```

### Consumer

The consumer will subscribe to each of the queues.  

Within the Demo.Client project, add the following domain-event message:

$ mkdir ./src/Demo.Client/Messages
$ > ./src/Demo.Client/Messages/EngineOptionSelected.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.Client.Messages
{
    public class EngineOptionSelected : DomainEvent
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public string Engine { get; set; }
    }
}
```

Within the Demo.Client project, add the following message consumer:

* $ mkdir ./src/Demo.Client/Services
* $ > ./src/Demo.Client/Services/EngineFactoryService.cs
* $ nano ./src/Demo.Client/Services/EngineFactoryService.cs

```C#
using System;
using Demo.Client.Messages;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.Messaging.Types;
using NetFusion.RabbitMQ.Consumers;

namespace Demo.Client.Services
{
    [Broker("StarterAppBroker")]
    public class EngineFactoryService : IMessageConsumer
    {
        [JoinQueue("4CYL", "ManufactureEngine")]
        public void OnFourCylinder(EngineOptionSelected engineEvt)
        {
            Console.WriteLine("---Handler: Build 4CYL Engine----");
            Console.WriteLine(engineEvt.ToIndentedJson());

            engineEvt.SetAcknowledged();
        }

        [JoinQueue("6CYL", "ManufactureEngine")]
        public void OnSixCylinder(EngineOptionSelected engineEvt)
        {
            Console.WriteLine("---Handler: Build 6CYL Engine----");
            Console.WriteLine(engineEvt.ToIndentedJson());

            engineEvt.SetAcknowledged();
        }

        [JoinQueue("8CYL", "ManufactureEngine")]
        public void OnEightCylinder(EngineOptionSelected engineEvt)
        {
            Console.WriteLine("---Handler: Build 8CYL Engine----");
            Console.WriteLine(engineEvt.ToIndentedJson());

            engineEvt.SetAcknowledged();
        }
    }
}
```


### Test

## Topic Exchange ##
Scenario:  When an automobile is sold, publish a domain event named SalesStatusUpdated to a Topic Exchange where the route key has the following pattern:  Status.Make.Model 

The following queues will be created by the publisher when defining the queue:
    * LoanApproved.VW
    * LoanApproved.Ford
    * LoadApproved.Chevy

    * LoanRejected.VW
    * LoanRejected.Ford
    * LoadRejected.Chevy

    * SaleCompleted.VW
    * SaleCompleted.Ford
    * SaleCompleted.Chevy

### Publisher

Define the following model within the Demo.Api project to be populated by the HTTP post:

* $ mkdir ./src/Demo.Api/Models
* $ > ./src/Demo.Api/Models/RecordSaleStatus.cs
* $ nano ./src/Demo.Api/Models/RecordSaleStatus.cs

```C#
namespace Demo.Api.Models
{
    public class RecordSaleStatus
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public string Status { get; set; }
    }
}
```

Define the following domain-event within the Demo.Domain project:
* $ mkdir ./src/Demo.Domain/Events
* $ > ./src/Demo.Domain/Events/SalesStatusUpdated.cs
* $ nano ./src/Demo.Domain/Events/SalesStatusUpdated.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class SalesStatusUpdated : DomainEvent
    {
        public string Make { get; private set; }
        public string Model { get; private set; }
        public string Status { get; private set; }

        public SalesStatusUpdated(
            string make,
            string model,
            string status)
        {
            Make = make;
            Model = model;
            Status = status;

            this.SetRouteKey(status, make, model);
        }
    }
}
```

Define the following exchange within the Demo.Infra project:
* $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.Messaging
* $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.RabbitMQ
* 
* $ mkdir ./src/Demo.Infra/Exchanges
* > ./src/Demo.Infra/Exchanges/SaleStatusExchange.cs

```C#
using Demo.Domain.Events;
using NetFusion.RabbitMQ.Exchanges;

namespace Demo.Infra.Exchanges
{
    public class SaleStatusExchange : TopicExchange<SalesStatusUpdated>
    {
       protected override void OnDeclareExchange()
       {
            Settings.BrokerName = "StarterAppBroker";
            Settings.ExchangeName = "SaleStatusExchange";

            QueueDeclare("Approved", config =>
            {
                config.RouteKeys = new[] { 
                    "LoanApproved.VW.*", 
                    "LoanApproved.Ford.*",
                    "LoadApproved.Chevy.*"
                };
            });

            QueueDeclare("Rejected", config =>
            {
                config.RouteKeys = new[] { 
                    "LoanRejected.VW.*", 
                    "LoanRejected.Ford.*",
                    "LoanRejected.Chevy.*"
                };
            });

            QueueDeclare("Completed", config =>
            {
                config.RouteKeys = new[] { 
                    "SaleCompleted.VW.*", 
                    "SaleCompleted.Ford.*",
                    "SaleCompleted.Chevy.*"
                };
            });
       }
    }
}
```

Define to following ASP.NET controller to publish a domain event from the received HTTP request:
* $ > ./src/WebApiHost/Controllers/SaleStatusController.cs
* $ nano ./src/WebApiHost/Controllers/SaleStatusController.cs

```C#
using System.Threading.Tasks;
using Demo.Api.Models;
using Demo.Domain.Events;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace WebApiHost.Controllers
{
    [Route("api/sales/status")]
    public class SaleStatusController : Controller
    {
        private IMessagingService _messagingSrv;
        public SaleStatusController(IMessagingService messagingSrv)
        {
            _messagingSrv = messagingSrv;
        }

        [HttpPost()]
        public Task UpdateSaleStatus([FromBody]RecordSaleStatus saleStatus)
        {
            var statusUpdated = new SalesStatusUpdated(
                saleStatus.Make, 
                saleStatus.Model, 
                saleStatus.Status);

            return _messagingSrv.PublishAsync(statusUpdated);
        }
    }    
}

### Consumer

Within the Demo.Client project, add the following domain-event message:

$ mkdir ./src/Demo.Client/Messages
$ > ./src/Demo.Client/Messages/SaleStatusUpdated.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.Client.Messages
{
    public class SaleStatusUpdated : DomainEvent
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public string Status { get; set; }
    }
}
```

Each of the queues will be subscribed to by the client.  In addition, two specific queues needed specifically by the client will be created.  The scenario is that all Ford Mustangs and Chevy Camaros must have additional processing for the status "SaleCompleted" since they are performance cars.  This is a business need specific to the client so it will create its own needed queues to which it will subscribe.

Within the Demo.Client project, add the following message consumer:

* $ mkdir ./src/Demo.Client/Services
* $ > ./src/Demo.Client/Services/AutoStatusService.cs
* $ nano ./src/Demo.Client/Services/AutoStatusService.cs

```C#
using System;
using Demo.Client.Messages;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.Messaging.Types;
using NetFusion.RabbitMQ.Consumers;

namespace Demo.Client.Services
{
    [Broker("StarterAppBroker")]
    public class AutoStatusService : IMessageConsumer
    {
        [JoinQueue("Approved", "SaleStatusExchange")]
        public void OnApproved(SaleStatusUpdated statusEvt)
        {
            Console.WriteLine("---Handler: Approved Status----");
            Console.WriteLine(statusEvt.ToIndentedJson());

            statusEvt.SetAcknowledged();
        }

        [JoinQueue("Rejected", "SaleStatusExchange")]
        public void OnRejected(SaleStatusUpdated statusEvt)
        {
            Console.WriteLine("---Handler: Rejected Status----");
            Console.WriteLine(statusEvt.ToIndentedJson());

            statusEvt.SetAcknowledged();
        }

        [JoinQueue("Completed", "SaleStatusExchange")]
        public void OnCompleted(SaleStatusUpdated statusEvt)
        {
            Console.WriteLine("---Handler: Completed Status----");
            Console.WriteLine(statusEvt.ToIndentedJson());

            statusEvt.SetAcknowledged();
        }

        [AddQueue("ApprovedFordMustangs", "SaleStatusExchange", RouteKey="LoanApproved.Ford.Mustang", IsDurable = true)]
        public void OnFordMustangApproved(SaleStatusUpdated statusEvt)
        {
            Console.WriteLine("---Handler: Ford Mustang Approved----");
            Console.WriteLine(statusEvt.ToIndentedJson());

            statusEvt.SetAcknowledged();
        }

        [AddQueue("ApprovedChevyCamaro", "SaleStatusExchange", RouteKey="LoanApproved.Chevy.Camaro", IsDurable = true)]
        public void OnChevyCamaroApproved(SaleStatusUpdated statusEvt)
        {
            Console.WriteLine("---Handler: Chevy Camaro Approved----");
            Console.WriteLine(statusEvt.ToIndentedJson());

            statusEvt.SetAcknowledged();
        }
    }
}
```


### Test

## FanOut Exchange ##
When a sale is completed, a domain event should be published that is delivered to all currently connected clients so they can notify any users connected to their application.  If given application is offline, any received messages should be ignored.  Only messages should be delivered to connected clients when the message occurred.


## WorkQueue Exchange ##
## RPC Exchange ##
