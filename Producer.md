# Catalog

- [Catalog](#catalog)
  - [Before Use](#before-use)
  - [Description](#description)
  - [Classes Definition](#classes-definition)
    - [ConnectOptions](#connectoptions)
    - [ProducerConfig](#producerconfig)
  - [Producer Configuring](#producer-configuring)
    - [Single Producer Configuration](#single-producer-configuration)
    - [Multiple Producer Configuration](#multiple-producer-configuration)
  - [Simple Publish Messages](#simple-publish-messages)
    - [Definition](#definition)
    - [NanoPublish](#nanopublish)
  - [(Optional) Create Custom Producer](#optional-create-custom-producer)
    - [Custom Producer Creations](#custom-producer-creations)
    - [Publish Messages](#publish-messages)
  - [Recommend](#recommend)

## Before Use

> Make sure you have registered one or more RabbitMQ Connection by creating a [RabbitPool](https://github.com/cgcel/NanoRabbit/wiki/Connection) or injecting [IRabbitPool](https://github.com/cgcel/NanoRabbit/wiki/DependencyInjection#RabbitPool-DependencyInjection)

## Description

To publish messages, you should configure the producer by adding `ProducerConfig` in `RabbitPool`. Then using `BasicPublish()` of [RabbitMQ.Client](https://github.com/rabbitmq/rabbitmq-dotnet-client) as `SimplePublish()`
 or create a Custom Producer to publish message is available.

## Classes Definition

### ConnectOptions

Namespace: `NanoRabbit.Connection`

```csharp
public class ConnectOptions
{
    public ConnectOptions([Required] string connectionName, Action<ConnectOptions> config)
    {
        ConnectionName = connectionName;
        config(this);
    }

    public string ConnectionName { get; set; }
    public ConnectConfig? ConnectConfig { get; set; }
    public ConnectUri? ConnectUri { get; set; }

    // Configure List<ProducerConfig>
    public List<ProducerConfig>? ProducerConfigs { get; set; }
    public List<ConsumerConfig>? ConsumerConfigs { get; set; }
}
```

You should create `List<ProducerConfig>` in `ConncectOptions`.

### ProducerConfig

Namespace: `NanoRabbit.Connection`

```csharp
public class ProducerConfig
{
    public ProducerConfig([Required] string producerName, Action<ProducerConfig> config)
    {
        ProducerName = producerName;
        config(this);
    }
    public string ProducerName { get; set; }
    public string? ExchangeName { get; set; }
    public string? RoutingKey { get; set; }
    public string Type { get; set; } = ExchangeType.Direct;
    public bool Durable { get; set; } = true;
    public bool AutoDelete { get; set; } = false;
    public IDictionary<string, object>? Arguments { get; set; } = null;
}
```

Add `ProducerConfig` in `List<ProducerConfig>`.

## Producer Configuring

`RabbitPool` can receive one or more `ProducerConfig`, follow codes below to configure your producers.

### Single Producer Configuration

In RabbitPool, configure ConnectConfig or ConnectUri, then continue configuring `ProducerConfig`.

As the same as [ConnectOptions Configuration](https://github.com/cgcel/NanoRabbit/wiki/Connection#register-a-connection):

> It is important to naming a ProducerConfig in ConnectOptions, each Producer in NanoRabbit should have an unique name.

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

    // Configure one ProducerConfig
    option.ProducerConfigs = new List<ProducerConfig>
    {
        new ProducerConfig("FooFirstQueueProducer", c =>
        {
            c.ExchangeName = "FooTopic";
            c.RoutingKey = "FooFirstKey";
            c.Type = ExchangeType.Topic;
        })
    };
}));
```

As the configuration above, the ProducerConfig declare the parameters of Exchange and Queue, that means each ProducerConfig defines one publish route from Exchange to Queue. If you require more publishing route, [configure multiple ProducerConfig](#multiple-producer-configuration).

### Multiple Producer Configuration

Create Multiple ProducerConfig is easy, just add the similar configuration below the first ProduerConfig in `List<ProducerConfig>`.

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
        // Configure first ProducerConfig
        new ProducerConfig("FooFirstQueueProducer", c =>
        {
            c.ExchangeName = "FooTopic";
            c.RoutingKey = "FooFirstKey";
            c.Type = ExchangeType.Topic;
        }),
        // Configure second ProducerConfig
        new ProducerConfig("FooSecondQueueProducer", c =>
        {
            c.ExchangeName = "FooTopic";
            c.RoutingKey = "FooSecondKey";
            c.Type = ExchangeType.Direct;
        })
    };
}));
```

## Simple Publish Messages

After the `List<ProducerConfig>` has been configured, you can simply use `SimplePublish<>()` to publish messages by using `BasicPublish()` of [RabbitMQ.Client](https://github.com/rabbitmq/rabbitmq-dotnet-client)
 directly.

### Definition

```csharp
public void NanoPublish<T>(string connectionName, string producerName, T Message);
```

### NanoPublish

```csharp
pool.NanoPublish("Connection1", "FooFirstQueueProducer", "Hello from conn1");
```

## (Optional) Create Custom Producer

After Configuring `List<ProducerConfig>`, now it is able to create a Custom Producer by initiate `RabbitProducer`, the Custom Producer will create a `Task` and a `ConcurrentQueue` to wait for new *wait-to-publish* messages after instantiation.

### Custom Producer Creations

```csharp
var fooProducer = new RabbitProducer("Connection1", "FooFirstQueueProducer", pool);
var barProducer = new RabbitProducer("Connection1", "FooSecondQueueProducer", pool);
```

### Publish Messages

We recommend to use `RabbitProducer.Enqueue<T>(T message)` to publish messages because the RabbitProducer creates a Thread to receive *wait-to-publish* messages.

```csharp
await Task.Run(async () =>
{
    while (true)
    {
        fooProducer.Enqueue<string>("Hello from fooProducer.Enqueue<T>()!");
        barProducer.Enqueue<string>("Hello from barProducer.Enqueue<T>()!");
        await Task.Delay(1000);
    }
});
```

## Recommend

- [Consumer](https://github.com/cgcel/NanoRabbit/wiki/Consumer)
- [RabbitProducer DependencyInjection](https://github.com/cgcel/NanoRabbit/wiki/DependencyInjection#optional-rabbitproducer-dependencyinjection)
