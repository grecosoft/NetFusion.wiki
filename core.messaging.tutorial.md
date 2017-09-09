# Messaging - Tutorial

This tutorial provides information on publishing in-process messages to consumers.  In-process messages provide a way of decoupling the publisher from the consumer.  This tutorial discusses delivering messages to consumers that are in the same process as the publisher.  The NetFusion.RabbitMQ plug-in implements publishing messages to out of process message consumers subscribing to a central message bus.

## Message Publishing
All messages are published to consumers using the ***PublishAsync*** *method of the **IMessagingService** interface.  For in-process message consumers, the message handler can be either synchronous or asynchronous.  From the publisher's perspective, all messages appear to be published asynchronously.  This completely decouples the publisher from the consumer.  This concern is removed from the publisher and is the responsibility of the message dispatcher.

### Publishing Commands (Synchronous Handler)
The first example will be publishing a command to a consumer having a synchronous message handler.  Commands are often part of the external API used to communicate with services and domain entities.  For this reason, this tutorial places the commands within the Demo.Api project.  

Messages derive from interfaces and base classes defined within the NetFusion.Domain.Messaging assembly.  Add the corresponding NuGet package to the Demo.Api project:

* Navigate to the StarterApp directory
* $ dotnet add ./src/Demo.Api/Demo.Api.csproj package NetFusion.Domain.Messaging

Create a command named **GetRange** and add it to a directory named "Commands" within the Domain.Api project.

```C#
using Demo.Proxy.Models;
using NetFusion.Domain.Messaging;

namespace Demo.Aip.Commands
{
    public class GetRange : Command<ValidRange>
    {
        public int MinValue { get; }
        public int MaxValue { get; }

        public GetRange(
            int minValue,
            int maxValue)
        {
            this.MinValue = minValue;
            this.MaxValue = maxValue;
        }
    }
}
```

In addition, create a directory named "Models" then add the following class definition:

```C#
namespace Demo.Proxy.Models
{
    public class ValidRange
    {
        public int MinValue { get; set; }
        public int MaxValue { get; set; }
        public int[] Values { get; set; }
    }
}
```

The above two class definitions define a command with two properties and a response type of **ValidRange**.

Next, define the consumer responsible for handling the command.  When a command is published, a check is made to validate that there is only one consumer.  A port is a common term in DDD for a service component handling commands that are submitted by consumers.  The port transforms the command into calls to services, domain services, domain entities, or repositories.  In this example, a Web Api controller will be the component publishing the event.

The port component for this example will be placed in the Demo.Infrastructure project.  Add the following NuGet packages to this project:

* Navigate to the StarterApp directory.
* $ dotnet add ./src/Domain.Infrastructure/Domain.Infrastructure.csproj package NetFusion.Domain.Messaging
* $ dotnet add ./src/Domain.Infrastructure/Domain.Infrastructure.csproj package NetFusion.Messaging

If not already preset, add a reference to the Domain.Api project defining the command:
* $ dotnet add ./src/Domain.Infrastructure/Domain.Infrastructure.csproj reference ./src/Domain.Proxy/Domain.Api.csproj

Create a directory named "Ports" and add the following class definition:

```C#
using Demo.Domain.Configs;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using NetFusion.Messaging;
using System.Linq;

namespace Demo.Infrastructure.Ports
{
    public class RangePort : IMessageConsumer
    {
        private ApplicationInfo AppInfo { get; }
       
        public RangePort(ApplicationInfo appInfo)
        {
            this.AppInfo = appInfo;
        }

        [InProcessHandler]
        public ValidRange WhenRangeRequested(GetRange command)
        {
            var range = new ValidRange {
                Values = AppInfo.Ranges.Where(v => command.MinValue <= v && v <= command.MaxValue).ToArray()
            };

            range.MinValue = range.Values.Min();
            range.MaxValue = range.Values.Max();

            return range;
        }  
    }
}	
```

Note that any component can be an message consumer by implementing the **IMessageConsumer** marker interface and decorating the message handler method with the **InProcessAttribute**.

To test the above code, add the following controller to the WebApiHost project.  The following project and package also need to be added to the WebApiHost project (if not already done so):

* $ dotnet add ./src/WebApiHost/WebApiHost.csproj reference ./src/Demo.Api/Demo.Api.csproj
* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.Messaging

```C#
using System.Threading.Tasks;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class RangeController : Controller
    {
        private readonly IMessagingService _messagingSrv;

        public RangeController(IMessagingService messagingSrv)
        {
            _messagingSrv = messagingSrv;
        }

        [HttpGet("min/{minValue}/max/{maxValue}")]
        public Task<ValidRange> GetAcceptedRange(int minValue, int maxValue)
        {
            var command = new GetRange(minValue, maxValue);
            return _messagingSrv.PublishAsync(command);
        }
    }
}
```

Lastly, submit a web request as follows:

![IMAGE](./img/core/messaging/tutorial/SynchronousMessageHandler.png)


### Publishing Commands (Asynchronous Handler) 
This method shows a command being handled by an asynchronous consumer method.  For this example, the handler requires making a call out to the Web to retrieve data in a JSON formatted response.  The only difference from the prior example is the message handler now returns a task representing a future result.

Add a command response type named **StateList** to the "Models" directory of the Domain.Proxy project.

```C#
namespace Demo.Proxy.Models
{
    public class StateList 
    {
        public StateItem[] States { get; set;}
    }

    public class StateItem 
    {
        public string Abbreviation { get; set; }
        public string Name { get; set; }
    }
}
```

Create a command named **GetStateList** within the "Command" directory of the Domain.Api project. 

```C#
using Demo.Proxy.Models;
using NetFusion.Domain.Messaging;

namespace Demo.Proxy.Commands
{
    public class GetStateList : Command<StateList>
    {
        public string[] Filter { get; }

        public GetStateList(params string[] filter)
        {
            this.Filter = filter;
        }
    }
}
```

The asynchronous call to download the JSON file will be placed in an adapter to which the command handler will delegate.  The adapter will implement an interface named **IStateDataAdapter**.  Within the Demo.Infrastructure project, create a directory named "Contracts" and add the following:

```C#
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Demo.Infrastructure.Contracts
{
    public interface IStateDataAdapter
    {
        Task<Dictionary<string, string>> ReadStateData();
    }
}
```

Create a directory named "Adapters" within the Demo.Infrastructure project and add the following class:

```C#
using System.Collections.Generic;
using System.Net.Http;
using System.Threading.Tasks;
using Demo.Domain.Configs;
using Demo.Infrastructure.Contracts;
using Newtonsoft.Json;

namespace Demo.Infrastructure.Adapters
{
    public class StateDataAdapter : IStateDataAdapter
    {
        private ApplicationInfo AppInfo { get; }

        public StateDataAdapter(ApplicationInfo appInfo)
        {
            this.AppInfo = appInfo;
        }

        public async Task<Dictionary<string, string>> ReadStateData()
        {
            var httpClient = new HttpClient();
            
            HttpResponseMessage response = await httpClient.GetAsync(AppInfo.StateListUrl);
            response.EnsureSuccessStatusCode();
            string responseBody = await response.Content.ReadAsStringAsync();

            return JsonConvert.DeserializeObject<Dictionary<string, string>>(responseBody);
        }
    }
}
```

The port component will delegate to the **IStateDataAdapter** implementation when handling the command.  Since the port will delegate by using dependency-injection, the adapter and all future adapters must be added to the container.  Add the following convention based registration module to the "Adapters" folder of the Domain.Infrastructure project:

```C#
using Autofac;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infrastructure.Adapters
{
    public class AdapterModule : PluginModule
    {
        public override void ScanPlugin(TypeRegistration registration)
        {
            registration.PluginTypes.Where(t => t.Name.EndsWith("Adapter", System.StringComparison.Ordinal))
                .AsImplementedInterfaces()
                .InstancePerLifetimeScope();
        }
    }
}
```

Lastly, add the asynchronous command message handler to the "Ports" directory of the Demo.Infrastructure project:

```C#
using System.Threading.Tasks;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using NetFusion.Messaging;
using System.Linq;
using Demo.Infrastructure.Contracts;
using Demo.Domain.Repositories;

namespace Demo.Infrastructure
{
    public class StateRetrievalPort : IMessageConsumer
	{
		private IStateDataAdapter StateDataAdapter { get; }
			
		public StateRetrievalPort(
			IStateDataAdapter stateDataAdapter,
			IStateInfoRepository stateInfoRep,
			IMessagingService messagingSrv)
		{
			this.StateDataAdapter = stateDataAdapter;
		}
	
		[InProcessHandler]
		public async Task<StateList> ListOfMatchingStatesRequested(GetStateList command)
		{
			var values = await StateDataAdapter.ReadStateData();
				
			return new StateList
			{
				States = values.Select(kv => new StateItem
				{
					Abbreviation = kv.Key,
					Name = kv.Value
				}).ToArray()
			};
		}
	}
}
```

To test publishing the command, add the following controller to the WebApiHost project:

```C#
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;
using System.Threading.Tasks;
using Demo.Proxy.Models;
using Demo.Proxy.Commands;

namespace WebApiHost.Controllers
{
	[Route("api/[controller]")]
	public class StateController : Controller
	{
		private IMessagingService MessageSrv { get; }
		
		public StateController(IMessagingService messageSrv)
		{
			this.MessageSrv = messageSrv;
		}
		
		[HttpGet("list/all")]
		public Task<StateList> GetStateListing()
		{
			var command = new GetStateList();
			return MessageSrv.PublishAsync(command);
		}
	}
}
```

Execute the following to make a call to the controller:

![IMAGE](./img/core/messaging/tutorial/AsynchronousMessageHandler.png)

### Publishing Domain Events 
Publishing a domain event is similar to publishing a command.  However, a domain event does not have a result type and can have multiple consumer handlers.  There can be a combination of both synchronous and asynchronous handlers for a given domain event.  This example will publish a domain event when the **GetRange** command is handled to notify other application components.  

Add the NetFusion.Messaging package to the Demo.Domain project:
* $ dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Domain.Messaging

Create a domain event named **NumberStatesReceived** within a directory named "Events" within the Demo.Domain project:

```C#
using NetFusion.Domain.Messaging;

namespace Demo.Domain.Events
{
    public class NumberStatesReceived : DomainEvent
    {
        public int Count { get; }

        public NumberStatesReceived(int count)
        {
            this.Count = count;
        }
    }
}
```

Update the **StateRetrievalPort** class to publish a domain event when there are results:

```C#
using System.Threading.Tasks;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using NetFusion.Messaging;
using System.Linq;
using Demo.Infrastructure.Contracts;
using Demo.Domain.Repositories;
using Demo.Domain.Events;

namespace Demo.Infrastructure
{
	public class StateRetrievalPort : IMessageConsumer
	{
		private IStateDataAdapter StateDataAdapter { get; }
		private IMessagingService MessagingSrv { get; }
			
		public StateRetrievalPort(
			IStateDataAdapter stateDataAdapter,
		    IMessagingService messagingSrv)
		{
			this.StateDataAdapter = stateDataAdapter;
		    this.MessagingSrv = messagingSrv;
		}
	
		[InProcessHandler]
		public async Task<StateList> ListOfMatchingStatesRequested(GetStateList command)
		{
			var values = await StateDataAdapter.ReadStateData();
				
			if (values.Any())
			{
			    var numStatesEvt = new NumberStatesReceived(values.Count());
			    await MessagingSrv.PublishAsync(numStatesEvt);
			}
				
			return new StateList
			{
				States = values.Select(kv => new StateItem
				{
					Abbreviation = kv.Key,
					Name = kv.Value
				}).ToArray()
			};
		}
	}
}
```

Create a new service named **StateShippingService** that will subscribe to the **NumberStatesReceived** domain event.  Within the Demo.Infrastructure project, create a directory named "Services" and add the following class:

```C#
using Demo.Domain.Events;
using NetFusion.Messaging;

namespace Demo.Infrastructure.Services
{
    public class StateShippingService : IMessageConsumer
    {
		[InProcessHandler]
		public void WhenStatesReceived(NumberStatesReceived stateEvt)
		{
		  // This method can also be asynchronous and return a 
		  // task to indicate a future result.
		}
	}
}
```

Set a breakpoint on the above message handler and Execute the following to make a call to the controller:

![IMAGE](./img/core/messaging/tutorial/DomainEventHandler.png)
![IMAGE](./img/core/messaging/tutorial/DomainEventHandlerBreakPoint.png)

## Message Enrichers
Message enrichers are classes that can be registered during the bootstrap process and called before a message is published.  These classes are used to add properties to the message before it is sent to all registered message publishers.  By default two enrichers are added that set the date the event was published and a correlation value.  Since messages are based on the **IAttributedEntity** interface, messages support a dynamic set of values to which enrichers can add values.

The following example will add the computer name to each published message.

Add the following class to a directory named "Enrichers" to the Demo.Infrastructure project.

```C#
using System;
using System.Threading.Tasks;
using NetFusion.Domain.Messaging;
using NetFusion.Messaging.Enrichers;

namespace Demo.Infrastructure.Enrichers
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
.WithConfig((MessagingConfig config) => {
    config.AddMessageEnricher<MachineNameEnricher>();
})
```

To verify that the enricher was invoked, add a breakpoint to any of the message handlers and inspect the dynamic set of key/values associated with the message.

