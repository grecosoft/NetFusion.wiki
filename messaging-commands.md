# ![IMAGE](./img/netfusion-nuget.png) Messaging - Commands

The *IMessagingService* interface is used to send *Commands*.  Commands are used to update the state managed by a microservice.  The processing of a command can also result in domain-events being published to notify other components or microservices changes.   For in-process command consumers, the command handler can be either synchronous or asynchronous.  

## Define Command

In this example, the consumer of the command will download data from a remote JSON file providing a more involved example besides writing to the log.  Based on the make and model specified within the command, a corresponding response will be returned from the consumer's handler method.  Define the command's response type in the following directory:  *Examples.Messaging.Domain/Entities*

``` C#
using System;

namespace Examples.Messaging.Domain.Entities;

public class RegistrationStatus
{
    public string ReferenceNumber { get; }
    public bool IsSuccess { get; }
    public DateTime DateProcessed { get; }

    public RegistrationStatus(string referenceNumber, bool isSuccess, DateTime dateProcessed)
    {
        ReferenceNumber = referenceNumber;
        IsSuccess = isSuccess;
        DateProcessed = dateProcessed;
    }
}
```

Then create the corresponding command here:  *Examples.Messaging.Domain/Commands*

``` C#
using Examples.Messaging.Domain.Entities;
using NetFusion.Messaging.Types;

namespace Examples.Messaging.Domain.Commands;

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
```

## Define Message Consumer

The following defines a stub for the handler of the command that will be completed after the data access logic has been written.  Define the hander in the following directory:  *Examples.Messaging.App/Handlers*

``` C#
using System;
using System.Threading.Tasks;
using Examples.Messaging.Domain.Commands;
using Examples.Messaging.Domain.Entities;

namespace Examples.Messaging.App.Handlers;

public class AutoRegistrationHandler
{
    public Task<RegistrationStatus> RegisterAuto(RegisterAutoCommand command)
    {
        throw new NotImplementedException();
    }
}
```

## Define Message Router

Add an entry the the *InMemoryRouter* class specifying that when *RegisterAutoCommand* with a result of *RegistrationStatus* is sent it should be routed to the *RegisterAuto* method of the *AutoRegistrationHandler* class:

``` C#
using Examples.Messaging.App.Handlers;
using Examples.Messaging.Domain.Commands;
using Examples.Messaging.Domain.Entities;
using NetFusion.Messaging.InProcess;

namespace Examples.Messaging.Infra.Routers;

public class InMemoryRouter : MessageRouter
{
    protected override void OnConfigureRoutes()
    {
        OnCommand<RegisterAutoCommand, RegistrationStatus>(route =>
            route.ToConsumer<AutoRegistrationHandler>(c => c.RegisterAuto));
    }
}
```

Now that the command and handler have been defined with a routing, the last step is to create the code that will download the data and call it from the handler.

## Define Adapter

This example is more extensive in that the message consumer will not just write a log but will inject an adapter to download data.  The first step is to create the adapter and register it for injection into the above *AutoRegistrationHandler* class.

### Create Adapter Interface

Since an adapter transforms an external data structure into one known by the business domain, it returns an entity defined within the *Domain* project at the following location:

*Examples.Messaging.Domain/Entities*

``` C#
namespace Examples.Messaging.Domain.Entities;

public class AutoInfo
{
    public string Make { get; }
    public string Model { get; }
    public int Year { get; }

    public AutoInfo(string make, string model, int year)
    {
        Make = make;
        Model = model;
        Year = year;
    }
}
```

Adapters integrate an external data source for use by the application's business logic so the interface will be defined in the *Application* project at the following location:

*Examples.Messaging.App/Adapters*

``` C#
using System.Threading.Tasks;
using Examples.Messaging.Domain.Entities;

namespace Examples.Messaging.App.Adapters;

public interface IRegistrationDataAdapter
{
    Task<AutoInfo[]> GetValidModelsAsync(int forYear);
}
```

### Implement Adapter

The adapters implementation can change and is not specific to the microservice, the implementation is placed in the *Infrastructure* project within the following directory:

*Examples.Messaging.Infra/Adapters*

``` C#
using System;
using System.Linq;
using System.Net.Http;
using System.Text.Json;
using System.Threading.Tasks;
using Examples.Messaging.App.Adapters;
using Examples.Messaging.Domain.Entities;
using Microsoft.Extensions.Logging;

namespace Examples.Messaging.Infra.Adapters;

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

        var data = JsonSerializer.Deserialize<AutoRegDataResponse>(responseBody, 
            new JsonSerializerOptions { PropertyNamingPolicy = JsonNamingPolicy.CamelCase });

        var results = data == null ? Array.Empty<AutoInfo>() : 
            data.AutoInfo.Where(a => a.Year == forYear).ToArray();
        
        _logger.LogDebug("Retrieved {numberResults} results.", results.Length);

        return results;
    }

    private class AutoRegDataResponse
    {
        public AutoInfo[] AutoInfo { get; set; } = Array.Empty<AutoInfo>();
    }
}
```

### Register Adapter

Register the adapter within the microservice's dependency-injection container by defining a new module within the following directory:

*Examples.Messaging.Infra/Plugin/Modules*

``` C#
using Examples.Messaging.App.Adapters;
using Examples.Messaging.Infra.Adapters;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Core.Bootstrap.Plugins;

namespace Examples.Messaging.Infra.Plugin.Modules;

public class AdapterModule : PluginModule
{
    public override void RegisterServices(IServiceCollection services)
    {
        services.AddSingleton<IRegistrationDataAdapter, RegistrationDataAdapter>();
    }
}
```

Since this is a new module, add a reference to the *InfraPlugin* class located in the following directory:

*Examples.Messaging.Infra/Plugin*

``` C#
using NetFusion.Core.Bootstrap.Plugins;
using Examples.Messaging.Infra.Plugin.Modules;

namespace Examples.Messaging.Infra.Plugin;

public class InfraPlugin : PluginBase
{
    public override string PluginId => "6D4DA473-2331-48CE-A49F-328D9F2CF852";
    public override PluginTypes PluginType => PluginTypes.AppPlugin;
    public override string Name => "Infrastructure Application Component";

    public InfraPlugin() {
        AddModule<RepositoryModule>();
        AddModule<AdapterModule>();		// <-- Add this line

        Description = "Plugin component containing the application infrastructure.";
    }
}
```

## Implement Message Consumer

With the adapter implemented, we can now complete the *AutoRegistrationHandler* class:

``` C#
using System;
using System.Linq;
using System.Threading.Tasks;
using Examples.Messaging.App.Adapters;
using Examples.Messaging.Domain.Commands;
using Examples.Messaging.Domain.Entities;

namespace Examples.Messaging.App.Handlers;

public class AutoRegistrationHandler
{
    private readonly IRegistrationDataAdapter _adapter;

    public AutoRegistrationHandler(IRegistrationDataAdapter adapter)
    {
        _adapter = adapter;
    }
    
    public async Task<RegistrationStatus> RegisterAuto(RegisterAutoCommand command)
    {
        AutoInfo[] validModels = await _adapter.GetValidModelsAsync(command.Year);
        return new RegistrationStatus(
            Guid.NewGuid().ToString(),
            IsValidMakeAndModel(command, validModels),
            DateTime.UtcNow);
    }
    
    private static bool IsValidMakeAndModel(RegisterAutoCommand command,
        AutoInfo[] validModels)
    {
        return validModels.Any(
            m => m.Make == command.Make &&
                 m.Model == command.Model);
    }
}
```

## Define Api Model

To test the above command, an API method will be added to the controller.  Define the following model to receive the posted data:

``` C#
using System.ComponentModel.DataAnnotations;

namespace Examples.Messaging.WebApi.Models;

public class AutoRegistrationModel
{
    [Required] public string Make { get; set; } = string.Empty;
    [Required] public string Model { get; set; } = string.Empty;
    [Required] public string State { get; set; } = string.Empty;
    public int Year { get; set; } 
}
```

## Define Api Controller

Lastly, add a method to the controller to create an instance of the *RegisterAutoCommand* class from the received model's data.  After the command is created, it is then dispatched by calling the *SendAsync* method defined on *IMessagingService*.  The received response is then returned as the result.

``` C#
using Examples.Messaging.Domain.Commands;
using Examples.Messaging.WebApi.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Examples.Messaging.WebApi.Controllers;

[ApiController, Route("api/messaging")]
public class MessageController : ControllerBase
{
    private readonly IMessagingService _messaging;

    public MessageController(IMessagingService messaging)
    {
        _messaging = messaging;
    }

    [HttpPost("auto/registration")]
    public async Task<IActionResult> SubmitAutoRegistration([FromBody] AutoRegistrationModel model)
    {
        if (!ModelState.IsValid)
        {
            return BadRequest(ModelState);
        }

        var command = new RegisterAutoCommand(model.Make, model.Model, model.Year, model.State);
        var result = await _messaging.SendAsync(command);
        return Ok(result);
    }
}
```

## Execute Example

The following will post two requests.  The first request will contain valid data found in the downloaded JSON document and the second request will be invalid.  Run the microservice and post the following requests.

``` bash
cd ./src/Examples.Messaging.WebApi
dotnet run
```

``` JSON
{
    "make": "VW",
    "model": "Alltrack",
    "year": 2017,
    "state": "NC"
}
```

``` JSON
{
    "make": "Subaru",
    "model": "Forester",
    "year": 2018,
    "state": "CT"
}
```



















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
using Demo.Domain.Events;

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