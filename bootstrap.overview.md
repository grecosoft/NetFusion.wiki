# Bootstrap Overview

This section explains the steps a Microservice follows when NetFusion is used to bootstrap a .NET 5 host process.  *NetFusion* allows a host process to be configured from a set of plugins whose services are added to *IServiceCollection*.  The *IServiceCollection* instance is available when Microsoft's *IHostBuilder* is created and initialized during host startup.

*NetFusion* does not alter the default *IHostBuilder* process - it only augments and provides a well defined pattern for creating and configuring services added to *IServiceCollection*.  

## Key Benefits

* The role of a *plugin* is to encapsulate the creation of services added to *IServiceCollection*.  This has advantages when building a Microservice based solution consisting of several reusable service components.  
* Initialization and configuration provided by plugins allow all microservices to be consistently configured without having to understand the internal details.
* Since plugins encapsulate the setup and configuration for services, they can be easily shared between microservices.
* Each reusable plugin is deployed as a *NuGet* package allowing each microservice to be individually updated and deployed.
* Core plugins, containing reusable infrastructure logic, can be shared between Microservices greatly reducing the code that must be written. 
* Since all plugins follow the same bootstrap process and structured similarly, code becomes easier to understand and maintain.

## Concepts 

The following sections provided simple examples illustrating key concepts of the bootstrap process. More advanced examples of each concept are presented by explaining uses within infrastructure plugins provided by NetFusion. Explaining each concept, using plugins provided by NetFusion, provides actual examples that can be studied in details.

  