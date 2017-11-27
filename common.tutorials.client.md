# .NET Core Console Client

The following will create a .NET Core console application with a bootstrapped NetFusion **AppContainer** used by the quick-starts and tutorials.

## Setup
The below examples will be illustrate using a .NET Core console client.  Create the client as follows:

* Navigate to the StarterApp tutorial directory.
* $ mkdir ./src/Demo.Client
* $ dotnet new console --output ./src/Demo.Client --name Demo.Client
* $ dotnet sln add ./src/Demo.Client/Demo.Client.csproj
* $ > ./src/DemoClient/appsetting.json

Add the following NuGet packages to the Demo.Client project:
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package Autofac.Extensions.DependencyInjection
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package Microsoft.Extensions.Configuration
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package Microsoft.Extensions.Logging
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package Microsoft.Extensions.Logging.Console
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package NetFusion.Bootstrap
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package NetFusion.Common

Create a class to bootstrap the NetFusion **AppContainer** as follows:

* $ mkdir ./src/Demo.Client/Bootstrap
* $ > ./src/Demo.Client/Bootstrap/AppContainerSetup.cs
* $ nano ./src/Demo.Client/Bootstrap/AppContainerSetup.cs

```C#
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Configuration;
using NetFusion.Bootstrap.Container;
using NetFusion.Bootstrap.Plugins;

namespace WebApiHost.Bootstrap
{
    public static class AppContainerSetup
  {
    public static void Bootstrap() 
    {
      var typeResolver = new TypeResolver("Demo.Client");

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
      ILoggerFactory loggerFactory = new LoggerFactory();
      loggerFactory.AddDebug(LogLevel.Trace);
      loggerFactory.AddConsole(LogLevel.Trace);

      return loggerFactory;
    }
  }
}
```
Next, alter the Program.cs file to be as follows:

* $ nano ./src/Demo.Client/Program.cs

```C$
using WebApiHost.Bootstrap;

namespace Demo.Client
{
    class Program
    {
        static void Main(string[] args)
        {
            AppContainerSetup.Bootstrap();
        }
    }
}
```

Restore and Build
* $ dotnet restore
* $ dotnet run --project ./src/Demo.Client/Demo.Client.csproj

If the NetFusion Application JSON Log is written to the console and the application exits, it has been correctly configured.