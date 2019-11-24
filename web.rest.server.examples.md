# REST/HAL Server - Examples

The following sections provide the steps for configuring and returning resources with links using a variety of mapping methods.

| nuget    | NetFusion.Rest.Server                               |
| -------- | --------------------------------------------------- |
| register | services.CompositeAppBuilder().AddRest().Compose(); |
| types    | HalResourceMap, GroupMeta, ActionMeta               |

| nuget | NetFusion.Rest.Resources |
| ----- | ------------------------ |
| types | HalResource              |


## Setup

The NuGet packages and configuration of the *NetFusion.Rest.Server* plugin can be found in the [overview](./web.rest.server.overview) section.  This must be completed before following examples can be executed.

## Resource Mapping

The examples will add all of the resource mappings to a single derived *HalResourceMap* class.  For a production applications, multiple mapping files should be used for better organization.  These mapping classes can also be located as child classes within their corresponding WebApi controllers.  Add a mapping file to the *Demo.WebApi* project as follows:

```bash
# The following assumes Demo is the current working directory.
mkdir ./src/Demo.WebApi/HalMappings
nano ./src/Demo.WebApi/HalMappings/ResourceMappings.cs
```

```C#
using NetFusion.Rest.Server.Hal;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            protected override void OnBuildResourceMap()
            {
            }
        }
    }
}
```

## Boilerplate Example Code

The following sections illustrate the different mapping methods used to specify the links associated with a given resource.  Remember that the examples are a step above Console.Writeline("Hello World") so the examples are a bit more detailed.

Create the following resources within the Demo.Api project as follows:

```bash
nano ./src/Demo.WebApi/Resources/ListingResource
```

```C#
using NetFusion.Rest.Resources.Hal;
using System;

namespace Demo.WebApi.Resources
{
    public class ListingResource : HalResource
    {
        public int ListingId { get; set; }
        public DateTime DateListed { get; set; }
        public int NumberBeds { get; set; }
        public int NumberFullBaths { get; set; }
        public int NumberHalfBaths { get; set; }
        public int SquareFeet { get; set; }
        public decimal AcresLot { get; set; }
        public string Address { get; set; }
        public string City { get; set; }
        public string State { get; set; }
        public string ZipCode { get; set; }
        public decimal ListPrice { get; set; }
        public int YearBuild { get; set; }
    }
}
```

```bash
nano ./src/Demo.WebApi/Resources/PriceHistoryResource.cs
```

```C#
using NetFusion.Rest.Resources.Hal;
using System;

namespace Demo.DemoApi.Resources
{
    public class PriceHistoryResource : HalResource
    {
        public int PriceHistoryId { get; set; }
        public int ListingId { get; set; }
        public DateTime DateOfEvent { get; set; }
        public string Event { get; set; }
        public decimal Price { get; set; }
        public string Source { get; set; }
    }
}
```

Create the following controllers:

```bash
nano ./src/Demo.WebApi/Controllers/ListingController.cs
```

```C#
using Microsoft.AspNetCore.Mvc;
using System;
using System.Threading.Tasks;
using Demo.WebApi.Resources;
using NetFusion.Web.Mvc.Metadata;

namespace Demo.WebApi.Controllers
{
    [ApiController]
    [Route("api/[controller]"), GroupMeta("Listing")]
    public class ListingController : ControllerBase
    {
        [HttpGet("{id}"), ActionMeta("GetListing")]
        public Task<ListingResource> GetListing(int id)
        {
            var listing = new ListingResource
            {
                ListingId = id,
                AcresLot = 3,
                Address = "112 Main Avenue",
                City = "Cheshire",
                State = "CT",
                ZipCode = "06410",
                DateListed = DateTime.Parse("5/5/2016"),
                ListPrice = 300_000M,
                NumberBeds = 5,
                NumberFullBaths = 3,
                NumberHalfBaths = 2,
                SquareFeet = 2500,
                YearBuild = 1986,
            };

            return Task.FromResult(listing);
        }

        [HttpPut("{id}")]
        public Task<ListingResource> UpdateListing(int id, ListingResource listing)
        {
            listing.ListingId = id;
            return Task.FromResult(listing);
        }

        [HttpDelete("{id}")]
        public string DeleteListing(int id)
        {
            return $"DELETED: {id}";
        }
    }
}
```

```bash
nano ./src/Demo.WebApi/Controllers/PriceHistoryController.cs
```

```C#
using Microsoft.AspNetCore.Mvc;
using NetFusion.Rest.Resources.Hal;
using NetFusion.Web.Mvc.Metadata;
using System;
using System.Linq;
using System.Threading.Tasks;
using Demo.WebApi.Resources;

namespace Demo.WebApi.Controllers
{
    [ApiController]
    [Route("api/listing/price-history"), GroupMeta("History")]
    public class PriceHistoryController : ControllerBase
    {
        [HttpGet("{id}"), ActionMeta("PriceHistory")]
        public Task<PriceHistoryResource> GetPriceHistory(int id)
        {
            var history = GetPricingHistory().FirstOrDefault(h => h.PriceHistoryId == id);
            return Task.FromResult(history);
        }

        [HttpGet("{listingId}/events"), ActionMeta("PriceHistoryEvents")]
        public Task<HalResource> GetPriceHistoryEvents(int listingId)
        {
            var items = GetPricingHistory().Where(h => h.ListingId == listingId);
            var historyResource = new HalResource();
            historyResource.Embed(items, "price-history");

            return Task.FromResult(historyResource);
        }

        private static PriceHistoryResource[] GetPricingHistory()
        {
            return new PriceHistoryResource[] {
                new PriceHistoryResource {
                    ListingId = 1000,
                    DateOfEvent = DateTime.Parse("5/5/2016"),
                    PriceHistoryId = 2000,
                    Event = "Listed",
                    Price = 300_000,
                    Source = "SMARTMLS" },

                new PriceHistoryResource {
                    ListingId = 1000,
                    DateOfEvent = DateTime.Parse("7/6/2016"),
                    PriceHistoryId = 2001,
                    Event = "Price Changed",
                    Price = 285_000,
                    Source = "SMARTMLS" }
            };
        }
    }
}
```

## Resource Linking Examples

With the above example resources and controllers in place, the following will illustrate each of the mapping methods for specifying a resource's links.

### Controller/Resource Lambda Expression

Add the following expression based link mappings to the *ResourceMappings* file:

```bash
nano ./src/Demo.WebApi/HalMappings/ResourceMappings.cs
```

```C#
using Demo.WebApi.Controllers;
using Demo.WebApi.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            protected override void OnBuildResourceMap()
            {
                Map<ListingResource>()
                    .LinkMeta<ListingController>(meta =>
                    {
                        meta.Url(RelationTypes.Self, (c, r) => c.GetListing(r.ListingId));
                        meta.Url("listing:update", (c, r) => c.UpdateListing(r.ListingId, null));
                        meta.Url("listing:delete", (c, r) => c.DeleteListing(r.ListingId));
                    })

                    .LinkMeta<PriceHistoryController>(meta => {
                        meta.Url(RelationTypes.History.Archives, (c, r) => c.GetPriceHistoryEvents(r.ListingId));
                    });
            }
        }
    }
}
```

Test the above mappings by running the service and using your HTTP Client of choice:

```bash
cd ./src/Demo.WebApi
dotnet run
```

* **Assure the Accept HTTP header is:  application/hal+json**
* Execute a GET to the following URL:  http://localhost:5000/api/listing/1000

![IMAGE](./img/rest/expression-link-map.png)

### Hard-Coding URL String

This example shows how to add a hard-coded relation link.  This is best used when referencing an external related resource not managed by the application.  Comment out current mappings and add the following:

```C#
using System.Net.Http;
using Demo.WebApi.Resources;
using NetFusion.Rest.Server.Hal;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            protected override void OnBuildResourceMap()
            {
                 Map<ListingResource>()
                    .LinkMeta(meta => meta.Href("conn", HttpMethod.Get, "https://www.realtor.com/propertyrecord-search/Connecticut"))
                    .LinkMeta(meta => meta.Href("conn-cheshire", HttpMethod.Get, "https://www.realtor.com/realestateandhomes-search/Cheshire_CT"));
            }
        }
    }
}


```

Test the above mappings by running the service and using your HTTP Client of choice:

```bash
cd ./src/Demo.WebApi
dotnet run
```

* **Assure the Accept HTTP header is:  application/hal+json**
* Execute a GET to the following URL:  http://localhost:5000/api/listing/1000

![IMAGE](./img/rest/string-link-map.png)

### Resource String Interpolated URL String

This example shows how to add an URL string containing values from properties of the resource.  This mapping should be used when referencing an external URL based on properties of the resource.  Comment out the current mappings and add the following:

```C#
using System.Net.Http;
using Demo.WebApi.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            protected override void OnBuildResourceMap()
            {
                 Map<ListingResource>()
                    .LinkMeta(meta => meta.Href(RelationTypes.Alternate, HttpMethod.Get, r => $"http://www.homes.com/for/sale/{r.ListingId}"));
            }
        }
    }
}
```

Test the above mappings by running the service and using your HTTP Client of choice:

```bash
cd ./src/Demo.WebApi
dotnet run
```

* **Assure the Accept HTTP header is:  application/hal+json**
* Execute a GET to the following URL:  http://localhost:5000/api/listing/1000

![IMAGE](./img/rest/interpolation-link-map.png)

### URL Templates

The following example shows how to return a resource link consisting of a template.  This type of URL can be used to reduce the number of returned resource links to the client.  However, this type of URL depends on the client to replace the URL tokens with values.  Comment out the current mappings and add the following:

```C#
using System.Threading.Tasks;
using Demo.WebApi.Controllers;
using Demo.WebApi.Resources;
using NetFusion.Rest.Resources.Hal;
using NetFusion.Rest.Server.Hal;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            protected override void OnBuildResourceMap()
            {
                 Map<ListingResource>()
                    .LinkMeta<PriceHistoryController>(meta => meta.UrlTemplate<int, Task<HalResource>>(
                        "listing:prices", c => c.GetPriceHistoryEvents));
            }
        }
    }
}


```

---

![IMAGE](./img/lightbulb-icon.png)**Note**: Returning template based URL's require the controller and action method to be decorated with the *GroupMeta* and *ActionMeta* attributes as shown below.

---

```C#
namespace Demo.WebApi.Controllers
{
    [ApiController]
    [Route("api/listing/price-history"), GroupMeta("History")]
    public class PriceHistoryController : ControllerBase
    {
        // ...
        
        [HttpGet("{listingId}/events"), ActionMeta("PriceHistoryEvents")]
        public Task<HalResource> GetPriceHistoryEvents(int listingId)
        {
            var items = GetPricingHistory().Where(h => h.ListingId == listingId);
            var historyResource = new HalResource();
            historyResource.Embed(items, "price-history");

            return Task.FromResult(historyResource);
        }
        
        // ... 
    }
}
```

Test the above mappings by running the service and using your HTTP Client of choice:

```bash
cd ./src/Demo.WebApi
dotnet run
```

* **Assure the Accept HTTP header is:  application/hal+json**
* Execute a GET to the following URL:  http://localhost:5000/api/listing/1000

![IMAGE](./img/rest/template-link-map.png)

## Embedded Resources

A returned resource can also have named resources embedded.  A resource's embedded resources is just a key/value pair of related resources.  The embedded resources can be either single or a collection of resources.  When a resource with embedded resources is returned, the REST/HAL links are also applied.

The example will be changed so the price history is returned as an embedded resource.

Create a new controller as follows:

```bash
# The following assumes Demo is the working directory.
nano ./src/Demo.WebApi/Controllers/ListingEmbeddedController.cs
```

```C#
using Microsoft.AspNetCore.Mvc;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using Demo.WebApi.Resources;
using NetFusion.Rest.Resources.Hal;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    public class ListingEmbeddedController : Controller
    {
        [HttpGet("{id}")]
        public Task<ListingResource> GetListing(int id)
        {
            var listing = new ListingResource
            {
                ListingId = id,
                AcresLot = 3,
                Address = "112 Main Avenue",
                City = "Cheshire",
                State = "CT",
                ZipCode = "06410",
                DateListed = DateTime.Parse("5/5/2016"),
                ListPrice = 300_000M,
                NumberBeds = 5,
                NumberFullBaths = 3,
                NumberHalfBaths = 2,
                SquareFeet = 2500,
                YearBuild = 1986,
            };

            var priceHistory = GetPricingHistory();
            listing.Embed(priceHistory, "price-history");

            return Task.FromResult(listing);
        }

        private static IEnumerable<PriceHistoryResource> GetPricingHistory()
        {
            return new[] {
                new PriceHistoryResource {
                    ListingId = 1000,
                    DateOfEvent = DateTime.Parse("5/5/2016"),
                    PriceHistoryId = 2000,
                    Event = "Listed",
                    Price = 300_000,
                    Source = "SMARTMLS" },

                new PriceHistoryResource {
                    ListingId = 1000,
                    DateOfEvent = DateTime.Parse("7/6/2016"),
                    PriceHistoryId = 2001,
                    Event = "Price Changed",
                    Price = 285_000,
                    Source = "SMARTMLS" }
            };
        }
    }
}
```

Next, update the *ResourceMapping* class to define links for *PriceHistory* resource:

```C#
using Demo.WebApi.Controllers;
using Demo.WebApi.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            protected override void OnBuildResourceMap()
            {
                 Map<ListingResource>()
                    .LinkMeta<ListingController>(meta =>
                    {
                        meta.Url(RelationTypes.Self, (c, r) => c.GetListing(r.ListingId));
                        meta.Url("listing:update", (c, r) => c.UpdateListing(r.ListingId, null));
                        meta.Url("listing:delete", (c, r) => c.DeleteListing(r.ListingId));
                    });
                
                Map<PriceHistoryResource>()
                    .LinkMeta<PriceHistoryController>(meta =>
                    {
                        meta.Url(RelationTypes.Self, (c, r) => c.GetPriceHistory(r.PriceHistoryId));
                        meta.Url("Events", (c, r) => c.GetPriceHistoryEvents(r.ListingId));
                    });
            }
        }
    }
}

```

Test the above mappings by running the service and using your HTTP Client of choice:

```bash
cd ./src/Demo.WebApi
dotnet run
```

* **Assure the Accept HTTP header is:  application/hal+json**
* Execute a GET to the following URL:  http://localhost:5000/api/listingembedded/1000

![IMAGE](./img/rest/embedded-resource.png)

## Defining Server API Entry Point

This step is not necessary for invoking REST API services but provides the client with a known entry point used to lookup the entry routes provided by the service.  

Add an entry point resource to the *Demo.WebApi* project as follows:

```bash
# The following assumes Demo is the current working directory.
nano ./src/Demo.WebApi/Resources/EntryPointResource.cs
```

```C#
using NetFusion.Rest.Resources.Hal;
using NetFusion.Rest.Server.Hal;
using System.Threading.Tasks;
using Demo.WebApi.Controllers;

#pragma warning disable CS4014
namespace Demo.WebApi.Resources
{
    public class EntityPointResourceMap : HalResourceMap
    {
        protected override void OnBuildResourceMap()
        {
            Map<HalEntryPointResource>()
                .LinkMeta<ListingController>(meta =>
                {
                    meta.UrlTemplate<int, Task<ListingResource>>("listing:entry", c => c.GetListing);
                })
                .LinkMeta<PriceHistoryController>(meta =>
                {
                    meta.UrlTemplate<int, Task<PriceHistoryResource>>("history:entry", c => c.GetPriceHistory);
                });
        }
    }
}
```

Since the above links are specified as templates and will need to be looked up at link resolution time, add the *GroupMeta* attribute to the *ListingController* and *PriceHistoryController* classes.  Also, add the *ActionMeta* to the controller methods specified with the *UseTemplate* method above.  Below is a summary of the changes:

```C#
[ApiController]
[Route("api/[controller]"), GroupMeta("Listing")]
public class ListingController : ControllerBase
{
    [HttpGet("{id}"), ActionMeta("GetListing")]
    public Task<ListingResource> GetListing(int id) 
    
    // ...
```

```C#
[ApiController]
[Route("api/listing/price-history"), GroupMeta("History")]
public class PriceHistoryController : ControllerBase
{
    [HttpGet("{id}"), ActionMeta("PriceHistory")]
    public Task<PriceHistoryResource> GetPriceHistory(int id)
        
    // ...
```

Lastly, add the following  method to the *ListingController* class:

```C#
[HttpGet("entry")]
public HalEntryPointResource GetEntryPoint()
{
    return new HalEntryPointResource
    {
        Version = GetType().Assembly.GetName().Version.ToString()
    };
}
```

Test the retrieval of the entry resource:

```bash
cd ./src/Demo.WebApi
dotnet run
```

* **Assure the Accept HTTP header is:  application/hal+json**

* Execute a GET to the following URL:  http://localhost:5000/api/listing/entry

![IMAGE](./img/rest/entry-resource.png)