# Bootstrapping - Plugins

The bootstrap process builds an application container composed from plugin components.  
A plugin is an assembly containing a *PluginBase* derived class definition. 

| nuget    | NetFusion.Bootstrap|
| -------- | ----------------------------------------------------- |
| types    | PluginBase, PluginTypes                               |

---

![IMAGE](./img/lightbulb-icon.png) *There are three types of plugins defined by the PluginTypes enumeration.*

---

* __Host__: The assembly representing the application host.
* __Application__: One or more assemblies containing application specific business logic.
* __Core__: One or more assemblies containing reusable infrastructure components.

The plugin class contains information describing the plug-in.  The following is a core plugin class definition taken from the *NetFusion.MongoDB* plugin:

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
        public override string Name => "NetFusion: MongoDB Plugin";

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

Only assemblies for which their defined plugin class has been added to the *ICompositeContainerBuilder*, will be included in the bootstrap process. 

---

![IMAGE](./img/lightbulb-icon.png)*There can only be one host plug-in.  However, there can be multiple application and core plugins.*

---

The type of a plugin determines the scope of components defined within the plugin assembly.  Core plugins implement infrastructure components that can be used by other core and application plugins.  Core plugins will often be used by multiple applications whereas application plug-ins contain components specific to an application.  The difference between an application and core plugin will be noted in the *Plugin Modules* section.

## Notes

* Each plugin has a unique PluginId.  If there are multiple plugins with the same value, the bootstrap process will throw an exception when the container is built.

* Each plugin has a name and description.

* Each plugin can also include source and documentation URLs.

* There must be one and only one host plugin.

* The MongoDB plugin adds two modules to the plugin by calling the base *AddModule* method. 

* Modules contain logic called to initialize services provided by the plugin.

* The MongoDB plugin defines the *CompositeBuilderExtensions* class providing an extension method used to add the plugin to the composite-container (see below code example). 

* Since the MongoDB plugin depends on the *NetFusion.Settings* plugin, it first adds this dependent plugin by calling the *AddSettings* extension method.

* After any dependent plugins are added, the *MongoDbPlugin* class is added.

* Classes deriving from *PluginModule*, and added to a plugin class definition, are invoked when the composite-container is bootstrapped.

   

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

The above example shows the *MongoDB* plugin being added by use of the above defined extension method.  After adding any technology specific plugins, the application's specific plugins are added.

---

![IMAGE](./img/lightbulb-icon.png)**Note**: *the order in which the plugins are added is not important.  NetFusion provides a well defined bootstrap process consisting of plugins added to ICompositeContainerBuilder.  A plugin consists of one or more modules, deriving from PluginModule, containing the code invoked by the bootstrap process.*

---

After the plugin is added, application specific and core plugins can inject any services provided by the *NetFusion.MongoDB* plugin.  Also, the *NetFusion.MongoDB* and dependent *NetFusion.Settings* plugin will now appear in the composite log as follows.  The different logging provided by NetFusion is discussed within a future section.

![IMAGE](./img/bootstrap/composite.log.plugins.png)

