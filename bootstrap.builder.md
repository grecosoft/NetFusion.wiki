# Bootstrap Builder

The Plugin topic discussed how to add *PluginBase* derived classes to each of the projects representing the following:

* Host Plugin WebApi
* Application Plugin Class Library
* Core Plugin Class Library

When the host application starts, a reference to *ICompositeContainerBuilder* is obtained to which the plugins are added.  After all plugins are added, the *Compose* method is called which starts the bootstrap process.  *Modules*, discussed in the next section, contain the code that executes as each *Plugin* is bootstrapped.  

While this section will add the plugins, no code will be executed until modules are added within the next section.  When the *Compose* method is called, each plugin module is executed resulting in a singleton instance of *ICompositeApp* being added to Microsoft's *IServiceCollection* dependency-injection container.   Before the *Main* method of the host process completes, a reference to the built *ICompositeApp* instance is obtained and started.

---

![IMAGE](./img/lightbulb-icon.png) The *ICompositeApp* instance represents the built application composed from plugins. 

---

## Adding Plugins

*NetFusion* is nonintrusive since it adds service-components to Microsoft's dependency-injection container which can be injected into application-components at runtime.  *Plugin Modules*, discussed in the next section, are responsible for initializing and configuring these service-components before they are added to the dependency-inject container.

The following code shows obtaining a reference to *ICompositeContainerBuilder* to which the 3 plugins defined within the last section are added.  This code is most often added to the *ConfigureServices* method of the *Startup* class for WebApi projects:

``` bash
nano ./WebApiHost/Startup.cs
```

When a new WebApi project is created, the ConfigureServices method defined within the startup class is as follows:

```C#
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllers();
}
```

The following shows the code added to reference *ICompositeContainerBuilder* to which the plugins are added:

```C#
public void ConfigureServices(IServiceCollection services)
{
    services.CompositeContainer(Configuration, new NullExtendedLogger())

        // Register Additional Plugins Here:

        .AddPlugin<CorePlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddControllers();
}
```

The above code completes the following:

* Calls the CompositeContainer *IServiceCollection* extension method to reference *ICompositeContainerBuilder* to which the plugins are added.
* Invokes the Compose method to bootstrap the plugins.
* The second parameter passed to *CompositeContainer* is a reference to a class implementing *IExtendedLogger* used to write logs before Microsofts's *ILogger* is available.  The *IExtendedLogger* also provides logging extensions to *ILogger* for writing structured logs when the *SerilogExtendedLogger* as discussed in the logging section.  The above code is passing an instance of *NullExtendedLogger* which simply writes logs to the console.

Run the WebApi and observe the logs writing to the console. 

```bash
cd ./WebApiHost
dotnet run
```

The log writes details for each registered plugin.  Additional logs are added once modules are added in the next sections.  Note that the *NullExtendedLogger* just serializes the log parameters to JSON.  Since the logs are structure based, the log parameters and not directly written in the message.  Within the logging section, *Serilog* will be configured which knows how to display these types of detailed log messages.  Below is an abbreviated version of the log showing that each plugin has been bootstrapped:

```json
{
  "message": "NetFusion {Version} Bootstrapping",
  "args": [
    "1.0.0.0"
  ]
}
{
  "logLevel": 2,
  "message": "{PluginType} {Name} Composed",
  "args": [
    3,
    "Core Component"
  ],
  "properties": [
    {
      "name": "PluginId",
      "value": "29dcf4db-064a-479b-bac5-a8e5dcced5ac",
      "destructureObjects": true
    },
    {
      "name": "Assembly",
      "value": "Core.Component, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
      "destructureObjects": true
    }
  ]
}
{
  "logLevel": 2,
  "message": "{PluginType} {Name} Composed",
  "args": [
    2,
    "Application Services Component"
  ],
  "properties": [
    {
      "name": "PluginId",
      "value": "9a9ba50a-0347-455c-b2fd-68a82221d2ae",
      "destructureObjects": true
    }
  ]
}
{
  "logLevel": 2,
  "message": "{PluginType} {Name} Composed",
  "args": [
    1,
    "Web Host"
  ],
  "properties": [
    {
      "name": "PluginId",
      "value": "a20e628c-fb31-4566-a43c-c2548f0a3329",
      "destructureObjects": true
    },
    {
      "name": "Assembly",
      "value": "WebApiHost, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
      "destructureObjects": true
    }
  ]
}
```

## Starting Composite Application

The last remaining step is to invoke the *Startup* method on the created *ICompositeApp* instance created by the bootstrap process register as a singleton component within *IServiceCollection*.  This code is placed within the Program class and looks as follows:

``` bash
nano ./WebApiHost/Program.cs
```

```C#
public static async Task Main(string[] args)
{
    IHost webHost = BuildWebHost(args);
            
    var compositeApp = webHost.Services.GetRequiredService<ICompositeApp>();
    var lifetime = webHost.Services.GetRequiredService<IHostApplicationLifetime>();

    lifetime.ApplicationStopping.Register(() =>
     {
         compositeApp.Stop();
     });
                  
     await compositeApp.StartAsync();
     await webHost.RunAsync();    
}
```

The above code completed the following:

* Builds the host as typically done within a .NET host project.
* After the host is build, the *IServiceProvider* is available and used to obtains a reference to the built *ICompositeApp*.
* The *StartAsync* method is invoked on the composite-application.
* When the host is stopped, the *Stop* method is invoked on the composite-application.

Following is the complete source for the Program class:

```C#
using System.Threading.Tasks;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;

namespace WebApiHost
{
    public class Program
    {
        public static async Task Main(string[] args)
        {
            IHost webHost = BuildWebHost(args);
            
            var compositeApp = webHost.Services.GetRequiredService<ICompositeApp>();
            var lifetime = webHost.Services.GetRequiredService<IHostApplicationLifetime>();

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
                .ConfigureAppConfiguration(SetupConfiguration)
                .ConfigureLogging(SetupLogging)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                })
                .Build();
        }

        private static void SetupConfiguration(HostBuilderContext context, 
            IConfigurationBuilder builder)
        {
            
        }
        
        private static void SetupLogging(HostBuilderContext context, 
            ILoggingBuilder builder)
        {
            
        }
    }
}
```

## Composite Application Log

Now that the composite-application has been started, additional log messages will be written when the host again when executed:

```bash
cd ./WebApiHost
dotnet run
```

```json
info: NetFusion.Bootstrap.Container.CompositeApp[0]
      Start Process: Starting Modules
[
  {
    "logLevel": 2,
    "message": "Serialization Manager Registered",
    "args": [],
    "properties": [
      {
        "name": "ManagerType",
        "destructureObjects": true
      },
      {
        "name": "ContentTypes",
        "value": {
          "serializers": [
            {
              "contentType": "application/json",
              "serializerType": "NetFusion.Serialization.JsonMessageSerializer"
            },
            {
              "contentType": "application/x-msgpack",
              "serializerType": "NetFusion.Serialization.MessagePackSerializer"
            }
          ]
        },
        "destructureObjects": true
      }
    ]
  },
  {
    "logLevel": 2,
    "message": "Scripting Service Registered",
    "args": [],
    "properties": [
      {
        "name": "Service",
        "value": "NetFusion.Base.Scripting.NullEntityScriptingService, NetFusion.Base,
        "destructureObjects": true
      }
    ]
  }
]
```

This log which will be looked at in more detail within the next section, is referred to as the composite-application log.  The log writes in create details how the composite-application was constructed for a set of registered plugins.

## Next Steps

The next section will add *Modules* to the plugins registered within this section responsible for running the code required when a Plugin bootstraps.