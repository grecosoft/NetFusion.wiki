## Overview
The bootstrap process builds an application container composed from plug-in components.  
A plug-is consists of classes based on a given set of conventions.  These convention based classes are instantiated during the bootstrap process and used to initialize the application container.


Plug-ins are .NET assemblies identified by containing a manifest definition.  Plug-in module implementations, invoked during the bootstrap process, are responsible for initializing a plug-in's functionality.

The end result of the bootstrap process is a constructed Autofac dependency-injection container that can be used by the host application.

## Setup
The minimal bootstrap configuration for an application hose follows:

* Add the following core Nuget packages to the host project:
  
  ![image](./img/bootstrap/Nuget-NetFusion.Bootstrap.png)
  ![image](./img/bootstrap/Nuget-NetFusion.Settings.png)

* Within the host application, add the following code to bootstrap the application (this example is for an ASP.NET WebApi application host):