# RabbitMQ
This tutorial provided code examples for the following types of exchange/queue configurations:

* Direct
* Topic
* WorkQueue
* Fanout
* RPC

The NetFusion.RabbitMQ plugin defines a message publisher that is invoked when a message is published.  When a is message sent, the publisher determines if there is an exchange associated with the type of message.  If an exchange is found, the publisher will send the message to the queue.  Once the message is sent to the exchange, RabbitMQ determines if the message meets the criteria of any of the queues defined for the exchange.  The message is then placed in all matching queues and delivered to subscribed consumers based on the type of queue.

## Updating WebApiHost
Complete the following to configure RabbitMQ support for the existing WebApiHost application.

### NuGet Packages

* Navigate to the StarterApp directory and add the following NuGet packages to the WebApiHost project:
* $ dotnet add ./src/Demo.Infrastructure/Demo.Infrastructure.csproj package NetFusion.RabbitMQ
* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.RabbitMQ

### Configuration

Before following the below exercises, add the following configuration to the WebApiHost appsettings.json file.  This configuration associates a name with a RabbitMQ broker.

Add the following configuration within the "netfusion" parent configuration. 

```JSON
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
```

Since the WebApiHost application will be declaring exchanges to which it will publish domain events, the RabbitMqMessagePublisher needs to be registered within the bootstrap configuration.  After the publisher is registered, it will be invoked when messages are published.  The implementation determines if there is an exchange meeting the criteria of the message, and if found, publishes the message to the exchange.  When the NetFusion.RabbitMQ plugin is added to the host application the plugin, as part of the bootstrap process, will create all needed exchanges on the broker.  If the host application is also acting as a message consumer, the plugin will subscribe each message handler to it associated queue.

```C#
	.WithConfig((MessagingConfig config) => {
        config.AddMessageEnricher<MachineNameEnricher>();
        config.AddMessagePublisher<RabbitMqMessagePublisher>();
})
```

### Messages

To make this example complete, the WebApi controller will publish a command to be handled by a port service component.  The port will handle the command and also publish a domain event to notify all message-bus subscribed consumers.  

Define the follow models within the Model directory of the Domain.Port project:

```C#
using System;
namespace Demo.Proxy.Models
{
    public class PurchaseItem
    {
		public DateTime PurchaseDate { get; set; }
		public decimal PurchasePrice { get; set; }
        public decimal ListPrice { get; set; }
		public string FirstName { get; set; }
		public string LastName { get; set; }
    }
}

namespace Demo.Proxy.Models
{
    public class AutoPurchase : PurchaseItem
    {
		public string Make { get; set; }
		public string Model { get; set; }
		public int Year { get; set; }
		public string Vin { get; set; } 
    }
}

using System;
namespace Demo.Proxy.Models
{
    public class HousePurchase : PurchaseItem
    {
		public int YearBuild { get; set; }
        public int LotNumber { get; set; }
        public int SquareFeet { get; set; }
        public string State { get; set; }
	}
}

namespace Demo.Proxy.Models
{
    public class SalesPerson
    {
		public string AgentNumber { get; set; }
		public string FirstName { get; set; }
        public string LastName { get; set; }
    }
}

namespace Demo.Proxy.Models
{
    public class OrderSubmission<TItem>
        where TItem : PurchaseItem
    {
        public SalesPerson SalesPerson { get; set; }
        public TItem Item { get; set; }
    }
}

using System;

namespace Demo.Proxy.Models
{
    public class OrderConfirmation
    {
        public string ConfirmationId { get; set; }
        public DateTime DateAvailable { get; set; }
        public string Message { get; set; }
    }
}

```

Define the command within the Command directory of the Demo.Port project:

```C#
using Demo.Proxy.Models;
using NetFusion.Domain.Messaging;

namespace Demo.Proxy.Commands
{
    public class PurchaseOrder<TItem> : Command<OrderConfirmation>
        where TItem : PurchaseItem
    {
        public string AgentNumber { get; }
        public string SoldByFirstName { get; }
        public string SoldByLastName { get; }
        public TItem Item { get; }

        public PurchaseOrder(SalesPerson soldBy, TItem item)
        {
            this.AgentNumber = soldBy.AgentNumber;
            this.SoldByLastName = soldBy.FirstName;
            this.SoldByLastName = soldBy.LastName;
            this.Item = item;
        }
    }
}
```

Define the following port to handle the publish command.  This port declares a message handlers that will be extended by the examples and will publish domain events to the service bus.  Place the following class definition in the Ports directory of the Demo.Infrastructure directory:

```C#
using System;
using System.Threading.Tasks;
using Demo.Domain.Events;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using NetFusion.Messaging;

namespace Demo.Infrastructure.Ports
{
    public class PurchasingPort : IMessageConsumer
    {
        private IMessagingService MessagingSrv { get; }

        public PurchasingPort(IMessagingService messagingSrv)
        {
            this.MessagingSrv = messagingSrv;
        }

        [InProcessHandler]
        public OrderConfirmation When(PurchaseOrder<HousePurchase> order)
        {
            return null;
        }

        [InProcessHandler]
        public OrderConfirmation When(PurchaseOrder<AutoPurchase> order)
        {
            return null;   
        }
    }
}
```

To invoke each of the examples via a HTTP request, add the following controller to the WebApiHost project:

```C#
using System.Threading.Tasks;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class PurchaseController
    {
        private IMessagingService MessagingSrv { get; }

        public PurchaseController(IMessagingService messagingSrv)
        {
            this.MessagingSrv = messagingSrv;
        }

        [HttpPost("house")]
        public Task<OrderConfirmation> PurchaseHouse([FromBody]OrderSubmission<HousePurchase> order)
        {
            var command = new PurchaseOrder<HousePurchase>(order.SalesPerson, order.Item);
            return MessagingSrv.PublishAsync(command);
        }

		[HttpPost("auto")]
		public Task<OrderConfirmation> PurchaseAuto([FromBody]OrderSubmission<HousePurchase> order)
		{
			var command = new PurchaseOrder<HousePurchase>(order.SalesPerson, order.Item);
			return MessagingSrv.PublishAsync(command);
		}
    }
}
```

## Consumer
Since this tutorial will be publishing domain events to queues to be handled by external consumers, there needs to be another process running that will subscribe to the queues.  This section provides the steps to create a new console application host that will act as the subscriber.  As each exchange is demonstrated below, the corresponding consumer code will also be provided.  Create a new console application as follows: 

* Navigate to the following directory:  StarterApp/src
* $ mkdir Consumer
* $ cd Consumer
* $ dotnet new console
* $ cd ../../
* $ dotnet sln add ./src/Consumer/Consumer.csproj
* $ dotnet sln list
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Common
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Base
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Bootstrap
* $ dotnet add ./src/Consumer/Consumer.scproj package NetFusion.Domain
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Domain.Messaging
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Messaging
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.RabbitMQ
* $ dotnet add ./src/Consumer/Consumer.csproj package Autofac.Extensions.DependencyInjection	

Next, create an appsettings.json file and add the following configuration:

```JSON
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  },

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

Bootstrap NetFusion by adding the AppContainerSetup class and updating the existing Program class. This bootstraps code is identical to what is used in a web application such as the WebApiHost project.  The only difference is the assembly pattern passed to the TypeResolver.

```C#
using NetFusion.Bootstrap.Configuration;
using NetFusion.Bootstrap.Container;

namespace Consumer
{
    public static class AppContainerSetup
	{
		public static void Bootstrap()
		{
			var typeResolver = new TypeResolver("Consumer");
		
			AppContainer.Create(typeResolver)
				.WithConfig((EnviromentConfig envConfig) => {
					envConfig.UseDefaultConfiguration();
				})
                        
				.Build()
				.Start();
		}
	}
}
```

```C#
using System;

namespace Consumer
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Waiting for Messages");
            Console.WriteLine("Press Ctrl-C to Quit");

			AppContainerSetup.Bootstrap();
        }
    }
}
```

Lastly, add the following manifest to indicate that the Consumer executable is a host:

```C#
using NetFusion.Bootstrap.Manifests;

namespace Consumer
{
	public class NostManifest : PluginManifestBase,
		IAppHostPluginManifest
	{
		public string PluginId => "8923894233423984";
		public string Name => "Example Message Consumer";
		public string Description => "Sample Consumer Application";
	}
}
```

Restore and build the consumer and verify that it executes.

## Direct Exchange
This example shows how to declare a direct exchange.  The route-key of the message is used to determine to which queues associated with the exchange the message should be published.  Queue definitions indicate which messages match their criteria by specifying a route-key value with the queue.  If the route-key of the message matches the route-key of the queue, the message is delivered to the queue.  When a message is delivered to the queue, it is sent round-robin to a subscribed consumer.

## Topic Exchange
A topic exchange is similar to a direct exchange but the route-key is defined as a period separated value.  Exchanges on a queue specify a period separated pattern used to determine if the message route-key matches.  If the message's route key matches, the message is delivered to the queue.  When a message is delivered to the queue, it is sent round-robin to a subscribed consumer.

## Fanout Exchange
A fanout exchange does not have an associated route-key and only a defined name.  When a message is sent to a fanout exchange, the message is placed within its associated queue.  When a message is delivered to the queue, it is sent to all subscribed consumers.  In addition, NetFusion allows a consumer to add a fanout exchange to any other type of defined queue.  When a fanout exchange is added to an existing queue, message are delivered route-robin as normal but all declared to all fanout associated queues.

## Work Queue Exchange
Work queues also deliver messages route-robin to all subscribed consumers.  Messages are delivered to all defined queues with a name matching the route-key of the message.  In this example, a command for a PurchaseOrder for a house will be published.  The command handler within the port will determine if difference between the purchase and list price is over or under a given value.  If the difference is over or under a given value, a domain event will be published to the message bus to a work queue with a name matching one of the following VericationType enumerated values:

* LowPriceVerification
* HighPriceVerification

Information associated with the sales associate and purchase will be added to the published domain event.  Complete the following to implement this example:

### Publisher

* Create a directory named Events within the Demo.Proxy project then add the following enumeration:

```C#
namespace Demo.Domain.Events
{
    public enum VerificationType
    {
        LowPriceVerification = 1,
        HighPriveVerification = 2
    }
}
```

Next, add the following domain event class declaration:

```C#
using NetFusion.Domain.Messaging;

namespace Demo.Domain.Events
{
    public class SaleVerification : DomainEvent
    {
        public string ConfirmationId { get; }
        public string SalesAgentId { get; }
        public decimal SalesPrice { get; }
        public decimal ListPrice { get; }
        public string Description { get; set; }

        public SaleVerification(
            VerificationType verificationType,
            string confirmationId,
            string salesAgentId,
            decimal salesPrice,
            decimal listPrice)
        {
            this.ConfirmationId = confirmationId;
            this.SalesAgentId = salesAgentId;
            this.SalesPrice = salesPrice;
            this.ListPrice = listPrice;

            this.SetRouteKey(verificationType.ToString());
        }
    }
}
```

Next, implement the message handler within port so it determines the difference between the purchase and list price and publishes an event using the string value of the VerificationType enumerated value.

```C#
using System;
using System.Threading.Tasks;
using Demo.Domain.Events;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using NetFusion.Messaging;

namespace Demo.Infrastructure.Ports
{
    public class PurchasingPort : IMessageConsumer
    {
        private const decimal PaidOverLimit = 50000;
        private const decimal PaidUnderLimit = 30000;

        private IMessagingService MessagingSrv { get; }

        public PurchasingPort(IMessagingService messagingSrv)
        {
            this.MessagingSrv = messagingSrv;
        }

        [InProcessHandler]
        public async Task<OrderConfirmation> When(PurchaseOrder<HousePurchase> order)
        {
            var confirm = new OrderConfirmation { 
                ConfirmationId = Guid.NewGuid().ToString(),
                DateAvailable = DateTime.UtcNow
            };

            await CheckPrice(confirm.ConfirmationId, 
                             order.AgentNumber, order.Item);

            return confirm;
        }

        [InProcessHandler]
        public OrderConfirmation When(PurchaseOrder<AutoPurchase> order)
        {
            return null;   
        }

        private Task CheckPrice(string confirmationId, 
                                       string salesAgentId,
                                       PurchaseItem item)
        {
            decimal priceDifference = item.PurchasePrice - item.ListPrice;
            VerificationType? verificationType = null;

            if (priceDifference >= PaidOverLimit)
            {
                verificationType = VerificationType.HighPriceVerification;
            } 
            else if(priceDifference <= PaidUnderLimit)
            {
                verificationType = VerificationType.LowPriceVerification;
            }

            if (verificationType.HasValue)
            {
                var verificationEvt = new SaleVerification(
                    verificationType.Value,
                    confirmationId,
                    salesAgentId,
                    item.PurchasePrice,
                    item.ListPrice);

                return MessagingSrv.PublishAsync(verificationEvt);
            }
            return Task.CompletedTask;
        }
    }
}
```

Publish a test message from PostMan and verify the the message is delivered to the corresponding queue.  Since the consumer has not been implemented yet, the message will remain in the queue.

![IMAGE](./img/rabbitmq/Tutorial-RabbitMQ_Admin-WorkQueue.png)

### Consumer

## RPC Exchange
An RPC exchange is different from the above exchanges.  For the above exchanges, a message is delivered to a queue asynchronously and waits for the next available consumer that can process the message.  After the message is delivered to the queue, the calling publisher resumes with it current processing.  However, for a RPC exchange, the message is delivered and the consumer and the calling publisher waits for a result.  NetFusion implements this by using a correlation Id value that is used to determine to which request the result corresponds.  When the consumer is processing the message, NetFusion allows the publisher to continue asynchronously and await for the future result.
 