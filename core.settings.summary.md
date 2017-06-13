# Settings - Summary

## Overview
Settings are classes containing properties, loaded at runtime, that can be injected into components.  NetFusion is based on Microsoft's [Configuration Extensions](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration) and provides the following extensions:

* The NetFusion.Settings plug-in discovers all __IAppSettings__ class definitions representing application settings from all plug-ins.  The settings plug-in also registers the setting classes in the dependency-injection container and loads them by delegating to Microsoft's Configuration Extensions.  Components can inject the application setting classes directly into their constructors.
* The NetFusion.Settings plug-in also defines a base class named __AppSettings__ providing a default implementation of __IAppSettings__ from which application specific settings can derive.

The following will illustrate application plug-in settings by discussing the settings class defined by the NetFusion.MongoDB plugin.

  ![image](./img/core/settings/summary/NetFusion.Settings.png)
  
## Resources
* [Configuration Extensions](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration)

## Settings Class Definition
All application settings are declared by implementing the __IAppSettings__ interface or deriving from the base __AppSettings__ class.  Following is an abbreviated example of the settings class defined by the MongoDB plugin for storing a given database settings:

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

The __ConfigurationSection__ attribute is not part the Microsoft's Configuration Extensions and is defined by the NetFusion.Settings plug-in.  This attribute is used to specify the location within the configuration store where the configuration should be loaded.  The value specified by the attribute is passed to the __IConfiguration__ ___GetSection___ method defined by Microsoft's configuration implementation.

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
The plug-in defining the derived database settings class can add additional property values specific to its needs.  When loading an application setting class, NetFusion will validate any properties marked with validation attributes.  The location strings specified by the __ConfigurationSection__ attribute are combined based on the inheritance hierarchy.  For example, the GeographicDB settings would be loaded from the following location:  "netfusion:plugins:mongoDB:starterApp:geographicDB".  Using a JSON configuration store, the setting could be specified as follows:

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

During the bootstrap process, the __AppContainer__ registers the interfaces defined by the Microsoft Configuration Extensions.  Any of these registered services can be injected and used by application components.  The details of these interfaces and their use are described in [Microsoft's documentation](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration)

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

Since the NetFusion can be used by both Web and Console applications, the __AppContainer__ adds the above registrations so they are available to both types of application hosts.  When using the NetFusion __AppContainer__ from within the Web application, the following line of code should not be specified since the __AppContainer__ completes the registration.

```C#
public void ConfigureServices(IServiceCollection services)
{
    // Adds services required for using options.
    services.AddOptions();
 
	// ...
}
```

NetFusion defines a default configuration that will locate settings from the following JSON files in the specified order:

* appsettings.{machine-name}.json
* appsettings.{environment}.json
* appsettings.json

The host application can specify that this default configuration should be used by providing the below __EnvironmentConfig__ container configuration.  The bootstrap code should execute the ___UseDefaultConfiguration()___ as shown below.  If this configuration is not specified, the AppContainer will create an uninitialized __ConfigurationBuilder__ instance.

```C#
public static class AppContainerSetup
{
    public static void Bootstrap(IServiceCollection services)
    {
        var typeResolver = new TypeResolver("WebApiHost","Demo.*");

        AppContainer.Create(typeResolver)

            .WithConfig((EnviromentConfig envConfig) => {

                envConfig.UseDefaultConfiguration();
            })

            .Build()
            .Start();
    }
}
```

The default configuration will also search environment variables when loading application settings.  The host application can disable this by setting the __EnvironmentConfg__ ___AddEnvironmentVariables___ property to false.

