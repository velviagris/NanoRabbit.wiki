# Catalog

- [Catalog](#catalog)
  - [Description](#description)
  - [Before Use](#before-use)
  - [Classes Definition](#classes-definition)
    - [ConnectOptions](#connectoptions)
    - [ConnectConfig](#connectconfig)
    - [ConnectUri](#connecturi)
  - [Register a Connection](#register-a-connection)
    - [Using ConnectConfig](#using-connectconfig)
    - [Using ConnectUri](#using-connecturi)
      - [Note](#note)
    - [Register Multiple Connections](#register-multiple-connections)
  - [Recommended](#recommended)

---

## Description

To use NanoRabbit, you should register a RabbitMQ Connection, then publish or receive messages is available.

---

## Before Use

> NanoRabbit is a Simple .NET API of RabbitMQ, which is not including the management API of RabbitMQ, so you should deploy your own RabbitMQ and configure all the Users, Virtual Hosts, Exchanges, Queues before you start using NanoRabbit.

---

## Classes Definition

To create a RabbitMQ Connection, you should build a RabbitPool and configure the parameters of your Custom RabbitMQ.

Connecting to RabbitMQ, use `ConnectConfig` or `ConnectUri`.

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
        /// <summary>
        /// Connection configuration.
        /// </summary>
        /// <param name="config"></param>
        public ConnectConfig(Action<ConnectConfig> config)
        {
            config(this);
        }

        /// <summary>
        /// RabbitMQ HostName, default: localhost
        /// </summary>
        public string HostName { get; set; } = "localhost";
        /// <summary>
        /// RabbitMQ AmqpTcpEndpoint port, default: 5672
        /// </summary>
        public int Port { get; set; } = 5672;
        /// <summary>
        /// RabbitMQ UserName, default: guest
        /// </summary>
        public string UserName { get; set; } = "guest";
        /// <summary>
        /// RabbitMQ Password, default: guest
        /// </summary>
        public string Password { get; set; } = "guest";
        /// <summary>
        /// RabbitMQ VirtualHost, default: "/"
        /// </summary>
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

        /// <summary>
        /// Amqp connect Uri
        /// </summary>
        public string ConnectionString { get; set; } = "amqp://guest:guest@localhost:5672/";
    }
```

---

## Register a Connection

> It is important to naming a Connection in NanoRabbit, each Connection in NanoRabbit should have an unique name.

### Using ConnectConfig

There is a simple way to create a RabbitMQ Connection named "Connection1", for example:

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
    // option.ProducerConfigs = new List<ProducerConfig>
    // {
    //     // ...
    // };
    // option.ConsumerConfigs = new List<ConsumerConfig>
    // {
    //     // ...
    // };
}));

```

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
    // option.ProducerConfigs = new List<ProducerConfig>
    // {
    //     // ...
    // };
}));

pool.RegisterConnection(new ConnectOptions("Connection2", option =>
{
    option.ConnectUri = new ConnectUri("amqp://admin:admin@localhost:5672/HOST");
    // option.ProducerConfigs = new List<ProducerConfig>
    // {
    //     // ...
    // };
}));
```

---

## Recommended

[RabbitPool DependencyInjection](https://github.com/cgcel/NanoRabbit/wiki/DependencyInjection#RabbitPool-DependencyInjection)
