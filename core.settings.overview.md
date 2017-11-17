# Settings - Overview

## Overview
Settings are classes containing properties, loaded at runtime, that can be injected into components.  NetFusion is based on Microsoft's [Configuration Extensions](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration) and provides the following extensions:

* The NetFusion.Settings plug-in discovers all __IAppSettings__ class definitions representing application settings from all plug-ins.  The settings plug-in also registers the setting classes in the dependency-injection container and loads them, when injected into dependent components, by delegating to Microsoft's Configuration Extensions.  Components can inject the application setting classes directly into their constructors.
* The NetFusion.Settings plug-in also defines a base class named __AppSettings__ providing a default implementation of __IAppSettings__ from which application specific settings can derive.

The following will illustrate application plug-in settings by discussing the settings class defined by the NetFusion.MongoDB plug-in.

  ![image](./img/core/settings/summary/NetFusion.Settings.png)
  
## Resources
* [Configuration Extensions](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration)

## Settings Class Definition
All application settings are declared by implementing the __IAppSettings__ interface or deriving from the base __AppSettings__ class.  Following is an abbreviated example of the settings class defined by the MongoDB plug-in for storing a given database's settings:

```C#
namespace NetFusion.MongoDB.Configs
{
    /// <summary>
    /// Setting uses by the MongoDB client when connecting
    /// to the database.
    /// </summary>
    [ConfigurationSection("netfusion:plugins:mongoDB")]
    public abstract class MongoSettings : AppSettings
    {
        [Required(AllowEmptyStrings = false, ErrorMessage = "MongoDB URL Required.")]
        public string MongoUrl { get; set; }
        public string UserName { get; set; }
        public string Password { get; set; }
        public string AuthDatabaseName { get; set; }
        public string DatabaseName { get; set; }
    }
}
```
Note the following about the above settings class definition:

* The class derives from __AppSettings__
* The class is decorated with the __ConfigurationSection__ attribute.
* Properties can be decorated with validation attributes.

The __ConfigurationSection__ attribute is not part the Microsoft's Configuration Extensions and is defined by the NetFusion.Settings plug-in.  This attribute is used to specify the location, within the configuration store, from where the configuration should be loaded.  The value specified by the attribute is passed to the __IConfiguration__ ___GetSection___ method defined by Microsoft's configuration implementation.

The __MongoSettings__ class is abstract and concrete implementations are provided by other plug-ins needing to access a MongoDB database.  The following is an example of a derived database settings class:

```C#
namespace Demo.Infrastructure.Repositories
 {
     [ConfigurationSection("starterApp:geographicDB")]
     public class GeographicDB : MongoSettings
     {

     }
 }
```
The plug-in defining the derived database settings class can add additional properties specific to its needs.  When loading an application setting class, NetFusion will validate any properties marked with validation attributes using the default NetFusion validation implementation.  The following provides information on the default validation implementation: [Validation]()  The location strings, specified by the __ConfigurationSection__ attribute, are combined based on the inheritance hierarchy.  For example, the GeographicDB settings would be loaded from the following location:  "netfusion:plugins:mongoDB:starterApp:geographicDB".  Using a JSON configuration store, the setting would be specified as follows:

```JSON
{
  "netfusion": {

    "plugins": {

      "mongoDB": {

        "starterApp": {
          "geographicDB": {
            "MongoUrl": "mongodb://localhost:27017",
            "DatabaseName": "geographic"
          }
        }
      }
    }
  }
}
```

During the bootstrap process, the __AppContainer__ registers the interfaces defined by the Microsoft Configuration Extensions.  This allows Microsoft's Configuration Extensions to be used consistently from both ASP.NET Core and Console applications.  Any of these registered services can be injected and used by application components.  The details of these interfaces and their use are described here [Microsoft's documentation](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration)

```C#
private void RegisterConfigSettings(Autofac.ContainerBuilder builder)
{
    builder.RegisterGeneric(typeof(OptionsManager<>))
    	.As(typeof(IOptions<>)).SingleInstance();
    	
    builder.RegisterGeneric(typeof(OptionsMonitor<>))
    	.As(typeof(IOptionsMonitor<>)).SingleInstance();
    	
    builder.RegisterGeneric(typeof(OptionsSnapshot<>))
    	.As(typeof(IOptionsSnapshot<>)).InstancePerLifetimeScope();
    	
    builder.RegisterInstance(_configuration).As<IConfiguration>();
}
```

NetFusion defines a default configuration that will locate settings from the following JSON files in the specified order:

* appsettings.{machine-name}.json
* appsettings.{environment}.json
* appsettings.json

The host application specifies the application's settings configuration by creating and initializing an instance of Microsoft's __ConfigurationBuilder__ class.  After the __ConfigurationBuilder__ class is initialized, it is used by the NetFusion application container by passing an instance of the __EnvironmentConfig__ plug-in configuration.  The above listed application settings locations can be used by invoking the ___AddDefaultAppSettings()___ method on the __ConfigurationBuilder__ instance as shown below.  If the host application does not need to specify additional settings, the __EnvironmentConfig__ is optional.  If this configuration is not specified, the AppContainer will create a __ConfigurationBuilder__ instance initialized by called the __AddDefaultAppSettings()__ method.  The below example also adds environment variables so they can be accessed as configuration settings.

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

