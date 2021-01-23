# Bootstrapping - Configuration

Often, a plugin will need configurations specified by the host application when creating the container.  These configurations can be used by modules during initialization.  A plug-in configuration is defined by implementing the *IPluginConfig* interface.  Plugin configurations are used to alter a plugin's configuration.

| nuget    | NetFusion.Bootstrap                                   |
| -------- | ----------------------------------------------------- |
| types    | IPluginConfig, ICompositeContainerBuilder             |

---

![IMAGE](./img/lightbulb-icon.png)*Plugin configurations are used during the bootstrap process and are unrelated to .NET Core configuration settings.*  

---

The following shows an example configuration being declared within the core plugin:

```bash
# The following assumes Demo is the current working directory.
touch ./src/Components/Demo.Core/Plugin/Configs/ValidRangeConfig.cs
nano ./src/Components/Demo.Core/Plugin/Configs/ValidRangeConfig.cs
```

```C#
using System;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Core.Plugin.Configs
{
    public class ValidRangeConfig : IPluginConfig
    {
        public int MinValue { get; private set; } = 5;
        public int MaxValue { get; private set; } = 10;

        public void SetRange(int minValue, int maxValue)
        {
            if (minValue > maxValue)
            {
                throw new InvalidOperationException(
                    "MinValue must be less than or equal MaxValue.");
            }

            MinValue = minValue;
            MaxValue = maxValue;
        }
    }
}
```

---

![IMAGE](./img/lightbulb-icon.png)**Note:** *It is a good practice for a configuration to be initialized with default values in case the configuration is not set by the host application when initializing the container.*

---

A plugin configuration can be accessed within a module by using the *Context* property as follows:

```bash
touch ./src/Components/Demo.Core/Plugin/Modules/RangeModule.cs
nano ./src/Components/Demo.Core/Plugin/Modules/RangeModule.cs
```

```C#
using Demo.Core.Plugin.Configs;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Common.Extensions;

namespace Demo.Core.Plugin.Modules
{
    public class RangeModule : PluginModule
    {
        public override void Initialize()
        {
            var config = Context.Plugin.GetConfig<ValidRangeConfig>();
            Context.BootstrapLogger.Add(LogLevel.Debug, config.ToIndentedJson());
        }
    }
}
```

Next, the *ValidRangeConfig* and *RangeModule* classes are added to the core plugin definition as follows:

```bash
nano ./src/Components/Demo.Core/Plugin/CorePlugin.cs
```

```C#
using Demo.Core.Plugin.Configs;
using Demo.Core.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Core.Plugin
{
    public class CorePlugin : PluginBase
    {
        public override string PluginId => "281a5f10-b735-448c-81c4-af71858dae9f3";
        public override PluginTypes PluginType => PluginTypes.CorePlugin;
        public override string Name => "Core Component";

        public CorePlugin()
        {
            AddConfig<ValidRangeConfig>();
            AddModule<RangeModule>();

            Description = "Plugin component containing the Microservice's domain model.";
        }
    }
}
```

Run the WebApi application and observe the logging of the configuration's default values.

```bash
cd ./src/Demo.Web
dotnet run
```

![IMAGE](./img/bootstrap/configuration.default.values.png)

Next, these default values will be overridden by calling the *InitPluginConfig* method when creating the composite-container.  

```bash
cd ../../
nano ./src/Demo.WebApi/Startup.cs
```

```C#
public void ConfigureServices(IServiceCollection services)
{
    services.CompositeContainer(_configuration, new NullExtendedLogger())

        .AddPlugin<CorePlugin>()
        .InitPluginConfig<ValidRangeConfig>(
            range => range.SetRange(1000, 5000))

        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Build();

    services.AddControllers();
}
```

Rerun the WebApi service and observe that the values are now set to those specified:

![IMAGE](./img/bootstrap/configuration.override.values.png)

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

## Summary

Plugin configurations provide a simple way for the host to configure plugins.  This allows the settings to be specified fluently in the same area where plugins are added to the *ICompositeContainerBuilder*.  
