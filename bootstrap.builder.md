# Bootstrap Builder

The Plugin topic discussed how to add **PluginBase** derived classes to each of the projects representing the following:

* Host Plugin WebApi
* Application Plugin Class Library
* Core Plugin Class Library

When the host application starts, a reference to *ICompositeContainerBuilder* is obtained to which the plugins are added.  After all plugins are added, the *Compose* method is called which starts the bootstrap process.  *Modules*, discussed in the next section, contain the code that executes as each *Plugin* is bootstrapped.  

While this section will add the plugins, no code will be executed until modules are added within the next section.  When the *Compose* method is called, each plugin module is executed resulting in a singleton instance of *ICompositeApp* being added to Microsoft's *IServiceCollection* dependency-injection container.   Before the *Main* method of the host process completes, a reference to the built ICompositeApp instance is obtained and started.

---

![IMAGE](./img/lightbulb-icon.png) The *ICompositeApp* instance represents the built application composed from plugins. 

---

## Adding Plugins

*NetFusion* is nonintrusive since it adds service-components to Microsoft's dependency-injection container which can be injected into application-components at runtime.  *Plugin Modules*, discussed in the next section, are responsible for initializing and configuring these service-components before they are added to the dependency-inject container.

...

## Starting Composite Application

...

## Composite Application Log

...

## Notes

...

## Next Steps

