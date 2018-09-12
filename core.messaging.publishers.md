# Messaging - Publishers

Message publishers are responsible for delivering messages to consumers.  There can be multiple registered publishers used to dispatch messages.  By default, the *InProcessMessage* publisher is registered and is responsible for delivering messages to subscribers contained within the same process and the publisher.  This is the publisher used by the messaging code examples.

Additional message publishers can be added to dispatch messages to external subscribers using technologies such as *RabbitMQ* and/or *Redis*.  Moving the determination of how a message is delivered from the *IMessagingService* implementation to publishers provides a single unified interface for sending commands and publishing domain-events to multiple destinations.

The following code shows clearing all default message publishers and manually adding a publisher used for demonstration.  The demonstration publisher simply logs the correlation ID of the message.

Create the following message publisher:

* $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.Messaging
* $ > ./src/Demo.Infra/ExamplePublisher.cs
* $ nano ./src/Demo.Infra/ExamplePublisher.cs

```C#
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging;
using NetFusion.Common.Extensions;
using NetFusion.Messaging.Core;
using NetFusion.Messaging.Types;

namespace Demo.Infra
{
    public class ExamplePublisher : MessagePublisher
    {
        private readonly ILogger<ExamplePublisher> _logger;
        public override IntegrationTypes IntegrationType => IntegrationTypes.Internal;

        public ExamplePublisher(ILogger<ExamplePublisher> logger)
        {
            _logger = logger;
        }

        public override Task PublishMessageAsync(IMessage message, CancellationToken cancellationToken)
        {
            _logger.LogDebug($"Message Correlation ID ==> {message.GetCorrelationId()}");
            _logger.LogDebug(message.ToIndentedJson());

            return Task.CompletedTask;
        }
    }
}
```

Next, add the *ExamplePublisher* to the bootstrap configuration using the *MessageDispatchConfig* application container configuration as follows:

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

Test the above configuration by completing the following:

1. Create the following test domain-event:

* $ > ./src/Demo.Domain/Events/NewCustomerDomainEvent.cs
* $ nano ./src/Demo.Domain/Events/NewCustomerDomainEvent.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class RegistrationDomainEvent : DomainEvent
    {
        public string FirstName { get; }
        public string LastName { get; }

        public RegistrationDomainEvent(string firstName, string lastName)
        {
            FirstName = firstName;
            LastName = lastName;
        }
    }
}
```

2. Create the following test WebApi controller:

* $ > ./src/Demo.WebApi/Controllers/ExtensionsController.cs
* $ nano ./src/Demo.WebApi/Controllers/ExtensionsController.cs

```C#
using System.Threading.Tasks;
using Demo.Domain.Events;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/messaging/extensions")]
    public class ExtensionsController : Controller
    {
        private readonly IMessagingService _messaging;

        public ExtensionsController(IMessagingService messaging)
        {
            _messaging = messaging;
        }

        [HttpGet ("new-customer")]
        public Task TestPublisher()
        {
            var registration = new RegistrationDomainEvent("Lisa", "Smith");
            return _messaging.PublishAsync(registration);
        }
    }
}
```

3. Invoke test controller URL:

* dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj
* $ curl http://localhost:5000/api/messaging/extensions/new-customer

Then verify that the log message written by the example publisher is written to the console:

![image](./img/messaging/publisher.console.log.png)