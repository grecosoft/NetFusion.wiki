This plug-in contains implementations that can be used to extend the behaviors of domain-entities.  These behaviors are added to a domain-entity by delegating to base implementations.  This allows multiple behaviors to be added without requiring inheritance.

## Attributed Entities
Allows dynamic properties to be associated with a domain-entity.  Based on the serialization used, these properties can also be persisted to storage.  The dynamic properties added to a static defined domain-entity should be used for adding additional properties and calculated values that are not known until runtime.  While the properties can be of any type, limiting to simple property types will make the entity easier persist and maintain overtime.

The base ___DomainEvent___ and ___Command___ message types are both attributed entities.  This allows the NetFusion.RabbitMQ plug-in to attach implementation specific values without having statically typed properties.

An attributed entity conforms to the ___IAttributedEntity___ interface.  The entity can implement this interface by delegating to an instance of the ___EntityAttributes___ class.  

If you are within the tutorial solution, complete the following steps to create an attributed domain entity.

* Navigate to the StarterApp directory.
* dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Domain
* Add the following domain entity to the Entities directory:

Create an attributed entity by completing the following steps.  

```C#
using System;
using System.Collections.Generic;
using NetFusion.Domain.Entities;

namespace Demo.Domain.Entities
{
    public class SensorData : IAttributedEntity
    {
        private IEntityAttributes _attributes;

		public string SensorId { get; }
		public DateTime OccurredOn { get; }

        public SensorData(string sensorId, DateTime dateRead)
        {
            _attributes = new EntityAttributes();

            this.SensorId = sensorId;
            this.OccurredOn = dateRead;
        }

		public IEntityAttributes Attributes => _attributes;

		public IDictionary<string, object> AttributeValues
		{
			get { return _attributes.GetValues(); }
			set { _attributes.SetValues(value); }
		}
    }
}
```
For a more extensive example the following steps will create a Web API controller method accepting a dictionary of values not known until runtime.  The command message handler will add these supplied values to the above domain entity with some calculated properties.  The domain entity will then be persisted and loaded from MongoDb. 

* Add the following command and model to the corresponding directories of the Demo.Proxy project:

```C#
```

* Next, add the following controller to the WebApiHost project:

```C#
```

A port message handler will contain logic demonstrating adding properties at runtime to the attributed entity.  Add the following class to the Ports directory of the Demo.Infrastructure project:

```C#
```

Runtime properties can be set on an attributed entity by accessing the Attributes.Values property.  The Values property implements the .NET dynamic runtime by returning an instance of  ___EntityAttributes___ which implements the .NET ___DynamicObject___ class.  

* Next, create a Repository to persist the attributed entity to MongoDB. Add the following mapping file to the 










The following is an example of declaring and setting properties at runtime:

```C#
[HttpPost, Route("attributed/entity")]
public Task AddAttributedEntity(Alert alert)
{
    alert.OccurredOn = DateTime.UtcNow;
    alert.Message = "Test Message";
    
    // Dynamic attribute properties:
    alert.Attributes.Values.Computer = Environment.MachineName;
    alert.Attributes.Values.OsVersion = Environment.OSVersion.ToString();
    alert.Attributes.Values.IsActive = true;
    alert.Attributes.Values.Duration = 100;
    alert.Attributes.Values.InvalidValues = new int[] { 100, 200 };

    return _alertRep.AddAlert(alert);    
}
```

The following shows the attributed entity persisted to MongoDB:

![image](./img/domain/MongoDB_AttributedType.png)

Below is an example of reading instances of the persisted attributed entities:

```C#
[HttpGet, Route("attributed/entities")]
public Task<IEnumerable<Alert>> GetAttributedEnties(Alert alert)
{
    return _alertRep.GetAllAlerts();
}
```

The following are the results from the above WebApi call.  As shown in the returned results, dynamic properties can be added overtime to attributed entities: 

![image](./img/domain/MongoDB_Results.png)

The _Attributes_ property also provides methods used to work with dynamic properties in code:

```C#
public interface IEntityAttributes
{
    /// <summary>
    /// Allows access to the dynamic attributes using C# syntax.
    /// </summary>
    dynamic Values { get; }

    /// <summary>
    /// Sets the entity attribute values.
    /// </summary>
    /// <param name="data"></param>
    void SetValues(IDictionary<string, object> values);

    /// <summary>
    /// Returns all of the entity attribute values.
    /// </summary>
    /// <returns>Key value pairs.</returns>
    IDictionary<string, object> GetValues();

    /// <summary>
    /// Used to set a given attribute value for the entity.  If the
    /// attribute exists, the value will be overridden.</summary>
    /// <param name="name">The name of the attribute.</param>
    /// <param name="value">The value of the attribute.</param>
    void SetValue(string name, object value);

    /// <summary>
    /// 
    /// </summary>
    /// <typeparam name="T">Sets a value that is tagged with a given scope.</typeparam>
    /// <param name="value">The value to set.</param>
    /// <param name="context">The type representing the scope associated with the value.</param>
    /// <param name="name">The name of the attribute.  If null, the name is the calling member's name.</param>
    void SetValue<T>(T value, Type context = null, [CallerMemberName] string name = null);

    /// <summary>
    /// Returns a named attribute value.
    /// </summary>
    /// <typeparam name="T">The type of the attribute.</typeparam>
    /// <param name="name">The name of the attribute.</param>
    /// <returns>The value cast as the specified type.</returns>
    T GetValue<T>(string name);

    /// <summary>
    /// Returns a named attribute value.
    /// </summary>
    /// <typeparam name="T">The type of the attribute.</typeparam>
    /// <param name="name">The name of the attribute</param>
    /// <param name="defaultValue">The default value to use if the attribute is not present.</param>
    /// <returns>The value cast as the specified type.</returns>
    T GetValueOrDefault<T>(string name, T defaultValue = default(T));

    /// <summary>
    /// Returns a named attributed tagged with a given scope.
    /// </summary>
    /// <typeparam name="T">The type of the attribute.</typeparam>
    /// <param name="defaultValue">The default value to use if the attribute is not present.</param>
    /// <param name="context">The type representing the scope associated with the value.</param>
    /// <param name="name">The name of the attribute.  If null, the name is the calling member's name.</param>
    /// <returns>The value cast as the specified type.</returns>
    T GetValue<T>(T defaultValue, Type context = null, [CallerMemberName]string name = null);

    /// <summary>
    /// Returns a named attributed tagged with a given scope.
    /// </summary>
    /// <typeparam name="T">The type of the attribute.</typeparam>
    /// <param name="context">The type representing the scope associated with the value.</param>
    /// <param name="name">The name of the attribute.  If null, the name is the calling member's name.</param>
    /// <returns>The value cast as the specified type.</returns>
    T GetValue<T>(Type context = null, [CallerMemberName]string name = null);

    /// <summary>
    /// Deletes an existing entity attribute.
    /// </summary>
    /// <param name="name">The name of the attribute to delete.</param>
    /// <returns>True if deleted.  Otherwise, False.</returns>
    bool Delete(string name);

    /// <summary>
    /// Determines if a named attribute exists.
    /// </summary>
    /// <param name="name">The name of the attribute.</param>
    /// <returns>True if present.  Otherwise, False.</returns>
    bool Contains(string name);
}
```

