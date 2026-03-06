Domain-Driven Design (DDD) is a software design approach that focuses on understanding and modeling a domain (business problem) to create software that closely aligns with business needs. A C# project to explain DDD typically involves the following concepts:

1. **Domain Layer**: Contains the business logic and domain models.
2. **Application Layer**: Coordinates tasks and delegates to the domain layer.
3. **Infrastructure Layer**: Handles technical concerns like database access, messaging, etc.
4. **UI Layer**: Provides user interaction.

Absolutely — here’s a practical **Domain-Driven Design (DDD) example in C#** using a simple **Order Management** domain.

I’ll keep it focused on the main DDD building blocks:

* **Entity**
* **Value Object**
* **Aggregate Root**
* **Repository**
* **Domain Service**
* **Domain Events** (light example)

---

# 1. Domain idea

Let’s model an **Order** domain:

* A customer places an order
* An order has multiple items
* Each item has product, quantity, and price
* The order can be confirmed only if it has at least one item
* Total amount is calculated from order items

In DDD terms:

* **Order** = Aggregate Root
* **OrderItem** = Entity inside the aggregate
* **Money** = Value Object
* **IOrderRepository** = Repository abstraction
* **OrderService** = Application/domain orchestration

---

# 2. Folder structure

A typical DDD-style structure might look like this:

```text
/MyProject
  /Domain
    /Orders
      Order.cs
      OrderItem.cs
      OrderId.cs
      Money.cs
      IOrderRepository.cs
      OrderConfirmedEvent.cs
  /Application
    /Orders
      CreateOrderCommand.cs
      OrderService.cs
  /Infrastructure
    /Persistence
      InMemoryOrderRepository.cs
```

---

# 3. Value Object example

A **Value Object** has no identity. It is defined by its values.

## Money.cs

```csharp
namespace MyProject.Domain.Orders;

public sealed record Money(decimal Amount, string Currency)
{
    public static Money Zero(string currency) => new(0, currency);

    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new InvalidOperationException("Cannot add money with different currencies.");

        return new Money(Amount + other.Amount, Currency);
    }

    public Money Multiply(int quantity)
    {
        if (quantity < 0)
            throw new ArgumentOutOfRangeException(nameof(quantity));

        return new Money(Amount * quantity, Currency);
    }
}
```

Why this is DDD:

* `Money` is immutable
* Equality is based on values
* It contains domain behavior (`Add`, `Multiply`)

---

# 4. Entity and Aggregate Root

## OrderId.cs

```csharp
namespace MyProject.Domain.Orders;

public sealed record OrderId(Guid Value)
{
    public static OrderId New() => new(Guid.NewGuid());

    public override string ToString() => Value.ToString();
}
```

---

## OrderItem.cs

```csharp
namespace MyProject.Domain.Orders;

public class OrderItem
{
    public Guid Id { get; private set; }
    public string ProductName { get; private set; }
    public int Quantity { get; private set; }
    public Money UnitPrice { get; private set; }

    public Money LineTotal => UnitPrice.Multiply(Quantity);

    private OrderItem() { } // For ORM if needed

    public OrderItem(string productName, int quantity, Money unitPrice)
    {
        if (string.IsNullOrWhiteSpace(productName))
            throw new ArgumentException("Product name is required.", nameof(productName));

        if (quantity <= 0)
            throw new ArgumentOutOfRangeException(nameof(quantity), "Quantity must be greater than zero.");

        if (unitPrice.Amount <= 0)
            throw new ArgumentException("Unit price must be greater than zero.", nameof(unitPrice));

        Id = Guid.NewGuid();
        ProductName = productName;
        Quantity = quantity;
        UnitPrice = unitPrice;
    }

    public void ChangeQuantity(int quantity)
    {
        if (quantity <= 0)
            throw new ArgumentOutOfRangeException(nameof(quantity));

        Quantity = quantity;
    }
}
```

---

## Order.cs

```csharp
namespace MyProject.Domain.Orders;

public class Order
{
    private readonly List<OrderItem> _items = new();

    public OrderId Id { get; private set; }
    public Guid CustomerId { get; private set; }
    public DateTime CreatedAtUtc { get; private set; }
    public bool IsConfirmed { get; private set; }

    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();

    public Money TotalAmount =>
        _items.Aggregate(
            Money.Zero("GBP"),
            (total, item) => total.Add(item.LineTotal));

    private Order() { } // For ORM if needed

    public Order(Guid customerId)
    {
        if (customerId == Guid.Empty)
            throw new ArgumentException("CustomerId cannot be empty.", nameof(customerId));

        Id = OrderId.New();
        CustomerId = customerId;
        CreatedAtUtc = DateTime.UtcNow;
    }

    public void AddItem(string productName, int quantity, Money unitPrice)
    {
        if (IsConfirmed)
            throw new InvalidOperationException("Cannot modify a confirmed order.");

        var existingItem = _items.FirstOrDefault(x => x.ProductName == productName);

        if (existingItem is not null)
        {
            existingItem.ChangeQuantity(existingItem.Quantity + quantity);
            return;
        }

        _items.Add(new OrderItem(productName, quantity, unitPrice));
    }

    public void RemoveItem(Guid orderItemId)
    {
        if (IsConfirmed)
            throw new InvalidOperationException("Cannot modify a confirmed order.");

        var item = _items.FirstOrDefault(x => x.Id == orderItemId);
        if (item is null)
            throw new InvalidOperationException("Order item not found.");

        _items.Remove(item);
    }

    public void Confirm()
    {
        if (!_items.Any())
            throw new InvalidOperationException("Cannot confirm an order with no items.");

        if (IsConfirmed)
            throw new InvalidOperationException("Order is already confirmed.");

        IsConfirmed = true;

        // Domain event could be raised here
        // AddDomainEvent(new OrderConfirmedEvent(Id, CustomerId, TotalAmount));
    }
}
```

Why this is DDD:

* `Order` protects its own invariants
* You do not directly manipulate `OrderItem` list from outside
* Business rules live inside the domain model, not in controllers/services

---

# 5. Repository abstraction

A repository represents collection-like access to aggregates.

## IOrderRepository.cs

```csharp
namespace MyProject.Domain.Orders;

public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(OrderId id, CancellationToken cancellationToken = default);
    Task AddAsync(Order order, CancellationToken cancellationToken = default);
    Task SaveChangesAsync(CancellationToken cancellationToken = default);
}
```

Why this is DDD:

* The **domain** defines the contract
* Infrastructure implements it

---

# 6. Domain Event example

A domain event represents something important that happened in the domain.

## OrderConfirmedEvent.cs

```csharp
namespace MyProject.Domain.Orders;

public sealed record OrderConfirmedEvent(OrderId OrderId, Guid CustomerId, Money TotalAmount);
```

You can publish this after `Confirm()` to notify other parts of the system, like billing or email.

---

# 7. Application service

The application layer coordinates use cases.
It should not contain the core business rules that belong in the domain.

## CreateOrderCommand.cs

```csharp
namespace MyProject.Application.Orders;

public sealed class CreateOrderCommand
{
    public Guid CustomerId { get; set; }
    public List<CreateOrderItemDto> Items { get; set; } = new();
}

public sealed class CreateOrderItemDto
{
    public string ProductName { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public string Currency { get; set; } = "GBP";
}
```

---

## OrderService.cs

```csharp
using MyProject.Domain.Orders;

namespace MyProject.Application.Orders;

public class OrderService
{
    private readonly IOrderRepository _orderRepository;

    public OrderService(IOrderRepository orderRepository)
    {
        _orderRepository = orderRepository;
    }

    public async Task<OrderId> CreateOrderAsync(CreateOrderCommand command, CancellationToken cancellationToken = default)
    {
        var order = new Order(command.CustomerId);

        foreach (var item in command.Items)
        {
            var money = new Money(item.UnitPrice, item.Currency);
            order.AddItem(item.ProductName, item.Quantity, money);
        }

        await _orderRepository.AddAsync(order, cancellationToken);
        await _orderRepository.SaveChangesAsync(cancellationToken);

        return order.Id;
    }

    public async Task ConfirmOrderAsync(Guid orderId, CancellationToken cancellationToken = default)
    {
        var order = await _orderRepository.GetByIdAsync(new OrderId(orderId), cancellationToken);

        if (order is null)
            throw new InvalidOperationException("Order not found.");

        order.Confirm();

        await _orderRepository.SaveChangesAsync(cancellationToken);
    }
}
```

---

# 8. Infrastructure implementation

Here’s a simple in-memory repository.

## InMemoryOrderRepository.cs

```csharp
using MyProject.Domain.Orders;

namespace MyProject.Infrastructure.Persistence;

public class InMemoryOrderRepository : IOrderRepository
{
    private readonly List<Order> _orders = new();

    public Task<Order?> GetByIdAsync(OrderId id, CancellationToken cancellationToken = default)
    {
        var order = _orders.FirstOrDefault(x => x.Id == id);
        return Task.FromResult(order);
    }

    public Task AddAsync(Order order, CancellationToken cancellationToken = default)
    {
        _orders.Add(order);
        return Task.CompletedTask;
    }

    public Task SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        return Task.CompletedTask;
    }
}
```

In a real application, this would usually be implemented with **EF Core**.

---

# 9. Example usage

## Program.cs

```csharp
using MyProject.Application.Orders;
using MyProject.Infrastructure.Persistence;

var repository = new InMemoryOrderRepository();
var orderService = new OrderService(repository);

var command = new CreateOrderCommand
{
    CustomerId = Guid.NewGuid(),
    Items =
    {
        new CreateOrderItemDto
        {
            ProductName = "Laptop",
            Quantity = 1,
            UnitPrice = 1200,
            Currency = "GBP"
        },
        new CreateOrderItemDto
        {
            ProductName = "Mouse",
            Quantity = 2,
            UnitPrice = 25,
            Currency = "GBP"
        }
    }
};

var orderId = await orderService.CreateOrderAsync(command);

Console.WriteLine($"Order created: {orderId}");

await orderService.ConfirmOrderAsync(orderId.Value);

Console.WriteLine("Order confirmed.");
```

---

# 10. Why this is a DDD example

This is DDD because:

### Entity

`OrderItem` has identity (`Id`) and changes over time.

### Value Object

`Money` is immutable and compared by value.

### Aggregate Root

`Order` is the root. All changes to items go through `Order`.

### Invariants

Rules are enforced inside the domain:

* cannot confirm empty order
* cannot modify confirmed order
* quantity must be greater than zero

### Repository

`IOrderRepository` abstracts persistence.

### Application Layer

`OrderService` coordinates the use case but does not own business rules.

---

# 11. Common mistake vs DDD approach

## Anemic model (not ideal DDD)

```csharp
public class Order
{
    public Guid Id { get; set; }
    public List<OrderItem> Items { get; set; } = new();
    public bool IsConfirmed { get; set; }
}
```

Then all business rules live in services:

```csharp
if(order.Items.Count == 0)
    throw new Exception("...");
```

That is more like a data container.

## Rich domain model (better DDD)

```csharp
order.AddItem(...);
order.Confirm();
```

The order itself protects its rules.

---

# 12. A more realistic DDD extension

In real enterprise C# projects, you often add:

* `BaseEntity`
* `AggregateRoot` marker interface
* domain event dispatcher
* specification pattern
* EF Core configurations
* separate bounded contexts
* CQRS with MediatR

For example, you might have bounded contexts like:

* **Sales**
* **Billing**
* **Shipping**
* **Inventory**

Each has its own model and language.

---

# 13. Minimal EF Core note

With EF Core, your repository implementation would typically use a `DbContext`:

```csharp
public class OrderRepository : IOrderRepository
{
    private readonly AppDbContext _dbContext;

    public OrderRepository(AppDbContext dbContext)
    {
        _dbContext = dbContext;
    }

    public async Task<Order?> GetByIdAsync(OrderId id, CancellationToken cancellationToken = default)
    {
        return await _dbContext.Orders
            .Include(x => x.Items)
            .FirstOrDefaultAsync(x => x.Id == id, cancellationToken);
    }

    public async Task AddAsync(Order order, CancellationToken cancellationToken = default)
    {
        await _dbContext.Orders.AddAsync(order, cancellationToken);
    }

    public async Task SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        await _dbContext.SaveChangesAsync(cancellationToken);
    }
}
```

---

# 14. Best way to think about DDD in C#

A good DDD model answers:

* What are the **business concepts**?
* What rules must always be true?
* Which object is responsible for protecting those rules?
* What language do domain experts use?

DDD is not just folder structure.
It is mainly about putting **business behavior and rules into the domain model**.

