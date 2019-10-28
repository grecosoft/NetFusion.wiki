# RabbitMQ Component Design

![IMAGE](./img/rabbitmq/bus.component.design.png)

## BusSettings

* Settings stored as application configurations specifying the connections to RabbitMQ hosts.  Also contains exchange and queue settings that override any corresponding settings defined as defaults in code.

## BusModule

* Reads the *BusSettings* configuration and creates *IBus* instances for each configured RabbitMQ host.  Within the application configuration, each RabbitMQ host is identified by a string key value. Each *IBus* instance, representing a connection, is stored within a dictionary using the string key.
* Provides public API for obtaining a *IBus* instance by key for use by other modules.
* When creating each *IBus* instance, populates a set of descriptive properties from the state of the running Microservice.  These properties can be used to identify the application associated with the connection within the RabbitMQ Admin UI.
* Provides public API that can be called to override default properties for *ExchangeMeta* and *QueueMeta* instances with settings stored as application settings.

## EasyNetQ.IBus

* Interface defined by EasyNetQ representing a connection to RabbitMQ.

![IMAGE](./img/rabbitmq/publisher.component.design.png)

## PublisherModule

* Responsible for determining the exchange/queue to which messages (commands/domain-events) should be delivered when published.
* Microserivces provide implementations of *IExchangeRegistry* specifying for a given message type the exchange to which it should be delivered.  The class *ExchangeRegistryBase* provides a default implementation that can be derived providing methods used to associate a message with a Direct, Topic, WorkQueue, Fanout or RPC exchange.  Each message to exchange mapping is represented by the *ExchangeMeta* class.
* For each message with a corresponding exchange, the reference to the corresponding *ExchangeMeta* instance is stored within a dictionary keyed by the message type.  When a message is published, this dictionary is used to determine if the message has an associated exchange to which it should be delivered.
* For each RPC style queue, creates an instance of the *IRpcClient* used to deliver commands and monitor a corresponding reply queue for a correlated response.

## RabbitMqPublisher

* Extends *NetFusion.Messaging* plugin by providing an *IMessagePublisher* implementation that checks if the message being published has an associated exchange.  
* Delegates to the *PublisherModule* to determine if the message has an associated exchange and receives the corresponding *ExchangeMeta* object.
* After obtaining the message’s *ExchangeMeta* object, the associated *IPublisherStrategy* is called to deliver the message.  The associated *IPublisherStrategy* knows how to deliver the message based on the exchange type.

![IMAGE](./img/rabbitmq/subscriber.component.design.png)

## Subscriber Module

* Responsible for subscribing message handlers to queues.
* Delegates to the *Messaging Plugin* to find all message handler methods filtered to those marked with a derived *SubscriberQueueAttribute*.  The derived attribute describes the queue to which the message handler method should be bound.
* For each derived *SubscriberQueueAttribute*, the corresponding queue is created and bound to the specified exchange using the listed route keys (where applicable).
* After the queue is created, a callback delegate is specified that is invoked when a message arrives in the queue.  This callback calls the *QueueMeta’s* associated *ISubscriberStrategy* responsible for dispatching the received message to the in-process message handler.  




