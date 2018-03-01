

## Message Enrichers
Message enrichers are classes that can be registered during the bootstrap process and called before a message is published.  These classes are used to add properties to the message before it is sent to all registered message publishers.  By default two enrichers are added that set the date the event was published and a correlation value.  Since messages are based on the **IAttributedEntity** interface, messages support a dynamic set of values to which enrichers can add values.

The following example will add the computer name to each published message.

Add the following class to a directory named "Enrichers" to the Demo.Infra project.

* $ mkdir ./src/Demo.Infra/Enrichers
* $ > ./src/Demo.Infra/Enrichers/MachineNameEnricher.cs
* $ nano ./src/Demo.Infra/Enrichers/MachineNameEnricher.cs

```C#
using System;
using System.Threading.Tasks;
using NetFusion.Messaging.Types;
using NetFusion.Messaging.Enrichers;

namespace Demo.Infra.Enrichers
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
...

using NetFusion.Messaging.Config;
using Demo.Infra.Enrichers;

... 

.WithConfig((MessagingConfig config) => {
    config.AddMessageEnricher<MachineNameEnricher>();
})
```

Verify that the enricher was invoked by looking at the message recorded in the log:

![IMAGE](./img/core/messaging/tutorial/MessageEnricher.png) 

