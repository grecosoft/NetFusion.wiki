# Logging - Execution

NetFusion logging is based on the Microsoft logging extensions open-source library.

The host application is responsible for configuring logging and providing a configured instance of *ILoggerFactory* when configuring the *NetFusion* application container.  Outside of the bootstrap process, NetFusion provides no additional functionality to the core *Microsoft* logging extensions.

The following shows the code relevant to configuring logging during the bootstrap process.  Below shows the Program file configuring the *ILoggingBuilder* when the Web host is created:

```C#
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Configuration;

namespace Demo.WebApi
{
    // Initializes the application's configuration and logging then delegates
    // to the Startup class to initialize HTTP pipeline related settings.
    public class Program
    {
        public static void Main(string[] args)
        {
            BuildWebHost(args).Run();
        }

        private static IWebHost BuildWebHost(string[] args)
        {
            var configuration = CreateConfiguration(args);

            return WebHost.CreateDefaultBuilder(args)
                .UseConfiguration(configuration)
                .ConfigureLogging((context, logging) => SetupLogging(logging, configuration))
                .UseStartup<Startup>()
                .Build();
        }

        private static IConfiguration CreateConfiguration(string[] args)
        {
            var builder = new ConfigurationBuilder();
            builder.AddAppSettings();

            if (EnvironmentConfig.IsDevelopment)
            {
                builder.AddCommandLine(args);
            }

            return builder.Build();
        }

        private static void SetupLogging(ILoggingBuilder logging, IConfiguration configuration)
        {
            var minLogLevel = GetMinLogLevel(configuration);
            logging.ClearProviders();

            if (EnvironmentConfig.IsDevelopment)
            {
                logging.AddDebug().SetMinimumLevel(minLogLevel);
                logging.AddConsole().SetMinimumLevel(minLogLevel);
            }

            // Add additional logger specific to non-development environments.
        }

        // Determines the minimum log level that should be used.  First a configuration value used to specify the 
        // minimum log level is checked.  If present, it will be used.  If not found, the minimum log level based 
        // on the application's execution environment is used.
        private static LogLevel GetMinLogLevel(IConfiguration configuration)
        {
            return configuration.GetValue<LogLevel?>("Logging:MinLogLevel")
                   ?? EnvironmentConfig.EnvironmentMinLogLevel;
        }
    }
}
```

The following shows the *ILoggerFactory* instance be passed to *CreateAppBuilder* method so it can be used by the *NetFusion* application container:

```C#
namespace Demo.WebApi
{
    // Configures the HTTP request pipeline and bootstraps the NetFusion 
    // application container.
    public class Startup
    {
        private readonly IConfiguration _configuration;
        private readonly ILoggerFactory _loggerFactory;

        public Startup(IConfiguration configuration, ILoggerFactory loggerFactory)
        {
            _configuration = configuration ?? throw new ArgumentNullException(nameof(configuration));
            _loggerFactory = loggerFactory ?? throw new ArgumentNullException(nameof(loggerFactory)); 
        }

        public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            // Support REST/HAL based API responses.
            services.AddMvc(options => {

            });

            // Create and NetFusion application container based on Microsoft's abstractions:
            var builtContainer = CreateAppContainer(services, _configuration, _loggerFactory);

            // Start all modules in the application container and return created service-provider.
            // If an open-source DI container is needed, this is where it would be populated and returned.
            builtContainer.Start();
            return builtContainer.ServiceProvider;
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            IApplicationLifetime applicationLifetime)
        {
            // This registers a method to be called when the Web Application is stopped.
            // In this case, we want to delegate to the NetFusion AppContainer so it can
            // safely stopped.
            applicationLifetime.ApplicationStopping.Register(OnShutdown);

            app.UseMvc();
        }

        // Creates a NetFusion application container used to populate the service-collection 
        // for a set of discovered plug-ins.
        private IBuiltContainer CreateAppContainer(IServiceCollection services, IConfiguration configuration, ILoggerFactory loggerFactory)
        {
            // Creates an instance of a type resolver that will look for plug-ins within 
            // the assemblies matching the passed patterns.
            var typeResolver = new TypeResolver(
                "Demo.WebApi",
                "Demo.*");

            return services.CreateAppBuilder(configuration, loggerFactory, typeResolver)
                .Bootstrap(c => {

                })
                .Build();
        }

        private static void OnShutdown()
        {
            AppContainer.Instance.Dispose();
        }
    }
}
```


The *CreateAppBuilder* extension method of *IServiceCollection* takes a configured *ILoggerFactory* as a parameter.  *NetFusion* provides only simple and optional assistance when configuring logging.  The following optional extensions are provided:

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

The last area where *NetFusion* provides logging assistance is when log messages need to be written from a plugin module.  Within a plugin module, the *Logger* property on the *Context* references a *ILogger* configured so logs will contain the name of the module.  The following is such an example:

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