Two types of logging can be utilized by a plug-in module:

* __Composite Logging:__ Composite logging is part of the plug-in architecture and allows a plug-in module to provide detailed information about its configuration.  This log is represented as a nested dictionary structure and can be serialized to JSON.  The composite log shows detailed information of how the application container was built from its plug-ins.

* __Execution Logging:__ Execution logging allows a plug-in module or its contained components to log messages to the application's log.  


## Composite Logging
During the bootstrap process, each module can override the _Log_ method to provide detailed information about how the plug-in was initialized.  A dictionary containing string/object pairs is passed to each module that can be populated with log information.

After the container is bootstrapped, the composite log can be accessed via the _Log_ property.

```C#
var log = AppContainer.Instance.Log.ToIndentedJson();
```

The returned JSON can be viewed within Visual Studio as follows:
![image](./img/logging/Composite-Log-vs.png)

The log can also be returned from a WebApi and rendered within the web browser using Angular or similar client framework:
![image](./img/logging/Composite-Log-ng.png)

The following is an example from the MongoDB plug-in that logs the found mapping classes:
```C#
public override void Log(IDictionary<string, object> moduleLog)
{
    moduleLog["Entity Mappings"] = this.Mappings.Select(m => new
    {
        MappingType = m.GetType().AssemblyQualifiedName,
        EntityType = m.EntityType.AssemblyQualifiedName,
        CollectionName = m.CollectionName,
        Descriminator = m.ClassMap.Discriminator,
        KnownTypes = m.ClassMap.KnownTypes.Select( kt => kt.AssemblyQualifiedName)
    });
}
```

## Execution Logging
NetFusion provides the _IContainerLog_ interface that all plug-in modules and components can use for logging.  This interface decouples any logging from a specific logging library such as Serilog, NLog, or Log4Net.  The host application can specify an implementation that delegates to its logging library of choice.  

Since core plug-ins can be used by multiple applications, it is important that all log messages are made using the _IConainerLog_ interface.  However, for application specific plug-ins a specific logging library can be directly referenced and used to write log messages.

The application host configures a logger implementation by using the _LoggerConfig_ configuration class and calling the _SetLogger_ method as follows:

```C#
 AppContainer.Create("ExampleHost.dll")

  .WithConfig((LoggerConfig config) =>
  {
      config.LogExceptions = true;
      config.SetLogger(new SampleLogger());
  })
  
  .Build()
  .Start();
```
If an _IContainerLog_ implementation is not provided by the host application, an instance of the _NullLogger_ class is used.  The _NullLogger_ is often used when running within LinqPad.

If the _LogExceptions_ property is given a value of _true_(the default value), the application container will log all exceptions before they are raised.  If this property is set to _false_, it is the responsibility of the host application to log the exceptions.  

__Next Steps__
* [Configure Serilog](./Logging-Serilog-Summary)
