# NetFusion - Composite Architecture 
![image](https://raw.githubusercontent.com/wiki/grecosoft/NetFusion/img/NetFusion_Plug.jpg)

 ![image](./img/DotNetCore.png)

[![Build status](https://ci.appveyor.com/api/projects/status/8k6l6lvmuulk2y94?svg=true)](https://ci.appveyor.com/project/grecosoft/netfusion)


[Source Documentation](https://grecosoft.github.io/docs/netfusion/source/api/NetFusion.Bootstrap.Container.html)


## Goals
* Provides a well defined plug-in bootstrap process.

* Core bootstrap process is not dependent on any open-source technologies.  This allows the core implementation to remain unchanged since new technologies and open-source libraries are introduced via plug-ins.

* Very loosely coupled.  Only those plug-ins that a given host application needs are referenced.
Provides a consistent methodology for unit-testing the application container and the interactions between its composite parts.

* Based mostly on convention and not configuration.

* Detailed logging of an application host’s composition - “A Picture is Worth a Thousand Words...”

* Not a heavyweight framework - “The whole is greater than the sum of its parts...”

* Once the bootstrap process is understood for one plug-in, the same process applies to all plug-ins.  This process is also well documented.  This allows new developers to become efficient in a short period of time.

* The core implementation is not dependent on the executing host assemblies.  This greatly simplifies unit-testing and allows for complete execution in a variety of application hosts - LinqPad, .NET Core, …

* The only requirement placed on a plug-in is the implementation of the protocol required to integrate with the bootstrap process.  

* While a plug-in design is ideal for implementing an “onion architecture” this is not a requirement. 

![image](https://raw.githubusercontent.com/wiki/grecosoft/NetFusion/img/NetFusion_ComponentArch.png)

## Plug-In Summary
NetFusion currently has plug-ins written for the following:

### Core Plug-in NuGet Packages
* ___NetFusion.Bootstrap:___ Implements a bootstrap process that builds an application from multiple plug-in assemblies.  The end result of the bootstrap process is a configured Autofac dependency-injection container.  This core assembly provides a well defined structure and process for constructing the dependency-injection container.  Also implemented is detailed logging that shows how the application was composed.

* ___NetFusion.Settings:___ Implements application settings that can be injected into components.  This plug-in doesn't dictate where the settings are loaded from but just the process.  This plug-in includes a strategy for loading plug-in settings from the file system.  The NetFusion.Settings.MongoDB plug-in provides a strategy for loading settings stored in MongoDB.  Multiple setting population strategies can be specified.

* ___NetFusion.Logging:___ This plug-in allows an application to post its composite log to a REST endpoint hosted by a web application.  The web application can then display how the application was composed.

* ___NetFusion.Domain:___ Provides domain-entity centric behaviors that can optional be used by domain-entities.  Currently, this plug-in provides a method for dynamically adding runtime properties of a domain-entity.

* ___NetFusion.Messaging:___ This plug-in provides a base implementation that allows for publishing and subscribing to messages within components contained within a given host's process.  The implementation does not depend on any specific type of messaging technology but provides extension points that can be used to route published messages.  For example, the NetFusion.RabbitMQ plug-in extends the base in-process messaging by monitoring for published events having an associated exchange.  

### Infrastructure Plug-in NuGet Packages
* ___NetFusion.MongoDB:___ Plug-in that allows a MongoDB client to be injected into a component for a given database.  Also provides for the automatic registration of mapping classes.

* ___NetFusion.RabbitMQ:___ Allows for the easy configuration of exchanges and consumers by extending the base messaging plug-in implementation.

* ___NetFusion.WebApi:___ Provides common bootstrap code required for web applications based on the Autofac dependency-injection container.

* ___NetFusion.EntityFramework:___ Plug-in that allows an EntityFramework client to be injected into a component for a given database.  Also provides for the automatic registration of mapping classes.

### Integration Plug-in NuGet Packages
* ___NetFusion.Logging.Serilog:___ Plug-in containing a log implementation based on Serilog that can be added to the container.  All core plug-ins log using a non-technology specific log interface that delegates to a specific implementation configured during the bootstrap process.

* ___NetFusion.Settings.MongoDB:___ This plug-in provides a strategy that can be used to load application settings stored in a MongoDB collection.

* ___NetFusion.Domain.Roslyn:___ Allows scripts defined at runtime to be executed against a domain-entity.  If the domain-entity is based on an attributed-entity provided by the NetFusion.Domain plug-in, new calculated values can be added at runtime by the executing scripts.

* ___NetFusion.Integration:___ This plug-in will be divided in the future but currently contains technology specific implementations for interfaces defined within other plug-ins.  For example, there are repositories that can be used to save RabbitMQ exchanges and domain-entity scripts to MongoDB.

## Reference Architecture

![image](https://raw.githubusercontent.com/wiki/grecosoft/NetFusion/img/NetFusion_ComponentRefArch.png)

