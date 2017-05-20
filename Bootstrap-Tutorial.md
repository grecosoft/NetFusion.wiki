The following tutorial will create a WebApi application with the minimal required bootstrap configuration.  Since NetFusion is built on netstandard and supports both .net core and net461, the tutorial can be coded on Windows, MacOS, and Linux operating systems.  While Visual Studio for Windows and MacOS can be used, the tutorial be executed on Linux using the shell and Visual Studio Code. If Visual Studio is being used on Windows or MacOS, the shell commands can be ignored with the equivalent commands being executed by the IDE.

### Application Structure
1. Create new application directory structure:

    * $ mkdir StarterApp
    * $ cd StarterApp
    * $ mkdir src
    * $ mkdir test

2. Create a solution file:
    * $ dotnet new sln 
    
3.  Create a new WebApi project:
    * $ cd src
    * $ dotnet new webapi --name WebApiHost
    
4. Add the new project to the solution:
    * $ dotnet sln add ./src/WebApiHost/WebApiHost.csproj
    * $ dotnet sln list
    
5. Set the working directory:
    * Edit the WebApiHost.csproj
    * Add the following to a <PropertyGroup> section:
   
```XML
    <RunWorkingDirectory>
      $(MSBuildThisFileDirectory)
    </RunWorkingDirectory>
```
    
6. Build and run the application to verify it has been correctly initialized:
    * Change to the StarterApp directory containing the solution file.
    * $ dotnet restore
    * $ dotnet build
    * $ dotnet run --project ./src/WebApiHost/WebApiHost.csproj
    
7. A log should be written to the console showing the application listening on: http://localhost:5000
    * Open a new command shell and type the following:
    * $ curl http://localhost:5000/api/values

    A JSON string containing an array with two elements should be returned.0
    
### Bootstrapping NetFusion
The following will add the minimal required code to provide a minimal NetFusion bootstrap configuration.  The configuration will be verified and extended as specific plug-ins are added.
        