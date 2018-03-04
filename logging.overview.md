Two types of logging can be utilized by a plug-in module:

* __Composite Logging:__ Composite logging is part of the plug-in architecture and allows a plug-in module to provide detailed information about its configuration.  This log is represented as a nested dictionary structure and can be serialized to JSON.  The composite log shows detailed information of how the application container was built from plug-ins.

* __Execution Logging:__ Execution logging allows a plug-in module or its contained components to log messages to the application's log.  NetFusion uses Microsoft's logging extensions as its underlying implementation.  


## Composite Logging
During the bootstrap process, each module can override the _Log_ method to provide detailed information about how the plug-in was initialized.  A dictionary containing string/object pairs is passed to each module to be populated with log information.

After the container is bootstrapped, the composite log can be accessed via the _Log_ property.

```C#
var log = AppContainer.Instance.Log.ToIndentedJson();
```

The returned JSON can be viewed within Visual Studio as follows:
![image](./img/logging/Composite-Log-vs.png)

The following is an example from the MongoDB plug-in that logs the found mapping classes:
```C#
public override void Log(IDictionary<string, object> moduleLog)
{
    moduleLog["entity:mappings"] = Mappings.Select(m => new
    {
        MappingType = m.GetType().AssemblyQualifiedName,
        EntityType = m.EntityType.AssemblyQualifiedName,
        CollectionName = m.CollectionName,
        Descriminator = m.ClassMap.Discriminator,
        KnownTypes = m.ClassMap.KnownTypes.Select( kt => kt.AssemblyQualifiedName)
    }).ToArray();
}
```

## Execution Logging
NetFusion logging is based on the Microsoft logging extensions open-source library.  The library is contained within the Microsoft.Extensions.Logging Nuget package and is the same library utilized by ASP.NET Core.  Specific logging libraries such as Serilog provide extensions used to add log providers to this base logging infrastructure.  NetFusion normalizes the configuration of logging so it can be easily used from both ASP.NET Core and Console application types. 

The host application is responsible for configuring logging and providing a configured instance of ILoggerFactory when configuring the NetFusion application container.  When the NetFusion container is build, the Microsoft logging extension interfaces are added to the application container and can be injected into components to write logs.  Outside of the bootstrap process, NetFusion provides no additional functionality to the core Microsoft logging extensions.

The following shows a typical logging configuration used during the bootstrap process.

```C#
using Autofac.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Container;
using NetFusion.Bootstrap.Configuration;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using Serilog.Events;
using Serilog;
using NetFusion.Logging.Serilog.Enrichers;
using NetFusion.Bootstrap.Plugins;

namespace WebApiHost.Bootstrap
{
    public static class AppContainerSetup
  {
    public static void Bootstrap(IServiceCollection services) 
    {
      var typeResolver = new TypeResolver("WebApiHost", "Demo.*");

      var configuration = CreateConfiguration();
      var loggerFactory = CreateLoggerFactory();

      AppContainer.Create(typeResolver)
        .WithConfig(configInit: (EnvironmentConfig envConfig) => {
          envConfig.UseConfiguration(configuration);
        })
        .WithConfig((LoggerConfig config) => {
          config.UseLoggerFactory(loggerFactory);
          config.LogExceptions = true;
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
      configBuilder.AddDefaultAppSettings();
      configBuilder.AddEnvironmentVariables();
      return configBuilder.Build();
    }

    private static ILoggerFactory CreateLoggerFactory()
    {
      var seqLogLevel = EnvironmentConfig.IsDevelopment ? LogEventLevel.Verbose : LogEventLevel.Error;

      Log.Logger = new LoggerConfiguration()
        .MinimumLevel.Is(seqLogLevel)
        .WriteTo.Seq("http://localhost:5341/")
        .WriteTo.RollingFile("log-{Date}.log")    
        .Enrich.With<NetFusionLogEnricher>()
        .CreateLogger();

      ILoggerFactory loggerFactory = new LoggerFactory();
      loggerFactory.AddDebug(LogLevel.Trace);
      loggerFactory.AddConsole(LogLevel.Trace);

      loggerFactory.AddSerilog();
      return loggerFactory;
    }
  }
}
```

Note that the EnvironmentConfig class can be used to configure logging based on the execution environment.

After logging is configured, it can be utilized by injecting the Microsoft logging extension interfaces into components registered within the dependency-injection container.  The first example shows the ILoggerFactory interface being injected into a controller: 

```C#
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;

namespace ApiHost.Controllers
{
    [Route("api/[controller]")]
    public class CompositeController : Controller
    {
        public CompositeController(ILoggerFactory loggerFactory)
        {
            var logger = loggerFactory.CreateLogger("test");
            logger.LogWarning("Warning Log");
        }
    }
}
```

The next examples shows the ILogger interface being injected into the same controller but specifying a category type:

```C#
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using System.Collections.Generic;

namespace ApiHost.Controllers
{
    [Route("api/[controller]")]
    public class LogTestController : Controller
    {
        public CompositeController(ILogger<Test> logger)
        {
            logger.LogWarning("Warning Log");
        }
    }

    public class Test
    {

    }
}
```

If the host application does not configure a logger factory, the NetFusion application container will create a default log configuration logging all warnings to the debugger console.

The **NetFusion.Logging.Serilog** NuGet package contains a Serilog enricher that adds the following to each log message:
* PluginId
* PluginName
* PluginAssembly
* ContextClrType

This enricher was configured above in the bootstrap code.

__Next Steps__
* [Microsoft.Extensions.Logging](<https://docs.microsoft.com/en-us/aspnet/core/api/microsoft.extensions.logging>)
* [ASP.NET Core Logging](<https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging?tabs=aspnetcore2x>)
* [Configure Serilog](./Logging-Serilog-Summary)