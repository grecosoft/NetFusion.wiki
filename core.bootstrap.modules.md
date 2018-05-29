# Bootstrapping - Modules

Modules contain code required to initialize a plug-in and are invoked during the bootstrap process.  A plug-in can have multiple modules organizing its logic.

Modules implement the *IPluginModule*  interface containing methods called during the bootstrap process.  Since modules usually only implement a subset of these methods, the *PluginModule* class provides a default implementation from which modules can derive.  These methods will be discussed below.  The following is an example of a module definition:

```C#
public class ServiceModule : PluginModule
{

}
```

## Module Composition

Composition allows a plug-in module to automatically instantiate concrete classes based on interface and abstract types defined within its plug-in.  These object instances can be used to implement the plug-in's runtime behaviors.

**Known Type:**  An interface or abstract class defined within a plug-in assembly deriving from the *IKnownPluginType* marker interface.  Other plug-ins define concrete types implementing another plugin's known types.  During the bootstrap process, a plugin module will automatically have any of its properties referencing known plugin types instantiated.  Plug-ins integrate with one another by providing concrete implementations based on the another plug-in's known type definitions.

The following is an example of a known type:

```C#
using NetFusion.Base.Plugins;
using System;

namespace NetFusion.Mapping
{
    /// <summary>
    /// Interface defining the contract for a type responsible for mapping an object
    /// from its source to target type.
    /// </summary>
    public interface IMappingStrategy : IKnownPluginType
    {
        /// <summary>
        /// The source type associated with the mapping.
        /// </summary>
        Type SourceType { get; }

        /// <summary>
        /// The target type to which the source type will be mapped.
        /// </summary>
        Type TargetType { get; }

        /// <summary>
        /// Maps a source type to its corresponding target type.
        /// </summary>
        /// <param name="mapper">Reference to the IObjectMapper service.</param>
        /// <param name="obj">The source object to be mapped.</param>
        /// <returns>The resulting target type instance.</returns>
        object Map(IObjectMapper mapper, object obj);
    }
}
```

If a module contains a public or private enumerated property of a derived *IKnownPluginType* type, the bootstrap process will automatically find all concrete instances of the specified known type and populate the property.  For example, this is how the *NetFusion.Mapping* module obtains all *IMappingStrategyFactory*  instances:

```C#
namespace NetFusion.Mapping.Modules
{
    /// <summary>
    /// Plug-in module responsible for finding the mapping strategies to be applied at
    /// runtime to map a source objects to their corresponding target types.
    /// </summary>
    public class MappingModule : PluginModule,
        IMappingModule
    {
        // Discovered Properties:
        public IEnumerable<IMappingStrategyFactory> StrategyFactories { get; private set; }
    }

    // ...
}
```

The object instances populated for a module can also be stored within the Service Collection when the *RegisterServices* method is called as singletons.

**Note:** The concrete know-types from which instances are created are determined based on the type of plug-in containing the module.  Core plug-ins will create instances from types contained in all plug-ins (core, application, host).  However, an application centric plug-in will only have instances created from concrete types belonging to other application centric plug-ins.  This is by design since an application plug-in never provides services to lower level core plug-ins.

[Example: Composition](#example-module-composition)

## Module Initialization and Configuration

Each plug-in module can access information associated with their plug-in by accessing the *Context* property.  The context property contains access to the following:

* _AppHost_: Reference to the plug-in representing the application host.
* _Plugin_:  Reference to the plug-in containing the module.
* _Logger_:  Reference to the logger that can be used to log module messages. 
* _AllPluginTypes_: The plug-in types that can be accessed by the module limited to a set based on its type of plug-in.
* _AllAppPluginTypes_:  The plug-in types limited to just those associated with application centric plug-ins.  If the module is within an application centric plug-in, then this list will be the same as *AllPluginTypes*.

After plugin modules have been composed, the following methods are invoked on each module:

### Initialize

This method is invoked first on all plug-in modules.  The module will often implement the following:

* Lookup needed configurations.
* Search for all types matching a specific criteria.
* Use the information contained within the composed module properties.

The following is an example module contained with the *NetFusion.Messaging* plug-in:

```C#
public override void Initialize()
{
    MessagingConfig = Context.Plugin.GetConfig<MessagingConfig>();

    MessageDispatchInfo[] allDispatchers = Context.AllPluginTypes
        .WhereEventConsumer()
        .SelectMessageHandlers()
        .SelectDispatchInfo()
        .ToArray();

        // ...
}
```

This allows the plug-in module to initialize anything that might be needed by other plug-ins.  Other plug-ins can be assured that all modules have been initialized before their *configure* and subsequent module methods are called.

### Configure

This method is invoked after all modules have been initialized.  Any code dependent on another plug-in module being initialized should be executed here.

[Example: Initialize and configuration](#example-module-initialization)

## Module Type Registration

The methods in this section are invoked to allow the module to register types or object instances within the Microsoft Service Collection.  The below methods are called in the order discussed.

### RegisterDefaultServices

This method should register any default service component implementations that can optionally be overridden by other plug-in modules.  This method can also register Null component implementations for optional services.  An instance of the *IServiceCollection* is passed to this method.

[Example: Register Default Services](#example-register-default-services)

### ScanPlugin

This method is called next and passed a *ITypeCatalog* instance that can be used to scan for types to be registered with the service collection.  The passed *ITypeCatalog* instance only contains types contained within the module's plug-in.  This allows types contained within the plug-in to be registered first and optionally overridden by types found in other plug-ins.

### RegisterServices

This method is called next to allow types to be manually registered with the passed *IServiceCollection* instance.

[Example: Register Services](#example-register-services)

### ScanAllOtherPlugins

This method can be overridden to scan all types contained within other plug-ins excluding types contained within the module's plug-in.  The method is passed a *ITypeCatalog* instance that can be queried for types to be registered with the Service Collection.

**Note:** The types contained within the *ITypeCatalog* are limited based on the type of plug-in.  For a core plug-in module, types from all other plug-ins (core, application, and host) can be queried.  However for application and host plug-in types, only types contained within other application centric plug-ins can be queried.  This is by design since an application centric plug-in, unlike a core plug-in, never provides common infrastructure services that all plug-ins can depend.

### ScanApplicationPlugins

This method is only invoked on core plug-in type modules and can be overridden when a module wants to limit its query to only types defined within application centric plug-ins.

[Example: Type Scanning](#example-type-scanning)

## Module Execution

This is the last phase of the bootstrap process.  At this point, all plug-ins have been configured and a *IServiceProvider* has been created from the populated Service Collection.  The following methods are called to allow each plug-in module to execute needed service code.  These methods are first called on all core plug-in modules and followed by application centric plug-in modules.  Modules contained within the host plug-in are called last. Each method is passed a reference to a *IServiceProvider* created within a new lifetime scope.

### StartModule

This method should configure and start any runtime services provided by the plug-in.

### RunModule

After all modules are started, each module has the run method called.  This method should contain any logic that is dependent on other plug-in modules being started.

### StopModule

This method should cleanly stop any runtime services provided by the plug-in. Plug-in modules are stopped in the opposite order from which they were started.

[Example: Module Start, Run, and Stop](#example-module-execution)

### Log

This method is passed a dictionary that can be populated with key/value pairs containing information that should be logged.

## Code Examples

The following provides plugin module related examples.  An example is provided for each module related concept.  These exercises assume that the example code from the *Bootstrap Overview* section is used as a starting point.

### Example: Composition <a id="example-module-composition"></a>

This example shows how to define a *IKnownPluginType* within the infrastructure plugin that will have multiple derived concrete type definitions contained within the application and host plugins.  When the application bootstraps, the module defined in the infrastructure plugin will automatically have any property defined as an *IEnumeration* of *IKnowPluginType* automatically populated with all concrete defined instances.

1. Create Plugin Module within Infrastructure Plugin:
* $ > ./src/Demo.Infra/CalculatorModule.cs
* $ nano ./src/Demo.Infra/CalculatorModule.cs

```C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra
{
    public class CalculatorModule : PluginModule
    {

    }
}
```

2. Create *IKnownPluginType* defined base type within Infrastructure Plugin:
* $ > ./src/Demo.Infra/IValueCalculator.cs
* $ nano ./src/Demo.Infra/IValueCalculator.cs

```C#
using NetFusion.Base.Plugins;

namespace Demo.Infra
{
    public interface IValueCalculator : IKnownPluginType
    {
        int Sequence { get; }
        int GetValue(int[] values);
    }
}
```

3. Define concrete type deriving from the base *IValueCalculator* interface within the Application Plugin:
* $ > ./src/Demo.App/MinCalculator.cs
* $ nano ./src/Demo.App/MinCalculator.cs

```C#
using System.Linq;
using Demo.Infra;

namespace Demo.App
{
    public class MinCalculator : IValueCalculator
    {
        public int Sequence => 1;

        public int GetValue(int[] values)
        {
            return values.Min();
        }
    }
}
```

4. Define concrete type deriving from the base *IValueCalculator* interface within the Host Plugin:
* $ > ./src/Demo.WebApi/MaxCalculator.cs
* $ nano ./src/Demo.WebApi/MaxCalculator.cs

```C#
using System.Linq;
using Demo.Infra;

namespace Demo.App
{
    public class MaxCalculator : IValueCalculator
    {
        public int Sequence => 0;

        public int GetValue(int[] values)
        {
            return values.Max();
        }
    }
}
```

5. For this example, the MVC controller used for testing will directly inject the module into the controller.  During the bootstrap process, any module implementing an interface(s) derived from *IPluginModuleService* will be automatically added to the Service Collection as the derived interface.

* $ > ./src/Demo.Infra/ICalculatorModule.cs
* nano ./src/Demo.Infra/ICalculatorModule.cs

```C#
using System.Collections.Generic;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra
{
    public interface ICalculatorModule : IPluginModuleService
    {
        IEnumerable<IValueCalculator> Calculators { get; }
        int CalculateValue(int[] values);
    }
}
```

6. Next, implement the *ICalculatorModule* interface which will iterate over the created *IValueCalculator* instances:
* $ nano ./src/Demo.Infra/CalculatorModule.cs

```C#
using System.Collections.Generic;
using System.Linq;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra
{
    public class CalculatorModule : PluginModule,
        ICalculatorModule
    {
        public IEnumerable<IValueCalculator> Calculators { get; set; }

        public int CalculateValue(int[] values)
        {
            int value = 0;
            foreach(var calculator in Calculators.OrderBy(c => c.Sequence).ToArray())
            {
                value += calculator.GetValue(values);
            }

            return value;
        }
    }
}
```

7. Create a Web API controller with a dependency on the *ICalculatorModule* contract containing a method to verify the bootstrap process:
* $ > ./src/Demo.WebApi/Controllers/ValuesController.cs
* $ nano ./src/Demo.WebApi/Controllers/ValuesController.cs

```C#
using Demo.Infra;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers
{
    [Route("api/values")]
    public class ValuesController: Controller
    {
        private ICalculatorModule _calculator;

        public ValuesController(ICalculatorModule calculator)
        {
            _calculator = calculator;
        }

        [HttpPost("calculate")]
        public int Calculate([FromBody]ValueModel data)
        {
            return _calculator.CalculateValue(data.Values);
        }

        public class ValueModel
        {
            public int[] Values { get; set; }
        }
    }
}
```

8. Execute Web WebApi controller:
* $ dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

```bash
curl http://localhost:5000/api/values/calculate \
--header "Content-Type: application/json" \
--request POST \
--data '{"values": [5, 7, 8, 10, 15]}' \
-w "\n"
```

The following should be returned:

![IMAGE](./img/bootstrap/modules.console.output1.png)

### Example: Initialize and configuration <a id="example-module-initialization"></a>

This example illustrates accessing a module's *Context* and the calling of the *Initialize* and *Configure* module methods.

1. Create plugin module:

* $ > ./src/Demo.App/InitModuleExample.cs
* $ nano ./src/Demo.App/InitModuleExample.cs

```C#
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App
{
    public class InitModuleExample: PluginModule
    {
        public override void Initialize()
        {
            Context.Logger.LogDebug("--Initialize Called--");   
            Context.Logger.LogDebug(Context.AppHost.Manifest.Name);
            Context.Logger.LogDebug(Context.Plugin.Manifest.Name); 
        }

        public override void Configure()
        {
            Context.Logger.LogDebug("--Configure Called--");
        }
    }
}
```

2. Execute Web Process:
* $ > dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

Since the above writes logs, during the bootstrap process, the following logs should be seen in the console output:

![IMAGE](./img/bootstrap/modules.console.output2.png)

### Example: Register Default Services <a id="example-register-default-services"></a>

This example illustrates registering a default service that will be later overridden by the module contained within the Application Plugin.  This example will build on the current code by creating a service component that delegates to the *ICalculatorModule*.

1. Create the following contract to represent the service:
* $ > ./src/Demo.Infra/ICalculateService.cs
* $ nano ./src/Demo.Infra/ICalculateService.cs

```C#
namespace Demo.Infra
{
    public interface ICalculateService
    {
        int CalculateValue(int[] values);
    }
}
```

2. Create a class to provide a default implementation of this service interface:
* $ > ./src/Demo.Infra/DefaultCalculateService.cs
* $ nano ./src/Demo.Infra/DefaultCalculateService.cs

```C#
using System.Linq;

namespace Demo.Infra
{
    public class DefaultCalculateService : ICalculateService
    {
        private readonly ICalculatorModule _calculatorModule;

        public DefaultCalculateService(ICalculatorModule calculatorModule)
        {
            _calculatorModule = calculatorModule;
        }

        public int CalculateValue(int[] values)
        {
            int value = 0;
            foreach(var calculator in _calculatorModule.Calculators.
                OrderBy(c => c.Sequence).ToArray())
            {
                value += calculator.GetValue(values);
            }

            return value;
        }
    }
}
```

3. Update the *CalculatorModule* to register the *DefaultCalculateService* as a default module service:
* $ nano ./src/Demo.Infra/CalculatorModule.cs

```C#
using System.Collections.Generic;
using System.Linq;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra
{
    public class CalculatorModule : PluginModule,
        ICalculatorModule
    {
        public IEnumerable<IValueCalculator> Calculators { get; set; }

        public override void RegisterDefaultServices(IServiceCollection services)
        {
            services.AddSingleton<ICalculateService, DefaultCalculateService>();
        }

        public int CalculateValue(int[] values)
        {
            int value = 0;
            foreach(var calculator in Calculators.OrderBy(c => c.Sequence).ToArray())
            {
                value += calculator.GetValue(values);
            }

            return value;
        }
    }
}
```

4. Updated the *ValuesController* to inject a reference to the *ICalculateService* component and a method to invoke the service:
* $ nano ./src/Demo.WebApi/Controllers/ValuesController.cs

```C#
using Demo.Infra;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers
{
    [Route("api/values")]
    public class ValuesController: Controller
    {
        private ICalculatorModule _calculator;
        private ICalculateService _calculateService;

        public ValuesController(
            ICalculatorModule calculator,
            ICalculateService calculateService)
        {
            _calculator = calculator;
            _calculateService = calculateService;
        }

        [HttpPost("calculate")]
        public int Calculate([FromBody]ValueModel data)
        {
            return _calculator.CalculateValue(data.Values);
        }

        [HttpPost("calculate/service")]
        public int CalculateUsingService([FromBody]ValueModel data)
        {
            return _calculateService.CalculateValue(data.Values);
        }

        public class ValueModel
        {
            public int[] Values { get; set; }
        }
    }
}
```

5. Next run the Web process and make a request to the added controller method:
* $ > dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

```bash
curl http://localhost:5000/api/values/calculate/service \
--header "Content-Type: application/json" \
--request POST \
--data '{"values": [5, 7, 8, 10, 15]}' \
-w "\n"
```

The output should be the same as the prior controller request since the logic contained within *DefaultCalculateService* is the same as the code contained within *CalculatorModule*.

![IMAGE](./img/bootstrap/modules.console.output3.png)

### Example: Register Services <a id="example-register-services"></a>

This example illustrates overriding the service registered within a Core Plugin with an implementation defined within the Application Plugin.  

1. Create another implementation of the *ICalculateService* and register it within a new module called *ServiceModule* defined within the *Demo.App* plugin.

* $ > ./src/Demo.App/CalculateService.cs
* nano ./src/Demo.App/CalculateService.cs

```C#
using System.Linq;
using Demo.Infra;

namespace Demo.App
{
    public class CalculateService : ICalculateService
    {
        private readonly ICalculatorModule _calculatorModule;

        public CalculateService(ICalculatorModule calculatorModule)
        {
            _calculatorModule = calculatorModule;
        }

        public int CalculateValue(int[] values)
        {
            int value = 0;
            foreach(var calculator in _calculatorModule.Calculators
                .OrderBy(c => c.Sequence).ToArray())
            {
                var currValue =  calculator.GetValue(values);
                if (currValue <= 7) continue;
                value += currValue;
            }

            return value;
        }
    }
}
```

2. Create a new plugin module named *ServiceModule* and register the above service:
* $ > ./src/Demo.App/ServiceModule.cs
* $ nano ./src/Demo.App/ServiceModule.cs

```C#
using Demo.Infra;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App
{
    public class ServiceModule : PluginModule
    {
        public override void RegisterServices(IServiceCollection services)
        {
            services.AddSingleton<ICalculateService, CalculateService>();
        }
    }
}
```

3. Execute the Web application and invoke the *api/values/calculate/service* route again and a different value should be returned.  This illustrates that the *ICalculateService* registered by the application centric plugin module is now being used instead of the default implementation registered by the core plugin.

* $ > dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

```bash
curl http://localhost:5000/api/values/calculate/service \
--header "Content-Type: application/json" \
--request POST \
--data '{"values": [5, 7, 8, 10, 15]}' \
-w "\n"
```

![IMAGE](./img/bootstrap/modules.console.output4.png)

### Example: Type Scanning <a id="example-type-scanning"></a>

This example shows scanning for types implementing a specific interface and registering them within the Service Collection.

1. Create the following interface for which concrete types can be derived and scanned:
* $ > ./src/Demo.Infra/INumberGenerator.cs
* $ nano ./src/Demo.Infra/INumberGenerator.cs

```C#
namespace Demo.Infra
{
    public interface INumberGenerator
    {
        int GenerateNumber();
    }
}
```

2. Next, create classes within the *Demo.App* and *Demo.WebApi* projects implementing this interface:
* $ > ./src/Demo.App/NumberGenerator.cs
* $ nano ./src/Demo.App/NumberGenerator.cs

```C#
using System;
using Demo.Infra;

namespace Demo.App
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

* $ > ./src/Demo.WebApi/NumberGenerator.cs
* $ nano ./src/Demo.WebApi/NumberGenerator.cs

```C#
using System;
using Demo.Infra;

namespace Demo.WebApi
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

3. Add the following plugin module to the *Demo.Infra* project as follows to scan for the *INumberGenerator* implementations:
* $ > ./src/Demo.Infra/NumberGeneratorModule.cs
* $ nano ./src/Demo.Infra/NumberGeneratorModule.cs

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Dependencies;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Common.Extensions.Reflection;

namespace Demo.Infra
{
    public class NumberGeneratorModule : PluginModule
    {
        public override void ScanAllOtherPlugins(ITypeCatalog catalog)
        {
            catalog.AsService<INumberGenerator>(
                t => t.IsConcreteTypeDerivedFrom<INumberGenerator>(),
                ServiceLifetime.Singleton);
        }
    }
}
```

4. Next, add the following MVC controller to inject the *INumberGenerator* instances and test their execution:
* $ > ./src/Demo.WebApi/Controllers/GeneratorController.cs
* $ > ./src/Demo.WebApi/Controllers/GeneratorController.cs

```C#
using System.Collections.Generic;
using System.Linq;
using Demo.Infra;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers
{
    [Route("api/generators")]
    public class GeneratorController : Controller
    {
        private IEnumerable<INumberGenerator> _generators;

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

5. Lastly, run the Web Api application and make a call to the added controller action:
* $ > dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

```bash
curl http://localhost:5000/api/generators/numbers \
--header "Accept: application/json" \
--request GET \
-w "\n"
```

![IMAGE](./img/bootstrap/modules.console.output5.png)

The output shows that both the *INumberGenerator* where registered with the Service Collection and injected into the controller.

### Example: Module Start, Run, and Stop <a id="example-module-execution"></a>

This example show the implementation of the module's *StartModule*, *RunModule* and *StopModule* methods.  Edit the existing *InitModuleExample* plugin module to add logs to the following methods:

* StartModule
* RunModule
* StopModule

1. Change the plugin-in module as follows:
* $ nano ./src/Demo.App/InitModuleExample.cs

```C#
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App
{
    public class InitModuleExample: PluginModule
    {
        public override void Initialize()
        {
            Context.Logger.LogDebug("--Initialize Called--");   
            Context.Logger.LogDebug(Context.AppHost.Manifest.Name);
            Context.Logger.LogDebug(Context.Plugin.Manifest.Name); 
        }

        public override void Configure()
        {
            Context.Logger.LogDebug("--Configure Called--");
        }

        public override void StartModule(System.IServiceProvider services)
        {
            Context.Logger.LogDebug("--StartModule Called--");
        }

        public override void RunModule(System.IServiceProvider services)
        {
            Context.Logger.LogDebug("--RunModule Called--");
        }

        public override void StopModule(System.IServiceProvider services)
        {
            Context.Logger.LogDebug("--StopModule Called--");
        }
    }
}
```

2. Run the Web Api application and observe the written logs:
* $ > dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

![IMAGE](./img/bootstrap/modules.console.output6.png)

3. At the console of the running Web application, enter Ctrl-C to cancel the process.  The following will be logged:

![IMAGE](./img/bootstrap/modules.console.output7.png)