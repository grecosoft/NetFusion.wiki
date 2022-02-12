# Queries Filters

Query filters provide extension points invoked before a query is dispatched and after the result is returned from the query consumer.  This allows code to be injected for altering the query before it is sent to the consumer or before the result is returned.

| NuGet Packages | NetFusion.Messaging                                      |
| -------------- | -------------------------------------------------------- |
| Registration   | services.CompositeAppBuilder().AddMessaging().Compose(); |
| Types          | QueryDispatchConfig, IPreQueryFilter, IPostQueryFilter   |
| Sample Code   |  [View Code](https://github.com/grecosoft/NetFusion-Examples/tree/master/Examples/Source/CQRS/src) |

A query filter is a class implementing one or both of the below interfaces:

* *IPreQueryFilter*:  Provides a method passed the query before the consumer is called.
* *IPostQueryFilter*:  Provides a method passed the query after the consumer is called but before the result is returned to the caller.

![IMAGE](./img/queries/query.filter.png)

## Built-In Filters

NetFusion provides two filters that can be added to the query pipeline.  The *QueryDispatchConfig*  configuration allows query filters to be enlisted.  Unlike *Message Enrichers*, NetFusion does not automatically configure any filters.  A filter is added by calling the *AddFilter* method provided by *QueryDispatchConfig*.

Below are the current filters available within NetFusion:

* *ResultMapQueryFilter* (Post Filter):  If the result type is a single object or an array of objects, this filter checks if the type, returned by the consumer, matches the type expected by the calling code.  If they are different, the filter delegates to the *IObjectMapper* to determine if a mapping is configured to convert between the two types.  For an array, each item will be mapped.  See the mapping section for additional details.

* *ExpressionQueryFilter* (Post Filter):  If the result of the query, returned from the consumer, implements the *IAttributedEntity* interface, the *IEntityScriptingService* is called to determine if a script named "DynamicQueryReadModel" is registered for the result type.  If so, a dynamic expression can be applied to the result.  This can be used for cases where calculations stored external to the Microservice need to be applied.  See the NetFusion.Roslyn section for additional details.

## Example Filter

The following shows how to add a filter to the query pipeline.  This filter will test if the query implements the *ITimestamp* interface and will add the current time to the query before it is sent to the consumer.  Likewise, the filter will test if the return type implements the *IAttributedEntity* interface and if so, adds the day of the week as a dynamic property.  Note this is just an example and is of little use.

Start by defining the *ITimestamp* interface within the *Demo.Domain* project:

```bash
nano ./src/Components/Demo.Domain/Queries/ITimestamp.cs
```

```C#
using System;

namespace Demo.Domain.Queries
{
    public interface ITimestamp
    {
        DateTime CurrentDate { get; set; }
    }
}
```

Add the following code to the *Demo.Infra* project:

```bash
nano ./src/Components/Demo.Infra/TimeQueryFilter.cs
```

```C#
using System;
using System.Threading.Tasks;
using Demo.Domain.Queries;
using NetFusion.Base.Entity;
using NetFusion.Messaging.Filters;
using NetFusion.Messaging.Types.Contracts;

namespace Demo.Infra
{
    public class TimeQueryFilter :
        IPreQueryFilter,
        IPostQueryFilter
    {
        public Task OnPreExecuteAsync(IQuery query)
        {
            if (query is ITimestamp timestamp)
            {
                timestamp.CurrentDate = DateTime.UtcNow;
            }

            return Task.CompletedTask;
        }

        public Task OnPostExecuteAsync(IQuery query)
        {
            if (query is ITimestamp timestamp && query.Result is IAttributedEntity attributed)
            {
                attributed.Attributes.Values.DayOfWeek = timestamp.CurrentDate.DayOfWeek;
            }
            
            return Task.CompletedTask;
        }
    }
}
```

To test the example, define the following query and result types:

```bash
nano ./src/Components/Demo.Domain/Queries/QuerySensorData.cs
```

```C#
using System;
using NetFusion.Messaging.Types;

namespace Demo.Domain.Queries
{
    public class QuerySensorData : Query<SensorReading>,
        ITimestamp
    {
        public string DeviceId { get; }

        public QuerySensorData(string deviceId)
        {
            DeviceId = deviceId;
        }

        public DateTime CurrentDate { get; set; }
    }
}
```

```bash
nano ./src/Components/Demo.Domain/Queries/SensorReading.cs 
```

```C#
using System.Collections.Generic;
using System.Text.Json.Serialization;
using Destructurama.Attributed;
using NetFusion.Base.Entity;

namespace Demo.Domain.Queries
{
    public class SensorReading : IAttributedEntity
    {
        public SensorReading()
        {
            Attributes = new EntityAttributes();
        }

        public double MinValue { get; set; }
        public double MaxValue { get; set; }

        [NotLogged, JsonIgnore]
        public IEntityAttributes Attributes { get; }

        public IDictionary<string, object> AttributeValues
        {
            get => Attributes.GetValues();
            set => Attributes.SetValues(value);
        }
    }
}
```

Create the following query consumer and WebApi controller to test the execution of the query filter:

```bash
nano ./src/Components/Demo.App/Handlers/TimestampHandler.cs
```

```C#
using Demo.Domain.Queries;
using Microsoft.Extensions.Logging;
using NetFusion.Messaging;

namespace Demo.App.Handlers
{
    public class TimestampHandler : IQueryConsumer
    {
        private readonly ILogger _logger;
        
        public TimestampHandler(ILogger<TimestampHandler> logger)
        {
            _logger = logger;
        }
        
        [InProcessHandler]
        public SensorReading When(QuerySensorData query)
        {
            _logger.LogDebug($"Query Time: {query.CurrentDate}");

            return new SensorReading
            {
                MinValue = 10,
                MaxValue = 130
            };
        }
    }
}
```

```bash
nano ./src/Demo.WebApi/Controllers/QueryFilterController.cs
```

```C#
using Demo.Domain.Queries;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class QueryFilterController : ControllerBase
    {
        private readonly IMessagingService _messaging;

        public QueryFilterController(
            IMessagingService messaging)
        {
            _messaging = messaging;
        }

        [HttpGet("devices/{deviceId}/data")]
        public async Task<IActionResult> ReadSensorData([FromRoute]string deviceId)
        {
            var query = new QuerySensorData(deviceId);
            var reading = await _messaging.DispatchAsync(query);

            return Ok(new
            {
                reading.MinValue,
                reading.MaxValue,
                reading.AttributeValues
            });
        }
    }
}
```

Lastly, within the Program class, add the query filter to the *QueryDispatchConfig* as follows:

```bash
nano ./src/Demo.WebApi/Program.cs
```

```C#
// Add Plugins to the Composite-Container:
builder.Services.CompositeContainer(builder.Configuration, new SerilogExtendedLogger())
    .AddMessaging()

    .InitPluginConfig<QueryDispatchConfig>(c =>
    {
        c.AddFilter<TimeQueryFilter>();
    })

    .AddPlugin<InfraPlugin>()
    .AddPlugin<AppPlugin>()
    .AddPlugin<DomainPlugin>()
    .AddPlugin<WebApiPlugin>()
    .Compose();
```

Test the filter by running the WebApi process and invoking the API:

```bash
cd ./src/Demo.WebApi
dotnet run
```

![IMAGE](./img/messaging/query.filter.result.png)

The following shows the complete log:

![IMAGE](img/messaging/query.filter.log.png)

## Summary

Query filters allow code that applies to a category of queries that is centrality located and eliminates the need to invoke the logic manually before and after the execution of the query.