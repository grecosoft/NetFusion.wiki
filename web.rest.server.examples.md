# REST/HAL Server - Examples

The following sections provide the steps for configuring and returning resources with links using a variety of mapping methods.

## Configuration

Complete the following one-time configurations required to expose REST/HAL resources from ASP.NET Core controller API methods:

1. Add the following NuGet packages to the WebApiHost project:
    * $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Web.Mvc
    * $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Rest.Server
    * $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Rest.Resources
    * $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Rest.Common

2. Add the following code to the *Startup* class used to bootstrap the *NetFusion* application container.  This configuration allows the route metadata to be queried when template based URLs are returned (i.e. /api/customer/{customerId}).

```C#
private IBuiltContainer CreateAppContainer(IServiceCollection services, IConfiguration configuration, ILoggerFactory loggerFactory)
{
    var typeResolver = new TypeResolver(
        "Demo.WebApi",
        "Demo.*");

    return services.CreateAppBuilder(
            configuration, 
            loggerFactory, 
            typeResolver)
        .Bootstrap(c => {
            c.WithConfig((WebMvcConfig cfg) => {
                cfg.EnableRouteMetadata = true;
                cfg.UseServices(services);
            });
        })
        .Build();
}
```

3. Next, alter the *servers.AddMvc* method call within the *Startup* class to be the following.  This inserts the filter that checks for returned resources to the HTTP pipeline.  When the Accept request header value is *application/hal+json* is received, the filter resolves any links associated with the returned resources.

```C#
public IServiceProvider ConfigureServices(IServiceCollection services)
{
    services.AddMvc(options => {
        options.UseHalFormatter();
    });

    var builtContainer = CreateAppContainer(services, _configuration, _loggerFactory);

    builtContainer.Start();
    return builtContainer.ServiceProvider;
}
```

## Resource Mapping

The examples will add all of the resource mappings to a single derived *HalResourceMap* class.  For a production applications, multiple mapping files should be used for better organization.  These mapping classes can also be located as child classes within their corresponding WebApi controllers.  Add a mapping file to the WebApiHost project as follows:

* mkdir ./src/Demo.WebApi/HalMappings
* $ > ./src/Demo.WebApi/HalMappings/ResourceMappings.cs
* $ nano ./src/Demo.WebApi/HalMappings/ResourceMappings.cs

```C#
using NetFusion.Rest.Server.Hal;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            public override void OnBuildResourceMap()
            {
            }
        }
    }
}
```

## Boilerplate Example Code

The following sections illustrate the different mapping methods used to specify the links associated with a given resource.

Create the following resources within the Demo.Api project as follows:

* $ dotnet add ./src/Demo.Api/Demo.Api.csproj package NetFusion.Rest.Resources
* $ mkdir ./src/Demo.Api/Resources
* $ > ./src/Demo.Api/Resources/ListingResource.cs
* $ nano ./src/Demo.Api/Resources/ListingResource.cs

```C#
using NetFusion.Rest.Resources.Hal;
using System;

namespace Demo.Api.Resources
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

* $ > ./src/Demo.Api/Resources/PriceHistoryResource.cs
* $ nano ./src/Demo.Api/Resources/PriceHistoryResource.cs

```C#
using NetFusion.Rest.Resources.Hal;
using System;

namespace Demo.Api.Resources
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

* $ > ./src/Demo.WebApi/Controllers/ListingController.cs
* $ nano ./src/Demo.WebApi/Controllers/ListingController.cs

```C#
using Demo.Api.Resources;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Rest.Server.Resources;
using System;
using System.Threading.Tasks;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    public class ListingController : Controller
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

            return Task.FromResult(listing);
        }

        [HttpPut("{id}")]
        public Task<ListingResource> UpdateListing(int id, ListingResource listing)
        {
            listing.ListingId = id;
            return Task.FromResult(listing);
        }

        [HttpDelete("{id}"), ResourceType(typeof(ListingResource))]
        public string DeleteListing(int id)
        {
            return $"DELETED: {id}";
        }
    }
}
```

* $ > ./src/Demo.WebApi/Controllers/PriceHistoryController.cs
* $ nano ./src/Demo.WebApi/Controllers/PriceHistoryController.cs

```C#
using Demo.Api.Resources;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Rest.Resources.Hal;
using NetFusion.Web.Mvc.Metadata;
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Demo.WebApi.Controllers
{
    [Route("api/listing/price-history"), GroupMeta("Listing")]
    public class PriceHistoryController : Controller
    {

        [HttpGet("{id}")]
        public Task<PriceHistoryResource> GetPriceHistory(int id)
        {
            var history = GetPricingHistory().FirstOrDefault(h => h.PriceHistoryId == id);
            return Task.FromResult(history);
        }

        [HttpGet("{listingId}/events"), ActionMeta("PriceHistory")]
        public Task<HalResource> GetPriceHistoryEvents(int listingId)
        {
            var items = GetPricingHistory().Where(h => h.ListingId == listingId);
            var historyResource = new HalResource();
            historyResource.Embed(items, "price-history");

            return Task.FromResult(historyResource);
        }

        private PriceHistoryResource[] GetPricingHistory()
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

* $ nano ./src/Demo.WebApi/HalMappings/ResourceMappings.cs

```C#
using Demo.Api.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;
using Demo.WebApi.Controllers;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            public override void OnBuildResourceMap()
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

Test the above mappings using Postman:

* Assure the Accept HTTP header is:  application/hal+json
* Execute a GET to the following URL:  http://localhost:5000/api/listing/1000

![IMAGE](./img/infrastructure/rest/FluentMappings.png)

### Hard-Coding URL String

This example shows how to add a hard-coded relation link.  This is best used when referencing an external related resource not managed by the application.  Comment out or delete the current mappings and add the following:

```C#
using Demo.Api.Resources;
using NetFusion.Rest.Server.Hal;
using System.Net.Http;
using System.Net.Http;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            public override void OnBuildResourceMap()
            {
                Map<ListingResource>()
                    .LinkMeta(meta => meta.Href("conn", HttpMethod.Get, "https://www.realtor.com/propertyrecord-search/Connecticut"))
                    .LinkMeta(meta => meta.Href("conn-cheshire", HttpMethod.Get, "https://www.realtor.com/realestateandhomes-search/Cheshire_CT"));
            }
        }
    }
}
```

Test the above mappings using Postman:

* Assure the Accept HTTP header is:  application/hal+json
* Execute a GET to the following URL:  http://localhost:5000/api/listing/1000

![IMAGE](./img/infrastructure/rest/HardCodedMappings.png)

### Resource String Interpolated URL String

This example shows how to add a url string containing values from properties of the resource.  This mapping should be used when referencing an external related resource where the URL is based on properties of the resource.  Comment out or delete the current mappings and add the following:

```C#
using Demo.Api.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;
using System.Net.Http;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            public override void OnBuildResourceMap()
            {
                Map<ListingResource>()
                    .LinkMeta(meta => meta.Href(RelationTypes.Alternate, HttpMethod.Get, r => $"http://www.homes.com/for/sale/{r.ListingId}"));
            }
        }
    }
}
```

Test the above mappings using Postman:

* Assure the Accept HTTP header is:  application/hal+json
* Execute a GET to the following URL:  http://localhost:5000/api/listing/1000

![IMAGE](./img/infrastructure/rest/ResourceStringMappings.png)

### URL Templates

The following example shows how to return a resource link consisting of a template.  This type of URL can be used to reduce the number of returned resource links to the client.  However, this type of URL depends on the client to replace the URL tokens with values.  Comment out or delete the current mappings and add the following:

```C#
using Demo.Api.Resources;
using NetFusion.Rest.Resources.Hal;
using NetFusion.Rest.Server.Hal;
using System.Threading.Tasks;
using Demo.WebApi.Controllers;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            public override void OnBuildResourceMap()
            {
                Map<ListingResource>()
                    .LinkMeta<PriceHistoryController>(meta => meta.UrlTemplate<int, Task<HalResource>>(
                        "listing:prices", c => c.GetPriceHistoryEvents));
            }
        }
    }
}
```

*Note:* Returning template based URL's requires the controller and action method to be decorated with the GroupMeta and ActionMeta attributes:

```C#
// ...

namespace WebApiHost.Controllers
{
    [Route("api/listing/price-history"), GroupMeta("Listing")]
    public class PriceHistoryController : Controller
    {
        [HttpGet("{listingId}/events"), ActionMeta("PriceHistory")]
        public Task<HalResource> GetPriceHistoryEvents(int listingId)
        {
           ...
        }
    }
}
// ...

```

Test the above mappings using Postman:

* Assure the Accept HTTP header is:  application/hal+json
* Execute a GET to the following URL:  http://localhost:5000/api/listing/1000

![IMAGE](./img/infrastructure/rest/TemplateMappings.png)

### Auto Mapping

Auto mappings allows resource links URLs to be automatically configured based on a set of conventions.  Conventions exist for Self, Create, Update, and Delete relation URLs. 
Comment out or delete the current mappings and add the following:

```C#
using Demo.Api.Resources;
using NetFusion.Rest.Server.Hal;
using Demo.WebApi.Controllers;

namespace Demo.WebApi.HalMappings
{
#pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            public override void OnBuildResourceMap()
            {
                Map<ListingResource>()
                    .LinkMeta<ListingController>(meta => {
                        meta.AutoMapSelfRelation();
                        meta.AutoMapUpdateRelations();
                });
            }
        }
    }
}
```

Test the above mappings using Postman:

* Assure the Accept HTTP header is:  application/hal+json
* Execute a GET to the following URL:  http://localhost:5000/api/listing/1000

![IMAGE](./img/infrastructure/rest/AutoMappings.png)

### Shared Mappings

The last method allows mapping one resource mappings to another resource.  This is used when another resource type represents a different view of the same underlying resource.  This is often the case when different view models are created for a resource type.  In this case, the same links for the underlying resource should be returned for the view models.

Create the following view model:

* $ > ./src/Demo.Api/Resources/ListingSummaryResource.cs
* $ > nano ./src/Demo.Api/Resources/ListingSummaryResource.cs

```C#
using System;
using NetFusion.Rest.Resources.Hal;

namespace Demo.Api.Resources
{
    public class ListingSummaryResource : HalResource
    {
        public int ListingId { get; set; }
        public string ZipCode { get; set; }
        public DateTime DateListed { get; set; }
        public decimal ListPrice { get; set; }
    }
}
```

Add the following action method to the existing *ListingController** returning the above summary resource:

```C#
[HttpGet("summary/{id}")]
public Task<ListingSummaryResource> GetListingSummary(int id)
{
    var listing = new ListingSummaryResource
    {
        ListingId = id,
        ZipCode = "06410",
        DateListed = DateTime.Parse("5/5/2016"),
        ListPrice = 300_000M
    };

    return Task.FromResult(listing);
}
```

Update the *ResourceMappings* class to contain the following:

```C#
using Demo.Api.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;
using Demo.WebApi.Controllers;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            public override void OnBuildResourceMap()
            {
                Map<ListingResource>()
                    .LinkMeta<ListingController>(meta =>
                    {
                        meta.Url(RelationTypes.Self, (c, r) => c.GetListing(r.ListingId));
                        meta.Url("listing:update", (c, r) => c.UpdateListing(r.ListingId, null));
                        meta.Url("listing:delete", (c, r) => c.DeleteListing(r.ListingId));
                    })

                    .LinkMeta<PriceHistoryController>(meta =>
                    {
                        meta.Url(RelationTypes.History.Archives, (c, r) => c.GetPriceHistoryEvents(r.ListingId));
                    });

                Map<ListingSummaryResource>()
                    .ApplyLinkMetaFrom<ListingResource>();
            }
        }
    }
}

```

Test the above mappings using Postman:

* Assure the Accept HTTP header is:  application/hal+json
* Execute a GET to the following URL:  http://localhost:5000/api/listing/summary/1000

![IMAGE](./img/infrastructure/rest/SharedMapping.png)

## Embedded Resources

A returned resource can also have named resources embedded.  A resource's embedded resources is just a key/value pair of related resources.  The embedded resources can be either single or a collection of resources.  When a resource with embedded resources is returned, the REST/HAL links are also applied.

The example will be changed so the price history is returned as an embedded resource.

Create a new controller as follows:

* $ > ./src/Demo.WebApi/Controllers/ListingEmbeddedController.cs
* $ nano ./src/Demo.WebApi/Controllers/ListingEmbeddedController.cs

```C#
using Demo.Api.Resources;
using Microsoft.AspNetCore.Mvc;
using System;
using System.Threading.Tasks;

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

        private PriceHistoryResource[] GetPricingHistory()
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

Next, update the **ResourceMapping** class to define links for PriceHistory resource:

```C#
using Demo.Api.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;
using Demo.WebApi.Controllers;

namespace Demo.WebApi.HalMappings
{
    #pragma warning disable CS4014
    namespace ApiHost.Relations
    {
        public class ResourceMappings : HalResourceMap
        {
            public override void OnBuildResourceMap()
            {
                Map<ListingResource>()
                    .LinkMeta<ListingController>(meta =>
                    {
                        meta.Url(RelationTypes.Self, (c, r) => c.GetListing(r.ListingId));
                        meta.Url("listing:update", (c, r) => c.UpdateListing(r.ListingId, null));
                        meta.Url("listing:delete", (c, r) => c.DeleteListing(r.ListingId));
                    })

                    .LinkMeta<PriceHistoryController>(meta =>
                    {
                        meta.Url(RelationTypes.History.Archives, (c, r) => c.GetPriceHistoryEvents(r.ListingId));
                    });

                Map<PriceHistoryResource>()
                    .LinkMeta<PriceHistoryController>(meta => {
                        meta.AutoMapSelfRelation();
                    });
            }
        }
    }
}

```

Test the above mappings using Postman:

* Assure the Accept HTTP header is:  application/hal+json
* Execute a GET to the following URL:  http://localhost:5000/api/listingembedded/1000

![IMAGE](./img/infrastructure/rest/EmbeddedResource.png)

## Defining Server API Entry Point

This step is not necessary for invoking REST API services but provides the client with a known entry point used to lookup the entry routes provided by the service.  This will be utilized by the client quick-start when making API calls from client.

Add an entry point resource to the *Demo.WebApi* project as follows:

* $ mkdir ./src/Demo.WebApi/Resources
* $ > ./src/Demo.WebApi/Resources/EntryPointResource.cs
* $ nano ./src/Demo.WebApi/Resources/EntryPointResource.cs

```C#
using Demo.Api.Resources;
using NetFusion.Rest.Resources.Hal;
using NetFusion.Rest.Server.Hal;
using System.Threading.Tasks;
using Demo.WebApi.Controllers;

#pragma warning disable CS4014
namespace Demo.WebApi.Resources
{
    public class EntryPointResource : HalResource
    {
    }

    public class EntityPointResourceMap : HalResourceMap
    {
        public override void OnBuildResourceMap()
        {
            Map<EntryPointResource>()
                .LinkMeta<ListingController>(meta =>
                {

                    meta.UrlTemplate<int, Task<ListingResource>>("listing:entry", c => c.GetListing);
                    meta.UrlTemplate<int, Task<ListingSummaryResource>>("listing:summary", c => c.GetListingSummary);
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
    [Route("api/[controller]"), GroupMeta("Listing")]
    public class ListingController : Controller ...

    [HttpGet("{id}"), ActionMeta("GetListing")]
    public Task<ListingResource> GetListing(int id) ...

    [HttpGet("summary/{id}"), ActionMeta("GetListingSummary")]
    public Task<ListingSummaryResource> GetListingSummary(int id) ...
```

```C#
    [Route("api/listing/price-history"), GroupMeta("Listing")]
    public class PriceHistoryController : Controller ...


    [HttpGet("{id}"), ActionMeta("GetPriceHistory")]
    public Task<PriceHistoryResource> GetPriceHistory(int id) ...
```

Lastly, add the following  method to the *ListingController* class:

```C#
[HttpGet("entry")]
public EntryPointResource GetEntryPoint()
{
    return new EntryPointResource();
}
```

Test the above mappings using Postman:

* Assure the Accept HTTP header is:  application/hal+json
* Execute a GET to the following URL:  http://localhost:5000/api/listing/entry

![IMAGE](./img/infrastructure/rest/EntryPointResource.png)


