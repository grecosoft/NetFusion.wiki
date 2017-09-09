# Messaging - Summary
## Overview
The NetFusion.Messaging plug-in provides a technology independent in-memory implementation for publishing and subscribing to messages.  The implementation can be extended to support more advanced messaging patterns.  This base messaging plug-in provides integration points that can be extended when messages are published.  This allows supporting advanced messaging technologies while providing a consistent service interface.  Also, this allows different messaging implementations to be used simultaneously allowing the developer to choose the implementation that best suits the needs for a given scenario.

![image](./img/core/messaging/summary/NetFusion.Messaging.png)

## Setup

The following are the steps for declaring, publishing, and subscribing to message queues.  First, the NetFusion.Messaging Nuget package needs to be installed into the host project.

Once the Nuget package is installed, the plug-in needs to be configured.  The __InProcessMessagePublisher__ needs to be active within the application container.  The __InProcessMessagePublisher__ is responsible for routing messages to consumers within the same process.  This is accomplished by adding the __MessagingConfig__ to the container.  By default, the __MessagingConfig__ automatically registers this publisher.   If only in-memory messaging is needed, the __MessagingConfig__ does not need to be specified.  

The following code shows clearing all default message publishers and manually adding them to the configuration.

```C#
using Autofac.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Container;
using NetFusion.Messaging.Config;
using NetFusion.Messaging.Core;
using NetFusion.RabbitMQ.Core;

namespace ApiHost.Bootstrap
{
    public static class AppContainerSetup
    {
        public static void Bootstrap(IServiceCollection services)
        {
            // The type resolver is responsible for providing plug-ins to the AppContainer.
            var typeResolver = new TypeResolver("WebApiHost", "Demo.*");

            AppContainer.Create(typeResolver)

                .WithConfig((MessagingConfig config) =>
                {
                    config.ClearMessagePublishers();
                    config.AddMessagePublisher<InProcessMessagePublisher>();
                    config.AddMessagePublisher<RabbitMqMessagePublisher>();
                })

                .WithConfig((AutofacRegistrationConfig config) =>
                {
                    config.Build = builder =>
                    {
                        builder.Populate(services);
                    };
                })

                .Build()
                .Start();
        }
    }
}
```

The above example also shows the RabbitMqMessagePublisher being registered.  This message publisher is defined within the NetFusion.RabbitMQ plug-in and is responsible for publishing messages to RabbitMQ having defined exchanges.

If the in-memory implementation of message publishing isn't needed, it can be removed by calling the ___ClearMessagePublishers___ method before adding other publisher implementations. 

## Message Types
There are two types of messages that can be published: Domain-Events and Commands.  Both types of messages derive from the base __IMessage__ interface.  Publishers define messages by implementing the __IDomainEvent__ or __ICommand__ interfaces.  The __DomainEvent__ and __Command__ classes provide base implementations from which application specific domain-events and commands can derive.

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
:  A command is a message indicating that an action is being requested.  A command can have one and only one consumer event-handler.  If more than one event-handler is found, the messaging plug-in will raise an exception.  Commands can also have an optional response that can be set by the subscriber's event-handler.  The following is an example of a command declaration:
  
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
:  A domain-event source is not a type of message but any domain-entity implementing the __IEventSource__ interface.  This interface defines an enumeration of __IDomainEvent__.  When a domain-entity implementing the __IEventSource__ interface is published, the list of associated domain-events are published to subscribers.  

## Publishers
The publisher declares the event classes and their associated properties.  When possible, it is best to make commands and event classes immutable.  The __IMessagingService__ is used to publish messages to enlisted subscribers.  Following is an example of publishing an event:

```C#
public Task PublishSampleEvent()
{
    var customer = new Customer
    {
        FirstName = "Sam",
        LastName = "Smith",
        SSN = "999999999",
        State = "WV"
    };

    var newCustomer = new NewCustomerEvent(customer);
    return _messagingSrv.PublishAsync(newCustomer);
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

Note that the publish methods are all asynchronous.  The event-handler methods declared by consumers can be either synchronous or asynchronous.  For domain-events that have multiple event-handlers, the handlers can be a combination of both synchronous and asynchronous methods.  This allows for a method to be altered without having to change any of the calling code.


## Consumers
Consumers subscribe to messages and are called when the corresponding message is published.  A consumer component is identified by implementing the ___IMessageConsumer___ marker interface.  For in-process message handling, the methods need to be decorated with the __InProcessAttribute__ attribute. The method also takes as a parameter the type of message to be handled:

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

The second event handler in the above code example handles a published command message.  Since the __ChangeEmailStatusCommand__ has a result type of __StatusResult__, the method handler can return a response and it will automatically be assigned as the commands result.  The NetFusion.Messaging plug-in automatically registers all message consumers with the dependency-injection container.  


For asynchronous event handlers that need to monitor for task cancellations, the second parameter can be of type CancellationToken.  The following show an example event handler with cancellation logic:

```C#
public class ExampleAsyncCancelHandler1 : IMessageConsumer
{
    [InProcessHandler]
    public Task OnEventAsync(ExampleAsyncCancelEvent evt, CancellationToken ct)
    {
        return Worker.Run(evt, ct);
    }
}

public static class Worker
{
  public static Task Run(ExampleAsyncCancelEvent evt, CancellationToken ct)
  {
      return Task.Run(
          () =>
          {
              for (int i = 0; i < evt.Seconds; i++)
              {
                  Thread.Sleep(1000);
                  if (ct.IsCancellationRequested)
                  {
                      ct.ThrowIfCancellationRequested();
                      break;
                  }
              }
          }, ct);
  }
}
```

Consumer message handlers can also be invoked for a base message type.  By default, the message handler has to exactly match the published message type.  However, if the __IncludeDerivedMessages__  atribute is specified on the handler's message parameter of a base message type, it will be called for all derived message types:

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

The in-memory publisher, when dispatching a message, determines if the handler is asynchronous or not based on the cached dispatch meta data determined during the bootstrap process. Note that reflection is only used during the bootstrap process to determine which message handlers should be called for a given message type.  A delegate is created from the reflected MethodInfo and used to execute the handler at runtime.

When the NetFusion.Messaging plug-in logins during the bootstrap process all messages and their associated handlers.  The following shows an example log:



__Next Steps__

* [RabbitMQ Integration](./RabbitMQ-Summary)