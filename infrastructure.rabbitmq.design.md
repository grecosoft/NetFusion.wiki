# RabbitMQ Component Design

This section describes the three plugin modules that are part of the RabbitMQ Plugin.  The NetFusion RabbitMQ Plugin uses the open-source EasyNetQ client.  This client in turn is built on top of the official RabbitMQ Client providing better connection management and features for subscribing to queues.  The EasyNetQ library consists of a higher level API and a low level API that is closer to the official client library. 

NetFusion uses the connection and subscription higher level services.  However, the creation of exchanges and queues delegates to the library's low level API.  This allows creating message related items consistent across all NetFusion message related plugins.

## Bus Plugin Module

The Bus plugin module is responsible for managing connections to RabbitMQ hosts and looking up exchange and queue settings from the application's configuration.

![IMAGE](./img/rabbitmq/bus.component.design.png)

### BusSettings

* Settings stored as application configurations specifying the connections to RabbitMQ hosts.  Also contains exchange and queue settings that override any corresponding settings defined as defaults in code.

### BusModule

* Reads the *BusSettings* configuration and creates *IBus* instances for each configured RabbitMQ host.  Within the application configuration, each RabbitMQ host is identified by a string key value. Each *IBus* instance, representing a connection, is stored within a dictionary using the string key.
* Provides public API for obtaining a *IBus* instance by key for use by other modules.
* When creating each *IBus* instance, populates a set of descriptive properties from the state of the running Microservice.  These properties can be used to identify the application associated with the connection within the RabbitMQ Admin UI.
* Provides public API that can be called to override default properties for *ExchangeMeta* and *QueueMeta* instances with settings stored as application settings.

### EasyNetQ.IBus

* Interface defined by EasyNetQ representing a connection to RabbitMQ.

## Publisher Plugin Module

The publisher plugin module encapsulates all of the logic required to deliver messages having corresponding exchanges to RabbitMQ.

![IMAGE](./img/rabbitmq/publisher.component.design.png)

### PublisherModule

* Responsible for determining the exchange to which a message (command/domain-event) should be delivered when published.
* Application specific Microserivces provide implementations of *IExchangeRegistry* specifying for a given message type the exchange to which it should be delivered.  The class *ExchangeRegistryBase* provides a default implementation that can be derived providing methods used to associate a message with a Direct, Topic, WorkQueue, Fanout or RPC exchange.  Each message to exchange mapping is represented by the *ExchangeMeta* class.
* For each message with a corresponding exchange, the reference to the corresponding *ExchangeMeta* instance is stored within a dictionary keyed by the message type.  When a message is published, this dictionary is used to determine if the message has an associated exchange to which it should be delivered.
* For each RPC style queue, creates an instance of the *IRpcClient* used to deliver commands and monitor a corresponding reply queue for a correlated response.

### RabbitMqPublisher

* Extends *NetFusion.Messaging* plugin by providing an *IMessagePublisher* implementation that checks if the message being published has an associated exchange. 
* Delegates to the *PublisherModule* to determine if the message has an associated exchange and receives the corresponding *ExchangeMeta* object.
* After obtaining the message’s *ExchangeMeta* object, the associated *IPublisherStrategy* is called to deliver the message.  The associated *IPublisherStrategy* knows how to deliver the message based on the exchange type.

## Subscriber Module

The Subscriber Plugin Module encapsulates all of the message consuming concerns.  When a message is received from a queue, the associated in-process message handler is invoked just as if the publisher was local.

![IMAGE](./img/rabbitmq/subscriber.component.design.png)

### SubscriberModule

* Responsible for subscribing message handlers to queues.
* Delegates to the *Messaging Plugin* to find all message handler methods filtered to those marked with a derived *SubscriberQueueAttribute*.  The derived attribute describes the queue to which the message handler method should be bound.
* For each derived *SubscriberQueueAttribute*, the corresponding queue is created and bound to the specified exchange using the listed route keys (where applicable).
* After the queue is created, a callback delegate is specified that is invoked when a message arrives in the queue.  This callback calls the *QueueMeta’s* associated *ISubscriberStrategy* responsible for dispatching the received message to the in-process message handler. 

## Summary

This section described each of the RabbitMQ plugin modules responsible for publishing messages and subscribing to queues.  The following sections provided detailed examples illustrating each message and exchange type.
