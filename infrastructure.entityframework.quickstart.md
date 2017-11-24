# Entity Framework - Quick-Start

This tutorial shows the use of the NetFusion.EntityFramework package.  A summary of using this plugin can be found here: [Entity Framework Overview](./infrastructure.entityframework.overview).  The summary provides all the needed information for using this plugin.  

Note:  This example assumes a SQL Server database is being used.  If you are running on Linux or MacOS, you can point to an instance running on a Windows server or Azure.

## Configuration
Add the following NuGet packages:

* Navigate to the StarterApp directory.
* $ dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.EntityFramework

Add the following configuration to the appsettings.json file specifying the database connection for the EntityFramework context.  This configuration should be placed as a child property to the "netfusion" parent configuration:

```JSON
"entityFramework": {
    "connections": [
      {
        "contextName": "CustomerDbContext",
        "connectionString": "Data Source=localhost;Initial Catalog=Test;User ID=papillion;Password=bestdog;Persist Security Info=False;
        MultipleActiveResultSets=True"
      }
    ]
  }
```

## Entity Framework Based Repository
The following will add a repository based on Entity Framework.  This example will be kept simple and will only manage one database table.  Create a database table in SQL Server as follows:

```SQL
USE [Test]
GO

CREATE TABLE [dbo].[Customer](
	[CustomerId] [int] IDENTITY(1,1) NOT NULL PRIMARY KEY,
	[FirstName] [varchar](50) NOT NULL,
	[LastName] [varchar](50) NOT NULL,
	[Address] [varchar](100) NOT NULL,
	[City] [varchar](50) NOT NULL,
	[State] [char](2) NOT NULL,
	[Zip] [varchar](9) NOT NULL,
) 

GO
```

Next create create a C# class to represent the database table.  Add a class named Customer to the "Entities" directory of the Demo.Domain project:

* $ > ./src/Demo.Domain/Entities/Customer.cs
* $ nano ./src/Demo.Domain/Entities/Customer.cs
* 
```C#
namespace Demo.Domain.Entities
{
    public class Customer
    {
        public int CustomerId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Address { get; set; }
        public string City { get; set; }
        public string State { get; set; }
        public string Zip { get; set; }
    }
}
```

Define a repository interface within the "Repositories" directory of the Demo.Domain project as follows:

* $ > ./src/Demo.Domain/Repositories/ICustomerRepository.cs
* $ nano ./src/Demo.Domain/Repositories/ICustomerRepository.cs
* 
```C#
using System.Threading.Tasks;
using Demo.Domain.Entities;

namespace Demo.Domain.Repositories
{
    public interface ICustomerRepository
    {
		void AddCustomer(Customer customer);
		Task<Customer[]> ReadCustomers();
    }
}
```

The remaining steps are infrastructure centric and should be placed within subdirectories of the Demo.Infra project.

* Create an Entity Framework database context to represent the database and its associated tables.  Note that multiple contexts can be defined for a single database to group related tables.  Within the "Repositories" directory add the following class definition to a subdirectory named "Customers":

* $ mkdir ./src/Demo.Infra/Repositories/Customers
* $ > ./src/Demo.Infra/Repositories/Customers/CustomerDbContext.cs
* $ nano ./src/Demo.Infra/Repositories/Customers/CustomerDbContext.cs

```C#
using NetFusion.EntityFramework;

namespace Demo.Infra.Repositories.Customers
{
    public class CustomerDbContext : EntityDbContext
    {
		public CustomerDbContext(string connectionString, IEntityTypeMapping[] mappings)
            : base(connectionString, mappings)
        {

		}
    }
}
```
* Next add the following repository implementation to the "Customers" directory:

$ > ./src/Demo.Infra/Repositories/Customers/CustomerRepository.cs
$ nano ./src/Demo.Infra/Repositories/Customers/CustomerRepository.cs

```C#
using System.Threading.Tasks;
using Demo.Domain.Entities;
using Demo.Domain.Repositories;
using Microsoft.EntityFrameworkCore;
using NetFusion.EntityFramework;

namespace Demo.Infra.Repositories.Customers
{
    public class CustomerRepository : ICustomerRepository
    {
		private DbSet<Customer> CustomerDbSet { get; }

		public CustomerRepository(IEntityContext<CustomerDbContext> context)
		{
			this.CustomerDbSet = context.Set<Customer>();
		}

        public void AddCustomer(Customer customer)
        {
            CustomerDbSet.Add(customer);
        }

        public async Task<Customer[]> ReadCustomers()
        {
            return (await CustomerDbSet.ToListAsync()).ToArray();
        }
    }
}
```

Lastly, add a mapping class:

* $ > ./src/Demo.Infra/Repositories/Customers/CustomerMap.cs
* $ nano ./src/Demo.Infra/Repositories/Customers/CustomerMap.cs
* 
```C#
using Microsoft.EntityFrameworkCore;
using NetFusion.EntityFramework;
using Demo.Domain.Entities;

namespace Demo.Infra.Repositories.Customers.Mappings
{
    public class CustomerMap : EntityTypeMapping
    {
        public override void AddMappings(ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<Customer>();
        }
    }
}
```

Note if the mapping is simple as the above, the mapping class can be eliminated and placed in an override of the ___OnModelCreating___ method within the derived __EntityDbContext__ class.  See the summary documentation for details.

## Example Calling Code
The following provides an example of invoking the above repository directly from a Web Api controller.  The controller will provide methods to add a customer resource and list all resources. 

* Define the following controller within the WebApiHost project that will inject the repository:

* > ./src/WebApiHost/Controllers/CustomerController.cs
* nano ./src/WebApiHost/Controllers/CustomerController.cs

```C#
using Demo.Domain.Entities;
using Demo.Domain.Repositories;
using Microsoft.AspNetCore.Mvc;
using System.Threading.Tasks;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class CustomerController : Controller
    {
        private ICustomerRepository CustomerRepo { get; }
        
        public CustomerController(ICustomerRepository customerRepo)
        {
            CustomerRepo = customerRepo;
        }

        [HttpPost]
        public async Task<Customer> AddCustomer([FromBody]Customer customer)
        {
            CustomerRepo.AddCustomer(customer);
            await CustomerRepo.SaveAsync();
            return customer;
        }

        [HttpGet("list")]
        public Task<Customer[]> ListCustomers() 
        {
            return CustomerRepo.ReadCustomers();
        }
    }
}
```

* Start the WebApiHost by typing the following from the StarterApp directory:
    $ dotnet restore
	$ dotnet run --project ./src/WebApiHost/WebApiHost.csproj

Test the above example by posting to the above controller as follows:

![IMAGE](./img/infrastructure/entity-framework/tutorial/test-http-post.png)

Then verify the data by making a get request to the controller:

![IMAGE](./img/infrastructure/entity-framework/tutorial/test-http-get.png)
