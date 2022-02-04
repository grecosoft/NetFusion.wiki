# Module Creation & Initialization

| NuGet Packages | NetFusion.Bootstrap                          |
| -------------- | -------------------------------------------- |
| Types          | PluginModule                                 |
| Sample Code    | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/Bootstrap) |

This topic will discuss adding modules to plug-ins.  A Plug-in can have one or more *Modules* registered that are called during the bootstrap process.  All code to be executed by a Plug-in goes within a module.  

---

![IMAGE](./img/lightbulb-icon.png) The code executed within a *Module* is responsible for finding specific information and using it to configure services added to the  dependency-injection container.  For example, the RabbitMQ plug-in includes a module that searches for all Exchange-Registries describing the queues and topics messages are sent.  Likewise, another module within the plug-in finds all message handlers and subscribes them to their associated queue or topic.  Another common module trait is caching meta-data found when the application starts so it can be efficiently used at runtime.

---

 The following will be discussed:

* Declaring a *Plug-in Module* class
* Adding Modules to a Plug-in
* Overriding the *Initialization* and *Configuration* methods
* Accessing the *PluginContext* from within a module
* Defining an *Plug-in Configuration* and accessing it from within a module

## Module Declaration

Modules are easy to create and add to a plug-in.  In this section, one module will be added to the App.Component and WebApiHost projects while two modules will be added to the Core.Component project. Complete the following to add the needed classes:

```bash
mkdir ./App.Component/Plugin/Modules
mkdir ./Core.Component/Plugin/Modules
mkdir ./WebApiHost/Plugin/Modules
```

Add a module class to the App.Component project:

```bash
nano ./App.Component/Plugin/Modules/AppModuleOne.cs
```

``` C#
using NetFusion.Bootstrap.Plugins;

namespace App.Component.Plugin.Modules
{
    public class AppModuleOne : PluginModule
    {
        
    }
}
```

Add two modules to the Core.Component project:

``` bash
nano ./Core.Component/Plugin/Modules/CoreModuleOne.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class CoreModuleOne : PluginModule
    {
        
    }
}
```

```bash
nano ./Core.Component/Plugin/Modules/CoreModuleTwo.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class CoreModuleTwo : PluginModule
    {
        
    }
}
```

Lastly, add one module to the WebApiHost project:

```bash
nano ./WebApiHost/Plugin/Modules/HostModuleOne.cs
```

```C#
using System;
using NetFusion.Bootstrap.Plugins;

namespace WebApiHost.Plugin.Modules
{
    public class HostModuleOne : PluginModule
    {

    }
}
```

Then add each of the modules to their respective project's Plug-in definition by calling the *AddModule* method for each module:

```bash
nano ./App.Component/Plugin/AppPlugin.cs
```

```C#
using App.Component.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;

namespace App.Component.Plugin
{
    public class AppPlugin : PluginBase
    {
        public override string PluginId => "9a9ba50a-0347-455c-b2fd-68a82221d2ae";
        public override PluginTypes PluginType => PluginTypes.AppPlugin;
        public override string Name => "Application Services Component";

        public AppPlugin()
        {
            Description = "Example component containing application services.";
            
            AddModule<AppModuleOne>();
        }   
    }
}
```

``` bash
nano ./Core.Component/Plugin/CorePlugin.cs
```

```C#
using Core.Component.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin
{
    public class CorePlugin : PluginBase
    {
        public override string PluginId => "29dcf4db-064a-479b-bac5-a8e5dcced5ac";
        public override PluginTypes PluginType => PluginTypes.CorePlugin;
        public override string Name => "Core Component";

        public CorePlugin() 
        {
            Description = "Plugin component containing non application specific components.";
            
            AddModule<CoreModuleOne>();
            AddModule<CoreModuleTwo>();
        }
    }
}
```

```bash
nano ./WebApiHost/Plugin/HostPlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;
using WebApiHost.Plugin.Modules;

namespace WebApiHost.Plugin
{
    public class WebApiPlugin : PluginBase
    {
        public const string HostId = "a20e628c-fb31-4566-a43c-c2548f0a3329";
        public const string HostName = "Web Host";

        public override PluginTypes PluginType => PluginTypes.HostPlugin;
        public override string PluginId => HostId;
        public override string Name => HostName;
        
        public WebApiPlugin()
        {
            Description = "Example WebApi Host";
            
            AddModule<HostModuleOne>();
        }
    }
}
```

Run the WebApiHost application and the SEQ logs will show the added plug-in modules:

```bash
cd ./WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/module-added-log.png)

## Initialization and Configuration

When each Plug-in Module is bootstrapped, the base *PluginModule* class has several methods that can be overridden to execute code at specific points with the process.  This section will discuss the *Initialize* and *Configure* methods and subsequent sections will discuss those pertaining to their specific topic.  For example, the Service Registration topic will discuss the methods called where services can be added to the dependency-injection container.  

---

![IMAGE](./img/lightbulb-icon.png)The order in which the Modules are added to the Plug-in determines the order in which they have their methods called.  This can be important for the Start and Stop methods.  For example, a module responsible for establishing connections will often need to be started before another dependent module and would be added first.  Also, when the Stop method is called, the order they are called is reversed.  This way, dependent objects can first be disposed before their associated connection.

---

This section will simply add log messages to each of these methods.  For each of the 4 modules, add the following code:

```C#
public override void Initialize()
{
    NfExtensions.Logger.Log<PluginModule>(
        LogLevel.Information, $"Initializing: {GetType().Name}");
}

public override void Configure()
{
    NfExtensions.Logger.Log<PluginModule>(
        LogLevel.Information, $"Configuring: {GetType().Name}");
}
```

The following shows the order in which these methods are called:

![IMAGE](./img/composite-app/init-config-order.png)

### Initialization and Configuration Order

Plug-in Modules are initialized and configured in the following order:

* All modules are *Initialized* in order of their plug-in's type:  Core, Application, Host
* All modules are *Configured* in order of their plugin-in's type:  Core, Application, Host

Within a given plug-in, logic within a Module's Configure method is guaranteed to be executed after any other Module's Initialize method.  When Modules are contained within different Plug-Ins, Modules within higher classified Plug-ins are guaranteed to have their Configure method invoked after all Modules within lower classified Plug-ins.  Plug-ins are classified from lower to higher precedence in the following order:

- Core (Contains reusable Modules used by Application level Plug-ins)
- Application (Contains application centric logic often based on Core Plug-ins)
- Host (Provides an application's API and built on top of  application and core Plug-Ins)

### Module Dependencies

The initialization and configuration order needs to be taken into account when designing Plug-Ins.  Modules are used to organize a Plugin-In's logic into smaller well defined parts.  For example, one module might gather information using reflection - fine all method handlers subscribing a queue.  While another module uses this metadata and appends additional queue specific information.  In such a case, the first module would place its logic within the Initialize method while the second module's logic would be contained within the Configure method.

## Accessing PluginContext and its Uses

Each derived Plug-in Module can reference the property named *Context* on the based *ModuleContext* class.  This class contains several helpful properties that can be accessed within the methods invoked on a module.  Such as the *Initialize* and *Configure* methods discussed above.  Additional properties will be discussed within future topics when appropriate.

| Property      | Usage                                                        |
| ------------- | ------------------------------------------------------------ |
| AppHost       | Reference to the host plug-in used for reading associated meta-data.  This can be helpful, for example, if the unique Id of the host's plug-in is needed for recording associated information.  For example, message broker queues can be tagged with the Id of a microservice's host so all running instances can subscribe the the same queue belonging to its microservice. |
| Plugin        | Reference to the plug-in in which the module is contained.   |
| Configuration | Reference to Microsoft's *IConfiguration* instance.  Can be used to read application settings pertaining to the plug-in module stored within the  settings of the host process. |
| LoggerFactory | Reference to Microsoft's *ILoggerFactory* instance.  Can be used for creating loggers for use within a module.  Note that this can only be used once the underlying *IServiceProvider* has been created.  If this property is accessed prior to this, an exception will be thrown.  Therefore, when logs need to be written before this time, the *NfExtensions.Logger* property should be used.  This property is a reference to the *IExtendedLogger* instance passed into the *CompositeContainer* extension method when Plug-ins are added within the host's *Startup* class. |
| Logger        | Like the *LoggerFactory* property, can only be access after the *IServiceProvider* has been created.  This property differs from the *LoggerFactory* since is an already created logger with the type of the Plug-in Module set as its Category.  The Category for Microsoft's logger is used to tag log messages so the source of the log can be determined. |

Some of these properties will be demonstrated in upcoming topic examples.

## Plug-in Level Configurations

Some plug-ins require configuration options specified by the host application when the plug-in is added within the host's *Program* class.  This can be any information used by Modules within the plug-in to vary its initialization and runtime behavior.  

For example, the core messaging pipeline implemented by NetFusion implements the enricher pattern.  When a message is published, it passes through zero or more enrichers that can add information to the message.  The core messaging plug-in, for example, provides an enricher that will add a Correlation Guid to all messages.  The host application can access the messaging plug-in's configuration and  register additional enrichers after optionally clearing any default registrations.  A Plug-in Configuration allows the host application to easily provide such settings to the modules contained with a plug-in.

The following will define a simple configuration containing a message that will be logged by the application plug-in modules.  All configuration classes implement the *IPluginConfig* marker interface.  

---

![IMAGE](./img/lightbulb-icon.png)Plug-in configurations should not be confused with application settings.  The *NetFusion.Settings* plug-in provides light weight extensions on top of the already feature rich .net configuration implementation.  This will be discussed within the Settings topic.  On the other hand, Plug-in Configurations are specified in code when the host is started to control options of added plug-ins.

---

Create the following plug-in configuration:

```bash
mkdir ./App.Component/Plugin/Configs
nano ./App.Component/Plugin/Configs/HelloWorldConfig.cs  #nothing like a hello would example ;)
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace App.Component.Plugin.Configs
{
    public class HelloWorldConfig : IPluginConfig
    {
        public string Message { get; private set; } = "World";

        public void SetMessage(string message) => Message = message;
    }
}
```

The only remaining steps are as follows:

* Register the configuration type within the Plug-in's meta-data.
* Reference the configuration within a Plug-in Module.

Add a call to the *AddConfig* method within the constructor of the *AppPlugin* class: 

```bash
nano ./App.Component/Plugin/AppPlugin.cs
```

```C#
using App.Component.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;
using App.Component.Plugin.Configs;

namespace App.Component.Plugin
{
    public class AppPlugin : PluginBase
    {
        public override string PluginId => "9a9ba50a-0347-455c-b2fd-68a82221d2ae";
        public override PluginTypes PluginType => PluginTypes.AppPlugin;
        public override string Name => "Application Services Component";

        public AppPlugin()
        {
            Description = "Example component containing application services.";

            AddConfig<HelloWorldConfig>();
            AddModule<AppModuleOne>();
        }
    }
}
```

Next, reference the Configuration within the *AppModuleOne* class and log the configured message:

```bash
nano ./App.Component/Plugin/Modules/AppModuleOne.cs
```

Within the Initialize method, add the following code to read the Configuration:

```C#
using App.Component.Plugin.Configs;
using Microsoft.Extensions.Logging;
using NetFusion.Base;
using NetFusion.Bootstrap.Plugins;

namespace App.Component.Plugin.Modules
{
    public class AppModuleOne : PluginModule
    {
        public override void Initialize()
        {
            NfExtensions.Logger.Log<PluginModule>(
                LogLevel.Information, $"Initializing: {GetType().Name}");

            var config = Context.Plugin.GetConfig<HelloWorldConfig>();

            if (!string.IsNullOrEmpty(config.Message))
            {
                Console.WriteLine(
                  $"The host application with the name of: {Context.AppHost.Name} says Hello {config.Message}");
            }
        }

        public override void Configure()
        {
            NfExtensions.Logger.Log<PluginModule>(
               LogLevel.Information, $"Configuring: {GetType().Name}");
        }
    }
}
```

Next, run the WebApi host and observe the message written to the log:

```bash
cd WebApiHost 
dotnet run
```

![IMAGE](./img/composite-app/plugin-config-1.png)

The output shows that a default instance of a *Plug-in Configuration* is used with default values f the host application does not override and configuration settings.  Next, override the message by adding the following code within the Program class of the WebApiHost:

```bash
nano ./WebApiHost/Program.cs
```

```C#
// ..

// Add Plugins to the Composite-Container:
builder.Services.CompositeContainer(builder.Configuration, new SerilogExtendedLogger()) 
    .AddPlugin<CorePlugin>()
    .AddPlugin<AppPlugin>()
    .AddPlugin<WebApiPlugin>()
    .InitPluginConfig((HelloWorldConfig config) => config.SetMessage("is anyone home?"))
    .Compose();

// ..
```

The above code calls the *InitPluginConfig* method passing a delegate of the Plug-in Configuration to be initialized.  Run the WebApiHost service again and verify that the message has changed.

```bach
cd WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/plugin-config-2.png)

## Plug-in Extending

Often one plug-in will extend another by setting information on a configuration of the plug-in being extended.  For example, the *NetFusion.RabbitMQ* plug-in extends the base pipeline provided by the *NetFusion.Messaging* plug-in by adding a *IMessagePublisher* implementation to the *MessageDispatchConfig* as follows:

```C#
namespace NetFusion.RabbitMQ.Plugin
{
    public class RabbitMqPlugin : PluginBase
    {
        public override string PluginId => "2B389655-E790-4D30-B19C-C06AB8096C6A";
        public override PluginTypes PluginType => PluginTypes.CorePlugin;
        public override string Name => "NetFusion: RabbitMQ";
        
        public RabbitMqPlugin()
        {
            AddConfig<RabbitMqConfig>();
            
            AddModule<BusModule>();
            AddModule<PublisherModule>();
            AddModule<SubscriberModule>();
        }
    }
    
    public static class CompositeBuilderExtensions
    {
        // Adds the RabbitMQ plugin to the composite application.
        public static ICompositeContainerBuilder AddRabbitMq(this ICompositeContainerBuilder composite)
        {
            return composite
                .AddSettings()
                .AddMessaging()
                .AddPlugin<RabbitMqPlugin>()
                
                // Extend the base messaging pipeline by adding the RabbitMqPublisher.
                .InitPluginConfig<MessageDispatchConfig>(config => 
                    config.AddPublisher<RabbitMqPublisher>());
        }
    }
}
```

Note that in the above code, the *RabbitMq* Plug-in first adds any dependent plug-ins (Settings and Messaging) to the composite-container.  This is followed by adding the RabbitMQ plug-in (RabbitMqPlugin).  Lastly, the plug-in obtains the *MessageDispatchConfig* of the messaging plug-in and adds the *RabbitMqPublisher* to the messaging pipeline.  This is how the *RabbitMQ* plug-in integrates and extends the base messaging pipeline.

## Next Steps

Next, the concepts of *Plug-in Services* and *Known Plug-in Types* will be discussed.  Plug-in services allows plug-ins to easily reference and consume services provided by other plug-in modules.  Know Plug-in Types provided a very simple way of saying:

* "Find me all types, within all registered plug-ins, implementing IWidget and provide instances.



