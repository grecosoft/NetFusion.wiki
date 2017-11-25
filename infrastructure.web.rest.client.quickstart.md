# REST/HAL Client - Quick Start

This quick-start shows how to consume REST/HAL based API services from a .NET client.  This is the case when a ASP.NET Core server application needs to call another server's API.  The **NetFusion.Rest.Client** NuGet package can also be used from a .NET Console application as shown below.

## Setup
The below examples will be illustrated using a .NET Core console client.  Create the client as follows:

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

Restore and Build
$ dotnet restore
$ dotnet run --project ./src/Demo.Client/Demo.Client.csproj

If the NetFusion Application JSON Log is written to the console and the application exits, it has been correctly configured.

## Configuration
Add the following NuGet package to the client needing to make REST/HAL API calls:

* $ dotnet add ./src/Demo.Client/Demo.Client.csproj package NetFusion.Rest.Client

## Executing REST/HAL Requests  