The same ___DomainEvent___ and ___Command___ derived messages types are also published to RabbitMQ as they are for in-process message dispatching.  All message types implement the ___IAttributedEntity___ interface allowing dynamic properties to be associated with a message.  These dynamic properties are used to store limited information pertaining to the RabbitMQ implementation.  They can also be used by publishers to add application specific properties without having them statically defined.   

When serializing to JSON, these dynamic properties should be limited to primitive .NET types and not complicated object structures or hierarchies.  In general, messages should contain only the information that consumers need to complete their processing of the message.  More complex properties can be used when using binary serialization - but this is not recommended.  In other words, ___KEEP IT SIMPLE!!!___

## Serialization
By default, the NetFusion.RabbitMQ plug-in will register a JSON and Binary serializers.  The serialization to be used when publishing a message can be specified if multiple locations.  The following is the order in which the search happens:
  * If the serialization type is specified for a specific message, this serialization format will be used.
  * If an exchange definition specifies the serialization and overrides the base value, then the specified format will be used.
  * If the serialization type has not been specified, then the default exchange serialization type of JSON is used.

The content-type values representing JSON and Binary can be access using the ___SerializerTypes___ properties.

To specify the content type for a specific message, the publisher sets it as follows:



## Exchange Predicates
Exchange predicates allows domain-entity scripts, stored external to the application, to be applied at runtime to the message being published.  A predicate property can be specified for a exchange and the message will only be delivered to the exchange if the value evaluates to true for the message.  This allows simple expressions to be associated with exchanges that determine if a message should be published to the exchange.  If the predicate is specified and true, the message will be published to the exchange and the normal RabbitMQ routing logic is applied.

## Exchange Recovery
When running multiple instances of RabbitMQ brokers, behind a load balancer for fail-over to a backup instance, it is important that when the Producers and Consumers reconnect to the new instance that all exchanges are recreated.  Both Producers and Consumers need to know about each other's exchanges and queues so they are be recreated.  This is accomplished by storing the exchange and queue metadata within a central location.  By default, the metadata is not saved.  To enable saving, install the following Nuget package:

![image](./img/Nuget-NetFusion.Integration.png)

Once installed, the plug-in will register a repository based on MongoDB and store the metadata in the following collection:  NetFusion.BrokerMeta within the NetFusion database.  When the RabbitMQ plug-in detects a connection failure, it will attempt to reconnect and recreate the exchanges and queues from the metadata stored for the all used brokers.

![image](./img/rabbitmq/Mongo-ExchangeMetadata.png)

## Exchange Types
### Topic Exchanges
### Direct Exchanges
### Fanout Exchanges
### Work Queue Exchanges
### RPC Exchanges


