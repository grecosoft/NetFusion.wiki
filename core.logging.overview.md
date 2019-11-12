# Logging Overview

NetFusion uses Microsoft's logging extensions for logging after the Microservice has started.  The following discusses logs during and after the the Microservice has been bootstrapped.

| nuget    | NetFusion.Bootstrap                                   |
| -------- | ----------------------------------------------------- |
| types    | ILogger<> (Microsoft), IBootstrapLogger, PluginModule.Log() |

## Module Logging

Each plugin module during the bootstrap process is given an opportunity to provide a detailed log by overriding the *Log* method.  The log method is simple and passed a dictionary to which information, relevant to the module, can be added.  

---

![IMAGE](./img/lightbulb-icon.png)Before the *Log* method is invoked, an entry identifying the module will have already been created.  The logs added within the *Log* method are added as child entries.  

---

In addition, the bootstrap process logs very detailed information about how the Microservice has been composted from plugins.  Therefore, a module should only log details that are specific to its implementation.  Following is an example log produced by the *QueryFilterModule* contained within the *NetFusion.Messaging* assembly:

```C#
sing System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Common.Extensions.Reflection;
using NetFusion.Messaging.Filters;
using NetFusion.Messaging.Plugin.Configs;

namespace NetFusion.Messaging.Plugin.Modules
{
    /// <summary>
    /// Module that manages filters to be invoked when a query is dispatched.
    /// </summary>
    public class QueryFilterModule : PluginModule, IQueryFilterModule
    {
		 //...

        public override void Log(IDictionary<string, object> moduleLog)
        {
            moduleLog["Query:Filters"] = Context.AllPluginTypes
               .Where(pt => pt.IsConcreteTypeDerivedFrom<IQueryFilter>())
               .Select(ft => new
               {
                   FilterType = ft.AssemblyQualifiedName,
                   IsConfigured = _queryDispatchConfig.QueryFilters.Contains(ft),
                   IsPreFilter = ft.IsConcreteTypeDerivedFrom<IPreQueryFilter>(),
                   IsPostFilter = ft.IsConcreteTypeDerivedFrom<IPostQueryFilter>()
               }).ToArray();      
        }
    }
}
```

The above code finds all *IQueryFilter* definitions and logs detailed information about each one.

Before the modules are composed, the following information is logged if the *debug* level is enabled:

* The plugin name.
* The plugin identity value.
* The assembly containing the plugin.
* The list of plugin configurations.
* The list of plugin defined modules.

Before invoking the *Log* method on each plugin module, the following information is automatically added:

* The plugin-name.
* The plugin identity value.
* The assembly containing the plugin.
* The description of the plugin.
* Url to the plug-in's source code.
* Url to the plug-in's documentation.

Then each plug-in module's *Log* method is invoked allowing details to be added.  The logs are ordered based on the type of plugin:  Host, Application, or Core.  Once the module details are logged, any components registered within the *IServiceCollection* by the plugin are added to the log.

After the *Composite-Application* has been started, the composite log will be written if the *trace* log level is enabled. 

## Bootstrap Logging

The bootstrap process implementation can write logs that are independent of the composite-log.  These logs messages would normally be written using Microsoft's *ILogger* logging abstraction.  

---

![IMAGE](./img/lightbulb-icon.png)Version 3.0 of ASP.NET Core introduced a breaking change and the *ILogger* instance cannot be accessed until the *IServiceProvider* has been created from the *IServiceCollection*.  In prior versions, *ILogger* could be injected into the ASP.NET *StartUp* class.  

---

Since the bootstrap process executes before the *IServiceProvider* is created, logs must be written to the *BootstrapLogger*.  When the *StartAsync* method has been invoked on the *CompositeApp* class, the service-provider will have been created and the *ILogger* will be available.  At this time, any logs written to the *BootstrapLogger* are written out to *ILogger*.  Also, if the *BootstrapLogger* has any exception log messages, the startup process is halted and raises an exception.  

Logs written from within the following *IPluginModule* methods must be written using the *BootstrapLogger*:

* Initialize
* Configure
* RegisterDefaultServices
* ScanPlugins
* RegisterServices

Following is an example of writing to the *BootstrapLogger* from within a module:

```C#
private void RegisterRequiredDefaultServices()
{
    _container.BootstrapLogger.Add(LogLevel.Debug, 
        "Adding NetFusion Required Default Services");
    
    // ...
}
```

## Execution Logging

*NetFusion* uses the .NET Core logging abstractions for logging as is done for any standard ASP.NET application.  After the *StartupAsync* method has been invoked on the *CompositeApp* class, this logger can can be used by the plugin modules or injected into any application component.  Below is an example of writing to the *ILogger* from within a plugin-in module:

```C#
private static MessageDispatchInfo GetDispatchInfoForRpcCommand(ConsumeContext context)
{
    string rpcQueueName = context.Subscriber.QueueMeta.QueueName;
    string rpcActionNamespace = context.MessageProps.GetRpcActionNamespace();
    
    context.Logger.LogTrace(
        "RPC command received.  Attempting to dispatch to handler associated with queue " + 
        "named {queueName} and for action named {actionName}", rpcQueueName, rpcActionNamespace);

    return context.GetRpcMessageHandler(rpcQueueName, rpcActionNamespace);
}

```

---

![IMAGE](./img/lightbulb-icon.png)Not that an exception will be raised if the incorrect logger is used based on the current step of the bootstrap process.

---

# Accessing Composite Log

While the composite-log is written if the debug level is set to *trace*, it can manually be accessed at runtime if needed.  The following code show the composite-log being returned from a WebApi controller method.

```C#
using System;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;

namespace Demo.WebApi.Controllers
{
    [ApiController, Route("api/composite")]
    public class CompositeController : ControllerBase
    {
        private readonly ICompositeApp _compositeApp;
        
        public CompositeController(ICompositeApp compositeApp)
        {
            _compositeApp = compositeApp ?? throw new ArgumentNullException(nameof(compositeApp));
        }

        [HttpGet("log")]
        public IActionResult GetLog()
        {
            return Ok(_compositeApp.Log);
        }
    }
}
```
