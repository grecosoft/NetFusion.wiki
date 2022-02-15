# Plug-In Health and Status Checks

NetFusion integrates checking the overall health of a microservice into its defined plug-in architecture.  Since a microservice is composed of plug-ins and modules, they provide the ideal location for detecting the overall health of a microservice.  

| NuGet Packages | NetFusion.Bootstrap, NetFusion.Web.Mvc                       |
| -------------- | ------------------------------------------------------------ |
| Types          | HealthEndpointExtensions, IModuleHealthCheck, CompositeAppHealthCheck,  PluginHeathCheck, ModuleHealthCheck, HealthAspectCheck, HealthCheckStatusType |
| Sample Code    | [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/HealthCheck) |

## Health Checks

Modules within a plug-in can contribute in determining the overall health of the microservice by implementing the *IModuleHealthCheck* interface.  Modules implementing this interface have the *CheckModuleAspectsAsync* method invoked and passed an instance of the *ModuleHealthCheck* class.  The *ModuleHealthCheck* instance is used to record the current health of specific aspects managed by the module.  The overall health of a plug-in is represented by the *PluginHealthCheck* class and is based on the most severe *HealthCheckStatusType* recorded by it contained plug-in modules.  Similarly, the overall health a microservice is represented by the *CompositeAppHealthCheck* class and is based on the most severe *HealthCheckStatusType* recorded by the plug-ins from which the composite-application was built.

### Health Check Example

This example will define an application and infrastructure plug-in modules used to determine the current health of the microservice.  Health checks are commonly used when running a microservice within an component orchestrator such as Kubernetes or behind a load-balancer.  When this is the case, messages are only sent to microservice instances reporting a healthy status.

Within the *Demo.App* project, define the following plug-in module service and module implementation:

``` bash
nano ./src/Components/Demo.App/Services/IRunningServicesMonitor.cs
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
nano ./src/Components/Demo.App/Plugin/Modules/ServiceModule.cs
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
            HealthAspectCheck aspect = _runningServices.Count switch
            {
                <= 4 => HealthAspectCheck.ForHealthy("Running-Services", _runningServices.Count.ToString()),
                <= 8 => HealthAspectCheck.ForDegraded("Running-Services", _runningServices.Count.ToString()),
                > 8 => HealthAspectCheck.ForUnhealthy("Running-Services", _runningServices.Count.ToString())
            };

            if (aspect != null)
            {
                healthCheck.RecordAspect(aspect);
            }

            return Task.CompletedTask;
        }

        public void AddRunningService(string serviceId)
        {
            _runningServices.Push(serviceId);
        }

        public string RemoveRunningService()
        {
            return _runningServices.TryPop(out var serviceId) ? serviceId : null;
        }
    }
}
```

This plug-in module implements a service interface named:  *IRunningServicesMonitor* that will be injected into a MVC controller so the number of running services can be changed at runtime varying the overall health of the module.  Next, create a similar service and module within the Demo.Infra project:

``` bash
nano ./src/Components/Demo.App/Services/IRunningRepositoryMonitor.cs
```

``` C#
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Services;

public interface IRunningRepositoryMonitor : IPluginModuleService
{
    void AddRunningRepo(string repositoryId);
    string RemoveRunningRepo();
}
```

``` bash
nano ./src/Components/Demo.Infra/Plugin/Modules/RepositoryModule.cs
```

``` C#
using System.Collections.Concurrent;
using System.Threading.Tasks;
using Demo.App.Services;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Catalog;
using NetFusion.Bootstrap.Health;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra.Plugin.Modules
{
    public class RepositoryModule : PluginModule,
        IRunningRepositoryMonitor,
        IModuleHealthCheck
    {
        private readonly ConcurrentStack<string> _runningRepositories = new();
        
        public override void ScanForServices(ITypeCatalog catalog)
        {
            catalog.AsImplementedInterface("Repository", ServiceLifetime.Scoped);
        }

        public Task CheckModuleAspectsAsync(ModuleHealthCheck healthCheck)
        {
            HealthAspectCheck aspect = _runningRepositories.Count switch
            {
                <= 2 => HealthAspectCheck.ForHealthy("Running-Repos", _runningRepositories.Count.ToString()),
                <= 4 => HealthAspectCheck.ForDegraded("Running-Repos", _runningRepositories.Count.ToString()),
                > 4 => HealthAspectCheck.ForUnhealthy("Running-Repos", _runningRepositories.Count.ToString())
            };

            if (aspect != null)
            {
                healthCheck.RecordAspect(aspect);
            }

            return Task.CompletedTask;
        }
        
        public void AddRunningRepo(string repositoryId)
        {
            _runningRepositories.Push(repositoryId);
        }

        public string RemoveRunningRepo()
        {
            return _runningRepositories.TryPop(out var serviceId) ? serviceId : null;
        }
    }
}
```

With the plug-in modules defined, a test MVC controller will be declared injecting the *IRunningServicesMonitor* and *IRunningRepositoriesMontor* services.

``` bash
nano ./src/Demo.WebApi/Controllers/HealthMonitorController.cs
```

``` C#
using Demo.App.Services;
using Microsoft.AspNetCore.Mvc;

namespace Demo.WebApi.Controllers;

[Route("api/health-monitor")]
public class HealthMonitorController : ControllerBase
{
    private readonly IRunningServicesMonitor _servicesMonitor;
    private readonly IRunningRepositoryMonitor _repositoryMonitor;
    
    public HealthMonitorController(
        IRunningServicesMonitor serviceMonitor,
        IRunningRepositoryMonitor repositoryMonitor)
    {
        _servicesMonitor = serviceMonitor;
        _repositoryMonitor = repositoryMonitor;
    }

    [HttpPost("services/{serviceId}")]
    public IActionResult AddService([FromRoute]string serviceId)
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
    
    [HttpPost("repositories/{repositoryId}")]
    public IActionResult AddRepository([FromRoute]string repositoryId)
    {
        _repositoryMonitor.AddRunningRepo(repositoryId);
        return Ok();
    }

    [HttpDelete("repositories")]
    public IActionResult RemoveRepository()
    {
        string serviceId = _repositoryMonitor.RemoveRunningRepo();
        if (serviceId == null)
        {
            return NotFound();
        }

        return Ok(serviceId);
    }
}
```

At this point, we have two modules that determine the overall state of the microservice based on the data it maintains.  This sample data can be modified by invoking HTTP requests and thus changing the overall health of the module, its containing plug-in, and the composite-application as a whole.  The last step is to expose an HTTP endpoint that can be invoked to determine the overall heath of the microservice.  This is accomplished by adding the following to the *Program.cs* file:

``` bash
nano ./src/Demo.WebApi/Program.cs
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

This example shows the case when both plug-in modules report being healthy after changing their state to still be within a healthy range.  Start the running host:

``` bash
cd src/Demo.WebApi/
dotnet run
```

User PostMan or Curl to submit a request to each of the modules and validate that the overall health of the service is still healthy:

``` bash
curl -X POST http://localhost:5000/api/health-monitor/services/Service-1
curl -X POST http://localhost:5000/api/health-monitor/repositories/Repo-1
curl http://localhost:5000/mgt/health-check --verbose
```

![IMAGE](./img/health-check/healthy-state.png)

### Place Application Plug-In Module into Degraded State

This example will be four more requests to the services module to transition its state to degraded:

``` bash
for _ in {1..4}; do echo "$(curl -X POST http://localhost:5000/api/health-monitor/services/Service)"; done
curl http://localhost:5000/mgt/health-check --verbose
```

![IMAGE](img/health-check/state-degraded.png)

A detailed log is written when a microservice is determined to be unhealthy or degraded.  Currently, the *ServicesModule* within the application plug-in is currently has a degraded state and the RepositoryModule within the infrastructure plug-in is health.  The following shows the log details:

![IMAGE](./img/health-check/state-degraded-log.png)

### Place Infrastructure Plug-In Module into Unhealthy State

``` bash
for _ in {1..4}; do echo "$(curl -X POST http://localhost:5000/api/health-monitor/repositories/Repo)"; done
curl http://localhost:5000/mgt/health-check --verbose
```

After the module contained within the infrastructure plug-in is transitioned to an unhealthy state, the log will appear as follows:

![INPUT](./img/health-check/state-unhealthy-log.png)

### Restore Both Plug-In Modules to Health State

Execute the following to return both plugin-in modules to report a health state:

``` bash
for _ in {1..4}; do echo "$(curl -X DELETE http://localhost:5000/api/health-monitor/services)"; done
for _ in {1..4}; do echo "$(curl -X DELETE http://localhost:5000/api/health-monitor/repositories)"; done
curl http://localhost:5000/mgt/health-check --verbose
```

![IMAGE](./img/health-check/healthly-state-restored.png)

After the above HTTP requests are made, the overall state of the composite-application returns a HTTP Status of 200.

## Startup Check

An endpoint is also exposed to check if the composite-application has finished starting.  Container orchestration services such as Kubernetes can be configured to check if a given microservice has finished starting and can begin receiving requests.  This example will insert an intentional 20 second delay within the application plugin-in module.

``` bash
nano ./src/Components/Demo.App/Plugin/Modules/ServiceModule.cs
```

Add the following method override:

``` C#
 protected override Task OnStartModuleAsync(IServiceProvider services)
 {
   return Task.Delay(TimeSpan.FromSeconds(20));
 }
```

Next, open a query window and enter the following command without running:

``` bash
curl http://localhost:5000/mgt/startup-check --verbose
```

Start the service by executing the following:

``` bash
cd src/Demo.WebApi/
dotnet run
```

Continue running the curl command until a HTTP status 200 result code is returned.  Until the service is bootstrapped, a HTTP status code of 403 will be returned.  

![IMAGE](./img/health-check/start-status-check.png)

Most container orchestration platforms, such as Kubernetes, will only check the startup status after it has deployed a new container running a Microserivce.  After the service has indicated that it has started, the status status check will not be invoked again.  

## Readiness Check

Unlike the health-check which can indicate a possible unrecoverable microservice, a readiness check indicates the Microserivce is healthy but should not currently have any requests routed.  Container orchestrators such as Kubernetes distinguishes between health and readiness checks since an unhealthy microservice will be recreated after a specific number of negative health checks.  If a given Microserivce needs to perform some dedicated processing or needs to have maintenance completed, the service can report that it is not ready so requires will be routed to other services within the cluster.

The current readiness status of a microservice can be changed by calling the method named *ToggleReadyStatus* on the *ICompositeApp* contract.  This example will simply expose an API that will delegate to this method to illustrate how the current readiness state can be queried.

Add the following method to the *HealthMonitor* controller:

``` bash
nano ./src/Demo.WebApi/Controllers/HealthMonitorController.cs
```

``` C#
using Demo.App.Services;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Bootstrap.Container;

namespace Demo.WebApi.Controllers;

[Route("api/health-monitor")]
public class HealthMonitorController : ControllerBase
{
    private readonly ICompositeApp _compositeApp;
    private readonly IRunningServicesMonitor _servicesMonitor;
    private readonly IRunningRepositoryMonitor _repositoryMonitor;
    
    public HealthMonitorController(
        ICompositeApp compositeApp,
        IRunningServicesMonitor serviceMonitor,
        IRunningRepositoryMonitor repositoryMonitor)
    {
        _compositeApp = compositeApp;
        _servicesMonitor = serviceMonitor;
        _repositoryMonitor = repositoryMonitor;
    }

  	// ...

    [HttpPut("ready-status/toggle")]
    public IActionResult ToggleReadinessState() => Ok(_compositeApp.ToggleReadyStatus());
}
```

``` bash
```

Next, update the service's *Program.cs* file to expose and API that can be used to query the current readiness status:

``` bash
```

``` C#
app.MapHealthCheck();
app.MapStartupCheck();
app.MapReadinessCheck();	// <-- Add this line
app.MapControllers();
```

Request the current readiness status by running the service and making the following HTTP requests:

``` bash
curl http://localhost:5000/mgt/ready-check --verbose
```

Sense there is a 20 second delay in the service module, the service will return an HTTP 403 status code indicating that it is not ready until after the service fully starts.  Once started, the service will return a HTTP 200 status code.  After the service is started and returns a ready status, execute the following to toggle the current status of the service:

``` bash
curl -X PUT http://localhost:5000/api/health-monitor/ready-status/toggle
curl http://localhost:5000/mgt/ready-check --verbose
curl -X PUT http://localhost:5000/api/health-monitor/ready-status/toggle
curl http://localhost:5000/mgt/ready-check --verbose
```

## Notes

When configuring the endpoints exposed by the service, default values are used for the returned HTTP status codes and the URL used to query each of that statuses.  Both of these values can be overridden when calling each of the following methods with parameters:

* app.MapHealthCheck();
* app.MapStartupCheck();
* app.MapReadinessCheck();

``` C#
app.MapHealthCheck("/state/health", notHealthyStatus: 418);
```





