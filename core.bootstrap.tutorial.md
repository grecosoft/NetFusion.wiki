# Bootstrap - Tutorial
The following tutorial will create a WebApi application with the minimal required bootstrap configuration.  Since NetFusion is built on netstandard and supports both .net core and net461, the tutorial can be coded on Windows, MacOS, or Linux operating systems.  While Visual Studio for Windows and MacOS can be used, the tutorial was written on Linux using the shell and Visual Studio Code. If Visual Studio is being used on Windows or MacOS, the shell commands can be ignored with the equivalent commands being executed by the IDE.

## Application Structure
1. Create new application directory structure:

    * $ mkdir StarterApp
    * $ cd StarterApp
    * $ mkdir src
    * $ mkdir test

2. Create a solution file:
    * $ dotnet new sln 
    
3.  Create a new WebApi project:
    * $ cd src
    * $ dotnet new webapi --name WebApiHost
    * $ cd ..
    
4. Add the new project to the solution:
    * $ dotnet sln add ./src/WebApiHost/WebApiHost.csproj
    * $ dotnet sln list
    
5. Set the working directory:
    * Edit the WebApiHost.csproj
    * Add the following to the first **PropertyGroup** section:
   
```XML
    <RunWorkingDirectory>
      $(MSBuildThisFileDirectory)
    </RunWorkingDirectory>
```
    
6. Build and run the application to verify it has been correctly initialized:
    * Change to the StarterApp directory containing the solution file.
    * $ dotnet restore
    * $ dotnet build
    * $ dotnet run --project ./src/WebApiHost/WebApiHost.csproj
    
7. A log should be written to the console showing the application listening on: http://localhost:5000
    * Open a new command shell and type the following:
    * $ curl http://localhost:5000/api/values

    A JSON string containing an array with two elements should be returned.
    
### Bootstrapping NetFusion
The following will add the required code to provide a minimal NetFusion bootstrap configuration.  The configuration will be verified and extended as specific plug-ins are added.
        
1. Add the minimal NetFusion Nuget packages:
    * Change the current directory to ./src/WebApiHost
    * Type in the following commands to add the needed NuGet packages:
    
      * $ dotnet add package NetFusion.Common
      * $ dotnet add package NetFusion.Base
      * $ dotnet add package NetFusion.Bootstrap
      * $ dotnet add package Microsoft.Extensions.Configuration
      * $ dotnet add package Autofac.Extensions.DependencyInjection

      
2. Create an application-host manifest code file to identify the plug-in representing the host process (in this case the Webapi application).

  * This is used by the bootstrap process to identify the host plug-in.
  * Type the following to create an empty code file (Current directory should be WebApiHost):  
    * mkdir Bootstrap
    * cd Bootstrap
    * &gt; HostManifest.cs
  * Enter the following code:

```C#
using NetFusion.Bootstrap.Manifests;

namespace WebApiHost
{
    public class HostManifest : PluginManifestBase,
        IAppHostPluginManifest
    {
        public string PluginId => "{C43F7283-4F2D-4F63-A3E5-A53E4FD7861C}";
        public string Name => "Example WebApi Host";
        public string Description => "Test WebApi host application with REST based routes.";
    }
}
```

3. Next, provide the following NetFusion container configuration:
  
  * Create a file named __AppContainerSetup__ within the Bootstrap directory and add the following code:
    * &gt; AppContainerSetup.cs

```C#
using Autofac.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Container;
using NetFusion.Bootstrap.Configuration;
using Microsoft.Extensions.Configuration;

namespace WebApiHost.Bootstrap
{
  public static class AppContainerSetup
  {
    public static void Bootstrap(IServiceCollection services) 
    {
      var typeResolver = new TypeResolver("WebApiHost", "Demo.*");
      var configuration = CreateConfiguration();

      AppContainer.Create(typeResolver)
        .WithConfig(configInit: (EnvironmentConfig envConfig) => {
          envConfig.UseConfiguration(configuration);
        })
        .WithConfig((AutofacRegistrationConfig config) => {
          config.Build = builder => 
          {
            builder.Populate(services);
          };
        })
        .Build()
        .Start();
    }

    private static IConfiguration CreateConfiguration() 
    {
      var configBuilder = new ConfigurationBuilder();
      configBuilder.AddDefaultAppSettings();
      configBuilder.AddEnvironmentVariables();
      return configBuilder.Build();
    }
  }
}
```
  
4. Replace the contents of the Startup.cs file with the following code:
  * cd ..  (Return to the root of the WebApi project)

```C#
using System;
using Autofac.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using WebApiHost.Bootstrap;

namespace WebApiHost
{
    public class Startup
    {
        // This method gets called by the runtime. Use this method to add services to the container.
        public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            services.AddMvc();

            AppContainerSetup.Bootstrap(services);
            return new AutofacServiceProvider(AppContainer.Instance.Services);
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(
            IApplicationBuilder app, 
            IHostingEnvironment env, 
            IApplicationLifetime applicationLifetime, 
            ILoggerFactory loggerFactory)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            applicationLifetime.ApplicationStopping.Register(OnShutdown);
            app.UseMvc();
        }

        private void OnShutdown() 
        {
          AppContainer.Instance.Stop();
        }
    }
}
```
  
5. Test the application by typing:
    * Navigate to the StarterApp directory.
    * $ dotnet restore
    * $ dotnet run --project ./src/WebApiHost/WebApiHost.csproj
    * $ curl http://localhost:5000/api/values
    
At this point the minimal configuration has been completed.  NetFusion has been bootstrapped and the host application discovered.  If you were to comment out the HostMenifest class, you will receive an error that the host application could not be found.  Now that NetFusion is being bootstrapped, additional plug-ins contained in NuGet packages can be installed and utilized.

## Create Additional Projects
Create the following additional project assemblies needed for the remainder of the tutorial examples:

1. Navigate to the StarterApp directory and execute the following:

  The following assembly will contain models and commands utilized by the WebApi application host to communicate with the needed application services.

  * $ mkdir ./src/Demo.Api
  * $ dotnet new classlib --framework netstandard2.0 --output ./src/Demo.Api
  * $ dotnet sln add ./src/Demo.Api/Demo.Api.csproj

  The following assembly will contain domain entities, commands, domain events, and repository contracts.  The majority of the application's business logic is contained within this assembly.

  * $ mkdir ./src/Demo.Domain
  * $ dotnet new classlib --framework netstandard2.0 --output ./src/Demo.Domain
  * $ dotnet sln add ./src/Demo.Domain/Demo.Domain.csproj

The following assembly will contain application services that are called by other components or in response to published commands from controllers defined in the WebApiHost.

  * $ mkdir ./src/Demo.App
  * $ dotnet new classlib --framework netstandard2.0 --output ./src/Demo.App
  * $ dotnet sln add ./src/Demo.App/Demo.App.csproj

  The following assembly will contain repository and adapter implementations required to support the business domain.

  * $ mkdir ./src/Demo.Infra
  * $ dotnet new classlib --framework netstandard2.0 --output ./src/Demo.Infra
  * $ dotnet sln add ./src/Demo.Infra/Demo.Infra.csproj
  
2.  To each of the above newly created projects, add the following nuget references:

    * $ dotnet add ./src/Demo.Api/Demo.Api.csproj package NetFusion.Common
    * $ dotnet add ./src/Demo.Api/Demo.Api.csproj package NetFusion.Base
    * $ dotnet add ./src/Demo.Api/Demo.Api.csproj package NetFusion.Bootstrap
    <br />
 
    * $ dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Common
    * $ dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Base
    * $ dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Bootstrap
    <br />

    * $ dotnet add ./src/Demo.Domain/Demo.App.csproj package NetFusion.Common
    * $ dotnet add ./src/Demo.Domain/Demo.App.csproj package NetFusion.Base
    * $ dotnet add ./src/Demo.Domain/Demo.App.csproj package NetFusion.Bootstrap
    <br />

    * $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.Common
    * $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.Base
    * $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.Bootstrap


3. Within the StarterApp directory, containing the solution file, type the following to restore and build the solution:
  * $ dotnet restore
  * $ dotnet build

4. Add the following project references:    

  * WebApiHost --> Api      [can publish commands and return resources]
  * WebApiHost --> Domain   [from received domain entity results]

    $ dotnet add ./src/WebApiHost/WebApiHost.csproj reference ./src/Demo.Api/Demo.Api.csproj  
    $ dotnet add ./src/WebApiHost/WebApiHost.csproj reference ./src/Demo.Domain/Demo.Domain.csproj
  
  * App --> Api             [will translate command]
  * App --> Domain          [into call on domain]
    
    $ dotnet add ./src/Demo.App/Demo.App.csproj reference ./src/Demo.Api/Demo.Api.csproj
    $ dotnet add ./src/Demo.App/Demo.App.csproj reference ./src/Demo.Domain/Demo.Domain.csproj
  
  * Infra --> Domain        [will load domain and make external calls]

    $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj reference ./src/Demo.Domain/Demo.Domain.csproj

  * Api --> Domain          [contains commands with domain entity results]

    $ dotnet add ./src/Demo.Api/Demo.Api.csproj reference ./src/Demo.Domain/Demo.Domain.csproj
  
  Implementation References
  * WebApiHost --> Infra
  * WebApiHost --> App

    $ dotnet add ./src/WebApiHost/WebApiHost.csproj reference ./src/Demo.Infra/Demo.Infra.csproj  
    $ dotnet add ./src/WebApiHost/WebApiHost.csproj reference ./src/Demo.App/Demo.App.csproj  

5. Add a plug-in manifest to each of the newly created projects similar to the following:

```C#
namespace Demo.Api 
{
  public class Manifest : PluginManifestBase,
    IAppComponentPluginManifest
  {
    public string PluginId => "{D9CC0D85-DB91-47A9-8CEB-E4B65791E7D9}";
    public string Name => "Api Application Component";
    public string Description => "The plugin containing the public API.";
  }
}
```

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.Domain 
{
  public class Manifest : PluginManifestBase,
    IAppComponentPluginManifest
  {
    public string PluginId => "{1E394149-3188-4F6C-A310-AF2345695334}";
    public string Name => "Application Domain Model";
    public string Description => "The plugin containing the application model.";
  }
}
```

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.App
{
    public class Manifest : PluginManifestBase,
    IAppComponentPluginManifest
  {
    public string PluginId => "{1E394149-3188-4F6C-A310-AF2114425334}";
    public string Name => "Application Services";
    public string Description => "The plugin containing application services.";
  }
}
```

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.Infrastructure 
{
  public class Manifest : PluginManifestBase,
    IAppComponentPluginManifest
  {
    public string PluginId => "{5EAB03FB-BC2D-4EBB-A6AF-E2690241D413}";
    public string Name => "Infrastructure Application Component";
    public string Description => "The plugin containing the application infrastructure.";
  }
}
```

6. Verify the following line in the bootstrap configuration so the newly added demo projects are scanned for plug-in components:

```C#
var typeResolver = new TypeResolver("WebApiHost","Demo.*");
```

7. The application structure and plug-ins representing the components of the application have been created.  All future plug-in tutorials will be demonstrated by adding code to these components.  A separate tutorial will discuss execution logging but a controller can be added to retrieve a detailed log of how the application is composed.  Add the following controller to the WebApiHost project:

```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;
using NetFusion.Common.Extensions;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class CompositeLogController : Controller
    {
        [HttpGet]
        public string Get()
        {
            return AppContainer.Instance.Log.ToIndentedJson();
        }
    }
}
```

8. Next, execute the following to restore, build, and run the application:
  * Change to the StarterApp directory containing the solution file.
  * $ dotnet restore
  * $ dotnet build
  * $ dotnet run --project ./src/WebHostApi/WebHostApi.csproj

Invoke the composite log controller by executing the following:

  * $ curl http://localhost:5000/api/compositelog > log.json
  * Open a Web browser an navigate to:  http://jsonviewer.stack.hu
  * Copy the contents of the log.json to the input text box.  This will provide a visual representation of how the application has been composed.  As additional core plug-ins are added to implement functionality, this log will show details about each plug-in and its contained modules. 
  
 ![image](./img/core/bootstrap/CompositeLog.png)

___Note:  If you are using Visual Studio for MacOS or Windows, these projects can be created from the user-interface.  This tutorial assumes Visual Studio Code or other text-editor is being used.___


















