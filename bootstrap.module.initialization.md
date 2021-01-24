# Module Creation & Initialization

This topic will discuss creating modules that are adding to plugins.  A Plugin can have one or more Modules registered that are called during the bootstrap process.  All code to be executed for a Plugin goes within a module.  

---

![IMAGE](./img/lightbulb-icon.png) The code executed within a Plugin is responsible for finding specific information, defined by the running microservice, and using it to configure services that are added to the overall dependency-injection container.  For example, the RabbitMQ plugin contains a module that searches for all Exchange-Registries describing to which queues and topics messages are sent.  Another module within the plugin finds all message handlers and subscribes them to their associated queue or topic.  Another common module trait is caching metadata found when the application starts so it can be quickly used at runtime.

---

 The following will be discussed:

* Declaring a *Plugin Module* class
* Adding Module to a Plugin
* Overriding the *Initialization* and *Configuration* base methods
* Accessing *PluginContext* from within a module
* Defining an overall *Plugin-Configuration* and accessing it from within the module

## Module Declaration

Modules are easy to create and add to a plugin.  In this section, one module will be added to the App.Component project and the Core.Component project will define two modules.  Complete the following to add the needed classes:

```bash
mkdir ./App.Component/Plugin/Modules
mkdir ./Core.Component/Plugin/Modules
```

Add one module classes to the App.Component project:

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

Next, add each of the modules to their respective project's Plugin definition by calling the AddModule method for each module:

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
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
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

Run the WebApiHost application and the SEQ logs will show the added plugin modules:

```bash
cd ./WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/module-added-log.png)

## Initialization and Configuration

When each Plugin Module is bootstrapped, the base PluginModule class has several methods that can be overridden to execute code at specific points with the process.  This section will discuss the *Initialize* and *Configure* methods and subsequent sections will discuss those pertaining to their specific topic.  For example, the Service Registration topic will discuss the methods called where services can be added to the dependency-injection container.  

---

![IMAGE](./img/lightbulb-icon.png)Plugins don't need to be registered within the Startup class in any specific order.  However, the order in which the Modules are added to the Plugin determines the order in which they have their methods called.  This is only important for the Start and Stop methods.  For example, a plugin responsible for establishing connection will often need to be started before another dependent module and therefore be added first.  Also, when the Stop method is called, the order they are called is reversed.  This way, dependent objects can first be disposed before the associated connection.

---

This section will simply add log messages to each of these methods.  For each of the 4 modules, add the following code:

```C#
public override void Initialize()
{
    Console.WriteLine($"Initializing: {GetType().Name}");
}

public override void Configure()
{
    Console.WriteLine($"Configuring: {GetType().Name}");
}
```

The following shows the order in which these methods are called:

![IMAGE](./img/composite-app/init-config-order.png)

### Initialization and Configuration Order

* Plugin Modules are initialized and configured in the following order:
* All Modules contained within Core plugins are first Initialized
* Next, all Modules contained within Core plugins are Configured
* Then all Modules within Application plugins are Initialized
* This is following by all Application plugin Modules being Configured
* Lastly, all Modules within the Host plugin are Initialized then Configured

This shows that the order is based on the type of Plugin and processed in the following order:

* Core
* Application 
* Host

### Module Dependencies

The Initialize method is called on all plugin modules followed by the Configure method.  When there are multiple Plugins within the same category, the Initialize method is first invoked on all plugin modules followed by the Configure method.  When designing a plugin, and it is anticipated that another plugin within the same category will need to reference information it provides, the logic should be placed within the Initialize method.  Therefore, when a plugin module needs to reference information provided by another plugin module within the same category, it should be placed within the Configure method.  This assures that the information will have been initialized.

## Accessing PluginContext and its Uses

Each derived Plugin Module can reference the property named Context of the the ModuleContext.  This class contains several helpful properties that can be accessed within the methods invoked on a module.  Such as the Initialize and Configure methods discussed above.  Additional properties will be discussed in within future topics when appropriate and the core properties will be discussed here.  

| Property      | Usage                                                        |
| ------------- | ------------------------------------------------------------ |
| AppHost       | Reference to the host plugin for reading associated metadata.  This can be helpful, for example, if the unique Id of the host's plugin is needed for recording associated information.  For example, message broker queues can be tagged with the Id of a microservice's host so all running instances can subscribe the the same queue belonging to it microservice. |
| Plugin        | Reference to the plugin in which the module is contained.    |
| Configuration | Reference to Microsoft's *IConfiguration* instance.  Can be used to read application settings pertaining to the plugin module stored within the  settings of the host process. |
| LoggerFactory | Reference to Microsoft's *ILoggerFactory* instance.  Can be used for creating loggers for use within a module.  Note that this can only be used once the underlying *IServiceProvider* has been created.  If this property is accessed prior to this, an exception will be thrown.  Therefore, when logs need to be written before this time, the *NfExtensions.Logger* property should be used.  This property is a reference to the *IExtendedLogger* instance passed into the *CompositeContainer* extension method when Plugins are added within the host's *Startup* class. |
| Logger        | Like the *LoggerFactory* property, can only be access after the *IServiceProvider* has been created.  This property differs from the *LoggerFactory* since is an already created logger with the type of the Plugin Module set as its Category.  The Category for Microsoft's logger is used to tag log messages so the source of the log can be determined. |

Some of these properties will be demonstrated in upcoming topic examples and within the final example at the end that builds a functioning plugin.

## Plugin Level Configurations

Some plugins require configuration options specified by the host application when the plugin is added within the host's *Startup* class.  This can be any information used by Modules within the plugin to vary its initialization and runtime behavior.  

For example, the core messaging pipeline implemented by NetFusion implements the enricher pattern.  When a message is published, it passes through zero or more enrichers that can add information to the message.  The core messaging plugin, for example, provides an enricher that will add a Correlation Guid to all messages.  The host application can register additional enrichers after optionally clearing any default registrations.  A Plugin Configuration allows the host application to easily provide such settings to the modules contained with a plugin.

The following will define a simple configuration containing message that will be logged by one of the application plugin modules.  All configuration classes implement the *IPluginConfig* marker interface.  

---

![IMAGE](./img/lightbulb-icon.png)Plugin configurations should not be confused with application settings.  The *NetFusion.Settings* plugin provides light weight extensions on top of the already feature rich .NET configuration implementation.  This will be discussed within the Settings topic.  On the other hand, Plugin Configurations are specified in code when the host is started to control options of added plugins.

---

Create the following plugin configuration:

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
        public string Message { get; private set; } = "World"

        public void SetMessage(string message) => Message = message;
    }
}
```

The only remaining steps are as follows:

* Register the configuration type within the Plugin's metadata.
* Reference the configuration within a Plugin Module.

Add a call to the AddConfig method within the constructor of the *AppPlugin* class: 

```bash
nano ./App.Component/Plugin/AppPlugin.cs
```

```C#
public AppPlugin()
{
    Description = "Example component containing application services.";
    
    AddConfig<HelloWorldConfig>();
    AddModule<AppModuleOne>();
}
```

Next, reference the Configuration within the *AppModuleOne* class and write the configured message to the console:

```bash
nano ./App.Component/Plugin/Modules/AppModuleOne.cs
```

Within the Initialize method, add the following code to read the Configuration:

```C#
public override void Initialize()
{
    Console.WriteLine($"Initializing: {GetType().Name}");
    var config = Context.Plugin.GetConfig<HelloWorldConfig>();

    if (! string.IsNullOrEmpty(config.Message))
    {
    	Console.WriteLine(
      	$"The host application with the name of: {Context.AppHost.Name} says Hello {config.Message}");
    }
}
```

Next running the WebApi host and observe the message written to the log:

```bash
cd WebApiHost 
dotnet run
```

![IMAGE](./img/composite-app/plugin-config-1.png)

The output shows that a default instance of a *Plugin Configuration* is used, with it default values, if the host application does not override and configuration settings.  Next, override the message by adding the following code within the Startup class of the WebApiHost:

```bash
nano ./WebApiHost/Startup.cs
```

```C#
public void ConfigureServices(IServiceCollection services)
{
    services.CompositeContainer(Configuration, new SerilogExtendedLogger())

        // Register Additional Plugins Here:

        .AddPlugin<CorePlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<WebApiPlugin>()

        .InitPluginConfig((HelloWorldConfig config) => config.SetMessage("is anyone home?"))

        .Compose();

    services.AddControllers();
}
```

The above code calls the InitPluginConfig method passing a delegate of the Plugin Configuration to be initialized.  Run the WebApiHost service again and verify that the message has changed.

```bach
cd WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/plugin-config-2.png)

## Plugin Extending

Often one plugin will extend another by setting information on a configuration of the plugin being extended.  For example, the *NetFusion.RabbitMQ* plugin extends the base pipeline provided by the *NetFusion.Messaging* plugin by adding a *IMessagePublisher* implementation to the *MessageDispatchConfig* as follows:

```C#
public static class CompositeBuilderExtensions
{
    public static ICompositeContainerBuilder AddRabbitMq(this ICompositeContainerBuilder composite)
    {
        return composite
            .AddSettings()
            .AddMessaging()
            .AddPlugin<RabbitMqPlugin>()
            .InitPluginConfig<MessageDispatchConfig>(config => 
                config.AddPublisher<RabbitMqPublisher>());
    }
}
```

Note that in the above code, the *RabbitMqPlugin* first adds any dependent plugins (Settings and Messaging) to the composite-container.  This is followed by adding the RabbitMQ plugin (RabbitMqPlugin).  Lastly, the plugin obtains the *MessageDispatchConfig* of the messaging plugin and adds the *RabbitMqPublisher* to the base messaging pipeline.  This is how the *RabbitMQ* plugin integrates and extends the base messaging plugin.

# Notes

* The last topic within the Bootstrap section provides more practical examples of how Plugin Modules can be used.
* Addition methods that can be override during the bootstrap process will be discussed in upcoming topics.

# Next Steps

Next, the concepts of Plugin Services and Known Plugin Types will be discussed.  Plugin services allows plugins to easily reference and consume services provided by other plugin modules.  Know Plugin Types provided a very simple way of saying:

* "Find me all types, within all registered plugins, implementing IMessageWriter and provide instances.



