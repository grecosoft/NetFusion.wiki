# Microservice Solution Structure

This topic discusses creating a NetFusion based Microservice solution from scratch.  Every step is completed automatically and consistently by the NetFusion solution template discussed by the following topics:

* [Microservice Template Overview](microservice.solution.template)
* [Microservice Template Details](tools.dotnet.templates.microservice)

However, the purpose of this topic is to provide additional details of the template created solution by providing steps on how to manually create the solution.  While any .NET IDE can be used, these instructions will be completed at the command line.  This allows the instructions not to be dependent on a specific development IDE.  However, each of the steps can be easily followed using your IDE of choice.

## Create Solution Structure

The name of created solution will be *Demo* and corresponds to the name of the solution used by all of the tutorial topics.  Start by creating a directory structure and empty solution as follows:

```bash
mkdir Demo
cd Demo
dotnet new sln --name Demo
mkdir src
mkdir src/Components
```

These are the same steps completed by and IDE when creating an empty solution.

### DDD Based Component Projects

The *src/Components* directory has projects containing code files common when following a Domain-Driven-Design (DDD) practices.  Following are the commands to create the three needed projects:

```bash
dotnet new classlib -o ./src/Components/Demo.Domain --no-restore -f netstandard2.1 --langVersion latest
dotnet new classlib -o ./src/Components/Demo.App --no-restore -f netstandard2.1 --langVersion latest
dotnet new classlib -o ./src/Components/Demo.Infra --no-restore -f netstandard2.1 --langVersion latest
```

The three projects are as follows:

* Demo.Domain:  
* Demo.App:
* Demo.Infra:

Next, the following commands will add the three projects to the solution:

```bash
dotnet sln add ./src/Components/Demo.Domain
dotnet sln add ./src/Components/Demo.App
dotnet sln add ./src/Components/Demo.Infra
```

Within your typical IDE, the solution that is open will have any newly created projects added.

### WebApi and Unit-Test Projects

The following will create and add WebApi and Unit-Test projects to the solution.  When unit-testing, the tests will often validate the following:

* Domain-Entity business logic and validation.
* Proper handling of sent commands.
* Proper handling of dispatched queries.
* Proper publishing and handling of published domain-events.
* Mocking of technology dependent types such as repositories and adapters with known responses.

```bash
dotnet new xunit -o ./src/Demo.Tests --no-restore -f netcoreapp3.1 
dotnet new webapi -o ./src/Demo.WebApi --no-restore -f netcoreapp3.1 
```

## Defining Project References and Packages

The following will discuss adding project references between the projects.  This is an important topic since having incorrect references can result in the creation of dependencies that are hard to unit-test. Haphazardly created project references can also result in improper use of dependency injection.  

### Domain Project

The domain project should have the least amount of project reference dependencies.  Domain-Entities and business logic should never be directly dependent on implementation specific components such as repositories.   This project should only have references to simple projects and assemblies containing class aiding in the creation of domain related classes.  For example, since the domain project defines commands, queries, and domain-event, it will reference the *NetFusion.Messaging.Types* NuGet Package.  Since the domain is core to a Microservice, all other project will reference the domain project. 

 The concept of making the domain loosely coupled while having all other projects/components dependent on the domain, is the core concept of the [onion architecture](https://www.codeguru.com/csharp/csharp/cs_misc/designtechniques/understanding-onion-architecture.html).

In addition, the domain project will also include any needed *NetFusion* base assemblies required to allow the project to integrate with the *NetFusion* bootstrap process.  Add the following NuGet packages to this project.

```bash
dotnet add ./src/Components/Demo.Domain package NetFusion.Bootstrap
dotnet add ./src/Components/Demo.Domain package NetFusion.Settings
dotnet add ./src/Components/Demo.Domain package NetFusion.Messaging.Types
```

### Application Project

The application project contains business services and work flow logic expanding multiple domain-entities.  This project also contains all Command, Query, and Domain-Event handlers.  The business services may or may not use dependency injection.  For business services not using DI, then the handlers will load the needed domain-entities and pass them to the injected business service.  The approach reduces dependencies and allows the business services to be easily unit-tested.  This project only has project references to the Domain Project as follows:

```bash
dotnet add ./src/Components/Demo.App reference ./src/Components/Demo.Domain
```

While the Application project may have references to some implementation specific assemblies, this is best avoided and placed in the *Infrastructure Project*.  As with all other *NetFusion* based projects, it must include the base NuGet package required to integrate with the bootstrap process.  Since this project will often subscribe to commands and queries and publish domain events and/or other commands,  it references the NetFusion.Messaging *NuGet* package.  The following adds these packages:

```bash
dotnet add ./src/Components/Demo.App package NetFusion.Bootstrap
dotnet add ./src/Components/Demo.App package NetFusion.Settings
dotnet add ./src/Components/Demo.App package NetFusion.Messaging
```

### Infrastructure Project

The infrastructure projects contains class definitions that are often technology dependent.  The following are some common examples:

* Repository Implementations:  These classes will often have dependencies on NuGet packages implementing database access libraries such as *EntityFramework*, *Dappter*, or *MongoDB*.

* Adapter implementations responsible for calling external services and mapping the result into domain-entities supported by the Microservice.  

An important detail about the above to cases is that the interface defining the repository or adapter have method definitions based on domain-entity types.  This allows the implementation to change without having to modify any existing code.  Since repository and adapter contacts are usually not defined within the domain, these interfaces will be declared within the NetFusion.App project.  Therefore, the infrastructure project has reference to the application project in addition to the domain project:

```bash
dotnet add ./src/Components/Demo.Infra reference ./src/Components/Demo.Domain
dotnet add ./src/Components/Demo.Infra reference ./src/Components/Demo.App
```

The following are the corresponding *Netfusion* associated NuGet packages:

```
dotnet add ./src/Components/Demo.Infra package NetFusion.Bootstrap
dotnet add ./src/Components/Demo.Infra package NetFusion.Settings
dotnet add ./src/Components/Demo.Infra package NetFusion.Messaging
```

### WebApi Project

As with all other projects, the WebApi project will have a reference to the Domain project.  Controllers initiate calls on the domain by creating commands and queries populated from the route and/or body of the request.  These commands and queries are delivered to handlers within the application and/or infrastructure projects by invoking methods on the *IMessagingService* NetFusion interface.  Queries should be in response to HTTP GET method calls and Commands for POST, PUT, and PATCH method calls.

---

 ![IMAGE](./img/lightbulb-icon.png) The base NetFusion.Messaging plugin implements the *CQRS* design pattern.  Having controllers, and other components, communicate by publishing messages and subscribing handlers, allows for a great reduction in the number of services the publisher must inject into its constructor.  This pattern also allows for *shims* to be placed between the publisher and handler used to implement cross-cutting concerns. 

---

Add a reference to the Infrastructure project as follows:

```bash
dotnet add ./src/Demo.WebApi reference ./src/Components/Demo.Infra
```

---

![IMAGE](./img/lightbulb-icon.png) A nice feature of .NET Core is that references are associative.  In the project reference above, the WebApi project will not only have reference to the Infrastructure project, but also to the Application and Domain projects.  This is the case since the Infrastructure project references the Domain and the Application projects.  However, if you want the reference to be more explicit, references to all 3 projects can be added.  Since a NetFusion based Microservice consists of only 4 core projects, this is what will be done by this tutorial.

---

The typical NetFusion core NuGet will be added allowing the WebApi project to participate within the bootstrap process:

```bash
dotnet add ./src/Demo.WebApi package NetFusion.Common
dotnet add ./src/Demo.WebApi package NetFusion.Base
dotnet add ./src/Demo.WebApi package NetFusion.Bootstrap
dotnet add ./src/Demo.WebApi package NetFusion.Builder
```

In addition, if the REST/HAL implementation will be used, the following additional NuGets can be added:

```bash
dotnet add ./src/Demo.WebApi package NetFusion.Web.Mvc
dotnet add ./src/Demo.WebApi package NetFusion.Rest.Common
dotnet add ./src/Demo.WebApi package NetFusion.Rest.Resources
dotnet add ./src/Demo.WebApi package NetFusion.Rest.Server
```

The following provides an overview of the [HAL](http://stateless.co/hal_specification.html) specification.

### Unit Test Project

At this point, the following will be the created solution's structure:

![IMAGE](./img/solution/solution.structure.png)

## Bootstrapping Microservice Solution

With all of the projects and their references and NuGet packages defined, the last part it to bootstrap the Microservice.  The NetFusion bootstrap process requires only the following additional files be added to typical .NET projects:

* ***Plugin Definition Classes***:  This is a class definition specifying the type of plugin.  A plugin can be one of the following types:  Host, Application, or Core.  When developing a business specific solution such as being done here, all projects will be Host or Application plugins.  Note:  There can be one and only one Host plugin project.  The Host plugin project will be either a WebApi or Console projects.  This class also provides details for the project such as a description and links to the source and documentation.
* ***Program/Start Classes:***  These typical host files need to slightly modified to define the plugins from which the application should be composed. 

If you are working within an IDE, you can complete the following in a single step.  However, the directory and file structures will be created here so they are part of this topic:

```bash
mkdir -p ./src/Components/Demo.Domain/Plugin
touch ./src/Components/Demo.Domain/Plugin/DomainPlugin.cs

mkdir -p ./src/Components/Demo.App/Plugin/Modules
touch ./src/Components/Demo.App/Plugin/AppPlugin.cs

mkdir -p ./src/Components/Demo.Infra/Plugin/Modules
touch ./src/Components/Demo.Infra/Plugin/InfraPlugin.cs

mkdir -p ./src/Demo.WebApi/Plugin/Modules
touch ./src/Demo.WebApi/Plugin/HostPlugin.cs
```

The plugin classes can be defined anywhere within a project.  However the above is the suggested structure.    At this point, your solution structure should look as follows:

### Plugin Class Definitions

### Program.cs 

### Startup.cs

# Summary

The above steps provided details of creating a Microservice DDD based Microservice solution consisting of 3 application components, 1 host component, and a unit-test project.  When the NetFusion-Microservice CLI Template was developed, these exact same steps were completed.  Therefore, executing the following commands yield the same results:

```bash

```

The template also creates the files required to build an image and run the Microservice within Docker as a container.

