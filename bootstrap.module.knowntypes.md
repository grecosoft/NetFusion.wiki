# Bootstrap Plug-in Known Types

| NuGet Packages | NetFusion.Bootstrap                          |
| -------------- | -------------------------------------------- |
| Types          | PluginModule, IKnownPluginType               |
| Sample Code    | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/Bootstrap)                                   |

This topic discusses the concept of *Known Plug-in Types* used by modules to discover types defined by other plug-ins from which instances are created.  Since Core plug-ins provide services used by other Core and Application specific plug-ins, this feature is most often used when implementing Core plug-ins.  However, this feature can be used by all plug-in types.  

Since Core Plug-ins are most often used by application specific microservices, and tend to be generic, they must find types defined by other plug-ins (most often defined within Application plug-ins) providing application-specific information used by the Core plug-in.  For example, the *NetFusion.Azure.ServiceBus* plug-in knows how to create topics and queues but does not know the details of the running application-specific microservice.  The Service Bus plug-in when bootstrapped, looks for all concrete types implementing *INamespaceRegistry* for which instances are created.  These application specific registry classes specify for which queue or topic a given type of message is associated.  As in this case, the information is often metadata cached by the core plug-in used to implement its runtime functionality.

## Defining Plug-in Known Types

*Plug-in Known Types* are defined by deriving from the *IKnownPluginType* marker interface as is the case for the *INamespaceRegistry* type.  Most often, known-types are defined as interfaces for which implementations are provided by other plug-ins.  These known-type declarations are defined within the plug-in where they are consumed.  The plug-in defining an interface based know-type will often provide a base implementation from which other plug-ins can derive.  For example, the Service Bus plug-in provides a base abstract class named *NamespaceRegistry* that other plug-ins can derive.  These base class often contain methods called to provide application-specific information.

This topic will define an interface called *IAllowedIpAddresses* that will be used to specify a list of IP addresses that are valid.  An implementation of this interface can be provided by any plug-in choosing to provide a list a valid IP addresses. 

The logic for this example will be placed within the *Core.Component* project.  Since this project was defined as being a core plug-in, any services it provides can be accessed from any of the other plug-ins.  Start by created a new module:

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

Next, create an interface for a component, to be implemented by other plug-ins, used to provide a list of valid IP addresses:

```bash
nano ./Core.Component/AllowedAddresses.cs
```

```C#
namespace Core.Component
{
    public class AllowedAddresses
    {
        public string Source { get; set; } = "";
        public string[] IpAddresses { get; set; } = Array.Empty<string>();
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

The above defines the interface *IAllowedIpAddresses* deriving from *IKnownPluginType*.  This will allow any type implementing this interface to be discovered by the *ValidAddressModule* as shown next.

Add a property declared as an enumerable of *IAllowedIpAddresses* to the module:

```bash
nano ./Core.Component/Plugin/Modules/ValidAddressModule.cs	
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class ValidAddressModule : PluginModule
    {
        public IEnumerable<IAllowedIpAddresses> AllowedAddresses { get; private set; }

        public override void Initialize()
        {
            if (AllowedAddresses == null)
            {
                throw new ArgumentNullException(nameof(AllowedAddresses));
            }
            
            Console.WriteLine($"Number of Allowed Address Components: {AllowedAddresses.Count()}");
        }
    }
}
```

Since the *AllowedAddresses* property is an enumerable of a type derived from *IKnownPluginType*, the *NetFusion* bootstrap process will automatically find all derived *IAllowedIpAddresses* concrete classes and populate the property with created instances.  At this point, if you run the WebApiHost project, zero components implementing this interface will be found:

```bash
cd ./WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/zero-known-types.png)

## Know-Type Implementations

This section will declare three concrete classes deriving from *IAllowedIpAddresses*.  Once these classes are defined within other plug-in based projects, they will be atomically found by the  *ValidAddressModule*.  This example will add two such classes to the *App.Component* project and one to the *WebApiHost* project:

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

This is the first place where the type of plug-in influences the bootstrap process.  When NetFusion determines the concrete classes for a given known-type, the type of plug-in in which the module is located is taken into consideration.  The above *ValidAddressModule* class is defined within a Core plug-in.  Therefore, when the *AllowedAddresses* property is populated, *NetFusion* looks within all Plug-ins for types:  Host, Application, and Core for concrete implementations.  Below are the rules used to determine which plug-ins are searched:

| Plug-in Type Containing Module | Plug-in Types Searched  | Note                                                         |
| ------------------------------ | ----------------------- | ------------------------------------------------------------ |
| Core                           | Core, Application, Host | Core plug-ins provide infrastructure based components used by other plug-ins.  Therefore, types contained within all plug-ins are searched for *IKnownPluginType* implementations. |
| Application                    | Application, Host       | Since modules contained within *Application* plug-ins contain application-specific implementations, types searches are limited to other *Application* plug-ins and the Host. |
| Host                           | Host                    | Since *Host* plug-ins are a specific type of application plug-in, responsible for running the microservice, searches are limited to types only it defines. |

---

![IMAGE](./img/lightbulb-icon.png)*The type of plug-in (Application, Host, or Core) determines the plug-ins from which the know-type implementation are searched and instantiated.  If the plug-in is a Core, such as the NetFusion.Azure.ServiceBus plug-in, all plug-ins registered with the composite-container are searched.  However, if the plug-in is an application centric, only other registered application-centric plug-ins are searched.  This is by design since a core plug-in provides core services that can be used by all plug-in types.  However, an application-centric plug-in never provides services used outside of a given microservice.* 

---

## Extended Example

The following will declare a plug-in module service allowing other plug-ins and application-components to check if a given IP address is allowed.  Creating a Plug-in Module Service was discussed within the last topic.  First define a contract for the service:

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

Next, implement the interface within the *ValidAddressModule* already having a reference to all the found *IAllowedIpAddresses* instances:

``` bash
nano ./Core.Component/Plugin/Modules/ValidAddressModule.cs	
```

```C#
using Microsoft.Extensions.Logging;
using NetFusion.Base;
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin.Modules
{
    public class ValidAddressModule : PluginModule,
        IAddressValidation
    {
        public IEnumerable<IAllowedIpAddresses>? AllowedAddresses { get; private set; }

        private AllowedAddresses[] _addresses = Array.Empty<AllowedAddresses>();

        public override void Initialize()
        {
            if (AllowedAddresses == null)
            {
                throw new ArgumentNullException(nameof(AllowedAddresses));
            }

            NfExtensions.Logger.Log<ValidAddressModule>(
                LogLevel.Warning,
                $"Number of Allowed Address Components: {AllowedAddresses.Count()}");

            _addresses = AllowedAddresses.Select(a => a.ListAllowedAddresses()).ToArray();
        }

        public string? IsValidAddress(string ip)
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

This example will define a WebApi controller injecting the service and exposing the functionality as an API:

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

The last two topics discussed the automatic setting of Plug-in Module defined properties to plug-in services and known-type instances.  The remaining topics will discuss registering services within the DI Containers, Logging, and the last phase where all modules are executed.

