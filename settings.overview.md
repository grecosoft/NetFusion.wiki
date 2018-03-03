# Settings - Overview

## Overview
Settings are classes containing properties, loaded at runtime, that can be injected into components.  NetFusion is based on Microsoft's [Configuration Extensions](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration) and provides the following extensions:

* The NetFusion.Settings plug-in discovers all __IAppSettings__ class definitions representing application settings from all plug-ins.  The settings plug-in also registers the setting classes in the dependency-injection container and loads them, when injected into dependent components, by delegating to Microsoft's Configuration Extensions.  Components can inject the application setting classes directly into their constructors.
* The NetFusion.Settings plug-in also defines a base class named __AppSettings__ providing a default implementation of __IAppSettings__ from which application specific settings can derive.

The completed example source can be found [here](https://github.com/grecosoft/NetFusion-Tools/tree/master/Examples/Settings/Bootstrap)

## Quick-Start
This example will define an application settings class that is loaded from the application's configuration file.

Add the NetFusion.Settings nuget package to the DemoApp project:

1. **Added Nuget Package**

    * $ cd StarterApp
    * $ dotnet add src/Demo.App/Demo.App.csproj package NetFusion.Settings

2. **Define Settings/Configuration Class**

This is the class that will be populated by Microsoft's Configuration Extensions.

    * $ mkdir src/Demo.App/Configs
    * $ > src/Demo.App/Configs/ApplicationInfo.cs
    * nano src/Demo.App/Configs/ApplicationInfo.cs

```C#
using NetFusion.Settings;

namespace Demo.App.Configs
{
  [ConfigurationSection("application:information")]
  public class ApplicationInfo : AppSettings
  {
      public string AppName { get; set; }
      public string AppDesc { get; set; }
      public int[] Ranges { get; set; }
      public string StateListUrl { get; set; }
  }
}
```

3.  **Update Container Configuration**

    Verify that the following is specified within the __AppContainer__ bootstrap code.  This configures the __AppContainer__ to use a set of default conventions by calling the ___AddDefaultAppSettings___ extension method defined for the ___ConfigurationBuilder___ class.  The configuration is not required to call this extension method and can provide its own custom configuration.  See the NetFusion Settings Overview documentation for these conventions.  One convention is a file named appsettings.json will be searched to load an application settings.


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
      configBuilder.AddDefaultAppSettings();    // Call extension method.
      configBuilder.AddEnvironmentVariables();
      return configBuilder.Build();
    }
  }
}
```

4. **Create Configuration Settings File**

    If not already present, create a configuration file named settings.json with the root WebApiHost directory.  Add the following to this settings.json file:

    * $ nano src/WebApiHost/appsettings.json

```JSON
{
  "application": {
    "information": {
      "appName": "Demo Application",
      "appDesc": "Example showing to utilize NetFusion",
      "ranges": [ 10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130 ],
      "stateListUrl": "https://gist.githubusercontent.com/mshafrir/2646763/raw/8b0dbb93521f5d6889502305335104218454c2bf/states_hash.json"
    }
  }
}
```

5.  **Create Class to Inject Settings**

    Define a component into which the settings can be injected.  For this tutorial, the settings will be injected into a Web Api controller.  Add the following controller to the _WebApiHost_ project:

    * $ > src/WebApiHost/Controllers/SettingsController.cs
    * $ nano src/WebApiHost/Controllers/SettingsController.cs


```C#
using Microsoft.AspNetCore.Mvc;
using Demo.App.Configs;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class SettingsController : Controller
    {
        private ApplicationInfo AppInfo { get; }

        public SettingsController(ApplicationInfo appInfo)
        {
            this.AppInfo = appInfo;
        }

        [HttpGet("app/info")]
        public ApplicationInfo GetAppInfo()
        {
          return this.AppInfo;
        }
    }
}
```

6.  **Restore and Run to Verify**
    * $ dotnet restore
    * $ cd ./src/WebApiHost
    * $ dotnet run 
    * $ curl http://localhost:5000/api/settings/app/info


![IMAGE](./img/settings/RequestForSettings.png)

