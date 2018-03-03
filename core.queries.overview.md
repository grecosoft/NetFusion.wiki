# Query Overview

## Query Dispatching
The **IMessagingService** interface is used to dispatch Queries.  For in-process consumers, the query handler can be either synchronous or asynchronous.  From the publisher's perspective, all queries appear to be dispatched asynchronously.  This completely decouples the publisher from the consumer.  This concern is removed from the publisher and is the responsibility of the query dispatcher.

## NuGet Packages

The query pattern is implemented within the following NuGet packages:

* NetFusion.Messaging - Contains components that are responsible for carrying out the dispatching of queries.  The main service contained within this assembly is called: __IMessagingService__ and can be injected into application components needing to dispatch Queries.

* NetFusion.Messaging.Types - Contains the base classes from which Queries are derived.  Since application assemblies containing the API are usually composed of simple POCO type declarations, the base types are separate from the implementation contained within NetFusion.Messaging.  

## Queries
The query implementation is based on the CQRS (Command Query Responsibility Segregation) pattern.  This pattern suggests that it is beneficial to have actions that modify the state of an application separate from querying of the application state.  The rational is that the process for updating an application's state is usually more involved and requires steps not necessary for querying.  This allows querying of the application's state to be more efficient and not necessarily dependent on the loading of the domain-model.  This allows the query implementation to utilize more efficient methods of accessing the data.  

## Bootstrap Configuration
The query implementation does not require the application container to be configured.  However, a configuration must be specified if filters are utilized.  These will be discussed in a later section.

## Query Example
The following shows an example of declaring and dispatching a query.  When a query is dispatched, it is handled by a query consumer.  The query consumer can be an application service or handled directly by a repository.  Where the query is handled can also change overtime and does not require refactoring the calling code.  The calling code only knows about the __IMessagingService__ it uses to dispatch queries.

The commands examples illustrated a command called GetRange returning information about a valid data range.  This command does not alter the application and would have been better implemented as a query. 

As with commands, queries are often located within an application component defining the API used to interact with the application.  Create the following model to be the return type of the query:


* $ mkdir ./src/Demo.Api/Models
* $ > ./src/Demo.Api/Models/Car.cs
* $ nano ./src/Demo.Api/Models/Car.cs

```C#
namespace Demo.Api.Models
{
    public class Car
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public decimal Price { get; set; }
        public string Color { get; set; }
        public int Year { get; set;}
    }
}
```

Then create a query named __QueryCarsOnSale__ by deriving from the based __Query__ class:

* $ mkdir ./src/Demo.Api/Queries
* $ > ./src/Demo.Api/Queries/QueryCarsOnSale.cs
* $ nano ./src/Demo.Api/Queries/QueryCarsOnSale.cs

```C#
using Demo.Api.Models;
using NetFusion.Messaging.Types;

namespace Demo.Api.Queries
{
    public class QueryCarsOnSale : Query<Car[]>
    {
        public string Make { get; }
        public int Year { get; }

        public QueryCarsOnSale(
            string make,
            int year)
        {
            Make = make;
            Year = year;
        }
    }
}
```  

This example will locate the query consumer within a Port named __AutoSalesPort__.  Define this class as follows within the Demo.App project:

* $ mkdir ./src/Demo.App/Ports
* $ > ./src/Demo.App/Ports/AutoSalesPort.cs
* $ nano ./src/Demo.App/Ports/AutoSalesPort.cs


```C#
using System.Threading.Tasks;
using Demo.Api.Models;
using Demo.Api.Queries;
using NetFusion.Messaging;

namespace Demo.App.Ports
{
    public class AutoSalesPort : IQueryConsumer
    {
        public Task<Car[]> QueryCurrentSales(QueryCarsOnSale query)
        {
            var cars = new Car[] {
                new Car { Make = "VW", Model = "Golf R", Price = 25000, Color = "Silver", Year=2015 },
                new Car { Make = "VW", Model = "Alltrack", Price = 28500, Color = "Blue", Year=2017 },
            };

            return Task.FromResult(cars);
        }
    }    
}
```

Notice that query consumers are any component implementing the __IQueryConsumer__ maker interface.  The NetFusion.Messaging plug-in automatically registers all query consumer components with the dependency injection container.  All the application needs to declare is the component.  There can only be one query consumer for a query.

Add the following WebApi controller method to dispatch the query:

* $ > ./src/WebApiHost/Controllers/InventoryController.cs
* $ nano ./src/WebApiHost/Controllers/InventoryController.cs


```C#
using System.Threading.Tasks;
using Demo.Api.Models;
using Demo.Api.Queries;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class InventoryController : Controller
    {
        private readonly IMessagingService _messagingSrv;

        public InventoryController(
            IMessagingService messagingSrv)
        {
            _messagingSrv = messagingSrv;
        }

        [HttpGet("auto/sales/{make}/{year}")]
        public Task<Car[]> GetAutoSales(string make, int year)
        {
            var query = new QueryCarsOnSale(make, year);
            return _messagingSrv.DispatchAsync(query);
        }
    }
}
```

Test the dispatching of the query by invoking the WebApi method as follows:
![IMAGE](./img/core/messaging/QueryRequest.png)

The following shows the verbose log written when a query is dispatched:


