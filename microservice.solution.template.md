# Microservice Solution

To increase developer productivity, a custom project template has been created similar to Microsoft's *webapi* template.  However, this template will create a solution consisting of the following projects:

* __Domain__: Contains the application's domain model.
* __App__:  Contains the application services, event-handlers, command-handlers, and query-handlers.
* __Infra__: Contains any classes that are implementation specific such as repositories or calls to external services.
* __WebApi__: The host application providing a REST Api.
* __Tests__: XUnit based test project.

## Creating Solution

Complete the following to create a new Microservice based solution:

1. Install the CLI **NetFusion Microservice** template Nuget Package.  After installed, a new project type of *nf.micro-srv* will be listed as shown below:

```bash
dotnet new --install NetFusion.Templates.MicroService
```

![IMAGE](./img/tools/microservice.template.installed.png)

2. Create a directory with the name of your Microservice.  All of the documentation is based on an example Microservice named *Demo*.

```bash
mkdir Demo
cd Demo
````

3. Run the following command to create the Microservice based solution:

```bash
dotnet new nf.micro-srv --port 8081 --service-name demo-api
```

4. Build and Run Microservice:

```bash
dotnet build
cd src/Demo.WebApi
dotnet run
```

The following command line parameters were specified above:

* **port**:  Specifies the port on which the WebApi process will listen for requests.  If running in docker, the same port will be mapped to exposed port 80.  Using the same port for running as a process or within Docker allows the developer to easily work.  In a Microservice based solution consisting of several services, the developer can run all services that are not currently being coded within docker and run the service being worked on within an IDE of their choice.  Since the same port is used, any calling code need not be modified.
* **service-name**:  Specifies the name of the service listed within the generated *docker-compose.yml* file.

### Generated Solution

Following is the created solution opened in *VSCode*.  Any .NET Core IDE can be used to open the solution.

![IMAGE](./img/tools/generated.solution.png)

While the generated solution contains a *Dockerfile* and *docker-compose.yml* files, Docker must not be used.  If Docker will not be used,
these files can be ignored or deleted.  A following section will discuss running the Microservice as a Docker container.

### Naming Convention

It is suggested that the following naming convention be used when creating Microserivces comprising of a solution:  *Solution.Area*

If the solution was for manufacturing, the following would be examples:

* Manufacturing.Parts
* Manufacturing.Quality
* Manufacturing.Shipping

## Test Controller

The generated solution contains a WebApi controller that will return the application's composite log.  The composite log is a structure that can be serialized to JSON showing the plugin details from which a Microservice is composed.  Following sections will discuss the concept of a plugin and how one is coded.  This controller can be used to test the proper running of the service.  NOTE:  In a production service, this controller should be removed or have authorization applied.

```C#
using System;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;

namespace Demo.WebApi.Controllers
{
    /// <summary>
    /// Example controller returning the a detailed log describing
    /// the plugins from which the application was composed.
    /// </summary>
    [ApiController, Route("api/composite")]
    public class CompositeController : ControllerBase
    {
        private readonly ICompositeApp _compositeApp;

        public CompositeController(ICompositeApp compositeApp)
        {
            _compositeApp = compositeApp ?? throw new ArgumentNullException(nameof(compositeApp));
        }

        [HttpGet("log")]
        public IActionResult GetLog()
        {
            return Ok(_compositeApp.Log);
        }
    }
}
```

## Run the Web Host

Within the *Demo* directory, complete the following:

```bash
dotnet build
cd ./src/Demo.WebApi
dotnet run
```

![IMAGE](./img/tools/service.running.console.png)

Next, issue a HTTP GET to the following URL:  http://localhost:8081/api/log/composite

The following is an example executing the URL:

![IMAGE](./img/tools/composite.log.request.png)

## Running Web Host as Docker Container

## Summary

The steps within this section, excluding the adding of the test controller, are followed when creating a new Microservice.  Once the new Microservice solution is created, technology specific plugins can be added.  For a detailed explanation of each created project, view the section:  **[Templates/Project Structure](./tools.dotnet.templates.microservice#project-structure)**
