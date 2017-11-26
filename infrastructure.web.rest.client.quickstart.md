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
$ dotnet restore
$ dotnet run --project ./src/Demo.Client/Demo.Client.csproj

If the NetFusion Application JSON Log is written to the console and the application exits, it has been correctly configured.  This will be the shell of the application to which the code is added to call a REST API.

## Configuration
Add the following NuGet package to the client needed to make REST/HAL API calls:

* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package NetFusion.Rest.Client





## Executing REST/HAL Requests  
