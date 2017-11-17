# Logging - Serilog Integration

NetFusion provides a plug-in for Serilog containing an implementation of the _IContainerLogger_ interface to write logs.  This plug-in can be installed using the following Nuget package:

![image](./img/serilog/Nuget-NetFusion.Logging.Serilog.png)

This example also uses Seq and can be installed using the following Nuget package:
* Serilog.Sinks.Seq

Using the Serilog.Sinks.Seq Nuget package also requires installing the Seq Server and can be downloaded here: <a href="https://getseq.net/Download">Seq Download</a>

This example is also configuring additional Serilog-Enrichers contained within the following Nuget packages:

* Serilog.Enrichers.Environment
* Serilog.Enrichers.Process
* Serilog.Enrichers.Thread

The following shows an application host configured to use Serilog and Seq:

```C#
protected void Application_Start()
{
    // Create logger:
    ILogger logger = CreateLogger();

    AppContainer.Create("ExampleHost.dll")

        .WithConfig((LoggerConfig config) =>
        {
            config.LogExceptions = true;
            config.SetLogger(new SerilogPluginLogger(logger));
        })

        .WithConfig((AutofacRegistrationConfig config) =>
        {
            config.Build = builder =>
            {
                // Add any components created during startup.
                builder.RegisterLogger(logger);
            };
        })
        .Build()
        .Start();
}

public void Application_End()
{
    AppContainer.Instance.Dispose();
}

private ILogger CreateLogger()
{
    var logConfig = new LoggerConfiguration()
        .WriteTo.Seq("http://localhost:5341");

    logConfig
        .Enrich.With<PluginEnricher>()
        .Enrich.WithProcessId()
        .Enrich.WithThreadId()
        .Enrich.WithMachineName()
        .Enrich.WithEnvironmentUserName()
        .Enrich.WithThreadId();

    logConfig.MinimumLevel.Verbose();
    return logConfig.CreateLogger();
}
```

The NetFusion.Serilog plug-in also contains a custom Serilog-Enricher named _PluginEnricher_ that is being added in the above configuration.  When this enricher is specified, the following plug-in properties will be added to each log:
* PluginId
* PluginName
* PluginAssembly
* ContextClrType

The above plug-in properties will be logged for all log entries made using a logger with a context based on a plug-in type.  The following shows an example service component using a logger with a specified context to write a log message:
```C#
public class TestService : ITestService
{
    private readonly IContainerLogger _logger;

    public TestService(IContainerLogger logger)
    {
        _logger = logger.ForContext<TestService>();
    }

    public string GetMessage(string request)
    {
        _logger.Debug("TEST");
        return request + " World!";
    }
}
```

The following shows the log message from the above example in Seq:
![image](./img/serilog/Seq-LogEntry.png)