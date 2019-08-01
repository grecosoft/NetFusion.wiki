# Messaging - Overview

The *NetFusion.Messaging* plug-in provides a technology independent in-memory implementation for publishing and subscribing to messages.  The implementation can be extended to support more advanced messaging patterns. 

<table>
	<tr>
		<td><img src="./img/plugin.png" /></td>
		<td>NetFusion.Messaging</td>
	</tr>
	<tr>
		<td><img src="./img/container.png" /></td>
		<td>
			<pre>services.CompositeAppBuilder().AddMessaging().Build();</pre>
		</td>
	</tr>
	<tr>
		<td><img src="./img/configuration.png" /></td>
		<td>MessageDispatchConfig, QueryDispatchConfig, IMessageConsumer, IQueryConsumer, [InProcess]</td>
	</tr>
</table>

This base messaging plugin provides integration points that can be extended when messages are published.  This allows supporting advanced messaging technologies (such as *RabbitMQ* and *AMQP*) while providing a consistent service interface.  Also, this allows different messaging implementations to be used simultaneously allowing the developer to choose the implementation that best suits the needs for a given scenario.

## NuGet Packages

Messaging is implemented within the following *NuGet* packages:

* NetFusion.Messaging - Contains components that are responsible for carrying out the delivery of messages.  The main service contained within this assembly is called: *IMessagingService* and can be injected into application components needing to deliver *Commands* and *Domain Events*.

* NetFusion.Messaging.Types - Contains the base classes from which *Commands* and *Domain Events* are derived.

## Message Types

There are two types of messages that can be dispatched:  *Commands* and *Domain-Events*.  Both types of messages derive from the base *IMessage* interface.  Messages are defined by implementing the *ICommand* or *IDomainEvent* interfaces.  The *Command* and *DomainEvent* classes provide base implementations from which application specific commands and domain-events can derive.  Both of these base types implement the *IAttributedEntity* interface allowing them to have a set of dynamically associated values in addition to their statically typed properties.

### Command

A command is a message indicating that an action is being requested that will alter the state of the application.  Commands can have one and only one subscribing event-handler.  If more than one event-handler is found, the messaging plug-in will raise an exception.  Commands can also have an optional response set by the subscriber's event-handler.

### Domain-Event

A domain-event is a message that notifies other application components that an action has taken place.  This allows one or more consumer event-handlers to react to the event.  Unlike a command, a domain-event does not have an associated response type but can have multiple event-handlers.

### Domain-Event Source

A domain-event source is not a type of message but any domain-entity implementing the *IEventSource* interface.  This interface defines an enumeration of *IDomainEvent* instances.  When a domain-entity implementing the *IEventSource* interface is published, the list of associated domain-events are published to subscribers.

## Bootstrap Configuration/Message Publishers

Add the needed Nuget packages to the following projects:

```bash
dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Messaging.Types
dotnet add ./src/Demo.App/Demo.App.csproj package Netfusion.Messaging
```

Within the *Startup* class of the *Demo.WebApi* project, add the *NetFusion.Messaging* plugin to the composite-container by adding a call to the *AddMessaging* on the *ICompositeBuilder* reference as follows:

```C#
public void ConfigureServices(IServiceCollection services)
        {        
            services.CompositeContainer(_configuration)
                
                .AddSettings()
                .AddMessaging()     
                .AddRabbitMq()
                .AddMapping()
                .AddMongoDb()
                .AddRedis()
                //.AddAmqp()
                
                // This should be added for the validation example showing how to specify custom validation:
                //.InitContainerConfig<ValidationConfig>(config =>
                //{
                //    config.UseValidatorType<CustomObjectValidator>();
                //})
                
                // !! THIS SHOULD ONLY BE UNCOMMENTED FOR THE CUSTOM MESSAGE-PUBLISHER OR ENRICHER EXAMPLES. !!
                //.InitPluginConfig<MessageDispatchConfig>(config =>
                //{
                //    config.ClearPublishers();
                //    config.AddPublisher<ExamplePublisher>();
                //    config.AddEnricher<MachineNameEnricher>();
                //})

                .AddPlugin<CorePlugin>()
                .InitPluginConfig<ValidRangeConfig>(
                    range => range.SetRange(1000, 5000))
                
                .AddPlugin<InfraPlugin>()
                .AddPlugin<AppPlugin>()
                .AddPlugin<DomainPlugin>()
                .AddPlugin<WebApiPlugin>()
                .Compose();

            services.AddMvc();
        }
```

When the *NetFusion.Messaging* plugin is added to the composite-container, the *MessageDispatchConfig* configuration is also added.  This configuration contains the list of *IMessagePublisher* classes that should be called when messages are dispatched.  By default, the *MessageDispatchConfig* class adds the *InProcessMessagePublisher* to the list of publishers to be called.  The *InProcessMessagePublisher* dispatches messages to subscribers contained within the same process as the running host.

If in-process messaging is not desired, the *ClearMessagePublishers* method should be called on the *MessageDispatchConfig* class before adding additional publishers defined by other plugins (such as *NetFusion.RabbitMQ* and *NetFusion.AMQP*).  The *Publishers* section of the Wiki shows an example of creating and registering a custom publisher.

Below is an example of the bootstrap code required to clear all default publishers:

```C#
public void ConfigureServices(IServiceCollection services)
{        
    services.CompositeContainer(_configuration)
        
        .AddSettings()
        .AddMessaging()     
        
        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddMvc();
}
```
 
## Consumers

Consumers subscribe to messages and are called when the corresponding message is dispatched.  A consumer component is identified by implementing the *IMessageConsumer* marker interface.  For in-process message handling, the methods need to be decorated with the *InProcess* attribute. The method also takes as a parameter the type of message to be handled:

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

The second event handler in the above example handles a command message.  Since the *ChangeEmailStatusCommand* has a result type of *StatusResult*, the method handler can return a response and it will automatically be assigned as the commands result.  The *NetFusion.Messaging* plugin automatically registers all message consumers with the Service Collection with a *Scoped* lifetime.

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

Consumer message handlers can also be invoked for a base message type.  By default, the message handler has to exactly match the published message type.  However, if the *IncludeDerivedMessages*  attribute is specified on the handler's message parameter for a base message type, it will be called for all derived message types:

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
