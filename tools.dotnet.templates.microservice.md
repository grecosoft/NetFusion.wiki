# Microservice Template

When developing a multi Microservice based solution, its important to have consistency between the participating services.  While NetFusion provides consistency between Microservices by offering a well defined plugin design and bootstrap process, the Microservice template provides consistently between all project structures.  The template also creates a multi-project solution based on common DDD concepts.  

## Project Structure

When the solution is generated, the *Solution.Context* token shown below and in the template's code, are replaced with the value entered when running the *dotnet new* command when creating a new solution using the template. 

![IMAGE](./img/tools/project.depends.png)

---

* __Solution.Context.WebApi__ - Exposes the REST API provided by the service.  This is the Host Plugin in terms of *NetFusion* plugin types.  The controller methods returns POCO models and/or HAL based resources to the consumer.  The following provides more about the [HAL](http://stateless.co/hal_specification.html) specification.  The following are some of the common types of class definitions found within this project:
  * _Models_: Simple POCO classes populated using the HTTP request from which commands and queries are built.  Models are also be types returned to the client.  These models defined the contract supported by the WebApi.
  * *Resources*:  Provides consistently between the response models by augmenting them with additional information that can be used by the client to discover the service's API.  NetFusion provides a light-weight implementation of the HAL specification that allows adding *Links* and *Embedded Resources* to returned models.

---

* __Solution.Context.Tests__ - XUnit based project containing the service's unit-tests.

---

* __Components/Solution.Context.Domain__ - Project containing the majority of the business logic implemented and unit-tested by the application.  The following are some of the common types of class definitions:

  * _Entities_:  These are classes implementing the state, structure and behaviors of the business domain being modeled.
  * _Events_:  Used to notify other application components when an important event has occurred within the business domain.  If the *NetFusion.RabbitMQ* plugin is used, these events can be published externally to other services.
  * *Commands*:  Populated by the the WebApi controllers and sent to application handlers for execution of business logic against: Domain-entities, services, and repositories.
  * *Queries*:  Populated by the WebApi controllers and dispatched to application handlers or directly to repositories for reading data maintained by the service.
  * *Services Contracts*: Contains interfaces defining components containing business logic based on multiple collaborating domain-entities.

---

* __Components/Solution.Context.App__: 
  * *Handlers*:  Determine how sent commands are implemented by invoking one or more:  domain-entities (loaded from repositories), services, repositories, and adapters.  This component also contains the handlers for domain-events published in-process or from subscribing to an external message queues.
  *  *Services*:   Components implementing service contracts, defined within the *Domain* project, are located within this project.  Services implement business logic extending multiple domain-entities and can have dependencies injected.  The goal should be to place the majority of the business logic in domain-entities.
  * *Repository Contracts*: Contains interfaces defining components used to read and write domain-entity instances.
  * *Adapter Contracts:*  Contains interfaces defining components that call external services and adapt responses into domain-entities supported by the Microservice.

---

* __Components/Solution.Infra__:  Contains components dependent on specific technologies such as:
  * *Repositories*:  Repositories have dependencies on database access libraries. 
  
  * *Adapters*:  An adapter is a component that calls out to another service and adapts the response into domain-entities used within its solution.  For example, this is where a HTTP call to another service's REST API would be placed.
  
---

## Installing and Running Template

The following shows how to install the template from a *NuGet* package used to create a Microservice based solution.  Once the solution is created, it can be opened within an development IDE.

1. Execute the following to install the template from *NuGet*:

   ```bash
   dotnet new --install Netfusion.Templates.MicroService
   ```

This will install the package and will be listed as an available template:

![IMAGE](./img/tools/templates.microservice.installed.png)

2. Create directory named for the solution.

    ```bash
    mkdir Claims.Notes
    ```

3. Navigate to the directory and execute the template.  The template currently defines the following two parameters:

  * **port**: Specifies the port on which the WebApi process will listen for requests. If running in Docker, the same port will be mapped to exposed port 80. 
  * **service-name**: Specifies the name of the service listed within the generated *docker-compose.yml* file.

  ```bash
  cd Claims.Notes
  dotnet new nf.micro-srv --port 6200 --service-name notes-api
  ```

4. Build to restore NuGets and build solution.

    ```bash
    dotnet build
    ```

## Executing Template from Source

The following shows how to install and execute the template from source to create a new solution.  This is most often completed when developing or modifying a template.  This allows the developer to test without having to build a NuGet package.

1. Obtains source from Github.
2. Install the template from source so it can be used by the *dotnet new* command line.

    ```bash
    dotnet new --install ./[workspace]/NetFusion/tools/dotnet/Templates/MicroService
    ```

3. Create directory named for the solution.

    ```bash
    mkdir Claims.Notes
    ```

4. Navigate to the directory and execute the template.

    ```bash
    cd Claims.Notes
    dotnet new nf.micro-srv --port 6200 --service-name notes-api
    ```
    
5. Build to restore NuGets and build solution.

    ```bash
    dotnet build
    ```

Shown is the template followed by the above solution created from the template.

![IMAGE](./img/tools/templates.microservice.png)

![IMAGE](./img/tools/templates.microservice.solution.png)

The template can be uninstalled by executing the following:

```bash
dotnet new --uninstall ./[workspace]/NetFusion/tools/dotnet/Templates/MicroService
```

If there is an issue uninstalling the template, installed from source, the following can be executed.  This will uninstall all custom templates:

* $ dotnet new --debug:reinit

## Docker Support

The Microservice template supports docker by generating corresponding *Docker* and *docker-compose.yml* files.  However, Docker is not required for running the Microservice.  The service can execute within another host such as IIS.

- **Dockerfile**: This generated Docker file builds the solution and a corresponding Docker image from which a container can be created. Building the source within a container and not locally, assures there are no local dependencies being referenced. The *Dockerfile* can also be used as part of the build process to generate the Microservice's image. Using the same docker file as part of the automated build process assures that the build does not require local installations of the correct .NET Core Framework. The first part of the *Dockerfile* uses the base .NET Core SDK image to build the source, run tests, and publish the service's binaries. After this, the non-SDK version of the .NET Core image is used to build the image containing the binaries from the build step. This results in the final image being smaller.
- **docker-compose.yml**: This file contains instructions to invoke the *Dockerfile* and create a container running the service.

The following command will build a Docker image for the service and run it as a Docker container:

```bash
docker-compose up -d
```

To stop the service's execution and delete the corresponding container, the following command can be executed:

```bash
docker-compose down
```

## Template Development

The following are two resources on developing .NET CLI templates:

* https://blogs.msdn.microsoft.com/dotnet/2017/04/02/how-to-create-your-own-templates-for-dotnet-new/
* https://github.com/dotnet/dotnet-template-samples