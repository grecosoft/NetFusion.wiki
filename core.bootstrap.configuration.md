# Bootstrapping - Configuration

When the host application bootstraps the application container, plug-in configurations can be specified.  These configurations can be used by the associated plug-in module during initialization.  A plug-in configuration is defined by implementing the *IContainerConfig* interface.  Plugin configurations are used to provide configuration settings to a plugin to alter its runtime behaviors.  The following is an example of a configuration contained within the *NetFusion.Messaging* plugin:

```C#
using NetFusion.Bootstrap.Container;
using NetFusion.Messaging.Filters;
using System;
using System.Collections.Generic;

namespace NetFusion.Messaging.Config
{
    /// <summary>
    /// Plug-in bootstrap configuration used to specify query dispatching
    /// settings and overrides.
    /// </summary>
    public class QueryDispatchConfig : IContainerConfig
    {
        private readonly List<Type> _queryFilterTypes = new List<Type>();

        /// <summary>
        /// The query filter types that should be executed when dispatching
        /// the query to the consumer.
        /// </summary>
        public IReadOnlyCollection<Type> QueryFilters { get; }

        public QueryDispatchConfig()
        {
            QueryFilters = _queryFilterTypes.AsReadOnly();
        }

        /// <summary>
        /// Adds a query filter that should be executed when dispatching
        /// the query to the consumer.
        /// </summary>
        /// <typeparam name="TFilter">The type of the filter.</typeparam>
        public void AddQueryFilter<TFilter>()
            where TFilter : IQueryFilter
        {
            if(_queryFilterTypes.Contains(typeof(TFilter)))
            {
                throw new InvalidOperationException(
                    $"The filter of type: {typeof(TFilter)} has already been added.");
            }
            _queryFilterTypes.Add(typeof(TFilter));
        }
    }
}
```

This configuration allows the application host to specify filters to be executed when query is dispatched.
The *IContainerBuilder* has a method named *Bootstrap* that can be passed a delegate to add configurations to the container being built:

```C#
using System;

namespace NetFusion.Bootstrap.Container
{
    /// <summary>
    /// Used to build and instance of an application container.
    /// </summary>
    public interface IContainerBuilder
    {
        /// <summary>
        /// Delegate used to configure the application container being built.
        /// </summary>
        /// <param name="bootstrap">Delegate used to configure container.</param>
        /// <returns>Self reference for method chaining.</returns>
        IContainerBuilder Bootstrap(Action<IAppContainer> bootstrap);

        // ...
    }
}
```

The following shows an example of calling the *Bootstrap* method and configuring the container with the *QueryDispatchConfig*:

```C#
// Creates a NetFusion application container used to populate the service-collection
// for a set of discovered plug-ins.
private IBuiltContainer CreateAppContainer(IServiceCollection services,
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

        .Bootstrap( c => {
            c.WithConfig<QueryDispatchConfig>(dc => {
                dc.AddQueryFilter<TestFilter>();
            });
        })
      .Build();
}
```

As shown above, the *WithConfig* method is used to add a configuration to the container.  The following *WithConfig* overrides are provided:

```C#
public interface IAppContainer: IDisposable
{
    // ...

    /// <summary>
    /// Adds a container configuration to the container.
    /// </summary>
    /// <param name="config">The configuration to add.</param>
    /// <returns>The application container.</returns>
    IAppContainer WithConfig(IContainerConfig config);

    /// <summary>
    /// Adds a container configuration to the container specified by the generic type.
    /// </summary>
    /// <typeparam name="T">The type of the configuration.</typeparam>
    /// <returns>The application container.</returns>
    IAppContainer WithConfig<T>()
        where T : IContainerConfig, new();

    /// <summary>
    /// Adds a container configuration to the container specified by the generic type and then
    /// calls an initialize delegate.
    /// </summary>
    /// <typeparam name="T">The type of the configuration.</typeparam>
    /// <param name="configInit">Delegate called to initialize the created configuration.</param>
    /// <returns>The application container.</returns>
    IAppContainer WithConfig<T>(Action<T> configInit) where T : IContainerConfig, new();

    // ...
}
```

During the bootstrap process, the configurations are associated with their respective plugin and can be accessed within a plugin module as follows:

```C#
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

    // ...
}
```

As shown above, the *Plugin* property of the module's *Context* is used to obtain a reference to the configuration.  If the configuration is not set by the host application and is requested, a default instance will be returned.  However, if the *GetRequiredConfig* method is called an exception will be thrown if the host application has not specified the configuration.  Also, the *IsConfigSet* method can be called to determine if a configuration was set by the application host.

In the following example, a configuration is defined and accessed from within a module.  The following example uses the completed example code from the *Bootstrap* section as a starting point.

1. Define a plugin configuration as follows:
* $ > ./src/Demo.Infra/RangeConfig.cs
* $ nano ./src/Demo.Infra/RangeConfig.cs

```C#
using System;
using NetFusion.Bootstrap.Container;

namespace Demo.Infra
{
    public class ValidRangeConfig : IContainerConfig
    {
        public int MinValue { get; private set; } = 5;
        public int MaxValue { get; private set; } = 10;

        public void SetRange(int minValue, int maxValue)
        {
            if (minValue > maxValue)
            {
                throw new InvalidOperationException(
                    "MinValue must be less than or equal MaxValue.");
            }

            MinValue = minValue;
            MaxValue = maxValue;
        }
    }
}
```

2. Next, add the following plugin module to access the configuration:
* $ > ./src/Demo.Infra/RangeModule.cs
* $ nano ./src/Demo.Infra/RangeModule.cs

```C#
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Common.Extensions;

namespace Demo.Infra
{
    public class RangeModule: PluginModule
    {
        public override void Initialize()
        {
            var config = Context.Plugin.GetConfig<ValidRangeConfig>();
            Context.Logger.LogDebug(config.ToIndentedJson());
        }
    }
}
```

3. Alter the *Startup* class to add the configuration to the container by manually added the shown *using* statement and the call within the container bootstrap to the *WithConfig* method.

* $ nano ./src/Demo.WebApi/Startup.cs

```C#

// ...

using Demo.Infra;

// ...

// Creates a NetFusion application container used to populate the service-collection
// for a set of discovered plug-ins.
private IBuiltContainer CreateAppContainer(IServiceCollection services,
    IConfiguration configuration,
    ILoggerFactory loggerFactory)
{
    // Creates an instance of a type resolver that will look for plug-ins within
    // the assemblies matching the passed patterns.
    var typeResolver = new TypeResolver(
        "Demo.WebApi",
        "Demo.*");

    // ...

    return services
        .CreateAppBuilder(
            configuration,
            loggerFactory,
            typeResolver)
        .Bootstrap(c => {
            c.WithConfig<ValidRangeConfig>(rc => rc.SetRange(100, 200));
        })
      .Build();
}
```

4. Lastly, start the Web application and verify the logs written by the module:
* $ dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj

![IMAGE](./img/bootstrap/configuration.console.output.png)