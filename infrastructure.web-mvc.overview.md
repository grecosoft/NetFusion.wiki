# NetFusion.Web.Mvc Overview

The **NetFusion.Web.Mvc** plug-in provides additional features that can be configured when a ASP.NET Core application is bootstrapped.

The one main feature implemented by this plug-in allows querying of the defined route API information.  This feature is used by the **NetFusion.Rest.Server** plugin when a template based route is configured for a resource.  The following will show the configuration required to allow querying of this information.  Also, an optional configuration allowing this information to be queried via HTTP requests will be shown.  This can be useful for tools or other scenarios.

## Configuration

To allow the querying of the route metadata, add the following to the application's NetFusion **AppContainer** bootstrap code:
```C#
    ...
    .WithConfig((WebMvcConfig config) => {
        config.EnableRouteMetadata = true;
        config.UseServices(services);
    })
    ...
```

By default, non of the controller's action methods can be queried unless they are decorated with the following attributes:

* GroupMetaAttribute - This attribute must be specified on the controller for it to be queried.  This associates a named grouped to which the controller and its routes that can be queried.  The same group name can be used for multiple controllers.
* ActionMetaAttribute - This attribute must be specified on controller action methods to be included in queries.

The following shows a controller decorated with the above attributes:

```C#
[Route("api/[controller]"), GroupMeta("Listing")]
public class ListingController : Controller
{
    [HttpGet("{id}"), ActionMeta("GetListing")]
    public Task<ListingResource> GetListing(int id)
    {
        ...
    }

    [HttpGet("summary/{id}"), ActionMeta("GetListingSummary")]
    public Task<ListingSummaryResource> GetListingSummary(int id)
    {
        ...
    }
}
```

**Note that when the *NetFusion.Rest.Server* plugin is used, only those controller action methods configured as template based URLs need to be decorated with the above attributes.**  

## HTTP Querying
The following configuration will show exposing the route metadata accessible via HTTP requests.  This configuration is optional and should only be configured if needed or limited to development and staging environments.  The feature is enabled within the ASP.NET **Startup** class as follows: 

```C#
...

// This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
public void Configure(
    IApplicationBuilder app, 
    IHostingEnvironment env, 
    IApplicationLifetime applicationLifetime, 
    ILoggerFactory loggerFactory)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseRouteMetadata();
    }

    applicationLifetime.ApplicationStopping.Register(OnShutdown);
    app.UseMvc();
}

...

```
The *UseRouteMetadata* **IApplicationBuilder** extension will expose the metadata at the following default URLs:

* api/netfusion/route/metadata/groups: Returns all groups.
* api/netfusion/route/metadata/groups/{groupName}:  Returns a specific group.

If desired, the default base address can be specified as a parameter to the *UseRouteMetadata* method.

The following shows the above two exposed Web API methods being invoked from Postman:

![IMAGE](./img/infrastructure/mvc/AllRouteGroupMetadata.png)
![IMAGE](./img/infrastructure/mvc/SpecificRouteGroupMetadata.png)

