# Microservice Template

When developing a Microservice based solution, its important to have consistency between the participating services.  While NetFusion provides consistency between Microservices by offering a well-defined plugin design and bootstrap process, the Microservice template provides consistently between all project structures.  The template also creates a multi-project solution based on common DDD concepts. 

## Project Structure

When the solution is generated, the *Solution.Context* tokens shown below are replaced with the value entered when running the *dotnet new* command  to create a new solution. 

![IMAGE](./img/tools/project.depends.png)

---

* __Solution.Context.WebApi__ - Exposes a REST API provided by the microserivce and represents the Host-Plugin.  The following are some of the common types of class definitions found within this project:
  * _Models_: Simple POCO classes, defining the contract of the API, populated from HTTP requests and model responses returned to the client.  
  * *Resources*:  Provides consistently between response models by augmenting them with additional information that can be used by the client to discover the service's API.  NetFusion provides a light-weight implementation of the HAL specification that allows adding *Links* and *Embedded Resources* to returned models.

---

* __Solution.Context.Tests__ - XUnit based project containing the service's unit-tests.

---

* __Components/Solution.Context.Domain__ - Project containing the majority of the business logic implemented by the microservice.  The following are some of the common types of class definitions:

  * _Entities_:  These are classes implementing the state and behaviors of the business domain being modeled.
  * _Events_:  Used to notify other application components when an important event has occurred within the business domain.  If the *NetFusion.RabbitMQ* or *NetFusion.Azure.ServiceBus* plugins are used, these events can be published externally to other microservices.
  * *Commands*:  Populated by the the WebApi controllers and sent to application handlers for execution of business logic against: Domain-entities, services, and repositories.
  * *Queries*:  Populated by the WebApi controllers and dispatched to application handlers or directly to repositories for reading data maintained by the microservice.
  * *Services Contracts*: Contains interfaces defining components implementing business logic based on multiple collaborating domain-entities.

---

* __Components/Solution.Context.App__: 
  * *Handlers*:  Methods subscribing to published Commands, Domain-Events, and Queries responsible for implementing the business logic required to handle the message by the receiving microservice.  These messages can be published internal to a microservice or for integration between microservices using a message bus.  Handles are often implemented by invoking one or more:  domain-entities, services, repositories, and/or adapters.  
  *  *Services*:   Components implementing service contracts, defined within the *Domain* project, are located within this project.  Services implementing business logic extending multiple domain-entities that can have dependencies injected.  The goal should be to place the majority of the business logic in domain-entities.
  * *Repository Contracts*: Contains interfaces defining components used to read and write domain-entity instances.
  * *Adapter Contracts:*  Contains interfaces defining components that call external services and adapt responses into domain-entities supported by the microservice.

---

* __Components/Solution.Infra__:  Contains components dependent on specific technologies:
  * *Repositories*:  Repositories have dependencies on database access libraries and responsible for loading and saving Domain-Entities. 
  
  * *Adapters*:  An adapter is a component that calls out to another service and adapts the response into domain-entities used within its solution.  For example, this is where a HTTP call to another service's REST API would be placed.
  
---

## Installing and Running  Template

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

The following shows how to install and execute the template from source to create a new solution.  This is most often completed when developing or modifying the template.  This allows the developer to test without having to build a NuGet package.

1. Obtains source from GitHub.

2. Make any needed changes to the template.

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

## Docker Support

The Microservice template supports docker by generating corresponding *Docker* and *docker-compose.yml* files.  However, Docker is not required for running the Microservice.  The service can execute within another host such as IIS.

- **Dockerfile**: Builds the solution and a corresponding Docker image from which a container can be created. Building the source within a container and not locally, assures there are no local dependencies being referenced. The *Dockerfile* can also be used as part of the build process to generate the Microservice's image.  The first part of the *Dockerfile* uses the base .net SDK image to build the source and publish the service's binaries. After this, the runtime version of the .net image is used to create an image containing the binaries from the prior build step. This results in the final image being smaller.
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

The following are two resources on developing .net CLI templates:

* https://blogs.msdn.microsoft.com/dotnet/2017/04/02/how-to-create-your-own-templates-for-dotnet-new/
* https://github.com/dotnet/dotnet-template-samples