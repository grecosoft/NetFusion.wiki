# Bootstrap - Reference

## Plug-in Manifests
The bootstrap process builds an application container composed from plug-in components.  
A plug-in is an assembly containing a manifest class definition.  There are three types of manifests that can be used to define plug-ins:

 A manifest is a class definition implementing one of the following derived _IPluginManifest_ interfaces:

  * __IAppHostPluginManifest__: The assembly representing the application host.
  * __IAppComponentPluginManifest__: One or more assemblies containing application specific business logic.
  * __ICorePluginManifest__: One or more assemblies containing reusable infrastructure components. 

The manifest class contains information describing the plug-in.  An example core plug-in manifest definition follows:

```C#
﻿using NetFusion.Bootstrap.Manifests;

namespace NetFusion.MongoDB
{
    public class MongoDBManifest : PluginManifestBase,
        ICorePluginManifest
    {
        public MongoDBManifest()
        {
            SourceUrl = "https://github.com/grecosoft/NetFusion-Plugins/tree/master/src/Infrastructure/NetFusion.MongoDB";
            DocUrl = "https://github.com/grecosoft/NetFusion/wiki/infrastructure.mongodb.overview";
        }

        public string PluginId => "4BE391F9-F687-4E49-90A3-D38300E3A751"; 
        public string Name => "MongoDb Plug-in";

        public string Description =>
            "Plug-in that registers a client for connecting to a MongoDB instance." +
            "Also finds all MongoDb entity type mappings and configures then with the client.";
    }
}
```

Only assemblies containing a manifest class definition will be included in the bootstrap process. There can only be one host plug-in.  However, there can be multiple application and core plug-ins.  

The type of a plug-in, identified by its manifest, is determined by the scope of components defined within the plug-in assembly.  Core plug-ins implement infrastructure components that can be used by other core and application plug-ins.  Core plug-ins will often be used by multiple applications whereas application plug-ins contain application specific components.  The difference between an application and core plug-in will be noted in the Plug-in Modules section.

## Plug-in Modules
Modules contain code required to initialize a plug-in and are invoked during the bootstrap process.  A plug-in can have multiple modules organizing its initialization logic.

Modules implement the __IPluginModule__  interface containing methods called during the bootstrap process.  Since modules usually only implement a subset of these methods, the _PluginModule_ class provides a default implementation from which modules can derive.  These methods will be discussed below.  The following is an example of a module definition:

```C#
public class MongoModule : PluginModule
{
   
}
```

### Module Composition
Composition allows a plug-in module to automatically instantiate concrete classes based on interface and abstract types defined within its plug-in.  These object instances can be used to implement the plug-in's runtime behaviors. 

**Known Type:**  An interface or abstract class defined within a plug-in assembly deriving from the _IKnownPluginType_ marker interface.  Other plug-ins define concrete types implementing specific requirements for another plug-in's known types.  Plug-ins integrate with one another by providing concrete implementations based on the another plug-in's known type definitions. 

The following is an example of a known type:
```C#
public interface IEntityClassMap : IKnownPluginType
{
    /// <summary>
    /// The type of the entity to which the mapping corresponds.
    /// </summary>
    /// <returns>The  type of the associated entity.</returns>
    Type EntityType { get; }
```

If a module contains a public or private enumerated property of a derived __IKnownPluginType__ type, the bootstrap process will automatically find all concrete instances of the specified known type and populate the property.  For example, this is how the NetFusion.MongoDB module obtains all _IEntityClassMap_  instances:

```C#
/// <summary>
/// Called when the application is bootstrapped.  Finds all of the
/// entity mapping classes and registers them with MongoDB.
/// </summary>
public class MappingModule : PluginModule, IMongoMappingModule
{
    private static object _mapLock = new object();

    // IMongoMappingModule:
    public IEnumerable<IEntityClassMap> Mappings { get; private set; }
```

The object instances populated for a module can also be stored within the dependency-injection container when the ___RegisterComponents___ method is called.

___Note:___ _The concrete know-types from which instances are created are determined based on the type of plug-in containing the module.  Core plug-ins will create instances from types contain in all plug-ins (core, application, host).  However, an application centric plug-in will only have instances created from concrete types belonging to other application centric plug-ins.  This is by design since an application plug-in never provides services to lower level core plug-ins._

### Module Initialization and Configuration
Each plug-in module can access information associated with their plug-in by accessing the _Context_ property.  The context property contains access to the following:

* ___AppHost___: Reference to the plug-in representing the application host.
* ___Plugin___:  Reference to the plug-in containing the module.
* ___Logger___:  Reference to the logger that can be used to log module messages. 
* ___AllPluginTypes___: The plug-in types that can be accessed by the module limited to a set based on its type of plug-in.
* ___AllAppPluginTypes___:  The plug-in types limited to just those associated with application centric plug-ins.  If the module is within an application centric plug-in, then this list will be the same as AllPluginTypes.

After plug-ins have been composed, the following methods are invoked on each module:

* ___Initialize:___ This method is invoked first on all plug-in modules.  The module will often implement the following:
  * Lookup needed configurations.
  * Search for all types matching a specific criteria.
  * Use the information contained within the composed module properties.

  The following is an example module contained with the NetFusion.Messaging plug-in:
  
```C#
public override void Initialize()
{
    this.MessagingConfig = this.Context.Plugin.GetConfig<MessagingConfig>();

    MessageDispatchInfo[] allDispatchers = this.Context.AllPluginTypes
        .WhereEventConsumer()
        .SelectMessageHandlers()
        .SelectDispatchInfo()
        .ToArray();
}
```
This allows the plug-in module to initialize anything that might be needed by other plug-ins.  Other plug-ins can be assured that all modules have been initialized before their ___configure___ and subsequent module methods are called.

* ___Configure:___ This method is invoked after all modules have been initialized.  Any code dependent on another plug-in module being initialized should be executed here.

### Module Type Registration 
The methods in this section are invoked to allow the module to register types or object instances within the Autofac Dependency-Injection container.

* ___RegisterDefaultComponents:___ This method should register any default service component implementations that can optionally be overridden by other plug-in modules.  This method can also register Null component implementations for optional services.  An instance of the Autofac _ContainerBuilder_ is passed to this method.

* ___ScanPlugin:___ This method is called next and passed an Autofac _TypeRegistration_ instance that can be used to scan for types to be registered with Autofac.  The passed _TypeRegistration_ instance only contains types contained within the module's plug-in.  This allows types contained within the plug-in to be registered first and optionally overridden by types found in other plug-ins.

* ___RegisterComponents:___ This method is called next to allow types to be manually registered with the passed Autofac _ContainerBuilder_ instance.  

* ___ScanAllOtherPlugins:___ This method can be overridden to scan all types contained within other plug-ins excluding types contained within the module's plug-in.  The method is passed an Autofac _TypeRegistration_ instance that can be queried for types to be registered with the dependency-injection container.  <br /><br/>
__Note:__ _The types contained within the __TypeRegistration__ are limited based on the type of plug-in.  For a core plug-in module, types from all other plug-ins (core, application, and host) can be queried.  However for application and host plug-in types, only types contained within other application centric plug-ins can be queried.  This is by design since an application centric plug-in, unlike a core plug-in, never provides common infrastructure services that all plug-ins can depend._

* ___ScanApplicationPlugins:___ This method is only invoked on core plug-in type modules and can be overridden when a module wants to limit its query to only types defined within application centric plug-ins.

### Module Execution
This is the last phase of the bootstrap process.  At this point, all plug-ins have been configured and the Autofac dependency-injection container has been built.  The following methods are called to allow each plug-in module to execute.  These methods are first called on all core plug-in modules and followed by application centric plug-in modules.  Modules contained within the host plug-in are called last.

* ___StartModule:___ This method should configure and start any runtime services provided by the plug-in.
* ___RunModule:___ After all modules are started, each module has the run method called.  This method should contain any logic that is dependent on other plug-in modules being started.  
* ___Log___ This method is passed a dictionary that can be populated with key/value pairs containing information that should be logged.
* ___StopModule:___ This method should cleanly stop any runtime services provided by the plug-in. Plug-in modules are stopped in the opposite order from which they were started.

## Plug-in Configuration
When the host application bootstraps the application container, plug-in configurations can be specified.  These configurations can be used by the associated plug-in module during initialization.  A plug-in configuration is defined by deriving a class from the __IContainerConfig__ interface.  A plug-in module can reference their associated configurations using the Context property:

```C#
public override void Initialize()
{
      MessagingConfig = Context.Plugin.GetConfig<MessagingConfig>();
}
```

If the host application didn't provide a configuration, a default instance will be returned.
The host application can specify a configuration by using one of the defined ___WithConfig___ methods:

```C#
var typeResolver = new TypeResolver("WebApiHost","Demo.*");
          
AppContainer.Create(typeResolver)

    .WithConfig((MessagingConfig config) =>
    {
      config.AddMessagePublisher<RabbitMqMessagePublisher>();
    })

    .Build()
    .Start();
  
```

