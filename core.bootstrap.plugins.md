# Bootstrapping - Plugins

The bootstrap process builds an application container composed from plug-in components.  
A plug-in is an assembly containing a **PluginBase** derived class definition.  There are three types of plugs defined by the *PluginTypes* enumeration.  

* _Host_: The assembly representing the application host.
* _Application_: One or more assemblies containing application specific business logic.
* _Core_: One or more assemblies containing reusable infrastructure components.

The manifest class contains information describing the plug-in.  The following is a core plugin class definition taken from the *NetFusion.MongoDB* plugin:

```C#
using NetFusion.Bootstrap.Container;
using NetFusion.Bootstrap.Plugins;
using NetFusion.MongoDB.Plugin.Modules;
using NetFusion.Settings.Plugin;

namespace NetFusion.MongoDB.Plugin
{
    public class MongoDbPlugin : PluginBase
    {
        public override string PluginId => "4BE391F9-F687-4E49-90A3-D38300E3A751";
        public override PluginTypes PluginType => PluginTypes.CorePlugin;
        public override string Name => "MongoDb Plug-in";

        public MongoDbPlugin()
        {
            AddModule<MongoModule>();
            AddModule<MappingModule>();
            
            SourceUrl = "https://github.com/grecosoft/NetFusion-Plugins/tree/master/src/Infrastructure/NetFusion.MongoDB";
            DocUrl = "https://github.com/grecosoft/NetFusion/wiki/infrastructure.mongodb.overview";
        }
    }
    
    public static class CompositeBuilderExtensions
    {
        /// <summary>
        /// Adds a plugin to the composite container providing services to query MongoDb.
        /// </summary>
        /// <param name="composite">Reference to the composite container builder.</param>
        /// <returns>Reference to the composite container builder.</returns>
        public static ICompositeContainerBuilder AddMongoDb(this ICompositeContainerBuilder composite)
        {
            return composite.AddSettings()
                .AddPlugin<MongoDbPlugin>();
        }
    }
}
```

Only assemblies for which their defined plugin class has been added to the *ICompositeContainer* when the application is bootstrapped, will be included in the bootstrap process. There can only be one host plug-in.  However, there can be multiple application and core plug-ins.

The type of a plug-in determines by the scope of components defined within the plug-in assembly.  Core plug-ins implement infrastructure components that can be used by other core and application plug-ins.  Core plug-ins will often be used by multiple applications whereas application plug-ins contain application specific components.  The difference between an application and core plug-in will be noted in the Plug-in Modules section.

## Notes

* Each plugin has a unique PluginId.  If there are multiple plugins with the same value, the bootstrap process will throw an exception when the container is built.
* Each plugin has a name and can provide a description.
* Each plugin can also include source and documentation URLs.
* There must be one and only one host plugin.
* The MongoDB plugin adds two modules to the plugin by calling the base *AddPlugin* method. 
* The MongoDB plugin defines the *CompositeBuilderExtensions* class providing an extension method used to add the plugin to the composite-container. 
* Since the MongoDB plugin depends on the *NetFusion.Settings* plugin, it first adds this dependent plugin by calling the *AddSettings* extension method.
* After any dependent plugins are added, the *MongoDbPlugin* class is added.
* Classes deriving from *PluginModule*, and added to a plugin class definition, are invoked when the composite-container is bootstrapped.
* Plugin modules add services and scan for types matching specific conventions for which the plugin is built. 

The following shows the *NetFusion.MongoDB* plugin being added to an application's composite-container after referencing the *NetFusion.MongoDB* Nuget package:

```C#
public void ConfigureServices(IServiceCollection services)
{           
    services.CompositeAppBuilder(_loggerFactory, _configuration)

        // TODO:  Add other plugins here:
        .AddMongoDb()
        
        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Build();

    services.AddMvc();
}
```

After the plugin is added, application specific plugins can inject any services provided by the *NetFusion.MongoDB* plugin.
Also, the *NetFusion.MongoDB* and dependent *NetFusion.Settings* plugin will now appear in the composite log as follows:

![IMAGE](./img/bootstrap/composite.log.plugins.png)

