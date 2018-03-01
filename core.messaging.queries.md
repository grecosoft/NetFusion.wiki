# Messaging: Queries

## Message Publishing
The **IMessagingService** interface is used to dispatch Queries and Commands.  For in-process message consumers, the query handler can be either synchronous or asynchronous.  From the publisher's perspective, all queries appear to be published asynchronously.  This completely decouples the publisher from the consumer.  This concern is removed from the publisher and is the responsibility of the message dispatcher.