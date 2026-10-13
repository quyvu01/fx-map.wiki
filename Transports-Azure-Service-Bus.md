# Azure Service Bus Transport

Enterprise-grade cloud messaging service with advanced features for reliable and scalable distributed data mapping.

## Installation

```bash
dotnet add package FxMap.AzureServiceBus
```

Or via Package Manager Console:

```powershell
Install-Package FxMap.Azure.ServiceBus
```

## Client Configuration

Configure Azure Service Bus transport in your client application to fetch data from remote services:

### Basic Configuration

```csharp
using FxMap;
using FxMap.AzureServiceBus;
 
var builder = WebApplication.CreateBuilder(args);
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddAzureServiceBus(config =>
        config.ConnectionString("your-connection-string"));
});
 
var app = builder.Build();
app.Run();
```

### Configuration from App Settings

```csharp
// appsettings.json
{
  "AzureServiceBus": {
    "ConnectionString": "Endpoint=sb://your-namespace.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=your-key"
  }
}
 
// Program.cs
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddAzureServiceBus(config =>
        config.ConnectionString(
            builder.Configuration["AzureServiceBus:ConnectionString"]));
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
    cfg.AddAzureServiceBus(config =>
        config.ConnectionString(builder.Configuration["AzureServiceBus:ConnectionString"]));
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

### 2\. Client-Side Usage (Order Service)

```csharp
// Program.cs for Order Service (Client)
var builder = WebApplication.CreateBuilder(args);
 
builder.Services.AddDbContext<OrderDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
 
builder.Services.AddControllers();
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddAzureServiceBus(config =>
        config.ConnectionString(builder.Configuration["AzureServiceBus:ConnectionString"]));
});
 
var app = builder.Build();
app.MapControllers();
app.Run();
 
// DTO
public class OrderResponse
{
    public string Id { get; set; }
    public string UserId { get; set; }
    public decimal Amount { get; set; }
    public UserDto User { get; set; }
}
 
public class UserDto
{
    public string Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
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
 
        // FxMap automatically fetches User data via Azure Service Bus
        await _mapper.MapDataAsync(response);
 
        return Ok(response);
    }
}
```

### 3\. Service-Side Implementation (User Service)

```csharp
// Program.cs for User Service (Server)
var builder = WebApplication.CreateBuilder(args);
 
builder.Services.AddDbContext<UserDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
 
builder.Services.AddScoped<IDistributedMapper, UserService>();
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddAzureServiceBus(config =>
        config.ConnectionString(builder.Configuration["AzureServiceBus:ConnectionString"]));
});
 
var app = builder.Build();
app.Run();
 
// User service implementation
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
            "Handling Azure Service Bus mapping request for {Count} user IDs",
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
```

## Key Advantages

### Enterprise-Grade Reliability

Built-in redundancy, automatic failover, and geo-disaster recovery for mission-critical applications.

### Advanced Security

Azure AD integration, managed identities, encryption at rest and in transit, and role-based access control.

### Fully Managed Service

No infrastructure to manage. Azure handles patching, scaling, and availability automatically.

### Message Sessions

Support for first-in-first-out (FIFO) ordering and stateful processing with message sessions.

### Dead-Letter Queue

Automatic handling of failed messages with built-in dead-letter queues for troubleshooting.

### Azure Integration

Seamless integration with Azure Monitor, Application Insights, and other Azure services.

## Advanced Features

### Message Time-To-Live (TTL)

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddAzureServiceBus(config =>
    {
        config.ConnectionString(builder.Configuration["AzureServiceBus:ConnectionString"]);
        config.MessageTimeToLive(TimeSpan.FromMinutes(10));
    });
});
```

### Duplicate Detection

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddAzureServiceBus(config =>
    {
        config.ConnectionString(builder.Configuration["AzureServiceBus:ConnectionString"]);
        config.EnableDuplicateDetection(true);
        config.DuplicateDetectionHistoryTimeWindow(TimeSpan.FromMinutes(10));
    });
});
```

### Prefetch and Batch Processing

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddAzureServiceBus(config =>
    {
        config.ConnectionString(builder.Configuration["AzureServiceBus:ConnectionString"]);
        config.PrefetchCount(100); // Prefetch messages for performance
        config.MaxConcurrentCalls(10); // Process multiple messages concurrently
    });
});
```

### Session-Based Processing

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddAzureServiceBus(config =>
    {
        config.ConnectionString(builder.Configuration["AzureServiceBus:ConnectionString"]);
        config.EnableSessions(true); // Enable session support
        config.MaxConcurrentSessions(5);
        config.SessionIdleTimeout(TimeSpan.FromMinutes(5));
    });
});
```

### Security Best Practices

-   Use Managed Identity instead of connection strings when possible
-   Store connection strings in Azure Key Vault, not in configuration files
-   Use Azure Private Link for network isolation
-   Enable diagnostic logging for security auditing
-   Implement least-privilege access with Azure RBAC
-   Enable encryption at rest for sensitive data

### Important Notes

-   Ensure Azure Service Bus namespace is accessible from all services
-   Use the same connection string or managed identity across all services
-   All services must have matching FxMap package versions
-   Monitor queue depths and dead-letter queues regularly
-   Configure appropriate pricing tier based on throughput requirements
-   Consider geo-redundancy for mission-critical applications
-   Test failover scenarios in production-like environments

## Monitoring and Diagnostics

```csharp
// Enable Application Insights integration
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddAzureServiceBus(config =>
    {
        config.ConnectionString(builder.Configuration["AzureServiceBus:ConnectionString"]);
        config.EnableDiagnostics(true);
        config.ApplicationInsightsConnectionString(
            builder.Configuration["ApplicationInsights:ConnectionString"]);
    });
});
 
// Configure Azure Monitor alerts for:
// - Queue depth exceeding threshold
// - Dead-letter queue messages
// - Failed message processing
// - High latency
// - Throttling events
```

## Next: Explore Other Transports

Check out other transport options that might better suit your architecture needs.

[RabbitMQ](Transports-RabbitMQ)[NATS](Transports-NATS)[Kafka](Transports-Kafka)[gRPC](Transports-gRPC)

[

Previous

gRPC

](Transports-gRPC)[

Next

AWS SQS

](Transports-AWS-SQS)

Last updated October 9, 2026

---
_Source: https://fxmapper.net/docs/transports/azure-servicebus/ — the website is always the most up to date version._
