# ![IMAGE](./img/netfusion-nuget.png) Module Service Registration

*NetFusion* allows Plugin Modules to register service components with Microsoft's *IServiceCollection*.  Services are added by overriding base methods provided by the *PluginModule* parent class.  Similar to the other base *PluginModule* method overrides, the registration methods are called in a specific order.  This topic will review the provided registration methods and when each one should be used.

---

![IMAGE](./img/lightbulb-icon.png) The registration of service components within modules allows the host's Program class to remain void of large amounts of registrations.  Also, the NetFusion plugin architecture allows for easy code reuse between microservices since all service registration details are encapsulated within a plugin modules.  Having all registrations contained within a plugin, does not require the developer of the consuming microservice to understand the details of how the services should be registered.  

---

## Registration Methods

This section will discuss each of the three available registration methods that can be overridden and when each should be used.  The below methods are called in the order listed on each module.  These methods are first called on all Core plugin modules, followed by all Application plugin modules, and ending with the Host plugin modules.   This order allows any services registered by core plugin modules to be overridden by application plugin modules.  Then finally these methods are called on the single Host plugin modules allowing it to override any services registered by core and application plugins.

| Method                  | When to Use                                                  |
| ----------------------- | ------------------------------------------------------------ |
| RegisterDefaultServices | This method is called first on the module.  The method is passed a reference to Microsoft's *IServiceCollection* to which services can be added.  Any default services that my be overridden by services found by the SanForServices method should be register here. |
| ScanForServices             | This method allows a plugin to register service components for types matching a specified criteria instead of manual registration.  A reference to *ITypeCatalog* is passed and used to select types to be added Microsoft's *IServiceCollection*.  The *ITypeCatalog* has methods accepting a predicate having a type passed to which the delegate returns true if the type matches the specified criteria.  All types matching the predicate are added the the DI Container using the specified scope.  Any services registered within this method, will override services registered within the *RegisterDefaultServices* method. |
| RegisterServices        | This is the last registration method called and passed a reference to *IServiceCollection*. Any services registered within this method override any registrations made in the above two methods, |

When the *ScanForServices* method is overridden to search for types to register as services, the type of plugin in which the module resides is taken into account.  

| Plug-in Type | Plug-in Types Searched                                       |
| ------------ | ------------------------------------------------------------ |
| Core         | The *ITypeCatalog* passed to the *ScanForServices* method is populated with types from all registered plugins.  This is by design since core plugins provide reusable infrastructure implementations used by all types of plugins. |
| Application  | Since application plugins implement application-specific business logic and not reusable services, the *ITypeCatalog* passed to the *ScanForServices* method is only populated with types from registered application plugins and the host plugin. |
| Host         | There is only one host plugin and is located within the process started to execute the microservice. The *ITypeCatalog* passed to the ScanForServices method is only populated with types contained within the host plugin. |

---

![IMAGE](./img/lightbulb-icon.png) **KEEP IT SIMPLE:**  While the above provides many options, seldom are they all used: 

- Most often, the *ScanForServices* method is overridden within *Application* plugins to find common types such as Repositories, Services, Adapters, ...  This allows all services of a specific type to be registered consistently without the developer having to register each one inadvertently using the wrong scope.  Also if the scope or configuration must change, it can be completed in a single line of code.  When programming microservice solutions, productivity and consistency should be the goal.
- The *RegisterServices* method is also mostly used by *Application* plugins to register specific services.
- Core plugins mostly use the *RegisterServices* methods.  However, if a *Core* plugin module overides *ScanForServices* to find concrete implementations provided by application and host plugins, the *RegisterDefaultServices* will often be used.

---

### Registering Services (Core Plugin)

This section will define a service contract and a default implementation, within the *Examples.Bootstrapping.CrossCut* project that will be overridden within the next section.  This project is a Core plugin so its registration methods will be called first.  Define the service contract and default implementation at the following location:  Examples.Bootstrapping.CrossCut/

```bash
nano ./Core.Component/IValidNumbers.cs
```

```C#
namespace Examples.Bootstrapping.CrossCut;

public interface IValidNumbers
{
    IEnumerable<int> GetValidNumbers();
}
```

```C#
namespace Examples.Bootstrapping.CrossCut;

public class DefaultValidNumberComponent : IValidNumbers
{
    public IEnumerable<int> GetValidNumbers() => new[] {100, 200, 300};
}
```

Override the *RegisterServices* method within the *CoreModuleTwo* plug-in module.

Examples.Bootstrapping.CrossCut/Plugin/Modules/

```C#
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Common.Base;
using NetFusion.Core.Bootstrap.Plugins;

namespace Examples.Bootstrapping.CrossCut.Plugin.Modules;

public class CoreModuleTwo : PluginModule
{
    // ...

  public override void RegisterServices(IServiceCollection services)
  {
      services.AddSingleton<IValidNumbers, DefaultValidNumberComponent>();
  }
}
```

For testing, add the following controller injecting the *IValidNumbers* service.

Examples.Bootstrapping.WebApi/Controllers/

```C#
using Examples.Bootstrapping.CrossCut;
using Microsoft.AspNetCore.Mvc;

namespace Examples.Bootstrapping.WebApi.Controllers;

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
```

Execute the microservice and make a request to the above controller method.

```bash
cd ./src/Examples.Bootstrapping.WebApi/
dotnet run
```

![IMAGE](./img/bootstrap/modules_registration_request1.png)

### Overriding Service

This section will define the *RegisterServices* method within an Application plugin Module to override the default *IValidNumbers* implementation shown above.  Define a service component within the *Examples.Bootstrapping.App* project implementing the *IValidNumbers* interface.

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

Within the *AppModuleOne* class, register this service component for IValidNumbers.

Examples.Bootstrapping.App/Plugin/Modules/AppModuleOne.cs

```C#
using System;
using Examples.Bootstrapping.App.Plugin.Configs;
using Examples.Bootstrapping.CrossCut;
using Examples.Bootstrapping.CrossCut.Plugin;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Common.Base;
using NetFusion.Core.Bootstrap.Plugins;

namespace Examples.Bootstrapping.App.Plugin.Modules;

public class AppModuleOne : PluginModule
{
		// ...
    
    public override void RegisterServices(IServiceCollection services)
    {
        services.AddSingleton<IValidNumbers, ValidNumberComponent>();
    }
}
```

Validate that the *IValidNumbers* service component registered within the application plug-in module is now invoked:

```bash
cd ./src/Examples.Bootstrapping.WebApi/
dotnet run
```

![IMAGE](./img/bootstrap/modules_registration_request2.png)

If you examine the log entry for the Application Compontent within SEQ, you will see that the IValidNumbers service was registered:

![IMAGE](./img/bootstrap/modules_registration_log1.png)

### Scanning Plugins for type Registrations

This example shows scanning for types implementing a specific interface and registering them within the Service Collection.  Create the following interface within the *Examples.Bootstrap.CrossCut* project for which concrete types can be derived:

```C#
namespace Examples.Bootstrapping.CrossCut;

public interface INumberGenerator
{
    int GenerateNumber();
}
```

Next, create classes within the *Examples.Bootstrapping.App* and *Examples.Bootstrapping.WebApi* projects implementing this interface:

```C#
using System;
using Examples.Bootstrapping.CrossCut;

namespace Examples.Bootstrapping.App;

public class NumberGenerator : INumberGenerator
{
    public int GenerateNumber()
    {
        Random r = new Random();
        return r.Next(0, 100);
    }
}
```

```C#
using Examples.Bootstrapping.CrossCut;

namespace Examples.Bootstrapping.WebApi;

public class NumberGenerator : INumberGenerator
{
    public int GenerateNumber()
    {
        Random r = new Random();
        return r.Next(200, 300);
    }
}
```

Within the *Examples.Bootstrapping.CrossCut* project define the following simple service that will inject all *INumberGenerator* instances and return a list of generated numbers:

``` C#
namespace Examples.Bootstrapping.CrossCut;

public class GeneratorService
{
    private readonly IEnumerable<INumberGenerator> _generators;

    public GeneratorService(IEnumerable<INumberGenerator> generators)
    {
        _generators = generators;
    }

    public int[] GetRandomNumbers() => _generators.Select(g => g.GenerateNumber()).ToArray();
}
```

Override the *ScanForServices* method within the following module contained within the example Core plugin module.  Also register the *GeneratorService* in the container by overriding the *RegisterServices* method:

Examples.Bootstrapping.CrossCut/Plugin/Modules/CoreModuleTwo

```C#
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Common.Base;
using NetFusion.Common.Extensions.Reflection;
using NetFusion.Core.Bootstrap.Catalog;
using NetFusion.Core.Bootstrap.Plugins;

namespace Examples.Bootstrapping.CrossCut.Plugin.Modules;

public class CoreModuleTwo : PluginModule
{
		// ...
  
    public override void RegisterServices(IServiceCollection services)
    {
        // ..
        services.AddSingleton<GeneratorService>();
    }
  
    public override void ScanForServices(ITypeCatalog catalog)
    {
        catalog.AsService<INumberGenerator>(
            t => t.IsConcreteTypeDerivedFrom<INumberGenerator>(),
            ServiceLifetime.Singleton);

    }
}
```

The following will inject the *GeneratorService* into a WebApi controller and return the list of random numbers:

```C#
using Examples.Bootstrapping.CrossCut;
using Microsoft.AspNetCore.Mvc;

namespace Examples.Bootstrapping.WebApi.Controllers;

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
```

Run the microservice and make a call to the controller action method:

```bash
cd ./src/Examples.Bootstrapping.WebApi/
dotnet run
```

![IMAGE](./img/bootstrap/modules_registration_request3.png)

The next topic will show how plugin modules can add details to their plugin's log.

