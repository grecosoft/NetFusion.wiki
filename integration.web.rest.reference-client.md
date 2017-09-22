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
There are no bootstrap required configurations when defining the NetFusion application container.  If the __NetFusion.Rest.Config__ plug-in is being used, all configurations are specified within the application's settings file.

