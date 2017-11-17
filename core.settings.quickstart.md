# Settings - Quick-Start
This tutorial will define an application settings class that is loaded from the application's configuration file.

Depending on the scope of an application settings class, it can either be defined within a domain or infrastructure component.  This example will define the application settings class within the domain component.  For demonstration purposes, the application setting will be returned directly from a Web Api controller.

1. Add the following NuGet package to the Demo.Domain project by typing the following or adding it from the development environment of choice.

* Change the current directory to the StarterApp tutorial directory.
* $ dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Settings

2.  Define a class containing the properties associated with the application settings.  This tutorial will use the following class definition added to a _Configs_ directory of the _Demo.Domain_ project.

```C#
using NetFusion.Settings;

namespace Demo.Domain.Configs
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

Verify that the following is specified within the __AppContainer__ bootstrap code.  This configures the __AppContainer__ to use a set of default conventions.  See the NetFusion Settings Overview documentation for these conventions.  One convention is a file named appsettings.json will be searched to load an application settings.

```C#
using Autofac.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Configuration;
using NetFusion.Bootstrap.Container;

namespace ApiHost.Bootstrap
{
    public static class AppContainerSetup
    {
        public static void Bootstrap(IServiceCollection services)
        {
            var typeResolver = new TypeResolver("ApiHost", "Listing.*");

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

3.  Add a file named _appsettings.json_ to the root directory of the _WebApiHost_ project.  

4.  Add the following content to the file:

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

Any of the interfaces defined by Microsoft's configuration extensions can be injected into a component and used to load the application settings class. However, the NetFusion Settings plug-in extends this base implementation and will directly register all derived __IAppSettings__ classes within the container.  This allows the settings class to be injected directly into components.  When the settings are loaded, the location within the settings store is needed.  This is a colon separated value specifying a path.  The __ConfigurationSection__ attribute is used to specify the location directly on the application settings class.

5.  Verify that the __ConfigurationSection__ attribute is specified on the __ApplicationInfo__ settings class:
	* [ConfigurationSection("application:information")]

6. Lastly, define a component into which the settings can be injected.  For this tutorial, the settings will be injected into a Web Api controller.  Add the following controller to the _WebApiHost_ project:

```C#
using Microsoft.AspNetCore.Mvc;
using Demo.Domain.Configs;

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

7.  Start the web application and test the settings configuration by typing the following within the StarterApp directory:
    * $ dotnet restore
    * $ dotnet run --project ./src/WebApiHost/WebApiHost.csproj
	* $ curl http://localhost:5000/api/settings/app/info