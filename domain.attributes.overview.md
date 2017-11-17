# Domain - Attributes

## Overview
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

* Add the following command to the corresponding directory of the Demo.Proxy project:

```C#
using System.Collections.Generic;
using NetFusion.Domain.Messaging;

namespace Demo.Proxy.Commands
{
    public class SensorDataReceived : Command<string>
    {
        public string SensorId { get; }
        public IDictionary<string, object> Inputs { get; }

        public SensorDataReceived(string sensorId, 
            IDictionary<string, object> inputs)
        {
            this.SensorId = sensorId;
            this.Inputs = inputs;
        }
    }
}
```

* Next, add the following controller to the WebApiHost project:

```C#
namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class SensorController : Controller
    {
        private IMessagingService MessagingSrv { get; }
        private ISensorDataRepository SensorDataRep { get; }

        public SensorController(
            IMessagingService messagingSrv,
            ISensorDataRepository sensorDataRep)
        {
            this.MessagingSrv = messagingSrv;
            this.SensorDataRep = sensorDataRep;
        }

        [HttpPost("{sensorId}")]
        public Task<string> DataReceived(string sensorId, 
            [FromBody]IDictionary<string, object> inputs)
        {
            var command = new SensorDataReceived(sensorId, inputs);
            return MessagingSrv.PublishAsync(command);
        }

        [HttpGet("{sensorId}")]
        public Task<SensorData[]> ListReadings(string sensorId)
        {
            return SensorDataRep.List(sensorId);
        }
    }
}
```

A port message handler will contain logic demonstrating adding properties at runtime to the attributed entity.  Add the following class to the Ports directory of the Demo.Infrastructure project:

```C#
namespace Demo.Infrastructure.Ports
{
    public class SensorInputPort : IMessageConsumer
    {
        private ISensorDataRepository SensorDataRep { get; }
        
        public SensorInputPort(ISensorDataRepository sensorDataRep)
        {
            this.SensorDataRep = sensorDataRep;
        }

        [InProcessHandler]
        public Task<string> When(SensorDataReceived input)
        {
            var sensorData = new SensorData(input.SensorId, DateTime.UtcNow);
            sensorData.Attributes.SetValues(input.Inputs);

            if (sensorData.Attributes.Contains("Value1"))
            {
                sensorData.Attributes.Values.Value2 = sensorData.Attributes.Values.Value1 + 100;
            }

            return SensorDataRep.Add(sensorData);
        }
    }
}
```

Runtime properties can be set on an attributed entity by accessing the Attributes.Values property.  The Values property implements the .NET dynamic runtime by returning an instance of  ___EntityAttributes___ which implements the .NET ___DynamicObject___ class.  

* Next, create a Repository to persist the attributed entity to MongoDB. Add the following mapping file to the following directory of the Demo.Infrastructure project: /Repositories/Sensors/Mappings:

```C#
namespace Demo.Infrastructure.Repositories.Sensors.Mappings
{
    public class SensorDataMap : EntityClassMap<SensorData>
    {
        public SensorDataMap()
        {
            AutoMap();
            MapStringPropertyToObjectId(m => m.SensorDataId);
            CollectionName = "readings";
        }
    }
}
```

* Then place the following repository in the parent folder:

```C#
namespace Demo.Infrastructure.Repositories.Sensors
{
    public class SensorDataRepository : ISensorDataRepository
    {
        private IMongoCollection<SensorData> SensorDataColl { get; }

        public SensorDataRepository(IMongoDbClient<SensorDB> mongoClient) 
        {
            this.SensorDataColl = mongoClient.GetCollection<SensorData>();
        }

        public async Task<string> Add(SensorData data)
        {
            await SensorDataColl.InsertOneAsync(data);
            return data.SensorId;
        }

        public async Task<SensorData[]> List(string sensorId)
        {
            var results = await SensorDataColl.Find(d => d.SensorId == sensorId)
                                        .ToListAsync();

            return results.ToArray();
        }
    }
}
```

* Also add the following MongoDB setting class to represent the database and the associated configuration to the appsettings.json file of the WebApiHost project:

```C#
namespace Demo.Infrastructure.Repositories.Sensors
{
    [ConfigurationSection("starterApp:sensorDB")]
    public class SensorDB : MongoSettings
    {
       
    }
}
```

```JSON
{
  "netfusion": {
  
      "plugins": {
  
        "mongoDB": {
          "starterApp": {
            
            "sensorDB": {
                "MongoUrl": "mongodb://localhost:27017",
                "Databasename": "sensor-data"
              }
          }
        }
      }
    }
}
```


The following shows the attributed entity persisted to MongoDB:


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

