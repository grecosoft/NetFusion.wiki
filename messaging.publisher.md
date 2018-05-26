# Messaging - Publishers

Message publishers are responsible for delivering messages to consumers.  There can be multiple registered publishers used to dispatch messages.  By default, the *InProcessMessage* publisher is registered and is responsible for delivering messages to message subscribers contained within the same process and the publisher.  This is the publisher used by the messaging code examples.

Additional message publishers can be added to dispatch messages to external subscribers using technologies such as *RabbitMQ* and/or *MassTransit*.  Moving the determination of how a message is delivered from the *IMessagingService* implementation to publishers provides a single unified interface for sending commands and publishing domain-events to multiple destinations.

The following code shows clearing all default message publishers and manually adding a publisher used for demonstration.  The demonstration publisher simply logs the correlation ID of the message.

Create the following message publisher:

* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Messaging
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

Next, add the *ExamplePublisher* to the bootstrap configuration using the *MessageDispatchConfig* application container configuration as follows:

* $ nano ./src/Demo.WebApi/Startup.cs

```C#
// ...

private IBuiltContainer CreateAppContainer(
    IServiceCollection services,
    IConfiguration configuration,
    ILoggerFactory loggerFactory)
{
    var typeResolver = new TypeResolver(
        "Demo.WebApi",
        "Demo.*");

    return services
        .CreateAppBuilder(
            configuration,
            loggerFactory,
            typeResolver)

        .Bootstrap(c => {
            c.WithConfig<MessageDispatchConfig>(dc => {
                dc.ClearMessagePublishers();
                dc.AddMessagePublisher<ExamplePublisher>();
            });
        })
        .Build();
}

// ...
```

Test the above configuration by completing the following:

1. Create the following test domain-event:

* $ > ./src/Demo.App/NewCustomerDomainEvent.cs
* $ nano ./src/Demo.App/NewCustomerDomainEvent.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.App
{
    public class RegistrationDomainEvent : DomainEvent
    {
        public string FirstName { get; }
        public string LastName { get; }

        public RegistrationDomainEvent(string firstName, string lastName)
        {
            FirstName = firstName;
            LastName = lastName;
        }
    }
}
```

2. Create the following test WebApi controller:

* $ > ./src/Demo.WebApi/Controllers/ExtensionsController.cs
* $ nano ./src/Demo.WebApi/Controllers/ExtensionsController.cs

```C#
using System.Threading.Tasks;
using Demo.App;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/messaging/extensions")]
    public class ExtensionsController : Controller 
    {
        private readonly IMessagingService _messaging;

        public ExtensionsController(IMessagingService messaging)
        {
            _messaging = messaging;
        }

        [HttpGet ("new-customer")]
        public Task TestPublisher()
        {
            var registration = new RegistrationDomainEvent("Lisa", "Smith");
            return _messaging.PublishAsync(registration);
        }
    }
}
``

3. Invoke test controller URL and verify results:

* dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj
* $ curl http://localhost:5000/api/messaging/extensions/new-customer

Then verify that the log message written by the example publisher is written to the console:

![image](./img/messaging/publisher.console.log.png)