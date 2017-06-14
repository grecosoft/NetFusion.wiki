# RabbitMQ - Tutorial

This tutorial provided code examples for the following types of exchange/queue configurations:

* Direct
* Topic
* WorkQueue
* Fanout
* RPC

The NetFusion.RabbitMQ plugin defines a message publisher that is invoked when a message is published.  When a message is sent, the publisher determines if there is an exchange associated with the type of message.  If an exchange is found, the publisher will send the message to the exchange.  Once the message is sent to the exchange, RabbitMQ determines if the message meets the criteria for any of the defined queues.  The message is then placed in all applicable queues and delivered to consumers based on the type of queue.

*Note that defining exchanges, publishing, and subscribing to message only requires a few lines of code.  The next two sections are lengthy and describe creating example commands, models, ports, domain events, and consumers to provide a comprehensive example.  These areas can be skipped if you already have an application.  However, review the required NuGet packages and host configurations.*

## Updating WebApiHost
Complete the following to configure RabbitMQ support for the existing WebApiHost application.

### NuGet Packages

* Navigate to the StarterApp directory and add the following NuGet packages:
* $ dotnet add ./src/Demo.Infrastructure/Demo.Infrastructure.csproj package NetFusion.RabbitMQ
* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.RabbitMQ

### Configuration

Before completing the below exercises, add the following configuration to the WebApiHost appsettings.json file.  This configuration associates a name with a RabbitMQ broker.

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

Since the WebApiHost application will be declaring exchanges and queues to publish domain events, the **RabbitMqMessagePublisher** needs to be registered within the bootstrap configuration.  After the publisher is registered, it will be invoked when messages are published.  The implementation determines if there is an exchange declared for the message's type.  When the NetFusion.RabbitMQ plugin is added to the host application, the plug-in as part of the bootstrap process, will create all needed exchanges and queues on the broker.  If the host application is also acting as a message consumer, the plug-in will subscribe each message handler to its associated queue.

```C#
	.WithConfig((MessagingConfig config) => {
        config.AddMessagePublisher<RabbitMqMessagePublisher>();
})
```

### Messages
To make this example complete, the WebApi controller will publish commands handled by port service components.  After handling the command, the port will publish a domain event to the message-bus.  

Define the following models within the "Model" directory of the Domain.Port project:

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
  public class OrderSubmission<TItem> where TItem : PurchaseItem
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

Define the command within the "Command" directory of the Demo.Port project:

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

Define the following port to handle the published commands.  This port declares message handlers that will be extended by the examples to publish domain events to the service bus.  Place the following class definition in the "Ports" directory of the Demo.Infrastructure directory:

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
        public Task<OrderConfirmation> PurchaseHouse(
        [FromBody]OrderSubmission<HousePurchase> order)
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
Since this tutorial will be publishing domain events, there needs to be another process running that will subscribe to the queues.  This section provides the steps for creating a console application host that will act as the subscriber.  As each exchange is demonstrated below, the corresponding consumer code will be provided.  Create a new console application as follows: 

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

Next, create an appsettings.json file containing following configuration:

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

Bootstrap NetFusion by adding the **AppContainerSetup** class and updating the existing Program class. This bootstrap code is identical to what is used in a web application such as the WebApiHost project.  The only difference is the assembly pattern passed to the TypeResolver.
Normally consumer service components will subscribe to exchanges.  However, to keep the consumer code brief, the services will be added directly to the host.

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
      public string PluginId => "{6028E8EA-641A-4109-8BBC-F4A77B01294A}";
      public string Name => "Example Message Consumer";
      public string Description => "Sample Consumer Application";
    }
}
```

Restore and build the consumer and verify its execution.

## Work Queue Exchange
Work queues deliver messages route-robin to all subscribed consumers.  Messages are delivered to the queue with a name matching the route-key of the message.  In this example, a **PurchaseOrder** command for a house will be published.  The command handler within the port will determine the difference between the purchase and list price.  If the difference is over or under a given value, a domain event will be published to the message bus work queue with a name matching one of the following **VericationType** enumerated values:

* LowPriceVerification
* HighPriceVerification

Information associated with the sales associate and purchase will be added to the published domain event.  Complete the following to implement this example:

### Publisher

* Create a directory named "Events" within the Demo.Domain project then add the following enumeration:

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
        VerificationType VerificationType { get; }
        public string Description { get; set; }

        public SaleVerification(
            VerificationType verificationType,
            string confirmationId,
            string salesAgentId,
            decimal salesPrice,
            decimal listPrice)
        {
        	  this.VerificationType = verificationType;
            this.ConfirmationId = confirmationId;
            this.SalesAgentId = salesAgentId;
            this.SalesPrice = salesPrice;
            this.ListPrice = listPrice;

            this.SetRouteKey(verificationType.ToString());
        }
    }
}
```

Implement the message handler within the port to determines the difference between the purchase and list price.  If the difference is over or under a given amount publish an event using the string value of the **VerificationType** enumerated value.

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

Since the consumer has not been implemented yet, the message will remain in the queue.
![IMAGE](./img/infrastructure/rabbitmq/tutorial/Admin-WorkQueue.png)

### Consumer
The following will subscribe the consumer to the created queues named after the **VerificationType** enumerated values.  The method for subscribing to an external message bus event is nearly identical to subscribing to an in-process message.  

By default, NetFusion publishes all messages serialized as JSON.  For internal hosts that are part of the same overall system, the domain events can be placed in the Proxy project and shared.  For this example, a domain event matching the structure of the domain event within the Demo.Domain project will be created in the consumer project.

Add the following class definition to the "Events" directory of the Consumer project.

```C#
using NetFusion.Domain.Messaging;

namespace Consumer
{
	public class SaleVerification : DomainEvent
	{
        public string ConfirmationId { get; set; }
        public string SalesAgentId { get; set; }
        public decimal SalesPrice { get; set; }
        public decimal ListPrice { get; set; }
		 public string Description { get; set; }
	}
}
```

Add the following service component a the "Services" directory of the Consumer project. 

```C#
using System;
using NetFusion.Common.Extensions;
using NetFusion.Domain.Messaging;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Consumers;

namespace Consumer.Services
{
    [Broker("StarterAppBroker")]
    public class PriceVerificationService : IMessageConsumer
    {
        [JoinQueue("HIGHPRICEVERIFICATION")]
        public void WhenHighPriceVerification(SaleVerification verification)
        {
            Console.WriteLine("High Price Verification");
            Console.WriteLine(verification.ToIndentedJson());

            verification.SetAcknowledged();
        }

		[JoinQueue("LOWPRICEVERIFICATION")]
		public void WhenLowPriceVerification(SaleVerification verification)
		{
            Console.WriteLine("Loe Price Verification");
            Console.WriteLine(verification.ToIndentedJson());

            verification.SetAcknowledged();
		}
    }
}
```

This service component will subscribe to the two queues published to by the WebApiHost application.  The subscription code is similar to an in-process consumer but uses a different set of attributes:

* The service component must implement the **IMessageConsumer** marker interface.
* The service component must be decorated with the **Broker** attribute specifying the name of the broker configured within the application's configuration.
* The message handler method subscribes to a Work Queue by specifying the **JoinQueue** attribute and the name of the queue.

If the consumer is able to successfully handle the received message, the ***SetAcknowledged*** method must be called on the passed message.  If not, the message remains in the queue and will be sent to another subscribed consumer.  

The above two subscriptions subscribe to the queues by joining and therefore will be invoked round-robin when multiple consumers are being executed.  This can be tested by running multiple Consumer instances.


Publish a test message from PostMan and verify the the message is delivered to the corresponding queue.  Both the web WebAppHost and the Consumer applications need to be started. 

The following will publish a message to the High Price Verification queue:

![IMAGE](./img/infrastructure/rabbitmq/tutorial/WorkQueueHighPriceVerification.png)

The following will publish a message to the Low price Verification queue:

![IMAGE](./img/infrastructure/rabbitmq/tutorial/WorkQueueLowPriceVerification.png)


## Direct Exchange
This example shows how to declare a direct exchange.  The route-key of the message is used to determine the queues, associated with the exchange, the message should be published.  Queue definitions indicate which messages match their criteria by specifying one or more route-key values.  If the route-key of the message matches a route-key of the queue, the message is delivered to the queue.  When a message is delivered to the queue, it is sent round-robin to subscribed consumers.  This might seem to be the same as a WorkQueue but these are the differences:

* A WorkQueue technically does not have an exchange.  The message is delivered directly to the queue.
* For a WorkQueue if a message is published having a route-key not matching a queue an exception is raised.
* If a message is published to a direct exchange and the route-key of the message does not match a route-key of any defined queue, the message is simply discarded.
* When declaring a direct exchange, you can bind multiple queues to the exchange.  Each bound queue specifics route-keys indicating the messages it should receive.

### Publisher
This example will define an exchange having queues associated with different regions of the United States.  This example also shows how to store the route-keys external to the exchange definition.  

An exchange will be defined so when a message is published with its route-key equal to the state of the sold house, it will be routed to either the NorthEast or SouthEast queues.  The exchange will be named PropertySalesTax and the domain event will be named FilePropertyTax.

Add the following domain-event class definition to the Events directory of the Demo.Domain project:

```C#
using NetFusion.Domain.Messaging;

namespace Demo.Domain.Events
{
    public class FilePropertyTax : DomainEvent
    {
		public string ConfirmationId { get; }
      public string State { get; }
   		public decimal SalesPrice { get; }
		  public decimal ListPrice { get; }

    public FilePropertyTax(
      string confirmationId,
      string state,
      decimal salesPrice,
      decimal listPrice)
      {
          this.ConfirmationId = confirmationId;
          this.State = state;
          this.SalesPrice = salesPrice;
          this.ListPrice = listPrice;
      
          this.SetRouteKey(state);
      }
  }
}
```

Also add the following exchange definition to the Demo.Infrastructure Exchanges directory:

```C#
using Demo.Domain.Events;
using NetFusion.RabbitMQ.Exchanges;

namespace Demo.Infrastructure.Exchanges
{
    public class PropertyTaxExchange : DirectExchange<FilePropertyTax>
    {
        protected override void OnDeclareExchange()
        {
          Settings.BrokerName = "StarterAppBroker";
          Settings.ExchangeName = "PropertyTaxExchange";

          QueueDeclare("NorthEast", config => {
              config.RouteKeys = new [] {"CT"};
          });
          
          QueueDeclare("SouthEast", config => {
          	config.RouteKeys = new[] { "GA", "FL" };
          });
        }
    }
}
```

The route-keys (in this case state abbreviations) for the NorthEast queue will be stored in the application's configuration and will override those specified within code.  Update the RabbitMQ configuration within the WebApiHost project to be the following:

```JSON
"rabbitMQ": {
  "connections": [
    {
      "BrokerName": "StarterAppBroker",
      "HostName": "localhost",
      "UserName": "papillon",
      "Password": "bestdog",
  
      "QueueProperties": [
        {
          "QueueName": "NorthEast",
          "RouteKeys": [ "CT", "MA", "ME", "VT", "NH"]
        }
      ]
    }
  ]
}
```

Update the **PurchasingPort** class within the Demo.Infrastructure to publish an instance of the **FilePropertyTask** domain event:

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

            await FilePropertyTaxes(confirm.ConfirmationId, order.Item);

            return confirm;
        }

        private Task FilePropertyTaxes(string confirmationId, HousePurchase item)
        {
            var fileTaxesEvt = new FilePropertyTax(
                confirmationId, 
                item.State, 
                item.PurchasePrice,
                item.ListPrice);

            return MessagingSrv.PublishAsync(fileTaxesEvt);
        }
    }
}
```

### Consumer
The consumer will be updated to subscribe to the NorthEast queue.  The consumer's event handler will be invoked when a message is published for a state in the North East.  Add the following domain event to the "Events" directory of the Consumer project:

```C#
using NetFusion.Domain.Messaging;

namespace Consumer.Events
{
  public class FilePropertyTax : DomainEvent
  {
    public string ConfirmationId { get; set; }
    public string State { get; set; }
    public decimal SalesPrice { get; set; }
    public decimal ListPrice { get; set; }
  }
}
```

Next add the following message handler to join the NorthEast queue:

```C#
using System;
using Consumer.Events;
using NetFusion.Common.Extensions;
using NetFusion.Domain.Messaging;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Consumers;

namespace Consumer.Services
{
    [Broker("StarterAppBroker")]
    public class PropertyTaxService : IMessageConsumer
    {
        [JoinQueue("NorthEast", "PropertyTaxExchange")]
        public void WhenNortEastTaxes(FilePropertyTax propertyTax)
        {
            Console.WriteLine("File Property Taxes-North East");
            Console.WriteLine(propertyTax.ToIndentedJson());

            propertyTax.SetAcknowledged();
        }

        [AddQueue("NorthWest", "PropertyTaxExchange", IsDurable = true, IsNoAck = false, IsExclusive = false)]
        public void WhenNorthWestTaxes(FilePropertyTax propertyTax)
        {
          Console.WriteLine("File Property Taxes-North West");
          Console.WriteLine(propertyTax.ToIndentedJson());
          
          propertyTax.SetAcknowledged();
        }
    }
}
```

Often the publisher will be the application responsible for defining the queues and the route-keys corresponding to each queue.  However there will be cases where a given consumer would like to create a queue associated with a specific route-key.  This example will show the consumer creating a new queue on the exchange named NorthWest to which it will subscribe.  This can be used when the publisher does not know the requirements for every possible consumer.  The subscribing method can be seen in the code above.  The states (route-keys) associated with the NorthWest queue are also stored in the application's configuration file as follows:

```JSON
"rabbitMQ": {
    "connections": [
      {
        "BrokerName": "StarterAppBroker",
        "HostName": "localhost",
        "UserName": "papillon",
        "Password": "bestdog",

        "QueueProperties": [
          {
            "QueueName": "NorthWest",
            "RouteKeys": [ "CA", "WA" ]
          }
        ]
      }
    ]
  }
```

The following will publish a message to the North East queue:

![IMAGE](./img/infrastructure/rabbitmq/tutorial/DirectNorthEast.png)

The following will publish a message to the North West queue:

![IMAGE](./img/infrastructure/rabbitmq/tutorial/DirectNorthWest.png)

## Topic Exchange
A topic exchange is similar to a direct exchange but the route-key is defined as a period separated value.  Queues defined on the exchange specify a period separated patterns used to determine if a message's route-key matches.  If the message's route key matches the queue's pattern, the message is delivered to the queue.  When a message is delivered to the queue, it is sent round-robin to subscribed consumers.  A queue can specify one or more route-key value pattern.

### Publisher
This example will publish a domain event with a period separate value containing values associated with an automobile sale.  The route-key specified on the message by the publisher will consist of the following:  

- make.model.year

First declare the following domain event within the "Events" directory of the Demo.Infrastructure project:

```C#
using NetFusion.Domain.Messaging;

namespace Demo.Domain.Events
{
    public class AutoSales : DomainEvent
    {
        public string Make { get; }
        public string Model { get; }
        public string Vin { get; }
        public int Year { get; }

        public AutoSales(
            string make,
            string model,
            string vin,
            int year)
        {
            this.Make = make;
            this.Model = model;
            this.Vin = vin;
            this.Year = year;

            this.SetRouteKey(make, model, year);
        }
    }
}
```

Declare the following Topic exchange within the Exchanges directory of the Domain.Infrastructure project:

```C#
using Demo.Domain.Events;
using NetFusion.RabbitMQ.Exchanges;

namespace Demo.Infrastructure.Exchanges
{
    public class AutoSalesExchange : TopicExchange<AutoSales>
    {
        protected override void OnDeclareExchange()
        {
            Settings.BrokerName = "StarterAppBroker";
            Settings.ExchangeName = "AutoSalesExchange";

            QueueDeclare("VW_SALES", config => {
                config.RouteKeys = new[] 
                { 
                    "VW.*.2017",
                    "AUDI.A4.2017",
                    "PORSCHE.*.*"
                };
            });

            QueueDeclare("TOYOTA_SALES", config => {
                config.RouteKeys = new[] {
	                "TOYOTA.*.2017",
	                "LEXUS.*.*"
                };
            });
        }
    }
}
```

Update the **PurchasingPort** to contain the following method.  This method will publish an AutoSales domain event with the route-key value specified above.

```C#
[InProcessHandler]
public async Task<OrderConfirmation> When(PurchaseOrder<AutoPurchase> order)
{
    var autoSale = new AutoSales(
        order.Item.Model,
        order.Item.Model,
        order.Item.Vin,
        order.Item.Year);

    await MessagingSrv.PublishAsync(autoSale);

    return new OrderConfirmation
    {
        ConfirmationId = Guid.NewGuid().ToString(),
        DateAvailable = DateTime.Now.AddDays(2),
        Message = order.GetRouteKey()
    };
}
```

Build and run the WebApiHost application and post a test message using PostMan to validate the proper routing of messages.  Since the consumer's subscription to the queue has not yet been added, the following shows the message waiting in the queue.

![IMAGE](./img/infrastructure/rabbitmq/tutorial/Admin-Topic.png)

### Consumer
A service will be added to the consumer application that will subscribe to these two queues.  Add the following event and service to the Consumer project.  

```C#
using NetFusion.Domain.Messaging;

namespace Consumer
{
	public class AutoSales : DomainEvent
	{
        public string Make { get; set; }
        public string Model { get; set; }
        public string Vin { get; set; }
        public int Year { get; set; }
	}
}
```

```C#
using System;
using NetFusion.Common.Extensions;
using NetFusion.Domain.Messaging;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Consumers;

namespace Consumer.Services
{
    [Broker("StarterAppBroker")]
    public class AutoSalesService : IMessageConsumer
    {
        [JoinQueue("VW_SALES", "AutoSalesExchange")]
        public void WhenVolkswagenSale(AutoSales autoSale)
        {
          Console.WriteLine("VW Auto Sales");
          Console.WriteLine(autoSale.ToIndentedJson());

          autoSale.SetAcknowledged();
        }

        [JoinQueue("TOYOTA_SALES", "AutoSalesExchange")]
        public void WhenToyotaSale(AutoSales autoSale)
        {
          Console.WriteLine("Toyota Auto Sales");
          Console.WriteLine(autoSale.ToIndentedJson());

          autoSale.SetAcknowledged();   
        }
    }
}
```

After the consumer is built and executed, the message will be removed from the queue.

The following shows publishing a message that will be delivered to the VW_SALES queue:


![IMAGE](./img/infrastructure/rabbitmq/tutorial/TopicVW.png)


The following shows publishing a message that will be delivered to the TOYOTA_SALES queue:

![IMAGE](./img/infrastructure/rabbitmq/tutorial/TopicToyota.png)


The Consumer can also add additional queues as needed.  For example, add the following method to the AutoSalesService:

```C#
[AddQueue("GM_SALES", "AutoSalesExchange", IsDurable = true, IsNoAck = false, IsExclusive = false)]
public void WhenChevy(AutoSales autoSale)
{
	Console.WriteLine("GM Auto Sales");
	Console.WriteLine(autoSale.ToIndentedJson());

	autoSale.SetAcknowledged();
}
```

Also add the following to the Consumer project's configuration file to define the route-keys external to the code:

```C#
"rabbitMQ": {
  "connections": [
    {
      "BrokerName": "StarterAppBroker",
      "HostName": "localhost",
      "UserName": "papillon",
      "Password": "bestdog",
  
      "QueueProperties": [
        {
          "QueueName": "GM_SALES",
          "RouteKeys": ["CHEVY.*.*", "BUICK.*.2017"]
        }
      ]
    }
  ]
}
```

The following shows publishing a message that will be delivered to the GM_SALES queue:

![IMAGE](./img/infrastructure/rabbitmq/tutorial/TopicGM.png)

## Fanout Exchange
A fanout queue is typically used when a consumer wants to be notified of all new events after connecting to the message bus.  The consumer will not be delivered messages posted while off-line.  When a message is published to this type of exchange, all connected consumers are delivered the message.  This is different from all other exchange types where messages are delivered round-robin. 

The other exchange types are usually configured to be durable so messages are guaranteed to be processed by one consumer.  A fanout exchange can be used in addition to one of these durable exchanges to send related notifications.

### Publisher
This example will declare a fanout exchange for the SalesVerification domain event declared in a prior example.  The domain event will be sent to the message bus if the VerificationType is determined to have a value of HighPriceValidation.  This message could be used to notify connected users that such a domain event has occurred.  The application would have delivered the associated message via a durable exchange for processing.

Create the following exchange within the Domo.Infrastructure directory:

```C#
using Demo.Domain.Events;
using NetFusion.RabbitMQ.Exchanges;

namespace Demo.Infrastructure.Exchanges
{
    public class PriceOverageDetected : FanoutExchange<SaleVerification>
    {
        protected override void OnDeclareExchange()
        {
          Settings.BrokerName = "StarterAppBroker";
          Settings.ExchangeName = "PriceOverageNotification";
        }

        protected override bool Matches(SaleVerification message)
        {
            return message.VerificationType == VerificationType.HighPriceVerification;
        }
    }
}
```

Since the **SalesVerification** domain event is already being published and the check to determine if the message should be send to the exchange is coded directly within the exchange definition, no additional changed are required.

### Consumer
Add a service to the Consumer project called **NotificationService**:

```C#
using System;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.RabbitMQ.Consumers;

namespace Consumer.Services
{
  [Broker("StarterAppBroker")]
  public class NotificationService : IMessageConsumer
  {
    [AddFanoutQueue("PriceOverageNotification")]
    public void WhenPriceOverageNotification(SaleVerification verification)
    {
      Console.WriteLine("Price Overage Notification");
      Console.WriteLine(verification.ToIndentedJson());
    }
  }
}
```

The following shows a message being delivered to the above fanout exchange:

![IMAGE](./img/infrastructure/rabbitmq/tutorial/Fanout.png)

Note that in the input that both consoles running the consumer application received the Price Over Notification but only one received the corresponding High Price Verification.


## RPC Exchange
An RPC exchange is different from the above exchanges.  For the above exchanges, a message is delivered to a queue asynchronously and does not wait for the message to be processed by the next available consumer.  After the message is delivered to the queue, the calling publisher resumes with it current processing.

However, for a RPC exchange, the message is delivered to the consumer and the calling publisher waits a result.  NetFusion implements this by using a correlation Id value that is used to determine to which request the result corresponds.  When the consumer is processing the message, NetFusion allows the publisher to continue asynchronously and await for the future result.

### Publisher
This example will publish an instance of the **PurchaseOrder** commands for a given auto sale and await an **OrderConfirmation** response from the consumer.

The publisher defines within its configuration the a key name associated with the consumer's queue to which RPC style messages should be published.  The configured key name is specified on the command using an attribute.  When the command is published, it will be delivered to the consumer's queue.  Multiple command types can be published to the same consumer queue so only one configuration is needed. However, multiple consumer queues can be created if different types of commands should be separated.

Add the following configuration to the appsettings.config of the WebApiHost project:

```JSON
"RpcConsumers": [
  {
    "RequestQueueKey": "SalesPricing",
    "RequestQueueName": "SalesRequestQueue",
    "CancelRequestAfterMs": 10000
  }
]
```

Next, add the following command and model to the Demo.Proxy project:

```C#
[RpcCommand("StarterAppBroker", "SalesPricing", nameof(GetSalesPrice))]
public class GetSalesPrice : Command<SalesPrice>
{
    public string Make { get; set; }
    public string Model { get; set; }
    public decimal ListPrice { get; set; }
}

public class SalesPrice
{
    public decimal DiscountPrice { get; set; }
    public string Message { get; set; }
}
```

Lastly, publish an instance of the command by adding the following method to the **PurchaseController**:

```C#
[HttpGet("auto/make/{make}/{model}/{listPrice}")]
public Task<SalesPrice> GetSalesPrice(string make, string model, decimal listPrice)
{
    var salesPrice = new GetSalesPrice(make, model, listPrice);
    return MessagingSrv.PublishAsync(salesPrice);
}
```

### Consumer
The consumer defines an exchange/queue where it will receive RPC style requests.  A single queue can receive messages for several types of commands.  Add the following Exchange to the Consumer project's "Exchanges" directory:

```C#
using NetFusion.RabbitMQ.Exchanges;

namespace Consumer.Exchanges
{
    public class SalesRequestExchange : RpcExchange
    {
        protected override void OnDeclareExchange()
        {
          Settings.BrokerName = "StarterAppBroker";

          QueueDeclare("SalesRequestQueue");
        }
    }
}
```

The consumer's message handler is identical to an in-process message handler.  Add the following service to the Consumer project:

```C#
public class PricingService : IMessageConsumer
{
    [InProcessHandler]
    public SalesPrice WhenSalesPriceLookup(GetSalesPrice lookup)
    {
        return new SalesPrice
        {
            DiscountPrice = lookup.ListPrice - 5000,
            Message = $"{lookup.Make}-{lookup.Model}"
        };   
    }
}
```
 
The **GetSalesPrice** type in the above code is a type similar to the publisher's command type.  If the publisher and consumer are part of the same application, they can be defined within the proxy project and shared.  This example has the consumer decoupled from the publisher and defines a command with a similar structure as the publisher.  Different types with the same structure can be defined when a typeless serialization such as JSON is used.  The publisher and consumer types are associated by the "externalTypeName" value of the RpcCommand attributes specified on both type.

```C#
using NetFusion.Domain.Messaging;

namespace Consumer.Commands
{
    [RpcCommand(nameof(GetSalesPrice))]
    public class GetSalesPrice : Command<SalesPrice>
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public decimal ListPrice { get; set; }
    }
}

public class SalesPrice
{
    public decimal DiscountPrice { get; set; }
    public string Message { get; set; }
}
```

The following shows an example of publish a RPC style message response:

![IMAGE](./img/infrastructure/rabbitmq/tutorial/RPC.png)


