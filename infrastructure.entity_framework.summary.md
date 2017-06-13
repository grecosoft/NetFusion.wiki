# Entity Framework - Summary

## Overview
The NetFusion.Entityframework plug-in provides bootstrapping of the __DBContext__ consistent with the other plug-ins.  This plug-in is based on the Core version of Entity Framework.  As with all other plug-ins, this plug-in is based on the Microsoft's Configuration Extensions and provides an easy way to configure a context and its associated mappings.

## Resources

* [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)
* [NetFusion.Settings](./core.settings.summary)

## Usage
The following NuGet package should be added to the host application and to any infrastructure projects using Entity Framework:
 
  * NetFusion.EntityFramework

Each __DBContext__ has a corresponding settings in the application's configuration as follows:

```JSON
{
  "netfusion": {

    "plugins": {

      "entityFramework": {
        "connections": [
          {
            "contextName": "ContactDbContext",
            "connectionString": "Data Source=localhost;Initial Catalog=Test;
            User ID=papillion;Password=bestdog;Persist Security Info=False;MultipleActiveResultSets=True"
          }
        ]   
      }
    }
  }
}
```

The above configuration defines connection information for a context named __ContactDbContext__ having the following definition:

```C#
using NetFusion.EntityFramework;

namespace WebApiHost.EntityFramework.Contacts
{
    /// <summary>
    /// Example Entity Framework context.
    /// </summary>
    public class ContactDbContext : EntityDbContext
    {
        public ContactDbContext(string connectionString, IEntityTypeMapping[] mappings)
            : base(connectionString, mappings)
        {

        }
    }
}
```

A context definition derives from the __EntityDbContext__ base class.  This base class derives from the Entity Framework __DBContext__ and provides default implementations.  Repository components access the context by injecting the __IEntityDbContext__ interface for given __EntityDbContext__ derived instance.  The following is the constructor for a repository accessing the above defined __ContactDbContext__:

```C#
public class AddressRepository : IAddressRepository
{
    private readonly IEntityContext<ContactDbContext> _context;
    private DbSet<Address> AddressDbSet { get; }

    /// <summary>
    /// Constructor.
    /// </summary>
    /// <param name="context">The injected context used to query database.</param>
    public AddressRepository(IEntityContext<ContactDbContext> context)
    {
        _context = context;

        this.AddressDbSet = _context.Set<Address>();
    }

    /// <summary>
    /// Returns all the addresses.
    /// </summary>
    /// <returns></returns>
    public Task<Address[]> ReadAddresses()
    {
        return AddressDbSet.ToArrayAsync();
    }
}
```

After the context is injected, a database set can be referenced by calling the ___Set___ method.  Once the set method is referenced, all the available Entity Framework methods can be accessed as normal.  For a detailed description of the context and the set classes the online documentation can be referenced:  [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)

When creating an instance of a __DBContext__ for the first time Entity Framework will invoke the ___OnModelCreating method___.  The Plug-In provides a default implementation for this method by locating all __IEntityTypeMapping derived__ classes and invoking the __AddMappings method__.  A derived mapping class can contain one or more table mappings.  Only the mapping classes contained within the same or child name space of the defined context class will be added.  The __EntityTypeMapping__ class provides a default implementation of the __IEntityTypeMapping__ interface from which mapping classes can derive.  The following is an example mapping class:

```C#
public class ContactMappings : EntityTypeMapping
{
    /// <summary>
    /// Called when the context is created.
    /// </summary>
    /// <param name="modelBuilder">Reference to the class used to register mappings.</param>
    public override void AddMappings(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Address>();
    }
}
```

Such mapping classes help keep the derived __EnitityDbContext__ from being bloated when larger mappings are required.  If manual mapping configuration is desired, the above default behavior can be disabled by setting the ___AutoRegisterTypeMappings___ property of the __EntityFrameworkConfig__ configuration class to _false_ during the bootstrap process as follows:

```C#
.WithConfig((EntityFrameworkConfig config) => {
    config.AutoRegisterTypeMappings = false;
})
```

If registration of type mapping classes is disabled, the mappings must be specified by overriding the ___OnModelCreating___ method of the derived __EntityDbContext__ class.

```C#
using Demo.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using NetFusion.EntityFramework;

namespace Demo.Infrastructure.Repositories.Customers
{
    public class CustomerDbContext : EntityDbContext
    {
    public CustomerDbContext(string connectionString, IEntityTypeMapping[] mappings)
            : base(connectionString, mappings)
        {

    }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        { 
            modelBuilder.Entity<Customer>();
        }
    }
}
```

Also, auto registration can remain enabled and both forms of registration can be used.  If both types of registration are to be used for the same context, the ___OnModelCreating___ method should first call the base method to invoke auto registration.  After the base method is invoked, manual mappings can be specified.

```C#
using Demo.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using NetFusion.EntityFramework;

namespace Demo.Infrastructure.Repositories.Customers
{
    public class CustomerDbContext : EntityDbContext
    {
    public CustomerDbContext(string connectionString, IEntityTypeMapping[] mappings)
            : base(connectionString, mappings)
        {

    }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);
            modelBuilder.Entity<Customer>();
        }
    }
}
```

