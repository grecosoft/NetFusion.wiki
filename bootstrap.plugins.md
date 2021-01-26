# Plugin Overview

| nuget | NetFusion.Bootstrap, NetFusion.Builder |
| ----- | -------------------------------------- |
| types | PluginBase, PluginTypes                |

```bash
dotnet add package NetFusion.Bootstrap
dotnet add package NetFusion.Builder
```

The role of a plugin within the bootstrap process is simple:

* Provides metadata values for required and options properties used to describe the plugin.
* Adds one or more Plugin Modules form which it is implemented.
* Adds any dependent Plugins on which it depends.

If a Plugin doesn't register any plugin modules, no code specific to the plugin is executed.  All plugin bootstrap logic is contained within one or more registered plugin modules.

## Plugin Types

A Plugin can be classified as one of the following types: 

* __Host__: The assembly representing the application host.
* __Application__: One or more assemblies containing application specific business logic.
* __Core__: One or more assemblies containing reusable infrastructure components.

The type of a plugin determines the scope of components defined within the plugin assembly.  Core plugins implement infrastructure components that can be used by other core and application plugins.  Core plugins will often be used by multiple applications whereas application plug-ins contain components specific to an application.  Additional differences between application and core plugins will be noted in the *Plugin Modules* section.

The most common examples of hosts are the WebApi and Console project types.  This tutorial creates a WebApi project to represent the Host plugin.  The Application and Core plugin types are representing by Class Libraries.

---

![IMAGE](./img/lightbulb-icon.png) A plugin is nothing more than an assembly containing a class driving from *PluginBase*. 

---

  Begin by first creating a new directory to contain the needed solution:

```bash
mkdir Bootstrap
cd Bootstrap
dotnet new Solution
```

Then within this directory, create a child directory named WebApi:

```bash
mkdir WebApiHost
cd WebApiHost
dotnet new WebApi
cd ..
```

Next, create two Class Library projects to represent examples of Application and Core plugin types:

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

Before adding any source files, add the required NetFusion NuGet packages to each of the solutions:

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

At this point, you have a solution consisting of a WebApi and two Class Library projects referencing the required NetFusion NuGet packages. While all instructions are documented at the command line, the solution can be opened in any .NET compatible development environment:

![IMAGE](./img/composite-app/created.solution.png)

### Define Host Plugin

As mentioned above, the WebApiHost starts the web application's execution and therefore will be the project defining the Host plugin type.  Define the following class deriving from PluginBase:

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

### Define Application Component Plugin

Next, declare a Plugin class within the assembly containing application specific components:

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
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
        public override string Name => "Application Services Component";

        public AppPlugin()
        {
            Description = "Example component containing application services.";
        }   
    }
}
```

Note that the only real difference between this plugin class definition and the one defined prior is the specified PluginType enumeration value.  Within a microservice based architecture, an application plugin would contain the following types of components:

* Message Handlers
* Domain Service
* Repositories

### Define Core Component Plugin

Lastly, define a Core Plugin class identifying the assembly containing nonspecific application components shared between Application and Host Plugin projects belonging to different solutions:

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

The following are some examples of Core plugin components provided by NetFusion containing infrastructure not specific to any type of application:

* NetFusion.Settings
* NetFusion.Messaging
* NetFusion.Azure.ServiceBus
* NetFusion.RabbitMQ
* NetFusion.MongoDb

## Notes

* Each plugin has a unique PluginId.  If there are multiple plugins with the same value, the bootstrap process will throw an exception when the container is built.

* Each plugin has a name and description.

* Each plugin can also include source and documentation URLs.

* There must be one and only one host plugin.

## Next Steps

At this point, there is no difference between this solution and your typical .NET solution with the exception of defining the Plugin classes.  The next section will show how these plugins are added to build a composite application and invoked when the host process is executed.