# Settings - Overview

Settings are classes containing properties, loaded at runtime, that can be injected into components.  *NetFusion* is based on Microsoft's *Configuration Extensions* and provides the following:

* The *NetFusion.Settings* plugin discovers all *IAppSettings* class definitions, representing application settings, from all discovered plugins.  The settings plugin automatically registers the setting classes in the Service Collection.  When injected into dependent components, the settings are loaded by delegating to *Microsoft's* Configuration Extensions.  Components can inject the application setting classes directly into their constructors.
* Instead of specifying the settings section path within the *Start* class as is often shown in examples, the path can be specified directly on the settings type using the *ConfigurationSection* attribute.
* After settings are loaded using the Configuration Extensions, the state of the object is validated.
* Provides a few optional extension methods for initializing *IConfigurationBuilder* for common scenarios.

The use of settings will be illustrated by providing code examples.  The code within this section assumes that the finished code created by the *Bootstrap* section is used as a starting point.

## Bootstrapping Configuration

Configuring the *IConfigurationBuilder* is the same as if *NetFusion.Settings* were not being used.  Begin by adding the following *Nuget* package to the *Demo.App* project as follows:

* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Settings

Next, update the *Program* and *Startup* classes defined within the *Demo.WebApi* project:

```C#
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Configuration;

namespace Demo.WebApi
{
    // Initializes the application's configuration and logging then delegates 
    // to the Startup class to initialize HTTP pipeline related settings.
    public class Program
    {
        public static void Main(string[] args)
        {
            BuildWebHost(args).Run();
        }

        private static IWebHost BuildWebHost(string[] args) 
        {
            var configuration = CreateConfiguration(args);

            return WebHost.CreateDefaultBuilder(args)
                .UseConfiguration(configuration)
                .ConfigureLogging((context, logging) => SetupLogging(logging, configuration))
                .UseStartup<Startup>()
                .Build();
        }

        private static IConfiguration CreateConfiguration(string[] args)
        {
            var builder = new ConfigurationBuilder();
            builder.AddAppSettings();

            if (EnvironmentConfig.IsDevelopment)
            {
                builder.AddCommandLine(args);
            }

            return builder.Build();
        }

        private static void SetupLogging(ILoggingBuilder logging, IConfiguration configuration)
        {
            var minLogLevel = GetMinLogLevel(configuration);
            logging.ClearProviders();

            if (EnvironmentConfig.IsDevelopment)
            {
                logging.AddDebug().SetMinimumLevel(minLogLevel);
                logging.AddConsole().SetMinimumLevel(minLogLevel);
            }

            // Add additional logger specific to non-development environments.
        }

        // Determines the minimum log level that should be used.  First a configuration value used to specify the 
        // minimum log level is checked.  If present, it will be used.  If not found, the minimum log level based 
        // on the application's execution environment is used.
        private static LogLevel GetMinLogLevel(IConfiguration configuration)
        {
            return configuration.GetValue<LogLevel?>("Logging:MinLogLevel")
                   ?? EnvironmentConfig.EnvironmentMinLogLevel;
        }
    }
}
```

```C#
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using System;
using NetFusion.Bootstrap.Configuration;

namespace Demo.WebApi
{
    // Configures the HTTP request pipeline and bootstraps the NetFusion 
    // application container.
    public class Startup
    {
        private readonly IConfiguration _configuration;
        private readonly ILoggerFactory _loggerFactory;

        public Startup(IConfiguration configuration, ILoggerFactory loggerFactory)
        {
            _configuration = configuration ?? throw new ArgumentNullException(nameof(configuration));
            _loggerFactory = loggerFactory ?? throw new ArgumentNullException(nameof(loggerFactory)); 
        }

        public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            // Support REST/HAL based API responses.
            services.AddMvc(options => {

            });

            // Create and NetFusion application container based on Microsoft's abstractions:
            var builtContainer = CreateAppContainer(services, _configuration, _loggerFactory);

            // Start all modules in the application container and return created service-provider.
            // If an open-source DI container is needed, this is where it would be populated and returned.
            builtContainer.Start();
            return builtContainer.ServiceProvider;
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            IApplicationLifetime applicationLifetime)
        {
            // This registers a method to be called when the Web Application is stopped.
            // In this case, we want to delegate to the NetFusion AppContainer so it can
            // safely stopped.
            applicationLifetime.ApplicationStopping.Register(OnShutdown);

            app.UseAuthentication();
            app.UseMvc();
        }

        // Creates a NetFusion application container used to populate the service-collection 
        // for a set of discovered plug-ins.
        private IBuiltContainer CreateAppContainer(IServiceCollection services, IConfiguration configuration, ILoggerFactory loggerFactory)
        {
            // Creates an instance of a type resolver that will look for plug-ins within 
            // the assemblies matching the passed patterns.
            var typeResolver = new TypeResolver(
                "Demo.WebApi",
                "Demo.*");

            return services.CreateAppBuilder(configuration, loggerFactory, typeResolver)
                .Bootstrap(c => {

                    c.WithServices(reg =>
                     {
                         //  Any additional services or overrides can be registered here.
                     });
                })
                .Build();
        }

        private static void OnShutdown()
        {
            AppContainer.Instance.Dispose();
        }
    }
}
```


The important parts of the above code are the *CreateConfiguration* method and the passing of the returned *IConfiguration* to the *UseConfiguration* method of the *WebHost*.  The code within the *CreateConfiguration* method initializes a *ConfigurationBuilder* and returns a created *IConfiguration* instance.  Details on how to initialize a *ContainerBuilder* can be found online since they are not *NetFusion* specific.  However, *NetFusion* provides the following two *IConfigurationBuilder* extensions:

* *AddAppSettings*:  This extension method initializes configuration based on the following convention where settings in each subsequent file will override any prior setting values:

  * appsettings.json
  * appsettings.{environment}.json
  * appsettings.{machine-name}.json

* *AddDockerDefaultSettings:* This extension method uses a convention that is suited for *Docker*:

  * Loads all settings specified as environment variables.
  * Then if the application is executing in *Development*, the above *AddAppSettings* is called to allows developers to override any settings specified as environment variables.  All configuration settings, when running in *Test* and *Production* environments, are sourced from environment variables.

Within the *Startup* code file, the *IConfiguration* instance is passed to the *CreateAppBuilder* method when creating the *NetFusion* application container.  This is similar to passing the *ILoggerFactory* reference since the *NetFusion* application container is dependent only on *Microsoft's* service abstractions.

## Defining Application Settings

After configuration has been initialized, the next step is to create one or more application settings.  Add the following example settings class to the *Demo.App* project as follows:

* $ > ./src/Demo.App/ServiceSettings.cs
* $ nano ./src/Demo.App/ServiceSettings.cs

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

* $ nano ./src/Demo.WebApi/appsettings.json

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

* $ > ./src/Demo.WebApi/Controllers/SettingsController.cs
* $ nano ./src/Demo.WebApi/Controllers/SettingsController.cs

```C#
using Demo.App;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers
{
    [Route("api/settings")]
    public class SettingsController : Controller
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

* http://localhost:5000/api/settings

The following shows the results:

![IMAGE](./img/settings/controller.settings.response.png)

Note the following about this example:

* The settings class is just a simple class definition with the *ConfigurationSection* attribute specified.
* The attribute indicates the section path from which the settings should be loaded.
* The application settings can be injected directly into dependent components.
* If the *ConfigurationSection* attribute is not specified, a warning is written to the log.

## Adding Validation

When a setting class is injected into a dependent component, the setting class's state is validated.  Since setting classes are simple structures, the default validation provided by *NetFusion* is used.  For more information on validation, refer to the *NetFusion* validation section.  Update the above settings class to include the following validations:

* $ nano ./src/Demo.App/ServiceSettings.cs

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

Verify that the settings still correctly load by invoking the following two URL:

* http://localhost:5000/api/settings

Next, update the *appsetting.json* file to include invalid data and re-execute the above two URL to test the validation.

* $ nano ./src/Demo.WebApi/appsettings.json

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

Execute the URL again and the following log message should be written:

![IMAGE](./img/settings/invalid.settings.log.png)