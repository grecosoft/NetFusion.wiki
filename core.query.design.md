# Query Component Design

As part of the CQRS pattern, queries are separated from commands.  This allows for efficient query execution that can be separate from the domain entity storage updated by commands.  Queries are best used when a request for data is filtered on a set of properties.  The query can represent the set of criteria.  Also, queries are beneficial for representing common query concepts such as paging and sorting.  

![IMAGE](./img/queries/component.design.png)

## IQuery

Interface representing a query request.  An instance of a query contains properties describing the criteria of the query and a reference to the result.

## IQueryConsumer

Marker interface identifying component that can handle a query request.  The consumer defines a method defining with a parameter of the query it handles.  Also, for the query handler method to be invoked, it must be marked with the InProcessHandler attribute.

## QueryDispatchModule

Plugin module responsible for scanning for all IQueryConsumer concrete class defining query handler methods.  The consumers are registered with with a scope lifetime. 

## IQueryFilter

Interface representing a class invoked when a query is dispatched that can change the query’s state.  A query filter can be executed before and/or after a query is  handled by the IQueryConsumer.  A query filter will be invoked before the query is handled if it implements the IPreQueryFilter interface.  Likewise, a query filter will be invoked after the query is handled if it implements the IPostQueryFilter interface.  A query filter can provide both pre and post logic by implementing both interfaces.  Filters allows for specifying crosscutting logic in a central location.

## QueryFilterModule

Plugin module that scans for all IQueryFilter concrete classes and registers them with a scoped lifetime.

## QueryDispatcher

Class responsible for dispatching a query to it corresponding consumer.  Before consumer is invoked, all query filters are applied.

## MessagingService

Central service used to dispatch queries, send commands, and publish domain events.  For dispatching queries, the service delegates to the QueryDispatcher instance.
