## Overview
The bootstrap process builds an application container composed from plug-in components.  
A plug-is consists of classes based on a given set of conventions.  These convention based classes are instantiated during the bootstrap process and used to initialize the application container.


Plug-ins are .NET assemblies identified by containing a manifest definition.  Plug-in module implementations, invoked during the bootstrap process, are responsible for initializing a plug-in's functionality.

The end result of the bootstrap process is a constructed Autofac dependency-injection container that can be used by the host application.

## Setup
The minimal bootstrap configuration for an application hose follows:
* Add the following core Nuget packages to the host project:
  
  ![image](./img/bootstrap/Nuget-NetFusion.Bootstrap.png)
  ![image](./img/bootstrap/Nuget-NetFusion.Settings.png)

* This example host is a WebApi application and can optionally utilize the NetFusion.WebApi plug-in functionality by installed the following Nuget package:

  ![image](./img/bootstrap/Nuget-NetFusion.WebApi.png)
  
* Add the following bootstrap code to startup of the WebApi application:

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

The application container must consist of one and only one application-host manifest.  If the application is executed, the following exception will result:

![image](./img/bootstrap/Error-MissingHostManifest.png)

* Create a plug-in host manifest to identify the host application assembly:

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

After adding the host manifest definition, the application will now bootstrap without error.  At this point, the WebApi host has an initialized NetFusion container.  However, host specific initialization code has not been invoked by the bootstrap process. A plug-in assembly, such as the application host, has initialization code executed during the bootstrap process by defining one or more plug-in modules.