# Settings Overview
Settings are classes containing properties, loaded at runtime, that can be injected into components.  Setting initializer strategies determine how a given settings object is loaded.  

For example, the MongoDB plug-in defines the ***MongoSettings*** class from which application specific database configurations derive.

```C#

/// <summary>
/// Setting uses by the MongoDB client when connecting
/// to the database.
/// </summary>
public abstract class MongoSettings : AppSettings,
    IObjectValidation
{
    /// <summary>
    /// The URL used by the client when connecting to
    /// the database.
    /// </summary>
    [Required(AllowEmptyStrings = false, ErrorMessage = "MongoDB URL Required.")]
    public string MongoUrl { get; set; }

    /// <summary>
    /// User name used to authenticate with the database.
    /// </summary>
    public string UserName { get; set; }

    /// <summary>
    /// Password used to authenticate with the database.
    /// </summary>
    public string Password { get; set; }

    /// <summary>
    /// The database used to authenticate.
    /// </summary>
    public string AuthDatabaseName { get; set; }

    /// <summary>
    /// The database to connect.
    /// </summary>
    public string DatabaseName { get; set; }
}
```

The following is a derived database settings class containing a database's specific properties.

```C#

  public class InvoiceDb : MongoSettings
  {
    public InvoiceDb()
    {
      this.IsInitializationRequired = false;
      this.MongoUrl = "mongodb://localhost:27017";
      this.DatabaseName = "Invoicing";
    }
  }
```

Using the ***InvoiceDb*** settings class above, the settings are loaded when the client injects the following for the first time into a component:


```C#
  SomeConstructor (IMongoDbClient<InvoiceDb> invoiceDb) { ... }
```
The following sections will also show how to store these settings external to the application.

# Setup
The core application settings implementation can be installed using the following Nuget package:

![image](./img/settings/Nuget-NetFusion.Settings.png)

Application specific settings are defined as follows:

1. Define an ***AppSettings*** derived class specifying the setting's properties (InvoiceDb).

2. Access the settings by injecting them into a component.

```C#
  public SomeConstructor (IMongoDbClient<InvoiceDb> invoiceDb)
  {
 
  }
```

If you look at the return settings variable in the debugger, you will see that it has the values specified in code.  The values specified in code are used when  ___IsInitializationRequired___ is False and no ***IAppSettingsInitializer*** strategy classes  were declared or specified as part of the bootstrap process.  

This is usually not what is intended and setting the ___IsInitializationRequired___ property to True (the default value) will result in an exception being raised if no ***IAppSettingsInitializer*** can be found to initialize the settings.

There are two types of setting initialization strategies:

* ___Setting Sepecific___
: These are initializers that implement the ***IAppSettingsInitializer*** for a specific setting type.  There can be only one setting initializer for a specific setting type.  If more than one is found, an exception will be thrown during the bootstrap process.  Only the application plug-in types are searched for this type of initializer.  The following would be an example:  

``` csharp

  public class TestInitializer : AppSettingsInitializer<TestSettings2>
  {
    protected override IAppSettings OnConfigure(TestSettings2 settings)
    {
      settings.Value1 *= 2;
      settings.Value2 *= 4;
    
      return settings;
    }
  }
```

* ___Generic Initializer___
: This type of settings initializer is implemented as an open-generic type and can be used to load any type of application setting.  Such examples are as follows:

  * ___FileSettingsInitializer___
  : Loads settings from a local file path contained within a JSON document.  This strategy can be used during development to override global team settings.

  * ___MongoSettingsInitializer___
  : Loads from a central MongoDB collection  Each setting is contained within a document.

Generic initializers are configured as follows:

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

The setting initializers are processed as follows:

1.  If there is a settings specific initializer, it will first be executed.
  
2.  if there is no settings specific initializer or existed but could not satisfy the request, the registered open-generic settings initializers are tested.
  
3.  Each open-generic settings initializer is tried and execution stops after finding the first instance that can satisfy the request.
  
4.  If no setting initializers are found that could satisfy the request, the setting's ___IsInitializationRequired___ property is checked.  This value defaults to True so uninitialized settings are not used unintentionally.  If this property is overridden to be False, the object will contain the values set in code.  If the property has the default value of True, an exception is thrown.

A setting initializer must complete one of the following:
* Initialize the passed setting object's properties.
* Return a new initialized setting object instance.
* Return null if the initialization strategy can't satisfy the request.

For the majority of application settings, the values should be stored external to the application so they can be easily maintained.  It is important to note that application settings are not initialized as part of the bootstrap process.  Only the information needed to populate them is determined during the bootstrap process.  

The NetFusion.Settings plug-in scans for all ***IAppSettings*** derived classes and registers them in the dependency injection container as singletons.  Application settings are loaded on demand when requested for the first time and remain in memory.  


## File Settings Initializer
The ***FileSettingsInitializer*** initializes a settings object from a JSON file with the same name as the setting's class.  The file must be contained within a Configs directory located at the root of the project.  The files contained within this directory must have the copy property set so they are copied to the application's execution directory. 

Environment specific files can be located within subdirectories with the name of the corresponding environment.  The environment specific sub directory must be named one of the following:
* Dev
* Test
* Prod

A settings file is resolved as follows:

1. First checks if there is a Configs sub directory matching the computer's name.  If so, a sub directory named after the configured environment is located.  If an environment specific directory is found, it is searched for a file with the same name as the settings class.  If found, the settings class is populated.

2. If not found, the search continues in the parent directory named the same as the computer.

3. If no computer specific file is found, the search continues within the parent Configs directory.

4. The Config directory is searched for a sub directory matching the current configured environment.  If an environment specific directory is found, it is searched for a file named the same as the settings class.  If such a JSON file is found, it will be used.

5. Lastly, the files within the Configs directory are searched for one matching the settings class.  If found, the settings class is populated from the file.

The following is an example:

![image](./img/settings/ConfigFiles.png)

Each configuration file is a JSON document matching the schema of the associated configuration class:
```JSON
{
  "Connections": [
    {
      "BrokerName": "TestBroker",
      "HostName": "cheshire",
      "UserName": "papillon",
      "Password": "bestdog",

      "RpcConsumers": [
        {
          "RequestQueueKey": "ExampleRpcConsumer",
          "RequestQueueName": "RpcMessageQueue",
          "CancelRequestAfterMs": 10000
        }
      ],

      "QueueProperties": [
        {
          "QueueName": "Ford",
          "RouteKeys": [ "Mercury.*.*", "Mazda.Tribute.*" ]
        }
      ]
    }
  ]
} 
```

The settings classes can also contain validation logic that is applied after and instance is created and populated.  The following show an example of an application settings class containing validation:

``` C#
    /// <summary>
    /// Application settings specifying the connections for each broker 
    /// used by the host application.
    /// </summary>
    public class BrokerSettings : AppSettings,
        IObjectValidation
    {
        /// <summary>
        /// List of broker connections populated by host application.
        /// </summary>
        public IEnumerable<BrokerConnection> Connections { get; set; }

        public BrokerSettings()
        {
            this.Connections = new List<BrokerConnection>();
        }

        /// <summary>
        /// The number of milliseconds between attempts to reconnect to the broker.
        public int ConnectionRetryDelayMs { get; set; } = 3000;

        /// <summary>
        /// The number of times a connection attempt should be tried
        /// after waiting for the specified delay.
        /// </summary>
        public int NumConnectionRetries { get; set; } = 10;

        /// <summary>
        /// Validates the configuration object after it's state is loaded.
        /// </summary>
        /// <returns>The result of the validation.</returns>
        public override ObjectValidator ValidateObject()
        {
            var valResult = base.ValidateObject();

            valResult.Guard(this.ConnectionRetryDelayMs > 0, "Connection Retry Delay must be Greater than 0.",  ValidationLevelTypes.Error);
            valResult.Guard(this.NumConnectionRetries > 0, "Number Connection Retries must be Greater than 0.", ValidationLevelTypes.Error);

            if (valResult.IsValid)
            {
                IEnumerable<ObjectValidator> connValResults = this.Connections.Select(c => c.ValidateObject());
                valResult.AddChildValidations(connValResults);
            }

            return valResult;
        }
    }
```

**Next Steps**
* [MongoDB Settings Storage](./Bootstrap-Reference#plug-in-manifests)


