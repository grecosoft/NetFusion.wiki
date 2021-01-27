# Messaging - Enrichers

Message enrichers are classes that can be registered during the bootstrap process and called before a message is published.  These classes are used to add properties to the message before sent to all registered message publishers.  By default, two enrichers are added that set the date the message was published and a correlation value.

| NuGet Packages | NetFusion.Messaging                |
| -------------- | ---------------------------------- |
| Types          | MessageEnricher, IAttributedEntity |
| Source Code    | NetFusion-Examples/Source/CQRS     |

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
    services.CompositeContainer(_configuration, new SerilogExtendedLogger())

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

![IMAGE](./img/lightbulb-icon.png)**Note:**  *The above code is adding the new enricher but not first clearing.  The NetFusion.Messaging plug-in automatically adds the DatePublishedEnricher and CorrelationEnricher.  If these default enrichers are not desired, the ClearEnrichers method must first be called.*

---

Test the above configuration by invoking the test controller after running the WebApi project:

```bash
cd ./src/Demo.WebApi
dotnet run
curl http://localhost:5000/api/messaging/extensions/new-customer
```

Then verify the log message written to the console by the example publisher implemented in the last topic.  Since the *ExamplePublisher* logs the messages as JSON, you will see the newly added property containing the machine name:

![image](./img/messaging/enricher.console.log.png)
