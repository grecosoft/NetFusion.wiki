# Bootstrap - Overview

The bootstrap process builds an application container composed of plug-in components.  
A plug-in is an assembly with a plug-in manifest definition containing classes based on a given set of conventions.  These convention based classes are instantiated during the bootstrap process and used to initialize the application container.  For a detailed description of the bootstrap process and the convention based classes, view the [reference](./core.bootstrap.reference) section.

The end result of the bootstrap process is a constructed Autofac dependency-injection container that can be used by the host application.

  ![image](./img/core/bootstrap/summary/NetFusion.Bootstrap.png)

## Setup
The following is the minimal bootstrap configuration for an application host.  An application host will usually be a ASP.NET Core WebApi service or console application executable.
* Add the following Nuget packages to the host project:
  
* NetFusion.Bootstrap
* Autofac.Extensions.DependencyInjection

1. Create a file named AppContainerSetup to contain the AppContainer bootstrap code.  The code in this class definition will be called from the web application's Startup class.

```C#
using Autofac.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Configuration;
using NetFusion.Bootstrap.Container;

namespace WebApiHost.Bootstrap
{
    public static class AppContainerSetup
    {
        public static void Bootstrap(IServiceCollection services)
        {
            // The type resolver is responsible for providing plug-ins to the AppContainer.
            var typeResolver = new TypeResolver("WebApiHost", "Demo.*");

            var configuration = CreateConfiguration();

            AppContainer.Create(typeResolver)

                .WithConfig((EnvironmentConfig envConfig) => {

                    envConfig.UseConfiguration(configuration);
                })

                .WithConfig((AutofacRegistrationConfig config) =>
                {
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

Note that the above is the minimal bootstrap code for a functioning web application.  Documentation for other plug-ins will add additional plug-in specific configurations when needed.

2. Add the following bootstrap code to the __Startup__ class of the WebApi application:

```C#
using System;
using Autofac.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;

namespace WebApiHost.Bootstrap
{
    public class Startup
    {
        public IConfigurationRoot Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            // Add framework services.
            services.AddMvc();

            AppContainerSetup.Bootstrap(services);
            return new AutofacServiceProvider(AppContainer.Instance.Services);
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, IApplicationLifetime applicationLifetime, ILoggerFactory loggerFactory)
        {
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

The assemblies containing plug-ins must be located within the application host's executable directory.  The constructor of the TypeResolver accepts one or more patterns used to specify which assemblies should be scanned for plug-ins.  Note that a pattern matching any NetFusion associated plug-in is automatically added by the container.

The application container must consist of one and only one application-host manifest.  If the application is executed, the following exception will result:

![image](./img/core/bootstrap/summary/MissingHostManifest.png)

3. Create a manifest to identify the host application:

```C#
using NetFusion.Bootstrap.Manifests;

namespace ExampleHost
{
    public class Manifest : PluginManifestBase,
        IAppHostPluginManifest
    {
        public string PluginId => "{5C491AC3-31AB-44EC-B508-30E1ED2311CE}";
        public string Name => "Sample Web Host";
        public string Description => "Example WebApi host.";
    }
}
```

After adding the host manifest definition, the application will bootstrap without error.  At this point, the WebApi host has an initialized NetFusion container.  However, plug-in specific initialization code has not been invoked by the bootstrap process. A plug-in assembly, such as the application host, defines one or more plug-in modules to have code executed during the bootstrap process.

This example will add a service component that can be injected into a WebApi controller.  Note:  An application host does not have to define a plug-in module if all needed components are defined within other application or core plug-ins.

4. Define an example component as follows:

```C#
public interface ITestService
{
    string GetMessage(string request);
}

public class TestService : ITestService
{
    public string GetMessage(string request)
    {
        return request + " World!";
    }
}
```

5. Create a module that will be invoked when the host plug-in is bootstrapped.  This module will register the service:

```C#
using Autofac;
using ExampleHost.Services;
using NetFusion.Bootstrap.Plugins;

namespace ExampleHost.Modules
{
    public class ServiceModule : PluginModule
    {
        public override void RegisterComponents(ContainerBuilder builder)
        {
            builder.RegisterType<TestService>()
                .As<ITestService>()
                .InstancePerLifetimeScope();
        }
    }
}
```

To validate the module was executed by the bootstrap process, add the following WebApi controller:

```C#
using System.Web.Http;

namespace ExampleHost.Controllers
{
    [RoutePrefix("api/netfusion")]
    public class TestController : ApiController
    {
        private readonly ITestService _testService;

        public TestController(ITestService testService)
        {
            _testService = testService;
        }

        [HttpGet, Route("test/message/{value}")]
        public string GetMessage(string value)
        {
            return _testService.GetMessage(value);
        }
    }
}
```

The Api route can be tested showing that the container has been correctly bootstrapped:

![image](./img/core/bootstrap/summary/TestWebApiCall.png)

<hr />

**Next Steps**

* [Plug-in Manifest Types](./core.bootstrap.Reference#plug-in-manifests)
* [Plug-in Modules](./core.bootstrap.reference#plug-in-modules)
* [Plug-in Configuration](./core.bootstrap.reference#plug-in-configuration)
* [Configure Logging](./core.logging-summary)
* [Configure Settings](./core.settings.Summary)