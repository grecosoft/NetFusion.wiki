# Messaging - Commands

The *IMessagingService* interface is used to send *Commands*.  Commands are used to update the state managed by a Microservice.  The processing of a command can also result in a domain-event being published to notify other Microservices of the change.   For in-process command consumers, the command handler can be either synchronous or asynchronous.  

---

![IMAGE](./img/lightbulb-icon.png)From the publisher's perspective, all commands appear to be published asynchronously.  This completely decouples the publisher from the subscribing consumer.  This concern is removed from the publisher and is the responsibility of the message dispatcher.

---


## Publishing Commands (Synchronous Handler)

The first example will be publishing a command to a consumer having a synchronous message handler.  Note that these examples provide more than the typical *HelloWorld* example.

Messages derive from interfaces and base classes defined within the *NetFusion.Messaging.Types* assembly. Commands are often part of an application's domain.  For this reason, these examples place the commands within the *Demo.Domain* project.  Add the corresponding *NuGet* package to the *Demo.Domain* project:

```bash
dotnet add ./src/Components/Demo.Domain/Demo.Domain.csproj package NetFusion.Messaging.Types 
```

Create a command named *RegisterCustomerCommand* and add to the directory named *Commands* within the *Demo.Domain* project.  First define the return type of the command:

```bash
touch ./src/Components/Demo.Domain/Entities/RegistrationStatus.cs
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
mkdir ./src/Demo.Domain/Commands
touch ./src/Components/Demo.Domain/Commands/RegisterCustomerCommand.cs
nano ./src/Components/Demo.Domain/Commands/RegisterCustomerCommand.cs
```

```C#
using NetFusion.Messaging;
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

In addition, create a directory named *Models* within the *Demo.WebApi* project and add the following class:

```bash
touch ./src/Demo.WebApi/Models/CustomerModel.cs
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

The command handler component for this example will be placed in the *Demo.App* project.  Add the following NuGet packages to this project:

```bash
dotnet add ./src/Components/Demo.App/Demo.App.csproj package NetFusion.Messaging
```

Create a directory named *Handlers* and add the following class definition:

```bash
mkdir ./src/Demo.App/Handlers
touch ./src/Components/Demo.App/Handlers/RegistrationHandler.cs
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
                IsSuccess = command.FirstName != "Vern",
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

To test the above code, add a controller to the *Demo.WebApi* project.  Create the following controller:

```bash
touch ./src/Demo.WebApi/Controllers/RegistrationController.cs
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
    }
}
```

Lastly, submit a web request as follows after running the service:

```bash
cd ./src/Demo.WebApi/
dotnet run
```



![image](./img/messaging/command.sync.request.png)

When verbose logging is enabled, the Messaging Plugin logs detailed information about the sent command and the consumer processing the command.  Also, if an exception is raised, a detailed log of the command's execution and exception details are logged.  This will be demonstrated in the next section.

![image](./img/messaging/command.sync.log.png)

It should also be be noted that even though the command's handler was synchronous, the *Send* command on the *IMessagingService* is still asynchronous.  This allows the implementation of the command handler to change overtime without having to refactor the caller.  Also, if a command is handled synchronous or asynchronous, should not be the concern of the caller.  This allows the caller to be loosely coupled to the message consumer.

## Publishing Commands (Asynchronous Handler)

This example shows a command being handled by an asynchronous consumer method.  This example will create a new command that is based on the same result type as the previous example.  This will allow the examples to be separate from one another.  The command handler will invoke a URL to download a JSON file containing data used when processing the command.

Create a command named *RegisterAutoCommand* within the *Command* directory of the *Demo.Domain* project:

```bash
cd ../../
touch ./src/Components/Demo.Domain/Commands/RegisterAutoCommand.cs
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

The command handler will inject and instance of the *IRegistrationDataAdapter* which will be implemented by a component that will load the data from the Internet.

Create this interface within the *Demo.Domain* project as follows:

```bash
mkdir ./src/Components/Demo.Domain/Adapters
touch ./src/Components/Demo.Domain/Adapters/AutoInfo.cs
nano ./src/Components/Demo.Domain/Adapters/AutoInfo.cs
```

```C#
namespace Demo.Domain.Adapters
{
    public class AutoInfo
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public int Year { get; set;}
    }
}
```

```bash
touch ./src/Components/Demo.Domain/Adapters/IRegistrationDataAdapter.cs
nano ./src/Components/Demo.Domain/Adapters/IRegistrationDataAdapter.cs
```

```C#
using System.Threading.Tasks;

namespace Demo.Domain.Adapters
{
    public interface IRegistrationDataAdapter
    {
        Task<AutoInfo[]> GetValidModelsAsync(int forYear);
    }
}
```

Implement this interface within the *Demo.Infra* project:

```bash
dotnet add ./src/Demo.Infra/Demo.Infra.csproj reference ./src/Demo.Domain/Demo.Domain.csproj
touch ./src/Components/Demo.Infra/RegistrationDataAdapter.cs
nano ./src/Components/Demo.Infra/RegistrationDataAdapter.cs
```

```C#
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;
using Demo.Domain.Adapters;

namespace Demo.Infra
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
                @"https://raw.githubusercontent.com/grecosoft/NetFusion/master/examples/data/valid_autos.json");

            response.EnsureSuccessStatusCode();
            string responseBody = await response.Content.ReadAsStringAsync();

            _logger.LogDebug(responseBody);

            var data = JsonConvert.DeserializeObject<AutoRegDataResponse>(responseBody);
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
touch ./src/Components/Demo.Infra/Plugin/Modules/AdapterModule.cs
nano ./src/Components/Demo.Infra/Plugin/Modules/AdapterModule.cs
```

```C#
using Demo.Domain.Adapters;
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
using Demo.Infra.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra.Plugin
{
    public class InfraPlugin : PluginBase
    {
        public override string PluginId => "ABF99168-CFD0-4B7E-9704-4094C26FD019";
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
        public override string Name => "Infrastructure Application Component";

        public InfraPlugin() {
            AddModule<RepositoryModule>();
            AddModule<AdapterModule>(); // Add this line

            Description = "Plugin component containing the application infrastructure.";
        }
    }
}
```

The command handler component will delegate to the *IRegistrationDataAdapter* implementation when handling the command. Add the following handler to the *Demo.App* project:

```bash
touch ./src/Components/Demo.App/Handlers/AutoRegistrationHandler.cs
nano ./src/Components/Demo.App/Handlers/AutoRegistrationHandler.cs
```

```C#
using System;
using System.Threading.Tasks;
using Demo.Domain.Commands;
using Demo.Domain.Entities;
using Demo.Domain.Adapters;
using System.Linq;
using NetFusion.Messaging;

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
touch ./src/Demo.WebApi/Models/AutoRegistrationModel.cs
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

When verbose logging is enabled, the Messaging Plugin logs detailed information about the sent command and the consumer processing the command.

![image](./img/messaging/command.async.log.png)

Next, submit a request containing an invalid value to trigger an exception so the content of the log can be viewed:

![image](./img/messaging/command.async.error.request.png)

The following shows the detailed error log:

![image](./img/messaging/command.async.error.log.png)