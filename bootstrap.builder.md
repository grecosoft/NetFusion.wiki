# Bootstrap Builder

| NuGet Package | NetFusion.Builder                                            |
| ------------- | ------------------------------------------------------------ |
| Types         | IServiceCollection (Microsoft), ICompositeContainerBuilder, ICompositeApp |
| Sample Code   | NetFusion-Examples/Examples/Source/Bootstrap                 |

The Plug-in topic discussed how to add *PluginBase* derived classes to each of the projects representing the following:

* Host Plug-in WebApi
* Application Plug-in Class Library
* Core Plug-in Class Library

When the host application starts, a reference to *ICompositeContainerBuilder* is obtained to which the plug-ins are added.  After all plug-ins are added, the *Compose* method is called which starts the bootstrap process.  *Modules*, discussed in the next section, contain the code that executes as each Plug-in is bootstrapped.  

While this section will add the plug-ins, no code will be executed until modules are added within the next section.  When the *Compose* method is called, each plug-in module is executed resulting in a singleton instance of *ICompositeApp* being added to Microsoft's *IServiceCollection* dependency-injection container.   Before the host is ran in the *Main* method, a reference to the built *ICompositeApp* instance is obtained and started.

---

![IMAGE](./img/lightbulb-icon.png) The *ICompositeApp* instance represents the built application composed from plug-ins. 

---

## Adding Plug-ins

*NetFusion* is non-intrusive since it adds service-components to Microsoft's dependency-injection container which can be injected into application-components at runtime.  *Plug-in Modules*, discussed in the next section, are responsible for initializing and configuring these service-components before they are added to the dependency-inject container.

---

![IMAGE](./img/lightbulb-icon.png)*Having a plug-in library, such as provided by NetFusion, allows for reusable plug-ins to be bootstrapped and consistently configured.  Since plug-ins can be shared between Microservices, developer's productivity greatly increases.*  

---

The following code shows obtaining a reference to *ICompositeContainerBuilder* to which the plug-ins defined within the last section are added.  This code is most often added to the *ConfigureServices* method of the *Startup* class for WebApi projects:

``` bash
nano ./WebApiHost/Startup.cs
```

When a new WebApi project is created, the *ConfigureServices* method defined within the startup class is as follows:

```C#
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllers();
}
```

The following shows the code added to reference *ICompositeContainerBuilder* to which the plug-ins are added:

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

* Calls the *CompositeContainer* *IServiceCollection* extension method to reference *ICompositeContainerBuilder* to which the plug-ins are added.
* Invokes the *Compose* method to bootstrap the plug-ins.
* The second parameter passed to *CompositeContainer* is a reference to a class implementing *IExtendedLogger* used to write logs before Microsofts's *ILogger* is available.  The *IExtendedLogger* also provides logging extensions to *ILogger* for writing structured logs as implemented by *SerilogExtendedLogger* discussed in the logging section.  The above code is passing an instance of *NullExtendedLogger* which simply writes logs to the console.

Run the WebApi and observe the logs written to the console. 

```bash
cd ./WebApiHost
dotnet run
```

The log writes details for each registered plug-in.  Additional logs are written once modules are added in a following section.  Note that the *NullExtendedLogger* just serializes the log parameters to JSON.  Since the logs are structure based, the log parameters and not directly written in the message.  Within the logging section, *Serilog* will be configured which knows how to display these types of structured log messages.  Below is an abbreviated version of the log showing that each plug-in has been bootstrapped:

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

## Starting and Stopping Composite Application

After the Host application has added the needed plug-ins and invoked the *Compose* method, the *IServiceCollection* will have been fully populated.  Before calling the *RunAsync* method on the Host, all plug-in modules need to be started.  As part of the bootstrap process, a service named *IComposeApp* is registered within the DI container.  This interface represents the built application and provides methods for starting and stopping the plug-ins.  

When a plug-in module starts is where external service calls can be made.  For example, when using the RabbitMQ plug-in, one of its modules will create the needed queues and bindings to which in-process message handlers are bound.  Likewise, when a plug-in module stops it can cleanup any needed external resources.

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

The above code completes the following:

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

This log which will be looked at in more detail within the next section, is referred to as the composite-application log.  The log writes details of how the composite-application was constructed from a set of registered plug-ins.

## Summary

Typically within the *ConfigureService* method is where the Host application registers its services.  When reusing shared functionality among microservices, the Host application often has to understand the details required to register and configure reusable services.  This becomes a maintenance issue when a reusable assembly is used among several Microservices.

NetFusion solves this issue by encapsulating the initialization and configuration of a reusable services behind a concept of a plug-in.  Instead of having to configure and register services, all the Host application is responsible for is added Plug-ins to the *Composite Application*.  Plug-ins are added by referencing the *ICompositeContainerBuilder* returned from the *IServiceCollection* extension method.  

After the plug-ins are added, and the *Compose* method is invoked on the *ICompositeContainerBuilder* interface, all plug-ins will have been called and their available services configured and added to the *IServiceCollection* DI Container.  These services can then be injected as normal into application specific components.

## Next Steps

The next section will add *Modules* to the plug-ins registered within this section.  Modules are responsible for running the code required when a Plug-in bootstraps.