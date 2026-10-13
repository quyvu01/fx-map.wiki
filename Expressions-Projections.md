# Projections

Select and transform specific properties using projection syntax with aliases and computed expressions.

## Projection Types

### Regular Projection (from collection)

```plaintext
Orders.{Id, Status, Total}
Orders.{Id, Customer.Name, OrderDate}
```

### Root Projection (from root object, no source)

```plaintext
{Id, Name, Email}
{Id, Country.Name, Status}
```

## Aliases

Rename output properties using the `as` keyword:

```plaintext
{Id, Country.Name as CountryName, Status as OrderStatus}
Orders.{Id, Total as Amount, Customer.Name as Buyer}
```

## Functions in Projection

```plaintext
Orders.{Id, Total:round(2) as RoundedTotal, Name:upper}
{CreatedAt:format('yyyy-MM-dd') as Date, Name:trim as CleanName}
```

## Computed Expressions

Computed expressions require parentheses `()` and an alias:

```plaintext
{(Nickname ?? Name) as DisplayName}
{(Status = 'Done' ? 'Yes' : 'No') as IsDone}
{(Total:multiply(1.1)) as TotalWithTax}
Orders.{Id, (Items:count > 5 ? 'Large' : 'Small') as Size}
```

## Usage Example

```csharp
// DTOs
public class UserSummaryDto
{
    public string Id { get; set; }
    public string DisplayName { get; set; }
    public string Location { get; set; }
    public string Status { get; set; }
    public int TotalOrders { get; set; }
}
 
public class OrderSummaryDto
{
    public string Id { get; set; }
    public decimal Amount { get; set; }
    public string Buyer { get; set; }
    public string Size { get; set; }
}
 
public class UserProfileResponse
{
    public string UserId { get; set; }
    public UserSummaryDto Summary { get; set; }
    public List<OrderSummaryDto> RecentOrders { get; set; }
}
 
public class UserProfileResponseProfile : ProfileOf<UserProfileResponse>
{
    protected override void Configure()
    {
        UseDistributedKey<UserDistributedKey>()
            .Of(x => x.UserId)
            .For(x => x.Summary, @"{
                Id,
                (Nickname ?? Name) as DisplayName,
                (Address?.City ?? 'Unknown') as Location,
                (IsActive = true ? 'Active' : 'Inactive') as Status,
                Orders:count as TotalOrders
            }")
            .For(x => x.RecentOrders, @"Orders(Status = 'Done')[0 10 desc OrderDate].{
                Id,
                Total:round(2) as Amount,
                Customer.Name as Buyer,
                (Items:count > 5 ? 'Large' : 'Small') as Size
            }");
    }
}
```

## Complex Projection Example

```plaintext
# Complex projection combining multiple features
Orders(Status = 'Done')[0 10 desc OrderDate].{
    Id,
    OrderDate:format('yyyy-MM-dd') as Date,
    Total:round(2) as Amount,
    Customer.Name as Buyer,
    (Items:count > 5 ? 'Bulk' : 'Standard') as OrderType,
    (Total > 500 ? 'High Value' : 'Regular') as ValueTier
}
 
# Root projection with multiple computed expressions
{
    Id,
    (Nickname ?? FirstName ?? 'Anonymous') as DisplayName,
    (Address?.City ?? Address?.Country ?? 'Unknown') as Location,
    (IsActive ? 'Active' : 'Inactive') as Status,
    Orders:count as TotalOrders,
    Orders(Status = 'Done'):sum(Total) as TotalSpent
}
```

## Important Rules

-   Simple properties can be used directly: `{Id, Name}`
-   Nested properties use dot notation: `{Country.Name}`
-   Use `as` for aliases: `{Name as FullName}`
-   Computed expressions need parentheses + alias: `{(A ?? B) as Value}`
-   Functions can be used with or without alias: `{Name:upper}` or `{Name:upper as UpperName}`

## Next: Coalesce & Ternary

Learn about null-coalescing and conditional expressions.

[Coalesce & Ternary](Expressions-Coalesce-and-Ternary)

[

Previous

Aggregations

](Expressions-Aggregations)[

Next

Coalesce & Ternary

](Expressions-Coalesce-and-Ternary)

Last updated October 9, 2026

---
_Source: https://fxmapper.net/docs/expressions/object-mapping/ — the website is always the most up to date version._
