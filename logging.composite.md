# Composite Logging

During the bootstrap process, each module can override the _Log_ method to provide detailed information about how the plug-in was initialized.  A dictionary containing string/object pairs is passed to each module to be populated with log information.  Outside of the *Log* method, a module can write logs using the *Logger* property provided by the module's *Context* property.  Both of these logging methods are show by the below example.  The examples within this tutorial are based on the final code from the *Configuration* documentation examples.

## Module Logging

After all bootstrap methods have been called, on each plugin module during the bootstrap process, it is given an opportunity to provide a detailed log by overriding the *Log* method.  The log method is simple and is passed a dictionary to which information, relevant to the plugin, can be added.  The calling code before the *Log* method is invoked will have already created an entry within the dictionary identifying the module.  The logs added within the *Log* method are contained within child entries.  In addition, the bootstrap process logs very detailed information about how the application has been composted from plug-ins.  Therefore, a module should only log details that are not already logged.  Following is an example log produced by the *QueryFilterModule* contained within the *NetFusion.Messaging* assembly:

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Common.Extensions.Reflection;
using NetFusion.Messaging.Config;
using NetFusion.Messaging.Filters;
using System;
using System.Collections.Generic;
using System.Linq;

namespace NetFusion.Messaging.Modules
{
    /// <summary>
    /// Module that manages filters to be invoked when a query is dispatched.
    /// </summary>
    public class QueryFilterModule : PluginModule, IQueryFilterModule
    {
        private QueryDispatchConfig _queryDispatchConfig;

        public override void Initialize()
        {
            _queryDispatchConfig = Context.Plugin.GetConfig<QueryDispatchConfig>();
        }

        // The pre and post filters configured for the application host during bootstrap configuration.
        public IEnumerable<Type> QueryFilterTypes => _queryDispatchConfig.QueryFilters;

        // Registers the pre and post filters within the container so the can 
        // inject needed services.
        public override void RegisterServices(IServiceCollection services)
        {
            foreach (var queryFilterType in QueryFilterTypes)
            {
                services.AddScoped(queryFilterType);
            }
        }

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

The example Web application being used for illustration, has the *ILoggerFactory* configured to write verbose logs to the console.  With this configuration, a very detailed log will be dumped to the console.  The following information is automatically logged for each plugin and module:

* The search patterns used to search assemblies containing plugins (Debug)
* List of assemblies found matching the specified pattern (Debug)
* List of found Host and discovered Application and Core plugins (Debug)
* For each plugin the following is logged (Trace):
  * Name of the plugin
  * The plugin's identity value
  * The name of the assembly containing the plugin
  * List of the configuration classes defined by the plugin
  * List of modules defined by the plugin with the following details:
* Composite log containing details for each plugin module (Trace):
  * The log details populated from the module's Log method
  * List of known-type contracts defined by the plugin (see bootstrap documentation)
  * List of known-type concrete definitions defined by the plugin (see bootstrap documentation)
  * List of services registered by the plugin

This example will create a plugin module that will add some details to the composite log.

Adding to the code built from the *Configuration* examples, extend the module to add custom composite log information:

1.Update the *RangeModule* class and override the *Log* method as follows:

* $ nano ./src/Demo.Infra/RangeModule.cs

```C#
using System.Collections.Generic;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Common.Extensions;

namespace Demo.Infra
{
    public class RangeModule: PluginModule
    {
        private ValidRangeConfig Config { get; set; }

        public override void Initialize()
        {
            Config = Context.Plugin.GetConfig<ValidRangeConfig>();
        }

        public override void Log(IDictionary<string, object> moduleLog)
        {
            moduleLog["min-value"] = Config.MinValue;
            moduleLog["max-value"] = Config.MaxValue;
            moduleLog["difference"] = Config.MaxValue - Config.MinValue;
        }
    }
}
```

2.For illustration, define the following known-type contract within the *Demo.Infra* project:

* $ > ./src/Demo.Infra/IValueFormatter.cs
* nano > ./src/Demo.Infra/IValueFormatter.cs

```C#
using NetFusion.Base.Plugins;

namespace Demo.Infra
{
    public interface IValueFormatter : IKnownPluginType
    {
        string FormatValues(object[] values);
    }
}
```

3.Within the *Demo.App* project, define an implementation of the known-type contract:

* $ > ./src/Demo.App/CustomValueFormatter.cs
* nano > ./src/Demo.App/CustomValueFormatter.cs

```C#
using Demo.Infra;

namespace Demo.App
{
    public class CustomValueFormatter : IValueFormatter
    {
        public string FormatValues(object[] values)
        {
            throw new System.NotImplementedException();
        }
    }
}
```

3.Lastly, run the Web application host and view the log written to the console window.  The above known-type contract and known-type concrete definitions will be reflected within the log.

The following is log written for the core *Demo.Infra* plugin:
![IMAGE](./img/logging/composite.console.output1.png)

And the following is the log written for the application *Domain.App* plugin:
![IMAGE](./img/logging/composite.console.output2.png)

Note that the second log for the application plugin lists the *CustomValueFormatter* class as a known-type definition.  Then under this entry, it lists the value *Infrastructure Component*.  This is showing that the *Infrastructure Component* has defined a base type on which this concrete type definition is based.  This means that during the bootstrap process, a module defined within the *Infrastructure Component* plugin will locate this type and use it as part if its implementation.  For example, the *NetFusion.Mapping* plugin finds all *IMappingStrategyFactory* and *IMappingStrategy* derived concrete types defined by all other plugins and uses them when mapping one object type to another.

## Access Composite Log (From Code)

Usually the Composite log is viewed within that application's log.  A summary of the composite application is logged when the application is configured to use the debug log-level.  However, when the application is configured to use trace log-level, verbose log information will be written.  While this is the most common method for viewing the compose log, the underlying dictionary, containing the composite log information, can be accessed as shown in the following example.

To illustrate accessing the composite log, a controller returning the composite log will be created.

1.Add the following controller:

* $ > ./src/Demo.WebApi/Controllers/CompositeLogController.cs
* $ nano ./src/Demo.WebApi/Controllers/CompositeLogController.cs

```C#
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;

namespace Demo.WebApi.Controllers
{
    [Route("api/logs")]
    public class CompositeLogController : Controller
    {
        private readonly IAppContainer _container;

        public CompositeLogController(
            IAppContainer container)
        {
            _container = container;
        }

        [HttpGet("composite")]
        public IActionResult GetLog()
        {
            return Ok(_container.Log);
        }
    }
}
```

Note that the above code injects and instance of *IAppContainer* and access the *Log* property containing the log dictionary.

2.Run the Web application and navigate to the following URL:

* $ > dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj
* http://localhost:5000/api/logs/composite

The following shows the composite log displayed within *Postman*:

![IMAGE](./img/logging/composite.log.response.png)

## Accessing Composite Log (REST API)

The following shows how to expose the Composite log as a REST API.  This information can be used by tools allowing viewing of the application's structure.  This should only be done when the application host is running in a development environment.  When configured, the following two default REST API methods will be exposed:

* api/netfusion/composite/structure

This URL will return a summary of the application structure listing the discovered plugins.

* api/netfusion/composite/plugins/{pluginId}:

This URL will return the details for a specific plugin.

Complete the following to configure the REST API when running in a development environment:

1.Add the following *Nuget* package to the *Demo.WebApi* project:

* $ > dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Web.Mvc

2.Update the *Startup* class to contain the following:

* $ > nano ./src/Demo.WebApi/Startup.cs
* Add the following namespace: using NetFusion.Web.Mvc.Composite
* Update the Configure method to call the *UseCompositeLogQuerying* on *IApplicationBuilder*

```C#
using NetFusion.Web.Mvc.Composite;

public class Startup
{

    // ...

    public void Configure(IApplicationBuilder app, IHostingEnvironment env,
        IApplicationLifetime applicationLifetime)
    {
        // This registers a method to be called when the Web Application is stopped.
        // In this case, we want to delegate to the NetFusion AppContainer so it can
        // safely stopped.
        applicationLifetime.ApplicationStopping.Register(OnShutdown);

        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
            app.UseCompositeQuerying();
        }

        app.UseMvc();
    }

    //...

    // Creates a NetFusion application container used to populate the service-collection
    // for a set of discovered plug-ins.
    private IBuiltContainer CreateAppContainer(
        IServiceCollection services,
        IConfiguration configuration,
        ILoggerFactory loggerFactory)
    {
        // Creates an instance of a type resolver that will look for plug-ins within
        // the assemblies matching the passed patterns.
        var typeResolver = new TypeResolver(
            "Demo.WebApi",
            "Demo.*");

        return services
            .CreateAppBuilder(
                configuration,
                loggerFactory,
                typeResolver)
            .Bootstrap(c => {
                c.WithConfig<ValidRangeConfig>(rc => rc.SetRange(100, 200));
                c.WithConfig((WebMvcConfig config) =>
                {
                    config.UseServices(services);
                });
            })
            .Build();
    }

    // ...
}

```

Note that the *UseCompositeQuerying* methods accepts an url at which the two API methods will be located.  The default value is: *api/netfusion/composite*.

3.Run the Web application host and invoke the following URLs to test the configuration:

* $ > dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj
* http://localhost:5000/api/netfusion/composite/structure
* http://localhost:5000/api/netfusion/composite/plugins/C7D17C4B-2604-4310-97B7-7208AD8027F3

Below shows the results of executing both of the above URLs:

![IMAGE](./img/logging/composite.log.structure.png)
![IMAGE](./img/logging/composite.log.plugin.png)
