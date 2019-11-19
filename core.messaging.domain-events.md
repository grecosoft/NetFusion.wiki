# Messaging - Domain Events

The *IMessagingService* interface is used to publish Domain-Events.  For in-process message consumers, the message handler can be either synchronous or asynchronous.  Domain events are used to notify other components within the same service or other Microservices of a change to the state managed by the Microservice.

---

![IMAGE](./img/lightbulb-icon.png)From the publisher's perspective, all domain-events appear to be published asynchronously.  This completely decouples the publisher from the consumer.  This concern is removed from the publisher and is the responsibility of the message dispatcher.  

---

Note that the code examples are a continuation of the examples completed within the *Commands* section.

## Publishing Domain Events

Publishing a domain event is similar to sending a command.  However, a domain event does not have a result type and can have multiple consumer handlers.  

---

![IMAGE](./img/lightbulb-icon.png)There can be a combination of both synchronous and asynchronous handlers for a given domain event.  

---

This example will publish a domain event to notify other application components of valid or invalid auto registrations.  Create the following two domain events within the *Demo.Domain* project:

``` bash
# Assumes current working directory is Demo
touch ./src/Components/Demo.Domain/Events/RegistrationPassedEvent.cs
nano ./src/Components/Demo.Domain/Events/RegistrationPassedEvent.cs
```

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class RegistrationPassedEvent : DomainEvent
    {
        public string ReferenceNumber { get; }
        public string State { get; }

        public RegistrationPassedEvent(
            string referenceNumber,
            string state)
        {
            ReferenceNumber = referenceNumber;
            State = state;
        }
    }
}
```

``` bash
touch ./src/Components/Demo.Domain/Events/RegistrationFailedEvent.cs
nano ./src/Components/Demo.Domain/Events/RegistrationFailedEvent.cs
```

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class RegistrationFailedEvent : DomainEvent
    {
        public string ReferenceNumber { get; }
        public string Make { get; }
        public string Model { get; }
        public int Year { get; set; }

        public RegistrationFailedEvent(
            string referenceNumber,
            string make,
            string model,
            int year)
        {
            ReferenceNumber = referenceNumber;
            Make = make;
            Model = model;
            Year = year;
        }
    }
}
```

Update the *AutoRegistrationHandler* class to publish a domain-event based on the resulting status.

``` bash
rm ./src/Components/Demo.App/Handlers/AutoRegistrationHandler.cs
touch ./src/Components/Demo.App/Handlers/AutoRegistrationHandler.cs
nano ./src/Components/Demo.App/Handlers/AutoRegistrationHandler.cs
```

```C#
using System;
using System.Threading.Tasks;
using Demo.Domain.Commands;
using Demo.Domain.Events;
using Demo.Domain.Entities;
using Demo.Domain.Adapters;
using System.Linq;
using NetFusion.Messaging;

namespace Demo.App.Handlers
{
    public class AutoRegistrationHandler : IMessageConsumer
    {
        private readonly IMessagingService _messaging;
        private readonly IRegistrationDataAdapter _adapter;

        public AutoRegistrationHandler(
            IMessagingService messaging,
            IRegistrationDataAdapter adapter)
        {
            _messaging = messaging;
             _adapter = adapter;
        }

        [InProcessHandler]
        public async Task<RegistrationStatus> RegisterAuto(RegisterAutoCommand command)
        {
            if (command.Year < 2000)
            {
                throw new InvalidOperationException(
                    "Cars must be newer than the 2000 model year.");
            }

            AutoInfo[] validModels = await _adapter.GetValidModelsAsync(command.Year);

            var status = new RegistrationStatus {
                IsSuccess = IsValidMakeAndModel(command, validModels),
                ReferenceNumber = Guid.NewGuid().ToString(),
                DateAccountActive = DateTime.UtcNow
            };

            await NotifyPassedRegistration(status, command);
            await NotifyFailedRegistration(status, command);

            return status;
        }

        private static bool IsValidMakeAndModel(RegisterAutoCommand command,
            AutoInfo[] validModels)
        {
            return validModels.Any(
                m => m.Make == command.Make &&
                m.Model == command.Model);
        }

        private Task NotifyPassedRegistration(
            RegistrationStatus status, 
            RegisterAutoCommand command)
        {
            if (status.IsSuccess)
            {
                var passedEvent = new RegistrationPassedEvent(
                    status.ReferenceNumber, command.State);

                return _messaging.PublishAsync(passedEvent);
            }
            return Task.CompletedTask;
        }

        private Task NotifyFailedRegistration(
            RegistrationStatus status, 
            RegisterAutoCommand command)
        {
            if (!status.IsSuccess)
            {
                var failedEvent = new RegistrationFailedEvent(
                    status.ReferenceNumber, 
                    command.Make, command.Model,
                    command.Year);

                return _messaging.PublishAsync(failedEvent);
            }
            return Task.CompletedTask;
        }
    }
}
```

Create two services to subscribe to the above domain-events:

``` bash
touch ./src/Components/Demo.App/Services/FulfillmentService.cs
nano ./src/Components/Demo.App/Services/FulfillmentService.cs
```

```C#
using Demo.Domain.Events;
using Microsoft.Extensions.Logging;
using NetFusion.Messaging;

namespace Demo.App.Services
{
    public class FulfillmentService : IMessageConsumer
    {
        private readonly ILogger _logger;

        public FulfillmentService(
            ILoggerFactory loggerFactory)
        {
            _logger = loggerFactory.CreateLogger(
                "Registration Fulfillment");
        }

        [InProcessHandler]
        public void FinishRegistration(
            RegistrationPassedEvent passedEvent)
        {
            _logger.LogDebug("Reference Number: {refNum}",
                 passedEvent.ReferenceNumber);

            // React to domain-event by calling repositories,
            // services and domain-entities.
        }
    }
}
```

```bash
touch ./src/Components/Demo.App/Services/FollowupService.cs
nano ./src/Components/Demo.App/Services/FollowupService.cs
```

```C#
using System;
using System.Linq;
using System.Threading.Tasks; has changed.  
using Demo.Domain.Adapters;
using Demo.Domain.Events;
using Microsoft.Extensions.Logging;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;

namespace Demo.App.Services
{
    public class FollowupService : IMessageConsumer
    {
        private readonly ILogger _logger;
        private readonly IRegistrationDataAdapter _adapter;

        public FollowupService(
            ILoggerFactory loggerFactory,
            IRegistrationDataAdapter adapter)
        {
            _logger = loggerFactory.CreateLogger("Registration Followup");
            _adapter = adapter;
        }

        [InProcessHandler]
        public async Task CheckSimilarModel(
            RegistrationFailedEvent failedEvent)
        {
            if (failedEvent.Make == "Yugo")
            {
                // Exception used to show resulting log:
                throw new InvalidOperationException(
                    "Registration Failed.");
            }

            var models = await _adapter.GetValidModelsAsync(failedEvent.Year);

            var makeModels = models.Where(m => m.Make == failedEvent.Make)
                .ToArray();

            // React to domain-event by calling repositories,
            // services and domain-entities.
            _logger.LogDebug(makeModels.ToIndentedJson());
        }
    }
}
```

As for command handlers, a domain-event handler can be synchronous or asynchronous.  The second event handler shows an example of an asynchronous handler by issuing a HTTP request.

Invoke the controller to verify that the above two services are called based on the status of the registration.  The below will also show the detailed log if an exception were to happen in one of the event handlers.

The following shows an example of submitting a request resulting in the publishing of the passed domain-event:

```bash
cd ./src/Demo.WebApi
dotnet run
```

![image](./img/messaging/domainevent.passed.request.png)

When verbose logging is enabled, the Messaging Plugin logs detailed information about the published domain-event and the handlers:

![image](./img/messaging/domainevent.passed.log.png)

Next, submit a request that will result in the publishing of a failed domain-event:

![image](./img/messaging/domainevent.failed.request.png)

The following shows the corresponding log:

![image](./img/messaging/domainevent.failed.log.png)

Lastly, submit a request that will result in an exception being thrown from an event handler:

![image](./img/messaging/domainevent.error.request.png)

The following shows the detailed error log:
![image](./img/messaging/domainevent.error.log.png)

---

![IMAGE](./img/lightbulb-icon.png)**Note**:  *the above log shows the messages that were published that lead up to the exception.  In this case, a command was sent that published a domain-event where the handler threw an exception.  In addition, the details of the raised exception are contained on the log written for the domain-event.*

---
