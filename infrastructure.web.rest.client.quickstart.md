# REST/HAL Client - Quick Start

This quick-start shows how to consume REST/HAL based API services from a .NET client.  This is the case when a ASP.NET Core server application needs to call another server's API.  The **NetFusion.Rest.Client** NuGet package can also be used from a .NET Console application as shown below.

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

If the NetFusion Application JSON Log is written to the console and the application exits, it has been correctly configured.  This will be the shell of the application to which the code is added to call a REST API.

## Configuration
Add the following NuGet package to the client needed to make REST/HAL API calls:

* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package NetFusion.Rest.Client
* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package NetFusion.Rest.Config

This tutorial will be invoking the services created in [Quick-Start (Server)](./infrastructure.web.rest.server.quickstart).  The following is the needed application configuration.  Add the following the the *appsettings.json* file:

```JSON
{
  "netfusion": {

    "plugins": {

      "client-factory": {

        "clients": [
          {
            "clientName": "ListingApi",
            "baseAddress": "http://localhost:50412",
            "entryPointUrl": "api/listing/entry/point",
            "useHalDefaults": true
          }
        ]
      }
    }
  }
}
```

## Client Resources
To completely decouple the client from the service, a set of client-side resources will be defined as follows:

* $ mkdir ./src/Demo.Client/Resources
* $ > ./src/Demo.Client/Resources/ListingResource.cs
* $ nano ./src/Demo.Client/Resources/ListingResource.cs

```C#
using NetFusion.Rest.Client.Resources;
using System;

namespace Demo.Client.Resources
{
    public class ListingResource : HalResource
    {
        public int ListingId { get; set; }
        public DateTime DateListed { get; set; }
        public int NumberBeds { get; set; }
        public int NumberFullBaths { get; set; }
        public int NumberHalfBaths { get; set; }
        public int SquareFeet { get; set; }
        public decimal AcresLot { get; set; }
        public string Address { get; set; }
        public string City { get; set; }
        public string State { get; set; }
        public string ZipCode { get; set; }
        public decimal ListPrice { get; set; }
        public int YearBuild { get; set; }
    }
}
```

* $ > ./src/Demo.Client/Resources/PriceHistoryResource.cs
* $ nano ./src/Demo.Client/Resources/PriceHistoryResource.cs

```C#
using NetFusion.Rest.Client.Resources;
using System;

namespace Demo.Client.Resources
{
    public class PriceHistoryResource : HalResource
    {
        public int PriceHistoryId { get; set; }
        public int ListingId { get; set; }
        public DateTime DateOfEvent { get; set; }
        public string Event { get; set; }
        public decimal Price { get; set; }
        public string Source { get; set; }
    }
```

## Executing REST/HAL Requests  
The **IRequestClientFactory** interface is injected and allows access to the configured clients and entry-point resources.  Below is an example that loads the entry point resource and navigates the resources supported by the API.  Normally, the **IRequestClientFactory** interface is injected into a component.  However, to keep the example simple, a reference will be resolved by accessing the DI container build by the NetFusion **AppContainer**.

```C#
using Autofac;
using Demo.Client.Resources;
using NetFusion.Bootstrap.Container;
using NetFusion.Common.Extensions;
using NetFusion.Rest.Client;
using NetFusion.Rest.Client.Resources;
using NetFusion.Rest.Config;
using System;
using WebApiHost.Bootstrap;

namespace Demo.Client
{
    class Program
    {
        static void Main(string[] args)
        {
            AppContainerSetup.Bootstrap();

            LoadResources();
        }

        private static void LoadResources()
        {
            IRequestClientFactory clientFactory = AppContainer.Instance.Services.Resolve<IRequestClientFactory>();

            // Get the HTTP Client to make API calls and the entry point address containing the starting URLs
            // used to load initial resources:
            IRequestClient requestClient = clientFactory.GetClient("ListingApi");
            HalEntryPointResource entryPointResource = clientFactory.GetEntryPoint("ListingApi");

            // Request the Listing resource using a link specified on the entry-point resource.
            var listingLink = entryPointResource.Links["listing:entry"];

            // Populate the needed template token and send request:
            var listingRequest = listingLink.ToRequest(t => t.id = 1000);
            var listingResponse = requestClient.Send<ListingResource>(listingRequest).Result;

            // Obtain the response resource:
            var listingResource = listingResponse.Content;
            Console.WriteLine(listingResource.ToIndentedJson());

            // Next, navigate by obtaining a link off of the resource and creating a request:
            var priceHistoryLink = listingResource.Links["archives"];
            var priceHistoryRequest = priceHistoryLink.ToRequest();

            // Make the request and get the embedded resource collection:
            var priceResponse = requestClient.Send<HalResource>(priceHistoryRequest).Result;
            var priceResource = priceResponse.Content;
            var priceHistoryResources = priceResource.GetEmbeddedCollection<PriceHistoryResource>("price-history");

            Console.WriteLine(priceHistoryResources.ToIndentedJson());
        }
    }
}
```

Test Client:

Make sure the WebApi service created in [Quick-Start (Server)](./infrastructure.web.rest.server.quickstart) is running and can receive request.  Then execute the client as follows:

* $ cd ./src/Demo.Client/Demo.Client.csproj 
* $ dotnet run

If all is working correctly, the response will be written to the console:

![IMAGE](./img/infrastructure/rest/ClientRequestResponse.png)