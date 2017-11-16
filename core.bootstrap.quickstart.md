**Quick-Setup**
Complete the following steps to create a WebApi host and a single application centric plugin using the CLI.  Once completed, Visual Studio Code on Linux, Mac, and Windows can be used for development.  If developing on Windows or a Mac, Visual Studio can be used to complete the below steps from the IDE.

1. Create project structure:
	$ mkdir StarterApp
	$ cd StarterApp
	$ mkdir src
	$ dotnet new sln
	
2. Create WebApi Host:
	$ dotnet new webapi --output ./src/WebApiHost
	$ dotnet sln add ./src/WebApiHost/WebApiHost.csproj
	
3. Create Application Component (Usually will have an application component for each of the following (API, Domain, Application, and Infrastructure):
	$ dotnet new classlib --output ./src/Demo.App
	$ dotnet sln add ./src/Demo.App/Demo.App.csproj

4. Install NetFustion.Bootstrap
	$ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.Bootstrap
	$ dotnet add ./src/WebApiHost/WebApiHost.csproj package Autofac.Extensions.DependencyInjection
	$ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.BootStrap
	
5. Define Plug-in Manifests
	$ > ./src/WebApiHost/Manifest.cs
	$ > ./src/Demo.App/Manifest.cs
	$ > nano ./src/WebApiHost/Manifest.cs
	
```C#
using NetFusion.Bootstrap.Manifests;

namespace WebApiHost
{
    public class HostManifest : PluginManifestBase,
        IAppHostPluginManifest
    {
        public string PluginId => "{C43F7283-4F2D-4F63-A3E5-A53E4FD7861C}";
        public string Name => "Example WebApi Host";
        public string Description => "Test WebApi host application with REST based routes.";
    }
}
```
	
	$ > nano ./src/Demo.App/Manifest.cs

```C#
using NetFusion.Bootstrap.Manifests;

namespace Demo.App
{
    public class Manifest : PluginManifestBase,
    IAppComponentPluginManifest
  {
    public string PluginId => "{1E394149-3188-4F6C-A310-AF2114425334}";
    public string Name => "Application Services";
    public string Description => "The plugin containing application services.";
  }
}
```

6. Add bootstrap code to host:
	$ mkdir ./src/WebApiHost/Bootstrap
	$ > ./src/WebApiHost/Bootstrap/AppContainerSetup.cs
	$ nano ./src/WebApiHost/Bootstrap/AppComponentSetup.cs
	
```C#
using Autofac.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Container;
using NetFusion.Bootstrap.Configuration;
using Microsoft.Extensions.Configuration;

namespace WebApiHost.Bootstrap
{
  public static class AppContainerSetup
  {
    public static void Bootstrap(IServiceCollection services) 
    {
      var typeResolver = new TypeResolver("WebApiHost", "Demo.*");
      var configuration = CreateConfiguration();

      AppContainer.Create(typeResolver)
        .WithConfig(configInit: (EnvironmentConfig envConfig) => {
          envConfig.UseConfiguration(configuration);
        })
        .WithConfig((AutofacRegistrationConfig config) => {
          config.Build = builder => 
          {
            builder.Populate(services);
          };
        })
        .Build()
        .Start();
    }

    private static IConfiguration CreateConfiguration() 
    {
      var configBuilder = new ConfigurationBuilder();
      configBuilder.AddDefaultAppSettings();
      configBuilder.AddEnvironmentVariables();
      return configBuilder.Build();
    }
  }
}
```	
	$ > ./src/WebApiHost/Start.cs
	$ nano ./src/WebApiHost/Start.cs
	
```C#
using System;
using Autofac.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using WebApiHost.Bootstrap;

namespace WebApiHost
{
    public class Startup
    {
        // This method gets called by the runtime. Use this method to add services to the container.
        public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            services.AddMvc();

            AppContainerSetup.Bootstrap(services);
            return new AutofacServiceProvider(AppContainer.Instance.Services);
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(
            IApplicationBuilder app, 
            IHostingEnvironment env, 
            IApplicationLifetime applicationLifetime, 
            ILoggerFactory loggerFactory)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            applicationLifetime.ApplicationStopping.Register(OnShutdown);
            app.UseMvc();
        }

        private void OnShutdown() 
        {
          AppContainer.Instance.Stop();
        }
    }
}
```
	
7. Restore and Run to verify:
	$ dotnet restore
	$ dotnet run --project ./WebApiHost/WebApiHost.csproj