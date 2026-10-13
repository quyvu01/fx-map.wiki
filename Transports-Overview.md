# Message Transports

Connect your microservices using various messaging transports for distributed data mapping and real-time communication.

## What are Transports?

In a microservices architecture, your entities are distributed across different services. FxMap uses message transports to fetch data from remote services seamlessly, making it feel like everything is local.

### How It Works

```csharp
// Define a distributed key contract (shared between services)
public class UserDistributedKey : IDistributedKey { }
 
// Provider side: configure entity via FluentAPI
public class UserConfig : EntityConfigureOf<User>
{
    protected override void Configure()
    {
        Id(x => x.Id);
        DefaultProperty(x => x.Name);
        UseDistributedKey<UserDistributedKey>();
    }
}
 
// Consumer side: declare a profile for your DTO
public class OrderResponseProfile : ProfileOf<OrderResponse>
{
    protected override void Configure()
    {
        UseDistributedKey<UserDistributedKey>()
            .Of(x => x.UserId)
            .For(x => x.UserName)
            .For(x => x.UserEmail, "Email");
    }
}
 
// Behind the scenes:
// 1. FxMap resolves the profile and distributed key
// 2. Sends a message via configured transport (RabbitMQ, gRPC, etc.)
// 3. Remote service processes request and returns data
// 4. FxMap maps the response to your DTO
```

## Available Transports

### RabbitMQ

Popular AMQP message broker with robust routing and reliability features.

[Learn more →](Transports-RabbitMQ)

### NATS

High-performance, cloud-native messaging system with simplicity at its core.

[Learn more →](Transports-NATS)

### Apache Kafka

Distributed event streaming platform for high-throughput, fault-tolerant messaging.

[Learn more →](Transports-Kafka)

### gRPC

High-performance RPC framework using HTTP/2 and Protocol Buffers.

[Learn more →](Transports-gRPC)

### Azure Service Bus

Enterprise-grade cloud messaging service with advanced features.

[Learn more →](Transports-Azure-Service-Bus)

### AWS SQS

Fully managed message queuing service with AWS infrastructure.

[Learn more →](Transports-AWS-SQS)

## Configuration Pattern

All transports are configured within the `AddFxMap` configuration block:

```csharp
builder.Services.AddFxMap(cfg =>
{
    // Register entity configs (service that owns data) and profiles (service that maps DTOs)
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
 
    // Configure transport (examples below)
    cfg.AddRabbitMq(config => config.Host("localhost", "/"));
    // OR
    cfg.AddNats(config => config.Url("nats://localhost:4222"));
    // OR
    cfg.AddKafka(config => config.BootstrapServers("localhost:9092"));
    // OR
    cfg.AddGrpcClients(c => c.AddGrpcHosts("http://localhost:5001"));
    // OR
    cfg.AddAzureServiceBus(config => config.ConnectionString("..."));
    // OR
    cfg.AddSqs(sqs => sqs.Region(RegionEndpoint.USEast1));
});
```

## Key Features

### Automatic Service Discovery

FxMap automatically routes requests to the correct service based on the distributed keys in your entity configs and profiles.

### Request Batching

Multiple requests for the same entity type are automatically batched into a single transport call for optimal performance.

### Intelligent Caching

Built-in caching prevents duplicate requests within the same operation, reducing network overhead.

### Error Handling & Retry

Configurable retry policies and circuit breakers ensure resilient communication between services.

## Choose Your Transport

Select a transport that fits your architecture. Each transport has its own strengths for different use cases.

[RabbitMQ](Transports-RabbitMQ)[NATS](Transports-NATS)[Kafka](Transports-Kafka)[gRPC](Transports-gRPC)[Azure Service Bus](Transports-Azure-Service-Bus)[AWS SQS](Transports-AWS-SQS)

[

Previous

MongoDB

](Data-Providers-MongoDB)[

Next

RabbitMQ

](Transports-RabbitMQ)

Last updated October 9, 2026

---
_Source: https://fxmapper.net/docs/transports/ — the website is always the most up to date version._
