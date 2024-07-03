These principles were introduced by Robert C. Martin (Uncle Bob).

### 1. Single Responsibility Principle (SRP)

**Principle:** A class should have only one reason to change, meaning it should have only one job or responsibility.

**Example:**

```csharp
// Violation of SRP
public class Invoice
{
    public void CreateInvoice() { /* logic to create invoice */ }
    public void PrintInvoice() { /* logic to print invoice */ }
    public void EmailInvoice() { /* logic to email invoice */ }
}

// Applying SRP
public class Invoice
{
    public void CreateInvoice() { /* logic to create invoice */ }
}

public class InvoicePrinter
{
    public void PrintInvoice(Invoice invoice) { /* logic to print invoice */ }
}

public class InvoiceEmailer
{
    public void EmailInvoice(Invoice invoice) { /* logic to email invoice */ }
}
```

### 2. Open/Closed Principle (OCP)

**Principle:** Software entities should be open for extension but closed for modification.

**Example:**

```csharp
// Violation of OCP
public class Shape
{
    public string Type { get; set; }
}

public class AreaCalculator
{
    public double CalculateArea(Shape shape)
    {
        if (shape.Type == "Circle")
        {
            // Calculate area of circle
        }
        else if (shape.Type == "Square")
        {
            // Calculate area of square
        }
        // Adding new shapes requires modifying this method
    }
}

// Applying OCP
public abstract class Shape
{
    public abstract double CalculateArea();
}

public class Circle : Shape
{
    public double Radius { get; set; }

    public override double CalculateArea()
    {
        return Math.PI * Radius * Radius;
    }
}

public class Square : Shape
{
    public double Side { get; set; }

    public override double CalculateArea()
    {
        return Side * Side;
    }
}

public class AreaCalculator
{
    public double CalculateArea(Shape shape)
    {
        return shape.CalculateArea();
    }
}
```

### 3. Liskov Substitution Principle (LSP)

**Principle:** Objects of a superclass should be replaceable with objects of a subclass without affecting the correctness of the program.

**Example:**

```csharp
// Violation of LSP
public class Bird
{
    public virtual void Fly() { }
}

public class Ostrich : Bird
{
    public override void Fly()
    {
        throw new NotImplementedException(); // Ostrich can't fly
    }
}

// Applying LSP
public abstract class Bird
{
    public abstract void Move();
}

public class FlyingBird : Bird
{
    public override void Move()
    {
        Fly();
    }

    private void Fly()
    {
        // Flying logic
    }
}

public class Ostrich : Bird
{
    public override void Move()
    {
        // Walking logic
    }
}
```

### 4. Interface Segregation Principle (ISP)

**Principle:** Clients should not be forced to depend on interfaces they do not use.

**Example:**

```csharp
// Violation of ISP
public interface IWorker
{
    void Work();
    void Eat();
}

public class HumanWorker : IWorker
{
    public void Work() { /* working logic */ }
    public void Eat() { /* eating logic */ }
}

public class RobotWorker : IWorker
{
    public void Work() { /* working logic */ }
    public void Eat()
    {
        throw new NotImplementedException(); // Robots don't eat
    }
}

// Applying ISP
public interface IWorkable
{
    void Work();
}

public interface IFeedable
{
    void Eat();
}

public class HumanWorker : IWorkable, IFeedable
{
    public void Work() { /* working logic */ }
    public void Eat() { /* eating logic */ }
}

public class RobotWorker : IWorkable
{
    public void Work() { /* working logic */ }
}
```

### 5. Dependency Inversion Principle (DIP)

**Principle:** High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details. Details should depend on abstractions.

**Example:**

```csharp
// Violation of DIP
public class LightBulb
{
    public void TurnOn() { /* logic to turn on the bulb */ }
    public void TurnOff() { /* logic to turn off the bulb */ }
}

public class Switch
{
    private LightBulb _bulb;

    public Switch()
    {
        _bulb = new LightBulb();
    }

    public void Operate()
    {
        // Directly depending on LightBulb class
        _bulb.TurnOn();
    }
}

// Applying DIP
public interface ISwitchable
{
    void TurnOn();
    void TurnOff();
}

public class LightBulb : ISwitchable
{
    public void TurnOn() { /* logic to turn on the bulb */ }
    public void TurnOff() { /* logic to turn off the bulb */ }
}

public class Switch
{
    private readonly ISwitchable _device;

    public Switch(ISwitchable device)
    {
        _device = device;
    }

    public void Operate()
    {
        _device.TurnOn();
    }
}
```

By adhering to the SOLID principles, developers can create more maintainable, flexible, and scalable software.