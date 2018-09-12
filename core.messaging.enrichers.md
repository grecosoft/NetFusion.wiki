# Messaging - Enrichers

Message enrichers are classes that can be registered during the bootstrap process and called before a message is published.  These classes are used to add properties to the message before it is sent to all registered message publishers.  By default two enrichers are added that set the date the event was published and a correlation value.  Since messages are based on the *IAttributedEntity* interface, messages support a dynamic set of values to which enrichers can add values.

The following example will add the computer name to each published message.  Note that is example is a continuation of the code created in the *Message Publishers* section of the documentation.

Add the following class to the Demo.App project.

* $ > ./src/Demo.Infra/MachineNameEnricher.cs
* $ nano ./src/Demo.Infra/MachineNameEnricher.cs

```C#
using System;
using System.Threading.Tasks;
using NetFusion.Messaging.Types;
using NetFusion.Messaging.Enrichers;

namespace Demo.Infra
{
    public class MachineNameEnricher : MessageEnricher
    {
        public override Task Enrich(IMessage message)
        {
            AddMessageProperty(message, "MachineName", Environment.MachineName);
            return base.Enrich(message);
        }
    }
}
```

Enrichers need to be registered during the bootstrap process as follows:

* $ nano ./src/Demo.WebApi/Startup.cs

```C#
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using NetFusion.Bootstrap.Container;
using System;
using NetFusion.Bootstrap.Configuration;
using NetFusion.Messaging.Config;
using Demo.Infra;

namespace Demo.WebApi
{
    // Configures the HTTP request pipeline and bootstraps the NetFusion 
    // application container.
    public class Startup
    {
        private readonly IConfiguration _configuration;
        private readonly ILoggerFactory _loggerFactory;

        public Startup(IConfiguration configuration, ILoggerFactory loggerFactory)
        {
            _configuration = configuration ?? throw new ArgumentNullException(nameof(configuration));
            _loggerFactory = loggerFactory ?? throw new ArgumentNullException(nameof(loggerFactory)); 
        }

        public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            // Support REST/HAL based API responses.
            services.AddMvc(options => {

            });

            // Create and NetFusion application container based on Microsoft's abstractions:
            var builtContainer = CreateAppContainer(services, _configuration, _loggerFactory);

            // Start all modules in the application container and return created service-provider.
            // If an open-source DI container is needed, this is where it would be populated and returned.
            builtContainer.Start();
            return builtContainer.ServiceProvider;
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            IApplicationLifetime applicationLifetime)
        {
            // This registers a method to be called when the Web Application is stopped.
            // In this case, we want to delegate to the NetFusion AppContainer so it can
            // safely stopped.
            applicationLifetime.ApplicationStopping.Register(OnShutdown);

            app.UseAuthentication();
            app.UseMvc();
        }

        // Creates a NetFusion application container used to populate the service-collection 
        // for a set of discovered plug-ins.
        private IBuiltContainer CreateAppContainer(IServiceCollection services, IConfiguration configuration, ILoggerFactory loggerFactory)
        {
            // Creates an instance of a type resolver that will look for plug-ins within 
            // the assemblies matching the passed patterns.
            var typeResolver = new TypeResolver(
                "Demo.WebApi",
                "Demo.*");

            return services.CreateAppBuilder(configuration, loggerFactory, typeResolver)
                .Bootstrap(c => {
                        c.WithConfig<MessageDispatchConfig>(dc => {
                        dc.ClearMessagePublishers();
                        dc.AddMessagePublisher<ExamplePublisher>();
                        dc.AddMessageEnricher<MachineNameEnricher>();
                    });

                    c.WithServices(reg =>
                     {
                         //  Any additional services or overrides can be registered here.
                     });
                })
                .Build();
        }

        private static void OnShutdown()
        {
            AppContainer.Instance.Dispose();
        }
    }
}
```

Note that the above code is adding the new enricher but not first clearing.  The *NetFusion.Messaging* plugin automatically adds the *DateReceivedEnricher* and *CorrelationEnricher* and must first be cleared if not desired.  Enrichers can be cleared by calling *ClearMessageEnrichers*.

Test the above configuration by invoking the test controller:

* dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj
* $ curl http://localhost:5000/api/messaging/extensions/new-customer

Then verify that the log message written by the example publisher to the console.  Since the *ExamplePublisher* logs the messages as JSON, you should see the newly added property containing the machine name:

![image](./img/messaging/enricher.console.log.png)