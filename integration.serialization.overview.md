# Serialization Overview

NetFusion abstracts out the process of serialization so various implementations can be used.  The *ISerializationManager* service manages a set of serializer classes and determines the one to use based on context-type and encoding-type. Be default, the *SerializationManager* registers serializers for JSON and Message Pack.  The host application when configured can override, remove, and add serializers.  The main use of the serialization manager is when messages(commands and domain-events) are published out of process.  This is the case when the RabbitMQ, Redis, and/or AMQP plugins are used. 

## Serialization Manager

The class implementing the *ISerializationManager* interface registers the following *IMessageSerializer* implementations:

* *JsonMessageSerializer*:  Delegates to the Newtonsoft opensource JSON serializer.  The implementation modifies the default configuration by allowing the serialization of private properties that are writable.  This allows messages to remain immutable which is a best practice.

* *MessagePackSerializer*:  Delegates to an open source message pack serializer.

 