# Catalog

- [Catalog](#catalog)
  - [Description](#description)
  - [Before Use](#before-use)
  - [Classes Definition](#classes-definition)
    - [Global Config](#global-config)
    - [ConnectOptions](#connectoptions)
    - [ConnectConfig](#connectconfig)
    - [ConnectUri](#connecturi)
  - [Register a Connection](#register-a-connection)
    - [Setup Global Config](#setup-global-config)
    - [Using ConnectConfig](#using-connectconfig)
      - [Note](#note)
    - [Register Multiple Connections](#register-multiple-connections)
  - [Recommend](#recommend)

## Description

To use NanoRabbit, you should register a RabbitMQ Connection, then publish or receive messages is available.

## Before Use

> NanoRabbit is a Simple .NET API of RabbitMQ, which is not including the management API of RabbitMQ, so you should deploy your own RabbitMQ and configure all the Users, Virtual Hosts, Exchanges, Queues before you start using NanoRabbit.

## Classes Definition

To create a RabbitMQ Connection, you should build a RabbitPool and configure the parameters of your Custom RabbitMQ.

Connecting to RabbitMQ, use `ConnectConfig` or `ConnectUri`.

### Global Config

When initiating a `RabbitPool`, passing a `GlobalConfig` is required. You are able to set these params below to setup `GlobalConfig`.

| Param | Type | Description |
| :--: | :--: | :--: |
| EnableLogging | Bool | Global Logging Toggle, default: true |

For example:

```csharp
var pool = new RabbitPool(config => { config.EnableLogging = true; });
```

### ConnectOptions

Namespace: `NanoRabbit.Connection`

```csharp
public class ConnectOptions
{
    /// <summary>
    /// Create a new RabbitMQ Connection.
    /// </summary>
    /// <param name="connectionName"></param>
    /// <param name="config"></param>
    public ConnectOptions([Required] string connectionName, Action<ConnectOptions> config)
    {
        ConnectionName = connectionName;
        config(this);
    }

    public string ConnectionName { get; set; }
    public ConnectConfig? ConnectConfig { get; set; }
    public ConnectUri? ConnectUri { get; set; }
    public List<ProducerConfig>? ProducerConfigs { get; set; }
    public List<ConsumerConfig>? ConsumerConfigs { get; set; }
}
```

### ConnectConfig

Namespace: `NanoRabbit.Connection`

```csharp
public class ConnectConfig
{
    public ConnectConfig(Action<ConnectConfig> config)
    {
        config(this);
    }
    public string HostName { get; set; } = "localhost";
    public int Port { get; set; } = 5672;
    public string UserName { get; set; } = "guest";
    public string Password { get; set; } = "guest";
    public string VirtualHost { get; set; } = "/";
}
```

### ConnectUri

Namespace: `NanoRabbit.Connection`

```csharp
public class ConnectUri
{
    public ConnectUri(string connectionString)
    {
        ConnectionString = connectionString;
    }
    public string ConnectionString { get; set; } = "amqp://guest:guest@localhost:5672/";
}
```

## Register a Connection

> It is important to naming a Connection in NanoRabbit, each Connection in NanoRabbit should have an unique name.

### Setup Global Config

When instantiating RabbitPool, it's necessary to setup `GlobalConfig`.

Until version 0.0.6, `GlobalConfig` supported the following definitions:

| Param | Description |
| :--: | :--: |
| EnableLogging | The global logging toggle, default: true |

```csharp
var pool = new RabbitPool(config => { config.EnableLogging = true; });
```

### Using ConnectConfig

There is a simple way to create a RabbitMQ Connection named "Connection1", for example:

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
    // option.ProducerConfigs = new List<ProducerConfig>
    // {
    //     // ...
    // };
    // option.ConsumerConfigs = new List<ConsumerConfig>
    // {
    //     // ...
    // };
}));

### Using ConnectUri

Connect to RabbitMQ by using [AMQP URI](https://www.rabbitmq.com/dotnet-api-guide.html#endpoints-list), for example:

```csharp
pool.RegisterConnection(new ConnectOptions("Connection1", option =>
{
    option.ConnectUri = new ConnectUri("amqp://admin:admin@localhost:5672/DATA");
    // option.ProducerConfigs = new List<ProducerConfig>
    // {
    //     // ...
    // };
}));
```

The code above shows how to connect to RabbitMQ by URI with the params below:

| Property | Default Value |
|:--:|:--:|
| Username | "admin" |
| Password | "admin" |
| Virtual host | "DATA" |
| Hostname | "localhost" |
| Port | 5672 |

#### Note

> In general, a RabbitMQ Connection can be used to send or receive data, so it is neccessary to continue configuring `RabbitProducer` or `RabbitConsumer`, See [Producer](https://github.com/cgcel/NanoRabbit/wiki/Producer) or [Consumer](https://github.com/cgcel/NanoRabbit/wiki/Consumer).

### Register Multiple Connections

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
    // option.ProducerConfigs = new List<ProducerConfig>
    // {
    //     // ...
    // };
}));

pool.RegisterConnection(new ConnectOptions("Connection2", option =>
{
    option.ConnectUri = new ConnectUri("amqp://admin:admin@localhost:5672/BarHost");
    // option.ProducerConfigs = new List<ProducerConfig>
    // {
    //     // ...
    // };
}));
```

## Recommend

- [Producer](https://github.com/cgcel/NanoRabbit/wiki/Producer)
- [IRabbitPool DependencyInjection](https://github.com/cgcel/NanoRabbit/wiki/DependencyInjection#required-irabbitpool-dependencyinjection)
