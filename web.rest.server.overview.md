# REST/HAL Server - Overview

The following section is specific to server-side code used to configure and return resources with links.  Reference the following *NuGet* packages from a *ASP.NET Core Web API* application:

* NetFusion.Web.Mvc
* NetFusion.Rest.Server

```bash
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Web.Mvc
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Rest.Server
```
Service APIs are most often coded to return response models.  These models define the contract exposed by the API.  *NetFusion* provides a non intrusive method for converting simple POCO models into HAL resources.  This is accomplished by wrapping models within resource classes containing the additional HAL information.  The following discusses more about the [HAL](http://stateless.co/hal_specification.html) specification.

## Plug-in Bootstrap Configuration

The *NetFusion.Rest.Server* plugin is added to the composite-container by invoking the *AddRest()* method on the *ICompositeContainerBuilder* interface.   In addition, when returning *template* based resource URLs, the routing meta-data for all controllers need to be available for querying (on the server).  To enable the reading of controller route meta-data, set *enableRouteMetadata* property to *True* when adding the *NetFusion.Web.Mvc plugin* to the composite-container.

Below shows the above two configurations:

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

All resource REST/HAL link settings are stored external to the MVC controller within mappings classes.  A controller action method simply returns a resource and a filter applies any HAL information configured by mapping classes.  

## Resource Definitions

Resources extend normal API response POCO models with the following:

* Relations:  These are named links associated with the model.  Links are used to invoke actions on the model represented by the resource and used to load additional related resources.
* Embedded:  Parent resources can have embedded child resources.

---

![IMAGE](./img/lightbulb-icon.png) Embedded resources and models allow for related data to be easy returned without having to create large models containing typed properties and collections.  Also, based on the client making the call, the WebApi method can vary the size of the data returned based on the type of client.  For example, if a mobile application is making the request, returning less initial data and allowing the client to navigate to related resources can be adventurous. 

---

Resources *POCO* classes are used to model the external models returned by an API.  The *NetFusion* implementation of REST/HAL does not require modifying response models.  The HAL related information is simply added by wrapping normal models in resources.

Following is an example of a model and how it is wrapped by a resource.

```C#
var model = new ListingModel
{
    ListingId = 100,
    DateListed = DateTime.UtcNow,
    City = "Cheshire",
    State = "CT",
    ZipCode = "06410",
    ListPrice = 450000,
    YearBuild = 1996
};

var resource = model.AsResource();
```

## Resource HAL Link Meta-data

The URIs to be associated with a model are specified external from models and controllers.  During the bootstrap process, the *NetFusion.Rest.Server* plugin module finds all mapping classes and caches the information used at runtime to generate resource links.  The following is an example class consisting of mappings for the above resource and associated resources.  The [examples](./web.rest.server.examples) topic will describe the different types of links that can be defined.

---

![IMAGE](./img/lightbulb-icon.png)By associating links with a resource, the code accessing the REST API becomes much easier to maintain.  Also, this avoids having to hard-code the service's API URLs on client and having them become incorrect if the server changes the URL.  

---

```C#
public class ResourceMappings : HalResourceMap
{
    protected override void OnBuildResourceMap()
    {
        Map<ListingModel>()
            .LinkMeta<ListingController>(meta =>
            {
                meta.Url(RelationTypes.Self, (c, r) => c.GetListing(r.ListingId));
                meta.Url("listing:update", (c, r) => c.UpdateListing(r.ListingId, null));
                meta.Url("listing:delete", (c, r) => c.DeleteListing(r.ListingId));
            })

        	.LinkMeta<PriceHistoryController>(meta => 
        	{
        		meta.Url(RelationTypes.History.Archives, (c, r) => 	c.GetPriceHistoryEvents(r.ListingId));
        	});
}
```

All HAL resource mappings derive from the *HalResourceMap* class and can be located anywhere within a plugin (usually the assembly containing the ASP.NET Web application).  

---

![IMAGE](./img/lightbulb-icon.png)The specified links contained within derived *HalResourceMap* classes are read and cached when the *NetFusion.Rest.Server* plugin bootstraps.  When the client makes a request with an *Accept* header value of *application/json+hal*, the *HalJsonOutputFormatter* checks if any link meta-data exists for the model of the resource being returned.  If present, the link meta-data and the state of the model are used to generate the link URLs which are associated with the resource.

---

### Embedded Resources

When a model is wrapped within a resource, additional resources and/or models can be embedded and returned.  Embedded items can be either resources (model wrapped in resource) or just a model if there are no associated links or embedded items.  The embedded item can also be a collection of resources or models.

When a resource is returned, the *HalJsonOutputFormatter* recursively checks all embedded resources and applies and associated links.  The resource name is a string used to identify the resource to the client.  

#### Embedding Resource into Parent Resource

```C#
var studentRes = new Student
{
    FirstName = "John",
    LastName = "Smith"
}.AsResource();

var classRes = new Class
{
    Name = "Microservice Architecture",
    Instructor = "James Adams",
    NumberStudents = 22
}.AsResource();

studentRes.EmbedResource(classRes, "favorite-class");
```

#### Embedding Model into Parent Resource

```C#
var studentRes = new Student
{
    FirstName = "John",
    LastName = "Smith"
}.AsResource();

var classModel = new Class
{
    Name = "Fixing 15 Year Old Monolithic Applications",
    Instructor = "Mr. Hammer",
    NumberStudents = 1
};

studentRes.EmbedModel(classModel, "required-class");
```

Note that the embedded item is a model not wrapped within a resource.  Therefore, when the parent resource is returned, this embedded model (since it is not a resource) will not be processed by the *HalJsonOutputFormatter*.

#### Embedding Resource Collection into Parent Resource

```C#
var studentRes = new Student
{
    FirstName = "John",
    LastName = "Smith"
}.AsResource();

var classModels = new[]
{
    new Class
    {
        Name = "Fixing 15 Year Old Monolithic Applications",
        Instructor = "Mr. Hammer",
        NumberStudents = 1
    },
    new Class
    {
        Name = "Software Design and Architecture",
        Instructor = "Mr. Dry",
        NumberStudents = 10
    }
}.AsResources();

studentRes.EmbedResources(classModels, "required-classes");
```

The above example invokes the *AsResources* on the array of *Class* models.  Since the embedded item is a collection of resources, the *HalJsonOutputFormatter* will recursively process each resource in the collection and assign any defined links.

#### Embedding Model Collection into Parent Resource

This example is the same as the prior but a list of *Class* models, not wrapped in resources, is embedded into the parent resource.  Since these models are not wrapped in resources, they will not be processed by the  *HalJsonOutputFormatter*.

```C#
var studentRes = new Student
{
    FirstName = "John",
    LastName = "Smith"
}.AsResource();

var classModels = new[]
{
    new Class
    {
        Name = "Fixing 15 Year Old Monolithic Applications",
        Instructor = "Mr. Hammer",
        NumberStudents = 1
    },
    new Class
    {
        Name = "Software Design and Architecture",
        Instructor = "Mr. Dry",
        NumberStudents = 10
    }
};

studentRes.EmbedModels(classModels, "required-classes");
```

#### Embedded Item Name

To keep embedded names consistent, response models can be decorated with the *ExposedName* attribute.  The name used to identify the embedded resource can be specified when calling any of the Embed methods on the parent resource or by decorating the embedded resource with the *ExposedName* attribute as follows:

```C#
[ExposedName("user-comment")]
public class CommentResource
{
    public int Value { get; set; }
    public DateTime DateSubmitted { get; set; }
}
```

If the name is explicitly passed when calling any of the embed methods, it will override the value specified on the model via the attribute.

When requesting a resource, the client can specify which embedded resources they require.  This is an optional feature that can be used to reduce the amount of data returned to the client without having several specific API methods.  

---

![IMAGE](./img/lightbulb-icon.png)This is important for clients running on mobile devices where the amount of data returned needs to be taken into consideration.

---

The client conveys this information in a query string parameter.  An application's service component or WebApi controller can inject the *IHalEmbeddedResourceContext* service to determine if an embedded resource has been requested.  The client specifies the embedded resources to be returned by adding the *embed* query string parameter.  If the client does not specify any embedded resources, it is assumed they want all resources provided by the API call.  The following is an example controller checking if the client requested the *CommentModel* embedded type.

```C#
[HttpGet("{id}"), ActionMeta("property-listing")]
public async Task<ListingResource> GetListing(int id)
{
    var listingResource = new ListingModel
    {
         // ...
        
    }.AsResource();
   
    if (_resourceContext.IsResourceRequested<CommentModel>())
    {
        var comment = new CommentModel
        {
            Message = "Sample embedded resource.",
            UserName = "Sam Smith"
        };

        listingResource.EmbedResource(comment.AsResource());
    }
    
    return listingResource;
}
```

And the following shows an example query string requested by the client:

```bash
http://localhost:5000/api/listing/1000?embed=user-comment
```

Multiple embedded resources can be specified by providing additional values separated by a comma as follows:

```bash
http://localhost:5000/api/listing/1000?embed=user-comment,lowest-rating
```

### Additional Resource Methods

When returning collections of resources or models, it is best to always return them as embedded items into a parent resource.  This allows future changes to be easily made by embedding additional needed resources into the parent.  If there is no logical parent resource, the *HalResource.New* method can be used.  

The following returns an empty parent resource into which a collection of resources are embedded:

```C#
var ratings = new[]
{
    new Rating { Value = 90, DateSubmitted = DateTime.UtcNow },
    new Rating { Value = 78, DateSubmitted = DateTime.UtcNow }
}.AsResources();

var resource = HalResource.New(r => r.EmbedResources(ratings));

// ... return resource to client as normal...
```

There is also a version of the *HalResource.New* method accepting a model to be wrapped by the resource.  Below is an example:

```C#
var customerModel = new Customer
{
    FirstName = "Mark",
    LastName = "Twain"
};

var ratings = new[]
{
    new Rating { Value = 90, DateSubmitted = DateTime.UtcNow },
    new Rating { Value = 78, DateSubmitted = DateTime.UtcNow }
}.AsResources();

var resource = HalResource.New(customerModel,r => r.EmbedResources(ratings));
```

## Summary

This topic provided information on how to create resources from response models and how to return additional resources and models by embedding into a parent resource.  The only remaining topic is defining the links (Urls) that should be associated with returned resources.  Examples of the different types of links can be found [here](./web.rest.server.examples).