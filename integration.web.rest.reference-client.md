# Client Side Usage
This document describes how .NET clients can invoke REST/HAL based API services.  A .NET client will most often be on of the following:

* ASP.NET Core WebApi host needing to call services exposed by another WebApi host.
* Console application needing to call services exposed by a WebApi host.

The client assumes that the API host providing the services is based on the NetFusion.Rest.Server plug-in.  The following Nuget packages are used by a .NET client:

* NetFusion.Rest.Common
* NetFusion.Rest.Client
* NetFusion.Rest.Config (optional)

The NetFusion.Rest.Config plug-in assembly is optional and can be used to create HTTP Request-Clients based on settings stored within the application's configuration file.  If not used, the client application must manually define the needed HTTP Rest-Clients.

## Configuration
There are no bootstrap required configurations when defining the NetFusion application container.  If the NetFusion.Rest.Config plug-in is bing used, all configurations are specified within the application's settings file.

