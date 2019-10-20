# Messaging Component Design

![IMAGE](./img/messaging/component.design.png)

## IMessage

## MessageDispatchModule

## IMessagePublisher

* InProcessMessagePublisher
* RabbitMqPublisher
* RedisPublisher

## IMessageConsumer

## MessageEnricherModule

## IMessageEnricher

* DatePublishedEnricher
* CorrelationEnricher

## MessageDispatcher

## MessagingService