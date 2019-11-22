# REST/HAL Plugin Component Design

The following describes the main classes from which the NetFusion REST/HAL plugin and related assemblies are comprised.  This plugin provides an easy way to describe resource related links that can be easily discovered by the API consumer.  These links, based on the simple HAL protocol, allow the consumer to take actions on the resource and navigate to other related resources.  This plugin defines classes allowing resource URLs to be specified with expressions and not hardcoded strings.

---

![IMAGE](./img/lightbulb-icon.png) Resource based links allow for a REST Api to be easily discovered.  This allows developers programming against the Api, such as for a Web client, to easily know the URLs to be invoked without having to study the server-side code.

---

The HAL protocol also allows for embedded resources.  Instead of returning an object model with static properties referencing associated data, additional related resource data is embedded into the returned resource.  This allows for the resource structure to easily adapt to change.  This also allows the consumer to specify which related resources to load allowing the amount of data transferred based on the client.  For example, a mobile application my want to only load a sub set of the initial available resource data and navigate to related data when needed.

---

![IMAGE](./img/lightbulb-icon.png) An embedded resource is like any other resource (a JSON object with properties and a set of related links) but is embedded into another related resource.  Also, an embedded resource can be a collection of resources.

---

![IMAGE](./img/web/hal.png)

The following like provides more details about the [HAL]( http://stateless.co/hal_specification.html ) specification.

## ResourceMediaModule

Responsible for discovering the *IResourceMap* instances declared by other plugins (most often by the Host plugin).  Also responsible for returning the *IResourceMap* instance associated with a specific resource type.

## IResourceMap

Used to define the REST/HAL links associated with a set of resources.  These mappings are most often defined within an ASP.NET Core WebApi assembly.  A mapping contains a set of *IResourceMeta* references each describing a resource type's associated links.

## ResourceMap

Abstract base class implementing the *IResourceMap* interface and maintains a set of related *IResourceMeta* derived class instances.

## HalResourceMap

Derives from *ResourceMap* and provides a factory method used to create an instance of the *HalResourceMeta* class for a specified resource type.  The created instances are added to the collection of *IResourceMeta* objects managed by the base *ResourceMap* class.  The returned *HalResourceMeta* provides a fluent, type-save, API for defining a resource's associated links.

## IResourceMeta

Represents metadata for a set of links associated with a specific *IResource* type.  Contains a collection of *ResourceLink* instances.  Each item in the collection contains the metadata needed to generate the link at runtime. 

## ResourceMeta

An implementation of *IResourceMeta* providing expression based method used to specify metadata for different styles of links.  Based on the type of link created, an instance the the *Resource*Link, or one of its derived classes, is added to the collection of links.  The following link styles are supported:

* ***Controller/Resource:*** This type of link is based on the selection of a controller's method.  An expression is used to select the controller's route.  At runtime, the corresponding URL is generated using ASP.NET Core's *UrlBuild* class.  The resource properties, specified for each route method parameter, are used to determine the route parameter URL  values at runtime based on the returned resource instance.  The following is an example:

  ```C#
  .LinkMeta<LinkedResourceController>(
  	meta => meta.Url("car-details", (c, r) => c.GetByIdAndRequiredParam(r.Make, r.Model)));
  ```

* ***Templated Based:*** Where the prior type of URL is a complete URL without and token placeholders, a template based URL contains placeholders to be specified by the calling client. 

* ***Resource Interpolated URL:*** This type of URL can be used to specify an external URL since the corresponding controller would be in another WebApi project.  The following is such an example:  

  ```C#
  resource => $"http://services.customer/{resource.CustomerId}"
  ```

* ***Hard-Coded URL:*** This is the most simple but the hardest to maintain.  This is typical fully specified URL to an external resource.

## HALResourceMeta

Derives form *ResourceMeta* and allows for the definition of HAL specific metadata methods.  Currently this class is empty but provides for a well balanced design.

## MediaTypeEntry

## IResourceProvider

## ResourceProvider

## HalResourceProvider

