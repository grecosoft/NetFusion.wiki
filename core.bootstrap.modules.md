# Bootstrapping - Modules

Modules contain code required to initialize a plugin and are invoked during the bootstrap process.  A plugin can have multiple modules organizing its logic.

| nuget    | NetFusion.Bootstrap                                   |
| -------- | ----------------------------------------------------- |
| types    | PluginModule, IKnownPluginType, IPluginModuleService, ITypeCatalog  |

## Module Definitions

Modules implement the *IPluginModule*  interface containing methods called during the bootstrap process.  Since modules usually only implement a subset of these methods, the *PluginModule* class provides a default implementation from which modules can derive.  These methods will be discussed below.  The following is an example of a module definition:

```C#
using NetFusion.Bootstrap.Plugins;

public class ServiceModule : PluginModule
{

}
```

*IPluginModule* defines the following methods that can be overridden by derived *PluginModule* classes:

* __Initialize__: The first method called on the module.  This method is called on all modules before the *Configure* method is called.
* __Configure__: Called after all plugin modules have been initialized.
* __RegisterDefaultServices__: Called first for all plugin modules to allow default service implementations to be registered.  These default services can be overridden by another plugin module (usually an application centric plugin).
* __ScanPlugins__:  Allows the plugin to scan for types to be registered with the service-collection.
* __RegisterServices__: Allows the plugin to register specific types as services within the service-collection.
* __StartModuleAsync__:  Called after all services have been registered and the container has been created.  
* __RunModuleAsync__:  Called after all modules have been started.  This method can contain logic that requires calling other module provided services that must have already been started.
* __StopModuleAsync__: Called when the container is stopped.  Allows the module to complete any processing before the container is stopped.
* __Log__: Called after the module is initialized and configured so module specific logs can be added to the container composite log.

Each plug-in module can access information associated with their plug-in by accessing the *Context* property.  The context property contains access to the following:

* _AppHost_: Reference to the plug-in representing the application host.
* _Plugin_:  Reference to the plug-in containing the module.
* _Logger_:  Reference to the logger that can be used to log module messages. 
* _AllPluginTypes_: The plugin types that can be accessed by the module limited to a set based on its type of plugin.
* _AllAppPluginTypes_:  The plugin types limited to just those associated with application centric plugins.  If the module is within an application centric plug-in, then this list will be the same as *AllPluginTypes*.

## Known-Type Composition

Composition allows a plugin module to automatically instantiate concrete classes based on interface and abstract types defined within its plugin.  These object instances can be used to implement the plugin's runtime behaviors.  Think of this as a very simple version of Microsoft MEF that does not attempt to solve world problems. ;)

---

![IMAGE](./img/lightbulb-icon.png)**Known Type:**  *An interface or abstract class defined within a plugin assembly deriving from the IKnownPluginType marker interface.  Other plugins define concrete types implementing another plugin's known types.  During the bootstrap process, a plugin module will automatically have any of its properties referencing known plugin types instantiated.  Plugins integrate with one another by providing concrete implementations based on the another plugin's abstract known type definitions.*

---

The following is an example of known type composition contained within the *NetFusion.MongoDB* plugin.  The *NetFusion.MongoDB* plugin defines the following known type definition:

```C#
using System;
using System.Collections.Generic;
using MongoDB.Bson.Serialization;
using NetFusion.Base.Plugins;

namespace NetFusion.MongoDB.Internal
{
    /// <summary>
    /// Identifies classes that are responsible for mapping types
    /// to their corresponding MongoDb collection.
    /// </summary>
    public interface IEntityClassMap : IKnownPluginType
    {
        /// <summary>
        /// The type to which the mapping corresponds.
        /// </summary>
        /// <returns>Mapped type.</returns>
        Type EntityType { get; }

        /// <summary>
        /// The name of the collection corresponding to the type.
        /// </summary>
        /// <returns>Name of the collection.</returns>
        string CollectionName { get; }

        /// <summary>
        /// The MongoDB class map containing the details of the type mappings.
        /// </summary>
        /// <returns>Instance of class containing details of how the type
        /// maps to the underlying database collection.</returns>
        BsonClassMap ClassMap { get; }

        /// <summary>
        /// Allows the mapping to add known mappings types.
        /// </summary>
        /// <param name="pluginTypes">List of all plug-in types.</param>
        void AddKnownPluginTypes(IEnumerable<Type> pluginTypes);
    }
}
```

Other plugins utilizing the MongoDB plugin, define *IEntityClassMap* implementations specifying the details of how a C# class type is mapped to a MongoDB collection.

The *MappingModule* defined by the *NetFusion.MongoDB* plugin finds all *IEntityClassMap* derived concrete types by declaring the following property on the module:

```C#
/// <summary>
/// Called when the application is bootstrapped.  Finds all of the
/// entity mapping classes and registers them with MongoDB.
/// </summary>
public class MappingModule : PluginModule, IMongoMappingModule
{
    private static readonly object MapLock = new object();

    // Discovered Properties:
    public IEnumerable<IEntityClassMap> Mappings { get; private set; }

    ...
}
```

When the composite-application is built, this property will be populated with instances of classes defined within all plugins implementing the *IEntityClassMap* interface.

---

![IMAGE](./img/lightbulb-icon.png) **IMPORTANT NOTE:**
*The type of plugin (Application, Host, or Core) determines the plugins from which the know-type implementation are searched and instantiated.  If the plugin is a Core plugin, such as the MongoDB plugin, all plugins registered with the composite-container are searched.  However, if the plugin is an application centric (Application/Host), only other registered application-centric plugins are searched.  This is by design since a core plugin provides core services that can be used by all plugin types.  However, an application-centric plugin never provides services used outside of a given application.* 

---

## Module-Service Composition

The other form of module-composition is known as Service-Composition.  This type of composition allows one plugin module to reference another plugin module.  For one plugin module to be referenced by another, the plugin module being referenced must define and implement an interface deriving from:  *IPluginModuleService*.

The core *NetFusion.Messaging* plugin, containing in-process messaging, can be extended by other plugins to send and receive messages out-of-process.  For example, the *NetFusion.Redis* plugins allows messages to be delivered and received over a channel.  The *NetFusion.Redis* plugin, when receiving messages, needs to determine which in-process message handler should be called.  To search the defined message handlers, the *NetFusion.Messaging* plugin defines the *IMessageDispatchModule* that can be referenced by other plugin modules.  The following shows the interface definition:

```C#
namespace NetFusion.Messaging.Plugin
{
    public interface IMessageDispatchModule : IPluginModuleService
    {
        MessageDispatchConfig DispatchConfig { get; }
        ILookup<Type, MessageDispatchInfo> AllMessageTypeDispatchers { get; }
        ILookup<Type, MessageDispatchInfo> InProcessDispatchers { get; }
        MessageDispatchInfo GetInProcessCommandDispatcher(Type commandType);

        Task<object> InvokeDispatcherInNewLifetimeScopeAsync(MessageDispatchInfo dispatcher, 
            IMessage message,
            CancellationToken cancellationToken = default(CancellationToken));

    }
}
```

The following shows a plugin-module defined within *NetFusion.Redis* referencing the above service:

```C#
public class SubscriberModule : PluginModule
{
    // Dependent Module Services:
    private IConnectionModule ConnModule { get; set; }
    private IMessageDispatchModule DispatchModule { get; set; }
}
```

Before any plugin-module methods are called, the above *IPluginModuleService* derived properties will be set.

---

![IMAGE](./img/lightbulb-icon.png)**NOTE**: *Any plugin-module interface deriving from IPluginModuleService will also be registered within the container as a singleton service and can be injected into another component as that derived interface type.  Also, a module can implement more than one derived IPluginModuleService interface.*

---

## Common Module Scenarios (with examples)

This section provides example of common scenarios implemented by plugin modules.  Once these concepts are understood, any plugin implementation and structure can be understood.  

### Initialization

The *Initialize* method is invoked first on all plug-in modules.  The module will often implement the following:

* Lookup needed configurations.
* Search for all types matching a specific criteria.
* Use the information contained within the composed module properties.
* Cache information queried using reflection.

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

This allows the plugin module to initialize anything that might be needed by other plugins.  Other plugins can be assured that all modules have been initialized before their *configure* and subsequent module methods are called.

### Known-Type Composition

This example shows how to define a *IKnownPluginType* within a core plugin that will have multiple derived concrete type definitions contained within the application and host plugins.  

---

![IMAGE](./img/lightbulb-icon.png)*When the application bootstraps, the module defined in the core plugin will automatically have any property defined as an IEnumeration of IKnowPluginType automatically populated with all concrete defined instances.*

---

This example will add a core plugin to the solution created by the **nf.micro-srv** dotnet project template.  Complete the following within the *Demo* directory to add a new core plugin project:

```bash
dotnet new classlib --output ./src/Components/Demo.Core
dotnet sln add ./src/Components/Demo.Core/Demo.Core.csproj
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj reference ./src/Components/Demo.Core/Demo.Core.csproj
dotnet add ./src/Components/Demo.Core/Demo.Core.csproj package NetFusion.Bootstrap
```

Add the following Plugin and Module to the the newly created core plugin project:

```bash
mkdir ./src/Components/Demo.Core/Plugin
mkdir ./src/Components/Demo.Core/Plugin/Modules
touch ./src/Components/Demo.Core/Plugin/CorePlugin.cs
nano ./src/Components/Demo.Core/Plugin/CorePlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.Core.Plugin
{
    public class CorePlugin : PluginBase
    {
        public override string PluginId => "FAE04EC0-301F-11D3-BF4B-00C04F79EFBC";
        public override PluginTypes PluginType => PluginTypes.CorePlugin;
        public override string Name => "Core Plugin Component";

        public CorePlugin()
        {
            Description = "Plugin component containing core implementations.";
        }
    }
}
```

Update the *Start.cs* class so the new *CorePlugin* is added to the composite container:

```C#
public void ConfigureServices(IServiceCollection services)
{
    services.CompositeAppBuilder(_loggerFactory, _configuration)

        .AddPlugin<CorePlugin>() // Add this line

        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Build();

    services.AddControllers();
}
```

The following shows an example of a derived *IKnownPluginType* defined within the core plugin for which other plugins can provided concrete implementations:

```bash
touch ./src/Components/Demo.Core/IValueCalculator.cs
nano  ./src/Components/Demo.Core/IValueCalculator.cs
```

```C#
using NetFusion.Base.Plugins;

namespace Demo.Core
{
    public interface IValueCalculator : IKnownPluginType
    {
        int Sequence { get; }
        int GetValue(int[] values);
    }
}
```

Next, provide two implementations where one is defined within an *Application* plugin and the other within the *Host* plugin:

```bash
dotnet add ./src/Components/Demo.App/Demo.App.csproj reference ./src/Components/Demo.Core/Demo.Core.csproj
touch ./src/Components/Demo.App/MinCalculator.cs
nano ./src/Components/Demo.App/MinCalculator.cs
```

```C#
using System.Linq;
using Demo.Core;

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

```bash
touch ./src/Demo.WebApi/MaxCalculator.cs
nano ./src/Demo.WebApi/MaxCalculator.cs
```

```C#
using System.Linq;
using Demo.Core;

namespace Demo.WebApi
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

For this example, the MVC controller used for testing will directly inject the module into the controller.  During the bootstrap process, any module implementing interface(s) derived from *IPluginModuleService* will be automatically added to the Service Collection as that derived interface.

```bash
touch ./src/Components/Demo.Core/Plugin/ICalculatorModule.cs
nano ./src/Components/Demo.Core/Plugin/ICalculatorModule.cs
```

```C#
using System.Collections.Generic;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Core.Plugin
{
    public interface ICalculatorModule : IPluginModuleService
    {
        IEnumerable<IValueCalculator> Calculators { get; }
        int CalculateValue(int[] values);
    }
}
```

Next, implement the *ICalculatorModule* interface which will iterate over the created *IValueCalculator* instances within the core plugin:

```bash
touch ./src/Components/Demo.Core/Plugin/Modules/CalculatorModule.cs
nano ./src/Components/Demo.Core/Plugin/Modules/CalculatorModule.cs
```

```C#
using System.Collections.Generic;
using System.Linq;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Core.Plugin.Modules
{
    public class CalculatorModule : PluginModule, ICalculatorModule
    {
        public IEnumerable<IValueCalculator> Calculators { get; private set; }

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

Within the plugin class of the *Demo.Core* project, add the *CalculatorModule* by adding the following line to the constructor of the plugin:

```bash
nano ./src/Components/Demo.Core/Plugin/CorePlugin.cs
```

```C#
using Demo.Core.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Core.Plugin
{
    public class CorePlugin : PluginBase
    {
        public override string PluginId => "FAE04EC0-301F-11D3-BF4B-00C04F79EFBC";
        public override PluginTypes PluginType => PluginTypes.CorePlugin;
        public override string Name => "Core Plugin Component";

        public CorePlugin()
        {
            AddModule<CalculatorModule>();

            Description = "Plugin component containing core implementations.";
        }
    }
}
```

Create a Web API controller with a dependency on the *ICalculatorModule* contract containing a method to verify the bootstrap process:

```bash
touch ./src/Demo.WebApi/Controllers/CalcController.cs
nano ./src/Demo.WebApi/Controllers/CalcController.cs
```

```C#
using Demo.Core;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers
{
    [Route("api/calc")]
    [ApiController]
    public class CalcController : ControllerBase
    {
        private ICalculatorModule _calculator;

        public CalcController(ICalculatorModule calculator)
        {
            _calculator = calculator;
        }

        [HttpPost("values")]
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

Next, run the service and execute the Web WebApi controller:

```bash
curl http://localhost:5000/api/calc/values \
--header "Content-Type: application/json" \
--request POST \
--data '{"values": [5, 7, 8, 10, 15]}' \
-w "\n"
```

The following will be returned:

![IMAGE](./img/bootstrap/modules.console.output1.png)

#### Summary

This example illustrated the following points about *Known-Type Composition*:

* A plugin type deriving from *IKnownPluginType* will automatically be populated on any module having a property declared as an enumerable of that type.  The *Calculators* property of the above *CalculatorModule* is an example.
* Any plugin module implementing an interface deriving from *IPluginModuleService* will automatically be added the service-collection and can be injected into dependent components.
* The type of plugin (Application, Host, or Core) determines the plugins from which the know-type implementation are searched.  If the plugin is a Core plugin, such as the *Demo.Core* plugin, all plugins registered with the composite-container are searched.  However, if the plugin is an application centric (Application/Host), only other registered application-centric plugins are searched.  This is by design since a core plugin provides core services that can be used by all plugin types.  However, an application-centric plugin never provides services used outside of a given application.

### Module Context

This example illustrates accessing a module's *Context* and the calling of the *Initialize* and *Configure* module methods.  Add the following plugin module to the *Demo.App* project:

```bash
touch ./src/Components/Demo.App/Plugin/Modules/LifeCycleModule.cs
nano ./src/Components/Demo.App/Plugin/Modules/LifeCycleModule.cs
```

```C#
using Demo.Core.Plugin;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin.Modules
{
    public class LifeCycleModule: PluginModule
    {
        public override void Initialize()
        {
            Context.BootstrapLogger.Add(LogLevel.Debug, "--Initialize Called--");
            Context.BootstrapLogger.Add(LogLevel.Debug, Context.AppHost.Name);
            Context.BootstrapLogger.Add(LogLevel.Debug, Context.Plugin.Name);
        }

        public override void Configure()
        {
            Context.BootstrapLogger.Add(LogLevel.Debug, "--Configure Called--");
        }
    }
}
```

Also, open the *AppPlugin* class and add the module by calling the *AddModule* method from the constructor:

```bash
nano ./src/Components/Demo.App/Plugin/AppPlugin.cs
```

```C#
using Demo.App.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin
{
    public class AppPlugin : PluginBase
    {
        public override string PluginId => "C7D17C4B-2604-4310-97B7-7208AD8027F3";
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
        public override string Name => "Application Services Component";

        public AppPlugin()
        {
            AddModule<ServiceModule>();
            AddModule<LifeCycleModule>();

            Description = "Plugin component containing the Microservice's application services.";
        }
    }
}
```

Run the WebApi host as follows:

```bash
cd ./src/Demo.WebApi
dotnet run
```

Since the above writes logs, during the bootstrap process, the following logs will be seen in the console output when the web service is started:

![IMAGE](./img/bootstrap/modules.console.output2.png)

### Default Services

This example will refactor the prior example by moving the calculation logic contained within the *CalculatorModule* into a service that will be used as the default service's implementation.  In the next section, this default implementation will be overridden.

Start by defining the following service contract within the Core plugin:

```bash
# The following assumes Demo is your current working directory.
touch ./src/Components/Demo.Core/ICalculateService.cs
nano ./src/Components/Demo.Core/ICalculateService.cs
```

```C#
namespace Demo.Core
{
    public interface ICalculateService
    {
        int CalculateValue(int[] values);
    }
}
```

Also, within the Core plugin, define the following default implementation of this service contact using the code from the Calculator module.  Note that the service can inject and instance of *ICalculatorModule* since all modules interfaces deriving from *IPluginModuleService* are automatically added to the Service Collection.

```bash
touch ./src/Components/Demo.Core/DefaultCalculateService.cs
nano ./src/Components/Demo.Core/DefaultCalculateService.cs
```

```C#
using System.Linq;
using Demo.Core.Plugin;

namespace Demo.Core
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

Next, delete the *CalculateValue* method from the *CalculatorModule* and also remove the method from the *ICalculatorModule* interface.

```bash
nano ./src/Components/Demo.Core/Plugin/Modules/CalculatorModule.cs
nano ./src/Components/Demo.Core/Plugin/ICalculatorModule.cs
```

Then register the *DefaultCalculatorService* as the default implementation to be used for *ICalculatorService* by overriding the *RegisterDefaultServices* module method.  The *CalculatorModule* should now look as follows:

```C#
using System.Collections.Generic;
using NetFusion.Bootstrap.Plugins;
using Microsoft.Extensions.DependencyInjection;

namespace Demo.Core.Plugin.Modules
{
    public class CalculatorModule : PluginModule, ICalculatorModule
    {
        public IEnumerable<IValueCalculator> Calculators { get; private set; }

        public override void RegisterDefaultServices(IServiceCollection services)
        {
            services.AddSingleton<ICalculateService, DefaultCalculateService>();
        }
    }
}
```

To test the default service implementation, refactor the controller so it calls the service and no longer the module to preform the calculation as follows:

```bash
nano ./src/Demo.WebApi/Controllers/CalcController.cs
```

```C#
using Demo.Core;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers
{
    [Route("api/calc")]
    [ApiController]
    public class CalcController : ControllerBase
    {
        private readonly ICalculateService _calculateService;

        public CalcController(
            ICalculateService calculateService)
        {
            _calculateService = calculateService;
        }

        [HttpPost("values")]
        public int Calculate([FromBody]ValueModel data)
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

Next run the Web process and make a request to the added controller method.

```bash
cd ./src/Demo.WebApi
dotnet run
```

```bash
curl http://localhost:5000/api/calc/values \
--header "Content-Type: application/json" \
--request POST \
--data '{"values": [5, 7, 8, 10, 15]}' \
-w "\n"
```

The output will be the same as the prior controller request since the logic contained within *DefaultCalculateService* is the same as the code contained within *CalculatorModule*.

![IMAGE](./img/bootstrap/modules.console.output3.png)

### Explicit Service Registration

This section will override the default service, defined within the prior section, by defining and registering an alternative implementation of *ICalculateService* within an application plugin. 

---

![IMAGE](./img/lightbulb-icon.png)*The RegisterDefaultServices method is called before the RegisterServices.  Therefore, if the RegisterServices method registers a service already registered within the RegisterDefaultServices method, it will be overridden.  More importantly, if a service is registered both by a core and application centric plugin, the service specified by the application plugin will override the service registered by the core plugin.  This allows core plugins to provide default service implementations that can be overridden by the host's application plugins.*

---

Create another implementation of the *ICalculateService* and register it within a new module called *ServiceModule* defined within the *Demo.App* plugin.

```bash
touch ./src/Components/Demo.App/CalculateService.cs
nano ./src/Components/Demo.App/CalculateService.cs
```

```C#
using System.Linq;
using Demo.Core;
using Demo.Core.Plugin;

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

If the Microservice was initially generated by using the NetFusion template, the *ICalculateService* need not be registered.  The service module provided by the template is as follows:

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Catalog;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin.Modules
{
    public class ServiceModule : PluginModule
    {
        public override void ScanPlugins(ITypeCatalog catalog)
        {
            catalog.AsImplementedInterface("Service", ServiceLifetime.Scoped);
        }
    }
}
```

This will register any types ending with "Services" as the service interface matching the name of the class (prefixed with an "I").  So in this case, *CalculatorService* is registered for the service contract:  *ICalculatorService*.

However, explicit registered can also be used if desired:

```bash
nano ./src/Components/Demo.App/Plugin/Modules/ServiceModule.cs
```

```C#
using Demo.Core;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin.Modules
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

Execute the Web application and invoke the *api/calc/values* route again and a different value will be returned.  This illustrates that the *ICalculateService* registered by the application-centric plugin module is now being used instead of the default implementation registered by the core plugin.

```bash
curl http://localhost:5000/api/calc/values \
--header "Content-Type: application/json" \
--request POST \
--data '{"values": [5, 7, 8, 10, 15]}' \
-w "\n"
```

![IMAGE](./img/bootstrap/modules.console.output4.png) 

### Module-Service Composition

During the bootstrap process, one plugin module can reference another.  For example, the above *ICalculatorModule* interface derives from *IPluginModuleService* and therefore can be referenced by another module by simply declaring a property of type *ICalculatorModule*.  For demonstration, the *LifeCycleModule* module will be updated as follows with a property referencing the module:

```bash
nano ./src/Components/Demo.App/Plugin/Modules/LifeCycleModule.cs
```

```C#
using Demo.Core.Plugin;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin.Modules
{
    public class LifeCycleModule: PluginModule
    {
        public ICalculatorModule CalcModule { get; private set; }

        public override void Initialize()
        {
            Context.BootstrapLogger.Add(LogLevel.Debug, "--Initialize Called--");
            Context.BootstrapLogger.Add(LogLevel.Debug, Context.AppHost.Name);
            Context.BootstrapLogger.Add(LogLevel.Debug, Context.Plugin.Name);

            if (CalcModule != null)
            {
                Context.BootstrapLogger.Add(LogLevel.Debug, "Module Reference Set!");
            }
        }

        public override void Configure()
        {
            Context.BootstrapLogger.Add(LogLevel.Debug, "--Configure Called--");
        }
    }
}
```

It should go without saying that a core module would never reference a module contained within an application-centric plugin.

After running the WebApi service, a log will be written showing that the module property was automatically set during the bootstrap process:

![IMAGE](./img/bootstrap/modules.console.output10.png)

### Scanned Type Registration

This example shows scanning for types implementing a specific interface and registering them within the Service Collection.

Create the following interface within the *Demo.Core* project for which concrete types can be derived and scanned:

```bash
# The following assumes that Demo is your current working directory.
touch ./src/Components/Demo.Core/INumberGenerator.cs
nano ./src/Components/Demo.Core/INumberGenerator.cs
```

```C#
namespace Demo.Core
{
    public interface INumberGenerator
    {
        int GenerateNumber();
    }
}
```

Next, create classes within the *Demo.App* and *Demo.WebApi* projects implementing this interface:

```bash
touch ./src/Components/Demo.App/NumberGenerator.cs
nano ./src/Components/Demo.App/NumberGenerator.cs
```

```C#
using System;
using Demo.Core;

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

```bash
touch ./src/Demo.WebApi/NumberGenerator.cs
nano ./src/Demo.WebApi/NumberGenerator.cs
```

```C#
using System;
using Demo.Core;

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

Add the following plugin module to the *Demo.Core* project as follows to scan for the *INumberGenerator* implementations:

```bash
touch ./src/Components/Demo.Core/Plugin/Modules/NumberGeneratorModule.cs
nano ./src/Components/Demo.Core/Plugin/Modules/NumberGeneratorModule.cs
```

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Catalog;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Common.Extensions.Reflection;

namespace Demo.Core.Plugin.Modules
{
    public class NumberGeneratorModule : PluginModule
    {
        public override void ScanPlugins(ITypeCatalog catalog)
        {
            catalog.AsService<INumberGenerator>(
                t => t.IsConcreteTypeDerivedFrom<INumberGenerator>(),
                ServiceLifetime.Singleton);

        }
    }
}
```

Also, make sure that is module is added to the *Core.Demo* plugin by calling the *AddModule* method:

```bash
nano ./src/Components/Demo.Core/Plugin/CorePlugin.cs
```

```C#
using Demo.Core.Plugin.Modules;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Core.Plugin
{
    public class CorePlugin : PluginBase
    {
        public override string PluginId => "FAE04EC0-301F-11D3-BF4B-00C04F79EFBC";
        public override PluginTypes PluginType => PluginTypes.CorePlugin;
        public override string Name => "Core Plugin Component";

        public CorePlugin()
        {
            AddModule<CalculatorModule>();
            AddModule<NumberGeneratorModule>();

            Description = "Plugin component containing core implementations.";
        }
    }
}
```

Next, add the following MVC controller to inject the *INumberGenerator* instances and test their execution:

```bash
touch ./src/Demo.WebApi/Controllers/GeneratorController.cs
nano ./src/Demo.WebApi/Controllers/GeneratorController.cs
```

```C#
using System.Collections.Generic;
using System.Linq;
using Demo.Core;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers
{
    [Route("api/generators")]
    [ApiController]
    public class GeneratorController : ControllerBase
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

Run the Web Api application and make a call to the added controller action.

```bash
cd ./src/Demo.WebApi
dotnet run
```

```bash
curl http://localhost:5000/api/generators/numbers \
--header "Accept: application/json" \
--request GET \
-w "\n"
```

![IMAGE](./img/bootstrap/modules.console.output5.png)

The output shows that both the *INumberGenerator* where registered with the Service Collection and injected into the controller.

## Writing to the Composite Log

Any plugin module can add plugin specific log information to the composite log by overriding the base *Log* method.  The following shows this method implemented within the *CalculatorModule* so the discovered calculator types are logged:

```bash
nano ./src/Components/Demo.Core/Plugin/Modules/CalculatorModule.cs
```

```C#
using System.Collections.Generic;
using System.Linq;
using NetFusion.Bootstrap.Plugins;
using Microsoft.Extensions.DependencyInjection;

namespace Demo.Core.Plugin.Modules
{
    public class CalculatorModule : PluginModule, ICalculatorModule
    {
        public IEnumerable<IValueCalculator> Calculators { get; private set; }

        public override void RegisterDefaultServices(IServiceCollection services)
        {
            services.AddSingleton<ICalculateService, DefaultCalculateService>();
        }

        public override void Log(IDictionary<string, object> moduleLog)
        {
            moduleLog["calculators"] = Calculators.Select(c => new { calcType = c.GetType().FullName});
        }
    }
}

```

The following shows the messages written to the composite log:

![IMAGE](./img/bootstrap/modules.logging.png)

## Module Start, Run, and Stopping

This example show the implementation of the module's Start, Run, and Stop methods.  Edit the existing *LifeCycleModule* plugin module to add logs to the following methods:

* OnStartModuleAsync
* OnRunModuleAsync
* OnStopModuleAsync

Change the the existing *LifeCycleModule* plugin module as follows:

```bash
nano ./src/Components/Demo.App/Plugin/Modules/LifeCycleModule.cs
```

```C#
using System;
using System.Threading.Tasks;
using Demo.Core.Plugin;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin.Modules
{
    public class LifeCycleModule: PluginModule
    {
        public ICalculatorModule CalcModule { get; private set; }

        public override void Initialize()
        {
            Context.BootstrapLogger.Add(LogLevel.Debug, "--Initialize Called--");
            Context.BootstrapLogger.Add(LogLevel.Debug, Context.AppHost.Name);
            Context.BootstrapLogger.Add(LogLevel.Debug, Context.Plugin.Name);

            if (CalcModule != null)
            {
                Context.BootstrapLogger.Add(LogLevel.Debug, "Module Reference Set!");
            }
        }

        public override void Configure()
        {
            Context.BootstrapLogger.Add(LogLevel.Debug, "--Configure Called--");
        }

        protected override Task OnStartModuleAsync(IServiceProvider services)
        {
            Context.Logger.LogDebug("--OnStartModuleAsync Called--");
            return base.OnStartModuleAsync(services);
        }

        protected override Task OnRunModuleAsync(IServiceProvider services)
        {
            Context.Logger.LogDebug("--OnRunModuleAsync Called--");
            return base.OnRunModuleAsync(services);
        }

        protected override Task OnStopModuleAsync(IServiceProvider services)
        {
            Context.Logger.LogDebug("--OnStopModuleAsync Called--");
            return base.OnStopModuleAsync(services);
        }
    }
}
```

Run the Web Api application and observe the written logs.  Also, enter Ctrl-C to cancel the process.  The following will be logged:

![IMAGE](./img/bootstrap/modules.console.output6.png)

## Summary

This section explained all of the common patterns available when developing plugins.  Most often, not all of the patterns are used by a plugin but only a subset.  Understanding these key patterns will make it easy to understand the structure of all plugins.