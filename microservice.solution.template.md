# Microservice Solution Overview

To increase developer productivity, a custom project template has been created similar to Microsoft's *webapi* template.  However, this template will create a solution consisting of the following projects:

* __Domain__: Contains the application's domain model.
* __App__:  Contains the application services, event-handlers, command-handlers, and query-handlers.
* __Infra__: Contains any classes that are implementation specific such as repositories or calls to external services.
* __WebApi__: The host application providing a REST Api.
* __Tests__: XUnit based test project.

The following contains an overview of the microservice template.  For additional details please reference the [Microservice Template](./tools.dotnet.templates.microservice) topic.

## Creating Solution

Complete the following to create a new microservice based solution:

1. Install the **CLI NetFusion Microservice** template NuGet Package.  After installed, a new project type of *nf.micro-srv* will be listed as shown below:

```bash
dotnet new --install NetFusion.Templates.MicroService
```

![IMAGE](./img/tools/microservice.template.installed.png)

2. Create a directory with the name of your microservice.  All of the documentation is based on an example microservice named *Accounting.Audit*.

```bash
mkdir Accounting.Audit
cd Accounting.Audit
````

3. Run the following command to create the Microservice based solution:

```bash
dotnet new nf.micro-srv --port 6200 --service-name audit-api
```

4. Build and Run microservice:

```bash
dotnet build ./src
cd src/Accounting.Audit.WebApi
dotnet run
```

The following command line parameters were specified above:

* **port**:  Specifies the port on which the WebApi process will listen for requests.  If running in Docker, the same port will be mapped to exposed port 80.  Using the same port for running as a process or within Docker allows the developer to easily work.  In a microservice based solution consisting of several services, the developer can run all services that are not currently being coded within docker and run the service being developed within an IDE of their choice.  Since the same port is used, any calling code need not be modified.
* **service-name**:  Specifies the name of the service listed within the generated *docker-compose.yml* file.

### Generated Solution

Following is the created solution opened in *VSCode*.  Any .NET IDE can be used to open the solution.

![IMAGE](./img/tools/generated.solution.png)

While the generated solution contains a *Dockerfile* and *docker-compose.yml* files, Docker is not a requirement.  If Docker will not be used, these files can be ignored or deleted.  A following section will discuss running the Microservice as a Docker container.

### Naming Convention

It is suggested that the following naming convention be used when creating microserivces comprising of a solution:  *Solution.Context*

If the solution was for *manufacturing*, the following would be examples:

* Mfg.Inventory
* Mfg.Quality
* Mfg.Shipping

## Test Controller

The generated solution contains a WebApi controller that will return the application's composite log.  The composite log is a structure that can be serialized to JSON showing the plugin details from which a microservice is composed.  Following sections will discuss the concept of a plugin and how one is coded.  This controller can be used to test the proper running of the service.  **NOTE:  In a production service, this controller should be removed or have authorization applied.**

```C#
using System;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;

namespace Accounting.Audit.WebApi.Controllers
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
            _compositeApp = compositeApp ??
                throw new ArgumentNullException(nameof(compositeApp));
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

If the web host is not currently running, complete the following within the *Accounting.Audit* directory:

```bash
dotnet build ./src
cd src/Accounting.Audit.WebApi
dotnet run
```

![IMAGE](./img/tools/service.running.console.png)

Next, issue a HTTP GET to the following URL:  http://localhost:6200/api/composite/log

The following is an example executing the URL:

![IMAGE](./img/tools/composite.log.get.png)

## Running Web Host as Docker Container

Running the generated microservice in Docker is optional. 

Make sure that the service is not currently running outside of Docker as discussed in the prior section.  As mentioned before, when running locally or within Docker, the same port is used so any clients accessing the microservice need not be changed.  Complete the following to run the microservice as a Docker container from within the *Accounting.Audit* directory:

```bash
docker-compose up -d
```

![IMAGE](./img/tools/docker-compose-output.png)

After this command is executed, the created Docker image can be seen by running the following command:

```bash
docker images
```

![IMAGE](./img/tools/docker.images.png)

The microservice will be running within Docker on port 6200.  The running container can be seen by typing the following at the command line:

```bash
docker ps -a
```

![IMAGE](./img/tools/docker.ps.png)

Docker images and containers can also be viewed within *VSCode* using the following extension:

![IMAGE](./img/tools/vscode.docker.extension.png)

Below you will see the docker image and also the corresponding running container:

![IMAGE](./img/tools/vscode.docker.png)

Requesting the http://localhost:6200/api/composite/log will again show the composite log for the Microservice running as a Docker container.

The following command can be executed to stop and remove the created container:

```bash
docker-compose down
```

![IMAGE](./img/tools/docker.compose.down.png)

## Summary

Once the new microservice solution is created, technology specific plugins can be added.  For a detailed explanation of each created project, view the section:  **[Templates/Project Structure](./tools.dotnet.templates.microservice#project-structure)**
