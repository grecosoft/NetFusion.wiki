# Domain - Behaviors

## Overview
Domain entity behaviors provide a method for associating a class with a domain entity used to encapsulate a set of related behaviors.  Behaviors help prevent domain entities from becoming bloated overtime as business requirements change.  

Behaviors can be used when modeling domain entities to group a set of related behaviors.  This keeps the domain entity small and focused on core behaviors and validation.  

Often applications will place all their business logic with in services and model domain entities as classes with numerous public getter and setters.  Having to hunt down the correct service containing the needed behavior can become an issue.  Also, this can lead to dependency-injection hell where a given component needs to inject many interfaces just to implement a simple task.  There are cases where the anemic domain model can be useful but having it as the only approach can cause issues.  Below are some references:

* [AnemicDomainModel - Martin Fowler](https://martinfowler.com/bliki/AnemicDomainModel.html)
* [Wikipedia](https://en.wikipedia.org/wiki/Anemic_domain_model)
* [Code Rant](http://mikehadlow.blogspot.com/2010/12/second-commandment-thy-entity-shalt-not.html)
* [Dan Eidmark](https://www.citerus.se/the-rise-of-the-anemic-domain-model/)
* [Notes about Domain-Driven Design](https://eugenebichel.wordpress.com/2016/10/13/notes-about-domain-driven-design/)

Unlike domain-services, that are stateless and provide functionality related to one or more domain entities, a behavior can contain state and provide additional functionality to its associated domain entity.

### Creation
Domain entities having related behaviors are created using a factory.  An entity's associated behaviors are only instantiated on their first uses.  Once created, the same behavior instance is returned on subsequent calls. 

### Runtime Behavior Checking
At runtime, a consumer can check if a domain entity supports a given behavior and vary its logic.  Some plugins such as:

* NetFusion.Utilities.Validation
* NetFusion.Utilities.Mapping

Provided extension methods that check if the domain entity supports a given behavior and if so, delegates to a corresponding method on the behavior.  This allows common behaviors to be easily accessed.

# Usage 
This section will discuss how to configure and use behaviors at runtime.  The folowing NuGet package should be installed to the project containing the behavior contacts and implementations.  Since behaviors are close related to domain entities, it suggested they be placed within the project containing domain entities.  The below code assumes the solution for the tutorial examples is being used.  Otherwise, adjust the instructions based on your projects structure.

* Navigate to the StartApp directory and add the following NuGet package to the demo.domain project.
* $ dotnet ./src/Demo.Domain/Demo.Domain.csproj add package NetFusion.Domain

Within the project containing the domain entities (in this case Demo.Domain) create the following three domain entities:

```C#
```

```C#
```

```C#
```


### Behavior Declaration

### Behavior Configuration

### Entity Creation

### Runtime Behavior Access 

### Behavior Extensions