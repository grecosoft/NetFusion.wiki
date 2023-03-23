# Bootstrap Builder

| NuGet Package | NetFusion.Builder                                            |
| ------------- | ------------------------------------------------------------ |
| Types         | IServiceCollection (Microsoft), ICompositeContainerBuilder, ICompositeApp |
| Sample Code   | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/Bootstrap) |

The Plug-in topic discussed how to add *PluginBase* derived classes to each of the projects representing the following:

* Host Plug-in WebApi
* Application Plug-in Class Library
* Core Plug-in Class Library

When the host application starts, a reference to *ICompositeContainerBuilder* is obtained to which the plug-ins are added.  After all plug-ins are added, the *Compose* method is called which starts the bootstrap process.  *Modules*, discussed in an upcomming section, contain the code that executes as each Plug-in is bootstrapped.  

While this section adds plug-ins, no code will be executed until modules are added.  When the *Compose* method is called, each plug-in module is executed resulting in a singleton instance of *ICompositeApp* being added to Microsoft's *IServiceCollection* dependency-injection container.   Before the host is ran, a reference to the built *ICompositeApp* instance is obtained and started.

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

When a new WebApi project is created, the minimal *Program* file is defined as follows:

```C#
// Add services to the container.

builder.Services.AddControllers();

var app = builder.Build();

// Configure the HTTP request pipeline.
app.UseHttpsRedirection();

app.UseAuthorization();
app.MapControllers();

app.Run();
```

The following shows the code referencing *ICompositeContainerBuilder* to which the plug-ins are added:

```C#
using App.Component.Plugin;
using Core.Component.Plugin;
using NetFusion.Base.Logging;
using NetFusion.Builder;
using WebApiHost.Plugin;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Logging.AddConsole();

// Add Plugins to the Composite-Container:
builder.Services.CompositeContainer(builder.Configuration, new NullExtendedLogger())
    .AddPlugin<CorePlugin>()
    .AddPlugin<AppPlugin>()
    .AddPlugin<WebApiPlugin>()
    .Compose();

var app = builder.Build();

app.UseHttpsRedirection();
app.UseAuthorization();

app.MapControllers();

await app.Run();    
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

The log writes details for each registered plug-in.  Additional logs are written once modules are added in a following section.  Note that the *NullExtendedLogger* just serializes the log parameters to JSON.  Since the logs are structure based, the log parameters and not directly written in the message.  Within the logging section, *Serilog* will be configured which knows how to display and search these types of structured log messages.  Below is an abbreviated version of the log showing a plug-in has been bootstrapped:

```json
{
  "logLevel": 2,
  "message": "NetFusion {Version} Bootstrapping"
}
{PluginType} {Name} Composed
{PluginType} {Name} Composed
{PluginType} {Name} Composed
```

## Starting and Stopping Composite Application

After the Host application has added the needed plug-ins and invoked the *Compose* method, the *IServiceCollection* will have been fully populated.  Before calling the *RunAsync* method on WebApplication, all plug-in modules need to be started.  As part of the bootstrap process, a service named *IComposeApp* is registered within the DI container.  This interface represents the built application and provides methods for starting and stopping the plug-ins.  The following shows the completed *Program* file: 

``` bash
nano ./WebApiHost/Program.cs
```

```C#
using App.Component.Plugin;
using Core.Component.Plugin;
using NetFusion.Base.Logging;
using NetFusion.Bootstrap.Container;
using NetFusion.Builder;
using WebApiHost.Plugin;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Logging.AddConsole();

// Add Plugins to the Composite-Container:
builder.Services.CompositeContainer(builder.Configuration, new NullExtendedLogger())
    .AddPlugin<CorePlugin>()
    .AddPlugin<AppPlugin>()
    .AddPlugin<WebApiPlugin>()
    .Compose();

var app = builder.Build();

app.UseHttpsRedirection();
app.UseAuthorization();

app.MapControllers();

// Reference the Composite-Application to start the plugins then
// start the web application.
var compositeApp = app.Services.GetRequiredService<ICompositeApp>();
var lifetime = app.Services.GetRequiredService<IHostApplicationLifetime>();

lifetime.ApplicationStopping.Register(() =>
{
    compositeApp.Stop();
});
                  
await compositeApp.StartAsync();
await app.RunAsync();    
```

The above code completes the following:

* Builds the WebApplication as typically done within a .NET host project.
* Obtains a reference to *ICompositeContainerBuilder* by using the *CompositeContainer* *IServiceCollection* extension method.
* Add the required plugins.
* After the *WebApplication* is built, the *IServiceProvider* is available and used to obtain a reference to the created *ICompositeApp*.
* The *StartAsync* method is invoked on the composite-application.
* When the host is stopped, the *Stop* method is invoked on the composite-application.
* *RunAsync* is then called on built *WebApplication*

## Summary

When reusing shared functionality among microservices, the Host application often has to understand the details required to register and configure reusable services.  This becomes a maintenance issue when a reusable assembly is used among several Microservices.

NetFusion solves this issue by encapsulating the initialization and configuration of a reusable services behind a concept of a plug-in.  Instead of having to configure and register services, all the Host application is responsible for is added Plug-ins to the *Composite Application*.  Plug-ins are added by referencing the *ICompositeContainerBuilder* returned from the *IServiceCollection* extension method.  

After the plug-ins are added, and the *Compose* method is invoked on the *ICompositeContainerBuilder* interface, all plug-ins will have been called and their available services configured and added to the *IServiceCollection* DI Container.  These services can then be injected as normal into application specific components.

## Next Steps

The next section will add *Modules* to the plug-ins registered within this section.  Modules are responsible for running the code required when a Plug-in bootstraps.  Before modules are added, Serilog and SEQ will be added so the structured log messages can be easly viewed and searched.