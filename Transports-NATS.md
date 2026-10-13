# NATS Transport

High-performance, cloud-native messaging for distributed data mapping with simplicity at its core.

## Installation

```bash
dotnet add package FxMap.Nats
```

Or via Package Manager Console:

```powershell
Install-Package FxMap.Nats
```

## Client Configuration

Configure NATS transport in your client application to fetch data from remote services:

### Basic Configuration

```csharp
using FxMap;
using FxMap.Nats;
 
var builder = WebApplication.CreateBuilder(args);
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddNats(config => config.Url("nats://localhost:4222"));
});
 
var app = builder.Build();
app.Run();
```

### Configuration with Authentication

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddNats(config =>
    {
        config.Url("nats://localhost:4222");
        config.User("your-username");
        config.Password("your-password");
    });
});
```

### Multiple NATS Servers (Cluster)

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddNats(config =>
    {
        config.Servers(new[]
        {
            "nats://nats1.example.com:4222",
            "nats://nats2.example.com:4222",
            "nats://nats3.example.com:4222"
        });
        config.Token(builder.Configuration["Nats:Token"]);
    });
});
```

### TLS/SSL Configuration

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddNats(config =>
    {
        config.Url("nats://secure.example.com:4222");
        config.UseTls(true);
        config.TlsVerify(true);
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
    cfg.AddNats(config => config.Url("nats://localhost:4222"));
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
 
        // FxMap automatically fetches User data via NATS
        await _mapper.MapDataAsync(response);
 
        return Ok(response);
    }
}
```

### 3\. Service-Side Implementation

```csharp
// User service that handles NATS requests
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
    cfg.AddNats(config => config.Url("nats://localhost:4222"));
});
 
var app = builder.Build();
app.Run();
```

## Key Advantages

### Extreme Performance

NATS delivers millions of messages per second with microsecond latency, making it ideal for high-throughput scenarios.

### Simple and Lightweight

Minimal configuration and small footprint. NATS is easy to deploy and maintain with no external dependencies.

### Cloud-Native Design

Built for modern cloud architectures with automatic clustering, failover, and self-healing capabilities.

### Location Transparency

Services can be anywhere - on-premise, cloud, or edge. NATS handles routing and discovery automatically.

### Small Memory Footprint

NATS server uses minimal memory and CPU, making it cost-effective even at massive scale.

## Advanced Features

### Request Timeout Configuration

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddNats(config =>
    {
        config.Url("nats://localhost:4222");
        config.RequestTimeout(TimeSpan.FromSeconds(30));
    });
});
```

### Connection Options

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddNats(config =>
    {
        config.Url("nats://localhost:4222");
        config.Name("OrderService"); // Connection name for monitoring
        config.MaxReconnect(10);
        config.ReconnectWait(TimeSpan.FromSeconds(2));
        config.PingInterval(TimeSpan.FromSeconds(120));
    });
});
```

### JetStream Support

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddNats(config =>
    {
        config.Url("nats://localhost:4222");
        config.UseJetStream(true); // Enable JetStream for persistence
        config.StreamName("FxMap.Mappings");
    });
});
```

### Performance Tips

-   Use NATS clustering for high availability and load distribution
-   Enable JetStream only if you need message persistence and replay
-   Consider subject-based addressing for efficient message routing
-   Monitor connection health and adjust reconnect settings based on network reliability

### Important Notes

-   Ensure NATS server is running and accessible from all services
-   Use the same NATS URL configuration across all services
-   All services must have matching FxMap package versions
-   By default, NATS uses at-most-once delivery. Enable JetStream for persistence

## Next: Explore Other Transports

Check out other transport options that might better suit your architecture needs.

[RabbitMQ](Transports-RabbitMQ)[Kafka](Transports-Kafka)[gRPC](Transports-gRPC)

[

Previous

RabbitMQ

](Transports-RabbitMQ)[

Next

Kafka

](Transports-Kafka)

Last updated October 9, 2026

---
_Source: https://fxmapper.net/docs/transports/nats/ — the website is always the most up to date version._
