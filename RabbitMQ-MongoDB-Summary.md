# RabbitMQ - MongoDB Integration Plugin
The NetFusion.RabbitMQ.MongoDB plugin provides implementations for interfaces defined with in the NetFusion.RabbitMQ assembly.  Each implementation stores metadata needed by the NetFusion.RabbitMQ plugin within MongoDB.  Other databases can be supported by providing implementations based on other database technologies.

## Broker Configuration Metadata
The RabbitMQ plugin monitors the connections to the broker and attempts to reconnect if the connection is lost.  If configured behind a load balancer, the plugin could be reconnected to another broker instance.  If this is the case, the exchanges and queues might not be current on the new instance.  When reconnecting, the RabbitMQ plugin will create all saved exchanges and queues.  The NetFusion.RabbitMQ plugin defines the IBrokerMetaRepository interface that can be implemented for a specific database technology.  The NetFusion.RabbitMQ.MongoDB plugin provides an implementation for MongoDB.

Configure the MongoDB based repository by completing the following steps.  These tests assume that you have been following to tutorial.
* Navigate to the StartApp directory.
* dotnet add ./src/Demo.Infrastructure/Demo.Infrastructure.csproj package NetFusion.RabbitMQ.MongoDB

* Within an existing or new PluginModule, add the following repository registration:

```C#
```

* Add the following configuration to the appsettings.JSON file of the host.  The WebApiHost project is the host for the tutorial.

```JSON
```