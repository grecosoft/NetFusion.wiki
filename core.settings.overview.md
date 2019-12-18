# Settings - Overview

This plugin extends Microsoft's *Configuration Extensions* and allows for validation and direct injection of settings in dependent components.

| nuget    | NetFusion.Settings                                    |
| -------- | ----------------------------------------------------- |
| register | services.CompositeAppBuilder().AddSettings().Compose(); |
| types    | IAppSettings, [ConfigurationSection]                  |

Settings are classes containing properties, loaded at runtime, that can be injected into components.  *NetFusion* is based on Microsoft's *Configuration Extensions* and provides the following:

* The *NetFusion.Settings* plugin discovers all *IAppSettings* class definitions, representing application settings, from all registered plugins.  The settings plugin automatically registers the setting classes in the Service-Collection.  When injected into dependent components, the settings are loaded by delegating to *Microsoft's* Configuration Extensions.  Components can inject the application setting classes directly into their constructors.
* Instead of specifying the settings section path within the *Start* class as is often shown in examples, the path is specified directly on the settings type using the *ConfigurationSection* attribute.
* After settings are loaded, the state of the object is validated.

The use of settings will be illustrated by providing code examples.  The code within this section assumes a solution created by running the Microservice template as a starting point.  If a project has not been created, complete the following:  [Creating New Microservice](./microservice.solution.template)

## Bootstrapping Configuration

Configuring the *IConfigurationBuilder* is the same as if *NetFusion.Settings* were not being used.  Begin by adding the following *NetFusion.Settings* NuGet package to the *Demo.App* project.

```bash
dotnet add ./src/Components/Demo.App/Demo.App.csproj package NetFusion.Settingss
```

Specify within the *ConfigureServices* method of the web application's *Start* class that the *NetFusion.Settings* plugin should be added to the composite-container by calling the *AddSettings* method as follows:

```bash
nano ./src/Demo.WebApi/Startup.cs
```

```C#
public void ConfigureServices(IServiceCollection services)
public class Startup
{
    // Microsoft Abstractions:
    private readonly IConfiguration _configuration;

    public Startup(IConfiguration configuration)
    {
        _configuration = configuration;
    }

    public void ConfigureServices(IServiceCollection services)
    {
        services.CompositeContainer(_configuration)
            .AddSettings() // Add settings plugin

            .AddPlugin<InfraPlugin>()
            .AddPlugin<AppPlugin>()
            .AddPlugin<DomainPlugin>()
            .AddPlugin<WebApiPlugin>()
            .Compose();

        services.AddControllers();
    }
}
```

Within the Web application's *Program* class, add configuration sources as normal when building the host.  Below is an example:

```bash
nano ./src/Demo.WebApi/Program.cs
```

```C#
namespace Claims.Diary.WebApi
{
    public class Program
    {
        public static async Task Main(string[] args)
        {
            IHost webHost = BuildWebHost(args);
            
            var compositeApp = webHost.Services.GetService<ICompositeApp>();
            var lifetime = webHost.Services.GetService<IHostApplicationLifetime>();

            lifetime.ApplicationStopping.Register(() =>
            {
                compositeApp.Stop();
            });
                  
            await compositeApp.StartAsync();
            await webHost.RunAsync();    
        }

        private static IHost BuildWebHost(string[] args) 
        {
            return Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                })
                .ConfigureAppConfiguration(SetupConfiguration)
                .ConfigureLogging(SetupLogging)
                .Build();
        }

        private static void SetupConfiguration(HostBuilderContext context, 
            IConfigurationBuilder builder)
        {
            // The following calls an extension method to add configuration
            // providers
            builder.AddAppSettings(context.HostingEnvironment);
        }

        // ...
    }
}
```

## Defining Application Settings

After configuration has been initialized, the next step is to create one or more application settings.  Add the following example settings class to the *Demo.App* project as follows:

```bash
touch ./src/Components/Demo.App/ServiceSettings.cs
nano ./src/Components/Demo.App/ServiceSettings.cs
```

```C#
using NetFusion.Settings;

namespace Demo.App
{
    [ConfigurationSection("microservice:database")]
    public class ServiceSettings : IAppSettings
    {
        public ServiceSettings()
        {
            Ports = new int[] {};
        }

        public string Name { get; set; }
        public string Url { get; set; }
        public int[] Ports { get; set; }
        public string Username { get; set; }
        public string Password { get; set; }
    }
}
```

## Specifying Configuration Data

Add the following JSON to the *appsettings.json* file contained within the *Demo.WebApi* project:

```bash
nano ./src/Demo.WebApi/appsettings.json
```

```JSON
{
  "microservice": {
    "database": {
      "name": "Example Database",
      "url": "https://some/url/to/db",
      "ports": [8080, 8081],
      "username": "TestUser",
      "password": "GSDA%%NH@@@"
    }
  }
}
```

## Injection Setting into Components

Next, create a Web API controller injecting the settings class and return it from an action method:

```bash
touch ./src/Demo.WebApi/Controllers/SettingsController.cs
nano ./src/Demo.WebApi/Controllers/SettingsController.cs
```

```C#
using Demo.App;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers
{
    [Route("api/settings")]
    [ApiController]
    public class SettingsController : ControllerBase
    {
        private readonly ServiceSettings _settings;

        public SettingsController(ServiceSettings settings)
        {
            _settings = settings;
        }

        [HttpGet()]
        public IActionResult GetSettings()
        {
            return Ok(_settings);
        }
    }
}
```

Test the controller by invoking the following URL:

```bash
cd ./src/Demo.WebApi/
dotnet run
```

* http://localhost:5000/api/settings

The following shows the results:

![IMAGE](./img/settings/controller.settings.response.png)

Note the following about this example:

* The settings class is just a simple class definition with the *ConfigurationSection* attribute specified.
* The attribute indicates the section path from which the settings should be loaded.
* The application settings can be injected directly into dependent components.
* If the *ConfigurationSection* attribute is not specified, a warning is written to the log.

## Adding Validation

When a setting class is injected into a dependent component, the setting class's state is validated.  Since setting classes are simple structures, the default validation provided by *NetFusion* is used (Microsoft Data Annotations based).  For more information on validation, refer to the *NetFusion* validation section.  Update the above settings class to include the following validations:

```bash
cd ../..
nano ./src/Components/Demo.App/ServiceSettings.cs
```

```C#
using System.Linq;
using NetFusion.Base.Validation;
using NetFusion.Settings;

namespace Demo.App
{
    [ConfigurationSection("microservice:database")]
    public class ServiceSettings : IAppSettings,
        IValidatableType
    {
        public ServiceSettings()
        {
            Ports = new int[] {};
        }

        public string Name { get; set; }
        public string Url { get; set; }
        public int[] Ports { get; set; }
        public string Username { get; set; }
        public string Password { get; set; }

        public void Validate(IObjectValidator validator)
        {
            validator.Verify(!string.IsNullOrWhiteSpace(Name), "Name not specified.");
            validator.Verify(!string.IsNullOrWhiteSpace(Password), "Password not specified.");
            validator.Verify(Ports.All(p => p > 8000), "All port must be greater than 8000.");
        }
    }
}
```

Next, update the *appsetting.json* file to include invalid data and re-execute the above two URL to test the validation.

```bash
nano ./src/Demo.WebApi/appsettings.json
```

```JSON
{
  "microservice": {
    "database": {
      "name": "",
      "url": "https://some/url/to/db",
      "ports": [8080, 5000],
      "username": "TestUser",
      "password": "GSDA%%NH@@@"
    }
  }
}
```

```bash
cd ./src/Demo.WebApi/
dotnet run
```

Execute the URL again and the following log message should be written:

* http://localhost:5000/api/settings

![IMAGE](./img/settings/invalid.settings.log.png)
