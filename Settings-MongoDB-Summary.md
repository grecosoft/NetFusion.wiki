# MongoDB Setting Overview
The NetFusion.Settings.MongoDB assembly provides an implementation of an application settings initializer that will load settings stored in MongoDB.  The ___MongoSettingsInitializer___ can be used along with the ___FileSettingsInitializer___ so developers can override global settings stored in MongoDB.  For this scenario, the ___FileSettingsInitializer___ must be registered before the ___MongoSettingsInitializer___ during setup.

##Setup
Install the following NetFusion plugin:

![image](./img/settings-mongo/Nuget-NetFusion.Settings.MongoDB.png)

```C#
  
 AppContainer.Create("RefArch.*.dll")
    .WithConfigSection("netFusion", "mongoAppSettings")
    
    // Configure Settings Plug-in.  This tells the plug-in where to look for
    // injected application settings.
    .WithConfig((NetFusionConfig config) => {
    
        config.AddSettingsInitializer(
            typeof(FileSettingsInitializer<>),
            typeof(MongoSettingsInitializer<>));
    })
    .Build()
    .Start();


```

The configuration also needs to specify the MongoDB server and collection where the settings are located.  If this is not specified, the following default settings are used:

```C#
/// <summary>
/// Class containing the settings used to load applications settings
/// from MongoDB.
/// </summary>
public class MongoAppSettingsConfig : IContainerConfig
{
    public string MongoUrl { get; set; } = "mongodb://localhost:27017";
    public string DatabaseName { get; set; } = "NetFusion";
    public string CollectionName { get; set; } = "NetFusion.AppSettings";
}
```

The above settings can also be specified within the application's configuration file as follows:

```XML

<configuration>
  <configSections>
    <section name="netFusion" type="NetFusion.Settings.Configs.NetFusionConfigSection, NetFusion.Settings" />
    <section name="mongoAppSettings" type="NetFusion.Settings.MongoDB.Configs.MongoAppSettingsConfigSection, NetFusion.Settings.MongoDB" />
  </configSections>

  <netFusion>
    <hostConfig environment="Development" />
  </netFusion>

  <mongoAppSettings>
    <settingsStore mongoUrl="mongodb://localhost:27017" databaseName="NetFusion" collectionName="NetFusion.AppSettings" />
  </mongoAppSettings>
</configuration>
```

Any or all of the settings can be specified within the application's configuration file.  For any settings not specified, the default values specified in code for the ___MongoAppSettingsConfig___ class are used.  Note that the configuration section is added to the container using the ___WithConfigSection___ container configuration method.

Each setting class is stored as a document in MongoDB.  To define a new settings class to be stored in MongoDB, only the class needs to be declared.  This plug-in's module automatically handles configuring the needed MongoDB client mappings and known types.  The following is an example of a settings class document in MongoDB.  Note that settings can be associated with an optional environment and computer.  If no environment is specified, the settings apply to all environments.

![image](./img/settings-mongo/Mongo-ConfigSettings.png)