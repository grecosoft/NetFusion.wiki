# Bootstrap Overview

This section explains the steps a service follows when NetFusion is used to bootstrap a .NET 5 host process.  *NetFusion* allows a host process to be configured from a set of plugins that are added to *IServiceCollection*.  The *IServiceCollection* instance is available when Microsoft's *IHostBuilder* is created and initialized during host startup.

*NetFusion* does not alter the default *IHostBuilder* process - it only augments and provides a well defined pattern for creating and configuring services added to *IServiceCollection*.  

## Key Benefits

* The role of a *plugin* is to encapsulate the creation of services added *IServiceContainer*.  This has a tremendous advantages when building a Microservice based solution consisting of several services.  
* Initialization and configuration provided by plugins allow all microservices to be consistently configured without having to understand the internal details.
* Since plugins encapsulates setup and configuration for services, they can be easily shared between microservices.
* Each plugin is deployed as a *NuGet* package allowing each microservice to be individually updated and deployed.
* A Plugin provides metadata and consists of one or more *Plugin Modules*.
* When a Plugin bootstraps, each Plugin Module is invoked and responsible for configuring an aspect of the behaviors provided by the plugin.
* Within a *Plugin Module i*s where all the initialization and configuration of a plugin occurs.  
* Plugin modules can override methods invoked in a well defined order to implement its functionality.
* The *ICompositeContainerBuilder* is used to add plugins utilized by the executing microservice.
* After the plugins are added and the *Compose* method is called on *ICompositeContainerBuilder*, the bootstrap process is completed and a singleton instance of *ICompositeApp* is added to *IServiceCollection*.
* *ICompositeApp* represents the built application for a set of registered plugins.  The last step to the bootstrap process is to reference the built composite application and invoke its *Start* method.
* Likewise, when a host stops execution, the *Stop* method is called to cleanup any resources being used by each plugin.

## Components

The following sections provided simple examples of each component participating in the bootstrap process.  Each concept is explained with a simple example.  After all components and concepts are described, a more comprehensive example is provided utilizing each of the key concepts.  Before discussing the details of Plugin Modules, both the Plugin and ICompositeContainerBuilder components are discussed.

  