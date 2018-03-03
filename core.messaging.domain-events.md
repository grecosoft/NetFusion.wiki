# Messaging: Domain Events
The **IMessagingService** interface is used to publish Domain-Events.  For in-process message consumers, the message handler can be either synchronous or asynchronous.  From the publisher's perspective, all domain-events appear to be published asynchronously.  This completely decouples the publisher from the consumer.  This concern is removed from the publisher and is the responsibility of the message dispatcher.

### Publishing Domain Events 
Publishing a domain event is similar to publishing a command.  However, a domain event does not have a result type and can have multiple consumer handlers.  There can be a combination of both synchronous and asynchronous handlers for a given domain event.  This example will publish a domain event when the **GetRange** command is handled to notify other application components.  

Add the NetFusion.Messaging.Types package to the Demo.App project:
* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Messaging.Types

Create a domain event named **ValueRangeUpdated** within a directory named "Events" within the Demo.App project:

* $ mkdir ./src/Demo.App/Events
* $ > ./src/Demo.App/Events/NumberValueRangeUpdated.cs
* $ nano ./src/Demo.App/Events/NumberValueRangeUpdated.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.App.Events
{
    public class NumberValueRangeUpdated : DomainEvent
    {
        public int[] NewRangeValues { get; }

        public NumberValueRangeUpdated(int[] newRangeValues)
        {
            NewRangeValues = newRangeValues;
        }
    }
}
```

Update the **RangePort** class to publish a domain-event when a valid range is submitted.

* $ nano ./src/Demo.App/Ports/RangePort.cs

```C#
using Demo.Api.Commands;
using Demo.App.Events;
using Demo.Api.Models;
using Demo.App.Contracts;
using NetFusion.Messaging;
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Demo.App.Ports
{
    public class RangePort : IMessageConsumer
    {
        private static int[] Ranges = new int[] { 10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130 };
        private readonly IMessagingService _messagingSrv;
        private readonly IRangeDataAdapter _rangeDataAdapter;


        public RangePort(
            IMessagingService messagingSrv,
            IRangeDataAdapter rangeDataAdapter)
        {
            _messagingSrv = messagingSrv;
            _rangeDataAdapter = rangeDataAdapter;
        }

		// ...

        [InProcessHandler]
        public async Task<RangeSummary> WhenRangeUpdated(SetValidValues command)
        {
            int[] invalidRangeValues = await _rangeDataAdapter.ReadInvalidRangeValues();
            var invalidValues = invalidRangeValues.Where(v => command.Values.Contains(v));

            Ranges = command.Values;
            var summary = new RangeSummary
            {
                Average = Ranges.Average(),
                Min = Ranges.Min(),
                Max = Ranges.Max()
            };

            if (invalidValues.Any())
            {
                throw new InvalidOperationException("Invalid value submitted.");
            }

            var rangeUpdateEvent = new NumberValueRangeUpdated(command.Values);
            await _messagingSrv.PublishAsync(rangeUpdateEvent);

            return summary;
        }
    }
}
```

Create a new service named **RangeCalcService** that will subscribe to the **NumberValueRangeUpdated** domain event.  Within the Demo.App project, create a directory named "Services" and add the following class:

* $ mkdir ./src/Demo.App/Services
* $ > ./src/Demo.App/Services/RangeCalcService.cs
* $ nano ./src/Demo.App/Services/RangeCalcService.cs

```C#
using Microsoft.Extensions.Logging;
using NetFusion.Messaging;
using Demo.App.Events;
using System.Linq;

namespace Demo.App.Services
{
    public class RangeCalcService : IMessageConsumer
    {
        private ILogger<RangeCalcService> _logger;

        public RangeCalcService(ILogger<RangeCalcService> logger)
        {
            _logger = logger;
        }

        [InProcessHandler]
        public void OnApplyCalc(NumberValueRangeUpdated domainEvt)
        {
            int total = domainEvt.NewRangeValues.Sum();
            _logger.LogDebug($"The total for submitted values: {total}");
        }
    }
}
```

Execute the following to make a call to the controller and verify the log message:

![IMAGE](./img/core/messaging/CommandRequestToPublishEvent.png)
![IMAGE](./img/core/messaging/DomainEventLog.png)

Note that the verbose log shows the message and the consumers to which the message was dispatched.  If there were more than one handler for the domain event, the Dispatchers property would contain an entry for each consumer.