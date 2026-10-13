# Coalesce & Ternary

Handle null values and conditional logic with the null-coalescing operator `??` and ternary operator `? :`.

## Null-Coalescing Operator (??)

The null-coalescing operator `??` returns the first non-null value.

### Syntax

```plaintext
A ?? B                                   # A if not null, otherwise B
A ?? B ?? C ?? Default                   # Fallback chain
```

## Coalesce Examples

```plaintext
# Simple fallback
Nickname ?? Name                         # Nickname or Name
 
# With null-safe navigation
Address?.City ?? 'Unknown'               # City or 'Unknown'
 
# Fallback chain
Email ?? AlternateEmail ?? 'no-email@example.com'
 
# Property fallback
PrimaryPhone ?? SecondaryPhone ?? WorkPhone ?? 'N/A'
```

## Coalesce in Projections

When using coalesce in projections, wrap it in parentheses and use an alias:

```plaintext
# In projections (requires parentheses and alias)
{(Nickname ?? Name) as DisplayName}
{(PrimaryPhone ?? SecondaryPhone ?? 'N/A') as Phone}
{(Address?.City ?? Address?.Country ?? 'Unknown') as Location}
```

## Ternary Operator (? :)

The conditional operator `? :` returns different values based on a condition.

### Syntax

```plaintext
Condition ? WhenTrue : WhenFalse
```

## Ternary Examples

```plaintext
# Simple conditions
Status = 'Active' ? 'Yes' : 'No'
Total > 100 ? 'High' : 'Low'
IsVerified = true ? 'Verified' : 'Pending'
 
# With aggregations
Orders:count > 0 ? Orders:sum(Total) : 0
 
# Nested ternary (grading example)
Score >= 90 ? 'A' : Score >= 80 ? 'B' : Score >= 70 ? 'C' : 'F'
```

## Supported Condition Types

-   **Binary Conditions:** `Property = Value`, `Property > Value`, etc.
    
-   **Logical Conditions:** `Cond1 && Cond2`, `Cond1 || Cond2`
    
-   **Boolean Functions:** `Orders:any`, `Orders:any(Status = 'Done')`
    

## Ternary in Projections

When using ternary in projections, wrap it in parentheses and use an alias:

```plaintext
{Id, (Status = 'Active' ? 'Yes' : 'No') as IsActive}
{(Total > 100 ? 'Premium' : 'Standard') as Tier}
{(Orders:any(Status = 'Overdue') ? 'Warning' : 'OK') as Alert}
{(Items:count > 5 ? 'Large' : 'Small') as Size}
```

## Usage Example

```csharp
public class UserProfileResponse
{
    public string UserId { get; set; }
    public string DisplayName { get; set; }
    public string ContactEmail { get; set; }
    public string StatusText { get; set; }
    public string CustomerTier { get; set; }
    public string Grade { get; set; }
    public string AlertStatus { get; set; }
    public UserSummaryDto Summary { get; set; }
}
 
public class UserProfileResponseProfile : ProfileOf<UserProfileResponse>
{
    protected override void Configure()
    {
        UseDistributedKey<UserDistributedKey>()
            .Of(x => x.UserId)
            .For(x => x.DisplayName, "Nickname ?? Name ?? 'Anonymous'")
            .For(x => x.ContactEmail, "Email ?? AlternateEmail ?? 'N/A'")
            .For(x => x.StatusText, "IsActive = true ? 'Active' : 'Inactive'")
            .For(x => x.CustomerTier, "Orders:sum(Total) > 1000 ? 'Premium' : 'Standard'")
            .For(x => x.Grade, "Score >= 90 ? 'A' : Score >= 80 ? 'B' : Score >= 70 ? 'C' : 'F'")
            .For(x => x.AlertStatus, "Orders:any(Status = 'Overdue') ? 'Warning' : 'OK'")
            .For(x => x.Summary, @"{
                Id,
                (Nickname ?? FirstName ?? 'Anonymous') as DisplayName,
                (Address?.City ?? Address?.Country ?? 'Unknown') as Location,
                (IsActive = true ? 'Active' : 'Inactive') as Status,
                Orders:count as TotalOrders
            }");
    }
}
```

## Complex Example

```plaintext
# Root projection with coalesce and ternary
{
    Id,
    (Nickname ?? FirstName ?? 'Anonymous') as DisplayName,
    (Address?.City ?? Address?.Country ?? 'Unknown') as Location,
    (IsActive ? 'Active' : 'Inactive') as Status,
    Orders:count as TotalOrders,
    Orders(Status = 'Done'):sum(Total) as TotalSpent
}
 
# Complex condition
{
    Id,
    (Orders:count > 10 && Orders:sum(Total) > 5000 ? 'VIP' :
     Orders:count > 5 ? 'Regular' : 'New') as CustomerLevel
}
```

## Next: GroupBy

Learn how to group collections by one or more properties with aggregations.

[GroupBy](Expressions-GroupBy)

[

Previous

Projections

](Expressions-Projections)[

Next

GroupBy

](Expressions-GroupBy)

Last updated October 9, 2026

---
_Source: https://fxmapper.net/docs/expressions/coalesce-ternary/ — the website is always the most up to date version._
