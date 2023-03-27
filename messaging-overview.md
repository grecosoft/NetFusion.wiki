# Messaging - Overview

The *NetFusion.Messaging* plug-in provides a technology independent in-memory implementation for publishing and subscribing to messages.  The implementation can be extended to support more advanced out-of-process messaging patterns.

| nuget    | NetFusion.Messaging                                          |
| -------- | ------------------------------------------------------------ |
| Registration | services.CompositeAppBuilder().AddMessaging().Compose(); |
| Types | MessageDispatchConfig, IMessagingService, IMessageConsumer, [InProcessHandler], Command, Command<>, DomainEvent, IEventSource |
|Sample Code | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/CQRS/src) |

``` bash
dotnet add package NetFusion.Messaging 
```

This base messaging plug-in provides integration points that can be extended when messages are published.  This allows supporting advanced messaging technologies (such as *RabbitMQ*, *Azure Service Bus*, and *Redis*) while providing a consistent messaging pipeline and service interface.  Also, this allows different messaging implementations to be used simultaneously allowing the developer to choose the implementation that best suits the needs for a given scenario.

## NuGet Packages

Messaging is implemented within the following *NuGet* packages:

* NetFusion.Messaging - Contains components that are responsible for carrying out the delivery of messages.  The main service contained within this assembly is called: *IMessagingService* and can be injected into application components needing to deliver *Commands* and *Domain-Events*.

* NetFusion.Messaging.Types - Contains the base classes from which *Commands* and *Domain-Events* are derived.

## Message Types

There are two types of messages that can be dispatched:  *Commands* and *Domain-Events*.  Both types of messages derive from the base *IMessage* interface.  Messages are defined by implementing the *ICommand* or *IDomainEvent* interfaces.  The *Command* and *DomainEvent* classes provide base implementations from which application specific commands and domain-events can derive.  

### Command

A command is a message indicating an action being requested that will alter the state of the microservice.  Commands can have one and only one subscribing event-handler.  If more than one event-handler is found, the messaging plug-in will raise an exception.  Commands can also have an optional response set by the subscriber's message-handler.

### Domain-Event

A domain-event is a message that notifies other application components that an action has taken place.  This allows one or more consumer event-handlers to react to the event.  Unlike a command, a domain-event does not have an associated response type but can have multiple event-handlers.

### Domain-Event Source

A domain-event source is not a type of message but any domain-entity implementing the *IEventSource* interface.  This interface defines an enumeration of *IDomainEvent* instances.  When a domain-entity implementing the *IEventSource* interface is published, the list of associated domain-events are published to subscribers.

## Bootstrap Configuration/Message Publishers

The use of messages will be illustrated by providing code examples.  Code within this section assumes the initial [Examples/Source/Demo](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/Demo) solution is used as the starting point.  The completed source code for all of the CQRS examples is located within the following directory:  [Examples/Source/CQRS](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/CQRS/src) 

Add the needed NuGet packages to the following projects:

```bash
dotnet add ./src/Components/Demo.Domain/Demo.Domain.csproj package NetFusion.Messaging.Types
dotnet add ./src/Components/Demo.App/Demo.App.csproj package Netfusion.Messaging
```

Within the *Program* class of the *Demo.WebApi* project, add the *NetFusion.Messaging* plug-in to the composite-container by adding a call to the *AddMessaging* on the *ICompositeContainerBuilder* reference as follows:

```C#
// Add Plugins to the Composite-Container:
builder.Services.CompositeContainer(builder.Configuration, new SerilogExtendedLogger())
    .AddMessaging()		// <---
    .AddPlugin<InfraPlugin>()
    .AddPlugin<AppPlugin>()
    .AddPlugin<DomainPlugin>()
    .AddPlugin<WebApiPlugin>()
    .Compose();
```

When the *NetFusion.Messaging* plug-in is added to the composite-container, the *MessageDispatchConfig* configuration is also added.  This configuration contains the list of *IMessagePublisher* classes called when messages are dispatched.  

---

![IMAGE](./img/lightbulb-icon.png)By default, the *MessageDispatchConfig* class adds the *InProcessMessagePublisher* to the list of publishers to be called.  The *InProcessMessagePublisher* dispatches messages to subscribers contained within the same process as the running host.

---

If in-process messaging is not desired, the *ClearMessagePublishers* method should be called on the *MessageDispatchConfig* class before adding additional publishers defined by other plug-ins (such as *NetFusion.RabbitMQ* and *NetFusion.Azure.ServiceBus*).  The *Publishers* section of the Wiki shows an example of creating and registering a custom publisher.

Below is an example of the bootstrap code required to clear all default publishers followed by adding another custom implementation.

```C#
// Add Plugins to the Composite-Container:
builder.Services.CompositeContainer(builder.Configuration, new SerilogExtendedLogger())
    .AddMessaging()
    .InitPluginConfig<MessageDispatchConfig>(c => {
        c.ClearPublishers();
        c.AddPublisher<CustomPublisher>();
    })

    .AddPlugin<InfraPlugin>()
    .AddPlugin<AppPlugin>()
    .AddPlugin<DomainPlugin>()
    .AddPlugin<WebApiPlugin>()
    .Compose();
```

## Consumers

Consumers subscribe to messages and are called when the corresponding message is dispatched.  A consumer component is identified by implementing the *IMessageConsumer* marker interface.  For in-process message handling, the methods need to be decorated with the *InProcess* attribute. The method defines a parameter having the type of message to be handled:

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

The second event handler, in the above example, handles a command message.  Since the *ChangeEmailStatusCommand* has a result type of *StatusResult*, the method handler can return a response automatically to be assigned the the command's result.  

---

![IMAGE](./img/lightbulb-icon.png)The *NetFusion.Messaging* plug-in automatically registers all message consumers with the Service Collection with a *Scoped* lifetime.

---

For asynchronous event handlers needing to monitor for task cancellations, the second parameter can be of type *CancellationToken*.  The following shows an example event handler with cancellation logic:

```C#
public class ExampleAsyncCancelHandler1 : IMessageConsumer
{
    [InProcessHandler]
    public Task OnEventAsync(ExampleAsyncCancelEvent evt, CancellationToken ct)
    {
    }
}
```

Consumer message handlers can also be invoked for a base message type.  By default, the message handler parameter must exactly match the published message type.  However, if the *IncludeDerivedMessages*  attribute is specified on the handler's message parameter for a base message type, it will be called for all derived message types:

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
```

Commands and Domain-Events are sent and published by injecting an instance of the *IMessagingService* service.  The following code shows the publishing of two domain-events: 

```C#
// Example Publisher:
public Task PublishDerivedEvent()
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
    return Task.WhenAll(systemAlertTask, connAlertTask);
}
```

## Summary

This section provided an overview of dispatching messages.  The remaining sections provide many examples of sending commands and dispatching domain-events.
