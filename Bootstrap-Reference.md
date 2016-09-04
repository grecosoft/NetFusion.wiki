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

There can only be one host manifest.  However, three can be multiple application and core manifest types.  The scope of components defined within a plug-in determines it type.  Core plug-ins will implement infrastructure components that can be used by other core and application plug-ins.  Core plug-ins will often be used by multiple applications whereas application plug-ins contain application specific components.  The difference between an application and core plug-in will be noted in the Plug-in Modules section.

## Plug-in Modules

## Plug-in Configuration