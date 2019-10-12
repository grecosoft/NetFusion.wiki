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
$ dotnet new --install NetFusion.Templates.MicroService
```

![IMAGE](./img/tools/templates.microservice.nuget.installed.png)

2.  Create a directory with the name of your Microservice.  All of the documentation is based on an example Microservice named *Demo*.

```bash
$ mkdir Demo
$ cd Demo
````

3.  Run the following command to create the Microservice based solution:

```bash
$ dotnet new nf.micro-srv
```

4.  Build and Run Microservice:

```bash
$ dotnet build
$ cd src/Demo.WebApi
$ dotnet run
```

Following is the created solution opened in *VSCode*.  Any .NET Core IDE can be used to open the solution.

![IMAGE](./img/tools/generated.solution.png)

### Naming Convention

It is suggested that the following naming convention be used when creating Microserivces comprising of a solution:  *Solution.Area*

If the solution was for manufacturing, the following would be examples:

* Manufacturing.Parts
* Manufacturing.Quality
* Manufacturing.Shipping

## Add Test Controller

Complete the following to define a WebApi controller that will return the application's composite log.  The composite log is a structure that can be serialized to JSON showing the plugin details from which a Microservice is composed.

Define the *LogController* class as follows:

```bash
touch ./src/Demo.WebApi/Controllers/LogController.cs
nano ./src/Demo.WebApi/Controllers/LogController.cs
```

```C#
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;

namespace Demo.WebApi.Controllers
{
    [Route("api/log")]
    public class LogController : Controller
    {
        private readonly ICompositeApp _compositeApp;
        
        public LogController(ICompositeApp compositeApp)
        {
            _compositeApp = compositeApp;
        }
        
        [HttpGet("composite")]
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

Next, issue a HTTP GET to the following URL:  http://localhost:5050/api/log/composite

The following is an example executing the URL from PostMan:

![IMAGE](./img/bootstrap/composite.log.postman.png)

## Summary

The steps within this section, excluding the adding of the test controller, are followed when creating a new Microservice.  Once the new Microservice solution is created, technology specific plugins can be added.  For a detailed explanation of each created project, view the section:  **[Templates/Project Structure](./tools.dotnet.templates.microservice#project-structure)**
 