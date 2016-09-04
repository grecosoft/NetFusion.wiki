## Plug-in Manifests
The bootstrap process builds an application container composed from plug-in components.  
A plug-in is an assembly containing a manifest class definition.  There are three types of manifests that can be used to define plug-ins:

 A manifest is a class definition implementing one of the following derived _IPluginManifest_ interfaces:

  * _IAppHostPluginManifest_: The assembly representing the application host.
  * _IAppComponentPluginManifest_: One or more assemblies containing application specific business logic.
  * _ICorePluginManifest_: One ore more assemblies containing reusable infrastructure implementations. 

The concrete manifest class contains information describing the plug-in.  An example core plug-in manifest definitions is as follows:

```C#
using NetFusion.Bootstrap.Manifests;

namespace NetFusion.MongoDB
{
    public class MongoDBManifest : PluginManifestBase,
        ICorePluginManifest
    {
        public string PluginId => "55b93ea00a947288d20ff237"; 
        public string Name => "NetFusion MongoDb Plug-in";

        public string Description =>
            "Plug-in that registers a client for connecting to a MongoDB instance." +
            "Also finds all MongoDb entity type mappings and configures then with the client.";
    }
}
```

Only assemblies containing a manifest class definition will be included in the bootstrap process.

There can only be one host manifest.  However, there can be multiple application and core manifest types.  The scope of components defined within a plug-in determines the type.  Core plug-ins will implement infrastructure components that can be used by other core and application plug-ins.  Core plug-ins will often be used by multiple applications whereas application plug-ins contain application specific components.  The difference between an application and core plug-in will be noted in the Plug-in Modules section.

## Plug-in Modules
Modules contain the code required to initialize a plug-in and is invoked during the bootstrap process.  A plug-in can have multiple modules used for organizing a plug-ins initialization logic.

Modules implement the _IPluginModule_  interface defining methods that are called during the bootstrap process.  Since modules usually only implement a subset of these methods, the _PluginModule_ class provides a default implementation from which modules can derive and override only the needed methods.  These methods will be discussed below.  The following is an example of a module definition:

```C#
internal class MessageBrokerModule : PluginModule
{
   
}
```

### Module Composition
Composition allows a module to automatically instantiate concrete classes based on types defined within the module's plug-in.  These object instances can be used, and optionally cached, to implement the plug-ins runtime behaviors.  For example, the NetFusion.RabbitMQ plug-in instantiates instances of all _IMessageExchange_ type definitions found in all plug-ins.

**Known Type:**  An interface or abstract class defined within a plug-in assembly implementing the _IKnownPluginType_ marker interface.  This interface is used to identify abstract plug-in types that other plug-ins provide concrete instances.  This is how a plug-in with the concrete types extend and integrate with the plug-in defining the known types. 

If a module contains a public or private enumerated property of a derived _IKnownPluginType_, the bootstrap process will automatically find all concrete instances of the specified known type and populate the property.  For example, this is how the NetFusion.RabbitMq module obtains all _IMessageExchange_ instances:

```C#
internal class MessageBrokerModule : PluginModule
{
    // Discovered Properties:
    private IEnumerable<IMessageExchange> Exchanges { get; set; }
    private IEnumerable<IBrokerSerializerRegistry> Registries { get; set; }
}
```

The object instances populated for a module can also be stored within the dependency-injection container when one of the _IPluginModule_ interface methods discussed in Type Registration section is called.

### Module Initialization and Configuration

### Module Type Registration 

### Module Execution

## Plug-in Configuration