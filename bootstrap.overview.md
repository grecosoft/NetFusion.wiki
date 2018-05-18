# Bootstrap - Overview

The bootstrap process builds an application container composed of plug-in components.
A plug-in is an assembly, with a plug-in manifest definition, containing classes based on a given set of conventions.  These convention based classes are instantiated during the bootstrap process and used to initialize the application container.  For a detailed description of the bootstrap process and the convention based classes, view the [reference](./core.bootstrap.reference) section.  The end result of the bootstrap process is a populated Microsoft ServiceCollection from which a ServiceProvider is constructed and used by the host application and services defined by plugins.

The steps to create a WebApi service using the CLI are provided below.
The [Microservice Template](https://github.com/grecosoft/NetFusion-Tools/tree/master/dotnet/Templates/MicroService) can be installed and executed to create a complete microservice based solution.

## Quick-Start

Complete the following steps to create a WebApi host and a single application centric plugin using the CLI.  Once completed, Visual Studio Code on Linux, Mac, and Windows can be used for development.  If developing on Windows or a Mac, Visual Studio can be used to complete the below steps from the IDE.

The completed example source can be found [here](https://github.com/grecosoft/NetFusion-Tools/tree/master/Examples/Tutorials/Bootstrap)

### Create Project Structure

1. **Create project structure**

* $ mkdir StarterApp
* $ cd StarterApp
* $ mkdir src
* $ dotnet new sln

1. **Create WebApi Host**

* $ dotnet new webapi --output ./src/Demo.WebApi
* $ dotnet sln add ./src/Demo.WebApi/Demo.WebApi.csproj

1. **Create one or more Application Components:**

* $ dotnet new classlib --output ./src/Demo.App
* $ dotnet sln add ./src/Demo.App/Demo.App.csproj
* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj reference ./src/Demo.App/Demo.App.csproj

1. **Install NuGet Packages**

* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Bootstrap
* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Bootstrap

1. **Define Host Plug-in Manifests**

The manifest identifies the assembly as being the host plug-in by deriving from *IAppHostPluginManifest*

* $ > ./src/Demo.WebApi/Manifest.cs
* $ nano ./src/Demo.WebApi/Manifest.cs

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.WebApi
{
    public class HostManifest : PluginManifestBase,
        IAppHostPluginManifest
    {
        public string PluginId => "C43F7283-4F2D-4F63-A3E5-A53E4FD7861C";
        public string Name => "Example WebApi Host";
        public string Description => "Test WebApi host application.";
    }
}
```

1. **Define Application Component Plug-in Manifests**

The manifest identifies the assembly as being a Application plug-in by deriving from *IAppComponentPluginManifest*

* $ > ./src/Demo.App/Manifest.cs
* $ nano ./src/Demo.App/Manifest.cs

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.App
{
    public class Manifest : PluginManifestBase,
    IAppComponentPluginManifest
  {
    public string PluginId => "1E394149-3188-4F6C-A310-AF2114425334";
    public string Name => "Application Services";
    public string Description => "The plugin containing application services.";
  }
}
```

1. **Add bootstrap code to host**

The following code configures and bootstraps the application container.  Replace the contents of the Startup.cs and Program.cs files with the following code:

* $ > ./src/Demo.WebApi/Startup.cs
* $ nano ./src/Demo.WebApi/Startup.cs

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

        public Startup(IConfiguration configuration)
        {
            _configuration = configuration;
            _loggerFactory = CreateLoggerFactory(configuration);
        }

        public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            var builtContainer = CreateAppContainer(services, _configuration, _loggerFactory);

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

            app.UseDeveloperExceptionPage();
        }

        // Creates a NetFusion application container used to populate the service-collection 
        // for a set of discovered plug-ins.
        private IBuiltContainer CreateAppContainer(IServiceCollection services, 
            IConfiguration configuration,
            ILoggerFactory loggerFactory)
        {
            // Creates an instance of a type resolver that will look for plug-ins within 
            // the assemblies matching the passed patterns.
            var typeResolver = new TypeResolver(
                "StarterApp.WebApi",
                "StarterApp.*");

            return services.CreateAppBuilder(
                        configuration,
                        loggerFactory,
                        typeResolver)
                .Build();
        }

        private static ILoggerFactory CreateLoggerFactory(IConfiguration configuration)
        {
            var minLogLevel = GetMinLogLevel(configuration);
            var loggerFactory = new LoggerFactory();

            if (EnvironmentConfig.IsDevelopment)
            {
                loggerFactory
                    .AddDebug(minLogLevel)
                    .AddConsole(minLogLevel);
            }
            else // PRODUCTION and STAGING/TEST
            {

            }

            return loggerFactory;
        }

        // Determines the minimum log level that should be used.  First a configuration value used to specify the minimum log level is checked.  If present, it will be used.  If not found, the minimum log level based on the application's execution environment is used.
        private static LogLevel GetMinLogLevel(IConfiguration configuration)
        {
            return configuration.GetValue<LogLevel?>("Logging:MinLogLevel")
                   ?? EnvironmentConfig.EnvironmentMinLogLevel;
        }

        private static void OnShutdown()
        {
            AppContainer.Instance.Stop();
        }
    }
}
```

* $ > ./src/Demo.WebApi/Program.cs
* $ nano ./src/Demo.WebApi/Program.cs

```C#
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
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

        private static IWebHost BuildWebHost(string[] args) =>
            WebHost.CreateDefaultBuilder(args)
                .ConfigureAppConfiguration((context, configBuilder) => SetupConfiguration(configBuilder))
                .UseStartup<Startup>()
                .Build();

        private static void SetupConfiguration(IConfigurationBuilder configBuilder)
        {
            configBuilder.AddAppSettings();
        }
    }
}
```

### Startup Class

The *Startup* file contains a *CreateAppContainer* method that completes the following:

1. Creates an instance of the *TypeResolver* class used to specify the patterns for which assemblies should be probed for potential plugin components.
1. Calls the *CreateAppBuilder* extension method defined for *IServiceCollection* used to create a NetFusion application container that will populate the service collection from plugins when built.
1. Since *NetFusion* is based on Microsoft's abstractions, the *CreateAppBuilder* method, in addition to the *ITypeResolver* instance, takes references to the *IConfiguration* and *ILoggerFactory* implementations.
1. The last line of code invokes the *Build* method on the created application container instance.  This method populates the service collection with services, defined by all plug-in modules, and returns an instance of *IBuiltContainer* containing a reference to the created *IServiceProvider* instance.

The *ConfigureServices* method defined within the *StartUp* file completes the following:

1. Invokes the *CreateAppContainer* method to obtain the built NetFusion application container.
1. Not needed in the above example code, but completes any other ASP.NET Core configurations.  After all additional configurations are completed, the *Start* method is called.  This is the last step in the *NetFusion* initialization process.
1. Returns a reference to the created *IServiceProvider* to be used by the ASP.NET Core framework.

### Program Class

The only code in the *Program* that is specific to *NetFusion* is the call to *AddAppSettings* within the *SetupConfiguration* method.  This is just an extension method that adds the appsettings.json files to the configuration as follows:

1. First settings are loaded from *appsettings.json*
1. Any settings defined within a *appsettings.ENVIRONMENT.json* are used as overrides.
1. Lastly, any settings defined within *appsettings.MACHINE_NAME.json* override any prior settings.

### Execute the WebApi service

The following will state the WebApi service to verify the the application starts and has been correctly configured.

* dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

Since the logging configuration specified that logs should be written to the console, a JSON document will be displayed showing you the structure of the composite application that was build from the discovered plugin components:

![IMAGE](./img/bootstrap/composite.log.console.png)

### Notes

* The above is the minimal bootstrap code for a functioning web application.  Documentation for other plug-ins will add additional plug-in specific configurations when needed.

* The constructor of the *TypeResolver* accepts one or more patterns used to specify which assemblies should be scanned for plug-ins.  Note that a pattern matching any NetFusion associated plug-in is automatically added by the container.

* The application container must consist of one and only one application-host manifest.

* The *Configure* method, defined within the *Startup* class, registers a delegate that is invoked when the ASP.NET Core is stopped.  This method stops the *NetFusion* application container.

* After the *NetFusion* application container is build and started, the only things specific to *NetFusion* remaining are any services added to the service container implemented by the plugins.