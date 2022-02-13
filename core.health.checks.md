# Plug-In Health Checks

NetFusion integrates checking the overall health of a microservice into its defined plug-in architecture.  Since a microservice is composed of plug-ins and modules, they provide the ideal location for detecting the overall health of a microservice.  

| NuGet Packages | NetFusion.Bootstrap, NetFusion.Web.Mvc                       |
| -------------- | ------------------------------------------------------------ |
| Types          | HealthEndpointExtensions, IModuleHealthCheck, CompositeAppHealthCheck,  PluginHeathCheck, ModuleHealthCheck, HealthAspectCheck, HealthCheckStatusType |
| Sample Code    | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/Bootstrap) |

## Health Checks

Modules within a plug-in can contribute to determining the overall health of the microservice by implementing the *IModuleHealthCheck* interface.  Modules implementing this interface have the *CheckModuleAspectsAsync* method invoked and passed and instance of the *ModuleHealthCheck* class.  The *ModuleHealthCheck* instance is used to record the current health of specific aspects managed by the module.  The overall health of a plug-in is represented by the *PluginHealthCheck* class and is based on the most severe *HealthCheckStatusType* recorded by it contained plug-in modules.  Similarly, the overall health a microservice is represented by the *CompositeAppHealthCheck* class and is based on the most severe *HealthCheckStatusType* recorded by the plug-ins from which the composite-application was built.

### Health Check Example

This example will define an application and infrastructure plug-in modules used to determine the current health of the microservice.  Health checks are commonly used when running a microservice within an component orchestrator such as Kubernetes or behind a load-balancer.  When this is the case, messages are only sent to microservice instances reporting a healthy status.

Within the *Demo.App* project, define the following plug-in module service and module implementation:

``` bash
```

``` C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Services;

public interface IRunningServicesMonitor : IPluginModuleService
{
    void AddRunningService(string serviceId);
    string RemoveRunningService();
}
```

``` bash
```

``` C#
using System.Collections.Concurrent;
using System.Threading.Tasks;
using Demo.App.Services;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Catalog;
using NetFusion.Bootstrap.Health;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin.Modules
{
    public class ServiceModule : PluginModule,
        IRunningServicesMonitor,
        IModuleHealthCheck
    {
        private readonly ConcurrentStack<string> _runningServices = new();

        public override void ScanForServices(ITypeCatalog catalog)
        {
            catalog.AsImplementedInterface("Service", ServiceLifetime.Scoped);
        }

        public Task CheckModuleAspectsAsync(ModuleHealthCheck healthCheck)
        {
            switch (_runningServices.Count)
            {
                case 2:
                    healthCheck.RecordAspect(HealthAspectCheck.ForHealthy("RunningServices",
                        _runningServices.Count.ToString()));
                    break;
                case <= 2:
                    healthCheck.RecordAspect(HealthAspectCheck.ForDegraded("RunningServices",
                        _runningServices.Count.ToString()));
                    break;
                case > 2:
                    healthCheck.RecordAspect(HealthAspectCheck.ForUnhealthy("RunningServices",
                        _runningServices.Count.ToString()));
                    break;
            }

            return Task.CompletedTask;
        }

        public void AddRunningService(string serviceId)
        {
            _runningServices.Push(serviceId);
        }

        public string RemoveRunningService()
        {
            return _runningServices.TryPop(out var serviceId) ? serviceId : string.Empty;
        }
    }
}
```

This plug-in module implements a service interface named:  *IRunningServicesMonitor* that will be injected into a MVC controller so the number of running services can be changed at runtime and thus vary the overall health of the module.  Next, create a similar service and module within the Demo.Infra project:

``` bash
```

``` C#
```

``` bash
```

``` C#
```

With the plug-in modules defined, a test MVC controller will be declared injecting the *IRunningServicesMonitor* and *IRunningRepositoriesMontor* services.

``` bash
```

``` C#
using Demo.App.Services;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers;

[Route("api/health-monitor")]
public class HealthMonitorController : ControllerBase
{
    private readonly IRunningServicesMonitor _servicesMonitor;
    
    public HealthMonitorController(
        IRunningServicesMonitor serviceMonitor)
    {
        _servicesMonitor = serviceMonitor;
    }

    [HttpPost("services")]
    public IActionResult AddService(string serviceId)
    {
        _servicesMonitor.AddRunningService(serviceId);
        return Ok();
    }

    [HttpDelete("services")]
    public IActionResult RemoveService()
    {
        string serviceId = _servicesMonitor.RemoveRunningService();
        if (serviceId == null)
        {
            return NotFound();
        }

        return Ok(serviceId);
    }
}
```

At this point, we have two modules that determine the overall state of the microservice based on the data it maintains.  This sample data can be modified by invoking HTTP requests and thus changing the overall health of the module, its containing plug-in, and the composite-application as a whole.  He last step is to expose an HTTP endpoint that can be invoked to determine the overall heath of the microservice.  This is accomplished by adding the following to the *Program.cs* file:

``` bash
```

``` C#
// ..

app.UseSerilogRequestLogging();

app.UseHttpsRedirection();
app.UseRouting();
app.UseAuthorization();

app.MapHealthCheck();   // <-- Add this line
app.MapControllers();

// ..
```

Based on the two defined plug-in modules, the following will submit several HTTP request to change the health-check status of the modules and view associated logs written for non-healthy statuses.  

### View Healthy Microserivce Status

### Place Application Plug-In Module into Degraded State

### Place Infrastructure Plug-In Module into Degraded State

### Place Infrastructure Plug-In Module into Unhealthy State

## Startup Check

## Readiness Check

