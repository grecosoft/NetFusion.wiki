# Bootstrap Module Execution

This is the last topic within the bootstrap section and describes the last methods executed on a plugin module.  At this point in the bootstrap process, the following was executed by the bootstrap process:

* The host process obtained a reference to *ICompositeAppBuilder* by calling an extension method on *IServiceCollection*.
* The host process registered plugins using the *ICompositeAppBuilder* reference followed by calling the *Compose* method.
* All plugin modules are bootstrapped.
* Modules have configured and registered services.
* *ICompositeApp* singleton component added to IServiceCollection representing the build composite application.

Now that composite application has been bootstrapped, the last step is to start all plugin modules.  This takes place when the host is started by referencing the built composite application (ICompositeApp) and invoking the start method.  When the host is stopped, the composite application is also stopped.

## Module Execution Methods

Each plugin module can execute code by overriding the following methods:

**StartModuleAsync**:  Called after all services have been registered and the container has been created.  

**RunModuleAsync**:  Called after all modules have been started.  This method can contain logic that requires calling other module provided services that must have already been started.

**StopModuleAsync**: Called when the container is stopped.  Allows the module to complete any processing before the host is stopped.

This example will add code to write to the console when the above methods are executed within all the example plugin modules.  Add the following three method overrides to each of the following plugin modules:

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

The above shows that each of the plugin modules where started.  Core plugin modules are first started then following by modules contained within application plugins then ending with host plugin modules.  After all of the plugin modules have been started, they are ran in the same order.  When the host process is terminating, all plugin modules are stopped in the reverse order.