# WebApi - REST/HAL Plug-in

The WebApi REST/HAL implementation is built on top of ASP.NET Core and allows a service to easily define resources and their associated relations.  This allows an API to be easily discovered by clients since it is standards based.

### Advantages
* Provides a simple and non-intrusive implementation of the HAL specification.
* Type-safe way of specifying resource relations URIs without having hard-coded URL strings.
* Resource links are specified external to the resources and API controllers.
* Provides a fluent api based on controller and resource types for URL specification.
* Delegates all URL generation to ASP.NET Core infrastructure.
* Opened ended and easy way of specifying embedded resources.
* Provides optional support for storing documention external to the code.
* Provides client wrapping Microsoft's HttpClient class for requesting REST based APIs.
* Contains optional configuration plug-in used by .net clients to manage API endpoints.

### Nuget Packages
The implementaion is contained within the following Nuget packages:
* __NetFusion.Rest.Server__ - provides the code used by ASP.NET WebApi services for specifying and generation of resource URLs.
* __NetFusion.Rest.Client__ - Standalone package containing HTTP client for invoking REST based services.
* __NetFusion.Rest.Config__ - Optional package used by .net clients to bootstrap http-client instances from API endpoints stored within e application's settings.
* __NetFusion.Rest.Common__ - Contains common types shared accross all other assemblies.
* __NetFusion.Rest.Resources__ - Contains base classes from which service API resources are derived.  This is referenced by projects containing the public API exposed by a service.

## Server Side Usage
The following section is specific to server-side code used to configure and return resource relation URIs.  Reference the following Nuget pacakges from a ASP.NET Core Web API application:
* NetFusion.Rest.Server
* NetFusion.Rest.Resources
* NetFusion.Rest.Common 

### Plug-in Bootstrap Configuration
The bootstrapping of the NetFusion.Rest.Server plug-in is minimal and provides the RestApiConfig container plug-in container configuration used to specify the following:

* __ControllerSuffix__ - Defaults to "Controller" and used to specify controller naming convention.
* __ControllerDocDirectoryName__ - Optional setting used to specify the directory in which controller XML documents are stored.  Defaults to ClientDocs.
* __TypeScriptDirectoryName__ - Optional setting used to specify the directory in which TypeScript defintitions are stored.  Default to ClientResources.

Like all other plug-in configurations these default values can be overridden during the bootstrap process as follows:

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
      .Build()
      .Start();
    }
  }
}
```

### Resource Definitions
Resources are POCOs used to model the external models returned by the API.  These types are usually placed within an assembly named:  BoundContext.Api where BoundContext is a cohesive named part of an overall application (for example:  Invoicing.Api).  HAL based resources derive from the base __HalResource__ class  The following is an example:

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
The URIs to be associated with a resource are specified external the resource and controller's.  During the bootstrap process, a NetFusion.Rest.Server plug-in module finds all mapping files and caches the information to be used at runtime to generate resource HAL link-relations.  The following is an example class consisting of mappings for the above listing and associated resources:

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

All HAL resource mappings derive from the __HalResourceMap__ class and can be located anywhere within an application centric plug-in.  The following will provide details and examples for each of the provided base mapping methods.  All link meta-data mapping methods are specified using a fluent-api based on the controller and resource types.  The following is an example:

```C#
Map<ListingResource>()
  .LinkMeta<ListingController>(meta =>
  {
    // call mapping methods here
  });
```

Instead of specifying URL strings within code for a resource's associated links, the mapping expresses the controller methods that should be invoked using a fluent API.  This information is cached and used at runtime to delegate to the ASP.NET Core runtime to have the links generated using the current configuration.  This provides compile-time checking if a controller's method signature changes and also eliminates the need to update URL strings in the code if a given controller's action method URL changes.

The following are the methods that can be used for specifying the link relations associated with a resource.

---

__Method:__ AutoMapSelfRelation 

__Meta Class:__ ResourceLinkMeta<Controller, Resource>

<table><tr><td>
  This method will automatically determine the HAL self link based on conventions and define it for the resource.  See the table below for the convention details.
</td></tr></table>

---

__Method:__ AutoMapUpdateRelations 

__Meta Class:__ ResourceLinkMeta<Controller, Resource>

<table><tr><td>
  This method will automatically determine the HAL create, update and delete relation links based on conventions and define them for the resource.  See the table below for a list of the conventions.
</td></tr></table>

---

__Method:__ Href(relName: string, method: HttpMethod, href: string) 

__Meta Class:__ ResourceLinkMeta<Resource>

<table><tr><td>
 Allows the mapping to specify a hard-coded URL.  This method is only used when there are no URL state based parameters and thus is not often used.
</td></tr></table>

---

__Method:__ Href(relName: string, method: HttpMethod, resourceUrl: Expression<Resource, string>

__Meta Class:__ ResourceLinkMeta<Resource>

<table><tr><td>
  Allows the mapping to specify an URL based on the state of the returned resource using C# string interpolation.
</td></tr></table>

---

__Method:__ ApplyLinkMetaFromApplyLinkMetaFrom<Resource>()

__Meta Class:__ HalResourceMeta<Resource>

<table><tr><td>
  Allows the mapping to specify that the meta-data from one resource should be applied to another.  This can be used when there is a base resource defintion and related view-model resource definitions.  Often, the view-model will be a different representation of the base-resource but will contain the same link-relations.  Links are only applied if the state they are dependent on are exactly the same between the source and from resources.
</td></tr></table>





## Client Side Usage