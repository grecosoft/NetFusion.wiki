# WebApi - REST/HAL Plug-in

The WebApi REST/HAL implementation is built on top of ASP.NET Core and allows easily allows defining resources and their associated relations.  This allows an API to be easily discovered by clients since it is standards based.

### Advantages
* Provides a simple and non-intrusive implementation of the HAL specification.
* Type-safe way of specifying resource relations URIs without having hard-coded URL strings.
* Resource links are specified external to the resources and API controllers.
* Provides a fluent api based on controller and resource types for URL specification.
* Delegates all URL generation to ASP.NET Core infrastructure.
* Easy way of specifying embedded resources.
* Provides optional support for storing documentation external to the code.
* Provides client wrapping Microsoft's HttpClient class for requesting REST based APIs.
* Contains optional configuration plug-in used by .NET clients to manage API endpoints.

### Nuget Packages
The implementation is contained within the following Nuget packages:
* __NetFusion.Rest.Server__ - provides the code used by ASP.NET WebApi services for specifying the generation of resource URLs.
* __NetFusion.Rest.Client__ - Standalone package containing HTTP client for invoking REST based services.
* __NetFusion.Rest.Config__ - Optional package used by .net clients to bootstrap http-client instances from API endpoints stored within application's settings.
* __NetFusion.Rest.Common__ - Contains common types shared across all other assemblies.
* __NetFusion.Rest.Resources__ - Contains base classes from which service API resources are derived.  This is referenced by projects containing the public API exposed by a service.

---
* [Server Side Usage](./integration.web.rest.reference-server) (Exposing REST/HAL based Resources)
* [Client Side Usage](./integration.web.rest.reference-client) (Consuming REST/HAL based Resources)