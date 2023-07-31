# Catalog

- [Catalog](#catalog)
  - [Description](#description)
  - [Before Use](#before-use)
  - [Injection Extensions](#injection-extensions)
    - [(Required) IRabbitPool DependencyInjection](#required-irabbitpool-dependencyinjection)
      - [Add single connections in RabbitPool](#add-single-connections-in-rabbitpool)
      - [Add multiple connection in RabbitPool](#add-multiple-connection-in-rabbitpool)
    - [(Optional) RabbitProducer DependencyInjection](#optional-rabbitproducer-dependencyinjection)
    - [(Optional) RabbitConsumer DependencyInjection](#optional-rabbitconsumer-dependencyinjection)
  - [Recommend](#recommend)

## Description

NanoRabbit is designed as a easy-to-register library.

## Before Use

> NanoRabbit is a Simple .NET API of RabbitMQ, which is not including the management API of RabbitMQ, so you should deploy your own RabbitMQ and configure all the Users, Virtual Hosts, Exchanges, Queues before you start using NanoRabbit.

## Injection Extensions

The only thing you need to do is inject NanoRabbit in Program.cs follow the below steps:

1. Register IRabbitPool
2. (Optional) Register RabbitProducer
3. (Optional) Register RabbitConsumer

### (Required) IRabbitPool DependencyInjection

When initiating a `RabbitPool`, passing a `GlobalConfig` is required, see [Wiki](https://github.com/cgcel/NanoRabbit/wiki/Connection#global-config)

We must inject the IRabbitPool including the `ConnectOptions` (`ConnectConfig` / `ConnectUri`, `List<ProducerConfig>`, `List<ConsumerConfig>`)

#### Add single connections in RabbitPool

Follow the code below to inject `IRabbitPool`:

```csharp
HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
// Configure the RabbitMQ Connection
builder.Services.AddRabbitPool(
    globalConfig => { globalConfig.EnableLogging = true; },
    c =>
    {
        c.Add(new ConnectOptions("Connection1", option =>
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
    });
```

#### Add multiple connection in RabbitPool

Follow the code below to inject `IRabbitPool`:

```csharp
HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
// Configure the RabbitMQ Connection
builder.Services.AddRabbitPool(
    globalConfig => { globalConfig.EnableLogging = true; },
    c =>
    {
        c.Add(new ConnectOptions("Connection1", option =>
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

        c.Add(new ConnectOptions("Connection2", option =>
        {
            option.ConnectConfig = new(config =>
            {
                config.HostName = "localhost";
                config.Port = 5672;
                config.UserName = "admin";
                config.Password = "admin";
                config.VirtualHost = "BarHost";
            });
            option.ProducerConfigs = new List<ProducerConfig>
            {
                new ProducerConfig("BarFirstQueueProducer", c =>
                {
                    c.ExchangeName = "BarDirect";
                    c.RoutingKey = "BarFirstKey";
                    c.Type = ExchangeType.Direct;
                })
            };
            option.ConsumerConfigs = new List<ConsumerConfig>
            {
                new ConsumerConfig("BarFirstQueueConsumer", c => { c.QueueName = "BarFirstQueue"; })
            };
        }));
    });
```

### (Optional) RabbitProducer DependencyInjection

Inject RabbitProducer in Program.cs:

```csharp
builder.Services.AddProducer<FooFirstQueueProducer>("Connection1", "FooFirstQueueProducer");
builder.Services.AddProducer<BarFirstQueueProducer>("Connection2", "BarFirstQueueProducer");
```

After injection, you can use RabbitProducer in the project, for example, create a BackgroundService, named "PublishService.cs":

```csharp
public class PublishService : BackgroundService
{
  private readonly ILogger<PublishService> _logger;
  private readonly FooFirstQueueProducer _dataProducer;
  private readonly BarFirstQueueProducer _hostProducer;

  public PublishService(ILogger<PublishService> logger, DataBasicQueueProducer dataProducer, HostBasicQueueProducer hostProducer)
  {
      _logger = logger;
      _dataProducer = dataProducer;
      _hostProducer = hostProducer;
  }

  protected override async Task ExecuteAsync(CancellationToken stoppingToken)
  {
      while (!stoppingToken.IsCancellationRequested)
      {
          _dataProducer.Publish("Hello from conn1");
          _hostProducer.Enqueue("Hello from conn2");
          await Task.Delay(1000, stoppingToken);
      }
  }
}
```

Then, add this `BackgroundService` at Program.cs:

```csharp
builder.Services.AddHostedService<PublishService>();
```

### (Optional) RabbitConsumer DependencyInjection

```csharp
builder.Services.AddConsumer<FooFirstQueueConsumer, string>("Connection1", "FooFirstQueueConsumer");
```

After injection, you can use RabbitProducer in the project, for example, create a BackgroundService, named "PublishService.cs":

```csharp
public class ConsumeService : BackgroundService
{
  private readonly FooFirstQueueConsumer _consumer;
  private readonly IRabbitPool _pool;

  public ConsumeService(IRabbitPool pool, FooFirstQueueConsumer consumer)
  {
      _pool = pool;
      _consumer = consumer;
  }

  protected override Task ExecuteAsync(CancellationToken stoppingToken)
  {
      return Task.CompletedTask;
  }

  public override Task StartAsync(CancellationToken cancellationToken)
  {
    // Start consume thread here.
      _consumer.StartSubscribing();
      return base.StartAsync(cancellationToken);
  }

  public override Task StopAsync(CancellationToken cancellationToken)
  {
      _consumer.Dispose();
      return base.StartAsync(cancellationToken);
  }
}
```

Then, add this `BackgroundService` at Program.cs:

```csharp
builder.Services.AddHostedService<ConsumeService>();
```

## Recommend

- [Connection](https://github.com/cgcel/NanoRabbit/wiki/Connection)
