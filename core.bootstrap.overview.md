# Bootstrapping - Overview

The bootstrap process builds an application container composed of plug-in components.
A plug-in is an assembly, with a plug-in manifest definition, containing classes based on a given set of conventions.  These convention based classes are instantiated during the bootstrap process and used to initialize the application container.  The end result of the bootstrap process is a populated Microsoft *ServiceCollection* from which a *ServiceProvider* is constructed and used by the host application and services defined by plugins.

The steps to create a WebApi service using the *CLI* are provided below.

## Quick-Start

Complete the following steps to create a WebApi host and a single application centric plugin using the *CLI*.  Once completed, Visual Studio Code on Linux, Mac, and Windows can be used for development.  If developing on Windows or a Mac, Visual Studio can be used to complete the below steps from the IDE.

### Create Project

1. __Create project structure__

* $ mkdir StarterApp
* $ cd StarterApp
* $ mkdir src
* $ dotnet new sln

2. __Create WebApi Host__

* $ dotnet new webapi --output ./src/Demo.WebApi
* $ dotnet sln add ./src/Demo.WebApi/Demo.WebApi.csproj

3. __Create Application Component:__

* $ dotnet new classlib --output ./src/Demo.App
* $ dotnet sln add ./src/Demo.App/Demo.App.csproj
* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj reference ./src/Demo.App/Demo.App.csproj

4. __Create Core/Infrastructure Component:__

* $ dotnet new classlib --output ./src/Demo.Infra
* $ dotnet sln add ./src/Demo.Infra/Demo.Infra.csproj
* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj reference ./src/Demo.Infra/Demo.Infra.csproj

5. __Install NuGet Packages__

* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Bootstrap
* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Bootstrap
* $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.Bootstrap

6. __Define Host Plug-in Manifests__

The manifest identifies the assembly as being the host plug-in by deriving from *IAppHostPluginManifest*:

* $ > ./src/Demo.WebApi/Manifest.cs
* $ nano ./src/Demo.WebApi/Manifest.cs

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.WebApi
{
    public class HostManifest : PluginManifestBase,
        IAppHostPluginManifest
    {
        public string PluginId => "AD13D4BB-87E4-4F73-8C6E-23BD03ABC433";
        public string Name => "Example WebApi Host";
        public string Description => "Test WebApi host application.";
    }
}
```

7. __Define Application Component Plug-in Manifest__

The manifest identifies the assembly as being a Application plug-in by deriving from *IAppComponentPluginManifest*:

* $ > ./src/Demo.App/Manifest.cs
* $ nano ./src/Demo.App/Manifest.cs

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.Infra
{
  public class Manifest : PluginManifestBase,
    IAppComponentPluginManifest
  {
    public string PluginId => "ABF99168-CFD0-4B7E-9704-4094C26FD019";
    public string Name => "Core Infrastructure Services";
    public string Description => "The plugin containing core services.";
  }
}
```

8. __Define Core/Infrastructure Component Plug-in Manifest__

The following manifest identifies the assembly as being a Core plug-in by deriving from *ICoreComponentPluginManifest*:

* $ > ./src/Demo.Infra/Manifest.cs
* $ nano ./src/Demo.Infra/Manifest.cs

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.Infra
{
    public class Manifest : PluginManifestBase,
        ICorePluginManifest
  {
    public string PluginId => "C7D17C4B-2604-4310-97B7-7208AD8027F3";
    public string Name => "Application Services";
    public string Description => "The plugin containing application services.";
  }
}
```

9. __Add bootstrap code to host__

The following code configures and bootstraps the application container.  Replace the contents of the *Startup.cs* and *Program.cs* files with the following code:

* $ > ./src/Demo.WebApi/Startup.cs
* $ nano ./src/Demo.WebApi/Startup.cs

```C#
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using NetFusion.Rest.Server.Hal;
using NetFusion.Web.Mvc;
using NetFusion.Web.Mvc.Composite;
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
            if (EnvironmentConfig.IsDevelopment)
            {
                services.AddCors();                
            }

            // Support REST/HAL based API responses.
            services.AddMvc(options => {
                options.UseHalFormatter();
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

            if (env.IsDevelopment())
            {
                string viewerUrl = _configuration.GetValue<string>("Netfusion:ViewerUrl");
                if (! string.IsNullOrWhiteSpace(viewerUrl))
                {
                    app.UseCors(builder => builder.WithOrigins(viewerUrl)
                        .AllowAnyMethod()
                        .AllowAnyHeader());
                }

                app.UseDeveloperExceptionPage();

                // https://github.com/grecosoft/NetFusion/wiki/core.logging.composite#accessing-composite-log-rest-api
                app.UseCompositeQuerying();
            }
        }

        // Creates a NetFusion application container used to populate the service-collection 
        // for a set of discovered plug-ins.
        private IBuiltContainer CreateAppContainer(IServiceCollection services, IConfiguration configuration, ILoggerFactory loggerFactory)
        {
            // Creates an instance of a type resolver that will look for plug-ins within 
            // the assemblies matching the passed patterns.
            var typeResolver = new TypeResolver(
                "StarterApp.WebApi",
                "StarterApp.*");

            return services.CreateAppBuilder(configuration, loggerFactory, typeResolver)
                .Bootstrap(c => {

                    c.WithConfig((WebMvcConfig config) =>
                     {
                         config.EnableRouteMetadata = true;
                         config.UseServices(services);
                     })
                     .WithServices(reg =>
                     {
                         //  Any additional services or overrides can be registered here.
                     });
                })
                .Build();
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
            builder.AddDockerDefaultSettings();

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

### Startup Class

The *Startup* file contains a *CreateAppContainer* method that completes the following:

1. Creates an instance of the *TypeResolver* class used to specify the patterns for which assemblies should be probed for potential plugin components.
1. Calls the *CreateAppBuilder* extension method defined for *IServiceCollection* used to create a *NetFusion* application container that will populate the service collection from plugins when built.
1. Since *NetFusion* is based on Microsoft's abstractions, the *CreateAppBuilder* method, in addition to the *ITypeResolver* instance, takes references to the *IConfiguration* and *ILoggerFactory* implementations.
1. The last line of code invokes the *Build* method on the created application container instance.  This method populates the service collection with services, defined by all plug-in modules, and returns an instance of *IBuiltContainer* containing a reference to the created *IServiceProvider* instance.

The *ConfigureServices* method defined within the *StartUp* file completes the following:

1. Invokes the *CreateAppContainer* method to obtain the built *NetFusion* application container.
1. Not needed in the above example code, but completes any other *ASP.NET Core* configurations.  After all additional configurations are completed, the *Start* method is called.  This is the last step in the *NetFusion* initialization process.
1. Returns a reference to the created *IServiceProvider* to be used by the *ASP.NET Core* framework.

### Program Class

The only code in the *Program* that is specific to *NetFusion* is the call to *AddAppSettings* within the *SetupConfiguration* method.  This is just an extension method that adds the *appsettings.json* files to the configuration as follows:

1. First settings are loaded from *appsettings.json*
1. Any settings defined within a *appsettings.ENVIRONMENT.json* are used as overrides.
1. Lastly, any settings defined within *appsettings.MACHINE_NAME.json* override any prior settings.

### Execute the WebApi service

The following will start the WebApi service to verify the the application starts and has been correctly configured.

* dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

Since the logging configuration specified that logs should be written to the console, a JSON document will be displayed showing you the structure of the composite application that was build from the discovered plugin components:

![IMAGE](./img/bootstrap/composite.log.console.png)

### Notes

* The above is the minimal bootstrap code for a functioning web application.

* The constructor of the *TypeResolver* accepts one or more patterns used to specify which assemblies should be scanned for plug-ins.  Note that a pattern matching any *NetFusion* associated plug-in is automatically added by the container.

* The application container must consist of one and only one application-host manifest.

* The *Configure* method, defined within the *Startup* class, registers a delegate that is invoked when the web application is stopped.  This method stops the *NetFusion* application container.

* After the *NetFusion* application container is build and started, the only remaining items specific to *NetFusion* are any services added to the service container by the plugins.