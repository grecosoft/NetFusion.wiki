# Bootstrap Module Logging

| NuGet Packages | NetFusion.Bootstrap                          |
| -------------- | -------------------------------------------- |
| Types          | PluginModule                                 |
| Sample Code    | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/Bootstrap) |

This topic discusses custom logging specific to plug-in modules. As part of the bootstrap process, each plug-in module can log information about its configuration.  The base *PluginModule* class provides a *Log* method that can be overridden to add logs to a dictionary:

```C#
public override void Log(IDictionary<string, object> moduleLog)
{

}
```

The module log information will be shown within the logs of the associated plug-in.  This example will implement the Log method for the *ValidAddressModule* created in the last section.  The following implements the log method to return a list of distinct IP addresses configured by the discovered *IAllowedIpAddresses* instances.

```bash
nano ./Core.Component/Plugin/Modules/ValidAddressModule.cs
```

```C#
public override void Log(IDictionary<string, object> moduleLog)
{
    moduleLog["AllowedAddresses"] = _addresses.SelectMany(a => a.IpAddresses).Distinct();
}
```

Run the WebApiHost process and view the log entry for the plug-in module to validate that the information has been logged:

```bash
cd WebApiHost
dotnet run
```

# ![IMAGE](./img/composite-app/plugin-module-log.png)

## Plug-in Module Log Entries

The above image shows the plug-in log for the *CorePlugin* class contained within the *Core.Component* project.   The Blue arrow shows the log details added to the *ValidAddressModule* class in the above code.  In addition to any *plug-in* module custom logs, the bootstrap process also logs the following for all *plug-in* modules:

* Any dependent module property references are logged.  In the above, the Yellow arrow shows that the *ValidRanges* module property references the plug-in module service of type *ICheckValidRange*.
* The bootstrap process also logs all module properties referencing collections of instantiated *IKnownPluginType* objects.  The Green arrow in the above image shows the property named *AllowedAddress* contains a collection of *IAllowedIpAddresses* known-type instances.  The discovered known-type concrete classes are listed.

## Accessing Composite Log

While each plug-in is logged, the complete composite-log can be retrieved as a single document.  The following code shows the composite-log being returned from a WebApi controller method.

```bash
nano ./WebApiHost/Controllers/CompositeController.cs
```

```C#
using System;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;

namespace WebApiHost.Controllers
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

Enter the following URL to retrieve the complete composite-log:

![IMAGE](./img/composite-app/composite-log.png) 

## Next Steps

The next section discusses the last phase of the bootstrap process where each plug-in module is started and eventually stopped when the host process exits.

