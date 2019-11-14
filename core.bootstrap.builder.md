# Container Builder

Before discussing the details of creating plugins, this section explains how plugins are added to the .NET Core Host.  Plugins are nothing more than classes used to organize code to be executed before the host starts.  

| nuget    | NetFusion.Builder                                     |
| -------- | ----------------------------------------------------- |
| types    | IServiceCollection (Microsoft), ICompositeContainerBuilder, ICompositeApp |

---

![IMAGE](./img/lightbulb-icon.png)*Having a plugin library, such as provided by NetFusion, allows for reusable plugins to be bootstrapped and consistently configured.  Since plugins can be shared between Microservices, developer's productivity greatly increases.*  

---

## Adding Plugins

Great care has been taken so plugins can be added without changing how a typical .NET Host application is built.  Typically within the *ConfigureService* method is where the Host Application registers its services.  When reusing shared functionality among Microservices, the Host Application often has to understand the details required to register and configure the contained services.  This becomes a maintenance issue when a reusable assembly is used among several Microservices.

NetFusion solves this issue by encapsulating the initialization and configuration of a reusable services behind a concept of a plugin.  Instead of having to configure and register services, all the Host Application is responsible for is added the *Plugin* to the *Composite Application*.  Plugins are added by referencing the *ICompositeContainerBuilder* returned from the *CompositeContainer* extension method for Microsoft's well known *IServiceCollection* interface.  

After the plugins are added, and the *Compose* method is invoked on the *ICompositeContainerBuilder* interface, all plugins will have been called and their available services configured and added to the *IServiceCollection* DI Container.  These services can then be injected as normal into application specific components.

## Starting and Stopping Plugin Modules

After the Host Application has added the needed plugins and invoked the *Compose* method, the *IServiceCollection* will have been fully populated.  Before calling the *RunAsync* method on the Host, all plugin modules need to be started.  As part of the bootstrap process, a service named *IComposeApp* is registered within the DI container.  This interface represents the built application and provides methods for starting and stopping the plugins.  

When a plugin module starts is where external service calls can be made.  For example, when using the RabbitMQ plugin, one of its modules will create the needed queues and bindings to which in-process message handlers are bound.  Likewise, when a plugin module stops it can cleanup any needed external resources.

## Program.cs

The following shows the *Program* class with the additional code added to start and stop the composite application.  If the MIcroservice solution was created using the **[Microservice Solution Template](./microservice.solution.template)**, this code will have been added automatically.

```C#
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using NetFusion.Builder;

namespace Demo.WebApi
{
    // Initializes the application's configuration and logging then delegates 
    // to the Startup class to initialize HTTP pipeline related settings.
    public class Program
    {
        public static async Task Main(string[] args)
        {
            IWebHost webHost = BuildWebHost(args);
            
            var compositeApp = webHost.Services.GetService<ICompositeApp>();
            var lifetime = webHost.Services.GetService<IApplicationLifetime>();

            lifetime.ApplicationStopping.Register(() =>
            {
                compositeApp.Stop();
            });
                  
            await compositeApp.StartAsync();
            await webHost.RunAsync();    
        }

        private static IWebHost BuildWebHost(string[] args) 
        {
            return WebHost.CreateDefaultBuilder(args)
                .ConfigureAppConfiguration(SetupConfiguration)
                .ConfigureLogging(SetupLogging)    
                .UseStartup<Startup>()
                .Build();
        }

        private static void SetupConfiguration(WebHostBuilderContext context, 
            IConfigurationBuilder builder)
        {
            builder.AddAppSettings(context.HostingEnvironment);
        }

        private static void SetupLogging(WebHostBuilderContext context, 
            ILoggingBuilder builder)
        {
            builder.ClearProviders();

            if (context.HostingEnvironment.IsDevelopment())
            {
                builder.AddDebug().SetMinimumLevel(LogLevel.Debug);
                builder.AddConsole().SetMinimumLevel(LogLevel.Debug);
            }
            else
            {
                builder.AddConsole().SetMinimumLevel(LogLevel.Warning);
            }
        }
    }
}
```

## Startup.cs

The following shows the *Startup* class's *ConfigureService* method accessing the *ICompositeAppBuilder* to which the needed Plugin's are added.   If the MIcroservice solution was created using the **[Microservice Solution Template](./microservice.solution.template)**, this code will have been added automatically.  The solution template does not add any technology specific plugins and only those needed by most created services. 

```C#
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Builder;
using NetFusion.Messaging.Plugin;
using NetFusion.Rest.Server.Plugin;
using NetFusion.Settings.Plugin;
using NetFusion.Web.Mvc.Plugin;
using Demo.App.Plugin;
using Demo.Domain.Plugin;
using Demo.Infra.Plugin;
using Demo.WebApi.Plugin;
using Demo.Core.Plugin;

namespace Demo.WebApi
{
    // Configures the HTTP request pipeline and bootstraps the NetFusion
    // application container.
    public class Startup
    {
        // Microsoft Abstractions:
        private readonly IConfiguration _configuration;

        public Startup(IConfiguration configuration)
        {
            _configuration = configuration;
        }
        
        public void ConfigureServices(IServiceCollection services)
        {
            services.CompositeContainer(_configuration)
                .AddSettings()
                .AddMessaging()
                .AddWebMvc(config =>
                {
                    config.EnableRouteMetadata = true;
                })
                .AddRest()
 
                .AddPlugin<CorePlugin>()
                .AddPlugin<InfraPlugin>()
                .AddPlugin<AppPlugin>()
                .AddPlugin<DomainPlugin>()
                .AddPlugin<WebApiPlugin>()
                .Compose();

            services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
            services.AddCors();
            
            services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_2);
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        { 
            app.UseAuthentication();
            app.UseMvc();
        }
    }
}
```

# Summary

As shown above, the changes made to the common host classes are minimal.  Following sections will explain defining a plugin and how it is invoked during the bootstrap process.