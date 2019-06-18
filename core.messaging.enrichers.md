# Messaging - Enrichers

Message enrichers are classes that can be registered during the bootstrap process and called before a message is published.  These classes are used to add properties to the message before it is sent to all registered message publishers.  By default two enrichers are added that set the date the event was published and a correlation value.  Since messages are based on the *IAttributedEntity* interface, messages support a dynamic set of values to which enrichers can add values.

The following example will add the computer name to each published message.  Note that is example is a continuation of the code created in the *Message Publishers* section of the documentation.

Add the following class to the *Demo.Infra* project.

```bash
touch ./src/Demo.Infra/MachineNameEnricher.cs
nano ./src/Demo.Infra/MachineNameEnricher.cs
```

```C#
using System;
using System.Threading.Tasks;
using NetFusion.Messaging.Types;
using NetFusion.Messaging.Enrichers;

namespace Demo.Infra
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

```bash
nano ./src/Demo.WebApi/Startup.cs
```

```C#
public void ConfigureServices(IServiceCollection services)
{        
    services.CompositeAppBuilder(_loggerFactory, _configuration)
        
        .AddSettings()
        .AddMessaging()              
        .InitPluginConfig<MessageDispatchConfig>(config =>
        {
            config.ClearPublishers();
            config.AddPublisher<ExamplePublisher>();
            config.AddEnricher<MachineNameEnricher>();
        })

        .AddPlugin<CorePlugin>()
        .InitPluginConfig<ValidRangeConfig>(
            range => range.SetRange(1000, 5000))
        
        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Build();

    services.AddMvc();
}
```

Note that the above code is adding the new enricher but not first clearing.  The *NetFusion.Messaging* plugin automatically adds the *DateReceivedEnricher* and *CorrelationEnricher* and must first be cleared if not desired.  Enrichers can be cleared by calling *ClearMessageEnrichers*.

Test the above configuration by invoking the test controller after running the WebApi project:

```bash
curl http://localhost:5000/api/messaging/extensions/new-customer
```

Then verify that the log message written by the example publisher to the console.  Since the *ExamplePublisher* logs the messages as JSON, you should see the newly added property containing the machine name:

![image](./img/messaging/enricher.console.log.png)