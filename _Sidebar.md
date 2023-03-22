## NetFusion

* **[Quick Start](./quick.start)**
* **[Microservice Template](./microservice.solution.template)**
* **[References](./references)**

## NetFusion-Core

* **Bootstrap**
  [(Design)](./bootstrap.design)
  * [Overview](bootstrap.overview)
  * [Plugins](bootstrap.plugins)
  * [Builder](bootstrap.builder)
  * [Logging](bootstrap.logging)
  * ***Modules***
      * [Initialization](bootstrap.module.initialization)
      * [Services](bootstrap.module.services)
      * [Known-Types](bootstrap.module.knowntypes)
      * [Service Registration](bootstrap.module.service.registration)
      * [Logging](bootstrap.module.logging)
      * [Execution](bootstrap.module.execution)
* **Settings**
  * [Overview](./core.settings.overview)
* **Monitoring**
  * [Setup](core-monitoring-setup)
  * [Health-Check](core-monitoring-health)
  * [Startup Check](core-monitoring-startup)
  * [Readiness Check](core-monitoring-readiness)

* **CQRS**
  * ***Messaging*** 
    [(Design)](./core.messaging.design)
    * [Messaging Overview](./core.messaging.overview)
    * [Commands](./core.messaging.commands)
    * [Domain Events](./core.messaging.domain-events)
    * [Message Publishers](./core.messaging.publishers)
    * [Message Enrichers](./core.messaging.enrichers)
  * ***Queries***
    [(Design)](./core.query.design)
    * [Queries Overview](./core.queries.overview)
    * [Query Filters](./core.queries.filters)
* **Validation**
  * [Overview](./base.validation.overview)
* **Mappings**
  * [Overview](./base.mapping.overview)

## NetFusion-Integration

* **Serialization**
  * [Overview](./integration.serialization.overview)

* **Azure Service Bus**
	* [Setup](./integration-servicebus-setup)
	* [Queues](./integration-servicebus-queues)
	* [Queues-With Response](./integration-servicebus-queues-responses)
	* [Queues-With Service](./integration-servicebus-queues-service)
	* [Topics / Subscriptions](./integration-servicebus-topics) 
	* [Topics / Subscriptions-With Filters](./integration-servicebus-topic-filters) 
	* [RPC Messaging Style](./integration-servicebus-rpc)

* **RabbitMQ**
  * [Setup](./integration-rabbitmq-setup)
  * [Direct Exchanges](./integration-rabbitmq-direct)
  * [Topic Exchanges](./integration-rabbitmq-topic)
  * [Fanout Exchanges](./integration-rabbitmq-fanout)
  * [Work Queues](./integration-rabbitmq-workqueue)
  * [Work Queues-With Response](./integration-rabbitmq-workqueue-response)
  * [Work Queues-With Service](./integration-rabbitmq-workqueue-service)
  * [RPC Messaging Style](./integration-rabbitmq-rpc)

* **Redis**
  * [Overview](./integration.redis.overview)

* **MongoDB**
  * [Overview](./integration.mongodb.overview)
  * [Example](./integration.mongodb.example)

* **Roslyn**
  * [Scripting](./integration.scripting.roslyn)

## NetFusion-Web

* **REST/HAL**
	[(Design)](./web.rest.design)
  * [Overview](./web.rest.overview)
  * [Server Overview](./web.rest.server.overview)
  * [Server Examples](./web.rest.server.examples)
  * [Client Overview](./web.rest.client.overview)

## Tools

* **Templates**
  * [Microservice](./tools.dotnet.templates.microservice)

## Software Patterns
[Microservice Summary](./design.patterns.microservices)
