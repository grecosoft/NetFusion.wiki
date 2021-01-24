# Bootstrap Known Plugin-Types

This topic discusses the concept of *Known Plugin-Types* used by plugin-modules to discover types defined by other plugins for which instances are created.  Since *Core Plugins* provide services used by other Core and Application specific Plugins, this feature if most often used when implementing *Core Plugins.*  However, this feature can be used by all Plugin categories.  

Since *Core Plugins* are most often used by application specific microservices, and tend to be generic, they must find types defined by other plugins (most often defined within *Application Plugins*) providing application-specific information used by the Core Plugin.  For example, the *NetFusion.Azure.ServiceBus* plugin knows how to create topics and queues but does not know the details of the running application-specific microservice.  The Service Bus plugin when bootstrapped, looks for all concrete types implementing *INamespaceRegistry* for which instances are created.  As in this case, this information is often metadata cached by the core plugin used to implement its runtime functionality.

## Defining Known Plugin-Types

*Know Plugin-Types* are defined by deriving from the *IKnownPluginType* marker interface as is the case for the *INamespaceRegistry* type.  Most often, known-types are defined as interfaces for which implementations are provided by other plugins.  These known-type declarations are defined within the Plugin where they are consumed.  The plugin defining an interface based know-type will often provide a base implementation from which other plugins can derive.  For example, the Service Bus plugin provides a base abstract class named *NamespaceRegistry* that other plugins can derive.  These base class often contain methods called to provide application-specific information.

This topic will define an interface called *IAllowedIpAddresses* that will be used to specify a list of IP address that are valid.  While this is a very simple example, more detailed uses are available in the last topic.  An implementation of this interface can be provided by any plugin choosing to provide a list a valid IP addresses. 

The logic for this example will be placed within the *Core.Component* project.  Since this project was defined as being a core plugin, any services it provides can be accessed from any of the other plugins.  Start by created a new module:

```bash
nano ./Core.Component/Plugin/Modules/ValidAddressModule.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class ValidAddressModule : PluginModule
    {
        
    }
}
```

Add the *ValidAddressModule* to the *CorePlugin* class so it will be bootstrapped:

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
        }
    }
}
```

Next, create an interface for a component, to be implemented by other plugins, used to provide a list of valid IP addresses:

```bash
nano ./Core.Component/AllowedAddresses.cs
```

```C#
namespace Core.Component
{
    public class AllowedAddresses
    {
        public string Source { get; set; }
        public string[] IpAddresses { get; set; }
    }
}
```

```bash
nano ./Core.Component/IAllowedIpAddresses.cs
```

```C#
using NetFusion.Base.Plugins;

namespace Core.Component
{
    public interface IAllowedIpAddresses : IKnownPluginType
    {
        AllowedAddresses ListAllowedAddresses();
    }
}
```

The above defines the interface *IAllowedIpAddresses* as being of type *IKnownPluginType*.  This will allow any types implementing this interface to be discovered by *ValidAddressModule*. 

Add a property declared as an enumerable of *IAllowedIpAddresses* to the module:

```bash
nano ./Core.Component/Plugin/Modules/ValidAddressModule.cs	
```

```C#
using System;
using System.Collections.Generic;
using System.Linq;
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class ValidAddressModule : PluginModule
    {
        public IEnumerable<IAllowedIpAddresses> AllowedAddresses { get; private set; }

        public override void Initialize()
        {
            Console.WriteLine($"Number of Allowed Address Components: {AllowedAddresses.Count()}");
        }
    }
}
```

Since the AllowedAddresses property is an enumerable of a type derived from *IKnownPluginType*, the *NetFusion* bootstrap process will automatically find all derived *IAllowedIpAddresses* concrete classes and populate the property with created instances.  At this point, if you run the WebApiHost project, zero components implementing this interface will be found:

```bash
cd ./WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/zero-known-types.png)

## Know-Type Implementations

This section will declare three concrete classes deriving from *IAllowedIpAddresses*.  Once these classes are defined within other plugin based projects, they will be atomically found by the *ValidAddressModule*.  This example will add two such classes to the *App.Component* project and one to the *WebApiHost* project:

```bash
nano ./App.Component/InternalIpAddresses.cs
```

```C#
using Core.Component;

namespace App.Component
{
    public class InternalIpAddresses : IAllowedIpAddresses
    {
        public AllowedAddresses ListAllowedAddresses() => new()
        {
            Source = $"App.Component[{nameof(InternalIpAddresses)}]",
            IpAddresses = new []
            {
                "100.64.0.0",
                "169.254.0.0"
            }
        };
    }
}
```

```bash
nano ./App.Component/ExternalIpAddresses.cs
```

```C#
using Core.Component;

namespace App.Component
{
    public class ExternalIpAddresses : IAllowedIpAddresses
    {
        public AllowedAddresses ListAllowedAddresses() => new()
        {
            Source = $"App.Component[{nameof(ExternalIpAddresses)}]",
            IpAddresses = new []
            {
                "192.88.105.0",
                "192.87.122.0"
            }
        };
    }
}
```

```bash
nano ./WebApiHost/PublicIpAddresses.cs
```

```bash
using Core.Component;

namespace WebApiHost
{
    public class ExternalIpAddresses : IAllowedIpAddresses
    {
        public AllowedAddresses ListAllowedAddresses() => new()
        {
            Source = $"App.Component[{nameof(ExternalIpAddresses)}]",
            IpAddresses = new []
            {
                "192.55.111.0",
                "192.56.321.0"
            }
        };
    }
}
```

After adding the above classes, run the WebApiHost again and 3 instances will now be found:

```bash
cd ./WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/three-known-types.png)

## Know-Type Discovery Rules

This is the first place where the type of plugin influences the bootstrap process.  When NetFusion determines the concrete classes for a given known-type, the type of plugin in which the module is located is taken into consideration.  The above *ValidAddressModule* class is defined within a Core Plugin.  Therefore, when the *AllowedAddress* property is populated, *NetFusion* looks within Plugins of all types:  Host, Application, and Core.  Below are the rules used to determine which plugins are searched:

| Plugin Type Containing Module | Plugin Types Searched   | Note                                                         |
| ----------------------------- | ----------------------- | ------------------------------------------------------------ |
| Core                          | Core, Application, Host | Core plugins provide infrastructure based components used by other plugins.  Therefore, types contained within all plugins area searched for *IKnownPluginType* implementations. |
| Application                   | Application, Host       | Since modules contained within *Application* plugins contain application-specific implementations, types searches are limited to other *Application* plugins and the Host. |
| Host                          | Host                    | Since *Host* plugins are responsible for running the microservice, modules defined within the Host plugin only search for types contained within itself. |

---

![IMAGE](./img/lightbulb-icon.png)*The type of plugin (Application, Host, or Core) determines the plugins from which the know-type implementation are searched and instantiated.  If the plugin is a Core plugin, such as the MongoDB plugin, all plugins registered with the composite-container are searched.  However, if the plugin is an application centric (Application/Host), only other registered application-centric plugins are searched.  This is by design since a core plugin provides core services that can be used by all plugin types.  However, an application-centric plugin never provides services used outside of a given application.* 

---

## Extended Example

The following will declare a plugin-module service allowing other plugins and application-components to check if a given IP address is allowed.  Creating a Plugin-Module Service was discussed within the last topic.  First define a contract for the service:

```bash
nano ./Core.Component/Plugin/IAddressValidation.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin
{
    public interface IAddressValidation : IPluginModuleService
    {
        string IsValidAddress(string ip);
    }
}
```

Next, implement the interface within the *ValidAddressModule* that already has a reference to all the found *IAllowedIpAddresses* instances:

```C#
using System;
using System.Collections.Generic;
using System.Linq;
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class ValidAddressModule : PluginModule,
        IAddressValidation
    {
        public IEnumerable<IAllowedIpAddresses> AllowedAddresses { get; private set; }

        private AllowedAddresses[] _addresses;

        public override void Initialize()
        {
            Console.WriteLine($"Number of Allowed Address Components: {AllowedAddresses.Count()}");

            _addresses = AllowedAddresses.Select(a => a.ListAllowedAddresses()).ToArray();
        }

        public string IsValidAddress(string ip)
        {
            var address = _addresses.FirstOrDefault(a => a.IpAddresses.Contains(ip));
            return address?.Source;
        }
    }
}
```

As discussed within the *Service* topic, any service contract deriving from *IPluginModuleService* can be referenced as follows:

* By declaring a public settable property on another module
* Injected into any component registered within the DI Container

This example will define a WebApi controller that will inject the service and expose the functionality as an API:

```bash
nano ./WebApiHost/Controllers/AddressController.cs
```

```C#
using Core.Component.Plugin;
using Microsoft.AspNetCore.Mvc;

namespace WebApiHost.Controllers
{
    [ApiController, Route("api/addresses")]
    public class AddressController : ControllerBase
    {
        private readonly IAddressValidation _addressValidation;
        
        public AddressController(IAddressValidation addressValidation)
        {
            _addressValidation = addressValidation;
        }

        [HttpGet("allowed/{ip}")]
        public IActionResult CheckAllowedAddress([FromRoute]string ip)
        {
            var validatedBySource = _addressValidation.IsValidAddress(ip);
            if (validatedBySource == null)
            {
                return BadRequest();
            }

            return Ok(validatedBySource);
        }
    }
}
```

Lastly, invoke the WebApi controller method for a valid and invalid  IP address:

```bash
cd ./WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/known-type-call1.png)

![IMAGE](./img/composite-app/known-type-call2.png)

## Next Steps

The last two topics discussed the automatic setting of Plugin Module defined properties to plugin-services and known-type instances.  The remaining topics will discuss registering services within the DI Containers, Logging, and the last phase where all modules are executed.

