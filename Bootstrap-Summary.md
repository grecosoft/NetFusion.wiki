## Overview
The bootstrap process builds an application container composed from plug-in components.  
A plug-in is an assembly containing a manifest class definition and contains classes based on a given set of conventions.  These convention based classes are instantiated during the bootstrap process and used to initialize the application container.

The end result of the bootstrap process is a constructed Autofac dependency-injection container that can be used by the host application.

## Setup
The following is the minimal bootstrap configuration for an application host:
* Add the following core Nuget packages to the host project:
  
  ![image](./img/bootstrap/Nuget-NetFusion.Bootstrap.png)
  ![image](./img/bootstrap/Nuget-NetFusion.Settings.png)

* This example host is a WebApi application and can optionally utilize the NetFusion.WebApi plug-in functionality by installing the following Nuget package:

  ![image](./img/bootstrap/Nuget-NetFusion.WebApi.png)
  
* Add the following bootstrap code to the startup of the WebApi application:

```C#
using NetFusion.Bootstrap.Container;
using NetFusion.WebApi.Configs;

namespace ExampleHost
{
    public class WebApiApplication : System.Web.HttpApplication
    {
        protected void Application_Start()
        {
            AppContainer.Create("ExampleHost.dll")

                .WithConfig((GeneralWebApiConfig config) => {

                    config.UseHttpAttributeRoutes = true;
                })
                .Build()
                .Start();
        }

        public void Application_End()
        {
            AppContainer.Instance.Dispose();
        }
    }
}
```

The patters used to search for assemblies representing plug-ins, within the application's execution directory, are passed to the _Create_ method.

The application container must consist of one and only one application-host manifest.  If the application is executed, the following exception will result:

![image](./img/bootstrap/Error-MissingHostManifest.png)

* Create a plug-in host manifest to identify the host application plug-in:

```C#
using NetFusion.Bootstrap.Manifests;

namespace ExampleHost
{
    public class Manifest : PluginManifestBase,
        IAppHostPluginManifest
    {
        public string PluginId => "576b2a97000a7ed1176f1771";
        public string Name => "Sample Web Host";
        public string Description => "Example WebApi host.";
    }
}
```

After adding the host manifest definition, the application will now bootstrap without error.  At this point, the WebApi host has an initialized NetFusion container.  However, plug-in specific initialization code has not been invoked by the bootstrap process. A plug-in assembly, such as the application host, defines one or more plug-in modules to have code executed during the bootstrap process.

This example will add a service component that can be injected into a WebApi controller.  Note:  An application host does not have to define a plug-in module if all the utilized components are defined within other referenced application or core plug-ins.

* Define an example component as follows:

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

* Create a plug-in module that will be invoked when the host plug-in is bootstrapped.  This module will register the service:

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

To test that the module was executed by the bootstrap process, add the following WebApi controller:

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

The Api route can be tested as follows showing that the container has been correctly bootstrapped:
![image](./img/bootstrap/Output-WebApiCall.png)

**Next Steps**
* [Different Manifest Types](./Bootstrap-Reference#plug-in-manifests)
* [Plug-in Modules](./Bootstrap-Reference#plug-in-modules)
* [Plug-in Configuration](./Bootstrap-Reference#plug-in-configuration)
* [Configure Logging](./Logging-Summary)
