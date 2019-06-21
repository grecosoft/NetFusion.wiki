# MongoDB Overview

The NetFusion.MongoDb plug-in allows an instance of the *IMongoDbClient* implementation to be injected into a component for a given database settings class.  This component is most often a repository.  The *Mongo DB* plugin is implemented by the *NetFusion.MongoDB* nuget package.  The plugin is added to the composite-container as follows within the applications *Startup* class:

```C#
public void ConfigureServices(IServiceCollection services)
{        
    services.CompositeAppBuilder(_loggerFactory, _configuration)
        
        .AddMongoDb()

        .AddPlugin<CorePlugin>()
        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Build();

    services.AddMvc();
}
``` 

## Resources

Once the MongoDB collection instance is obtained, any of the documented features can be used:

* [MongoDB Reference](http://mongodb.github.io/mongo-csharp-driver/2.4/reference/)
* [MongoDB API](http://mongodb.github.io/mongo-csharp-driver/2.4/apidocs/html/R_Project_CSharpDriverDocs.htm)

## Database Client

The following is an example of the client being injected into a repository:

```C#
public class ExampleRepository : IExampleRepository
{
    private readonly IMongoDbClient<ContactDB> _contactDb;
    private readonly IMongoCollection<Customer> _customerColl;

    public ExampleRepository(IMongoDbClient<ContactDB> contactDb)
    {
        _contactDb = contactDb;
        _customerColl = _contactDb.GetCollection<Customer>();
    }
}
```

The *IMongoDbClient* is a generic interface that accepts the database configuration for its parameter.  The database settings parameter derives from the *MongoSettings* class containing the common MongoDB connection properties.  In turn, the *MongoSettings* class derives from  *IAppSettings* so all common implementations contained within *NetFusion.Settings* applies to database settings.  This means that database settings can be loaded like any other application settings class and are validated.

The following shows the ContactDB class and its corresponding settings specified within a JSON based configuration file.

```C#
[ConfigurationSection("app:contacts")]
public class ContactDB : MongoSettings
{

}
```

```JSON
{
    "app": {
        "contacts": {
            "MongoUrl": "mongodb://localhost:27017",
            "DatabaseName": "CompanyContacts"
        }
    }
}
```

Currently the *IMongoDbClient* interface contains the following methods:

```C#
/// <summary>
/// Interface that is registered in the container used to access
/// MongoDb.
/// </summary>
/// <typeparam name="TSettings"></typeparam>
public interface IMongoDbClient<out TSettings>
    where TSettings : MongoSettings
{
    /// <summary>
    /// Returns a collection typed to a specific class.  
    /// </summary>
    /// <typeparam name="TDocument">The type of entity represented by the collection.</typeparam>
    /// <param name="name">The name of the collection.</param>
    /// <param name="settings">Optional collection settings.</param>
    /// <returns></returns>
    IMongoCollection<TDocument> GetCollection<TDocument>(string name, MongoCollectionSettings settings = null);

    /// <summary>
    /// Returns a collection typed to a specific class.  The name of the associated collection is
    /// determine based on the associated entity class mapping.  If a mapping for the class is not
    /// registered, the name of the class is used.
    /// </summary>
    /// <typeparam name="TEntity">The type of entity represented by the collection.</typeparam>
    /// <param name="settings">Optional collection settings.</param>
    /// <returns>Collection typed to given class.</returns>
    IMongoCollection<TEntity> GetCollection<TEntity>(MongoCollectionSettings settings = null)
         where TEntity : class;

    /// <summary>
    /// Drops the collection associated with the specified entity type.
    /// </summary>
    /// <typeparam name="TEntity">The collection's entity type.</typeparam>
    /// <returns>Future result.</returns>
    Task DropCollectionAsync<TEntity>() where TEntity : class;
}
```

The above methods allow the referencing to MongoDb collections based on entity type without specifying the name of the corresponding collection's name.  If the collection name is not explicitly specified, the *IMongoDbClient* implementation will check the entity's corresponding mapping to see if the collection name is set.  The following shows a mapping where the collection name is specified:

```C#
public class CustomerMapping : EntityClassMap<Customer>
{
    public CustomerMapping()
    {
        this.CollectionName = "RefArch.Customers";
        this.AutoMap();

        MapStringPropertyToObjectId(c => c.CustomerId);
    }
}
```

This allows the collection to be referenced simply as:

```C#
_customerColl = _refArchDb.GetCollection<Customer>();
```

and not by the following:

```C#
_customerColl = _refArchDb.GetCollection<Customer>("RefArch.Customers");
```

If the mapping does not provide a collection name, the fully qualified type's name will be used.

## Entity Mappings

The NetFusion.MongoDB plug-in will automatically find all mapping classes and register them with the MongoDB driver.  

Also, the bootstrap process will call the *AddKnownPluginTypes* method on map instances before they are registered.  This allows plug-in entity mappings to register any types that are derived from the type being mapped.  This is not specific to NetFusion and is how the MongoDB driver knows how to deserialize derived types from a common base class.  The following is an example:

```C#
public class CustomerMapping : EntityClassMap<Customer>
{
    public CustomerMapping()
    {
        this.AutoMap();
        this.MapStringPropertyToObjectId(p => p.CustomerId);
    }

    public override void AddKnownPluginTypes(IEnumerable<Type> pluginTypes)
    {
        var customerTypes = pluginTypes.Where(t =>
            t.IsDerivedFrom<Customer>() && !t.IsAbstract && !t.IsInterface);

        customerTypes.ForEach(s => this.AddKnownType(s));
    }
}
```
