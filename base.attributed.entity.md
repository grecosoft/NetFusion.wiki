# Attributed Entity Overview

Attributed entities provide a set of key/value pairs associated with an application's domain entity that can
be accessed dynamically using .Net's dynamic runtime support.  

---

![IMAGE](./img/lightbulb-icon.png)The base *Message* type from which both the *Command* and *DomainEvent* types derive is an attributed entity.  This allows *message enrichers* to add dynamic properties to messages without having to declare static properties.

---

An entity supports an attributed features by implementing the *IAttributedEntity* interface.  The definition of
this interface is as follows:

```C#

using System.Collections.Generic;

namespace NetFusion.Base.Entity
{
    /// <summary>
    /// Identifies an entity having a set of key/value attributes that
    /// can be accessed dynamically at runtime.
    /// </summary>
    public interface IAttributedEntity
    {
        /// <summary>
        /// Reference to object used to manage an entity's dynamic attributes.
        /// </summary>
        IEntityAttributes Attributes { get; }

        /// <summary>
        /// A dictionary of the key value pairs associated with the entity.
        /// </summary>
        IDictionary<string, object> AttributeValues { get; set; }
    }
}
```

This interface defines the following two properties:

* ***Attributes***: Returns a reference to an implementation of the *IEntityAttributes* interface.  The returned class instance implements the storage of the key/value pairs and provides support for access using .Net's dynamic runtime typing.  The *IEntityAttributes* implementation also provides methods for setting and retrieving key-values that can be used in conjunction with or separately from .Net's dynamic typing.
* ***AttributeValues***: Returns and sets the underlying collection of key/value pairs associated with the entity.

## Attributed Entity Usage

Currently, attributed entities are used in the following locations within *NetFusion*:

* ***NetFusion.Messaging***:  As noted above, both the *Command* and *DomainEvent* derived message types support the *IAttributedEntity* contact.  When a message is published, a correlation Id value is set on the message if not already present.  Also, the date and time the message was published is set.  These values and others, can be specified without having the derived message types expectedly defining corresponding typed properties.  

  The correlation Id and published date are implemented as *IMessageEnrichers* and are invoked during the publishing of a message.  These enrichers check for the existence of values and if not set, adds them as message attributes.  Application specific enrichers can also be declared and registered to set cross-cutting message properties.  The following is an example of the *CorrelationEnricher*:

```C#
using NetFusion.Messaging.Types;
using System;
using System.Threading.Tasks;

namespace NetFusion.Messaging.Enrichers
{
    /// <summary>
    /// Adds a GUID value as the message's correlation identifier if not present.
    /// </summary>
    public class CorrelationEnricher : MessageEnricher
    {
        public override Task Enrich(IMessage message)
        {
            message.SetCorrelationId(Guid.NewGuid().ToString());
            return base.Enrich(message);
        }
    }
}
```

* ***NetFusion.AMQP***:  When a serialized message is received and deserialized into its associated .Net message type, any AMQP message properties, set by the sender, are transferred to the .Net message type as key/values associated with the message.  This allows the receiver to access these message specific properties without having to define explicitly typed properties.  Following is the code that transfers the AMQP message properties to the message that is an attributed-entity:

```C#
private static void SetMessageApplicationProperties(Message amqpMessage, IMessage message)
    {
        if (amqpMessage.ApplicationProperties?.Map == null) return;

        foreach (var item in amqpMessage.ApplicationProperties.Map)
        {
            message.Attributes.SetValue(item.Key.ToString(), item.Value);
        }
}
```

* ***NetFusion.Roslyn***:  This plugin provides implementations for the scripting interfaces defined within the
*NetFusion.Base.Scripting* namespace.  The implementation allows for the definition of scripts, associated with an attributed-entity, to evaluate externally defined expressions against the entity.  The expressions can add newly calculated properties without having to change the associated type.

## Attributed Entity Example

The following defines an attributed entity and provides examples for setting and retrieving key/values
associated with an entity supporting the *IAttributedEntity* interface.  