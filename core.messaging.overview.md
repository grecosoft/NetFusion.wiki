# Messaging Overview
The NetFusion.Messaging plug-in provides a technology independent in-memory implementation for publishing and subscribing to messages.  The implementation can be extended to support more advanced messaging patterns.  This base messaging plug-in provides integration points that can be extended when messages are published.  This allows supporting advanced messaging technologies while providing a consistent service interface.  Also, this allows different messaging implementations to be used simultaneously allowing the developer to choose the implementation that best suits the needs for a given scenario.

## NuGet Packages

Messaging is implemented within the following NuGet packages:

* NetFusion.Messaging - Contains components that are responsible for carrying out the delivery of messages.  The main service contained within this assembly is called: __IMessagingService__ and can be injected into application components needing to deliver Commands and Domain Events

* NetFusion.Messaging.Types - Contains the base classes from which Commands and Domain Events are derived.  Since application assemblies containing the API are usually composed of simple POCO type declarations, the base types are separate from the implementation contained within NetFusion.Messaging.  

## Message Types
There are two types of messages that can be published:  Commands and Domain-Events.  Both types of messages derive from the base __IMessage__ interface.  Publishers define messages by implementing the __ICommand__ or __IDomainEvent__ interfaces.  The  __Command__ and __DomainEvent__ classes provide base implementations from which application specific commands and domain-events can derive.

* ___Command___
:  A command is a message indicating that an action is being requested.  A command can have one and only one consumer event-handler.  If more than one event-handler is found, the messaging plug-in will raise an exception.  Commands can also have an optional response set by the subscriber's event-handler.  See the following for an example of sending commands:  [Example](./core.messaging.commands)

* ___Domain-Event___
:  A domain-event is a message that notifies other application components that an action has taken place.  This allows one or more consumer event-handlers to react to the event.  Unlike a command, a domain-event can't have an associated response type.   See the following for an example of publishing a domain-event:  [Example](./core.messaging.domain-events)

* ___Domain-Event Source___
:  A domain-event source is not a type of message but any domain-entity implementing the __IEventSource__ interface.  This interface defines an enumeration of __IDomainEvent__ instances.  When a domain-entity implementing the __IEventSource__ interface is published, the list of associated domain-events are published to subscribers.  

## Bootstrap Configuration/Message Publishers
The __InProcessMessagePublisher__ needs to be active within the application container.  The __InProcessMessagePublisher__ is responsible for routing messages to consumers within the same process.  This is accomplished by adding the __MessageDispatchConfig__ to the container.  By default, the __MessagingConfig__ automatically registers this publisher.   If only in-memory messaging is needed, the __MessageDispatchConfig__ does not need to be specified.  If in-process messaging is not desired, the ClearMessagePublishers method should be called on the __MessageDispatchConfig__ class before adding additional publishers.  

The following code shows clearing all default message publishers and manually adding a publisher used for demonstration.  The demonstration publisher simply logs the correlation ID of the message.

* $ > ./src/Demo.App/ExamplePublisher.cs
* $ nano ./src/Demo.App/ExamplePublisher.cs

```C#
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging;
using NetFusion.Common.Extensions;
using NetFusion.Messaging.Core;
using NetFusion.Messaging.Types;

namespace Demo.App
{
    public class ExamplePublisher : MessagePublisher
    {
        private readonly ILogger<ExamplePublisher> _logger;
        public override IntegrationTypes IntegrationType => IntegrationTypes.Internal;

        public ExamplePublisher(ILogger<ExamplePublisher> logger)
        {
            _logger = logger;
        }

        public override Task PublishMessageAsync(IMessage message, CancellationToken cancellationToken)
        {
            _logger.LogDebug($"Message Correlation ID ==> {message.GetCorrelationId()}");
            _logger.LogDebug(message.ToIndentedJson());

            return Task.CompletedTask;
        }
    }
}
```

Next, add the __ExamplePublisher__ to the bootstrap configuration using the __MessageDispatchConfig__ application container configuration as follows:

```C#
using Autofac.Extensions.DependencyInjection;
using Demo.App;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Messaging.Config;

namespace WebApiHost.Bootstrap
{
  public static class AppContainerSetup
  {
    public static void Bootstrap(IServiceCollection services) 
    {
      var typeResolver = new TypeResolver("WebApiHost", "Demo.*");
      var loggerFactory = CreateLoggerFactory();

      AppContainer.Create(typeResolver)
       .WithConfig((LoggerConfig config) => {
            config.UseLoggerFactory(loggerFactory);
        })
        .WithConfig((AutofacRegistrationConfig config) => {
          config.Build = builder => 
          {
            builder.Populate(services);
          };
        })
        .WithConfig((MessageDispatchConfig config) => {
          config.ClearMessagePublishers();
          config.AddMessagePublisher<ExamplePublisher>();
        })
        .Build()
        .Start();
    }

    private static ILoggerFactory CreateLoggerFactory()
    {
        ILoggerFactory loggerFactory = new LoggerFactory();
        loggerFactory.AddDebug(LogLevel.Trace);
        loggerFactory.AddConsole(LogLevel.Trace);
        return loggerFactory;
    }
  }
}
```

Test the above configuration by making the following call:
* $ curl http://localhost:5000/api/ranges/min/5/max/32

Then verify that the log message written by the example publisher is written to the console:
![IMAGE](./img/core/messaging/ExamplePublisherLog.png)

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

The second event handler in the above example handles a published command message.  Since the __ChangeEmailStatusCommand__ has a result type of __StatusResult__, the method handler can return a response and it will automatically be assigned as the commands result.  The NetFusion.Messaging plug-in automatically registers all message consumers with the dependency-injection container.  

For asynchronous event handlers needing to monitor for task cancellations, the second parameter can be of type CancellationToken.  The following shows an example event handler with cancellation logic:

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

Consumer message handlers can also be invoked for a base message type.  By default, the message handler has to exactly match the published message type.  However, if the __IncludeDerivedMessages__  attribute is specified on the handler's message parameter of a base message type, it will be called for all derived message types:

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

## Message Enrichers
Message enrichers are classes that can be registered during the bootstrap process and called before a message is published.  These classes are used to add properties to the message before it is sent to all registered message publishers.  By default two enrichers are added that set the date the event was published and a correlation value.  Since messages are based on the **IAttributedEntity** interface, messages support a dynamic set of values to which enrichers can add values.

The following example will add the computer name to each published message.

Add the following class to the Demo.App project.

* $ > ./src/Demo.App/MachineNameEnricher.cs
* $ nano ./src/Demo.App/MachineNameEnricher.cs

```C#
using System;
using System.Threading.Tasks;
using NetFusion.Messaging.Types;
using NetFusion.Messaging.Enrichers;

namespace Demo.App
{
	public class MachineNameEnricher : MessageEnricher
	{
		public override Task Enrich(IMessage message)
		{
			AddMessageProperty(message, "MachineName", Environment.MachineName);
			return base.Enrich(message);
		}
	}
}
```

Enrichers need to be registered during the bootstrap process as follows:

```C#
// ...

AppContainer.Create(typeResolver)
    .WithConfig((LoggerConfig config) => {
        config.UseLoggerFactory(loggerFactory);
    })
    .WithConfig((AutofacRegistrationConfig config) => {
        config.Build = builder => 
        {
        builder.Populate(services);
        };
    })
    .WithConfig((MessageDispatchConfig config) => {
        config.ClearMessagePublishers();
        config.AddMessagePublisher<ExamplePublisher>();
        config.AddMessageEnricher<MachineNameEnricher>();
    })
    .Build()
    .Start();
    }
// ...
```

Test the above configuration by making the following call:
* $ curl http://localhost:5000/api/ranges/min/5/max/32

Then verify that the log message written by the example publisher shows the computer name being added to the message:
![IMAGE](./img/core/messaging/ExampleEnricherLog.png)