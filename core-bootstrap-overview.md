# Bootstrap Overview

This section explains the steps a microservice follows when *NetFusion* is used to bootstrap the executing host.  *NetFusion* allows a host process to be configured from a set of plugins whose services are added to *IServiceCollection*.  The *IServiceCollection* instance is available when Microsoft's *WebApplicationBuilder* is created and initialized during host startup.

## Key Benefits

* The role of a plugin is to encapsulate the creation of services added to *IServiceCollection*.  This has advantages when building a microservice based solution consisting of several reusable service components.  
* Initialization and configuration provided by plugins allow all microservices to be consistently configured without having to understand the internal details.  
* Since plugins encapsulate the setup and configuration of services, they can be easily shared between microservices.
* Each reusable plu-in is deployed as a *NuGet* package allowing each microservice to be individually updated and deployed.
* Core plugins, containing reusable infrastructure logic, can be shared between microservices greatly reducing the code that must be written. 
* Since all plugins follow the same bootstrap process and are structured similarly, code becomes easier to understand and maintain.

## Components

The below diagram shows the components from which the bootstrap process is built.  Each of these components and their responsibilities will be discussed in the remaining topic sections.  View the [Design](./bootstrap.design) section for a description of each class contained with the diagram.

![IMAGE](./img/bootstrap/component.design.png)

## Concepts 

The following sections provided simple examples illustrating key concepts of the bootstrap process.  Besides providing a bootstrap process, NetFusion contains several plug-ins implementing design patterns and integration with technologies such as:

- CQRS
- RabbitMQ
- Azure Service Bus

More advanced examples for each concept are illustrated by showing corresponding code from these various plugin-ins. 

## Next Steps

The next section will create a solution containing Core, Application, and Host projects representing each type of plug-in.  This solution will then be extended as each key concept is discussed.

  