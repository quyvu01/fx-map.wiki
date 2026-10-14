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

## Configuration

`AddKafka` takes the address of the brokers, and optionally TLS settings and the number of partitions and the replication factor of the topics FxMap creates. The same call is used on the service that needs data and on the service that owns it:

### Basic Configuration

```csharp
using FxMap;
using FxMap.Kafka;
 
var builder = WebApplication.CreateBuilder(args);
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddProfilesFromAssemblyContaining<SomeProfileAssemblyMarker>();
    cfg.AddKafka(c => c.Host("localhost:9092"));
});
 
var app = builder.Build();
app.Run();
```

### Several Brokers

The host is handed to Kafka as its bootstrap servers, so a list of brokers separated by commas works:

```csharp
cfg.AddKafka(c => c.Host("kafka1.example.com:9092,kafka2.example.com:9092,kafka3.example.com:9092"));
```

### TLS

`Ssl(...)` sets the TLS options of the connection. They are the SSL settings of the Kafka client: `SslCaLocation`, `SslCertificateLocation`, `SslKeyLocation`, `SslKeyPassword` and the others of `KafkaSslOptions`.

```csharp
cfg.AddKafka(c =>
{
    c.Host("kafka.example.com:9093");
    c.Ssl(o =>
    {
        o.SslCaLocation = "/certs/ca.pem";
        o.SslCertificateLocation = "/certs/client.pem";
        o.SslKeyLocation = "/certs/client.key";
        o.SslKeyPassword = builder.Configuration["Kafka:KeyPassword"];
    });
});
```

A process shares one Kafka producer between its client and its server.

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
    cfg.AddKafka(c => c.Host("localhost:9092"));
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
    cfg.AddKafka(c => c.Host("localhost:9092"));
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

## Partitions and Replication

Since 4.1.5 you can set the number of partitions and the replication factor of the topics that FxMap creates. Both were fixed at 1 before, which does not fit a cluster of several brokers or several instances of a service.

```csharp
cfg.AddKafka(c =>
{
    c.Host("localhost:9092");
    c.Partitions(6);          // partitions of the request topic of each distributed key (default 1)
    c.ReplicationFactor(3);   // replication factor of the topics FxMap creates (default 1)
});
```

-   The requests are spread over the partitions, and the instances of a service share them as one consumer group. An instance gets whole partitions, so a topic needs at least as many partitions as the instances that should work at the same time.
-   The values apply only when FxMap **creates** a topic. A topic that exists is not changed: increase its partitions with the tools of Kafka.
-   The reply topic of a client is read by one consumer, so it keeps one partition.
-   A cluster that has to survive the loss of a broker needs a replication factor of 3, and it cannot be higher than the number of brokers.
-   The default stays 1, so nothing changes unless you set the values.

### Topics

Requests go to the topic `fxmap-request-topic-{distributed key full name}` (in lower case), which FxMap creates for you. Each application listens for responses on `fxmap-response-topic-[application.friendly.name]`. Do not use these topics for anything else.

### Performance Tips

-   Use as many partitions as the instances of a service that should work at the same time
-   Requests are batched per distributed key, so a hundred objects make one request
-   Monitor consumer lag and adjust the number of consumer instances

### Important Notes

-   Ensure Kafka brokers are running and accessible from all services
-   Use the same bootstrap servers configuration across all services
-   All services must have matching FxMap package versions
-   Set the replication factor (usually 3) in a cluster, so the topics survive the loss of a broker
-   Monitor disk space as Kafka persists all messages
-   Consider topic retention policies based on your data requirements

---
_Source: https://fxmapper.net/docs/transports/kafka/ — the website is always the most up to date version._
