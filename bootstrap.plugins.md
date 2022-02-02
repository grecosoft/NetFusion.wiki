# Plug-in Overview

| NuGet Packages | NetFusion.Bootstrap, NetFusion.Builder |
| -------------- | -------------------------------------- |
| Types          | PluginBase, PluginTypes                |
| Sample Code    | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/Bootstrap)                                   |

```bash
dotnet add package NetFusion.Bootstrap
dotnet add package NetFusion.Builder
```

The role of a plug-in within the bootstrap process is simple:

* Provides meta-data values for required and optional properties used to describe the plug-in.
* Adds one or more Plug-in Modules form which it is implemented.
* Adds an optional default configuration that can be overriden by the host.
* Adds any dependent Plug-ins on which it depends.

If a Plug-in doesn't register any plug-in modules, no code specific to the plug-in is executed.  All plug-in bootstrap logic is contained within one or more registered plug-in modules.

## Plug-in Types

A Plug-in can be classified as one of the following types: 

* __HostPlugin__: The assembly representing the application host.
* __AppPlugin__: One or more assemblies containing application specific business logic.
* __CorePlugin__: One or more assemblies containing reusable infrastructure components.

The type of a plug-in determines the scope of components defined within an assembly.  Core plug-ins implement infrastructure components that can be used by other core and application plug-ins.  Core plug-ins will often be used by multiple applications whereas application plug-ins contain components specific to an application.  Additional differences between application and core plug-ins will be noted in the *Plug-in Modules* section.

The most common examples of hosts are the WebApi and Console project types.  This tutorial creates a WebApi project to represent the Host plug-in.  The Application and Core plug-in types are representing by Class Libraries.

---

![IMAGE](./img/lightbulb-icon.png) A plug-in is nothing more than an assembly containing a class driving from *PluginBase*. 

---

## Creating Solution 

 Begin by first creating a new directory to contain the needed solution:

```bash
mkdir Bootstrap
cd Bootstrap
dotnet new sln
```

Then within this directory, create a child directory named WebApiHost:

```bash
mkdir WebApiHost
cd WebApiHost
dotnet new WebApi
cd ..
```

Next, create two Class Library projects to represent examples of Application and Core plug-in types:

```bash
mkdir App.Component
cd App.Component
dotnet new ClassLib
cd ..

mkdir Core.Component
cd Core.Component
dotnet new ClassLib
cd ..
```

Add each of the created projects to the Bootstrap solution:

```bash
dotnet sln add ./WebApiHost/WebApiHost.csproj
dotnet sln add ./App.Component/App.Component.csproj
dotnet sln add ./Core.Component/Core.Component.csproj
```

Before adding any source files, add the required *NetFusion* *NuGet* packages to each of the projects:

```bash
dotnet add ./WebApiHost/WebApiHost.csproj package NetFusion.Builder
dotnet add ./App.Component/App.Component.csproj package NetFusion.Bootstrap
dotnet add ./Core.Component/Core.Component.csproj package NetFusion.Bootstrap
```

Defined the following project references:

```bash
dotnet add ./App.Component/App.Component.csproj reference ./Core.Component/Core.Component.csproj
dotnet add ./WebApiHost/WebApiHost.csproj reference ./App.Component/App.Component.csproj
```

Lastly, build the solution:

```bash
dotnet build
```

At this point, you have a solution consisting of a WebApi and two Class Library projects referencing the required *NetFusion NuGet* packages. While all instructions are documented at the command line, the solution can be opened in any .NET compatible development environment:

![IMAGE](./img/composite-app/created.solution.png)

### Define Host Plug-in

As mentioned above, the WebApiHost starts the web application's execution and therefore will be the project defining the Host plug-in type.  Define the following class deriving from PluginBase:

```bash
mkdir WebApiHost/Plugin
nano WebApiHost/Plugin/HostPlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace WebApiHost.Plugin
{
    public class WebApiPlugin : PluginBase
    {
        public const string HostId = "a20e628c-fb31-4566-a43c-c2548f0a3329";
        public const string HostName = "Web Host";

        public override PluginTypes PluginType => PluginTypes.HostPlugin;
        public override string PluginId => HostId;
        public override string Name => HostName;
        
        public WebApiPlugin()
        {
            Description = "Example WebApi Host";
        }
    }
}
```

### Define Application Component Plug-in

Next, declare a Plug-in class within the assembly containing application specific components:

```bash
mkdir App.Component/Plugin
nano App.Component/Plugin/AppPlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace App.Component.Plugin
{
    public class AppPlugin : PluginBase
    {
        public override string PluginId => "9a9ba50a-0347-455c-b2fd-68a82221d2ae";
        public override PluginTypes PluginType => PluginTypes.AppPlugin;
        public override string Name => "Application Services Component";

        public AppPlugin()
        {
            Description = "Example component containing application services.";
        }   
    }
}
```

Note that the only real difference between this plug-in class definition and the one defined prior is the specified PluginType enumeration value.  Within a microservice based architecture, an application plug-in would contain the following types of components:

* Message Handlers
* Domain Service
* Business Services

### Define Core Component Plug-in

Lastly, define a Core Plug-in class identifying the assembly containing nonspecific application components shared between different solutions:

```bash
 mkdir Core.Component/Plugin
 nano Core.Component/Plugin/CorePlugin.cs
```

```C#
using NetFusion.Bootstrap.Plugins;

namespace Core.Component.Plugin
{
    public class CorePlugin : PluginBase
    {
        public override string PluginId => "29dcf4db-064a-479b-bac5-a8e5dcced5ac";
        public override PluginTypes PluginType => PluginTypes.CorePlugin;
        public override string Name => "Core Component";

        public CorePlugin() 
        {
            Description = "Plugin component containing non application specific components.";
        }
    }
}
```

The following are some examples of Core plug-in components provided by NetFusion containing infrastructure not specific to any type of application:

* NetFusion.Settings
* NetFusion.Messaging
* NetFusion.Azure.ServiceBus
* NetFusion.RabbitMQ
* NetFusion.MongoDb

## Notes

* Each plug-in has a unique *PluginId*.  If there are multiple plug-ins with the same value, the bootstrap process will throw an exception when the container is built.

* Each plug-in has a name and description.

* Each plug-in can also include source and documentation URLs.

* There must be one and only one host plug-in.

## Next Steps

At this point, there is no difference between this solution and your typical .NET solution with the exception of defining the Plug-in classes.  The next section will show how these plug-ins are assembled to build a composite-application and invoked when the host process is executed.