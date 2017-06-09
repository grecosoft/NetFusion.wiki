# Mapping - Summary

## Overview

The NetFusion.Utilities.Mapping project and its associated NuGet package contain an implementation to help structure code responsible for mappings objects.  This is a common occurrence at the public API and service boundaries where a publicly exposed model is mapped to internal aggregates and domain entities.  Instead of having this mapping code contained within services or helper classes, the goal is to make the mapping code easy to access without having to add additional name spaces and code distracting from the core business logic.

The implementation does not depend on any open-source mapping libraries and allows the calling code to specify their mapping library of choice.  The following will show an example of mapping a model to a corresponding domain entity.

## Setup

Assuming that the tutorial solution is being used, add the following NuGet package to the Domain.Infrastructure project:
* Change to the StarterApp directory.
* $ dotnet add ./src/Demo.Infrastructure/Domain.Infrastructure.csproj project NetFusion.Utilities.Mapping

This example code will use the PowerMapper open-source mapping library.  Also the following NuGet package to the Demo.Infrastructure project:

* $ dotnet add ./src/Demo.Infrastructure/Domain.Infrastructure.csproj package PowerMapper

## Example Code

Within the Demo.Proxy project, add the following class definitions to the Commands and Models directories:

``` C#
```

This will be the model populated from a Web API controller method and published using a command where the message handler will map the populated model to it corresponding domain entity.  Add the following class definition to the Entities directory of the Demo.Domain project:

``` C#
```

Next, add the following class definition to the Proxies directory of the Demo.Infrastructure project.  This proxy message handler will map the received model to it corresponding domain entity.

```C#
```

Add the following Web API controller that will publish a command to be handled by the above message handler.

```C#
```

## Usage

With the example code out of the way, the next step to do declare a mapping class specifying how one type is mapped to another.  Within the Demo.Infrastructure project, create a Mapping directory and add the following mapping class definition:

```C#
```

There are two ways of applying a mapping to a source object to yield a corresponding destination instance.

1.  The NetFusion.Utilities.Mapping plug-in defines the IObjectMapper service that can be injected into any component needed to map one object to another.
2.  The mapping plug-in also defines a general domain behavior that can be configured for all domain entities.  When the behavior is registered for a given domain entity or globally for all domain entities, the source domain entity can be mapped by directly calling the behaviors associated extension method.

Both of these approaches will be illustrated.


