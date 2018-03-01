# Bootstrap - Overview

The bootstrap process builds an application container composed of plug-in components.  
A plug-in is an assembly, with a plug-in manifest definition, containing classes based on a given set of conventions.  These convention based classes are instantiated during the bootstrap process and used to initialize the application container.  For a detailed description of the bootstrap process and the convention based classes, view the [reference](./core.bootstrap.reference) section.  The end result of the bootstrap process is a constructed Autofac dependency-injection container that can be used by the host application.

The steps to create a WebApi service using the CLI are provided below.
The [Microservice Template](https://github.com/grecosoft/NetFusion-Tools/tree/master/dotnet/Templates/MicroService) can be installed and executed to create a complete microservice based solution.

## Quick-Start 
Complete the following steps to create a WebApi host and a single application centric plugin using the CLI.  Once completed, Visual Studio Code on Linux, Mac, and Windows can be used for development.  If developing on Windows or a Mac, Visual Studio can be used to complete the below steps from the IDE.

The completed example source can be found [here](https://github.com/grecosoft/NetFusion-Tools/tree/master/Examples/Tutorials/Bootstrap)

1. **Create project structure**

	* $ mkdir StarterApp
	* $ cd StarterApp
	* $ mkdir src
	* $ dotnet new sln
	
2. **Create WebApi Host**

	* $ dotnet new webapi --output ./src/WebApiHost
	* $ dotnet sln add ./src/WebApiHost/WebApiHost.csproj
	
3. **Create one or more Application Components:**

	* $ dotnet new classlib --output ./src/Demo.App
	* $ dotnet sln add ./src/Demo.App/Demo.App.csproj
    * $ dotnet add ./src/WebApiHost/WebApiHost.csproj reference ./src/Demo.App/Demo.App.csproj 

4. **Install NuGet Packages**

	* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.Bootstrap
	* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package Autofac.Extensions.DependencyInjection
	* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Bootstrap
	
5. **Define Host Plug-in Manifests**

    The manifest identifies the assembly as being the host plug-in by deriving from ***IAppHostPluginManifest***

	* $ > ./src/WebApiHost/Manifest.cs
	* $ nano ./src/WebApiHost/Manifest.cs
	
```C#
using NetFusion.Bootstrap.Manifests;

namespace WebApiHost
{
    public class HostManifest : PluginManifestBase,
        IAppHostPluginManifest
    {
        public string PluginId => "C43F7283-4F2D-4F63-A3E5-A53E4FD7861C";
        public string Name => "Example WebApi Host";
        public string Description => "Test WebApi host application.";
    }
}
```
6. **Define Application Component Plug-in Manifests**

     The manifest identifies the assembly as being a Application plug-in by deriving from ***IAppComponentPluginManifest***

	* $ > ./src/Demo.App/Manifest.cs
	* $ nano ./src/Demo.App/Manifest.cs

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.App
{
    public class Manifest : PluginManifestBase,
    IAppComponentPluginManifest
  {
    public string PluginId => "1E394149-3188-4F6C-A310-AF2114425334";
    public string Name => "Application Services";
    public string Description => "The plugin containing application services.";
  }
}
```

7. **Add bootstrap code to host**

    The following code configures and bootstraps the application container.

	* $ mkdir ./src/WebApiHost/Bootstrap
	* $ > ./src/WebApiHost/Bootstrap/AppContainerSetup.cs
	* $ nano ./src/WebApiHost/Bootstrap/AppComponentSetup.cs
	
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

**Notes**
* The above is the minimal bootstrap code for a functioning web application.  Documentation for other plug-ins will add additional plug-in specific configurations when needed.

* The constructor of the TypeResolver accepts one or more patterns used to specify which assemblies should be scanned for plug-ins.  Note that a pattern matching any NetFusion associated plug-in is automatically added by the container.

* The application container must consist of one and only one application-host manifest. 

8. **Call bootstrap configuration**

    * $ > ./src/WebApiHost/Startup.cs
    * $ nano ./src/WebApiHost/Startup.cs

	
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

9. **Viewing Composite Log**
    The following adds a WebApi controller method exposing the structure of the application as a JSON document.
    This document shows the structure of the application composed of plug-ins and provides details for each used plug-in.
    
    * $ > ./src/WebApiHost/Controllers/CompositeLogController.cs
    * $ nano ./src/WebApiHost/Controllers/CompositeLogController.cs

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

10. **Restore and Run to verify**

	* $ dotnet restore
	* $ dotnet run --project ./src/WebApiHost/WebApiHost.csproj

    Open a Web browser and enter the following URL:  http://localhost:5000/api/compositelog
    The following displays the JSON response within Chrome using the JSONView extension:

    ![image](./img/core/bootstrap/CompositeLog.png)


## Additional Example Code

This following will add a service component that can be injected into a WebApi controller.  Note:  An application host does not have to define a plug-in module if all needed components are defined within other application or core plug-ins.

1. **Define an example service Contract**

    * $ mkdir ./src/Demo.App/Services
    * $ > ./src/Demo.App/Services/ITestService.cs
    * $ nano ./src/Demo.App/Services/ITestService.cs

```C#
namespace Demo.App.Services {
    public interface ITestService
    {
        string GetMessage(string request);
    }
}
```

2. **Define Service Implementation**

    * $ > ./src/Demo.App/Services/TestService.cs
    * $ nano ./src/Demo.App/Services/TestService.cs

```C#
namespace Demo.App.Services {
    public class TestService : ITestService
    {
        public string GetMessage(string request)
        {
            return request + " World!";
        }
    }
}
```

3. **Define Plug-in Module**

    An assembly can contain multiple plug-in modules.  Plug-in modules contain the code that is invoked during the bootstrap process.  The following module registers the test service as the DI container is being built.

    * $ > ./src/Demo.App/Services/ServiceModule.cs
    * $ nano ./src/Demo.App/Services/ServiceModule.cs

```C#
using Autofac;
using System.Collections.Generic;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Services
{
    public class ServiceModule : PluginModule
    {
        public override void RegisterComponents(ContainerBuilder builder)
        {
            builder.RegisterType<TestService>()
                .As<ITestService>()
                .InstancePerLifetimeScope();
        }

	public override void Log(IDictionary<string, object> moduleLog) {
		moduleLog["Message"] = "Custom Module Log Message!!";
	}
    }
}
```

4. **Define WebApi Controller**

    To validate the module was executed by the bootstrap process, add the following WebApi controller:

    * $ > ./src/WebApiHost/Controllers/TestController.cs
    * $ nano ./src/WebApiHost/Controllers/TestController.cs

```C#
using Microsoft.AspNetCore.Mvc;
using Demo.App.Services;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class TestController : Controller
    {
        private readonly ITestService _testService;

        public TestController(ITestService testService)
        {
            _testService = testService;
        }

        [HttpGet("message/{value}")]
        public string GetMessage(string value)
        {
            return _testService.GetMessage(value);
        }
    }
}
```

5. **Restore and Run to verify**

	* $ dotnet restore
	* $ dotnet run --project ./src/WebApiHost/WebApiHost.csproj
    * $ curl http://localhost:5000/api/test/message/World

    ![IMAGE](./img/core/bootstrap/SampleWebApiCall.png)

If you view the composite log again will will see the custom message written by the plug-in module and the registered service:
Open a Web browser and enter the following URL:  http://localhost:5000/api/compositelog

![IMAGE](./img/core/bootstrap/CompositeLogWithModule.png)

<hr />

## Next Steps

* [Plug-in Manifest Types](./core.bootstrap.Reference#plug-in-manifests)
* [Plug-in Modules](./core.bootstrap.reference#plug-in-modules)
* [Plug-in Configuration](./core.bootstrap.reference#plug-in-configuration)
* [Configure Logging](./core.logging-summary)
* [Configure Settings](./core.settings.Summary)