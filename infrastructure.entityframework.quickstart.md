# Entity Framework - Quick-Start

This tutorial shows the use of the NetFusion.EntityFramework package.  A summary of using this plugin can be found here: [Entity Framework Overview](./infrastructure.entityframework.overview).  The summary provides all the needed information for using this plugin.  This tutorial will provide a more complete example.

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
The following provides an example of invoking the above repository from a Web Api controller.  The controller will provide methods to add a customer resource and list all resources.  To keep the controller decoupled from the application service code, the controller will publish commands that will be handled by a port service-component.

* Add a model to the Demo.Api project to represent the customer resource.  Within the "Models" directory, add the following class:

* $ > ./src/Demo.Api/Models/CustomerModel.cs
* $ nano ./src/Demo.Api/Models/CustomerModel.cs

```C#
namespace Demo.Api.Models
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

* Create a command used to add any type of resource.  Add the following command definition to the "Commands" directory of the Demo.Api project:

* $ > ./src/Demo.Api/Commands/AddResource.cs
* $ nano ./src/Demo.Api/Commands/AddResource.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.Api.Commands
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

* $ > ./src/Demo.Api/Commands/ListResources.cs
* $ nano ./src/Demo.Api/Commands/ListResources.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.Api.Commands
{
    public class ListResource<TResource> : Command<TResource[]>
    {
        public TResource[] Resources { get; }
    }
}
```

* Next, define the following controller within the WebApiHost project that will publish the above commands:

* > ./src/WebApiHost/Controllers/CustomerController.cs
* nano ./src/WebApiHost/Controllers/CustomerController.cs

```C#
using System.Threading.Tasks;
using Demo.Api.Commands;
using Demo.Api.Models;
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
            return MessagingSrv.SendAsync(command);

        }

        [HttpGet("list")]
        public Task<CustomerModel[]> ListCustomers() 
        {
            var command = new ListResource<CustomerModel>();
            return MessagingSrv.SendAsync(command);
        }
    }
}
```

* The last step is to define a port service-component to handle the above published commands.  Within the "Ports" directory of the Demo.App project, add the following class:

$ mkdir ./src/Demo.App/Ports
$ > ./src/Demo.App/Ports/CustomerPort.cs
$ nano ./src/Demo.App/Ports/CustomerPort.cs



```C#
using NetFusion.Messaging;
using System.Threading.Tasks;
using Demo.Api.Models;
using Demo.Api.Commands;
using Demo.Domain.Repositories;
using Demo.Domain.Entities;
using System.Linq;

namespace Demo.App.Ports
{
    public class CustomerPort : IMessageConsumer
    {
        private ICustomerRepository CustomerRep { get; }
        
        public CustomerPort(
            ICustomerRepository customerRep)
        {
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
            await CustomerRep.SaveAsync();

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
    $ dotnet restore
	$ dotnet run --project ./src/WebApiHost/WebApiHost.csproj

Test the above example by posting to the above controller as follows:

![IMAGE](./img/infrastructure/entity-framework/tutorial/test-http-post.png)

Then verify the data by making a get request to the controller:

![IMAGE](./img/infrastructure/entity-framework/tutorial/test-http-get.png)
