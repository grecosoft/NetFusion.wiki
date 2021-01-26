# Bootstrap Module Execution

| NuGet Package | NetFusion.Bootstrap                          |
| ------------- | -------------------------------------------- |
| Types         | PluginModule                                 |
| Sample Code   | NetFusion-Examples/Examples/Source/Bootstrap |

This is the last topic within the bootstrap section and describes the last methods executed on a plug-in module.  At this point in the bootstrap process, the following was executed:

* The host process obtained a reference to *ICompositeContainerBuilder* by calling an extension method on *IServiceCollection*.
* The host process registered plug-ins using the *ICompositeContainerBuilder* reference followed by calling the *Compose* method.
* All plug-in modules are bootstrapped.
* Modules have configured and all services registered.
* *ICompositeApp* singleton component added to *IServiceCollection* representing the build composite application.

Now that composite application has been bootstrapped, the last step is to start all plug in modules.  This takes place when the host is started by referencing the built composite application (*ICompositeApp*) and invoking its start method.  When the host is stopped, the composite application is also stopped.

## Module Execution Methods

Each plug-in module can execute code by overriding the following methods:

**StartModuleAsync**:  Called after all services have been registered and the DI Container has been created.  

**RunModuleAsync**:  Called after all modules have been started.  This method can contain logic calling other module provided services that must have already been started.

**StopModuleAsync**: Called when the container is stopped.  Allows the module to complete any processing before the host is stopped.

This example will add code to write to the console when the above methods are executed within all the example plug-in modules.  Add the following three method overrides to each of the following plug-in modules:

```bash
nano ./Core.Component/Plugin/Modules/CoreModuleOne.cs
nano ./Core.Component/Plugin/Modules/CoreModuleTwo.cs
nano ./App.Component/Plugin/Modules/AppModuleOne.cs
nano ./WebApiHost/Plugin/Modules/HostModuleOne.cs
```

``` C#
protected override Task OnStartModuleAsync(IServiceProvider services)
{
		Console.WriteLine($"Starting: {GetType().Name}");
  	return base.OnStartModuleAsync(services);
}

protected override Task OnRunModuleAsync(IServiceProvider services)
{
		Console.WriteLine($"Running: {GetType().Name}");
		return base.OnRunModuleAsync(services);
}

protected override Task OnStopModuleAsync(IServiceProvider services)
{
		Console.WriteLine($"Stopping: {GetType().Name}");
		return base.OnStopModuleAsync(services);
}
```

Next, run the WebApi host and observe the order in which the methods write to the console.

```bash
cd ./WebApiHost
dotnet run
```

![IMAGE](./img/composite-app/module-execution.png)

The above shows that each of the plug-in modules where started.  Core plug-in modules are first started followed by modules contained within Application plug-ins ending with the Host plug-in modules.  After all of the plug-in modules have been started, they are run in the same order.  When the host process is terminating, all plug-in modules are stopped in the reverse order started.

## Next Steps

This concludes all of the bootstrap specific components used to assemble a composite-application from a set of plug-ins.  Next, core plug-in implementations provided by NetFusion will be discussed.  These infrastructure based plug-ins can be used when developing application specific microservices.  A benefit of the plug-in bootstrap process is a given microservice can choose only those core infrastructure plug-ins needed.