# Logging - Execution

NetFusion logging is based on the Microsoft logging extensions open-source library.

The host application is responsible for configuring logging and providing a configured instance of *ILoggerFactory* when configuring the *NetFusion* application container.  Outside of the bootstrap process, NetFusion provides no additional functionality to the core *Microsoft* logging extensions.

The following shows the code relevant to configuring logging during the bootstrap process.

```C#
// ...

namespace Demo.WebApi
{
    public class Startup
    {
        private readonly IConfiguration _configuration;
        private readonly ILoggerFactory _loggerFactory;

        public Startup(IConfiguration configuration)
        {
            _configuration = configuration;
            _loggerFactory = CreateLoggerFactory(configuration);
        }

        // ...

        private IBuiltContainer CreateAppContainer(IServiceCollection services,
            IConfiguration configuration,
            ILoggerFactory loggerFactory)
        {
            var typeResolver = new TypeResolver(
                "Demo.WebApi",
                "Demo.*");

            return services
              .CreateAppBuilder(
                  configuration,
                  loggerFactory,
                  typeResolver)
              .Build();
        }

        private static ILoggerFactory CreateLoggerFactory(IConfiguration configuration)
        {
            var minLogLevel = GetMinLogLevel(configuration);
            var loggerFactory = new LoggerFactory();

            if (EnvironmentConfig.IsDevelopment)
            {
                loggerFactory
                    .AddDebug(minLogLevel)
                    .AddConsole(minLogLevel);
            }
            else // PRODUCTION and STAGING/TEST
            {

            }

            return loggerFactory;
        }

        private static LogLevel GetMinLogLevel(IConfiguration configuration)
        {
            return configuration.GetValue<LogLevel?>("Logging:MinLogLevel")
                   ?? EnvironmentConfig.EnvironmentMinLogLevel;
        }
    }
}
```

The *CreateAppBuilder* extension method of *IServiceCollection* takes a configured *ILoggerFactory* as a parameter.  The logger factory can be configured to best suit the needs of your application.  There is where open-source loggers supporting *Microsoft* logging extensions can also be configured.  *NetFusion* provides only simple and optional assistance when configuring logging.  The following optional extensions are provided:

* The *EnvironmentConfig* has a property named *EnvironmentMinLogLevel* returns a log level based on the application's current configured environment as follows:
  * Development: Trace
  * Test: Debug
  * Production: Warning

After logging is configured, it can be utilized by injecting the *Microsoft's* logging interfaces into components registered within the Service Collection.  The first example shows the *ILoggerFactory* interface being injected into a controller:

1. Create test controller:
* $ > ./src/Demo.WebApi/Controllers/FactoryLogController.cs
* $ nano ./src/Demo.WebApi/Controllers/FactoryLogController.cs

```C#
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    public class FactoryLogController : Controller
    {
        private readonly ILogger _logger;

        public FactoryLogController(ILoggerFactory loggerFactory)
        {
            _logger = loggerFactory.CreateLogger("test");
        }

        [HttpGet("test")]
        public IActionResult TestLog()
        {
            _logger.LogWarning("Warning Log");
            return Ok();
        }
    }
}
```

2. Create another controller:
* $ > ./src/Demo.WebApi/Controllers/LoggerController.cs
* $ nano ./src/Demo.WebApi/Controllers/LoggerController.cs

The next example shows the *ILogger* interface being injected into the controller but specifying a category type used to tag the log messages:

```C#
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    public class LoggerController : Controller
    {
        private readonly ILogger _logger;

        public LoggerController(ILogger<Test> logger)
        {
            _logger = logger;
        }

        [HttpGet("test")]
        public IActionResult TestLog()
        {
            _logger.LogWarning("Warning Log");
            return Ok();
        }
    }

    public class Test
    {

    }
}
```

3.Test the logging by running the Web application and executing the corresponding URLs.  Since logging is configured to log to the console, you will see the logs on the console used to run the application:

* $ dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj --environment "Development"

```bash
curl http://localhost:5000/api/factorylog/test \
--request GET \
-w "\n"
```

```bash
curl http://localhost:5000/api/logger/test \
--request GET \
-w "\n"
```

![IMAGE](./img/logging/execution.console.output1.png)

![IMAGE](./img/logging/execution.console.output2.png)

The last area where *NetFusion* provides logging assistence is when log messages need to be written from a plugin module.  Within a plugin module, the *Logger* property on the *Context* references a *ILogger* configured so logs will contain the name of the module.  The following is such an example:

1. Create a new plugin module named *TestModuleLogging* as follows:

* $ > ./src/Demo.Infra/TestModuleLogging.cs
* $ nano ./src/Demo.Infra/TestModuleLogging.cs

```C#
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra
{
    public class TestModuleLogging : PluginModule
    {
        public override void Initialize()
        {
            Context.Logger.LogWarning("Warning from Plugin Module");

            var namedLogger = Context.LoggerFactory
                .CreateLogger("NetFusion Examples");

            namedLogger.LogError("Just an example.");
        }
    }
}
```

2 .Again, run the application and the log will be written to the console output window when the module is bootstrapped"

* $ dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj --environment "Development"

![IMAGE](./img/logging/execution.console.output3.png)