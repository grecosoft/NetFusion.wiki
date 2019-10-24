# Serialization Overview

NetFusion abstracts out the process of serialization so various implementations can be used.  The *ISerializationManager* service manages a set of serializer classes and determines the one to use based on context-type and encoding-type. By default, the *SerializationManager* registers serializers for JSON and Message Pack.  The host application when configured can override, remove, and add serializers.  The main use of the serialization manager is when messages(commands and domain-events) are published out of process.  This is the case when the RabbitMQ, Redis, and/or AMQP plugins are used. 

## Serialization Manager

The class implementing the *ISerializationManager* interface registers the following *IMessageSerializer* implementations:

* *JsonMessageSerializer*:  Delegates to the Newtonsoft opensource JSON serializer.  The implementation modifies the default configuration by allowing the serialization of private properties that are writable.  This allows messages to remain immutable which is a best practice.

* *MessagePackSerializer*:  Delegates to an open source message pack serializer.

The serialization manager determines the serializer based on a requested Content and Encoding types.  A lookup based on these values are used to find the matching serializer as follows:

1.  If both the content and encoding types are specified, a lookup to find an exact matching serializer is preformed.
2.  If a serializer is not found, or the encoding type is not specified, a lookup is preformed based only on content type.  If zero or more serializers are found, an exception is thrown.
3.  A serializer can also be located based on Web MIME types / Internet Media Types such as: application/json; charset=utf-8.  If the charset is not specified, the serializer based on only the content-type is found.

## Configuration

By default, NetFusion automatically registers a default implementation of the *ISerializationManager* service.  The default implementation is provided by the *SerializationManager* class.  The host can override the default implementation completely, or simply alter the default configuration.  Most often, an existing serializer will be overridden or a new one added.  This is completed by instantiating the *SerializationManager* class and taking a combination of the following actions:

* Clear all default registered serializers.
* Override an existing registered serializer.
* Register a new serializer.

After the serialization manager is configured, the instance is then registered as the *ISerializationManager* service overriding the default registration.

Below shows how this is preformed by clearing all message serializers and adding back just the Message Pack serializer:

```C#
```
 