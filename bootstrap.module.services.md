# Bootstrap Module Services

| NuGet Packages | NetFusion.Bootstrap                          |
| -------------- | -------------------------------------------- |
| Types          | PluginModule, IPluginModuleService           |
| Sample Code    | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/Bootstrap)                                   |

This topic will cover the concept of *Module Services*.  The logic, implemented within modules, may need to be accessed by other modules within the same or different plug-ins.  For example, the *NetFusion.Messaging* plug-in defines the following module:  *MessageDispatchModule*.  This module contains logic for dispatching messages to their associated message handlers.  Other plug-ins modules can access this module to dispatch received messages to their respective handlers.  For example, the *SubscriptionModule*, contained within the NetFusion.RabbitMQ plug-in, references the *MessageDispatchModule* to send messages to handlers when received on a subscription.

## Exposing Module Services

Not all plug-in modules must expose their services if only containing initialization logic.  A module's logic is exposed by completing the following:

* Define an interface representing the service being exposed
* Derive the interface from: *IPluginModuleService*
* Have the module providing the service implement the interface
* Define a property on the referencing module of the derived *IPluginModuleService* interface type

This section will expose a service for one of the modules defined within the Core.Component project to be accessed by other plug-ins.  This example will be very simple to focus on the concept.  Start by defining a service interface to be implemented by the module:

```bash
nano ./Core.Component/Plugin/ICheckValidRange.cs
```

```C#
using System;
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin
{
    public interface ICheckValidRange : IPluginModuleService
    {
        Tuple<int, int>? IsValidRange(int value);
    }
}
```

Next, implement the interface within the *CoreModuleOne* module as follows:

```bash
nano ./Core.Component/Plugin/Modules/CoreModuleOne.cs
```

```C#
using System;
using System.Collections.Generic;
using System.Linq;
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class CoreModuleOne : PluginModule,
        ICheckValidRange
    {
        private readonly List<Tuple<int, int>> _validRanges = new ();

        public override void Initialize()
        {
            Console.WriteLine($"Initializing: {GetType().Name}");
            
            _validRanges.Add(Tuple.Create(5, 10));
            _validRanges.Add(Tuple.Create(22, 31));
            _validRanges.Add(Tuple.Create(42, 72));
            _validRanges.Add(Tuple.Create(100, 105));
        }

        public override void Configure()
        {
            Console.WriteLine($"Configuring: {GetType().Name}");
        }

        public Tuple<int, int>? IsValidRange(int value)
        {
            return _validRanges.FirstOrDefault(r => value >= r.Item1 && value <= r.Item2);
        }
    }
}
```

## Referencing Module Services

This section will reference the *ICheckValidRange* service from two other plug-in modules.  The service will be referenced by *CoreModuleTwo* contained within the same plug-in and also by *AppModuleOne* located within the *App.Component* project.  A module's service is referenced by simply defining a *Public* property of the service's interface type on the referencing plug-in module as shown below:

```bash
nano ./Core.Component/Plugin/Modules/CoreModuleTwo.cs
```

 ```C#
using Microsoft.Extensions.Logging;
using NetFusion.Base;
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class CoreModuleTwo : PluginModule
    {
        public ICheckValidRange? ValidRanges { get; private set; }

        public override void Initialize()
        {
            NfExtensions.Logger.Log<PluginModule>(
                LogLevel.Information, $"Initializing: {GetType().Name}");
        }

        public override void Configure()
        {
            if (ValidRanges == null)
            {
                throw new ArgumentNullException(nameof(ValidRanges));
            }

            NfExtensions.Logger.Log<PluginModule>(
               LogLevel.Information, $"Configuring: {GetType().Name}");

            var range = ValidRanges.IsValidRange(24);
            if (range != null)
            {
                NfExtensions.Logger.Log<CoreModuleTwo>(
                     LogLevel.Warning, $"24 is value range[{range.Item1}, {range.Item2}]");
            }
        }
    }
}
 ```

```bash
nano ./App.Component/Plugin/Modules/AppModuleOne.cs
```

```C#
using App.Component.Plugin.Configs;
using Core.Component.Plugin;
using Microsoft.Extensions.Logging;
using NetFusion.Base;
using NetFusion.Bootstrap.Plugins;

namespace App.Component.Plugin.Modules
{
    public class AppModuleOne : PluginModule
    {
        public ICheckValidRange? ValidRanges { get; private set; } 

        public override void Initialize()
        {
            NfExtensions.Logger.Log<PluginModule>(
                LogLevel.Information, $"Initializing: {GetType().Name}");

            var config = Context.Plugin.GetConfig<HelloWorldConfig>();

            if (!string.IsNullOrEmpty(config.Message))
            {
                NfExtensions.Logger.Log<AppModuleOne>(LogLevel.Warning,
                  $"The host application with the name of: {Context.AppHost.Name} says Hello {config.Message}");
            }
        }

        public override void Configure()
        {
            if (ValidRanges == null)
            {
                throw new ArgumentNullException(nameof(ValidRanges));
            }

            NfExtensions.Logger.Log<PluginModule>(
               LogLevel.Information, $"Configuring: {GetType().Name}");

            var range = ValidRanges.IsValidRange(102);
            if (range != null)
            {
                NfExtensions.Logger.Log<AppModuleOne>(
                    LogLevel.Warning, $"102 is value range[{range.Item1}, {range.Item2}]");
            }
        }
    }
}
```

Note how the two referencing plug-in modules access the service within their *Configure* methods.  This assures that the service provided by the declaring plug-in module has been initialized.  Any information provided by a module's service should be populated within its *Initialize* method and consumed from the dependent plug-in's *Configuration* methods.

Run the *WebAppHost* service and verify the log messages showing the two valid ranges:

```bash
cd ./WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/module-service-log.png)

---

![IMAGE](./img/lightbulb-icon.png) When plug-in modules are bootstrapped, *NetFusion* automatically sets all properties on a module referencing other module services.  This is not accomplished by dependency-injection since the DI Container does not exist at this point.  Before methods are called on a module, all public properties with public/private setters, declared as a type deriving from *IPluginModuleService*, are set to the corresponding module service.

---

While not common, a plug-in module can implement more than one derived *IPluginModuleService* interface.  This is usually not the case since plug-in modules should be small and focused on a single task.

## Injecting Module Services

*NetFusion* also registers all plug-in module services within the dependency-injection container as singleton services.  This allows other components to inject a module service after the container has been created.  These services can be injected into any component registered within the container.  Since ASP.NET Core adds all WebApi controllers to the DI Container, the above *ICheckValidRange* service can be injected into a controller as follows:

```bash
nano ./WebApiHost/Controllers/RangeController.cs
```

```C#
using Core.Component.Plugin;
using Microsoft.AspNetCore.Mvc;

namespace WebApiHost.Controllers
{
    [ApiController, Route("api/ranges")]
    public class RangeController : ControllerBase
    {
        private readonly ICheckValidRange _validRange;
        
        public RangeController(ICheckValidRange validRange)
        {
            _validRange = validRange;
        }
        
        [HttpPost("check/{value}")]
        public IActionResult Check([FromRoute]int value)
        {
            var range = _validRange.IsValidRange(value);
            if (range == null)
            {
                return BadRequest($"{value} is not within a valid range");
            }

            return Ok(new
            {
                value,
                minValue = range.Item1,
                maxValue = range.Item2
            });
        }
    }
}
```

Test the above controller by making a POST as follows:

![IMAGE](./img/composite-app/injected-module-service.png)

## Next Steps

At this point, we have defined multiple plug-in modules and provided examples of how they can reference services provided from one another.  Also, some of the base module methods, called at specific points during the bootstrap process, have been covered.  These concepts have been developed to provided a consist and maintainable approach to building well defined plug-ins that can be easily shared across microservices.  Before the remaining base module messages that can be overridden are discussed, the concept of *Plug-in Known-Types* will be covered.     