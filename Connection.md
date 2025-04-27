# Catalog

- [Catalog](#catalog)
  - [Description](#description)
  - [Before Use](#before-use)
  - [Classes Definition](#classes-definition)
    - [RabbitConfiguration](#rabbitconfiguration)
  - [Register a Connection](#register-a-connection)
    - [Setup RabbitHelper](#setup-rabbithelper)
      - [Normal Usage](#normal-usage)
      - [Using Uri](#using-uri)
      - [Note](#note)
    - [Register Multiple Connections](#register-multiple-connections)
  - [Recommend](#recommend)

## Description

To use NanoRabbit, you should register a RabbitMQ Connection, then publish or receive messages is available.

## Before Use

> NanoRabbit is a Simple .NET API of RabbitMQ, which is not including the management API of RabbitMQ, so you should deploy your own RabbitMQ and configure all the Users, Virtual Hosts, Exchanges, Queues before you start using NanoRabbit.

## Classes Definition

To create a RabbitMQ Connection, you should build a `RabbitHelper` and setup `RabbitConfiguration` in RabbitHelper.

Connecting to RabbitMQ, use `RabbitHelper(RabbitConfiguration rabbitConfig, ILogger<RabbitHelper>? logger = null)`.

### RabbitConfiguration

When initiating a `RabbitHelper`, passing a `RabbitConfiguration` is required. You are able to set these params below to setup `RabbitConfiguration`. You could connect to RabbitMQ by using *Uri*, or setup *HostName, Port, VirtualHost, UserName, Password* manually.

|      Param       |          Type          |                                                    Description                                                     |
| :--------------: | :--------------------: | :----------------------------------------------------------------------------------------------------------------: |
|       Uri        |         String         |                       RabbitMQ connection Uri, example: "amqp://guest:guest@localhost:5672/"                       |
|     HostName     |         String         |                                      RabbitMQ host name, example: "localhost"                                      |
|       Port       |          Int           |                                         RabbitMQ amqp port, example: 5672                                          |
|   VirtualHost    |         String         |                                   RabbitMQ connection virtual host, example: "/"                                   |
|     UserName     |         String         |                                   RabbitMQ connection username, example: "guest"                                   |
|     Password     |         String         |                                   RabbitMQ connection password, example: "guest"                                   |
| UseAsyncConsumer |          Bool          | Use async-oriented consumer dispatcher. Only compatible with IAsyncBasicConsumer implementations., defaults: false |
|      UseTLS      |       TLSConfig        |                                    Enable TLS Mode when conencting to RabbitMQ                                     |
|  ConnectionName  |         String         |                                              Set a ClientProvidedName                                              |
|    Producers     | List\<ProducerOptions> |                                               RabbitProducer configs                                               |
|    Consumers     | List\<ConsumerOptions> |                                               RabbitConsumer configs                                               |

## Register a Connection

> It is important to naming Producers/Consumers in NanoRabbit, each Producers/Consumers in NanoRabbit should have an unique name.

### Setup RabbitHelper

When instantiating RabbitMQ Connection, it's necessary to setup `RabbitHelper`.

#### Normal Usage

```csharp
var rabbitHelper = new RabbitHelper(rabbitConfig: new RabbitConfiguration
{
    HostName = "localhost",
    Port = 5672,
    VirtualHost = "/",
    UserName = "admin",
    Password = "admin",
    Producers = new List<ProducerOptions> { new ProducerOptions {
            ProducerName = "FooProducer",
            ExchangeName = "amq.topic",
            RoutingKey = "foo.key",
            Type = ExchangeType.Topic
        }
    },
    Consumers = new List<ConsumerOptions> { new ConsumerOptions {
            ConsumerName= "FooConsumer",
            QueueName = "foo-queue"
        }
    }
});
```

#### Using Uri

Connect to RabbitMQ by using [AMQP URI](https://www.rabbitmq.com/dotnet-api-guide.html#endpoints-list), for example:

```csharp
var rabbitHelper = new RabbitHelper(rabbitConfig: new RabbitConfiguration
{
    Uri = "amqp://guest:guest@localhost:5672/",
    Producers = new List<ProducerOptions> { new ProducerOptions {
            ProducerName = "FooProducer",
            ExchangeName = "amq.topic",
            RoutingKey = "foo.key",
            Type = ExchangeType.Topic
        }
    },
    Consumers = new List<ConsumerOptions> { new ConsumerOptions {
            ConsumerName= "FooConsumer",
            QueueName = "foo-queue"
        }
    }
});
```

The code above shows how to connect to RabbitMQ by URI with the params below:

|   Property   | Default Value |
| :----------: | :-----------: |
|   Username   |    "guest"    |
|   Password   |    "guest"    |
| Virtual host |      "/"      |
|   Hostname   |  "localhost"  |
|     Port     |     5672      |

#### Note

> In general, a RabbitMQ Connection can be used to send or receive data, so it is neccessary to continue configuring `RabbitProducer` or `RabbitConsumer`, See [Producer](https://github.com/cgcel/NanoRabbit/wiki/Producer) or [Consumer](https://github.com/cgcel/NanoRabbit/wiki/Consumer) for more usage of publishing and receiving messages.

### Register Multiple Connections

You can register multiple connections by using new feature (AddKeyedSingleton), which is added from .NET 7 on.

For example:

```csharp
var builder = Host.CreateApplicationBuilder();

builder.Services.AddKeyedRabbitHelper("DefaultRabbitHelper", builder =>
{
    builder.SetHostName("localhost")
        .SetPort(5672)
        .SetVirtualHost("/")
        .SetUserName("admin")
        .SetPassword("admin")
        .AddProducerOption(producer =>
        {
            producer.ProducerName = "FooProducer";
            producer.ExchangeName = "amq.topic";
            producer.RoutingKey = "foo.key";
            producer.Type = ExchangeType.Topic;
        })
        .AddConsumerOption(consumer =>
        {
            consumer.ConsumerName = "DefaultFooQueueConsumer";
            consumer.QueueName = "foo-queue";
            consumer.HandlerName = nameof(DefaultFooConsumer);
        });
}).AddRabbitHandler<DefaultFooQueueConsumer>().AddKeyedRabbitConsumerService("DefaultRabbitHelper");

builder.Services.AddKeyedRabbitHelper("TestRabbitHelper", builder =>
{
    builder.SetHostName("localhost")
    .SetPort(5672)
    .SetVirtualHost("test")
    .SetUserName("admin")
    .SetPassword("admin")
    .AddProducerOption(producer =>
    {
        producer.ProducerName = "FooProducer";
        producer.ExchangeName = "amq.topic";
        producer.RoutingKey = "foo.key";
        producer.Type = ExchangeType.Topic;
    })
    .AddConsumerOption(consumer =>
    {
        consumer.ConsumerName = "TestFooConsumer";
        consumer.QueueName = "foo-queue";
        consumer.HandlerName = nameof(TestFooQueueConsumer);
    });
}).AddRabbitHandler<TestFooQueueConsumer>().AddKeyedRabbitConsumerService("TestRabbitHelper");

```

## Recommend

- [Producer](https://github.com/cgcel/NanoRabbit/wiki/Producer)
- [IRabbitPool DependencyInjection](https://github.com/cgcel/NanoRabbit/wiki/DependencyInjection#required-irabbitpool-dependencyinjection)
