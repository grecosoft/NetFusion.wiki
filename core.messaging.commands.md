# Messaging: Commands
The **IMessagingService** interface is used to send Commands.  For in-process command consumers, the command handler can be either synchronous or asynchronous.  From the publisher's perspective, all commands appear to be published asynchronously.  This completely decouples the publisher from the consumer.  This concern is removed from the publisher and is the responsibility of the message dispatcher.

# Create Demo.Api Project
 Commands are often part of the external API used to communicate with services and domain entities.  For this reason, this tutorial places the commands within the Demo.Api project.  Complete the following steps to add a project named Domain.Api to the StarterApp solution:

* $ dotnet new classlib --output ./src/Demo.Api --name Demo.Api
* $ rm ./src/Demo.Api/Class1.cs 

### Publishing Commands (Synchronous Handler)
The first example will be publishing a command to a consumer having a synchronous message handler. 

Messages derive from interfaces and base classes defined within the NetFusion.Messaging.Types assembly.  Add the corresponding NuGet package to the Demo.Api project:

* Navigate to the StarterApp directory
* $ dotnet add ./src/Demo.Api/Demo.Api.csproj package NetFusion.Messaging.Types

Create a command named **GetRange** and add it to a directory named "Commands" within the Domain.Api project.

* mkdir ./src/Demo.Api/Commands
* > ./src/Demo.Api/Commands/GetRange.cs
* nano ./src/Demo.Api/Commands/GetRange.cs

```C#
using Demo.Api.Models;
using NetFusion.Messaging.Types;

namespace Demo.Api.Commands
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

* mkdir ./src/Demo.Api/Models
* > ./src/Demo.Api/Models/ValidRange.cs
* nano ./src/Demo.Api/Models/ValidRange.cs

```C#
namespace Demo.Api.Models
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

Next, define the consumer responsible for handling the command.  When a command is published, a check is made to validate that there is only one consumer.  A port is a common term in DDD for a service component handling commands that are submitted by consumers.  The port transforms the command into calls to services, domain services, domain entities, and/or repositories.  In this example, a Web Api controller will be the component publishing the event.

The port component for this example will be placed in the Demo.App project.  Add the following NuGet packages to this project:

* Navigate to the StarterApp directory.
* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Messaging.Types
* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Messaging

If not already preset, add a reference to the Demo.Api project defining the command:
* $ dotnet add ./src/Demo.App/Demo.App.csproj reference ./src/Demo.Api/Demo.Api.csproj

Create a directory named "Ports" and add the following class definition:

* mkdir ./src/Demo.App/Ports
* > ./src/Demo.App/Ports/RangePort.cs
* nano ./src/Demo.App/Ports/RangePort.cs

```C#
using Demo.Api.Commands;
using Demo.Api.Models;
using NetFusion.Messaging;
using System.Linq;

namespace Demo.App.Ports
{
    public class RangePort : IMessageConsumer
    {
        private static int[] Ranges = new int[] { 10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130 };
    
        [InProcessHandler]
        public ValidRange WhenRangeRequested(GetRange command)
        {
            var range = new ValidRange {
                Values = Ranges.Where(v => command.MinValue <= v && v <= command.MaxValue).ToArray()
            };

            range.MinValue = range.Values.Min();
            range.MaxValue = range.Values.Max();

            return range;
        }  
    }
}
```

Note that any component can be a message consumer by implementing the **IMessageConsumer** marker interface and decorating the message handler method with **InProcessAttribute**.

To test the above code, add the following controller to the WebApiHost project.  The following project and package also need to be added to the WebApiHost project (if not already done so):

* $ dotnet add ./src/WebApiHost/WebApiHost.csproj reference ./src/Demo.Api/Demo.Api.csproj
* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.Messaging

Next, create the following controller:

* > ./src/WebApiHost/Controllers/RangeController.cs
* nano ./src/WebApiHost/Controllers/RangeController.cs

```C#
using System.Threading.Tasks;
using Demo.Api.Commands;
using Demo.Api.Models;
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
            return _messagingSrv.SendAsync(command);
        }
    }
}
```

Lastly, submit a web request as follows after running the service:

* dotnet run --project ./src/WebApiHost/WebApiHost.csproj

![IMAGE](./img/core/messaging/SynchronousCommandHandler.png)

When verbose logging is enabled, the Messaging Plug-in logs detailed information about the sent command and the consumer processing the command.

![IMAGE](./img/core/messaging/CommandLogMessage.png)


### Publishing Commands (Asynchronous Handler) 
This method shows a command being handled by an asynchronous consumer method. 

Add a command response type named **RangeSummary** to the "Models" directory of the Demo.Api project.

* $ > ./src/Demo.Api/Models/RangeSummary.cs
* $ nano ./src/Demo.Api/Models/RangeSummary.cs

```C#
namespace Demo.Api.Models
{
    public class ValidRange
    {
        public int MinValue { get; set; }
        public int MaxValue { get; set; }
        public int[] Values { get; set; }
    }
}
```

Create a command named **SetValidValues** within the "Command" directory of the Demo.Api project. 

* $ > ./src/Demo.Api/Commands/SetValidValues.cs
* $ nano ./src/Demo.Api/Commands/SetValidValues.cs

```C#
using Demo.Api.Models;
using NetFusion.Messaging.Types;

namespace Demo.Api.Commands
{
    public class SetValidValues : Command<RangeSummary>
    {
        public int[] Values { get; }

        public SetValidValues(int[] values)
        {
            Values = values;
        }
    }
}
```

The asynchronous call to download the JSON file, containing invalid range values, will be placed in an adapter to which the command handler will delegate.  The adapter will implement an interface named **IRangeDataAdapter**.  Within the Demo.App project, create a directory named "Contracts" and add the following:

* $ mkdir ./src/Demo.App/Contracts
* $ > ./src/Demo.App/Contracts/IRangeDataAdapter.cs
* $ nano ./src/Demo.App/Contracts/IRangeDataAdapter.cs

```C#
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Demo.App.Contracts
{
    public interface IRangeDataAdapter
    {
        Task<int[]> ReadInvalidRangeValues();
    }
}
```

Create a directory named "Adapters" within the Demo.App project and add the following class:

* $ mkdir ./src/Demo.App/Adapters
* $ > ./src/Demo.App/Adapters/RangeDataAdapter.cs
* $ nano ./src/Demo.App/Adapters/RangeDataAdapter.cs

```C#
using System.Collections.Generic;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Demo.App.Contracts;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;

namespace Demo.App.Adapters
{
    public class RangeDataAdapter : IRangeDataAdapter
    {
        private ILogger<RangeDataAdapter> _logger;

        public RangeDataAdapter(ILogger<RangeDataAdapter> logger)
        {
            _logger = logger;
        }

        public async Task<int[]> ReadInvalidRangeValues()
        {
            var httpClient = new HttpClient();

            HttpResponseMessage response = await httpClient.GetAsync(
                @"https://raw.githubusercontent.com/grecosoft/NetFusion-Tools/master/Examples/Data/InvalidRanges.json");
                
            response.EnsureSuccessStatusCode();
            string responseBody = await response.Content.ReadAsStringAsync();

            _logger.LogDebug(responseBody);

            var data = JsonConvert.DeserializeObject<Dictionary<string, object>>(responseBody);
            var jsonData = (JArray)data["invalidValues"];
            return jsonData.Select(jv => (int)jv).ToArray();
            
        }
    }
}
```

Register the above class and its associated contract within the dependency-injection container:

* $ > ./src/Demo.App/Adapters/AdapterModule.cs
* $ nano ./src/Demo.App/Adapters/AdapterModule.cs

```C#
using Autofac;
using System.Collections.Generic;
using NetFusion.Bootstrap.Plugins;
using Demo.App.Contracts;

namespace Demo.App.Adapters
{
    public class AdapterModule : PluginModule
    {
        public override void RegisterComponents(ContainerBuilder builder)
        {
            builder.RegisterType<RangeDataAdapter>()
                .As<IRangeDataAdapter>()
                .InstancePerLifetimeScope();
        }
    }
}

```

The port component will delegate to the **IRangeDataAdapter** implementation when handling the command. 

Lastly, add the asynchronous command message handler to the **RangePort** class contained within the "Ports" directory of the Demo.App project:

* $ nano ./src/Demo.App/Ports/RangePort.cs

```C#
using Demo.Api.Commands;
using Demo.Api.Models;
using Demo.App.Contracts;
using NetFusion.Messaging;
using System.Linq;
using System.Threading.Tasks;

namespace Demo.App.Ports
{
    public class RangePort : IMessageConsumer
    {
        private static int[] Ranges = new int[] { 10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130 };
        private readonly IRangeDataAdapter _rangeDataAdapter;


        public RangePort(IRangeDataAdapter rangeDataAdapter)
        {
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

            return summary;
        }
    }
}
```

To test publishing the command, add the following controller to the WebApiHost project:

* $ nano ./src/WebApiHost/Controllers/RangeController.cs

```C#
using System.Threading.Tasks;
using Demo.Api.Commands;
using Demo.Api.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class RangesController : Controller
    {
        private readonly IMessagingService _messagingSrv;

        public RangesController(IMessagingService messagingSrv)
        {
            _messagingSrv = messagingSrv;
        }

        // ...

        [HttpPut("accepted/values")]
        public Task<RangeSummary> UpdateRanges([FromBody]ValueListChangeRequest changeRequest)
        {
            var command = new SetValidValues(changeRequest.Values);
            return _messagingSrv.SendAsync(command);
        }
    }
}

```

Execute the following to make a call to the controller:

![IMAGE](./img/core/messaging/tutorial/AsyncCommandHandler.png)

When verbose logging is enabled, the Messaging Plug-in logs detailed information about the sent command and the consumer processing the command.

![IMAGE](./img/core/messaging/CommandLogMessage.png)

Next, submit a request containing an invalid value so an exception will be thrown and logged:

![IMAGE](./img/core/messaging/tutorial/ErrorCommandRequest.png)

The following shows the detailed error log:
![IMAGE](./img/core/messaging/tutorial/ErrorCommandLog.png)