# Bootstrapping - Overview

The bootstrap process builds an application container composed from plug-in modules.  A plug-in is an assembly containing a class deriving from *PluginBase* and one or more classes deriving from *PluginModule*.  These convention based classes provide consistent structure and configuration among all plug-ins from which a microservice is built. 

The plug-ins used by a microservice are specified using the *ICompositeContainerBuilder* class during the bootstrap process.  A reference to the *ICompositeContainerBuilder* is obtained by calling the *CompositeContainer* extension method defined for *IServiceCollection* when configuring the host application.

The end result of the bootstrap process is a *ServiceCollection* populated from all the plugin modules.  Before the *ServiceProvider* is created, the *ICompositeApp* service is added representing the built composite-application.  

## Creating Microservice

To increase developer productivity, a custom project template has been created similar to Microsoft's *WebApi* template.  However, this template will create a solution consisting of the following projects:

* __Domain__: Contains the application's domain model. 
* __App__:  Contains the application services, event-handlers, command-handlers, and query-handlers.
* __Infra__: Contains any classes that are implementation specific such as repositories or calls to external services.
* __WebApi__: The host application providing a REST Api.

### Create Solution

Complete the following to create a new microservice:

1. Install the .NET Core CLI Microservice template.  After installed, a new project type of *nf.micro-srv* will be listed.

```bash
$ dotnet new --install Netfusion.Templates.MicroService
```

2.  Create a directory with the name of your microservice.  All of the documentation is based on an example microservice named *Demo*.

```bash
$ mkdir Demo
$ cd Demo
````

3.  Run the following command to create the microservice based solution:

```bash
$ dotnet new nf.micro-srv
```

4.  Build and Run microservice:

```bash
$ dotnet build
$ cd src/Demo.WebApi
$ dotnet run
```

1. __Create project structure__

```bash
mkdir StarterApp 
cd StarterApp 
dotnet new sln 
mkdir src
```

2. __Create Domain project:__

```bash
dotnet new classlib --output ./src/Demo.Domain 
dotnet sln add ./src/Demo.Domain/Demo.Domain.csproj 
dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Bootstrap
```

3. __Create WebApi Host__

```bash
dotnet new webapi --output ./src/Demo.WebApi
dotnet sln add ./src/Demo.WebApi/Demo.WebApi.csproj
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj reference ./src/Demo.Domain/Demo.Domain.csproj
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Builder
```

3. __Create Application Project:__

```bash
dotnet new classlib --output ./src/Demo.App
dotnet sln add ./src/Demo.App/Demo.App.csproj
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj reference ./src/Demo.App/Demo.App.csproj
dotnet add ./src/Demo.App/Demo.App.csproj reference ./src/Demo.Domain/Demo.Domain.csproj
dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Bootstrap
```

4. __Create Core/Infrastructure Project:__

```bash
dotnet new classlib --output ./src/Demo.Infra
dotnet sln add ./src/Demo.Infra/Demo.Infra.csproj
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj reference ./src/Demo.Infra/Demo.Infra.csproj
dotnet add ./src/Demo.Infra/Demo.Infra.csproj reference ./src/Demo.Domain/Demo.Domain.csproj
dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.Bootstrap
```

### Define Project Plugin Classes
For a project to be invoked during the bootstrap process, it must define a *PluginBase* derived class that is added to the *CompositeContainerBuilder*.  In addition, the project should define one or more derived *PluginModule* classes containing bootstrap code specific to the plugin.  Each defined plugin is one of the following types:

* __Host__: Indicates that the plugin project is the executing host.  This is the project that will build the composite-container for a set of plugin defined classes. 
* __Application__: Indicates that the plugin project contains application specific classes and implementations that are specific to the application domain and not shared across domains.
* __Core__: Indicates that the plugin project contains classes and implementations that are shared across multiple application domains.

Define a Plugin and Module derived classes in each of the four projects based on their purpose:

#### Demo.Domain

Add the following code the the *DomainPlugin* class:

```bash
mkdir ./src/Demo.Domain/Plugin
touch ./src/Demo.Domain/Plugin/DomainPlugin.cs
nano ./src/Demo.Domain/Plugin/DomainPlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.Domain.Plugin
{
    public class DomainPlugin : PluginBase
    {
        public override string PluginId => "BD556571-695C-4F7E-B02F-811DA2ACB16C";
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
        public override string Name => "Domain Model Component";
        
        public DomainPlugin()
        {
            Description = "Plugin component containing the Microservice's domain model.";
        }
    }
}
```

#### Demo.App

Add the following code to the *AppPlugin* and *ServiceModule* classes:

```bash
mkdir ./src/Demo.App/Plugin
touch ./src/Demo.App/Plugin/AppPlugin.cs
nano ./src/Demo.App/Plugin/AppPlugin.cs
```

```C#
using Demo.App.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin
{
    public class AppPlugin : PluginBase
    {
        public override string PluginId => "C7D17C4B-2604-4310-97B7-7208AD8027F3";
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
        public override string Name => "Application Services Component";

        public AppPlugin()
        {
            AddModule<ServiceModule>();

            Description = "Plugin component containing the Microservice's application services.";
        }   
    }
}
```

```bash
mkdir ./src/Demo.App/Plugin/Modules
touch ./src/Demo.App/Plugin/Modules/ServiceModule.cs
nano ./src/Demo.App/Plugin/Modules/ServiceModule.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin.Modules
{
    public class ServiceModule : PluginModule
    {
        
    }
}
```

#### Demo.Infra

Add the following code to the *InfraPlugin* and *RepositoryModule* classes:

```bash
mkdir ./src/Demo.Infra/Plugin
touch ./src/Demo.Infra/Plugin/InfraPlugin.cs
nano ./src/Demo.Infra/Plugin/InfraPlugin.cs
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

            Description = "Plugin component containing the application infrastructure.";
        }
    }
}
```

```bash
mkdir ./src/Demo.Infra/Plugin/Modules
touch ./src/Demo.Infra/Plugin/Modules/RepositoryModule.cs
nano ./src/Demo.Infra/Plugin/Modules/RepositoryModule.cs
```

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Catalog;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra.Plugin.Modules
{
    public class RepositoryModule : PluginModule
    {
        public override void ScanPlugins(ITypeCatalog catalog)
        {
            catalog.AsImplementedInterface("Repository", ServiceLifetime.Scoped);
        }
    }
}
```

#### Demo.WebApi

Add the following code to the *WebApiPlugin* and *ServiceModule* classes:

```bash
mkdir ./src/Demo.WebApi/Plugin
touch ./src/Demo.WebApi/Plugin/WebApiPlugin.cs
nano ./src/Demo.WebApi/Plugin/WebApiPlugin.cs
```

```C#
using Demo.App.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;

namespace Demo.WebApi.Plugin
{
    public class WebApiPlugin : PluginBase
    {
        public override string PluginId => "AD13D4BB-87E4-4F73-8C6E-23BD03ABC433";
        public override PluginTypes PluginType => PluginTypes.HostPlugin;
        public override string Name => "WebApi REST Host";

        public WebApiPlugin()
        {
            AddModule<ServiceModule>();
            
            Description = "WebApi host exposing REST/HAL based Web API.";
        }
    }
}
```

```bash
mkdir ./src/Demo.WebApi/Plugin/Modules
touch ./src/Demo.WebApi/Plugin/Modules/ServiceModule.cs
nano ./src/Demo.WebApi/Plugin/Modules/ServiceModule.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.WebApi.Plugin.Modules
{
    public class ServiceModule : PluginModule
    {
        
    }
}
```

### Define WebApi Startup Class

The *Startup* class is responsible calling the *CompositeContainer* extension method of *IServiceCollection* 
and adding one or more plugin classes.  Replace the contents of the generated *Startup* class with the following:

```bash
touch ./src/Demo.WebApi/Startup.cs
nano ./src/Demo.WebApi/Startup.cs
```


```C#
using Demo.App.Plugin;
using Demo.Domain.Plugin;
using Demo.Infra.Plugin;
using Demo.WebApi.Plugin;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Builder;

namespace Demo.WebApi
{
    // Configures the HTTP request pipeline and bootstraps the NetFusion application container.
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
                .AddPlugin<InfraPlugin>()
                .AddPlugin<AppPlugin>()
                .AddPlugin<DomainPlugin>()
                .AddPlugin<WebApiPlugin>()
                .Compose();

            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        { 
            app.UseMvc();
        }
    }
}
```

### Define WebApi Program Class

The *Program* class is responsible for creating the web host, initializing configuration and logging, then registering the *Startup* class.  After the web host is created, the *StartAsync* method is invoked on the created composite-application.  Replace the generated *Program* class with the following:

```bash
touch ./src/Demo.WebApi/Program.cs
nano ./src/Demo.WebApi/Program.cs
```

```C#
using System;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using NetFusion.Builder;

namespace Demo.WebApi
{
    public class Program
    {
        public static async Task  Main(string[] args)
        {
            IWebHost webHost = BuildWebHost(args);
            
            var compositeApp = webHost.Services.GetService<ICompositeApp>();
            var lifetime = webHost.Services.GetService<IApplicationLifetime>();

            lifetime.ApplicationStopping.Register(() =>
            {
                compositeApp.Stop();
            });
                  
            await compositeApp.StartAsync();
            await webHost.RunAsync();  
            
            Console.WriteLine("Web Api Services Stopped.");
        }
        
        private static IWebHost BuildWebHost(string[] args) 
        {
            return WebHost.CreateDefaultBuilder(args)
              .ConfigureAppConfiguration((context, builder) => { 
                  
                  SetupConfiguration(builder, context.HostingEnvironment);
              })
              .ConfigureLogging(SetupLogging)
              .ConfigureServices(services =>
              {

              })
              .UseStartup<Startup>()
              .Build();
        }

        private static void SetupConfiguration(IConfigurationBuilder builder, IHostingEnvironment hostingEnv)
        {
            builder.Sources.Clear();
            builder.AddAppSettings(hostingEnv);

            if (hostingEnv.IsDevelopment())
            {
                builder.AddCommandLine(Environment.GetCommandLineArgs());
            }
        }

        private static void SetupLogging(WebHostBuilderContext context, ILoggingBuilder builder)
        {
            builder.ClearProviders();

            if (context.HostingEnvironment.IsDevelopment())
            {
                builder.AddDebug().SetMinimumLevel(LogLevel.Trace);
                builder.AddConsole().SetMinimumLevel(LogLevel.Trace);
            }
            else
            {
                builder.AddConsole().SetMinimumLevel(LogLevel.Warning);
            }
        }
    }
}
```

#### Add Test Controller

Complete the following to define a WebApi controller that will return the application's composite log.  The composite log is a structure that can be serialized to JSON showing the plugin details from which an application is composed.

Define the *LogController* class as follows:

```bash
touch ./src/Demo.WebApi/Controllers/LogController.cs
nano ./src/Demo.WebApi/Controllers/LogController.cs
```

```C#
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;

namespace Demo.WebApi.Controllers
{
    [Route("api/log")]
    public class LogController : Controller
    {
        private readonly ICompositeApp _compositeApp;
        
        public LogController(ICompositeApp compositeApp)
        {
            _compositeApp = compositeApp;
        }
        
        [HttpGet("composite")]
        public IActionResult GetLog()
        {
            return Ok(_compositeApp.Log);
        }
    }
}
```

#### Run the Web Host

Within the *StarterApp* directory, complete the following:

```bash
dotnet restore
dotnet build
cd ./src/Demo.WebApi
dotnet run
```

Next, issue a HTTP GET to the following URL:  http://localhost:5000/api/log/composite

The following is an example executing the URL from PostMan:

![IMAGE](./img/bootstrap/composite.log.postman.png)

## Summary

The following can be observed from building the above sample project.  View the corresponding sections for details on defining plugin modules and configurations.

* A .NET Project becomes a plugin by defining a *PluginBase* derived class.
* Each plugin must have an unique *PluginId*.
* A plugin project can define one or more *PluginModule* derived classes added to a plugin by calling *AddModule* within the plugin's constructor.
* From within the ASP.NET WebApi *Startup* class, a composite container application is created by invoking the *CompositeContainer* extension method on the *IServiceCollection* interface.
* Plugins are added to the composite container by calling the *AddPlugin* method on the returned *ICompositeContainerBuilder* instance.
* Additional NetFusion based plugins are used by adding the plugin's defined plugin class to the composite container.
* All NetFusion based plugins provide a *ICompositeContainerBuilder* extension method that can be called to add the plugin without having to know the name of the defined plugin class.  For example, the NetFusion.Messaging core plugin defines a *ICompositeContainerBuilder* extension message named *AddMessaging*.
