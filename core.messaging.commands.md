# Messaging - Commands

The *IMessagingService* interface is used to send *Commands*.  Commands are used to update the state managed by a microservice.  The processing of a command can also result in domain-events being published to notify other components of the change.   For in-process command consumers, the command handler can be either synchronous or asynchronous.  

---

![IMAGE](./img/lightbulb-icon.png)From the publisher's perspective, all commands appear to be published asynchronously.  This completely decouples the publisher from the subscribing consumer.  This concern is removed from the publisher and is the responsibility of the message dispatcher.

---

## Publishing Commands (Synchronous Handler)

The first example will be publishing a command to a consumer having a synchronous message handler.  Note that these examples provide more than the typical *HelloWorld* example!

Messages derive from interfaces and base classes defined within the *NetFusion.Messaging.Types* assembly. Commands are often part of an application's domain.  For this reason, these examples place the commands within the *Demo.Domain* project.  Add the corresponding *NuGet* package to the *Demo.Domain* project if not already present:

```bash
dotnet add ./src/Components/Demo.Domain/Demo.Domain.csproj package NetFusion.Messaging.Types
```

Within the *Demo.Domain* project, add a command named *RegisterCustomerCommand* to the *Commands* directory.  First define the return type of the command within the *Entities* directory:

```bash
nano ./src/Components/Demo.Domain/Entities/RegistrationStatus.cs
```

```C#
using System;

namespace Demo.Domain.Entities
{
   public class RegistrationStatus
   {
       public string ReferenceNumber { get; set; }
       public bool IsSuccess { get; set; }
       public DateTime DateAccountActive { get; set; }
   }
}
```

Next, create the command:

```bash
nano ./src/Components/Demo.Domain/Commands/RegisterCustomerCommand.cs
```

```C#
using NetFusion.Messaging.Types;
using Demo.Domain.Entities;

namespace Demo.Domain.Commands
{
    public class RegisterCustomerCommand : Command<RegistrationStatus>
    {
        public string FirstName { get; }
        public string LastName { get; }
        public string State { get; }

        public RegisterCustomerCommand(
            string firstName,
            string lastName,
            string state)
        {
            FirstName = firstName;
            LastName = lastName;
            State = state;
        }
    }
}
```

In addition, create a directory named *Models* within the *Demo.WebApi* project then add the following class:

```bash
nano ./src/Demo.WebApi/Models/CustomerModel.cs
```

```C#
namespace Demo.WebApi.Models
{
    public class CustomerModel
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string State { get; set; }
    }
}
```

The above example specifies *RegistrationStatus* as the return type for the command.  

---

![IMAGE](./img/lightbulb-icon.png)While most commands have a return type, it is not a requirement.  There is a non-generic base *Command* class that can be used for commands without responses.

---

Next, define the consumer responsible for handling the command.  When a command is published, a check is made to validate that there is only one consumer.  A consumer handles sent commands and transforms the command into calls to services, domain services, domain entities, and repositories.  

The command handler component for this example will be placed in the *Demo.App* project.  Add the following *NuGet* packages to this project if not already present.

```bash
dotnet add ./src/Components/Demo.App/Demo.App.csproj package NetFusion.Messaging
```

Create a directory named *Handlers* and add the following class definition:

```bash
nano ./src/Components/Demo.App/Handlers/RegistrationHandler.cs
```

```C#
using System;
using Demo.Domain.Commands;
using Demo.Domain.Entities;
using Microsoft.Extensions.Logging;
using NetFusion.Messaging;

namespace Demo.App.Handlers
{
    public class RegistrationHandler : IMessageConsumer
    {
        private readonly ILogger _logger;

        public RegistrationHandler(ILogger<RegistrationHandler> logger)
        {
            _logger = logger;
        }

        [InProcessHandler]
        public RegistrationStatus CreateNewCustomer(RegisterCustomerCommand command)
        {
            _logger.LogDebug("Registration Handler Called");

            // TODO:  Code calling Repositories, Domain Entity, and Services...

            return new RegistrationStatus {
                IsSuccess = command.FirstName != "Forest",
                ReferenceNumber = Guid.NewGuid().ToString(),
                DateAccountActive = DateTime.UtcNow.AddDays(2)
            };
        }

    }
}
```

---

![IMAGE](./img/lightbulb-icon.png)Note that any component can be a message consumer by implementing the *IMessageConsumer* marker interface and decorating the message handler method with *InProcessAttribute*.

---

To test the above code, add a controller to the *Demo.WebApi* project:

```bash
nano ./src/Demo.WebApi/Controllers/RegistrationController.cs
```

```C#
using System.Threading.Tasks;
using Demo.Domain.Commands;
using Demo.WebApi.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/registration")]
    public class RegistrationController : Controller
    {
        private readonly IMessagingService _messaging;

        public RegistrationController(
            IMessagingService messaging)
        {
            _messaging = messaging;
        }

        [HttpPost("customer")]
        public async Task<IActionResult> RegisterCustomer(
            [FromBody] CustomerModel model)
        {
            // Adapt the HTTP request model into command...
            var command = new RegisterCustomerCommand(
                model.FirstName,
                model.LastName,
                model.State);

            // Send command to application and adapt result
            // to the HTTP response:
            var status = await _messaging.SendAsync(command);
            if (!status.IsSuccess)
            {
                return BadRequest("Registration Failed");
            }

            return Ok(status);
        }

        [HttpPost("auto")]
        public async Task<IActionResult> RegisterAuto([FromBody] AutoRegistrationModel model)
        {
            var command = new RegisterAutoCommand(
                model.Make,
                model.Model,
                model.Year,
                model.State);

            var status = await _messaging.SendAsync(command);
            if (!status.IsSuccess)
            {
                return BadRequest("Registration Failed");
            }

            return Ok(status);
        }
    }
}
```

Lastly, submit a web request as follows after running the service:

```bash
cd ./src/Demo.WebApi/
dotnet run
```

![image](./img/messaging/command.sync.request.png)

When debug logging is enabled, the Messaging Plug-in logs detailed information about the sent commands and the consumer processing the command.  Also, if an exception is raised, a log of the command's execution and exception details are logged.  This will be demonstrated in the next section.  The following shows the initial log written when the message is published:

![IMAGE](img/messaging/command-dispatch-log.png)

Next, a logs are written by each message-publisher configured to deliver the message when published.  We have only configured in-process messaging so the *InProcessMessagePublisher* will write a log showing the details of how the message will be delivered.  In this case, the log shows the details of the component that will handle the command.

![IMAGE](img/messaging/command-publisher-log.png)

Lastly, for command message types, the result of the command is logged:

![IMAGE](img/messaging/command-result-log.png)

To view logs for the delivery of a specific message, the CorrelationId property can be used. 

It should also be noted that even though the command's handler was synchronous, the *Send* command on the *IMessagingService* is still asynchronous.  This allows the implementation of the command handler to change overtime without having to refactor the caller.  Also, if a command is handled synchronous or asynchronous, should not be the concern of the caller.  This allows the caller to be loosely coupled to the message consumer.

## Publishing Commands (Asynchronous Handler)

This example shows a command being handled by an asynchronous consumer method.  This example will create a new command that is based on the same result type as the previous example.  The command handler will invoke a URL to download a JSON file containing data used when processing the command.

Create a command named *RegisterAutoCommand* within the *Commands* directory of the *Demo.Domain* project:

```bash
cd ../../
nano ./src/Components/Demo.Domain/Commands/RegisterAutoCommand.cs
```

```C#
using NetFusion.Messaging.Types;
using Demo.Domain.Entities;

namespace Demo.Domain.Commands
{
    public class RegisterAutoCommand : Command<RegistrationStatus>
    {
        public string Make { get; }
        public string Model { get; }
        public int Year { get; set; }
        public string State { get; set;}

        public RegisterAutoCommand(
            string make,
            string model,
            int year,
            string state)
        {
            Make = make;
            Model = model;
            Year = year;
            State = state;
        }
    }
}
```

The command handler will inject the *IRegistrationDataAdapter* contract implemented by a component loading the data from the Internet.

Create this class within the *Demo.Domain* project as follows:

```bash
nano ./src/Components/Demo.Domain/Entities/AutoInfo.cs
```

```C#
namespace Demo.Domain.Entities
{
    public class AutoInfo
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public int Year { get; set;}
    }
}
```

Then add the following contract to the *Demo.App* project:

```bash
nano ./src/Components/Demo.App/Adapters/IRegistrationDataAdapter.cs
```

```C#
using Demo.Domain.Entities;
using System.Threading.Tasks;

namespace Demo.App.Adapters
{
    public interface IRegistrationDataAdapter
    {
        Task<AutoInfo[]> GetValidModelsAsync(int forYear);
    }
}
```

Implement this interface within the *Demo.Infra* project:

```bash
nano ./src/Components/Demo.Infra/Adapters/RegistrationDataAdapter.cs
```

```C#
using System.Linq;
using System.Net.Http;
using System.Text.Json;
using System.Threading.Tasks;
using Demo.App.Adapters;
using Demo.Domain.Entities;
using Microsoft.Extensions.Logging;

namespace Demo.Infra.Adapters
{
    public class RegistrationDataAdapter : IRegistrationDataAdapter
    {
        private readonly ILogger _logger;

        public RegistrationDataAdapter(
            ILoggerFactory loggerFactory)
        {
            _logger = loggerFactory.CreateLogger("Registration Adapter");
        }

        public async Task<AutoInfo[]> GetValidModelsAsync(int forYear)
        {
           _logger.LogDebug("Attempting to download data...");

            var httpClient = new HttpClient();

            HttpResponseMessage response = await httpClient.GetAsync(
                @"https://raw.githubusercontent.com/grecosoft/NetFusion-Examples/master/Examples/Data/valid_autos.json");

            response.EnsureSuccessStatusCode();
            string responseBody = await response.Content.ReadAsStringAsync();

            _logger.LogDebug(responseBody);

            var data = JsonSerializer.Deserialize<AutoRegDataResponse>(responseBody, 
                new JsonSerializerOptions { PropertyNamingPolicy = JsonNamingPolicy.CamelCase });

            return data.AutoInfo.Where(a => a.Year == forYear).ToArray();
        }

        private class AutoRegDataResponse
        {
            public AutoInfo[] AutoInfo { get; set; }
        }
    }
}
```

The data returned from the above web request is as follows:

![IMAGE](./img/messaging/command.async.data.png)

Register the above adapter class and its associated contract within the service collection:

```bash
nano ./src/Components/Demo.Infra/Plugin/Modules/AdapterModule.cs
```

```C#
using Demo.App.Adapters;
using Demo.Infra.Adapters;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra.Plugin.Modules
{
    public class AdapterModule : PluginModule
    {
        public override void RegisterServices(IServiceCollection services)
        {
            services.AddSingleton<IRegistrationDataAdapter, RegistrationDataAdapter>();
        }
    }
}
```

Also, add the new *AdapterModule* to the *InfraPlugin* class as follows:

```bash
nano ./src/Components/Demo.Infra/Plugin/InfraPlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;
using Demo.Infra.Plugin.Modules;

namespace Demo.Infra.Plugin
{
    public class InfraPlugin : PluginBase
    {
        public override string PluginId => "29dcf4db-064a-479b-bac5-a8e5dcced5ac";
        public override PluginTypes PluginType => PluginTypes.AppPlugin;
        public override string Name => "Infrastructure Application Component";

        public InfraPlugin() {
            AddModule<RepositoryModule>();
            AddModule<AdapterModule>();     // Add this line

            Description = "Plugin component containing the application infrastructure.";
        }
    }
}
```

The command handler component will delegate to the *IRegistrationDataAdapter* implementation when handling the command. Add the following handler to the *Demo.App* project:

```bash
nano ./src/Components/Demo.App/Handlers/AutoRegistrationHandler.cs
```

```C#
using System;
using System.Threading.Tasks;
using Demo.Domain.Commands;
using Demo.Domain.Entities;
using System.Linq;
using NetFusion.Messaging;
using Demo.App.Adapters;

namespace Demo.App.Handlers
{
    public class AutoRegistrationHandler : IMessageConsumer
    {
        private readonly IRegistrationDataAdapter _adapter;

        public AutoRegistrationHandler(
            IRegistrationDataAdapter adapter)
        {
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

            return new RegistrationStatus {
                IsSuccess = IsValidMakeAndModel(command, validModels),
                ReferenceNumber = Guid.NewGuid().ToString(),
                DateAccountActive = DateTime.UtcNow
            };
        }

        private static bool IsValidMakeAndModel(RegisterAutoCommand command,
            AutoInfo[] validModels)
        {
            return validModels.Any(
                m => m.Make == command.Make &&
                m.Model == command.Model);
        }
    }
}
```

Lastly, add the following model and update the controller to include method to test the above code:

```bash
nano ./src/Demo.WebApi/Models/AutoRegistrationModel.cs
```

```C#
namespace Demo.WebApi.Models
{
    public class AutoRegistrationModel
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public int Year { get; set; }
        public string State { get; set; }
    }
}
```

```bash
nano ./src/Demo.WebApi/Controllers/RegistrationController.cs
```

```C#

// ...

[HttpPost("auto")]
public async Task<IActionResult> RegisterAuto(
    [FromBody] AutoRegistrationModel model)
{
    var command = new RegisterAutoCommand(
        model.Make,
        model.Model,
        model.Year,
        model.State);

    var status = await _messaging.SendAsync(command);
    if (!status.IsSuccess)
    {
        return BadRequest("Registration Failed");
    }

    return Ok(status);
}

// ...

```

Start the Web application and execute the following to make a call to the controller:

```bash
cd ./src/Demo.WebApi
dotnet run
```

![image](./img/messaging/command.async.request.png)

Next, submit a request containing an invalid value to trigger an exception so the content of the log can be viewed:

![image](./img/messaging/command.async.error.request.png)

The following shows the detailed error log:

![image](./img/messaging/command-error-log.png)