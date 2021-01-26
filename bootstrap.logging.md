# Bootstrap Logging Configuration

| NuGet Package | NetFusion.Serilog                                            |
| ------------- | ------------------------------------------------------------ |
| Types         | SerilogExtendedLogger                                        |
| Sample Code   | NetFusion-Examples/Examples/Source/Bootstrap<br />NetFusion-Examples/Examples/Setup |

```bash
dotnet add package NetFusion.Serilog
```

Before adding modules, Serilog will next be added so the structured logs can be easily viewed within SEQ.  Following will be completed:

* Install the needed packages into the WebApiHost project.
* Replace the *NullExtendedLogger* with *SerilogExtendedLogger*,
* Add Serilog to *IApplicationBuilder* within the Startup class.
* Configured Serilog and SEQ within the Program class.
* Start the SEQ logging service.

## Configuration

Execute the following to add the the required *NuGet* packages to the *WebApiHost* project:

```bash
dotnet add ./WebApiHost/WebApiHost.csproj package Serilog.AspNetCore
dotnet add ./WebApiHost/WebApiHost.csproj package NetFusion.Serilog
dotnet add ./WebApiHost/WebApiHost.csproj package Serilog.Sinks.ColoredConsole
dotnet add ./WebApiHost/WebApiHost.csproj package Serilog.Sinks.Seq
```

Within the Startup class, replace NullExtendedLogger with SerilogExtendedLogger and add Serilog to *IApplicationBuilder*:

```bash
nano ./WebApiHost/Startup.cs
```

The following only shows the changes made:

```C#
public void ConfigureServices(IServiceCollection services)
{
    services.CompositeContainer(Configuration, new SerilogExtendedLogger())

        // Register Additional Plugins Here:

        .AddPlugin<CorePlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddControllers();
}

...
  
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    app.UseSerilogRequestLogging();
}
```

Next, configure Serilog and SEQ within the *Program* class as follows:

```bash
nano ./WebApiHost/Program.cs
```

The following shows the updated *Program* class with Serilog and SEQ configured:

```C#
using System;
using System.Diagnostics;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using NetFusion.Serilog;
using Serilog;
using Serilog.Events;
using WebApiHost.Plugin;

namespace WebApiHost
{
    public class Program
    {
        public static async Task Main(string[] args)
        {
            IHost webHost = BuildWebHost(args);
            
            var compositeApp = webHost.Services.GetRequiredService<ICompositeApp>();
            var lifetime = webHost.Services.GetRequiredService<IHostApplicationLifetime>();

            lifetime.ApplicationStopping.Register(() =>
            {
                compositeApp.Stop();
                Log.CloseAndFlush();
            });
                  
            await compositeApp.StartAsync();
            await webHost.RunAsync();    
        }

        private static IHost BuildWebHost(string[] args) 
        {
            return Host.CreateDefaultBuilder(args)
                .ConfigureAppConfiguration(SetupConfiguration)
                .ConfigureLogging(SetupLogging)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                })
                .UseSerilog()
                .Build();
        }

        private static void SetupConfiguration(HostBuilderContext context, 
            IConfigurationBuilder builder)
        {
            
        }
        
        private static void SetupLogging(HostBuilderContext context, 
            ILoggingBuilder builder)
        {
            var seqUrl = context.Configuration.GetValue<string>("logging:seqUrl");

            // Send any Serilog configuration issue logs to console.
            Serilog.Debugging.SelfLog.Enable(msg => Debug.WriteLine(msg));
            Serilog.Debugging.SelfLog.Enable(Console.Error);

            var logConfig = new LoggerConfiguration()
                .MinimumLevel.Debug()
                .MinimumLevel.Override("Microsoft.AspNetCore", LogEventLevel.Warning)

                .Enrich.FromLogContext()
                .Enrich.WithCorrelationId()
                .Enrich.WithHostIdentity(WebApiPlugin.HostId, WebApiPlugin.HostName);

            logConfig.WriteTo.ColoredConsole();

            if (! string.IsNullOrEmpty(seqUrl))
            {
                logConfig.WriteTo.Seq(seqUrl);
            }
            
            Log.Logger = logConfig.CreateLogger();
        }
    }
}
```

Lastly, add the following configuration to the *appsettings.json* file:

```bash
nano ./WebApiHost/appsettings.json
```

```json
{
  "logging": {
    "seqUrl": "http://localhost:5351"
  }
}
```

## Notes

The following was added to the Program class:

* *SetupLogging* method configures *Serilog* and specifies logs should be written to SEQ and the Console.
* When the service is shutting down, the *CloseAndFlush* method is invoked.
* Within the *BuildWebHost* method, *UseSerilog* method was called on *IWebHostBuilder*.
* The URL to the SEQ server has been added to the application settings file.

## Starting SEQ

Within the child Setup directory of the cloned NetFusion-Examples repository, run the following to start all the services used by the tutorial examples.  One of the services started will be the SEQ server.

Run the following if using Ubuntu or MacOS:

```bash
cd NetFusion-Examples/Examples/Setup/
./setup-demo-services.sh
```

Otherwise on Windows, type the following:

```bash
cd NetFusion-Examples\Examples\Setup
setup-demo-services.cmd
```

Once started, enter the following URL into a browser:

http://localhost:8051/

Run the WebApiHost project again and reload the browser to view the written bootstrap logs:

```bash
cd WebApiHost/
dotnet run
```

![IMAGE](./img/composite-app/plugin-seq-log.png)

In comparison to the temporary *NullExtendedLogger* used in the last section, the structured event logs are easy to read when written to SEQ and can be searched on specific event properties.  When modules are added in the next section, the above plug-in logs will show details written by each module.

## Next Steps

At this point, we have completed the following:

* Created an ordinary WebApi project.
* Added the needed NetFusion bootstrap NuGets
* Added files to each project indicating that the assembly is a Plug-in.
* Added code to the Startup class specifying the Plug-ins to use for building the composite-application.
* Added code to the Main method of Program to start/stop the built composite-application.
* Configured Serilog and SEQ

The last step, discussed in the next topic, is to add Modules to each Plug-in to execute code as each Plug-in is bootstrapped.

