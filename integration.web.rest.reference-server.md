# Server Side Usage
The following section is specific to server-side code used to configure and return resource relation URIs.  Reference the following Nuget pacakges from a ASP.NET Core Web API application:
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
All resource REST/HAL link-relations concerns are stored external to the MVC controller within mappings classes.  A controller simply returns a resources and a MVC filter will apply any resource HAL information to the resource configured by a mapping class.  During the ASP.NET Core startup, the filter can be added to the response pipe-line by adding a call to the ___UseHalFormatter___ on the services collection.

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

                options.Filters.Add(typeof(ResourceDocFilter), 0);
            });

            services.AddCors();

            AppContainerSetup.Bootstrap(services);
            return new AutofacServiceProvider(AppContainer.Instance.Services);
        }
    }
}

```


### Resource Definitions
Resources are POCOs used to model the external models returned by the API.  These types are usually placed within an assembly named:  BoundContext.Api where BoundContext is a cohesive named part of an overall application (for example:  Invoicing.Api).  HAL based resources derive from the base ___HalResource___ class.  The following is an example:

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
The URIs to be associated with a resource are specified external from resources and controllers.  During the bootstrap process, a __NetFusion.Rest.Server__ plug-in module finds all mapping files and caches the information to be used at runtime to generate resource HAL link-relations.  The following is an example class consisting of mappings for the above resource and other associated resources:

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

All HAL resource mappings derive from the __HalResourceMap__ class and can be located anywhere within an application centric plug-in.  The following will provide details and examples for each of the provided base mapping methods.  All link meta-data mapping methods are specified using a fluent API based on the controller and resource types.  The following is an example:

```C#
Map<ListingResource>()
  .LinkMeta<ListingController>(meta =>
  {
    // call mapping methods here
  });
```

Instead of specifying URL strings within code for a resource's associated links, the mapping expresses the controller methods that should be invoked using a fluent API.  This information is cached and used at runtime when delegating to the ASP.NET Core runtime for link generation based on the current configuration.  This provides compile-time checking if a controller's method signature changes and also eliminates the need to update URL strings in the code if a given controller's action method URL changes.

The following are the methods that can be used for specifying the link relations associated with a resource.

---

__Method:__ Url(relName: string, action: Expression<Action<Controller, Resource>>

__Meta Class:__ ResourceLinkMeta<Controller, Resource>

<table><tr><td>
  Allow a resource's URLs to be specified using a fluent syntax typed to a controller and resource.  When this mapping method is used, all URL generation is delegated to the ASP.NET Core infrastructure.  This is the method that should be used when specifing URLs that are handeled by controllers defined in the application as the mappings.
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
---

__Method:__ AutoMapSelfRelation 

__Meta Class:__ ResourceLinkMeta<Controller, Resource>

<table><tr><td>
  This method will automatically determine the HAL self link based on conventions and define it for the resource.  See the table below for the convention details.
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
---

__Method:__ Href(relName: string, method: HttpMethod, href: string) 

__Meta Class:__ ResourceLinkMeta<Resource>

<table><tr><td>
 Allows the mapping to specify a hard-coded URL or template based URL.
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
                    meta.Href("property", HttpMethod.Get, (r) => $"http://realitor.com/listing/{r.ListingId}");
                });
        }
    }
}
```
---

__Method:__ ApplyLinkMetaFromApplyLinkMetaFrom<Resource>()

__Meta Class:__ HalResourceMeta<Resource>

<table><tr><td>
  Allows the mapping to specify that the meta-data from one resource should be applied to another.  This can be used when there is a base resource defintion and several related view-model resource definitions.  Often, the view-model will be a different representation of the base-resource and will contain the same link-relations.  Links are only applied if the resource state they are dependent on is exactly the same between the different resources.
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
        <li>The controller must have an action method returning the resource type or a task of that type.</li>
        <li>The controller's action must be a HTTP GET assocated method.</li>
        <li>The controller's action method must take an identity argument of the same type as the property on the resource determined to store the resource's identity.  The resource and action method argument need not be named the same.  See below for how a resource or action argument, representing an identity value, is determined.</li>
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
        <li>The controller's action method must take an identity argument of the same type as the property on the resource determined to store the resource's identity.  The resource and action method argument need not be named the same.  See below for how a resource or action argument, representing an identity value, is determined.</li>
      </ul>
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
        <li>The controller's action method must take an identity argument of the same type as the property on the resource determined to store the resource's identity.  The resource and action method argument need not be named the same.  See below for how a resource or action argument, representing an identity value, is determined.</li>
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

The same conventions are used when determining the resource property and controller action method argument representing the identity value.  The following are valid property and action argument identity names:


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











## Client Side Usage