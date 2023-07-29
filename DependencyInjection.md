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

We must inject the IRabbitPool including the `ConnectOptions` (`ConnectConfig` / `ConnectUri`, `List<ProducerConfig>`, `List<ConsumerConfig>`)

#### Add single connections in RabbitPool

Follow the code below to inject `IRabbitPool`:

```csharp
HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
// Configure the RabbitMQ Connection
builder.Services.AddRabbitPool(c =>
{
    c.Add(new ConnectOptions("Connection1", option =>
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
});
```

#### Add multiple connection in RabbitPool

Follow the code below to inject `IRabbitPool`:

```csharp
HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
// Configure the RabbitMQ Connection
builder.Services.AddRabbitPool(c =>
{
    c.Add(new ConnectOptions("Connection1", option =>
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
    // add another connection
    c.Add(new ConnectOptions("Connection2", option =>
    {
        option.ConnectConfig = new(config =>
        {
            config.HostName = "localhost";
            config.Port = 5672;
            config.UserName = "admin";
            config.Password = "admin";
            config.VirtualHost = "HOST";
        });
        option.ProducerConfigs = new List<ProducerConfig>
        {
            new ProducerConfig("HostBasicQueueProducer", c =>
            {
                c.ExchangeName = "BASIC.TOPIC";
                c.RoutingKey = "BASIC.KEY";
                c.Type = ExchangeType.Topic;
            })
        };
        option.ConsumerConfigs = new List<ConsumerConfig>
        {
            new ConsumerConfig("HostBasicQueueConsumer", c =>
            {
                c.QueueName = "BASIC_QUEUE";
            })
        };
    }));
});
```

### (Optional) RabbitProducer DependencyInjection

Inject RabbitProducer in Program.cs:

```csharp
builder.Services.AddProducer<DataBasicQueueProducer>("Connection1", "DataBasicQueueProducer");
builder.Services.AddProducer<HostBasicQueueProducer>("Connection2", "HostBasicQueueProducer");
```

After injection, you can use RabbitProducer in the project, for example, create a BackgroundService, named "PublishService.cs":

```csharp
public class PublishService : BackgroundService
{
  private readonly ILogger<PublishService> _logger;
  private readonly DataBasicQueueProducer _dataProducer;
  private readonly HostBasicQueueProducer _hostProducer;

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
          _logger.LogInformation("Conn 1");
          _hostProducer.Enqueue("Hello from conn2");
          _logger.LogInformation("Conn 2");
          await Task.Delay(1000, stoppingToken);
      }
  }
}
```

Then, add this service at Program.cs:

```csharp
builder.Services.AddHostedService<PublishService>();
```

### (Optional) RabbitConsumer DependencyInjection

```csharp
builder.Services.AddConsumer<BasicConsumer, string>("Connection1", "DataBasicQueueConsumer");
```

## Recommend

- [Connection](https://github.com/cgcel/NanoRabbit/wiki/Connection)
