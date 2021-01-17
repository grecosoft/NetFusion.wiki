# Messaging - Enrichers

Message enrichers are classes that can be registered during the bootstrap process and called before a message is published.  These classes are used to add properties to the message before it is sent to all registered message publishers.  By default, two enrichers are added that set the date the event was published and a correlation value.

| nuget    | NetFusion.Messaging                                   |
| -------- | ----------------------------------------------------- |
| types    | MessageEnricher, IAttributedEntity                    |

---

![IMAGE](./img/lightbulb-icon.png)Since messages are based on the *IMessage* interface, messages support a set of key/value pairs to which enrichers can add values without having to change the structure of the message.

---

The following example will add the computer name to each published message.  Note that is example is a continuation of the code created in the *Message Publishers* section of the documentation.

Add the following class to the *Demo.Infra* project.

```bash
touch ./src/Components/Demo.Infra/MachineNameEnricher.cs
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
    public class MachineNameEnricher : MessageEnricher
    {
        public override Task EnrichAsync(IMessage message)
        {
            message.Attributes.SetStringValue("MachineName", Environment.MachineName);
            return base.EnrichAsync(message);
        }
    }
}
```

Enrichers need to be registered during the bootstrap process as follows:

```bash
nano ./src/Demo.WebApi/Startup.cs
```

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
            config.AddEnricher<MachineNameEnricher>();
        })

        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddControllers(); 
}
```

---

![IMAGE](./img/lightbulb-icon.png)**Note:**  *the above code is adding the new enricher but not first clearing.  The NetFusion.Messaging plugin automatically adds the DatePublishedEnricher and CorrelationEnricher and must first be cleared if not desired.  Enrichers can be cleared by calling ClearMessageEnrichers.*

---

Test the above configuration by invoking the test controller after running the WebApi project:

```bash
cd ./src/Demo.WebApi
dotnet run
curl http://localhost:5000/api/messaging/extensions/new-customer
```

Then verify that the log message written by the example publisher to the console.  Since the *ExamplePublisher* logs the messages as JSON, you should see the newly added property containing the machine name:

![image](./img/messaging/enricher.console.log.png)
