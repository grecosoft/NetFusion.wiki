# Messaging - Publishers

Message publishers are responsible for delivering messages to consumers.  There can be multiple registered publishers used to dispatch messages.  

| nuget    | NetFusion.Messaging                                   |
| -------- | ----------------------------------------------------- |
| types    | MessagePublisher, IntegrationTypes, MessageDispatchConfig |                    |

---

![IMAGE](./img/lightbulb-icon.png)By default, the *InProcessMessage* publisher is registered and is responsible for delivering messages to subscribers contained within the same process and the publisher.  This is the publisher used by the messaging code examples shown thus far.

---

Additional message publishers can be added to dispatch messages to external subscribers using technologies such as *RabbitMQ*, *Redis*, and/or *AMQP*.  Moving the determination of how a message is delivered from the *IMessagingService* implementation to publishers provides a single unified interface for sending commands and publishing domain-events to multiple destinations.

The following code shows clearing all default message publishers and manually adding a publisher used for demonstration.  The demonstration publisher simply logs the correlation ID of the message.

Create the following message publisher:

```bash
# Note that the following assumes Demo is the current working directory
dotnet add ./src/Components/Demo.Infra/Demo.Infra.csproj package NetFusion.Messaging 
touch ./src/Components/Demo.Infra/ExamplePublisher.cs
nano ./src/Components/Demo.Infra/ExamplePublisher.cs
```

```C#
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using NetFusion.Messaging.Internal;
using NetFusion.Messaging.Types;

namespace Demo.Infra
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
public void ConfigureServices(IServiceCollection services)
{        
    services.CompositeContainer(_configuration)
        
        .AddSettings()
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

    services.AddMvc();
}
```

---

![IMAGE](./img/lightbulb-icon.png) **NOTE:**  *After running this example, make sure that the call to clear any registered providers and adding the example provider are removed or commented out.  If not, other examples will not correctly function.*

---

Test the above configuration by completing the following:

Create the following test domain-event:

```bash
touch ./src/Components/Demo.Domain/Events/NewCustomerDomainEvent.cs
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
touch ./src/Demo.WebApi/Controllers/ExtensionsController.cs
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

Then verify that the log message written by the example publisher is written to the console:

![image](./img/messaging/publisher.console.log.png)