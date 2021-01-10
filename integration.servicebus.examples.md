# Azure Service Bus Plugin Examples

The following sections provide examples of the various supported messaging patterns.  After completing the Setup instructions, code is added to the Publishing and Subscribing hosts.  Based on a service's needs, it can be either publisher, subscriber, or both.  Also, based on the messaging pattern, a publishing service will often subscribe to response queues.  

Microservices declare the Topics and Queue to which messages should be dispatched by deriving a class, for each Service Bus namespace, from the *NamespaceRegistryBase* class.  The derived implementation then overrides the base *OnDefineNamespace* method to define the queues and topics to be created.  Add the following class to the Demo.Infra project referenced by the *Demo.WebApp* service host:

``` c#
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Infra
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo") { }

        protected override void OnDefineNamespace()
        {
            
        }
    }
}
```

Likewise, add the following class to the *Demo.Subscriber* project:

``` C#
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Subscriber
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo") { }

        protected override void OnDefineNamespace()
        {
            
        }
    }
}
```

### Commands

Message patterns where Commands are sent to Queues, are based on a message exchange agreement between the Subscriber and the Publisher.  The subscriber defines the queue to which other Microservices send commands for the execution of business logic.  In this case, the subscriber defines the queue and also subscribes to process the received commands.  Commands are used to request an action, implemented by another Microservice, to be executed and may or may not have a response.  Since the subscriber declares the queue and is the service responsible for processing the command, it is also responsible for defining the structure of the command.  The command, created by the publishing Microservice, will be populated with all the information required by the subscribing service.  Command processing is based on the Competing-Consumer dispatch pattern where only one subscribing Microservice is delivered the command message for processing.  

### Domain-Events

Domain-Events are used to notify other Subscribing Microservices of the occurrence of an event happening within another Publishing service.  The content of domain-events are defined by the publishing service and dispatched to Topics.  Microservices subscribe to topics when business logic, specific to their service, must be executed when the event occurs in another service. Unlike sending commands, the publisher does not have knowlege of all the subscribing Microservices.  The subscriptions to topics can change over time as new Microservices, interested in the event, are developed and deployed.  Also, when a domain-event is dispatched to a topic, all subscribing Microservices are sent a copy of the message.

### Message Structure

Commands often contain more information than Domain-Events since they must convey the information required for the Subscribing service to process the requested action.  The data within the command is usually stored by the Microservice responsible for processing the command.   On the other hand, domain-events most often contain less data since a summary of what occurred is provided within the event's data. Microservices subscribing to domain-events usually process the event by storing or updating related entities.  

## Messaging Pattern Examples

The following sub sections provide examples of each support Messaging Pattern.  Before starting, open two shells pointing to the following directories for where the Publisher and Subscriber applications will be executed:

``` bash
NetFusion/examples/Demo/src/Demo.WebApi
NetFusion/examples/Demo/src/Demo.Subscriber
```

### Scenario: Command Sent to Queue with no needed Response

This example shows sending a Command to a Subscriber defined queue where the Publishing service does not expect a response.  After the message is sent to Azure Service Bus, the call will not return until the message is committed to durable storage.  The example defines a command named *IssueMembershipCard* representing a command sent to a Microservice responsible for mailing new cards to customers.  

#### <u>Subscribing Service</u> (Demo.Subscriber)

The Subscriber will define the Command and Queue for the business need it chooses to provide to other Publishing application services.  Within the Commands directory of the *Demo.Subscriber,* create the follow class representing the command other Microservices should send:

``` C#
using System;
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Commands
{
    public class IssueMembershipCard : Command
    {
        public string CustomerId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Address { get; set; }
        public DateTime ExpirationDate { get; set; }
    }
}
```

After defining the command, a Queue will be defined on which the Command will be received.  Update the NamespaceRegistry class defined above to reflect the following:

``` C#
using Demo.Subscriber.Commands;
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Subscriber
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo") { }

        protected override void OnDefineNamespace()
        {
            CreateQueue<IssueMembershipCard>("card-issuance");
        }
    }
}
```

A call to the *CreateQueue* method was added to the *OnDefineNamespace* method override.  The *CreateQueue* method takes as a generic parameter the command type associated with the queue and the name of the queue to be created as an argument.  Note the the constructor called on the base class is passed the namespace in which the queue should be created.  The specified namespace must match what is specified within the application settings file.

 The last step is to subscribe a method to be called when a command arrives on the queue.  Define the following class within the *Demo.Subscriber* project:

``` C#
using System;
using Demo.Subscriber.Commands;
using NetFusion.Azure.ServiceBus.Subscriber;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;

namespace Demo.Subscriber
{
    public class MembershipProcessing : IMessageConsumer
    {
        [QueueSubscription("netfusion-demo", "card-issuance")]
        public void OnNewMembership(IssueMembershipCard command)
        {
            Console.WriteLine(command.ToIndentedJson());
        }
    }
}
```

The message handler method is decorated with the *QueueSubscription* attribute and is passed the names of the namespace and queue to which the method should be subscribed. As the application starts, the Plugin executes and determines that a queue named *card-issuance* should be created within the *netfusion-demo* namespace.  Also, the Plugin detects all *QueueSubscription* decorated handler methods and subscribes them to the queue to be called when a command is sent to the corresponding queue.

Next, execute the following command to run the Demo.Subscriber application at the command line:

``` bash
NetFusion/examples/Demo/src/Demo.Subscriber dotnet run
```

The following shows that after the service starts, the Queue has been created and listed within the Azure portal:

![IMAGE](./img/servicebus/created-queue.png)

#### <u>Publishing Service</u> (Demo.WebApi)

The following will add the code required to the publishing service required to send a Command to the defined Queue.  First, define a command with the same serialization structure as expected by the service defining and processing the queue.  Add the following class to the is location:

NetFusion/examples/Demo/src/Components/Demo.Domain/Commands

``` C#
using System;
using NetFusion.Messaging.Types;

namespace Demo.Domain.Commands
{
    public class IssueMembershipCard : Command
    {
        public string CustomerId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Address { get; set; }
        public DateTime ExpirationDate { get; set; }
    }
}
```

Next, add the follow code to the already defined NamespaceRegistery class defined within the *Demo.Infra* project:

``` C#
using Demo.Domain.Commands;
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Infra
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo") { }

        protected override void OnDefineNamespace()
        {
            RouteToQueue<IssueMembershipCard>("card-issuance");
        }
    }
}
```

The above instructs the Plugin to dispatch the command of type *IssueMembershipCard* to the *card-issuance* queue when sent.  The call to the base class constructor indicates that all configurations within this class correspond to the *netfusion-demo* namespace.

The only remaining step is to inject the *IMessagingSerivce* into the application component responsible form sending the command.  This example will send the command directly from an example WebApi controller.  Define the following class with:

NetFusion/examples/Demo/src/Demo.WebApi/Controllers

``` C#
using System.Threading.Tasks;
using Demo.Domain.Commands;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class ServiceBusController : ControllerBase
    {
        private readonly IMessagingService _messaging;
        
        public ServiceBusController(IMessagingService messaging)
        {
            _messaging = messaging;
        }

        public async Task<IActionResult> CommandWithNoResponse(IssueMembershipCard command)
        {
            await _messaging.SendAsync(command);
            return Ok("Command Sent");
        }
    }
}
```

The communication between the Publishing and Subscribing Microservices can be tested by publishing a message to the above controller method.  Before posting a messaged, start the publishing and subscriber services by typing dotnet run in the following directories:

``` batch
NetFusion/examples/Demo/src/Demo.WebApi
NetFusion/examples/Demo/src/Demo.Subscriber
```

Next, using a HTTP client tool post a message matching the serialization structure of the command:

![IMAGE](./img/servicebus/scenario-1.png)

**Note**:  Try running a second instance of the Demo.Subscriber application and notice how sent commands are delivered round-robin between the two services.

### Scenario: Command Sent to Queue with Future Correlated Response

This scenario is the same as the prior except the Publishing service expects a Response to the Command to be delivered on another queue.  The response my happen near instantly or sometime in the near future.  The key here is that the Publishing services is not awaiting the response within the current HTTP request.  Since this example is similar to the prior, less detailed instructions will be provided outside of what is specific to this scenario.

#### <u>Subscribing Service</u> (Demo.Subscriber)

Create the following command and response files within the following directory:

NetFusion/examples/Demo/src/Demo.Subscriber/Commands

``` C#
using System;
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Commands
{
    public class UpdateCarFaxReport : Command<CarFaxUpdateResult>
    {
        public string Vin { get; set; }
        public DateTime DateOfService { get; set; }
        public string Service { get; set; }
        public int NumberOfOwners { get; set; }
        public bool IsTotalLoss { get; set; }
        public int Miles { get; set; }
    }
}
```

``` C#
namespace Demo.Subscriber.Commands
{
    public class CarFaxUpdateResult
    {
        public string ReportId { get; set; }
        public string ReportUrl { get; set; }
        public string ResultStatus { get; set; }
    }
}
```

Next, updated the NamespaceRegistry to create a Queue on which the command will be received:

``` C#
using Demo.Subscriber.Commands;
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Subscriber
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo")
        {
            
        }

        protected override void OnDefineNamespace()
        {
            CreateQueue<IssueMembershipCard>("card-issuance");
            CreateQueue<UpdateCarFaxReport>("car-fax-report");
        }
    }
}
```

As before, subscribe a local C# method to be invoked when a message arrives on the queue.  Add a file containing the following class:

``` C#
using System;
using Demo.Subscriber.Commands;
using NetFusion.Azure.ServiceBus.Subscriber;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;

namespace Demo.Subscriber
{
    public class AutoProcessing : IMessageConsumer
    {
        [QueueSubscription("netfusion-demo", "car-fax-report")]
        public CarFaxUpdateResult OnUpdateReport(UpdateCarFaxReport command)
        {
            Console.WriteLine(command.ToIndentedJson());

            var reportId = Guid.NewGuid().ToString();
            
            return new CarFaxUpdateResult
            {
                ReportId = reportId,
                ReportUrl = $"http://www.carfax.com/reports/{reportId}",
                ResultStatus = "Completed"
            };
        }
    }
}
```

In terms of the Subscriber, the code is identical to the prior scenario with the exception that the Command has an associated response type and the command handler method now returns a response.  If you run the Demo.Subscriber service you will see the new car-fax-report queue listed within the Azure portal.

![IMAGE](./img/servicebus/scenario2-queue.png)

#### <u>Publishing Service</u> (Demo.WebApi)

The Publishing service is also nearly identical of the prior example with the following exceptions:

- A reply queue must be specified on which the response to the command can be received.
- A C# method subscribed to the reply queue.

Define the following two class files within the Demo.Infra/Commands directory having the same serialization format as those used by the subscriber:

``` C#
using System;
using NetFusion.Messaging.Types;

namespace Demo.Domain.Commands
{
    public class UpdateCarFaxReport : Command
    {
        public string Vin { get; set; }
        public DateTime DateOfService { get; set; }
        public string Service { get; set; }
        public int NumberOfOwners { get; set; }
        public bool IsTotalLoss { get; set; }
        public int Miles { get; set; }
    }
}

using NetFusion.Messaging.Types;

namespace Demo.Domain.Commands
{
    public class CarFaxUpdateResult : Message
    {
        public string ReportId { get; set; }
        public string ReportUrl { get; set; }
        public string ResultStatus { get; set; }
    }
}
```

Notice how the Publisher defines the command aa not have an associated repost time and that the CarFaxUpdateResult derives from Message.  While not a strict requirement of the implementation, this show how the original command is does not have an immediately expected response.

Next, update the NamespaceRegistry class to contain the following:

``` C#
using Demo.Domain.Commands;
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Infra
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo") { }

        protected override void OnDefineNamespace()
        {
            RouteToQueue<IssueMembershipCard>("card-issuance");
            
            RouteToQueue<UpdateCarFaxReport>("car-fax-report", queue =>
            {
                queue.ReplyToQueueName = "car-fax-updates";
            });
            
            CreateResponseQueue<CarFaxUpdateResult>("car-fax-updates");
        }
    }
}
```

The above specifies when a *UpdateCarFaxReport* command is sent, it should be delivered to the *car-fax-report* queue.  In addition, after the Subscribing service completes updated the report, the Publishing service expects a correlated response send to the *car-fax-updates queue.  The last additional step, not needed in the prior scenario, is to subscribe a local C# method to the response queue by adding the following class to the location:

NetFusion/examples/Demo/src/Components/Demo.App/Handlers

``` C#
using System;
using Demo.Domain.Commands;
using NetFusion.Azure.ServiceBus.Subscriber;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;

namespace Demo.App.Handlers
{
    public class CarFaxResponsesHandler : IMessageConsumer
    {
        [QueueSubscription("netfusion-demo", "car-fax-updates")]
        public void OnCarFaxUpdated(CarFaxUpdateResult result)
        {
            Console.Write(result.ToIndentedJson());
        }
    }
}
```

When the Plugin Bootstraps in each of the Microserivces, the subscriber's queue is created and bound to the local C# method.  When the subscriber handles the command and the response is returned from the local handler method, it is determined that the received command message expects a response.  The plugin will automatically deliver the response to the specified reply queue to which the originating publisher service subscribes.  The following shows that reply queue that was created:

![IMAGE](./img/servicebus/scenario2-reply-queue.png)

Lastly, add a WebApi controller method to send the command so it can be tested.  Add the following method to the controller named *ServiceBusController* created in the last example.

``` C#
[HttpPost("command/with-response")]
public async Task<IActionResult> CommandWithResponse(UpdateCarFaxReport command)
{
  await _messaging.SendAsync(command);
  return Ok("Command Sent");
}
```

Next, test this message integration pattern by first running both the publishing and subscribing services as done in the last scenario and post the following:

![IMAGE](./img/servicebus/scenario2-test.png)

Notes:  Since the communication is completely asynchronous, the publishing and subscribing service need to be running at the same time.  This can be tested by completing the following after stopping both services running at the command line:

* Start only the Publishing service
* Post command by sending a Post to the WebApi Controller
* Stop the Publishing service
* Start the Subscribing service and notice how the command is processed
* Lastly, restart the Publishing service and notice how the response is received and processed

Also notice how the MessageId and CorrelationId values are the same on the reply messages.  These two properties can be used by the publishing service to correlate the prior sent command to the later received response.

### Scenario: Command Sent to Queue with Immediate Correlated Response (RPC)

This messaging pattern is not directly support by Azure Service Bus.  This example is almost identical to the prior example, however, the reply to the sent command is returned while the publisher awaits a response on a reply queue.  The pattern is implemented as follows:

- The Subscriber service defines queues on which it will receive RPC commands.  
- Unlike the other messaging patterns, multiple RPC commands can be received on the same queue.  This provides for efficient use of queues since by the very nature of RPC commands they are short lived.  To distinguish the message within the queue, and associate it with with a specific subscribing service message handler, the command has an associated Message Namespace.  
- The Publisher for each RPC queue to which it sends messages, the Plugin automatically creates a corresponding reply queue.  These queues are marked as being auto-deleted so they are automatically cleaned up once a Microserivces terminates.
- When running within a Microservice architecture, multiple instances of the same service will be executing.  Therefore, the RPC reply queue is created unique to each running instance.  
- Also having multiple Subscribing Microserivces running allows for RPC commands to be distributed over the running instances since all subscribers process the same queue.

#### <u>Subscribing Service</u> (Demo.Subscriber)

Define the following RPC based command and response type within the Demo.Subscriber/Commands directory:

``` C#
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Commands
{
    [MessageNamespace("demo.examples.cal.range")]
    public class CalculateRange : Command<ValueRange>
    {
        public int[] Values { get; set; }
    }
}
```

``` C#
namespace Demo.Subscriber.Commands
{
    public class CarFaxUpdateResult
    {
        public string ReportId { get; set; }
        public string ReportUrl { get; set; }
        public string ResultStatus { get; set; }
    }
}
```

Notice how the command is decorated with the MessageNamespace attribute used to identify the command's namespace.

Next, update the NamespaceRegistry class to specify that a queue named *BizCalculations* should be created to receive RPC based commands as follows:

``` C#
using Demo.Subscriber.Commands;
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Subscriber
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo") { }

        protected override void OnDefineNamespace()
        {
            CreateRpcQueue("BizCalculations");
        }
    }
}
```

Lastly, subscribe a handler method to the queue to process the received messages.  The handler will return the result which will be delivered back to the publisher on the reply queue specified on the sent command:

```` C#
using System;
using System.Linq;
using Demo.Subscriber.Commands;
using NetFusion.Azure.ServiceBus.Subscriber;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;

namespace Demo.Subscriber
{
    public class CalculationHandler : IMessageConsumer
    {
        [RpcQueueSubscription("netfusion-demo", "BizCalculations")]
        public ValueRange OnCalRange(CalculateRange command)
        {
            Console.WriteLine(command.ToIndentedJson());
            return new ValueRange
            {
                MinValue = command.Values.Min(),
                MaxValue = command.Values.Max()
            };
        }
    }
}
````

#### <u>Publishing Service</u> (Demo.WebApi)

The publishing Microserivces only needs to define a command matching the same serialization format as expected by the subscribing service and specify that when published, it should be delivered to the *BizCalculations* RPC queue.  Add a class containing the command to the following directory of the publishing service: Demo.Domain/Commands

``` C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Commands
{
    [MessageNamespace("demo.examples.cal.range")]
    public class CalculateRange : Command<ValueRange>
    {
        public int[] Values { get; set; }
    }
}
```

``` C#
namespace Demo.Domain.Commands
{
    public class ValueRange
    {
        public int MinValue { get; set; }
        public int MaxValue { get; set; }
    }
}
```

Then update the *NamespaceRegistry* class so the command is delivered to the *BizCalculations* queue:

``` C#
using Demo.Domain.Commands;
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Infra
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo") { }

        protected override void OnDefineNamespace()
        {
            RouteToRpcQueue<CalculateRange>("BizCalculations");
        }
    }
}
```

Lastly, add a WebApi controller method to which a post can be made to send the RPC command as follows:

``` C#
[HttpPost("command/rpc-response")]
public async Task<IActionResult> RpcCommandResponse(CalculateRange command)
{
  var response = await _messaging.SendAsync(command);
  return Ok(response);
}
```

Test sending a command by starting both the subscribing and publishing services and posting a message to the WebApi controller.  Note that after 10 seconds the publisher will raise an exception if the message is not processed in time by the subscriber.  So if the subscribing service is not running, the request will be canceled after 10 seconds has elapsed.

![IMAGE](./img/servicebus/scenario3-example.png)

### Domain-Event Published to Topic with Subscriptions

Unlike the Command based scenarios where the message is only received by one of the subscribers bound to a queue, a message delivered to a topic is received by all subscribers.  The other difference is that the publishing service does not know of any specific subscriber and the number can vary overtime.  

The following shows an example of a domain-event being received multiple running consumers.

#### Publishing Service (Demo.Web)

Create the following event to represent real-estate listing with the following directory: Demo.Domain/Events

``` C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class NewListing : DomainEvent
    {
        public string DataSource { get; set; }
        public string SourceId { get; set; }
        public decimal ListedPrice { get; set; }
        public string Realtor { get; set; }
        public int SquareFeet { get; set; }
        public int ZipCode { get; set; }
        public string Zip { get; set; }
    }
}
```

As with the other examples, add an entry to the NamespaceRegistry class contained within the Demo.Infra project to specify to which queue the domain-event should be delivered when published:

``` C#
using Demo.Domain.Commands;
using Demo.Domain.Events;
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Infra
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo") { }

        protected override void OnDefineNamespace()
        {            
            CreateTopic<NewListing>("property-listing");
        }
    }
}
```

If the publishing service is started, the topic will be created within Azure and listed on the portal:

![IMAGE](./img/servicebus/scenario4-created-topic.png)

These are the only declarations needed needed to dispatch a domain-event to a topic from the publishing service.

#### <u>Subscribing Service</u> (Demo.Subscriber) 

Next, add the code to the subscribing service.  First add a domain-event class having the same serialization structure as defined by the publishing service to the following directory:  Demo.Subscriber/Events

``` C#
using NetFusion.Messaging.Types;

namespace Demo.Subscriber.Events
{
    public class NewListing : DomainEvent
    {
        public string DataSource { get; set; }
        public string SourceId { get; set; }
        public decimal ListedPrice { get; set; }
        public string Realtor { get; set; }
        public int SquareFeet { get; set; }
        public string ZipCode { get; set; }
        public string State { get; set; }
    }
}
```

The add the following class to subscribe a method handler to the topic to the following directory: Demo.Subscriber/

``` C#
using System;
using Demo.Subscriber.Events;
using NetFusion.Azure.ServiceBus.Subscriber;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;

namespace Demo.Subscriber
{
    public class PropertyListingHandler : IMessageConsumer
    {
        [TopicSubscription("netfusion-demo", "property-listing", "all-properties")]
        public void OnPropertyListed(NewListing domainEvent)
        {
            Console.WriteLine(domainEvent.ToIndentedJson());
        }
    }
}
```

After starting both the publishing and subscribing services, post the following message:

![IMAGE](./img/servicebus/scenario4-example.png)

When the subscribing service is bootstrapped, a subscription is created on the topic as follows:

![IMAGE](./img/servicebus/scenario4-subscription.png)

Note that within the Plugin file defined for each service, there is a property named **HostCode** that should be specified as follows:

![IMAGE](./img/servicebus/scenario4-hostcode.png)

This value is appended to the start of the specified subscription specified on the TopicSubscription attribute.  This is used to make the subscription name unique per Microservice.  Also note that if another subscriber service is executed at the command line, the published domain-events are processed similar to queues in that they are only sent to one service for processing.  

### Domain-Event Published to Topic with Filtered Subscriptions

This example extends the prior by creating another subscription with a filter limiting the events delivered to the subscription. Since the Plugin creates all the needed queues, topics, and subscriptions consistently and not manually for each case, there need to be a method of augmenting the subscriptions.  Filters are specified on a given subscription.  This example will show how to another subscription and specify a filter.

First, add another message handler to the *PropertyListingHandler* class as follows:

``` C#
[TopicSubscription("netfusion-demo", "property-listing", "expensive-properties")]
public void OnExpensivePropertyListed(NewListing domainEvent)
{
  Console.WriteLine(domainEvent.ToIndentedJson());
}
```

Next, a filter needs to be specified to define the criteria for an expensive property.  For this we will assume that any property over 250K will be classified as expensive.  The expressions on which the filters are based use a subset of sql and can only reference Application and System defined properties.  Since this filter requires the ListedPrice, this value needs to be added to the Application dictionary when the message is published.  The following show how this is accomplished.  Within the publishing service, update the NamespaceRegistery contained within the Demo.Infra project the the call to CreateTopic now looks as follows:

``` C#
CreateTopic<NewListing>("property-listing", config =>
{
	config.SetBusMessageProps((bm, m) =>
  {
  	bm.ApplicationProperties["price"] = m.ListedPrice;
  });
});
```

The above specifies a delegate that is invoked before the message is published to Azure Service Bus.  Within this method, an application property named price is added containing the value of the published event's ListedPrice Property.  Now with the filter is specified, it can reference the price.

Within the NamespaceRegistry file contained with the Demo.Subscriber project, add the following to define the filter on the subscription:

``` C#
using Azure.Messaging.ServiceBus.Administration;
using Demo.Subscriber.Commands;
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Subscriber
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo") { }

        protected override void OnConfigureSubscriptions()
        {
            Subscription("property-listing", "expensive-properties", config =>
            {
                config.AddRule("expensive", new SqlRuleFilter("price > 250000") );
            });
        }
    }
}
```

Next, stop and restart the two services.  When the subscription service is bootstrapped, an additional subscription will be created with an associated filter:

![IMAGE]()

Test the filter by publishing several messages with varying prices.

### Domain-Event Published to Topic with Fanout Subscriptions