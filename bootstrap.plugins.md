# Bootstrapping - Plugins

The bootstrap process builds an application container composed from plug-in components.  
A plug-in is an assembly containing a manifest class definition.  There are three types of manifests that can be used to define plug-ins.  A manifest is a class definition implementing one of the following derived *IPluginManifest* interfaces:

* _IAppHostPluginManifest_: The assembly representing the application host.
* _IAppComponentPluginManifest_: One or more assemblies containing application specific business logic.
* _ICorePluginManifest_: One or more assemblies containing reusable infrastructure components.

The manifest class contains information describing the plug-in.  An example core plug-in manifest definition follows:

```C#
using NetFusion.Bootstrap.Manifests;

namespace NetFusion.Messaging
{
    public class MessagingManifest : PluginManifestBase,
        ICorePluginManifest
    {
        public MessagingManifest()
        {
            SourceUrl = "https://github.com/grecosoft/NetFusion/tree/master/src/Core/NetFusion.Messaging";
            DocUrl = "https://github.com/grecosoft/NetFusion/wiki/core.messaging.overview";
        }

        public string PluginId => "4576D809-E216-4C03-BE43-737728047BAA";
        public string Name => "Messaging Plug-in";

        public string Description =>
            "Contains common implementation for handling Commands, Domain-Events " +
            "and Queries in-process that can be extended by other plug-ins to publish " +
            "Commands and Domain-Event messages out of process.";
    }
}
```

Only assemblies containing a manifest class definition will be included in the bootstrap process. There can only be one host plug-in.  However, there can be multiple application and core plug-ins.

The type of a plug-in, identified by its manifest, is determined by the scope of components defined within the plug-in assembly.  Core plug-ins implement infrastructure components that can be used by other core and application plug-ins.  Core plug-ins will often be used by multiple applications whereas application plug-ins contain application specific components.  The difference between an application and core plug-in will be noted in the Plug-in Modules section.

## Notes

* Each plugin has a unique PluginId.  If there are multiple plugins with the same value, the bootstrap process will throw an exception when the container is built.
* Each manifest has a name and can provide a description.
* Each manifest can also include source and documentation URLs.

The following shows an example of an exception received for an application without a defined Host plugin:

![IMAGE](./img/bootstrap/exception.missing.host.png)
