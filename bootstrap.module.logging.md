# Bootstrap Module Logging

This topic discusses logging specific to plugin modules. As part of the bootstrap process, each plugin module can log information about its configuration.  The base PluginModule class provides a Log method that can be overridden to add logs to a dictionary:

```C#
public override void Log(IDictionary<string, object> moduleLog)
{

}
```

The log information will be shown within the logs under the entry for the plugin.  This example will implement the Log method for the *ValidAddressModule* created in the last topic.  The following implements the log method to return a list of distinct IP addresses configured by the discovered *IAllowedIpAddresses* instances.

```bash
nano ./Core.Component/Plugin/Modules/ValidAddressModule.cs
```

```C#
public override void Log(IDictionary<string, object> moduleLog)
{
    moduleLog["AllowedAddresses"] = _addresses.SelectMany(a => a.IpAddresses);
}
```

Run the WebApiHost process and view the log entry for the plugin module to validate that the information has been logged:

```bash
cd WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/plugin-module-log.png)

## Plugin Module Log Entries

The above image shows the plugin log for the CorePlugin class contained within the Core.Component project.   The Blue arrow shows the log details added to the ValidAddressModule class in the above code.  In addition to any plugin module custom logs, the bootstrap process also logs the following for all plugin-modules:

* Any dependent module property references are logged.  In the above, the Yellow arrow shows that the *ValidRanges* module property references the plugin-module service of type *ICheckValidRange*.
* The bootstrap process also logs all module properties referencing collections of instantiated *IKnowPluginType* objects.  The Green arrow in the above image shows that the property named *AllowedAddress* contains a collection of *IAllowedIpAddresses* known-type instances.  The discovered known-type concrete classes are also listed.

## Accessing Composite Log

While each plugin is logged, the complete composite-log can be retrieved as a single document.  The following code show the composite-log being returned from a WebApi controller method.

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

## Next Steps

The next section discusses the last phase of the bootstrap process where each plugin-module is started and eventually stopped when the host process exits.

