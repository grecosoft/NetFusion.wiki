# Messaging - Commands

The *IMessagingService* interface is used to send *Commands*.  For in-process command consumers, the command handler can be either synchronous or asynchronous.  From the publisher's perspective, all commands appear to be published asynchronously.  This completely decouples the publisher from the subscribing consumer.  This concern is removed from the publisher and is the responsibility of the message dispatcher.

## Create Demo.Api Project

 Commands are often part of the external API used to communicate with services and domain entities.  For this reason, these examples place the commands within the *Demo.Api* project.  Complete the following steps to add a project named *Domain.Api* to the solution:

* $ dotnet new classlib --output ./src/Demo.Api --name Demo.Api
* $ rm ./src/Demo.Api/Class1.cs

## Publishing Commands (Synchronous Handler)

The first example will be publishing a command to a consumer having a synchronous message handler.

Messages derive from interfaces and base classes defined within the *NetFusion.Messaging.Types* assembly.  Add the corresponding *NuGet* package to the Demo.Api project:

* $ dotnet add ./src/Demo.Api/Demo.Api.csproj package NetFusion.Messaging.Types

Create a command named *RegisterCustomerCommand* and add it to a directory named *Commands* within the *Domain.Api* project.  First define the return type by the command:

* mkdir ./src/Demo.Api/Commands
* $ > ./src/Demo.Api/Commands/RegistrationStatus.cs
* $ nano ./src/Demo.Api/Commands/RegistrationStatus.cs

```C#
using System;

namespace Demo.Api.Commands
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

* $ > ./src/Demo.Api/Commands/RegisterCustomerCommand.cs
* $ nano ./src/Demo.Api/Commands/RegisterCustomerCommand.cs

```C#
using NetFusion.Messaging;
using NetFusion.Messaging.Types;

namespace Demo.Api.Commands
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

In addition, create a directory named *Models* then add the following class definition:

* mkdir ./src/Demo.Api/Models
* $ > ./src/Demo.Api/Models/CustomerModel.cs
* nano ./src/Demo.Api/Models/CustomerModel.cs

```C#
namespace Demo.Api.Models
{
    public class CustomerModel
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string State { get; set; }
    }
}
```

The above example specifies *RegistrationStatus* as the return type for the command.  While most commands have a return type, it is not a requirement.  There is a non-generic base *Command* class that can be used by commands with out responses.

Next, define the consumer responsible for handling the command.  When a command is published, a check is made to validate that there is only one consumer.  A port is a term defined by the *Ports and Adapters* design pattern for a service components handling commands submitted by adapters.  The port transforms the command into calls to services, domain services, domain entities, and/or repositories.  In this example, a Web Api controller will the adapter publishing the command (it is adapting the HTTP request defined by the *CustomerModel* into the command.

The port component for this example will be placed in the *Demo.App* project.  Add the following NuGet packages to this project:

* Navigate to the StarterApp directory.
* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Messaging.Types
* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Messaging

If not already preset, add a reference to the Demo.Api project defining the command:

* $ dotnet add ./src/Demo.App/Demo.App.csproj reference ./src/Demo.Api/Demo.Api.csproj

Create a directory named *Ports* and add the following class definition:

* mkdir ./src/Demo.App/Ports
* > ./src/Demo.App/Ports/RegistrationPort.cs
* nano ./src/Demo.App/Ports/RegistrationPort.cs

```C#
using System;
using Demo.Api.Commands;
using Microsoft.Extensions.Logging;
using NetFusion.Messaging;

namespace Demo.App.Ports
{
    public class RegistrationPort : IMessageConsumer
    {
        private readonly ILogger _logger;

        public RegistrationPort(ILogger<RegistrationPort> logger)
        {
            _logger = logger;
        }

        public RegistrationStatus CreateNewCustomer(RegisterCustomerCommand command)
        {
            _logger.LogDebug("Registration Port Called");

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

Note that any component can be a message consumer by implementing the *IMessageConsumer* marker interface and decorating the message handler method with *InProcessAttribute*.

To test the above code, add the following controller to the *Demo.WebApi* project.  The following project and package also need to be added to the *Demo.WebApi* project (if not already done so):

* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj reference ./src/Demo.Api/Demo.Api.csproj
* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Messaging

Next, create the following controller:

* $ > ./src/Demo.WebApi/Controllers/RegistrationController.cs
* $ nano ./src/DemoWebApi/Controllers/RegistrationController.cs

```C#
using System.Threading.Tasks;
using Demo.Api.Commands;
using Demo.Api.Models;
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

* dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

![image](./img/messaging/command.sync.request.png)

When verbose logging is enabled, the Messaging Plugin logs detailed information about the sent command and the consumer processing the command.  Also, if an exception is raised, a very detailed log of the command's execution and exception details are logged.  This will be demonstrated in the next section.

![image](./img/messaging/command.sync.log.png)

It should also be be noted that even though the command's handler was synchronous, the *Send* command on the *IMessagingService* is still asynchronous.  This allows the implementation of the command handler to change overtime without having to refactor the caller.  Also, if a command is handled synchronous or asynchronous, should not be the concern of the caller.  This allows the caller to be loosely coupled to the message consumer.

## Publishing Commands (Asynchronous Handler)

This example shows a command being handled by an asynchronous consumer method.  This example will create a new command that is based on the same result type as the previous example.  This will allow the examples to be separate from one another.  The command handler will invoke a URL to download a JSON file containing data used when processing the command.

Create a command named *RegisterAutoCommand* within the *Command* directory of the *Demo.Api* project:

* $ > ./src/Demo.Api/Commands/RegisterAutoCommand.cs
* $ nano ./src/Demo.Api/Commands/RegisterAutoCommand.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.Api.Commands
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

The port will inject and instance of the *IRegistrationDataAdapter* which will be implemented by a component that will load the data from the Internet.

Create this interface within the *Demo.Infra* project as follows:

* $ > ./src/Demo.Infra/AutoInfo.cs
* $ nano ./src/Demo.Infra/AutoInfo.cs

```C#
namespace Demo.Infra
{
    public class AutoInfo
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public int Year { get; set;}
    }
}
```

* $ > ./src/Demo.Infra/IRegistrationDataAdapter.cs
* $ nano ./src/Demo.Infra/IRegistrationDataAdapter.cs

```C#
using System.Threading.Tasks;

namespace Demo.Infra
{
    public interface IRegistrationDataAdapter
    {
        Task<AutoInfo[]> GetValidModelsAsync(int forYear);
    }
}
```

Implement this interface within the *Demo.Infra* project:

* $ > ./src/Demo.Infra/RegistrationDataAdapter.cs
* $ nano ./src/Demo.Infra/RegistrationDataAdapter.cs

```C#
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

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

Next, create the following port to handle the command:

* $ > ./src/Demo.App/Ports/AutoRegistrationPort.cs
* $ nano ./src/Demo.App/Ports/AutoRegistrationPort.cs

```C#
using System;
using System.Threading.Tasks;
using Demo.Api.Commands;
using Demo.Infra;
using System.Linq;
using NetFusion.Messaging;

namespace Demo.App.Ports
{
    public class AutoRegistrationPort : IMessageConsumer
    {
        private readonly IRegistrationDataAdapter _adapter;

        public AutoRegistrationPort(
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

The data returned from the above web request is as follows:

![IMAGE](./img/messaging/command.async.data.png)

Register the above adapter class and its associated contract within the service collection:

* $ > ./src/Demo.Infra/AdapterModule.cs
* $ nano ./src/Demo.Infra/AdapterModule.cs

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra
{
    public class AdapterModule : PluginModule
    {
        public override void RegisterServices(IServiceCollection services)
        {
            services.AddSingleton<IRegistrationDataAdapter,
                 RegistrationDataAdapter>();
        }
    }
}
```

The port component will delegate to the *IRegistrationDataAdapter* implementation when handling the command. Add the following port to the *Demo.App* project:

* $ > ./src/Demo.App/AutoRegistrationPort.cs
* $ nano ./src/Demo.App/AutoRegistrationPort.cs

```C#
using System;
using System.Threading.Tasks;
using Demo.Api.Commands;
using Demo.Infra;
using System.Linq;
using NetFusion.Messaging;

namespace Demo.App.Ports
{
    public class AutoRegistrationPort : IMessageConsumer
    {
        private readonly IRegistrationDataAdapter _adapter;

        public AutoRegistrationPort(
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

Lastly, add the following model and controller method to test the above code:

* $ > ./src/Demo.Api/Models/AutoRegistrationModel.cs
* $ nano ./src/Demo.Api/Models/AutoRegistrationModel.cs

```C#
namespace Demo.Api.Models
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

```C#
// ...
[HttpPost("auto")]
public async Task<IActionResult> RegisterAuto(
    [FromBody] AutoRegistrationModel model)
{
    // Adapt the HTTP request model into command...
    var command = new RegisterAutoCommand(
        model.Make,
        model.Model,
        model.Year,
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
// ...
```

Start the Web application and execute the following to make a call to the controller:

* $ dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

![image](./img/messaging/command.async.request.png)

When verbose logging is enabled, the Messaging Plugin logs detailed information about the sent command and the consumer processing the command.

![image](./img/messaging/command.async.log.png)

Next, submit a request containing an invalid value to trigger an exception so the content of the log can be viewed:

![image](./img/messaging/command.async.error.request.png)

The following shows the detailed error log:
![image](./img/messaging/command.async.error.log.png)