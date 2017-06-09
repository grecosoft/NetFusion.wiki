# Entity Framework - Tutorial

This tutorial shows the use of the NetFusion.EntityFramework package.  A summary of using this plugin can be found here: [Entity Framework Summary](./EntityFramework-Tutorial).  The summary provides all the needed information for using this plugin.  This tutorial will provide a more complete example.

Note:  This example assumes a SQL Server database is being used.  If you are running on Linux or MacOS, you can point to an instance running on a Windows server.

## Configuration
Add the following NuGet packages:

* Navigate to the StarterApp directory.
* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.EntityFramework
* $ dotnet add ./src/Demo.Infrastructure/Demo.Infrastructure.csproj package NetFusion.EntityFramework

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

Next create create a C# class to represent the database table.  Add a class named Customer to the Entities directory of the Demo.Domain project:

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

Define a repository interface within the Repositories directory of the Demo.Domain project as follows:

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

The remaining steps are infrastructure centric and should be placed within subdirectories of the Demo.Infrastructure project.

* Create an Entity Framework database context to represent the database and its associated tables.  Note that multiple contexts can be defined for a single database to group related tables.  Within the Repositories directory add the following class definition to a subdirectory named Customers:

```C#
using NetFusion.EntityFramework;

namespace Demo.Infrastructure.Repositories.Customers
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
* Next add the following repository implementation to the Customers directory:

```C#
using System.Threading.Tasks;
using Demo.Domain.Entities;
using Demo.Domain.Repositories;
using Microsoft.EntityFrameworkCore;
using NetFusion.EntityFramework;

namespace Demo.Infrastructure.Repositories.Customers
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

Lastly, add a mapping class to a Mappings subdirectory of the Customer directory:

```C#
using Microsoft.EntityFrameworkCore;
using NetFusion.EntityFramework;
using Demo.Domain.Entities;

namespace Demo.Infrastructure.Repositories.Customers.Mappings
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

Note if the mapping is simple as the above, the mapping class can be eliminated and placed in an override of the OnModelCreating method within the derived EntityDbContext class.  See the summary documentation for details.

## Example Calling Code
The following provides an example of invoking the above repository from a Web Api controller.  The controller will provide a methods to add customer resource and to list all resources.  To keep the controller decoupled from the application service code, the controller will publish a commands that will be handled by a port service-component.

* Add a model to the Demo.Proxy project to represent the customer resource.  Within the Models directory, add the following class:

```C#
namespace Demo.Proxy.Models
{
    public class CustomerModel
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

* Create a command used to add any type of resource.  Add the following command definition to the Commands directory:

```C#
using NetFusion.Domain.Messaging;

namespace Demo.Proxy.Commands
{
    public class AddResource<TResource> : Command<int>
    {
        public TResource Resource { get; }

        public AddResource(TResource resource)
        {
            this.Resource = resource;
        }
    }
}
```

* Likewise, add the following command definition used to list all resources of a given type:

```C#
using NetFusion.Domain.Messaging;

namespace Demo.Proxy.Commands
{
    public class ListResource<TResource> : Command<TResource[]>
    {
        public TResource[] Resources { get; }
    }
}
```

* Next, define the following controller within the WebApiHost directory that will publish the above commands:

```C#
using System.Threading.Tasks;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class CustomerController : Controller
    {
        private IMessagingService MessagingSrv { get; }
        
        public CustomerController(IMessagingService messagingSrv)
        {
            this.MessagingSrv = messagingSrv;
        }

        [HttpPost]
        public Task<int> AddCustomer([FromBody]CustomerModel customer)
        {
            var command = new AddResource<CustomerModel>(customer);
            return MessagingSrv.PublishAsync(command);

        }

        [HttpGet("list")]
        public Task<CustomerModel[]> ListCustomers() 
        {
            var command = new ListResource<CustomerModel>();
            return MessagingSrv.PublishAsync(command);
        }
    }
}
```

* The last step is to define a port service-component to handle the above published commands.  Within the Ports directory of the Demo.Infrastructure project, add the following class:

```C#
using NetFusion.Messaging;
using System.Threading.Tasks;
using Demo.Proxy.Models;
using Demo.Proxy.Commands;
using Demo.Domain.Repositories;
using Demo.Domain.Entities;
using System.Linq;
using NetFusion.EntityFramework;
using Demo.Infrastructure.Repositories.Customers;

namespace Demo.Infrastructure.Ports
{
    public class CustomerPort : IMessageConsumer
    {
        private IEntityContext<CustomerDbContext> Context { get; }
        private ICustomerRepository CustomerRep { get; }
        
        public CustomerPort(
            IEntityContext<CustomerDbContext> context,
            ICustomerRepository customerRep)
        {
            this.Context = context;
            this.CustomerRep = customerRep;
        }

        [InProcessHandler]
        public async Task<int> AddCustomer(AddResource<CustomerModel> command)
        {
            var customer = new Customer
            {
                FirstName = command.Resource.FirstName,
                LastName = command.Resource.LastName,
                Address = command.Resource.Address,
                City = command.Resource.City,
                State = command.Resource.State,
                Zip = command.Resource.Zip
            };

            CustomerRep.AddCustomer(customer);
            await Context.SaveChangesAsync();

            return customer.CustomerId;
        }

        [InProcessHandler]
        public async Task<CustomerModel[]> ListCustomers(ListResource<CustomerModel> command)
        {
            var customers = await CustomerRep.ReadCustomers();
            return customers.Select(c => new CustomerModel
            {
                CustomerId = c.CustomerId,
                FirstName = c.FirstName,
                LastName = c.LastName,
                Address = c.Address,
                City = c.City,
                State = c.State,
                Zip = c.Zip

            }).ToArray();
        }
    }
}
```

* Start the WebApiHost by typing the following from the StarterApp directory:
	$ dotnet run --project ./src/WebApiHost/WebApiHost.csproj

Test the above example by posting to the above controller as follows:

![IMAGE](./img/infrastructure/entity-framework/tutorial/test-http-post.png)

Then verify the data by making a get request to the controller:

![IMAGE](./img/infrastructure/entity-framework/tutorial/test-http-get.png)
