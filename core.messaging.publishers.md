# Messaging - Publishers

Message publishers are responsible for delivering messages to consumers.  There can be multiple registered publishers used to dispatch messages.  

| NuGet Package | NetFusion.Messaging                                       |
| ------------- | --------------------------------------------------------- |
| Types         | MessagePublisher, IntegrationTypes, MessageDispatchConfig |
| SampleCode    | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/CQRS/src) |

---

![IMAGE](./img/lightbulb-icon.png)By default, the *InProcessMessage* publisher is registered and responsible for delivering messages to subscribers contained within the same process as the publisher.  This is the publisher used by the messaging code examples shown thus far.

---

Additional message publishers can be added to dispatch messages to external subscribers using technologies such as *RabbitMQ*, *Redis*, and/or *Azure Service Bus*.  Moving the determination of how a message is delivered from the *IMessagingService* implementation to publishers provides a single unified interface for sending commands and publishing domain-events to multiple destinations.

The following code shows clearing all default message publishers and manually adding a custom publisher.  The example publisher simply logs the correlation ID of the message and the message serialized to JSON.

Create the following message publisher:

```bash
nano ./src/Components/Demo.Infra/ExamplePublisher.cs
```

```C#
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.Messaging.Internal;
using NetFusion.Messaging.Types.Attributes;
using NetFusion.Messaging.Types.Contracts;

namespace Demo.Infra
{
    public class ExamplePublisher : IMessagePublisher
    {
        private readonly ILogger<ExamplePublisher> _logger;
        public IntegrationTypes IntegrationType => IntegrationTypes.Internal;

        public ExamplePublisher(ILogger<ExamplePublisher> logger)
        {
            _logger = logger;
        }

        public Task PublishMessageAsync(IMessage message, CancellationToken cancellationToken)
        {
            _logger.LogDebug($"Message Correlation ID ==> {message.GetCorrelationId()}");
            _logger.LogDebug(message.ToIndentedJson());

            return Task.CompletedTask;
        }
    }
}
```

Next, add the *ExamplePublisher* to the bootstrap configuration using the *MessageDispatchConfig* plug-in configuration as follows:

``` bash
nano ./src/Demo.WebApi/Program.cs
```

```C#
// ..

// Add Plugins to the Composite-Container:
builder.Services.CompositeContainer(builder.Configuration, new SerilogExtendedLogger())
    .AddMessaging()

    .InitPluginConfig<MessageDispatchConfig>(config =>
    {
        config.ClearPublishers();
        config.AddPublisher<ExamplePublisher>();
    })

    .AddPlugin<InfraPlugin>()
    .AddPlugin<AppPlugin>()
    .AddPlugin<DomainPlugin>()
    .AddPlugin<WebApiPlugin>()
    .Compose();

// ..
```

---

![IMAGE](./img/lightbulb-icon.png) **NOTE:**  *After running this example, make sure that the call to clear any registered publishers and adding the example publisher are removed or commented out.  If not, other examples will not correctly function.*

---

Test the above configuration by completing the following:

Create the following test domain-event:

```bash
nano ./src/Components/Demo.Domain/Events/NewCustomerDomainEvent.cs
```

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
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

Next, create the following test WebApi controller:

```bash
nano ./src/Demo.WebApi/Controllers/ExtensionsController.cs
```

```C#
using System.Threading.Tasks;
using Demo.Domain.Events;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/messaging/extensions")]
    [ApiController]
    public class ExtensionsController : ControllerBase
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
```

Invoke test controller URL after running the WebApi project:

```bash
cd ./src/Demo.WebApi
dotnet run
curl http://localhost:5000/api/messaging/extensions/new-customer
```

Then verify that the log message recorded by the example publisher is written to the console:

![image](./img/messaging/publisher.console.log.png)

If the Bootstrap logs are expanded for the Messaging Plugin to display the MessageDispatchModule logs, a child collection lists all the found message Publishers and which ones are configured:

![IMAGE](img/messaging/configured.publishers.log.png)