# Messaging: Domain Events
The **IMessagingService** interface is used to publish Domain-Events.  For in-process message consumers, the message handler can be either synchronous or asynchronous.  From the publisher's perspective, all domain-events appear to be published asynchronously.  This completely decouples the publisher from the consumer.  This concern is removed from the publisher and is the responsibility of the message dispatcher.

### Publishing Domain Events 
Publishing a domain event is similar to publishing a command.  However, a domain event does not have a result type and can have multiple consumer handlers.  There can be a combination of both synchronous and asynchronous handlers for a given domain event.  This example will publish a domain event when the **GetRange** command is handled to notify other application components.  

Add the NetFusion.Messaging.Types package to the Demo.Domain project:
* $ dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Messaging.Types

Create a domain event named **NumberStatesReceived** within a directory named "Events" within the Demo.Domain project:

* $ mkdir ./src/Demo.Domain/Events
* $ > ./src/Demo.Domain/Events/NumberStatesReceived.cs
* $ nano ./src/Demo.Domain/Events/NumberStatesReceived.cs

```C#
using NetFusion.Messaging.Types;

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

* $ nano ./src/Demo.Infra/Ports/StateRetrievalPort.cs

```C#
using System.Threading.Tasks;
using Demo.Api.Commands;
using Demo.Api.Models;
using NetFusion.Messaging;
using System.Linq;
using Demo.Infra.Contracts;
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

Create a new service named **StateShippingService** that will subscribe to the **NumberStatesReceived** domain event.  Within the Demo.App project, create a directory named "Services" and add the following class:

* dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Messaging
* $ mkdir ./src/Demo.App/Services
* $ > ./src/Demo.App/Services/StateShippingService.cs

```C#
using Demo.Domain.Events;
using NetFusion.Messaging;
using Microsoft.Extensions.Logging;

namespace Demo.Infra.Services
{
    public class StateShippingService : IMessageConsumer
    {
        private ILogger<StateShippingService> _logger;

        public StateShippingService(ILogger<StateShippingService> logger) 
        {
            _logger = logger;
        }

		[InProcessHandler]
		public void WhenStatesReceived(NumberStatesReceived stateEvt)
		{
		  _logger.LogInformation("Domain-Event Received")
		}
	}
}
```

Execute the following to make a call to the controller and verify the log message:

![IMAGE](./img/core/messaging/tutorial/DomainEventHandler.png)
![IMAGE](./img/core/messaging/tutorial/DomainEventHandlerLogMessage.png)