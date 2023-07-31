# Catalog

- [Catalog](#catalog)
  - [Note](#note)
  - [How to use](#how-to-use)
    - [Register a Connection](#register-a-connection)
    - [Simple Publish](#simple-publish)
    - [Simple Consume](#simple-consume)
  - [Recommend](#recommend)

## Note

**NanoRabbit** is designed as a library depends on **NAMING** Connections, Producers, Consumers. So it's important to set a **UNIQUE NAME** for each Connections, Producers, Consumers.

## How to use

Follow these steps to start using NanoRabbit:

1. Register a Connection
2. Setup Custom Producer
3. Setup Custom Consumer

### Register a Connection

Register a RabbitMQ Connection by instantiating `RabbitPool`, and configure the producer and consumer.

```csharp
var pool = new RabbitPool(config => { config.EnableLogging = true; });
pool.RegisterConnection(new ConnectOptions("Connection1", option =>
{
    option.ConnectConfig = new(config =>
    {
        config.HostName = "localhost";
        config.Port = 5672;
        config.UserName = "admin";
        config.Password = "admin";
        config.VirtualHost = "FooHost";
    });
    option.ProducerConfigs = new List<ProducerConfig>
    {
        new ProducerConfig("FooFirstQueueProducer", c =>
        {
            c.ExchangeName = "FooTopic";
            c.RoutingKey = "FooFirstKey";
            c.Type = ExchangeType.Topic;
        })
    };
    option.ConsumerConfigs = new List<ConsumerConfig>
    {
        new ConsumerConfig("FooFirstQueueConsumer", c => { c.QueueName = "FooFirstQueue"; })
    };
}));
```

### Simple Publish

After registering the `RabbitPool`, you can simply publish a message by calling `SimplePublish<T>()`.

```csharp
var publishThread = new Thread(() =>
{
    while (true)
    {
        pool.SimplePublish<string>("Connection1", "FooFirstQueueProducer", "Hello from SimplePublish<T>()!");
        Console.WriteLine("Sent to RabbitMQ");
        Thread.Sleep(1000);
    }
});
publishThread.Start();
```

There is also a easy-to-use `RabbitProducer`, which used to publish messages without `ConnectionName` and `ProducerConfig`, for more, read [Wiki](https://github.com/cgcel/NanoRabbit/wiki/Producer).

### Simple Consume

After registering the `RabbitPool`, you can simply consume a message by calling `SimpleConsume<T>()`.

```csharp
var consumeThread = new Thread(() =>
{
    while (true)
    {
        pool.SimpleConsume<string>("Connection1", "FooFirstQueueConsumer",
            msg => { Console.WriteLine($"Received: {msg}"); });
        Thread.Sleep(1000);
    }
});
consumeThread.Start();
```

There is also a easy-to-use `RabbitConsumer`, which used to consume messages without `ConnectionName` and `ProducerConfig`, for more, read [Wiki](https://github.com/cgcel/NanoRabbit/wiki/Consumer).

## Recommend

- [Connection](https://github.com/cgcel/NanoRabbit/wiki/Connection)
