The NetFusion.Messaging plug-in provides a technology independent in-memory implementation for publishing and subscribing to messages.  The implementation can be extended to support more advanced messaging patterns.  This base messaging plug-in provides integration points that can be extended when messages are published.  This allows supporting advanced messaging technologies while providing a consistent service interface.  Also, this allows different messaging implementations to be used simultaneously allowing the developer to choose the implementation that best suits the needs for a given scenario.

# Setup

The following are the steps for declaring, publishing, and subscribing to messages.  First, the NetFusion.Messaging Nuget package needs to be installed:

![image](./img/messaging/Nuget-NetFusion.Messaging.png)

Once the Nuget package is installed, the plug-in needs to be configured.  The ___InProcessMessagePublisher___ needs to be active within the application container.  The __InProcessMessagePublisher__ is responsible for routing messages to the correct message consumers.  This is accomplished by adding the ___MessagingConfig___ to the container.  By default, the ___MessagingConfig___ automatically registers this publisher.   If only in-memory messaging is needed, the below is the minimal configuration.  The messaging plug-in module by default will add the ___InProcessMessagePublisher__ so specifying ___MessagingConfig___ configuration class isn't needed.

```C#
protected void Application_Start()
{
  AppContainer.Create("TestApp.exe")
    .Build()
    .Start();
}
``` 


If the in-memory implementation of message publishing isn't needed, it can be removed by calling the ___ClearMessagePublishers___ method before adding other publisher implementations.  The following is an example configuration where in-memory publishing is disabled and routing provided by the NetFusion.RabbitMQ plug-in is only used:

```C#
protected void Application_Start()
{
  AppContainer.Create("TestApp.exe")
    // Messaging Plug-in Configuration.
    .WithConfig((MessagingConfig config) =>
    {
        config.ClearMessagePublishers();
        config.AddMessagePublisherType<RabbitMqMessagePublisher>();
    })
    .Build()
    .Start();
}
```

And the following is how both the in-memory publisher and the RabbitMQ publishers are configured:

```C#
protected void Application_Start()
{
  AppContainer.Create("TestApp.exe")
    // Messaging Plug-in Configuration.
    .WithConfig((MessagingConfig config) =>
    {
        config.AddMessagePublisherType<RabbitMqMessagePublisher>();
    })
    .Build()
    .Start();
}
```

Or the ___InProcessMessagePublisher___ can be explicitly specified as follows:

```C#
protected void Application_Start()
{
  AppContainer.Create("TestApp.exe")
    // Messaging Plug-in Configuration.
    .WithConfig((MessagingConfig config) =>
    {
        config.AddMessagePublisherType<InProcessMessagePublisher>();
        config.AddMessagePublisherType<RabbitMqMessagePublisher>();
    })
    .Build()
    .Start();
}
```

## Message Types
There are two types of messages that can be published: Domain-Events and Commands.  Both types of messages derive from the base ___IMessage___ interface.  Publishers define messages by deriving from the ___IDomainEvent___ or ___ICommand___ interfaces.  The ___DomainEvent___ and ___Command___ classes provide base implementations from which application specific domain-events and commands can derive.

* ___Domain-Event___
:  A domain-event is a message that notifies other application components that an action has taken place.  This allows one or more consumer event-handlers to react to the event.  Unlike a command, a domain-event can't have an associated response type.   The following is an example of a domain-event declaration:

```C#
public class Customer
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string SSN { get; set; }
    public string State { get; set; }
}

public class NewCustomerEvent : DomainEvent
{
    public string FirstName { get; }
    public string LastName { get; }
    public string State { get; }

    public NewCustomerEvent(Customer customer)
    {
        this.FirstName = customer.FirstName;
        this.LastName = customer.LastName;
        this.State = customer.State;
    }
}
```

* ___Command___
:  A command is a message indicating that an action is being requested that needs to be handled.  A command can have one and only one consumer event-handler.  If more than one event-handler is found, the messaging plug-in will raise an exception during the bootstrap process.  Commands can also have an optional response that can be set by the subscriber's event-handler.  The following is an example of a command declaration:
  
```C#
public class StatusResult
{
    public bool IsUpdated { get; set; }
    public string StatusMessage { get; set; }
}
    
public class ChangeEmailStatusCommand : Command<StatusResult>
{
    public int CustomerId { get; set; }
    public string EmailAddress { get; set; }
    public bool IsActive { get; set; }
}
```

* ___Domain-Event Source___
:  A domain-event source is not a type of message but any domain-entity implementing the IEventSource interface.  This interface defines an enumeration of IDomainEvents.  When a domain-entity implementing the IEventSource interface is published, the list of associated domain-events are published to subscribers.  The following is an example of an event source:

## Publisher
The publisher declares the event classes and their associated properties.  When possible, it is best to make commands and event classes immutable.  The ___IMessagingService___ is used to publish messages to enlisted subscribers.  Following is an example of publishing an event:

```C#
public async Task PublishSampleEvent()
{
    var customer = new Customer
    {
        FirstName = "Sam",
        LastName = "Smith",
        SSN = "999999999",
        State = "WV"
    };

    var newCustomer = new NewCustomerEvent(customer);
    await _messagingSrv.PublishAsync(newCustomer);
}

public async Task<StatusResult> PublishSampleCommand()
{
    var emailStatusCommand = new ChangeEmailStatusCommand
    {
        CustomerId = 34324,
        EmailAddress = "test@test.com",
        IsActive = true
    };

    var result = await _messagingSrv.PublishAsync(emailStatusCommand);
    Console.WriteLine(result.ToIndentedJson());
    return result;
}
```

Note that the publish methods are all asynchronous.  The event-handler methods declared by consumers can be either synchronous or asynchronous.  For domain-events that have multiple event-handlers, the handlers can be a combination of both synchronous and asynchronous methods.  


## Consumers
Consumers subscribe to messages and are called when the corresponding message is published.  A consumer component is identified by implementing the ___IMessageConsumer___ marker interface.  For in-process message handling, the methods need to be decorated with the ___InProcessAttribute___ attribute. The method also takes as a parameter the type of message to be handled:

```C#
public class CustomerService : IMessageConsumer
{
    [InProcessHandler]
    public void OnEvent(NewCustomerEvent evt)
    {
        Console.WriteLine(evt.ToIndentedJson());
    }

    [InProcessHandler]
    public StatusResult OnCommand(ChangeEmailStatusCommand cmd)
    {
        Console.WriteLine(cmd.ToIndentedJson());
        return new StatusResult { 
          IsUpdated = false, 
          StatusMessage = "Invalid Email Address."
        };
    }
}
```

The NetFusion.Messaging plug-in automatically registers all message consumers with the dependency-injection container.  Consumer event handlers can also be invoked for a base domain-event type.  By default, the event handler has to match the published event's type exactly.  However, the ___IncludeDerivedMessagesAttribute___ can be specified on the event handler of a base event type and it will be called for all derived event types:

```C#
// Derived Event Definitions:
public abstract class HighAlertEvent : DomainEvent
{
    public string ErrorCode { get; set; }
}

public class SystemDownEvent : HighAlertEvent
{
    public string SystemName { get; set; }
}

public class ConnectionDownEvent : HighAlertEvent
{
    public string IpAddress { get; set; }
}

// Consumer Event Handler:
[InProcessHandler]
public void OnHighAlert([IncludeDerivedMessages] HighAlertEvent evt)
{
    Console.WriteLine(evt.ToIndentedJson());
}

// Example Publisher:
public async Task PublishDerivedEvent()
{
    var systemAlert = new SystemDownEvent { 
      ErrorCode = "S234324", 
      SystemName = "SN-345345" 
    };
    
    var connAlert = new ConnectionDownEvent { 
      ErrorCode = "C345345", 
      IpAddress = "454.554.333.594" 
    };

    var systemAlertTask = _messagingSrv.PublishAsync(systemAlert);
    var connAlertTask = _messagingSrv.PublishAsync(connAlert);
    await Task.WhenAll(systemAlertTask, connAlertTask);
}
```

## Asynchronous Publishing
All messages are published asynchronously regardless of the consumer being asynchronous or synchronous.  This provides a single interface when publishing messages and decouples the publishing from the consuming of messages.  This allows a developer to easy define an event handler that can change without having to refactor any of the calling code.  For example, in the above example, the message handler for the command is synchronous but the following shows the changes to make it asynchronous.  Note that is is just an example and is obviously not something that should be done.  The asynchronous call would normally be to a database repository for example.

```C#
[InProcessHandler]
public async Task<StatusResult> OnCommand(ChangeEmailStatusCommand cmd)
{
    Console.WriteLine(cmd.ToIndentedJson());

    await Task.Delay(3000);
    return new StatusResult { 
      IsUpdated = false,
      StatusMessage = "Invalid Email Address." 
    };
}
```

If there are multiple event handlers for a domain-event they can be a combination of both synchronous and asynchronous.

__Next Steps__
* [Event Handler Rules]()
* [RabbitMQ Integration]()
* [Creating Publishers]()
