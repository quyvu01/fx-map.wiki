# Retry Policy

Configure retry policies to make your FxMap operations resilient against transient failures and network issues.

## Why Use Retry Policies?

In distributed systems, transient failures are inevitable. Retry policies help your application automatically recover from temporary issues without failing the entire operation.

### Resilience

Automatically recover from temporary network issues and service disruptions

### Reliability

Improve success rates by handling transient failures gracefully

### Availability

Keep your application running smoothly during temporary outages

## Basic Retry Configuration

Configure retry policy using the `SetRetryPolicy` method.

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddProfilesFromAssemblyContaining<SomeProfileAssemblyMarker>();
 
    // Configure retry policy
    cfg.SetRetryPolicy(
        maxRetryCount: 3,
        retryDelayProvider: retryAttempt => TimeSpan.FromSeconds(2),
        onRetry: (exception, timeSpan) =>
        {
            // Log retry attempts
            logger.LogWarning(exception, 'Retry attempt');
        }
    );
});
```

## SetRetryPolicy Parameters

1

### maxRetryCount

The maximum number of retry attempts before giving up.

```plaintext
// Retry up to 3 times
maxRetryCount: 3
 
// No retries (fail immediately)
maxRetryCount: 0
 
// Very aggressive retrying
maxRetryCount: 10
```

2

### retryDelayProvider

A function that determines how long to wait before each retry attempt.

```plaintext
// Fixed delay: always wait 2 seconds
retryDelayProvider: retryAttempt => TimeSpan.FromSeconds(2)
 
// Linear backoff: 1s, 2s, 3s, 4s...
retryDelayProvider: retryAttempt => TimeSpan.FromSeconds(retryAttempt)
 
// Exponential backoff: 2s, 4s, 8s, 16s...
retryDelayProvider: retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt))
 
// Custom calculation
retryDelayProvider: retryAttempt => TimeSpan.FromMilliseconds(retryAttempt * 500)
```

3

### onRetry (Optional)

A callback invoked whenever a retry occurs. Useful for logging and monitoring.

```csharp
// Log to console
onRetry: (exception, timeSpan) =>
{
    Console.WriteLine($"Retry after {timeSpan}: {exception.Message}");
}
 
// Log using ILogger
onRetry: (exception, timeSpan) =>
{
    _logger.LogWarning(exception, "Retrying operation after {Delay}", timeSpan);
}
 
// Send metrics
onRetry: (exception, timeSpan) =>
{
    metrics.IncrementRetryCount();
    _logger.LogWarning("Retry attempt due to: {Error}", exception.Message);
}
```

## Retry Strategies

Different scenarios call for different retry strategies:

### Fixed Delay Strategy

Wait a constant amount of time between each retry. Simple and predictable.

```csharp
cfg.SetRetryPolicy(
    maxRetryCount: 3,
    retryDelayProvider: retryAttempt => TimeSpan.FromSeconds(2),
    onRetry: (e, ts) => Console.WriteLine($"Fixed delay retry: {ts}")
);
 
// Retry pattern: 2s → 2s → 2s
```

**Best for:** Fast-recovering services, rate-limited APIs with fixed windows

### Linear Backoff Strategy

Increase the delay linearly with each retry attempt.

```csharp
cfg.SetRetryPolicy(
    maxRetryCount: 5,
    retryDelayProvider: retryAttempt => TimeSpan.FromSeconds(retryAttempt),
    onRetry: (e, ts) => Console.WriteLine($"Linear backoff: {ts}")
);
 
// Retry pattern: 1s → 2s → 3s → 4s → 5s
```

**Best for:** Moderate load scenarios, services with variable recovery times

### Exponential Backoff Strategy

Double the delay with each retry. Recommended for most scenarios.

```csharp
cfg.SetRetryPolicy(
    maxRetryCount: 3,
    retryDelayProvider: retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)),
    onRetry: (e, ts) => Console.WriteLine($"Exponential backoff: {ts}")
);
 
// Retry pattern: 2s → 4s → 8s
```

**Best for:** High-load scenarios, distributed systems, preventing thundering herd

### Capped Exponential Backoff

Exponential backoff with a maximum delay cap to prevent extremely long waits.

```csharp
cfg.SetRetryPolicy(
    maxRetryCount: 5,
    retryDelayProvider: retryAttempt =>
    {
        var delay = TimeSpan.FromSeconds(Math.Pow(2, retryAttempt));
        var maxDelay = TimeSpan.FromSeconds(30);
        return delay > maxDelay ? maxDelay : delay;
    },
    onRetry: (e, ts) => Console.WriteLine($"Capped backoff: {ts}")
);
 
// Retry pattern: 2s → 4s → 8s → 16s → 30s (capped)
```

**Best for:** Long-running operations, preventing excessive delays

## Production-Ready Example

Here's a production-ready retry configuration with logging:

```csharp
using Microsoft.Extensions.Logging;
 
var builder = WebApplication.CreateBuilder(args);
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddProfilesFromAssemblyContaining<SomeProfileAssemblyMarker>();
 
    // Production-ready retry policy
    cfg.SetRetryPolicy(
        maxRetryCount: 3,
        retryDelayProvider: retryAttempt =>
        {
            // Exponential backoff with jitter to prevent thundering herd
            var baseDelay = Math.Pow(2, retryAttempt);
            var jitter = Random.Shared.NextDouble() * 0.5; // 0-50% jitter
            var totalSeconds = baseDelay * (1 + jitter);
            return TimeSpan.FromSeconds(totalSeconds);
        },
        onRetry: (exception, timeSpan) =>
        {
            var logger = builder.Services
                .BuildServiceProvider()
                .GetRequiredService<ILogger<Program>>();
 
            logger.LogWarning(
                exception,
                "FxMap operation failed. Retrying after {Delay}. Error: {Message}",
                timeSpan,
                exception.Message
            );
        }
    );
})
.AddEntityFrameworkCore(options => options.AddDbContexts(typeof(TestDbContext), typeof(OtherDbContext)...)});
.AddRabbitMq(config => { ... });
```

## Default Behavior

### No Retries by Default

If you don't call `SetRetryPolicy`, FxMap will not retry failed operations. Operations will fail immediately on the first error.

## What Operations Are Retried?

The retry policy applies to these FxMap operations:

**Database queries** - Fetching data from EF Core or MongoDB

**Transport requests** - Communication via RabbitMQ, NATS, gRPC, etc.

**Handler execution** - Custom handler request processing

### Best Practices

-   Use exponential backoff for production systems to prevent overwhelming services
-   Add jitter to prevent thundering herd problems in distributed systems
-   Set reasonable maxRetryCount (3-5 is typical) to avoid excessive delays
-   Always implement the onRetry callback for monitoring and alerting
-   Consider circuit breaker patterns for long-term failures
-   Test your retry logic to ensure it behaves as expected

### Common Pitfalls

-   Too many retries can cause cascading failures and slow response times
-   Fixed delays can create synchronized retry storms across services
-   Retrying non-idempotent operations can cause data inconsistencies
-   Not logging retries makes it difficult to diagnose intermittent issues

## Next: Supervisor

Learn how to configure automatic failure recovery with the Supervisor pattern.

[Supervisor](Configuration-Supervisor)

[

Previous

Error Handling

](Configuration-Error-Handling)[

Next

Supervisor

](Configuration-Supervisor)

Last updated October 9, 2026

---
_Source: https://fxmapper.net/docs/configuration/retry-policy/ — the website is always the most up to date version._
