# Query - Overview

The *IMessagingService* interface is used to dispatch Queries.  For in-process consumers, the query handler can be either synchronous or asynchronous.  

---

![IMAGE](./img/lightbulb-icon.png)From the publisher's perspective, all queries appear to be dispatched asynchronously.  This completely decouples the publisher from the consumer.  This concern is removed from the publisher and is the responsibility of the query dispatcher.

---

| nuget    | NetFusion.Messaging                                          |
| -------- | ------------------------------------------------------------ |
| register | services.CompositeAppBuilder().AddMessaging().Build();       |
| types    | QueryDispatchConfig, IMessagingService, Query<>, IQueryConsumer, [InProcessHandler], IPreQueryFilter, IPostQueryFilter |

## NuGet Packages

The query pattern is implemented within the following NuGet packages:

* NetFusion.Messaging - Contains components that are responsible for carrying out the dispatching of queries.  The main service contained within this assembly is called: *IMessagingService* and can be injected into application components needing to dispatch Queries.

* NetFusion.Messaging.Types - Contains the base classes from which Queries are derived.

## Queries

The query implementation is based on the CQRS (Command Query Responsibility Segregation) pattern.  This pattern suggests that it is beneficial to have actions that modify the state of an application separate from querying of the application state.  The rational is that the process for updating an application's state is usually more involved and requires steps not necessary for querying.  This allows querying of the application's state to be more efficient and not necessarily dependent on the loading of complete domain-models.  This allows the query implementation to utilize more efficient methods of accessing the data.

The use of queries will be illustrated by providing code examples.  The code within this section assumes a solution created by running the Microservice template as a starting point.  If a project has not been created, complete the following:  [Creating New Microservice](./microservice.solution.template)

## Bootstrap Configuration

For queries to be dispatched, the messaging plugin must be added to the composite-container.  The following shows adding of the plugin within the WebApi project's *Startup* class:

```C#
public void ConfigureServices(IServiceCollection services)
{        
    services.CompositeContainer(_configuration)
        
        .AddSettings()
        .AddMessaging()     

        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddMvc();
}
```

## Example

The following shows an example of declaring and dispatching a query.  When a query is dispatched, it is handled by a query consumer.  The query consumer can be an application service or directly handled by a repository.  Where the query is handled can also change overtime and does not require refactoring the calling code.  The calling code only knows about the *IMessagingService* service it uses to dispatch queries.

As with commands and domain-events, queries are often located within an application's project representing the domain.  Create the following entity to be the return type of the query:

```bash
# The following examples assume Demo is the working directory:
touch ./src/Components/Demo.Domain/Entities/Car.cs
nano ./src/Components/Demo.Domain/Entities/Car.cs
```

```C#
namespace Demo.Domain.Entities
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

Then create a query named *QueryCarsOnSale* by deriving from the based *Query* class:

```bash
touch ./src/Components/Demo.Domain/Queries/QueryCarsOnSale.cs
nano ./src/Components/Demo.Domain/Queries/QueryCarsOnSale.cs
```

```C#
using Demo.Domain.Entities;
using NetFusion.Messaging.Types;

namespace Demo.Domain.Queries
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

This example will download the data to be queried from the Internet.  Create the following adapter to download the data:

```bash
touch ./src/Components/Demo.Domain/Adapters/AutoSalesInfo.cs
nano ./src/Components/Demo.Domain/Adapters/AutoSalesInfo.cs
```

```C#
namespace Demo.Domain.Adapters
{
    public class AutoSalesInfo
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public decimal Price { get; set; }
        public string Color { get; set; }
        public int Year { get; set;}
    }
}
```

The following contract represents a call to an external data-data source:

```bash
touch ./src/Components/Demo.Domain/Adapters/ISalesDataAdapter.cs
nano ./src/Components/Demo.Domain/Adapters/ISalesDataAdapter.cs
```

```C#
using System.Threading.Tasks;
using Demo.Domain.Entities;

namespace Demo.Domain.Adapters
{
    public interface ISalesDataAdapter
    {
        Task<AutoSalesInfo[]> GetInventory(string make, int year);
    }
}
```

The following adapter class implements the adapter interface by invoking an external url and converts the response into the *AutoSalesInfo* class contained within the domain:

``` bash
touch ./src/Components/Demo.Infra/SalesDataAdapter.cs
nano ./src/Components/Demo.Infra/SalesDataAdapter.cs
```

```C#
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;
using Demo.Domain.Adapters;

namespace Demo.Infra
{
    public class SalesDataAdapter : ISalesDataAdapter
    {
        private readonly ILogger _logger;

        public SalesDataAdapter(
            ILoggerFactory loggerFactory)
        {
            _logger = loggerFactory.CreateLogger("Registration Adapter");
        }

        public async Task<AutoSalesInfo[]> GetInventory(string make, int year)
        {
            _logger.LogDebug("Attempting to download data...");

            var httpClient = new HttpClient();

            HttpResponseMessage response = await httpClient.GetAsync(
                @"https://raw.githubusercontent.com/grecosoft/NetFusion/master/examples/data/inventory.json");

            response.EnsureSuccessStatusCode();
            string responseBody = await response.Content.ReadAsStringAsync();

            _logger.LogDebug(responseBody);

            var data = JsonConvert.DeserializeObject<InventoryResponse>(responseBody);
            return data.SalesInfo.Where(s => s.Make == make && s.Year == year).ToArray();
        }

        private class InventoryResponse
        {
            public AutoSalesInfo[] SalesInfo { get; set; }
        }
    }
}
```

The following data is returned from the above web request:

![IMAGE](./img/messaging/query.async.data.png)

Update the *AdapterModule* to the following:

```bash
nano ./src/Components/Demo.Infra/Plugin/Modules/AdapterModule.cs
```

```C#
using Demo.Domain.Adapters;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra.Plugin.Modules
{
    public class AdapterModule : PluginModule
    {
        public override void RegisterServices(IServiceCollection services)
        {
            services.AddSingleton<IRegistrationDataAdapter, RegistrationDataAdapter>();
            services.AddSingleton<ISalesDataAdapter, SalesDataAdapter>();
        }
    }
}
```


This example will define a handler component named *AutoSalesHandler* as the query consumer.  Define this class as follows within the *Demo.App* project:

```bash
touch ./src/Components/Demo.App/Handlers/AutoSalesHandler.cs
nano ./src/Components/Demo.App/Handlers/AutoSalesHandler.cs
```

```C#
using System;
using System.Linq;
using System.Threading.Tasks;
using Demo.Domain.Adapters;
using Demo.Domain.Entities;
using Demo.Domain.Queries;
using NetFusion.Messaging;

namespace Demo.App.Handlers
{
    public class AutoSalesHandler : IQueryConsumer
    {
        private readonly ISalesDataAdapter _adapter;

        public AutoSalesHandler(ISalesDataAdapter adapter)
        {
            _adapter = adapter;
        }

        [InProcessHandler]
        public async Task<Car[]> Search(QueryCarsOnSale query)
        {
            var results = await _adapter.GetInventory(query.Make, query.Year);

            if (query.Make == "Yugo")
            {
                throw new InvalidOperationException(
                    "Make is not allowed to be sold in US.");
            }

            return results.Select(
                d => new Car {
                    Make = d.Make,
                    Model = d.Model,
                    Year = d.Year,
                    Color = d.Color,
                    Price = d.Price
                }).ToArray();
        }
    }
}
```

---

![IMAGE](./img/lightbulb-icon.png)*Notice that query consumer handlers are any component implementing the IQueryConsumer maker interface with a method accepting a parameter of the query's type.  The handler method is also decorated with the InProcessHandler attribute.*

---

The *NetFusion.Messaging* plugin automatically registers all query consumers with the Service Collection as scoped lifetime components.  There can only be one query-handler for a query.  Add the following WebApi controller method to dispatch the query:

```bash
touch ./src/Demo.WebApi/Controllers/InventoryController.cs
nano ./src/Demo.WebApi/Controllers/InventoryController.cs
```

```C#
using System.Threading.Tasks;
using Demo.Domain.Entities;
using Demo.Domain.Queries;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class InventoryController : ControllerBase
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

Run the WebApi server application and test the execution of the query:

```bash
cd ./src/Demo.WebApi
dotnet run
```



Test the dispatching of the query by invoking the WebApi method as follows:
![image](./img/messaging/query.request.png)

The following shows the verbose log written when a query is dispatched:

![image](./img/messaging/query.log.png)

The next example sends a request that will result in a server side exception.  The details of the log are also shown:

![image](./img/messaging/query.error.request.png)

![image](./img/messaging/query.error.log.png)