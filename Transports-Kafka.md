# Apache Kafka Transport

Distributed event streaming platform for high-throughput, fault-tolerant data mapping across microservices.

## Installation

```bash
dotnet add package FxMap.Kafka
```

Or via Package Manager Console:

```powershell
Install-Package FxMap.Kafka
```

## Client Configuration

Configure Kafka transport in your client application to fetch data from remote services:

### Basic Configuration

```csharp
using FxMap;
using FxMap.Kafka;
 
var builder = WebApplication.CreateBuilder(args);
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config => config.BootstrapServers("localhost:9092"));
});
 
var app = builder.Build();
app.Run();
```

### Multiple Kafka Brokers

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config => config.BootstrapServers(
        "kafka1.example.com:9092,kafka2.example.com:9092,kafka3.example.com:9092"
    ));
});
```

### SASL/SSL Authentication

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config =>
    {
        config.BootstrapServers("kafka.example.com:9093");
        config.SecurityProtocol(SecurityProtocol.SaslSsl);
        config.SaslMechanism(SaslMechanism.Plain);
        config.SaslUsername(builder.Configuration["Kafka:Username"]);
        config.SaslPassword(builder.Configuration["Kafka:Password"]);
    });
});
```

### Production Configuration

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config =>
    {
        config.BootstrapServers(builder.Configuration["Kafka:BootstrapServers"]);
        config.ClientId("order-service");
        config.SecurityProtocol(SecurityProtocol.SaslSsl);
        config.SaslMechanism(SaslMechanism.Plain);
        config.SaslUsername(builder.Configuration["Kafka:Username"]);
        config.SaslPassword(builder.Configuration["Kafka:Password"]);
        config.EnableIdempotence(true);
        config.Acks(Acks.All);
    });
});
```

## Service Implementation

On the service side, implement `IDistributedMapper` to handle incoming mapping requests:

```csharp
using FxMap;
using Microsoft.EntityFrameworkCore;
 
public class UserService : IDistributedMapper
{
    private readonly ApplicationDbContext _dbContext;
 
    public UserService(ApplicationDbContext dbContext)
    {
        _dbContext = dbContext;
    }
 
    public async Task<List<Dictionary<string, object?>>> HandleMappingRequest(
        DataMappingRequest request)
    {
        // request.Ids contains the list of IDs to fetch
        // request.Expression contains the fields to return
 
        var users = await _dbContext.Users
            .Where(u => request.Ids.Contains(u.Id))
            .ToListAsync();
 
        // Map to dictionary format
        return users.Select(u => new Dictionary<string, object?>
        {
            ["Id"] = u.Id,
            ["Name"] = u.Name,
            ["Email"] = u.Email
        }).ToList();
    }
}
 
// Register in Program.cs
builder.Services.AddScoped<IDistributedMapper, UserService>();
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config => config.BootstrapServers("localhost:9092"));
});
```

## Complete Example

### 1\. Define Distributed Key & Entity Config

```csharp
// Distributed key (shared contract)
public sealed class UserDistributedKey : IDistributedKey;
 
// Entity config on the data-provider side
public class UserConfig : EntityConfigureOf<User>
{
    protected override void Configure()
    {
        Id(x => x.Id);
        DefaultProperty(x => x.Name);
        UseDistributedKey<UserDistributedKey>();
    }
}
```

### 2\. Client-Side Usage

```csharp
// DTO
public class OrderResponse
{
    public string Id { get; set; }
    public string UserId { get; set; }
    public decimal Amount { get; set; }
    public UserDto User { get; set; }
}
 
// Profile
public class OrderResponseProfile : ProfileOf<OrderResponse>
{
    protected override void Configure()
    {
        UseDistributedKey<UserDistributedKey>()
            .Of(x => x.UserId)
            .For(x => x.User, "{ Id, Name, Email }");
    }
}
 
public class UserDto
{
    public string Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
}
 
// Controller
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IDistributedMapper _mapper;
    private readonly OrderDbContext _dbContext;
 
    public OrdersController(IDistributedMapper mapper, OrderDbContext dbContext)
    {
        _mapper = mapper;
        _dbContext = dbContext;
    }
 
    [HttpGet("{id}")]
    public async Task<ActionResult<OrderResponse>> GetOrder(string id)
    {
        var order = await _dbContext.Orders.FindAsync(id);
        if (order == null) return NotFound();
 
        var response = new OrderResponse
        {
            Id = order.Id,
            UserId = order.UserId,
            Amount = order.Amount
        };
 
        // FxMap automatically fetches User data via Kafka
        await _mapper.MapDataAsync(response);
 
        return Ok(response);
    }
}
```

### 3\. Service-Side Implementation

```csharp
// User service that handles Kafka requests
public class UserService : IDistributedMapper
{
    private readonly UserDbContext _dbContext;
    private readonly ILogger<UserService> _logger;
 
    public UserService(UserDbContext dbContext, ILogger<UserService> logger)
    {
        _dbContext = dbContext;
        _logger = logger;
    }
 
    public async Task<List<Dictionary<string, object?>>> HandleMappingRequest(
        DataMappingRequest request)
    {
        _logger.LogInformation(
            "Handling mapping request for {Count} user IDs",
            request.Ids.Count);
 
        var users = await _dbContext.Users
            .Where(u => request.Ids.Contains(u.Id))
            .ToListAsync();
 
        return users.Select(u => new Dictionary<string, object?>
        {
            ["Id"] = u.Id,
            ["Name"] = u.Name,
            ["Email"] = u.Email
        }).ToList();
    }
}
 
// Program.cs for User service
var builder = WebApplication.CreateBuilder(args);
 
builder.Services.AddDbContext<UserDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
 
builder.Services.AddScoped<IDistributedMapper, UserService>();
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config => config.BootstrapServers("localhost:9092"));
});
 
var app = builder.Build();
app.Run();
```

## Key Advantages

### Massive Throughput

Handle millions of messages per second with horizontal scalability across multiple brokers and partitions.

### Durability and Persistence

All messages are persisted to disk and replicated across brokers for fault tolerance and data safety.

### Event Streaming

Perfect for event-driven architectures with support for event sourcing and stream processing.

### Horizontal Scalability

Scale out by adding more brokers and partitions without downtime or data loss.

### Rich Ecosystem

Extensive tooling including Kafka Streams, Kafka Connect, and third-party integrations.

## Advanced Features

### Consumer Group Configuration

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config =>
    {
        config.BootstrapServers("localhost:9092");
        config.GroupId("order-service-group");
        config.AutoOffsetReset(AutoOffsetReset.Earliest);
    });
});
```

### Performance Tuning

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config =>
    {
        config.BootstrapServers("localhost:9092");
        config.BatchSize(32768); // 32KB batch size
        config.LingerMs(10); // Wait up to 10ms for batching
        config.CompressionType(CompressionType.Snappy);
        config.MaxInFlight(5); // Max unacknowledged requests
    });
});
```

### Partitioning Strategy

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config =>
    {
        config.BootstrapServers("localhost:9092");
        config.PartitionerType(PartitionerType.ConsistentRandom);
        config.NumPartitions(10); // Number of topic partitions
    });
});
```

### Replication and Durability

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddKafka(config =>
    {
        config.BootstrapServers("localhost:9092");
        config.Acks(Acks.All); // Wait for all replicas
        config.EnableIdempotence(true); // Exactly-once semantics
        config.MaxRetries(int.MaxValue);
        config.RetryBackoffMs(100);
    });
});
```

### Performance Tips

-   Use multiple partitions to parallelize message processing across consumers
-   Enable compression (Snappy or LZ4) to reduce network bandwidth
-   Tune batch size and linger time to balance latency vs throughput
-   Monitor consumer lag and adjust the number of consumer instances
-   Use sticky partition assignment for better cache locality

### Important Notes

-   Ensure Kafka brokers are running and accessible from all services
-   Use the same bootstrap servers configuration across all services
-   All services must have matching FxMap package versions
-   Configure appropriate replication factor for production environments
-   Monitor disk space as Kafka persists all messages
-   Consider topic retention policies based on your data requirements

## Next: Explore Other Transports

Check out other transport options that might better suit your architecture needs.

[RabbitMQ](Transports-RabbitMQ)[NATS](Transports-NATS)[gRPC](Transports-gRPC)

[

Previous

NATS

](Transports-NATS)[

Next

gRPC

](Transports-gRPC)

Last updated October 9, 2026

---
_Source: https://fxmapper.net/docs/transports/kafka/ — the website is always the most up to date version._
