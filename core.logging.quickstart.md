# Logging Quick-Start

The following are the steps to utilize logging provided by the NetFusion application container.  The steps for both execution and composite application logging are shown.

## Execution Logging
Complete the following steps, from within the StartApp tutorial application, to configure Microsoft's logging extensions.  This example will also configure the Serilog rolling file logger with the __NetFusionLogEnricher__:

1.  $ dotnet app ./src/WebApiHost/WebApiHost.csproj package Serilog.Extensions.Logging
2.  $ dotnet app ./src/WebApiHost/WebApiHost.csproj package Serilog.Sinks.RollingFile
3.  $ dotnet app ./src/WebApiHost/WebApiHost.csproj package NetFusion.Logging.Serilog

4.  $ nano app ./src/WebApiHost/Bootstrap/AppContainerSetup.cs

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

5.  Add the following WebApi controller to the WebApiHost:
    * $ > ./src/WebApiHost/Controllers/LogTestController.cs
    * $ nano ./src/WebApiHost/Controllers/LogTestController.cs

```C#
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;

namespace ApiHost.Controllers
{
    [Route("api/[controller]")]
    public class LogTestController : Controller
    {
        private ILogger<Test> _logger;

        public LogTestController(ILogger<Test> logger)
        {
            _logger = logger;
        }

        [HttpGet]
        public void WriteLog()
        {
            _logger.LogWarning("Warning Log");
        }
    }

    public class Test
    {

    }
}
```

6.  Run the following from with the StartApp directory to restore and run the WebApi host:
    * $ dotnet restore
    * $ dotnet run --project ./src/WebApiHost/WebApiHost.csproj  

7.  Execute the following to write a test log entry:
    * $ curl http://localhost:5000/LogTest

8.  Verify the following:
    * Logs should be written to the console of the running application.
    * Logs should be written to a file within the application's root directory.
    * If running within Visual Studio Code, you should see the logs written to the output window.
    * Each log entry should have plug-in property log values indicating the plug-in from which they were written.

Note: the NetFusionLogEnricher adds plug-information to each of the written log entries.

If Seq is installed locally on your development computer, the log will also have been written there as follows:

![IMAGE](./img/logging/Serilog.png)


## Composite Application Logging 
There is no configuration required for application composite logging.  __AppContainer__ will log the composite log if verbose level logging is enabled. The following shows returning the application's composite log from a WebApi controller as JSON.  Complete the following:

1.  Add controller to return the composite log:
    * $ ./src/WebApiHost/Controllers/CompositeLogController.cs
    * $ nano ./src/WebApiHost/Controllers/CompositeLogController

```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;
using NetFusion.Common.Extensions;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class CompositeLogController : Controller
    {
        [HttpGet]
        public string Get()
        {
            return AppContainer.Instance.Log.ToIndentedJson();
        }
    }
}
```

2. Run the application:
    * $ dotnet run --project ./src/WebApiHost/WebApiHost.csproj

3.  Verify the results using Curl or web browser:
    * $ curl http://localhost:5000/api/CompositeLog

The following shows the composite log in Chrome using the JSONView extension:
![IMAGE](./img/logging/Composite-Log.png)
