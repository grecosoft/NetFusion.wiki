# REST/HAL - Server Side Usage
The following section is specific to server-side code used to configure and return resource relation links.  Reference the following Nuget pacakges from a ASP.NET Core Web API application:
* NetFusion.Web.Mvc
* NetFusion.Rest.Server
* NetFusion.Rest.Resources
* NetFusion.Rest.Common 

## Plug-in Bootstrap Configuration
The bootstrapping of the __NetFusion.Rest.Server__ plug-in is minimal and provides the ___RestApiConfig___ container plug-in configuration used to specify the following:

* __ControllerSuffix__ - Used to specify controller naming convention.  Defaults to "Controller".
* __ControllerDocDirectoryName__ - Optional setting used to specify the directory in which controller XML documents are stored.  Defaults to "ClientDocs".
* __TypeScriptDirectoryName__ - Optional setting used to specify the directory in which TypeScript definitions are stored.  Defaults to "ClientResources".

For returning template based resource URLs, the routing meta-data for all controllers needs to be made available for querying.  To enable the reading of controller route meta-data, specify the __WebMvcConfig__ configuration and set the ___enableRouteMetadata___ property to True.

Like all other plug-in configurations these default values can be overridden during the bootstrap process:

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Container;
using NetFusion.Rest.Server.Modules;

namespace ApiHost.Bootstrap
{
  public static class AppContainerSetup
  {
    public static void Bootstrap(IServiceCollection services)
    {
      var typeResolver = new TypeResolver("ApiHost", "Listing.*");

      AppContainer.Create(typeResolver)
        
       .WithConfig((RestApiConfig restConfig) => {
         restConfig.SetControllerSuffix("ApiController");
         restConfig.SetControllerDocDirectoryName("ApiDocs");
       })
       
       .WithConfig((WebMvcConfig config) => {
         config.EnableRouteMetadata = true;
         config.UseServices(services);
       })
      .Build()
      .Start();
    }
  }
}
```

## ASP.NET Core Pipeline Configuration
All resource REST/HAL link-relations concerns are stored external to the MVC controller within mappings classes.  A controller action method simply returns a resource and a filter applies any HAL information configured by mapping classes.  During the ASP.NET Core startup, the filter can be added to the response pipe-line by placing a call to the ___UseHalFormatter___ method on the services collection.

```C#
using ApiHost.Bootstrap;
using Autofac.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Container;
using NetFusion.Rest.Server.Documentation.Core;
using NetFusion.Rest.Server.Hal;
using System;

namespace ApiHost
{
    public class Startup
    {
        public IConfigurationRoot Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            // Add framework services.
            services.AddMvc(options => {
                options.UseHalFormatter(); 
            });

            services.AddCors();

            AppContainerSetup.Bootstrap(services);
            return new AutofacServiceProvider(AppContainer.Instance.Services);
        }
    }
}

```

### Resource Definitions
Resources are POCOs used to model the external models returned by the API.  These types are usually placed within an assembly named:  BoundContext.Api where BoundContext is a cohesively named part of an overall application (for example:  Invoicing.Api).  HAL based resources derive from the base ___HalResource___ class.  The following is an example:

```C#
using NetFusion.Rest.Resources.Hal;
using System;

namespace Listing.Api.Resources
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
        public decimal PricePerSqFt { get; set; }
        public int YearBuild { get; set; }
    }
}
```

### Resource HAL Link Meta-data
The URIs to be associated with a resource are specified external from resources and controllers.  During the bootstrap process, the __NetFusion.Rest.Server__ plug-in module finds all mapping files and caches the information to be used at runtime to generate resource HAL link-relations.  The following is an example class consisting of mappings for the above resource and associated resources:

```C#
using ApiHost.Controllers;
using Listing.Api.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;

#pragma warning disable CS4014 
namespace ApiHost.Relations
{
  public class ContactRelations : HalResourceMap
  {
    public override void OnBuildResourceMap()
    {
      Map<ListingResource>()
        .LinkMeta<ListingController>(meta =>
        {
          meta.AutoMapSelfRelation();
          meta.AutoMapUpdateRelations();
        })

        .LinkMeta<PriceHistoryController>(meta => 
        {
          meta.Url(RelationTypes.History.Archives, 
            (c, r) => c.GetPriceHistoryEvents(r.ListingId))
              .SetTitle("Price History");

          meta.Url("create:price-history", 
            (c, r) => c.RecordPricingEntry(r.ListingId, null));
        })

        .LinkMeta<TaxHistoryController>(meta => 
        {
          meta.Url("listing:tax-history", 
            (c, r) => c.GetTaxHistory(r.ListingId))
              .SetTitle("Tax History");
        });


      Map<PriceHistoryResource>()
        .LinkMeta<PriceHistoryController>(meta => 
        {
          meta.AutoMapSelfRelation();
          meta.AutoMapUpdateRelations();
      });

      Map<TaxHistoryResource>()
        .LinkMeta<TaxHistoryController>(meta => 
        {
          meta.AutoMapSelfRelation();
          meta.AutoMapUpdateRelations();
        });
      }
   }
}
```

All HAL resource mappings derive from the __HalResourceMap__ class and can be located anywhere within a plug-in.  The following will provide details and examples for each of the provided base mapping methods.  All link meta-data mapping methods are specified using a fluent API based on the resource and/or controller types.  The following is an example:

```C#
Map<ListingResource>()
  .LinkMeta<ListingController>(meta =>
  {
    // call mapping methods here
  });
```

Instead of specifying URL strings within code for a resource's associated links, mappings express the controller methods that should be invoked using a fluent API.  This information is cached and used at runtime when delegating to the ASP.NET Core runtime for link generation.  This provides compile-time checking if a controller's method signature changes and also eliminates the need to update URL strings in the code if a given controller's action method URL changes.

Next are the methods that can be used for specifying the link relations associated with a resource.  The results of each mapping can be tested by invoking the following controller action:

```C#
[HttpGet("{id}"), ActionMeta("property-listing")]
public async Task<ListingResource> GetListing(int id)
{
    var listing = await _listingRepo.GetListing(id);
    var listingResource = _objectMapper.Map<ListingResource>(listing);
    return listingResource;
}
```

---

__Method:__ Url(relName: string, action: Expression<Action<Controller, Resource>>

__Meta Class:__ ResourceLinkMeta<Controller, Resource>

<table><tr><td>
  Allow a resource's URLs to be specified using a fluent syntax typed to a controller and resource.  When this mapping method is used, all URL generation is delegated to the ASP.NET Core infrastructure.  This is the method that should be used when specifing URLs that are handeled by controllers defined in the same application as the mapping.
</td></tr></table>

```C#
using ApiHost.Controllers;
using Listing.Api.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;

#pragma warning disable CS4014 
namespace ApiHost.Relations
{
  public class ContactRelations : HalResourceMap
  {
    public override void OnBuildResourceMap()
    {
      Map<ListingResource>()
        .LinkMeta<PriceHistoryController>(meta => 
        {
          meta.Url(RelationTypes.History.Archives, 
            (c, r) => c.GetPriceHistoryEvents(r.ListingId))
              .SetTitle("Price History");

          meta.Url("create:price-history", 
            (c, r) => c.RecordPricingEntry(r.ListingId, null));
        });
      }
   }
}

```

The following is one of the controller actions referenced in the above mapping:

```C#
    [Route("api/listing/price-history")]
    public class PriceHistoryController : Controller
    {
        ...
 
        [HttpGet("{listingId}/events")]
        public async Task<HalResource> GetPriceHistoryEvents(int listingId)
        {
            var pricingResource = new HalResource(); // Just an empty resource to embed returned array of resources
            var pricingEvents = await _listingRepo.GetPricingHistory(listingId);

          
            var pricingResources = pricingEvents.Select(pe => _objectMapper.Map<PriceHistoryResource>(pe));

            pricingResource.Embed(pricingResources, "events");
            return pricingResource;
        }

```

![IMAGE](./img/infrastructure/rest/MappingControllerAndResource.png)

---

__Method:__ AutoMapSelfRelation 

__Meta Class:__ ResourceLinkMeta<Controller, Resource>

<table><tr><td>
  This method will automatically determine the HAL "self" link based on conventions and define it for the resource.  See the table below for the convention details.
</td></tr></table>

```C#
using ApiHost.Controllers;
using Listing.Api.Resources;
using NetFusion.Rest.Server.Hal;

#pragma warning disable CS4014 
namespace ApiHost.Relations
{
    public class ContactRelations : HalResourceMap
    {
        public override void OnBuildResourceMap()
        {
            Map<ListingResource>()
                .LinkMeta<ListingController>(meta =>
                {
                    meta.AutoMapSelfRelation();
                });
        }
    }
}
```

![IMAGE](./img/infrastructure/rest/AutoSelfMapping.png)

---

__Method:__ AutoMapUpdateRelations 

__Meta Class:__ ResourceLinkMeta<Controller, Resource>

<table><tr><td>
  This method will automatically determine the HAL create, update and delete relation links based on conventions and define them for the resource.  See the table below for a list of the conventions.
</td></tr></table>

```C#
using ApiHost.Controllers;
using Listing.Api.Resources;
using NetFusion.Rest.Server.Hal;

#pragma warning disable CS4014 
namespace ApiHost.Relations
{
    public class ContactRelations : HalResourceMap
    {
        public override void OnBuildResourceMap()
        {
            Map<ListingResource>()
                .LinkMeta<ListingController>(meta =>
                {
                    meta.AutoMapUpdateRelations();
                });
        }
    }
}
```

![IMAGE](./img/infrastructure/rest/AutoUpdateMapping.png)
---

__Method:__ Href(relName: string, method: HttpMethod, href: string) 

__Meta Class:__ ResourceLinkMeta<Resource>

<table><tr><td>
 Allows the mapping of a hard-coded URL or template based URL to an external service API.
</td></tr></table>

``` C#
using ApiHost.Controllers;
using Listing.Api.Resources;
using NetFusion.Rest.Server.Hal;
using System.Net.Http;

#pragma warning disable CS4014
namespace ApiHost.Relations
{
    public class ContactRelations : HalResourceMap
    {
        public override void OnBuildResourceMap()
        {
            Map<ListingResource>()
                .LinkMeta(meta =>
                {
                    meta.Href("amazon", HttpMethod.Get, "http://amazon.com/{productId}");
                });
        }
    }
}
```

![IMAGE](./img/infrastructure/rest/MappingStringUrl.png)
---

__Method:__ Href(relName: string, method: HttpMethod, resourceUrl: Expression<Resource, string>

__Meta Class:__ ResourceLinkMeta<Resource>

<table><tr><td>
  Allows the mapping to specify an URL based on the state of the returned resource using C# string interpolation.
</td></tr></table>

```C#
using ApiHost.Controllers;
using Listing.Api.Resources;
using NetFusion.Rest.Server.Hal;
using System.Net.Http;

#pragma warning disable CS4014
namespace ApiHost.Relations
{
    public class ContactRelations : HalResourceMap
    {
        public override void OnBuildResourceMap()
        {
            Map<ListingResource>()
                .LinkMeta(meta =>
                {
                    meta.Href("property", HttpMethod.Get, 
                      (r) => $"http://realitor.com/listing/{r.ListingId}");
                });
        }
    }
}
```

![IMAGE](./img/infrastructure/rest/MappingStringInterpolation.png)
---

__Method:__ ApplyLinkMetaFrom<Resource>()

__Meta Class:__ HalResourceMeta<Resource>

<table><tr><td>
  Allows the mapping to specify that the meta-data from one resource should be applied to another.  This can be used when there is a base-resource and several related view-model resources.  Often, the view-model will be a different representation of the base-resource and will contain the same link-relations.  A link is only applied if the dependent resource state is exactly the same between the two resources.
</td></tr></table>

```C#
using NetFusion.Rest.Resources.Hal;
using System;

namespace Listing.Api.Resources
{
    public class ListingSummaryViewModel : HalResource
    {
        public int ListingId { get; set; }
        public DateTime DateListed { get; set; }
        public string ZipCode { get; set; }
        public decimal ListPrice { get; set; }
    }
}
```

```C#
using ApiHost.Controllers;
using Listing.Api.Resources;
using NetFusion.Rest.Server.Hal;

#pragma warning disable CS4014 
namespace ApiHost.Relations
{
    public class ContactRelations : HalResourceMap
    {
        public override void OnBuildResourceMap()
        {
            Map<ListingResource>()
                .LinkMeta<PriceHistoryController>(meta => {
                    meta.Url("listing:price-history", (c, r) => c.GetPriceHistoryEvents(r.ListingId))
                        .SetTitle("Price History");

                    meta.Url("create:price-history", (c, r) => c.RecordPricingEntry(r.ListingId, null));
                })

                .LinkMeta<TaxHistoryController>(meta => {
                    meta.Url("listing:tax-history", (c, r) => c.GetTaxHistory(r.ListingId))
                        .SetTitle("Tax History");
                 });

            Map<ListingSummaryViewModel>()
                .ApplyLinkMetaFrom<ListingResource>();
        }
    }
}
```

![IMAGE](./img/infrastructure/rest/MappingApplyFromResource.png)

#### Auto Link Generation Conventions
The following table describes the conventions used when calling the ___AutoMapSelfRelation___ or ___AutoMapUpdateRelation___ mapping methods.  These methods configure links for a resource based on a set of common conventions.  This eliminates the need for the developer to map common resource actions such as get, create, update, and delete.

<table>
  <tr>
    <td>Action</td><td>Convetions</td>
  </tr>
  <tr>
    <td>Get Resource</td>
    <td>
      <ul>
        <li>The controller must have an action method returning the resource type or a task of that resource type.</li>
        <li>The controller's action must be a HTTP GET assocated method.</li>
        <li>The controller's action method takes an identity argument of the same type as the resource property determined to store the resource's identity.  The resource and action method argument need not be named the same.  See below for how a resource property or action argument, representing an identity value, is determined.</li>
      </ul> 
    </td>
  </tr>
  </table>
  
  ``` C#
  [HttpGet("{id}")]
  public async Task<ListingResource> GetListing(int id)
  {
      var listing = await _listingRepo.GetListing(id);
      return _objectMapper.Map<ListingResource>(listing);
  }
  ```
  ---
  <table>
  <tr>
    <td>Action</td><td>Convetions</td>
  </tr>
  <tr>
    <td>Create Resource</td>
    <td>
      <ul>
        <li>The controller must have an action method accepting the resource type as an argument.</li>
        <li>The controller's action must be an HTTP POST associated method.</li>
      </ul>
    </td>
  </tr>
  </table>
  
 ``` C#
  [HttpPost]
  public Task<ListingResource> CreateListing(ListingResource listing)
  {
      throw new NotImplementedException();
  }
 ```
 ---
  
  <table>
  <tr>
    <td>Action</td><td>Convetions</td>
  </tr>
  <tr>
    <td>Update Resource</td>
    <td>
      <ul>
        <li>The controller must have an action method accepting the resource type as an argument.</li>
        <li>The controller's action must be a HTTP PUT or POST associated method.</li>
        <li>The controller's action method takes an identity argument of the same type as the resource property determined to store the resource's identity.  The resource and action method argument need not be named the same.  See below for how a resource property or action argument, representing an identity value, is determined.</li>
    </td>
  </tr>
  </table>
  
 ``` C#
  [HttpPut("{id}")] 
  public Task<ListingResource> UpdateListing(int id, ListingResource listing)
  {
      throw new NotImplementedException();
  }
 ```
 ---
  
  <table>
  <tr>
    <td>Action</td><td>Convetions</td>
  </tr>
  <tr>
    <td>Delete Resource</td>
    <td>
      <ul>       
        <li>The controller's action must be a DELTE associated method.</li>
        <li>The controller's action method takes an identity argument of the same type as the resource property determined to store the resource's identity.  The resource and action method argument need not be named the same.  See below for how a resource property or action argument, representing an identity value, is determined.</li>
      </ul>
    </td>
  </tr>
</table>

 ``` C#
 [HttpDelete("{id}"), ResourceType(typeof(ListingResource))]
  public Task<bool> DeleteListing(int id)
  {
      throw new NotImplementedException();
  }
 ```
 ---

The same conventions are used when determining the resource property and controller action method argument representing an identity value.  The following are valid property and action argument identity names:


<table>
  <tr>
    <td>Resource Class Name</td><td>Property/Argument Name</td>
  </tr>
  <tr>
    <td>Customer</td><td>Id</td>
  </tr>
  <tr>
    <td>CustomerResource</td><td>Id</td>
  </tr>
  <tr>
    <td>CustomerResource</td><td>CustomerResourceId</td>
  </tr>
  <tr>
    <td>Customer</td><td>CustomerId</td>
  </tr>
  <tr>
    <td>CustomerResource</td><td>CustomerId</td>
  </tr>
  <tr>
    <td>CustomerModel</td><td>CustomerId</td>
  </tr>
</table>

### Embedded Resources
In addition to the resource being returned, embedded resources can be associated.  An embedded resource is just a named resource or resource collection that is a child of a parent resource.  The resource name is just a string used to identify the resource to the client.  The following shows a resource being embedded into a parent resource: 

```C#
 [HttpGet("{id}"), ActionMeta("property-listing")]
  public async Task<ListingResource> GetListing(int id)
  {
      var listing = await _listingRepo.GetListing(id);
      var listingResource = _objectMapper.Map<ListingResource>(listing);

      var comment = new CommentResource {
          Message = "Sample embedded resource.",
          UserName = "Sam Smith"
      };

      listingResource.Embed(comment);
      return listingResource;
  }
```

The name used to identify the embedded resource can specified when calling the ___Embed___ method on the parent resource or by decorating the embedded resource with the __NamedResource__ attribute as follows:

```C#
[NamedResource("user-comment")]
public class CommentResource : HalResource
{
    public string Message { get; set; }
    public string UserName { get; set; }
}
```

If the name is passed when calling the ___Embed___ method, it will override the value specified on the resource via the attribute.

When requesting a resource, the client can specify which embedded resources they require.  This is an optional feature that can be used to reduce the amount of data returned to the client without having several specific API methods.  The client conveys this information in a query string parameter.  An application's service component or WebApi controller can inject the __IHalEmbededResourceContext__ service to determine if an embedded resource has been requested.  The client specifies the embedded resources to be returned by adding the 'embed' query string parameter.  If the client does not specify any embedded resources, it is assumed they want all resources.  The following is an example:

```C#
[HttpGet("{id}"), ActionMeta("property-listing")]
public async Task<ListingResource> GetListing(int id)
{
    var listing = await _listingRepo.GetListing(id);
    var listingResource = _objectMapper.Map<ListingResource>(listing);

    if (_resourceContext.IsResourceRequested<CommentResource>())
    {
        var comment = new CommentResource
        {
            Message = "Sample embedded resource.",
            UserName = "Sam Smith"
        };

        listingResource.Embed(comment);

    }

    return listingResource;
}
```

The following request will result in no embedded resources being returned:

![IMAGE](./img/infrastructure/rest/NoEmbeddedResources.png)


If the 'embed' query string is not specified, then all embedded resources will be returned:
![IMAGE](./img/infrastructure/rest/AllEmbeddedResources.png)


Lastly, the client can specify a comma separated value indicating names of the embedded resourced to be returned:
![IMAGE](./img/infrastructure/rest/EmbeddedResourceSpecified.png)



