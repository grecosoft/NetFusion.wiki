# Bootstrap Overview

This section explains the steps a Microservice follows when NetFusion is used to bootstrap the executing host.  *NetFusion* allows a host process to be configured from a set of plug-ins whose services are added to *IServiceCollection*.  The *IServiceCollection* instance is available when Microsoft's *IHostBuilder* is created and initialized during host startup.

*NetFusion* does not alter the default *IHostBuilder* process - it augments by providing a well defined pattern for creating and configuring services.

## Key Benefits

* The role of a plug-in is to encapsulate the creation of services added to *IServiceCollection*.  This has advantages when building a Microservice based solution consisting of several reusable service components.  
* Initialization and configuration provided by plug-ins allow all microservices to be consistently configured without having to understand the internal details.  
* Since plug-ins encapsulate the setup and configuration of services, they can be easily shared between microservices.
* Each reusable plug-in is deployed as a *NuGet* package allowing each microservice to be individually updated and deployed.
* Core plug-ins, containing reusable infrastructure logic, can be shared between microservices greatly reducing the code that must be written. 
* Since all plug-ins follow the same bootstrap process and are structured similarly, code becomes easier to understand and maintain.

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

  