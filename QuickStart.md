# Catalog

- [Catalog](#catalog)
  - [Note](#note)
  - [How to use](#how-to-use)
    - [Simple Publish](#simple-publish)
    - [Simple Consume](#simple-consume)
  - [Recommend](#recommend)

## Note

**NanoRabbit** is designed as a library depends on **NAMING** Connections, Producers, Consumers. So it's important to set a **UNIQUE NAME** for each Connections, Producers, Consumers.

## How to use

Follow these steps to start using NanoRabbit:

1. Setup Custom Producer
2. Setup Custom Consumer
3. Setup Custom Subscriber

### Simple Publish

Register a RabbitMQ Producer by calling `RabbitProducer()`, and configure it.

```csharp
var producer = new RabbitProducer(new[]
{
    new ProducerOptions
    {
        ProducerName = "FooFirstQueueProducer",
        HostName = "localhost",
        Port = 5672,
        UserName = "admin",
        Password = "admin",
        VirtualHost = "FooHost",
        ExchangeName = "amq.topic",
        RoutingKey = "FooFirstKey",
        Type = ExchangeType.Topic,
        Durable = true,
        AutoDelete = false,
        AutomaticRecoveryEnabled = true
    }
});
```

After creating the `RabbitProducer`, you can simply publish a message by calling `Publish<T>()`.

```csharp
producer.Publish<string>("FooFirstQueueProducer", "Hello");
```

### Simple Consume

Register a RabbitMQ Consumer by calling `RabbitConsumer()`, and configure it.

```csharp
var consumer = new RabbitConsumer(new[]
{
    new ConsumerOptions
    {
        ConsumerName = "FooSecondQueueConsumer",
        HostName = "localhost",
        Port = 5672,
        UserName = "admin",
        Password = "admin",
        VirtualHost = "FooHost",
        QueueName = "FooSecondQueue",
        AutomaticRecoveryEnabled = true
    }
});
```

After creating the `RabbitConsumer`, you can simply consume a message by
inheriting `RabbitSubscriber`.

```csharp
public class ConsumeService : RabbitSubscriber
{
    public ConsumeService(IRabbitConsumer consumer, string consumerName, ILogger<RabbitSubscriber>? logger = null) : base(consumer, consumerName, logger)
    {
        // ...
    }

    protected override bool HandleMessage(string message)
    {
        // ...
        return true;
    }
}

var consumeService = new ConsumeService(consumer, null, "FooSecondQueueConsumer");

consumeService.StartAsync(CancellationToken.None);
```

## Recommend

- [DependencyInjection](https://github.com/cgcel/NanoRabbit/wiki/DependencyInjection)
