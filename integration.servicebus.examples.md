# Azure Service Bus Plugin Examples

The following sections provide examples of the various supported messaging patterns.  After completing the Setup, code is added to the Publishing and Subscribing hosts.  Based on a service's needs, it can be either Publisher, Subscriber, or both.  Also, based on the messaging pattern, a Publishing service will often subscribe to responses.  

Microservices declare the Topics and Queue to which messages should be dispatched by deriving a class, for each Service Bus Namespace, from the *NamespaceRegistryBase* class.  The derived implementation then overrides the base *OnDefineNamespace* method to define the Queues and Topics to be created.  Add the following class to the Demo.Infra project referenced by the DemoWebAp service host:

``` c#
using NetFusion.Azure.ServiceBus.Namespaces;

namespace Demo.Infra
{
    public class NamespaceRegistry : NamespaceRegistryBase
    {
        public NamespaceRegistry() : base("netfusion-demo")
        {
            
        }

        protected override void OnDefineNamespace()
        {
            
        }
    }
}
```

Likewise, add the following class to the Demo.Subscriber project:

``` C#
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
            
        }
    }
}
```

### Commands

Message patterns where commands are sent to Queues, are based on a message exchange agreement between the Subscriber and the Publisher.  The Subscriber defines the Queue to which other Microservices send commands for the execution of business logic.  In this case, the Subscriber defines the Queue and also subscribes to process received commands.  Commands are used to request an action, implemented by another Microservice, to be executed and may or may not have a response.  Since the Subscriber declares the Queue and is the service responsible for processing the Command, it is also responsible for defining the structure of the command.  The Command, created by the Publishing Microservice, will be populated with all the information required by the Subscribing service.  Command processing is based on the Competing-Consumer dispatch pattern where only one subscribing Microservice is delivered the command message for processing.  

### Domain-Events

Domain-Events are used to notify other Subscribing Microservices of the occurrence of an event happening within another Publishing service.  The content of Domain-Events are defined by the Publishing service and dispatched to Topics.  Microservices subscribe to Topics when business logic, specific to their service, must be executed when the event occurs in another service. Unlike sending commands, the Publisher does not have knowlege of all the subscribing Microservices.  The subscriptions to Topics can change over time as new Microservices, interested in the event, are developed and deployed.  Also, when a Domain-Event is dispatched to a topic, all subscribing Microservices are sent a copy of the message.

### Message Structure

Commands often contain more information than Domain-Events since they must convey the information required for the subscribing service to process the requested action.  The data within the Command is usually stored by the Microservice responsible for processing the command.   On the other hand, Domain-Events most often contain less data since a summary of what occurred is provided within the event's data. Microservices subscribing to Domain-Events usually process the event by storing or updating related entities.  

## Messaging Pattern Examples

### Scenario: Command Sent to Queue with no needed Response

This example show sending a Command to a Subscriber defined queue where the Publishing service does not expect a response.  After the message is sent to Azure Service Bus, the call will not return until the message is committed to durable storage.  The example defines a command named *IssueMembershipCard* representing a command sent to a Microservice responsible for mailing new cards to customers.  

#### <u>Subscribing Service</u> 

The Subscriber will define the Command and Queue for the business need it chooses to provide to other Publishing application services.  Within the Commands directory of the Demo.Subscriber, create the follow class representing the command other Microservices should send:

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

A call to the *CreateQueue* method was added to the *OnDefineNamespace* method override.  The *CreateQueue* method takes as a generic parameter the Command type associated with the queue and the name of the Queue to be created as an argument.  Note the the constructor called on the base class is passed the name of the namespace in which the queue should be created.  The specified namespace must match what is specified within the application settings file.

 The last step is to subscribe a method to be called when a Command arrives on the Queue.  Define the following class within the Demo.Subscriber project:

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

The message handler method is decorated with the QueueSubscription attribute and is passed the names of the Namespace and Queue to which the method should be subscribed. As the application starts, the Plugin executes and determines that a Queue named card-issuance should be created within the netfusion-demo namespace.  Also, the Plugin detects all QueueSubscription decorated handler methods and subscribes them to the queue to be called when a Command is sent to the corresponding queue.

Next, execute the following command to run the Demo.Subscriber application at the command line:

``` bash

```

The following shows that after the service starts, the Queue as been created and listed within the Azure portal:

![IMAGE](./img/servicebus/created-queue.png)

#### <u>Publishing Service</u>

The following will add the code required to the publishing service required to send a Command to the defined Queue.  First, define a command with the same serialization structure as expected by the service defining and processing the Queue:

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

Next, add the follow code to the already defined NamespaceRegistery class defined within the Demo.Infra project:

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

The above instructs the Plugin to dispatch the command of type IssueMembershipCard to the card-issuance queue when sent.  The call the the base class constructor indicates that all configurations within this class correspond to the NetFusion-demo namespace.

The only remaining step is to inject the IMessagingSerivce into the application component responses form sending the command.  This example will send the command directly from an example WebApi controller:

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



### Command Sent to Queue with Future Correlated Response

### Command Sent to Queue with Immediate Correlated Response

### Domain-Event Published to Topic with Subscriptions

### Domain-Event Published to Topic with Filtered Subscriptions