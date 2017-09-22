# Client Side Usage
This document describes how .NET clients can invoke REST/HAL based API services.  A .NET client will most often be one of the following:

* ASP.NET Core WebApi host needing to call services exposed by another WebApi host.
* Console application needing to call services exposed by a WebApi host.

The client assumes that the API host providing the services is based on the __NetFusion.Rest.Server__ plug-in.  The following Nuget packages are used by a .NET client:

* NetFusion.Rest.Common
* NetFusion.Rest.Client
* NetFusion.Rest.Config (optional)

The __NetFusion.Rest.Config__ plug-in assembly is optional and is used to create HTTP Request-Clients based on settings stored within the application's settings file.  If not used, the client application must manually define the needed HTTP Rest-Clients.

## Configuration
There are no bootstrap required configurations when defining the NetFusion application container.  If the __NetFusion.Rest.Config__ plug-in is being used, all configurations are specified within the application's settings file. This document is based on a .NET Core console application and assumes a container initialized as follows:

```C#
using Microsoft.Extensions.Configuration;
using NetFusion.Bootstrap.Configuration;
using NetFusion.Bootstrap.Container;

namespace PriceWatcher.Bootstrap
{
    public class AppContainerSetup
    {
        public static void Bootstrap()
        {
            // The type resolver is responsible for providing plug-ins to the AppContainer.
            var typeResolver = new TypeResolver("PriceWatcher", "Agent.*");

            var configuration = CreateConfiguration();

            AppContainer.Create(typeResolver)

                .WithConfig((EnvironmentConfig envConfig) => {

                    envConfig.UseConfiguration(configuration);
                })

                .Build()
                .Start();
        }

        private static IConfiguration CreateConfiguration()
        {
            var configBuilder = new ConfigurationBuilder();
            configBuilder.AddDefaultAppSettings();
            configBuilder.AddEnvironmentVariables();
            return configBuilder.Build();

        }
    }
}
```

The external REST/HAL services to which the client can connect can be configured within the application's settings based on the structure of the following setting classes:

* ClientFactorySettings
* ClientSettings

The settions should be specified within the following application settings section:

netfusion:plugins:client-factory

An example setting configuration is a follows:

```JSON
{
  "netfusion": {

    "plugins": {

      "client-factory": {

        "clients": [
          {
            "clientName": "ListingApi",
            "baseAddress": "http://localhost:56864",
            "useHalDefaults": true
          }
        ]
      } 
    }
  }
}
```

One or more base API REST bases services can be configured.  The client name property specifies a short-name that can be referenced within the code to obtain a reference to the HTTP Client used to invoke an API service.  Also, the base address of the service is specified.  When code issues an API call using this client, this is address will be appended to the URL specified within code.

## Invoking API Services
The following discusses how a REST/HAL based service is invoked in a .NET client using the dependency injected IRequestClient and IRequestClientFactory services.

If following DDD based practices, it is common to place calls to external services within an Adapter as specified in the Ports & Adapters architecture style.

Define and register an adapter class and interface as follows:

```C#
namespace Agent.Infrastructure.Adapters
{
    public interface IListingAdapter
    {
    }
}

using NetFusion.Rest.Client;
using NetFusion.Rest.Config;

namespace Agent.Infrastructure.Adapters
{
    public class ListingAdapter : IListingAdapter
    {
        private readonly IRequestClient _requestClient;

        public ListingAdapter(IRequestClientFactory requestClientFactory)
        {
            _requestClient = requestClientFactory.GetClient("ListingApi");
        }
    }
}
```

If not already configured, register the above interface and implementation within the dependency-injection container as follows:

```C#
using Autofac;
using NetFusion.Bootstrap.Plugins;

namespace Agent.Infrastructure.Adapters
{
    public class AdapterModule : PluginModule
    {
        public override void ScanPlugin(TypeRegistration registration)
        {
            registration.PluginTypes.Where(t => t.Name.EndsWith("Adapter"))
               .AsImplementedInterfaces()
               .InstancePerLifetimeScope();
        }
    }
}
```

The above adapter class injected the __IRequestClientFactory__ service and obtains a reference to the needed service API by invoking the ___GetClient___ method passing the name specified within the application settings.

A resource needs to be defined by the client to be populated with the results of executing the API service.  This resource class should derive from the __HalResource__ base class defined within the following namespace:  NetFusion.Rest.Client.Resources.  Note this base ___HalResource___ class is different from the one defined within the server assembly used by server-side services.  While the structure is similar, each class provides methods specific to context in which they are used.

The following is an example of the client-side resource that will be populated from the results of the service call:

```C#
using NetFusion.Rest.Client.Resources;
using System;

namespace Agent.Infrastructure.Adapters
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

Next, implement a method within the adapter as follows:

```C#
using System.Threading.Tasks;

namespace Agent.Infrastructure.Adapters
{
    public interface IListingAdapter
    {
        Task<ListingResource> GetListing(int listingId);
    }
}

using NetFusion.Rest.Client;
using NetFusion.Rest.Config;
using System.Threading.Tasks;

namespace Agent.Infrastructure.Adapters
{
    public class ListingAdapter : IListingAdapter
    {
        private readonly IRequestClient _requestClient;

        public ListingAdapter(IRequestClientFactory requestClientFactory)
        {
            _requestClient = requestClientFactory.GetClient("ListingApi");
        }

        public async Task<ListingResource> GetListing(int listingId)
        {
            var request = ApiRequest.Get("api/listing/{id}").WithRouteValues(t => t.id = listingId);
            var response = await _requestClient.Send<ListingResource>(request);

            return response.Content;
        }
    }
}
```

Lastly the ___IListingAdapter___ can be injected in an application component such as a service and execute the call to retrieve the resource from the server.

## ApiRequest
All server API calls are executed by passing an instance of the ___APIRequest___ class to the IRequestClient send method.

Some of the more common properties and methods used to create an APIRequest instance will be described.  

* __ApiRequest__: Contains information about the request to be sent to the server.  This class contains several factory methods used to create instances of this class.  There are factory methods defined for the common HTTP methods: Get, Post, Put, and Delete.  Also, instances can be created from __Link__ objects associated with server-side returned resources.  An example of creating an __ApiRequest__ from a resource __Link__ instance will be shown below.

*  __RequestSettings__: When calling a server API, request-settings specific to that request, can be specified.  Default settings such as headers, accept types, and content type can be specified within the application's configuration file.  When settings are specified within the application's configuration file, any request specific settings are merged into the default settings.  If the same setting is declared at the default and request levels, the request specific value is used.  The __RequestSettings__ class contains two child object used for declaring headers and query parameters.

A __RequestSettings__ instance is created as using a factory method as follows:

```C#
using NetFusion.Rest.Client;
using NetFusion.Rest.Client.Settings;
using NetFusion.Rest.Config;
using System.Threading.Tasks;

namespace Agent.Infrastructure.Adapters
{
    public class ListingAdapter : IListingAdapter
    {
        private readonly IRequestClient _requestClient;

        public ListingAdapter(IRequestClientFactory requestClientFactory)
        {
            _requestClient = requestClientFactory.GetClient("ListingApi");
        }

        public async Task<ListingResource> GetListing(int listingId)
        {
            var settings = RequestSettings.Create(config => {
                config.Headers.Add("max-count", "1000");
                config.QueryString.AddParam("profile-name", "default");
            });

            var request = ApiRequest.Get("api/listing/{id}")
                .WithRouteValues(t => t.id = listingId)
                .UsingSettings(settings);

            var response = await _requestClient.Send<ListingResource>(request);

            return response.Content;
        }
    }
}
```

## Resource Navigation
Once a resource is loaded, the associated link relations can be used to navigate to associated resources.  This is accomplished by referencing the link to be navigated and creating an __ApiRequest__ to be submitted to the service.  A __ApiRequest__ can be created from a __Link__ by invoking the ___ToRequest()___ extension method.  The following shows an example of a resource's link being navigated:

```C#
 public async Task<PriceHistoryResource[]> GetPriceHistory(ListingResource listing)
{
    var priceLink = listing.Links["listing:price-history"].ToRequest();
    var response = await _requestClient.Send<PricingEventsResource>(priceLink);

    var pricingEvents = response.Content;
    return pricingEvents.GetEmbeddedCollection<PriceHistoryResource>("events").ToArray();
}
```


## Embedded Resources
The server API can return embedded resources as defined by the HAL specification.  The following is an example of server side code returning an embedded resource:

```C#
[NamedResource("user-comment")]
public class CommentResource : HalResource
{
    public string Message { get; set; }
    public string UserName { get; set; }
}

[HttpGet("{id}")]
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

See the server REST/HAL documentation for more information about server-side embedded resources.

The following is the client-side code used to obtain the embedded resource.  A client-side resource is created to model the embedded resource:

```C#
using NetFusion.Rest.Client.Resources;

namespace Agent.Infrastructure.Adapters
{
    public class CommentResource : HalResource
    {
        public string Message { get; set; }
        public string UserName { get; set; }
    }
}
```

Next, the ___GetEmbedded___ method on the parent resource, returned from the server, is called passing the key identifying the name of the embedded resource assigned by the server:

```C#
var listing = await listingAdapter.GetListing(1);
var comment = listing.GetEmbedded<CommentResource>("user-comment");
```

When executing an API server call, the client can specify the embedded resources to be returned as follows:

```C#
using NetFusion.Rest.Client;
using NetFusion.Rest.Config;
using System.Threading.Tasks;

namespace Agent.Infrastructure.Adapters
{
    public class ListingAdapter : IListingAdapter
    {
        private readonly IRequestClient _requestClient;

        public ListingAdapter(IRequestClientFactory requestClientFactory)
        {
            _requestClient = requestClientFactory.GetClient("ListingApi");
        }

        public async Task<ListingResource> GetListing(int listingId)
        {
            var request = ApiRequest.Get("api/listing/{id}")
                .WithRouteValues(t => t.id = listingId)
                .Embed("user-comment");

            var response = await _requestClient.Send<ListingResource>(request);

            return response.Content;
        }
    }
}
```

## Entry-Point Resource
A REST/HAL based service can define a URL returning the entry-point resource of the service.  The entry-resource allows a client to discover the resources managed by the service API.  The entry point resource will contain link objects that are usually template based URLs.  These links allow the client to navigate to a specific resource.  After the resource is returned, the client then can navigate the links associated with that specific resource.

The optional entry-point URL can be specified within the client application settings.  When the __NetFusion.Rest.Config__ plug-in bootstraps and is started, it will load the entry point resources.  


The following shows example server-side code for declared and returned an entry-point resource from a service API.  

```C#
[HttpGet("entry/point")]
public ListingEntryPointResource GetEntryPoint()
{
    string apiVersion = GetType().GetTypeInfo()
        .Assembly.GetName()
        .Version.ToString();

    return new ListingEntryPointResource {
        Version = apiVersion
    };
}
```

The service specifies entry-point links the same as other resources:

```C#
using ApiHost.Controllers;
using Listing.Api.Resources;
using NetFusion.Rest.Server.Hal;
using System.Threading.Tasks;

#pragma warning disable CS4014
namespace ApiHost.Relations
{
    public class ContactRelations : HalResourceMap
    {
        ...
        
        public override void OnBuildResourceMap()
        {
            Map<ListingEntryPointResource>()
                .LinkMeta<ListingController>(meta => {
                    meta.UrlTemplate<int, Task<ListingResource>>("property-listing", c => c.GetListing);
                });

        }
        
        ...
    }
}
```

To utilize the entry-point resource on the client, the URL is specified within the application's settings as follows:

```JSON
{
  "netfusion": {

    "plugins": {

      "client-factory": {

        "clients": [
          {
            "clientName": "ListingApi",
            "baseAddress": "http://localhost:56864",
            "entryPointUrl": "api/listing/entry/point",
            "useHalDefaults": true
          }
        ]
      } 
    }
  }
}
```

The following shows the updated adapter class invoking the server API by using the entry-point resource to determine the URL for loading the listing resource:

```C#
using NetFusion.Rest.Client;
using NetFusion.Rest.Client.Resources;
using NetFusion.Rest.Config;
using System.Threading.Tasks;

namespace Agent.Infrastructure.Adapters
{
    public class ListingAdapter : IListingAdapter
    {
        private readonly IRequestClient _requestClient;
        private readonly HalEntryPointResource _listingEntryPoint;

        public ListingAdapter(IRequestClientFactory requestClientFactory)
        {
            _requestClient = requestClientFactory.GetClient("ListingApi");
            _listingEntryPoint = requestClientFactory.GetEntryPoint("ListingApi");
        }

        public async Task<ListingResource> GetListing(int listingId)
        {

            var listingLink = _listingEntryPoint.Links["property-listing"];
            var request = ApiRequest.Create(listingLink, t => t.id = listingId);

            var response = await _requestClient.Send<ListingResource>(request);
            return response.Content;
        }
    }
}
```






