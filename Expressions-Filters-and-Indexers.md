# Filters & Indexers

Filter collections with conditions and use indexers for pagination and sorting.

## Filters

Filters are applied to collections using parentheses `()` with conditions.

```plaintext
Collection(Condition)
```

## Comparison Operators

| Operator | Syntax | Example |
| --- | --- | --- |
| Equal | `=` | `Status = 'Active'` |
| Not Equal | `!=` | `Status != 'Archived'` |
| Greater Than | `>` | `Total > 100` |
| Less Than | `<` | `Total < 50` |
| Greater or Equal | `>=` | `Score >= 90` |
| Less or Equal | `<=` | `Score <= 80` |
| Contains | `contains` | `Name contains 'John'` |
| Starts With | `startswith` | `Email startswith 'admin'` |
| Ends With | `endswith` | `Email endswith '@example.com'` |

## Logical Operators

| Operator | Alternative Syntax | Example |
| --- | --- | --- |
| AND | `&&`, `and`, `,` | `Status = 'Done' && Total > 100` |
| OR | `||`, `or` | `Status = 'Pending' || Status = 'Waiting'` |

## Filter Examples

```plaintext
# Simple filter
Orders(Status = 'Completed')
 
# AND conditions (all equivalent)
Orders(Status = 'Done' && Total > 100)
Orders(Status = 'Done' and Total > 100)
Orders(Status = 'Done', Total > 100)           # Comma equals AND
 
# OR conditions
Orders(Status = 'Pending' || Status = 'Waiting')
Orders(Status = 'Pending' or Status = 'Waiting')
 
# Complex conditions with parentheses
Orders((Status = 'Done' && Total > 100) || Priority = 'High')
 
# Filter with function in condition
Orders(Items:count > 5)                        # Orders with more than 5 items
Users(Name:lower = 'john')                     # Case-insensitive comparison
```

## Indexers

Indexers allow pagination and sorting on collections using square brackets `[]`.

## Indexer Syntax

### Single Item Selection

```plaintext
[skip asc|desc PropertyName]
```

### Range Selection (Skip + Take)

```plaintext
[skip take asc|desc PropertyName]
```

## Indexer Examples

```plaintext
# First item by OrderDate ascending
Orders[0 asc OrderDate]
 
# Last item by OrderDate descending
Orders[-1 desc OrderDate]
 
# First 10 items sorted by OrderDate
Orders[0 10 asc OrderDate]
 
# Skip 5, take 20 items sorted by Total descending
Orders[5 20 desc Total]
 
# Combining filter and indexer
Orders(Status = 'Done')[0 5 desc Total]        # Top 5 Done orders with highest Total
```

## Usage Example

```csharp
public class UserOrdersResponse
{
    public string UserId { get; set; }
    public List<OrderDto> CompletedOrders { get; set; }
    public List<OrderDto> LargeOrders { get; set; }
    public List<OrderDto> LargeCompletedOrders { get; set; }
    public List<OrderDto> ProcessedOrders { get; set; }
    public List<OrderDto> PhoneOrders { get; set; }
    public OrderDto FirstOrder { get; set; }
    public List<OrderDto> Top5Orders { get; set; }
    public string LargestCompletedOrderNumber { get; set; }
}
 
public class UserOrdersResponseProfile : ProfileOf<UserOrdersResponse>
{
    protected override void Configure()
    {
        UseDistributedKey<UserDistributedKey>()
            .Of(x => x.UserId)
            .For(x => x.CompletedOrders, "Orders(Status = 'Done')")
            .For(x => x.LargeOrders, "Orders(Total > 100)")
            .For(x => x.LargeCompletedOrders, "Orders(Status = 'Done' && Total > 100)")
            .For(x => x.ProcessedOrders, "Orders(Status = 'Done' || Status = 'Shipped')")
            .For(x => x.PhoneOrders, "Orders(ProductName contains 'Phone')")
            .For(x => x.FirstOrder, "Orders[0 asc OrderDate]")
            .For(x => x.Top5Orders, "Orders[0 5 desc Total]")
            .For(x => x.LargestCompletedOrderNumber, "Orders(Status = 'Done')[0 desc Total].OrderNumber");
    }
}
```

### Important Notes

-   Comma `,` in filter equals `&&` (AND)
-   With EF Core, filters and indexers translate to efficient SQL WHERE and ORDER BY clauses
-   If array is null or empty, returns null for single-element access or empty list for array mapping

## Next: Functions

Learn about string, date/time, math, and collection functions.

[Functions](Expressions-Functions)

[

Previous

Property Access

](Expressions-Property-Access)[

Next

Functions

](Expressions-Functions)

Last updated October 9, 2026

---
_Source: https://fxmapper.net/docs/expressions/array-mapping/ — the website is always the most up to date version._
