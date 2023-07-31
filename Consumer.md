# Catalog

- [Catalog](#catalog)
  - [Before Use](#before-use)
  - [Description](#description)
  - [Classes Definition](#classes-definition)
    - [ConnectOptions](#connectoptions)
    - [ConsumerConfig](#consumerconfig)
  - [Producer Configuring](#producer-configuring)
    - [Single Consumer Configuration](#single-consumer-configuration)
    - [Multiple Consumer Configuration](#multiple-consumer-configuration)
  - [Simple Consume Messages](#simple-consume-messages)
    - [SimplePublish](#simplepublish)
  - [(Optional) Create Custom Producer](#optional-create-custom-producer)
  - [(Optional) Create Custom Consumer](#optional-create-custom-consumer)
    - [Custom Consumer Creations](#custom-consumer-creations)
      - [Create Custom Consumers](#create-custom-consumers)
      - [Initiate Custom Consumers](#initiate-custom-consumers)
    - [Receive Messages](#receive-messages)
  - [Recommend](#recommend)

## Before Use

> Make sure you have registered one or more RabbitMQ Connection by creating a [RabbitPool](https://github.com/cgcel/NanoRabbit/wiki/Connection) or injecting [IRabbitPool](https://github.com/cgcel/NanoRabbit/wiki/DependencyInjection#RabbitPool-DependencyInjection)

## Description

To receive messages, you should configure the consumer by adding `ConsumerConfig` in `RabbitPool`. Then create a Custom Consumer to receive message is available.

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
    public List<ProducerConfig>? ProducerConfigs { get; set; }
    // Configure List<ConsumerConfig>
    public List<ConsumerConfig>? ConsumerConfigs { get; set; }
}
```

You should create `List<ConsumerConfig>` in `ConncectOptions`.

### ConsumerConfig

Namespace: `NanoRabbit.Connection`

```csharp
public class ConsumerConfig
{
    public ConsumerConfig([Required] string consumerName, Action<ConsumerConfig> config)
    {
        ConsumerName = consumerName;
        config(this);
    }

    public string ConsumerName { get; set; }
    public string? QueueName { get; set; } = null;
    public bool Durable { get; set; } = true;
    public bool Exclusive { get; set; } = false;
    public bool AutoDelete { get; set; } = false;
    public IDictionary<string, object>? Arguments { get; set; } = null;
}
```

Add `ConsumerConfig` in `List<ConsumerConfig>`.

## Producer Configuring

`RabbitPool` can receive one or more `ConsumerConfig`, follow codes below to configure your consumers.

### Single Consumer Configuration

In RabbitPool, configure ConnectConfig or ConnectUri, then continue configuring `ConsumerConfig`.

As the same as [ConnectOptions Configuration](https://github.com/cgcel/NanoRabbit/wiki/Connection#register-a-connection):

> It is important to naming a ConsumerConfig in ConnectOptions, each Consumer in NanoRabbit should have an unique name.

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
        config.VirtualHost = "FooHost";
    });

    // Configure one ConsumerConfig
    option.ConsumerConfigs = new List<ConsumerConfig>
    {
        new ConsumerConfig("FooFirstQueueConsumer", c => { c.QueueName = "FooFirstQueue"; })
    };
}));
```

As the configuration above, the ConsumerConfig declare the parameters of Queue, that means each ConsumerConfig subscribes one queue. If you wanna subscribe more queues, [configure multiple ConsumerConfig](#multiple-consumer-configuration).

### Multiple Consumer Configuration

Create Multiple ConsumerConfig is easy, just add the similar configuration below the first ConsumerConfig in `List<ConsumerConfig>`.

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
        config.VirtualHost = "FooHost";
    });

    option.ConsumerConfigs = new List<ConsumerConfig>
    {
        // Configure first ConsumerConfig
        new ConsumerConfig("FooFirstQueueConsumer", c => { c.QueueName = "FooFirstQueue"; }),
        // Configure second ConsumerConfig
        new ConsumerConfig("FooSecondQueueConsumer", c => { c.QueueName = "FooSecondQueue"; })
    };
}));
```

## Simple Consume Messages

### SimplePublish

```csharp
pool.SimpleConsume<string>("Connection1", "FooFirstQueueConsumer",
    msg => { Console.WriteLine($"Received: {msg}"); });
```

## (Optional) Create Custom Producer

After Configuring `List<ProducerConfig>`, now it is able to create a Custom Producer by initiate `RabbitProducer`, the Custom Producer will create a `Thread` and a `ConcurrentQueue` to wait for new *wait-to-publish* messages after instantiation.

```csharp
pool.SimplePublish("Connection1", "FooFirstQueueProducer", "Hello from conn1");
```

## (Optional) Create Custom Consumer

After Configuring `List<ConsumerConfig>`, now it is able to create a Custom Consumer by initiate `ConsumerConfig`, the Custom Consumer will create a `Thread` to receive incoming messages after instantiation.

### Custom Consumer Creations

#### Create Custom Consumers

First, create your Customized Consumer that inherits from `RabbitConsumer<T>`, for example:

**FooFirstQueueConsumer.cs:**

```csharp
public class FooFirstQueueConsumer : RabbitConsumer<string>
{
    private readonly ILogger _logger;

    public FooFirstQueueConsumer(string connectionName, string consumerName, IRabbitPool pool, ILogger<RabbitConsumer<string>> logger) : base(connectionName, consumerName, pool, logger)
    {
        _logger = logger;
    }

    public override void MessageHandler(object message)
    {
        _logger.LogInformation($"ConsumerLogging: Receive: {message}");
    }
}
```

**FooSecondQueueConsumer.cs:**

```csharp
public class FooSecondQueueConsumer : RabbitConsumer<string>
    {
        private readonly ILogger _logger;

        public FooSecondQueueConsumer(string connectionName, string consumerName, IRabbitPool pool, ILogger<RabbitConsumer<string>> logger) : base(connectionName, consumerName, pool, logger)
        {
            _logger = logger;
        }

        public override void MessageHandler(object message)
        {
            _logger.LogInformation($"ConsumerLogging: Receive: {message}");
        }
    }
```

As you can see, your Custom Consumer should inherit from `RabbitConsumer<T>`, and override `MessageHandler()` as you wish.

#### Initiate Custom Consumers

For example, in Program.cs:

```csharp
var fooConsumer = new FooConsumer("Connection1", "FooFirstQueueConsumer", pool);
var barConsumer = new BarConsumer("Connection1", "FooSecondQueueConsumer", pool);
```

### Receive Messages

Once you initiated your Custom Consumer, it will create a Thread to receive messages from subcribing queue.

```csharp
var logger = GlobalLogger.CreateLogger<RabbitConsumer<string>>();
var consumer = new FooFirstQueueConsumer("Connection1", "FooFirstQueueConsumer", pool, logger);
consumer.StartSubscribing();
```

## Recommend

- [RabbitConsumer DependencyInjection](https://github.com/cgcel/NanoRabbit/wiki/DependencyInjection#optional-rabbitconsumer-dependencyinjection)
