# RabbitMQ - MongoDB Integration
The NetFusion.RabbitMQ.MongoDB plug-in provides implementations for interfaces defined with in the NetFusion.RabbitMQ assembly.  Each implementation stores metadata needed by the NetFusion.RabbitMQ plugin within MongoDB.  Other databases can be supported by providing implementations of these interfaces based on other database technologies.

## Broker Configuration Metadata
The RabbitMQ plugin monitors the connections to the broker and attempts to reconnect if the connection is lost.  If configured behind a load balancer, the plugin could be reconnected to another broker instance.  If this is the case, the exchanges and queues might not be current on the new instance.  When reconnecting, the RabbitMQ plug-in will create all saved exchanges and queues.  The NetFusion.RabbitMQ plug-in defines the **IBrokerMetaRepository** interface that can be implemented for a specific database technology.  

Configure the MongoDB based repository by completing the following steps.  These steps assume that you have been following to tutorial.

* Navigate to the StartApp directory.
* dotnet add ./src/Demo.Infrastructure/Demo.Infrastructure.csproj package NetFusion.RabbitMQ.MongoDB

* Within an existing or new **PluginModule**, add the following repository registration.  If the tutorial is being followed, this registration can be placed within the **RepositoryModule** located within the Demo.Infrastructure project's "Repositories" directory.

```C#
using Autofac;
using NetFusion.Bootstrap.Plugins;
using NetFusion.RabbitMQ.Core;

namespace Demo.Infrastructure.Repositories
{
	public class RepositoryModule : PluginModule
	{
		 public override void RegisterComponents(ContainerBuilder builder)
        {
            
            builder.RegisterType<NetFusion.RabbitMQ.MongoDB.Metadata.BrokerMetaRepository>()
                .As<IBrokerMetaRepository>()
                .SingleInstance();
        }
    }
}
```

* Add the following configuration to the appsettings.json file of the host.  The WebApiHost project is the host for the tutorial. 

```JSON
{
  "netfusion": {
    "plugins": {

      "mongoDB": {
        "integration": {
          
          "brokerMetadata": {
            "MongoUrl": "mongodb://localhost:27017",
            "DatabaseName": "WebApiHost-Metadata",
            "CollectionName": "BrokerMetadata"
          }
        }
      },

    }
  }
}
```

Assuming there are exchanges defined the metadata will be written to the database when the application host bootstraps.  Below shows the document containing the metadata:

![IMAGE](./img/integration/rabbitmq-mongodb/ExchangeMetadata.png)