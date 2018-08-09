# Tools - Microservice Temple

This is a template that can be installed using the dotnet CLI and executed to create a complete project that can be used as an initial starting point for developing a microservice.  The following describes how to install the template from source and a Nuget packages.

## Project Structure

This is just one way of structure a service.  As new and better project structures are discovered, the template will be updated.  The following provides a quick overview of the project generated from the template:

When the project is generated, *Solution.Context* specified below and in the code are replaced with the value entered when running the template.  **Note that a given project will usually only contain a subset of the class definitions described below.**

* __Solution.Context.WebApi__ - Exposes the REST api provided by the service.  This is the Host Plugin in terms of NetFusion plugin types.  

* __Solution.Context.Tests__ - Contains the service's unit-tests.

* __Components/Solution.Context.Api__ - Typically contains the following class definitions:

  * _Commands_: Populated by the the WebApi controllers and sent to application handlers for execution of business logic against: Domain-entities, services, and repositories.
  * _Resources_: Simple POCO base classes returned from the WebApi and consumed by callers.
  * _Models_: Simple POCO class populated from the HTTP request from which commands are built.
  * _Queries_: Populated by the WebApi controllers and dispatched to application handler or directly to repositories for reading data maintained by the service.

* __Components/Solution.Context.Domain__ - Project containing the majority of the business logic implemented and unit-tested by the application.  The following are some of the common types of class definitions:

  * _Entities_:  These are classes implementing the state, structure and behaviors of the business domain being modeled.
  * _Events_:  Used to notify other application components when an important event has occurred within the business domain.  If the *NetFusion.RabbitMQ* plugin is used, these events can be published externally to other services.
  * _Repositories_: Contains interfaces defining the component used to read and write domain-entity instances.
  * _Services_: Contains interfaces defining business logic based on multiple collaborating domain-entities.

* __Components/Solution.Context.App__:  Contains **handlers** for commands.  These **handlers** determine how the requested command should is implemented by invoking one or more:  domain-entities (loaded from repositories), services, repositories, and adapters.  If a type of atomic transaction is needed, this would be the place where it is located.  Services implementing the contracts contained within the *Domain* project are located here.  Services are just locations for business logic that extend multiple domain-entities and dependencies that can be injected.  The goal should be to place the majority of the business logic in domain-entities.

* __Components/Solution.Infra__:  Contains components that are dependent on a specific technology.  A good example of such a component would be repositories that have a dependency a database access libraries.  Adapters are also commonly located here.  An adapter is a component that calls out to another service and adapts the response into domain-entities used within its solution.  For example, this is where a HTTP call to another service's REST Api would be placed.

## Executing Template from Source

The following shows how to install and execute the template from source to create a new solution.

1. Obtains source from Github.
2. Install the template from source so it can be used by the *dotnet new* command line.

* $ dotnet new --install /home/greco/_dev/git/NetFusion/tools/dotnet/Templates/MicroService

![IMAGE](./img/templates/templates.microservice.installed.png)

3. Create directory named for the solution.

* $ mkdir Claims.Notes

4. Navigate to the directory and execute the template.

* $ cd Claims.Notes
* $ dotnet new nf.micro-srv

5. Build to restore nugets and build solution.

* dotnet build

The following shows the template followed by the above solution created from the template.

![IMAGE](./img/tools/templates.microservice.png)
![IMAGE](./img/tools/templates.microservice.solution.png)

The template can be uninstalled by executing the following:

* $ dotnet new --install /home/greco/_dev/git/NetFusion/tools/dotnet/Templates/MicroService

If there is an issue uninstalling the template installed from source, the following can be executed.  This will uninstall all custom templates:

* $ dotnet new --debug:reinit

## Template Development

The following provides information on locally testing the creation of new templates or changing existing.  The following are two important resources on developing dotnet templates:

* https://blogs.msdn.microsoft.com/dotnet/2017/04/02/how-to-create-your-own-templates-for-dotnet-new/
* https://github.com/dotnet/dotnet-template-samples