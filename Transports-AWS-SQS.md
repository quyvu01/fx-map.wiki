# AWS SQS Transport

Fully managed message queuing service for distributed data mapping with AWS infrastructure.

## Overview

FxMap.Aws.Sqs integrates Amazon SQS with the FxMap framework, enabling efficient data transportation between distributed systems using SQS as the underlying communication layer.

### SQS-Based Communication

Long polling and batch processing for efficient message handling

### Automatic Queue Management

Creates queues following naming pattern: fxmap-{key-namespace}\-{key-type-name}

### Multiple Auth Methods

Supports credentials, IAM roles, and LocalStack for testing

## Installation

```bash
dotnet add package FxMap.Aws.Sqs
```

Or via Package Manager Console:

```powershell
Install-Package FxMap.Aws.Sqs
```

**Supported .NET versions:** 8.0 and 9.0

## Configuration

### Standard AWS Setup with Credentials

Configure AWS SQS transport with explicit credentials:

```csharp
using FxMap;
using FxMap.Aws.Sqs;
using Amazon;
 
var builder = WebApplication.CreateBuilder(args);
 
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddSqs(sqs =>
    {
        sqs.Region(RegionEndpoint.USEast1, credential =>
        {
            credential.AccessKeyId("your-access-key-id");
            credential.SecretAccessKey("your-secret-access-key");
        });
    });
});
 
var app = builder.Build();
app.Run();
```

### IAM Role Authentication (Recommended)

When running on AWS infrastructure (EC2, ECS, Lambda), use IAM roles for automatic credential management:

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddSqs(sqs =>
    {
        // No explicit credentials needed - uses IAM role
        sqs.Region(RegionEndpoint.USEast1);
    });
});
```

### LocalStack for Testing

Use LocalStack to test SQS functionality locally without AWS:

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddSqs(sqs =>
    {
        sqs.Region(RegionEndpoint.USEast1, credential =>
        {
            credential.ServiceUrl("http://localhost:4566");
            credential.AccessKeyId("test");
            credential.SecretAccessKey("test");
        });
    });
});
```

### Using Configuration

```csharp
builder.Services.AddFxMap(cfg =>
{
    cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
    cfg.AddSqs(sqs =>
    {
        var region = RegionEndpoint.GetBySystemName(
            builder.Configuration["AWS:Region"] ?? "us-east-1"
        );
 
        sqs.Region(region, credential =>
        {
            credential.AccessKeyId(builder.Configuration["AWS:AccessKeyId"]);
            credential.SecretAccessKey(builder.Configuration["AWS:SecretAccessKey"]);
        });
    });
});
```

## Queue Naming Convention

FxMap automatically creates and manages SQS queues with a specific naming pattern:

#### Request Queues

`fxmap-{key-namespace}-{key-type-name}`

Built from the namespace and name of the distributed key type, lowercased, with dots turned into dashes. Example for `MyApp.Keys.UserDistributedKey`: `fxmap-myapp-keys-userdistributedkey`

#### Response Queues

`fxmap-response-{machinename}-{guid}`

Example: `fxmap-response-webserver1-a1b2c3d4`

#### Important Note

Avoid creating queues with names matching FxMap's reserved patterns to prevent conflicts with the framework's automated queue management.

## Service Implementation

On the service side, implement `IDistributedMapper` to handle incoming mapping requests:

```csharp
using FxMap;
using FxMap.Aws.Sqs;
using Amazon;
 
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
 
        builder.Services.AddFxMap(cfg =>
        {
            cfg.AddEntitiesFromAssemblyContaining<SomeEntityAssemblyMarker>();
            cfg.AddModelConfigurationsFromNamespaceContaining<User>();
            cfg.AddSqs(sqs =>
            {
                sqs.Region(RegionEndpoint.USEast1);
            });
        });
 
        var app = builder.Build();
        app.Run();
    }
}
```

## Best Practices

#### Use IAM Roles in Production

Prefer IAM role-based authentication over hard-coded credentials for better security

#### Configure Dead Letter Queues

Set up DLQs in AWS console for handling failed messages and debugging

#### Monitor Queue Metrics

Use CloudWatch to monitor queue depth, message age, and processing rates

#### Test with LocalStack

Use LocalStack for local development and testing before deploying to AWS

## Ready for AWS?

Start building distributed data mapping with AWS SQS integration.

[View All Transports](Transports-Overview)

[

Previous

Azure Service Bus

](Transports-Azure-Service-Bus)[

Next

HotChocolate (GraphQL)

](Integrations-HotChocolate-GraphQL)

Last updated October 9, 2026

---
_Source: https://fxmapper.net/docs/transports/aws-sqs/ — the website is always the most up to date version._
