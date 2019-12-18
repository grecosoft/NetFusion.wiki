# REST/HAL Server - Overview

The following section is specific to server-side code used to configure and return resources with links.  Reference the following *NuGet* packages from a *ASP.NET Core Web API* application:

* NetFusion.Web.Mvc
* NetFusion.Rest.Server

```bash
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Web.Mvc
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Rest.Server
```
---

![IMAGE](./img/lightbulb-icon.png)By associating links with a resource, the code accessing the REST API becomes much easier to maintain.  Also, this avoids having to hard-code the service's API URLs on client and having them become incorrect if the server changes the URL.  

---

## Plug-in Bootstrap Configuration

The *NetFusion.Rest.Server* plugin is added to the composite-container by invoking the *AddRest()* method on the *ICompositeContainerBuilder* interface.   In addition, when returning *template* based resource URLs, the routing meta-data for all controllers need to be available for querying (on the server).  To enable the reading of controller route meta-data, specify set *enableRouteMetadata* property to *True* when adding the *NetFusion.Web.Mvc plugin* to the composite-container.

Below shows the above to configurations:

```C#
 public void ConfigureServices(IServiceCollection services)
 {
     services.CompositeContainer(_configuration)
         .AddRest()
         .AddWebMvc(config =>
         	{
            	config.EnableRouteMetadata = true;
            })
         .Compose();

     services.AddControllers(); 
 }
```

## ASP.NET Core Pipeline Configuration

All resource REST/HAL link-relations settings are stored external to the MVC controller within mappings classes.  A controller action method simply returns a resource and a filter applies any HAL information configured by mapping classes.  

## Resource Definitions

Resources *POCO* classes are used to model the external models returned by an API.  These types are usually placed within an assembly containing the public API for a service.  HAL based resources derive from the base *HalResource* class.  The following is an example:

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

## Resource HAL Link Meta-data

The URIs to be associated with a resource are specified external from resources and controllers.  During the bootstrap process, the *NetFusion.Rest.Server* plugin module finds all mapping classes and caches the information to be used at runtime to generate resource HAL links.  The following is an example class consisting of mappings for the above resource and associated resources.  The following sections will describe the different type of links that can be defined.

```C#
using Demo.Api.Resources;
using NetFusion.Rest.Common;
using NetFusion.Rest.Server.Hal;
using Demo.WebApi.Controllers;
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
                    .LinkMeta<ListingController>(meta =>
                    {
                      // Define Mappings here...
                    })
            }
        }
    }
}

```

All HAL resource mappings derive from the *HalResourceMap* class and can be located anywhere within a plugin (usually the assembly containing the ASP.NET Web application).  The following will provide details for each of the link mapping methods.  For complete running examples, reference the [examples](./web.rest.server.examples) section.

### Expression Based Resource Link Mappings

Allows resource's URLs to be specified using a fluent syntax typed to a controller and resource.  When this mapping method is used, all URL generation is delegated to the ASP.NET Core infrastructure.  This method should be used when specifying URLs that are handled by controllers defined in the same application as the mapping.

---

![IMAGE](./img/lightbulb-icon.png)The advantage of defining resource links using an expression based on the controller and resource is  any change to the a controller's method signature will result in a compile error within the mapping.  If hard-coded ULRs were used, the change may go unnoticed and the string specified URL incorrect.

---

#### Method: Url(relName: string, action: Expression<Action<Controller, Resource>>

```C#
protected override void OnBuildResourceMap()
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
        	meta.Url(RelationTypes.History.Archives, (c, r) => 			
                     c.GetPriceHistoryEvents(r.ListingId));
        });
 }
```

The following is one of the controller actions referenced in the above mapping:

```C#
[HttpPut("{id}")]
public Task<ListingResource> UpdateListing(int id, ListingResource listing)
{
    listing.ListingId = id;
    return Task.FromResult(listing);
}
```

![IMAGE](./img/rest/expression-link-map.png)

### String Based Resource Link Mappings

The following shows examples of specifying resource links using string URLs.

#### Method: Href(relName: string, method: HttpMethod, href: string)

Allows the mapping of a hard-coded URLs or template based URLs to external service API.s

``` C#
protected override void OnBuildResourceMap()
{
     Map<ListingResource>()
        .LinkMeta(meta => meta.Href("conn", HttpMethod.Get, "https://www.realtor.com/propertyrecord-search/Connecticut"))
        .LinkMeta(meta => meta.Href("conn-cheshire", HttpMethod.Get, "https://www.realtor.com/realestateandhomes-search/Cheshire_CT"));
}
```

![IMAGE](./img/rest/string-link-map.png)

#### Method: Href(relName: string, method: HttpMethod, resourceUrl: Expression<Resource, string>

Allows the mapping to specify an URL based on the state of the returned resource using C# string interpolation.

```C#
protected override void OnBuildResourceMap()
{
    .LinkMeta<PriceHistoryController>(meta => 
    {
        meta.Url(RelationTypes.History.Archives, (c, r) => c.GetPriceHistoryEvents(r.ListingId));
    });
}
```

![IMAGE](./img/rest/interpolation-link-map.png)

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

The name used to identify the embedded resource can specified when calling the *Embed* method on the parent resource or by decorating the embedded resource with the *NamedResource* attribute as follows:

```C#
[NamedResource("user-comment")]
public class CommentResource : HalResource
{
    public string Message { get; set; }
    public string UserName { get; set; }
}
```

If the name is passed when calling the *Embed* method, it will override the value specified on the resource via the attribute.

When requesting a resource, the client can specify which embedded resources they require.  This is an optional feature that can be used to reduce the amount of data returned to the client without having several specific API methods.  

---

![IMAGE](./img/lightbulb-icon.png)This is important for clients running on mobile devices where the amount of data returned needs to be taken into consideration.

---

The client conveys this information in a query string parameter.  An application's service component or WebApi controller can inject the *IHalEmbeddedResourceContext* service to determine if an embedded resource has been requested.  The client specifies the embedded resources to be returned by adding the *embed* query string parameter.  If the client does not specify any embedded resources, it is assumed they want all resources.  The following is an example:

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

![IMAGE](./img/rest/no-embedded-resources.png)

If the 'embed' query string is not specified, then all embedded resources will be returned:
![IMAGE](./img/rest/all-embedded-resources.png)

Lastly, the client can specify a comma separated value indicating names of the embedded resourced to be returned:
![IMAGE](./img/rest/embedded-resource-specified.png)