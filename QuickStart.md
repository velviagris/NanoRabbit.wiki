# Catalog

- [Catalog](#catalog)
  - [Note](#note)
  - [How to use](#how-to-use)
    - [Register a Connection](#register-a-connection)
    - [Simple Publish](#simple-publish)
    - [Receive messages](#receive-messages)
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
var pool = new RabbitPool();
pool.RegisterConnection(new ConnectOptions("Connection1", option =>
{
    option.ConnectConfig = new(config =>
    {
        config.HostName = "localhost";
        config.Port = 5672;
        config.UserName = "admin";
        config.Password = "admin";
        config.VirtualHost = "DATA";
    });
    option.ProducerConfigs = new List<ProducerConfig>
    {
        new ProducerConfig("DataBasicQueueProducer", c =>
        {
            c.ExchangeName = "BASIC.TOPIC";
            c.RoutingKey = "BASIC.KEY";
            c.Type = ExchangeType.Topic;
        })
    };
    option.ConsumerConfigs = new List<ConsumerConfig>
    {
        new ConsumerConfig("DataBasicQueueConsumer", c =>
        {
            c.QueueName = "BASIC_QUEUE";
        })
    };
}));
```

### Simple Publish

After registering the `RabbitPool`, you can simply publish a message by calling `SimplePublish<T>()`.

```csharp
await Task.Run(async () =>
{
    while (true)
    {
        pool.SimplePublish<string>("Connection1", "DataBasicQueueProducer", "Hello from SimplePublish<T>()!");
        Console.WriteLine("Sent to RabbitMQ");
        await Task.Delay(1000);
    }
});
```

### Receive messages

Instantiate a `RabbitConsumer` in Program.cs:

```csharp
var consumer = new BasicConsumer("Connection1", "DataBasicQueueConsumer", pool);
await Task.Run(async () =>
{
    while (true)
    {
        Console.WriteLine("Start receiving...");
        consumer.Receive();
        await Task.Delay(1000);
    }
});
```

Create your own consumer, override the `MessageHandler`, for example: BasicConsumer.cs:

```csharp
public class BasicConsumer : RabbitConsumer<string>
{
    public BasicConsumer(string connectionName, string consumerName, IRabbitPool pool) : base(connectionName, consumerName, pool)
    {
    }

    protected override void MessageHandler(string message)
    {
        Console.WriteLine($"Receive: {message}");
    }
}
```

## Recommend

- [Connection](https://github.com/cgcel/NanoRabbit/wiki/Connection)
