# Microservice Solution Structure

This topic discusses creating a *NetFusion* based Microservice solution from scratch.  Every step is completed automatically and consistently by the NetFusion solution template discussed by the following topics:

* [Microservice Template Overview](microservice.solution.template)
* [Microservice Template Details](tools.dotnet.templates.microservice)

However, the purpose of this topic is to provide additional details of the template created solution by providing steps to manually create the solution.  While any .NET IDE can be used, these instructions will be completed at the command line.  This allows the instructions not to be dependent on a specific development IDE.  However, each of the steps can be easily followed using your IDE of choice.

## Create Solution Structure

The name of the created solution will be *Demo* and corresponds to the name of the solution used by all of the tutorial topics.  Start by creating a directory structure and empty solution as follows:

```bash
mkdir Demo
cd Demo
dotnet new sln --name Demo
mkdir src
mkdir src/Components
```

These are the same steps completed by and IDE when creating an empty solution.

### DDD Based Component Projects

The *src/Components* directory has projects containing code files common when following Domain-Driven-Design (DDD) practices.  Following are the commands to create the three needed projects:

```bash
dotnet new classlib -o ./src/Components/Demo.Domain --no-restore -f netstandard2.1 --langVersion latest
dotnet new classlib -o ./src/Components/Demo.App --no-restore -f netstandard2.1 --langVersion latest
dotnet new classlib -o ./src/Components/Demo.Infra --no-restore -f netstandard2.1 --langVersion latest
```

The three projects are as follows:

* Demo.Domain
* Demo.App
* Demo.Infra

Next, the following commands will add the three projects to the solution:

```bash
dotnet sln add ./src/Components/Demo.Domain
dotnet sln add ./src/Components/Demo.App
dotnet sln add ./src/Components/Demo.Infra
```

Within your typical IDE, the solution that is open will have any newly created projects added.

For an explanation of theses projects, and what they should contain, please reference the [Microservice Project Template](tools.dotnet.templates.microservice#project-structure). 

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

Execute the following to add the projects to the solution:

```bash
dotnet sln add ./src/Demo.WebApi
dotnet sln add ./src/Demo.Tests
```

## Defining Project References and Packages

The following will discuss adding project references between the projects.  This is an important topic since having incorrect references can result in the creation of dependencies that are hard to unit-test. Haphazardly created project references can also result in improper use of dependency injection.  

### Domain Project

The domain project should have the least amount of project reference dependencies.  Domain-Entities and business logic should never be directly dependent on implementation specific components such as repositories.   This project will only have references to simple projects and assemblies containing classes aiding in the creation of domain related models.  For example, since the domain project defines commands, queries, and domain-events, it will reference the *NetFusion.Messaging.Types* NuGet Package.  Since the domain is core to a Microservice, all other projects will reference the domain project. 

 The concept of making the domain loosely coupled while having all other projects/components dependent on the domain, is the core concept of the [onion architecture](https://www.codeguru.com/csharp/csharp/cs_misc/designtechniques/understanding-onion-architecture.html).

In addition, the domain project will also include any needed *NetFusion* base assemblies required to allow the project to integrate with the *NetFusion* bootstrap process.  Add the following NuGet packages to this project.

```bash
dotnet add ./src/Components/Demo.Domain package NetFusion.Bootstrap
dotnet add ./src/Components/Demo.Domain package NetFusion.Settings
dotnet add ./src/Components/Demo.Domain package NetFusion.Messaging.Types
```

### Application Project

The application project contains business services and workflow logic extending multiple domain-entities.  This project also contains all Command, Query, and Domain-Event handlers.  The business services may or may not use dependency injection.  For business services not using DI, the command-handlers will load the needed domain-entities and pass them to the injected business service.  The approach reduces dependencies and allows the business services to be easily unit-tested.  This project only has a project reference to the *Domain Project* as follows:

```bash
dotnet add ./src/Components/Demo.App reference ./src/Components/Demo.Domain
```

While the *Application Project* may have references to some implementation specific assemblies, this is best avoided and placed in the *Infrastructure Project*.  As with all other *NetFusion* based projects, the base NuGet package required to integrate with the bootstrap process are also added.  Since this project will often subscribe to commands and queries, and publish domain events and/or other commands,  it references the NetFusion.Messaging *NuGet* package.  The following adds these packages:

```bash
dotnet add ./src/Components/Demo.App package NetFusion.Bootstrap
dotnet add ./src/Components/Demo.App package NetFusion.Settings
dotnet add ./src/Components/Demo.App package NetFusion.Messaging
```

### Infrastructure Project

The infrastructure projects contains class definitions that are often technology dependent.  The following are some common examples:

* *Repository Implementations*:  These classes will often have dependencies on NuGet packages implementing database access libraries such as *EntityFramework*, *Dappter*, or *MongoDB*.

* *Adapter Implementations*:  Responsible for calling external services and mapping the result into domain-entities supported by the Microservice.  

An important detail about the above two cases is the interface defining the repository or adapter.  The interface method definitions are based on domain-entity types.  This allows the implementation to change without having to modify any existing calling code.  Since repository and adapter contacts are usually not defined within the domain, these interfaces will be declared within the *NetFusion.App* project.  Therefore, the *infrastructure* project has reference to the *application* project in addition to the *domain* project:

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

As with all other projects, the *Demo.WebApi* project will have a reference to the *Domain* project.  Controllers initiate calls on the domain by creating *commands* and *queries* populated from the route and/or body of the request.  These *commands* and *queries* are delivered to handlers within the *application* and/or *infrastructure* projects by invoking methods on the *IMessagingService* NetFusion interface.  Queries should be in response to HTTP GET method calls and Commands for POST, PUT, and PATCH method calls.

---

 ![IMAGE](./img/lightbulb-icon.png) The base *NetFusion.Messaging* plugin implements the *CQRS* design pattern.  Having controllers, and other components, communicate by publishing messages to subscribing handlers, allows for a great reduction in the number of services the publisher must inject into its constructor.  This pattern also allows for *shims* to be placed between the publisher and handler used to implement cross-cutting concerns.  Following this pattern also provides a clear and clean separation of reading data form writing data.  This allows data reads to be structured for fast reads while data writes can load and modify domain-entities.

---

Add a reference to the Infrastructure project as follows:

```bash
dotnet add ./src/Demo.WebApi reference ./src/Components/Demo.Infra
```

---

![IMAGE](./img/lightbulb-icon.png) A nice feature of .NET Core is that references are associative.  In the project reference above, the *WebApi* project will not only have reference to the *Infrastructure* project, but also to the *Application* and *Domain* projects.  This is the case since the *Infrastructure* project references the *Domain* and the *Application* projects.  However, if you want the reference to be more explicit, references to all 3 projects can be added.  Since a *NetFusion* based Microservice consists of only 3 component projects, this is what will be completed by this tutorial.

---

The typical *NetFusion* core NuGet packages will be added allowing the WebApi project to participate within the bootstrap process:

```bash
dotnet add ./src/Demo.WebApi package NetFusion.Common
dotnet add ./src/Demo.WebApi package NetFusion.Base
dotnet add ./src/Demo.WebApi package NetFusion.Bootstrap
dotnet add ./src/Demo.WebApi package NetFusion.Builder
```

In addition, if the *REST/HAL* implementation will be used, the following additional NuGets can be added:

```bash
dotnet add ./src/Demo.WebApi package NetFusion.Web.Mvc
dotnet add ./src/Demo.WebApi package NetFusion.Rest.Common
dotnet add ./src/Demo.WebApi package NetFusion.Rest.Resources
dotnet add ./src/Demo.WebApi package NetFusion.Rest.Server
```

The following provides an overview of the [HAL](http://stateless.co/hal_specification.html) specification.

### Unit Test Project

The unit-test project will test classes contained within each of the projects.  Therefore, add the following project references and NuGet packages to the *Demo.Tests* project:

```bash
dotnet add ./src/Demo.Tests reference ./src/Components/Demo.Domain
dotnet add ./src/Demo.Tests reference ./src/Components/Demo.App
dotnet add ./src/Demo.Tests reference ./src/Components/Demo.Infra
dotnet add ./src/Demo.Tests reference ./src/Demo.WebApi
dotnet add ./src/Demo.Tests package NetFusion.Test
```

## Bootstrapping Microservice Solution

With all of the projects and their references and NuGet packages defined, the last part is to bootstrap the Microservice.  The *NetFusion* bootstrap process requires only the following additional files be added to typical .NET projects:

* ***Plugin Definition Classes***:  This is a class definition specifying the type of plugin.  A plugin can be one of the following types:  *Host, Application,* or *Core*.  When developing a business specific solution such as being done here, all projects will be *Host* or *Application* plugins.  Note:  There can be one and only one *Host* plugin project.  The *Host* plugin project will be either a *WebApi* or *Console* projects.  This class also provides details for the project such as a description and links to the source and documentation.

  Plugins of type *Core* implement reusable non-application specific plugins.  These plugins will often streamline the configuration of services such as RabbitMQ, MongoDB, Redis, ... by delegating to their their corresponding driver libraries.  Core plugins can also implement reusable service implementations and design-patterns that can be bootstrapped and used by other plugins.

* ***Program/Start Classes:***  These typical host files need to be slightly modified to define the plugins from which the application should be composed. 

If you are working within an IDE, you can complete the following in a single step.  However, the directory and file structures will be created here so they are part of this topic:

```bash
mkdir -p ./src/Components/Demo.Domain/Plugin
touch ./src/Components/Demo.Domain/Plugin/DomainPlugin.cs

mkdir -p ./src/Components/Demo.App/Plugin/Modules
touch ./src/Components/Demo.App/Plugin/AppPlugin.cs

mkdir -p ./src/Components/Demo.Infra/Plugin/Modules
touch ./src/Components/Demo.Infra/Plugin/InfraPlugin.cs

mkdir -p ./src/Demo.WebApi/Plugin/Modules
touch ./src/Demo.WebApi/Plugin/WebApiPlugin.cs
```

The plugin classes can be defined anywhere within a project.  However the above is the suggested structure.    At this point, the solution structure should look as follows:

![IMAGE](./img/solution/solution.structure.png)

### Plugin Class Definitions

Each of the above empty created plugin class files will be updated with information defining the plugin.  The most important property is the Plugin type as discussed above.  All other properties provided additional metadata about the plugin.  When the *NetFusion Microsevice CLI Template* is used, all the plugin files are created for you.  For each corresponding plugins, update the definition files as follows: 

#### Host Plugin Definition

Add the following to the *WebApiPlugin.cs* file:

```bash
nano ./src/Demo.WebApi/Plugin/WebApiPlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.WebApi.Plugin
{
    public class WebApiPlugin : PluginBase
    {
        public override string PluginId => "67a6c575-14d4-4165-9d15-9f595ce7ad91";
        public override PluginTypes PluginType => PluginTypes.HostPlugin;
        public override string Name => "WebApi REST Host";

        public WebApiPlugin()
        {
            Description = "WebApi host exposing REST/HAL based Web API.";
        }
    }
}
```

#### Domain Plugin Definition

Add the following to the *DomainPlugin.cs* file:

```bash
nano ./src/Components/Demo.Domain/Plugin/DomainPlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.Domain.Plugin
{
    public class DomainPlugin : PluginBase
    {
        public override string PluginId => "c89fedf0-ad58-406e-9342-d9ab260735a2";
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
        public override string Name => "Domain Model Component";
        
        public DomainPlugin()
        {
            Description = "Plugin component containing the Microservice's domain model.";
        }
    }
}
```

#### Application Plugin Definition

Add the following to the *AppPlugin.cs* file:

```bash
nano ./src/Components/Demo.App/Plugin/AppPlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin
{
    public class AppPlugin : PluginBase
    {
        public override string PluginId => "d4ae081d-91fe-41d9-baaa-84521575947d";
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
        public override string Name => "Application Services Component";

        public AppPlugin()
        {
            Description = "Plugin component containing the Microservice's application services.";
        }   
    }
}
```

#### Infrastructure Plugin Definition

Add the following to the *InfraPlugin.cs* file:

```bash
nano ./src/Components/Demo.Infra/Plugin/InfraPlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra.Plugin
{
    public class InfraPlugin : PluginBase
    {
        public override string PluginId => "00692e15-6727-4542-a5f2-0ce3e2443c01";
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
        public override string Name => "Infrastructure Application Component";

        public InfraPlugin() {
            Description = "Plugin component containing the application infrastructure.";
        }
    }
}
```

### Program.cs 

The only changes needed to the typical *WebApi* program class is starting and stopping the plugins based on the host's state.  Below is an an example *Program.cs* file that also initializes configuration and logging (none of which are *NetFusion* specific):

```nano
nano ./src/Demo.WebApi/Program.cs
```

```C#
using System.Threading.Tasks;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using NetFusion.Builder;

namespace Demo.WebApi
{
    public class Program
    {
        public static async Task Main(string[] args)
        {
            IHost webHost = BuildWebHost(args);
            
            var compositeApp = webHost.Services.GetService<ICompositeApp>();
            var lifetime = webHost.Services.GetService<IHostApplicationLifetime>();

            lifetime.ApplicationStopping.Register(() =>
            {
                compositeApp.Stop();
            });
                  
            await compositeApp.StartAsync();
            await webHost.RunAsync();    
        }

        private static IHost BuildWebHost(string[] args) 
        {
            return Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                })
                .ConfigureAppConfiguration(SetupConfiguration)
                .ConfigureLogging(SetupLogging)
                .Build();
        }

        private static void SetupConfiguration(HostBuilderContext context, 
            IConfigurationBuilder builder)
        {
            builder.AddAppSettings(context.HostingEnvironment);
        }

        private static void SetupLogging(HostBuilderContext context, 
            ILoggingBuilder builder)
        {
            builder.ClearProviders();

            if (context.HostingEnvironment.IsDevelopment())
            {
                builder.AddDebug().SetMinimumLevel(LogLevel.Debug);
                builder.AddConsole().SetMinimumLevel(LogLevel.Debug);
            }
            else
            {
                builder.AddConsole().SetMinimumLevel(LogLevel.Warning);
            }
        }
    }
}
```

### Startup.cs

Lastly, the *Startup.cs* file creates an instance of the *ContainerBuilder* from Microsoft's passed *IServiceCollection* reference and adds each of the defined plugins.  This is also where any additional core plugins such as *NetFusion.RabbitMQ* or ones you develop are added.

```bash
nano ./src/Demo.WebApi/Startup.cs
```

```C#
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Builder;
using NetFusion.Messaging.Plugin;
using NetFusion.Rest.Server.Plugin;
using NetFusion.Settings.Plugin;
using NetFusion.Web.Mvc.Plugin;
using Demo.App.Plugin;
using Demo.Domain.Plugin;
using Demo.Infra.Plugin;
using Demo.WebApi.Plugin;

namespace Demo.WebApi
{
    public class Startup
    {
        private readonly IConfiguration _configuration;
        
        public Startup(IConfiguration configuration)
        {
            _configuration = configuration;
        }
        
        public void ConfigureServices(IServiceCollection services)
        {
            services.CompositeContainer(_configuration)
                .AddSettings()
                .AddMessaging()
                .AddWebMvc(config =>
                {
                    config.EnableRouteMetadata = true;
                })
                .AddRest()
 
                .AddPlugin<InfraPlugin>()
                .AddPlugin<AppPlugin>()
                .AddPlugin<DomainPlugin>()
                .AddPlugin<WebApiPlugin>()
                .Compose();

            services.AddControllers();    
        }

        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        { 
            app.UseRouting();
            app.UseAuthorization();

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllers();
            });
        }
    }
}
```

### Composite Log Controller

Add the following controller to the *Demo.WebApi* project:

```bash
nano ./scr/Demo.WebApi/Controllers/CompositeLogController.cs
```

```C#
using System;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;

namespace Demo.WebApi.Controllers
{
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
### Build and Run WebApi

Complete the following to build and run the WebApi:

```bash
dotnet build
cd ./src/Demo.WebApi
dotnet run
```

The controller created above, returns a nested dictionary populated with plugin log information describing how the Microservice is composed from plugins.

View the following URL in a web browser to view log:

```url
http://localhost:5000/api/composite/log
```

![IMAGE](./img/solution/composite.log.png)

# Summary

The above steps provided details of creating a Microservice DDD based Microservice solution consisting of 3 application components, 1 host component, and a unit-test project.  When the NetFusion-Microservice CLI Template was developed, these exact same steps were completed.  Therefore, executing the following commands yield the same results:

```bash
mkdir Demo
cd Demo
dotnet new nf.micro-srv --port 5000 --service-name demo-api
```

The template also creates the files required to build an image and run the Microservice within *Docker* as a container.

The next step would be to add derived [PluginModule](core.bootstrap.modules#module-definitions) classes used to register types pertaining to your solution (such as services and repositories).  The following topics explain the core *NetFusion* components pertaining to Plugins:

* [Container Builder](core.bootstrap.builder#container-builder)
* [Plugins](core.bootstrap.plugins#bootstrapping---plugins)
* [Modules](core.bootstrap.modules#module-definitions)
* [Configuration](core.bootstrap.configuration#bootstrapping---configuration)
* [Logging](core.logging.overview#logging-overview)

The following provided information of other core components:

* [Settings](core.settings.overview#settings---overview)
* [Messaging Overview](core.messaging.overview#messaging---overview)
* [Queries Overview](core.queries.overview#query---overview)

Also, any of the other technology-specific plugins that are part of *NetFusion* can be easily added by following the corresponding topic.  

