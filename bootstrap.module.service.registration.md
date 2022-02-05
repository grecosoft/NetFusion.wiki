# Bootstrap Module Service Registration

| NuGet Packages | NetFusion.Bootstrap                                       |
| -------------- | --------------------------------------------------------- |
| Types          | PluginModule, IServiceCollection(Microsoft), ITypeCatalog |
| Sample Code    | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/Bootstrap) |

*NetFusion* allows Plug-in Modules to register service components with Microsoft's *IServiceCollection*.  Services are added by overriding  base methods provided by the *PluginModule* parent class.  Similar to the other based *PluginModule* methods, the registration methods are called in a specific order.  This topic will review the provided registration methods and when each one should be used.

---

![IMAGE](./img/lightbulb-icon.png) The registration of service components within modules allows the host's Program class to remain void of large amounts of registrations.  Also, the NetFusion plug-in architecture allows for easy code reuse between microservices since all service registration details are encapsulated within a plug-in's modules.  Having all registrations contained within a plug-in, does not require the developer of the consuming microservice to understand the details of how the services should be registered.  

---

## Registration Methods

This section will discuss each of the available base registration methods that can be overridden and when each one should be used.  The methods are listed in the order executed.

| Method                  | When to Use                                                  |
| ----------------------- | ------------------------------------------------------------ |
| RegisterDefaultServices | This method is called first on all plug-in modules.  Service components that may be overridden by other plug-ins should be registered within this method.  The method is passed a reference to Microsoft's *IServiceCollection* to which services can be added.  Since this method is called first on all plug-ins, other plug-ins can override a default service implementation by registering another service within one of the remaining two methods. |
| ScanForServices             | This method allows a plug-in to register service components for types matching a specified criteria instead of manual registration.  A reference to *ITypeCatalog* is passed and used to select types to be added Microsoft's *IServiceCollection*.  The *ITypeCatalog* has methods accepting a predicate having a type passed to which the delegate returns true if the type matches the needed criteria.  All types matching the predicate are added the the DI Container using the specified scope.  Any services registered within this method, will override services registered within the *RegisterDefaultServices* method. |
| RegisterServices        | This is the last registration method called and passed a reference to *IServiceCollection*. Any services registered within this method override any registrations made in the above two methods, |

When the *ScanForServices* method is overridden to search for types to register as services, the type of plug-in in which the module resides is taken into account.  

| Plug-in Type | Plug-in Types Searched                                       |
| ------------ | ------------------------------------------------------------ |
| Core         | The *ITypeCatalog* passed to the *ScanForServices* method is populated with types from all registered plug-ins.  This is by design since core plug-ins provide reusable infrastructure implementations used by all types of plug-ins. |
| Application  | Since application plug-ins implement application-specific business logic and not reusable services to other plug-ins, the *ITypeCatalog* passed to the *ScanForServices* method is only populated with types from registered application plug-ins and the host plug-in. |
| Host         | There is only one host plug-in and is located within the process started to execute the microservice.  A Host plug-in is considered a specific type of application plug-in.  Therefore, the *ITypeCatalog* passed to the ScanForServices method is only populated with types contained within itself. |

### Registering Default Services

This section will define a service contract and a default implementation, within the *Core.Component* project, that will be overridden within the next section.

```bash
nano ./Core.Component/IValidNumbers.cs
```

```C#
using System.Collections.Generic;

namespace Core.Component
{
    public interface IValidNumbers
    {
        IEnumerable<int> GetValidNumbers();
    }
}
```

Next add a class providing the default implementation:

```bash
nano ./Core.Component/DefaultValidNumberComponent.cs
```

```C#
using System.Collections.Generic;

namespace Core.Component
{
    public class DefaultValidNumberComponent : IValidNumbers
    {
        public IEnumerable<int> GetValidNumbers() => new[] {100, 200, 300};
    }
}
```

Override *RegisterDefaultServices* within the *CoreModuleTwo* plug-in module as follows:

```bash
nano ./Core.Component/Plugin/Modules/CoreModuleTwo.cs
```

```C#
using System;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class CoreModuleTwo : PluginModule
    {
        public override void RegisterDefaultServices(IServiceCollection services)
        {
            services.AddSingleton<IValidNumbers, DefaultValidNumberComponent>();
        }
    }
}
```

For testing, add the following controller injecting the *IValidNumbers* service:

```bash
nano ./WebApiHost/Controllers/RegistrationsController.cs
```

```C#
using Core.Component;
using Microsoft.AspNetCore.Mvc;

namespace WebApiHost.Controllers
{
    [ApiController, Route("api/registrations")]
    public class RegistrationsController : ControllerBase
    {
        private readonly IValidNumbers _validNumbers;
        
        public RegistrationsController(IValidNumbers validNumbers)
        {
            _validNumbers = validNumbers;
        }

        [HttpGet("valid/numbers")]
        public IActionResult GetValidNumbers() => Ok(_validNumbers.GetValidNumbers());
    }
}
```

Before overriding the default implementation of *IValidNumbers*, execute the WebApiHost service and call the above method:

```bash
cd WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/default-service-registration.png)

### Registering Services

This section will define the *RegisterServices* method within an Application plug-in Module to override the default *IValidNumbers* implementation shown above.  Define a service component within the *App.Component* project implementing the *IValidNumbers* interface:

```bash
nano ./App.Component/ValidNumberComponent.cs
```

```C#
using System.Collections.Generic;
using Core.Component;

namespace App.Component
{
    public class ValidNumberComponent : IValidNumbers
    {
        public IEnumerable<int> GetValidNumbers() => new[] {888, 999, 1111};
    }
}
```

Within the AppModuleOne class, register this service component for IValidNumbers:

```bash
nano ./App.Component/Plugin/Modules/AppModuleOne.cs
```

```C#
using Core.Component;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace App.Component.Plugin.Modules
{
    public class AppModuleOne : PluginModule
    {
        public override void RegisterServices(IServiceCollection services)
        {
            services.AddSingleton<IValidNumbers, ValidNumberComponent>();
        }
    }
}
```

Validate that the *IValidNumbers* service component registered within the application plug-in module is now invoked:

```bash
cd WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/override-service-registration.png)

If you examine the log entry for the Application Compontent within SEQ, you will see that the IValidNumbers service was registered:

![IMAGE](./img/composite-app/service-registeration-log.png)

### Scanning Plug-ins for type Registrations

This example shows scanning for types implementing a specific interface and registering them within the Service Collection.  Create the following interface within the *Core.Component* project for which concrete types can be derived and registered:

```bash
nano ./Core.Component/INumberGenerator.cs
```

```C#
namespace Core.Component
{
    public interface INumberGenerator
    {
        int GenerateNumber();
    }
}
```

Next, create classes within the *App.Component* and *WebApiHost* projects implementing this interface:

```bash
nano ./App.Component/NumberGenerator.cs
```

```C#
using System;
using Core.Component;

namespace App.Component
{
    public class NumberGenerator : INumberGenerator
    {
        public int GenerateNumber()
        {
            Random r = new Random();
            return r.Next(0, 100);
        }
    }
}
```

```bash
nano ./WebApiHost/NumberGenerator.cs
```

```C#
using System;
using Core.Component;

namespace WebApiHost
{
    public class NumberGenerator : INumberGenerator
    {
        public int GenerateNumber()
        {
            Random r = new Random();
            return r.Next(200, 300);
        }
    }
}
```

Add the following plug-in module to the *Core.Component* project as follows to scan for the *INumberGenerator* implementations:

```bash
nano ./Core.Component/Plugin/Modules/NumberGeneratorModule.cs
```

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Catalog;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Common.Extensions.Reflection;

namespace Core.Component.Plugin.Modules
{
    public class NumberGeneratorModule : PluginModule
    {
        public override void ScanForServices(ITypeCatalog catalog)
        {
            catalog.AsService<INumberGenerator>(
                t => t.IsConcreteTypeDerivedFrom<INumberGenerator>(),
                ServiceLifetime.Singleton);

        }
    }
}
```

Also, make sure is module is added to the *Core.Component* plug-in by calling the *AddModule* method:

```bash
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
            AddModule<ValidAddressModule>();
            AddModule<NumberGeneratorModule>();
        }
    }
}
```

The following will create a Web controller that will inject instances of the registered *INumberGenerator* serivces and returns a list of all the generated numbers from all registred generators:

```bash
nano ./WebApiHost/Controllers/GeneratorController.cs
```

```C#
using System.Collections.Generic;
using System.Linq;
using Core.Component;
using Microsoft.AspNetCore.Mvc;

namespace WebApiHost.Controllers
{
    [Route("api/generators")]
    [ApiController]
    public class GeneratorController : ControllerBase
    {
        private readonly IEnumerable<INumberGenerator> _generators;

        public GeneratorController(
            IEnumerable<INumberGenerator> generators)
        {
            _generators = generators;
        }

        [HttpGet("numbers")]
        public int[] GenerateNumbers()
        {
            var numbers =_generators.Select(g => g.GenerateNumber())
                .ToArray();

            return numbers;
        }
    }
}
```

Run the *WebApiHost* application and make a call to the added controller action.

```bash
cd WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/scanned-services.png)

## Next Steps

How plug-in modules can add additional log entries to the plug-in logs written by the bootstrap process will be discussed next.

