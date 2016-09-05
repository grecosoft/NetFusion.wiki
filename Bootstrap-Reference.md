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

If a module contains a public or private enumerated property of a derived _IKnownPluginType_, the bootstrap process will automatically find all concrete instances of the specified known type and populate the property.  For example, this is how the NetFusion.RabbitMq module obtains all _IMessageExchange_  and _IBrokerSerializerRegistery_ instances:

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
After plug-ins have been composed, the following methods are invoked on the module:

* __Initialize:__ This method is invoked first on all plug-in modules.  The module will often implement the following:
  * Lookup needed configurations.
  * Search for all types matching a specific criteria.
  * Analyze the information contained within the composed module properties.

  The following is an example contained with the NetFusion.Messaging module:
  
```C#
public override void Initialize()
{
      this.MessagingConfig = this.Context.Plugin.GetConfig<MessagingConfig>();

      IEnumerable<Type> allPluginTypes = this.Context.GetPluginTypesFrom();
      MessageDispatchInfo[] allDispatchers = allPluginTypes
          .WhereEventConsumer()
          .SelectMessageHandlers()
          .SelectDispatchInfo()
          .ToArray();
}
```

* __Configure:__ This method is invoked after the initialize method on all modules.  Any code that is dependent on any initialization code should be executed in this method.

### Module Type Registration 
The methods in this section are invoked to allow the module to register types or object instances within the Autofac Dependency-Injection container.

* __RegisterDefaultComponents:__ This method should register any default service component implementations that can optionally be overridden by other plug-in modules.  This method can also register Null component implementations for optional services.  An instance of the Autofac _ContainerBuilder_ is passed to the method.

* __ScanPlugin:__ This method is called next and passed an Autofac _TypeRegistration_ instance that can be used to scan for types to be registered with Autofac.  The passed _TypeRegistration_ instance only contains types contained within the module's plug-in.  This allows types contained within the plug-in to be registered first and optionally overridden by other plug-ins.

* __RegisterComponents:__ This method is called next to allow types to be manually registered with the passed Autofac _ContainerBuilder_ instance.  

* __ScanAllOtherPlugins:__ This method can be overridden to scan all types contained within all other plug-ins excluding types contained within the module's plug-in.  The method is passed and instance of the Autofac _TypeRegistration_ instance that can be queried for types to be registered with the dependency-injection container.  
___Note:___ The types contained within the _TypeRegistration_ are limited to types based on the type of plug-in.  For a core plug-in module, types from all other plug-ins (core, application, and host) can be queried.  Whereas for application and host plug-in types, only types contained within application centric plug-ins can be queried.  This is by design since an application centric plug-in, unlike a core plug-in, never provide services to lower level core plug-ins.

* __ScanApplicationPlugins:__ This method is only invoked on core plug-in type modules and can be overridden when a module wants to limit it query to only types defined within an application centric plug-ins.


### Module Execution

## Plug-in Configuration