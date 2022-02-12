# Messaging - Enrichers

Message enrichers are classes that can be registered during the bootstrap process and called before a message is published.  These classes are used to add key/value pairs to the message before sending to all registered message publishers.  By default, two enrichers are added that set the date and time the message was published and a correlation value.

| NuGet Packages | NetFusion.Messaging                |
| -------------- | ---------------------------------- |
| Types          | MessageEnricher                    |

---

![IMAGE](./img/lightbulb-icon.png)Since messages are based on the *IMessage* interface, messages support a set of key/value pairs to which enrichers can add values without having to change the structure of the message.

---

The following example will add the computer name to each published message.  Note that this example is a continuation of the code created in the *Message Publishers* section of the documentation.

Add the following class to the *Demo.Infra* project.

```bash
nano ./src/Components/Demo.Infra/MachineNameEnricher.cs
```

```C#
using System;
using System.Threading.Tasks;
using NetFusion.Messaging.Enrichers;
using NetFusion.Messaging.Types.Attributes;
using NetFusion.Messaging.Types.Contracts;

namespace Demo.Infra
{
    public class MachineNameEnricher : IMessageEnricher
    {
        public Task EnrichAsync(IMessage message)
        {
            message.Attributes.SetStringValue("MachineName", Environment.MachineName);
            return Task.CompletedTask;
        }
    }
}
```

Enrichers need to be registered during the bootstrap process as follows:

```bash
nano ./src/Demo.WebApi/Program.cs
```

```C#
// ..

builder.Services.CompositeContainer(builder.Configuration, new SerilogExtendedLogger())
    .AddMessaging()

    .InitPluginConfig<MessageDispatchConfig>(config =>
    {
        config.ClearPublishers();
        config.AddEnricher<MachineNameEnricher>();
    })

    .AddPlugin<InfraPlugin>()
    .AddPlugin<AppPlugin>()
    .AddPlugin<DomainPlugin>()
    .AddPlugin<WebApiPlugin>()
    .Compose();

// ..
```

---

![IMAGE](./img/lightbulb-icon.png)**Note:**  *The above code is adding the new enricher but not first clearing.  The NetFusion.Messaging plug-in automatically adds the DatePublishedEnricher and CorrelationEnricher.  If these default enrichers are not desired, the ClearEnrichers method must first be called.*

---

Add the following domain-event:

``` bash
nano ./src/Demo.Domain/Events/NewCustomerDomainEvent.cs
```

``` C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class NewCustomerDomainEvent : DomainEvent
    {
        public string FirstName { get; }
        public string LastName { get; }

        public NewCustomerDomainEvent(string firstName, string lastName)
        {
            FirstName = firstName;
            LastName = lastName;
        }
    }
}

```

Add the following test controller:

``` bash
nano ./src/Demo.WebApi/Controllers/ExtensionsController.cs
```

``` C#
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
            var registration = new NewCustomerDomainEvent("Lisa", "Smith");
            return _messaging.PublishAsync(registration);
        }
    }
}
```

Test the above configuration by invoking the test controller after running the WebApi project:

```bash
cd ./src/Demo.WebApi
dotnet run
curl http://localhost:5000/api/messaging/extensions/new-customer
```

Since the *ExamplePublisher* logs the messages as JSON, you will see the newly added property containing the machine name:

![image](./img/messaging/enricher.console.log.png)
