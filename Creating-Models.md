# Creating Models
With BootGen your application is generated using models. These models are C# classes with public properties. For example, if you are wrighting a simple ticketing system you might introduce the following class:

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
}
```
## Enums
You may also use custom enums for your model. If you wish to add priority to your tickets, you can do that with an enum:

```csharp
enum Priority
{
    Low,
    Medium,
    High
}

class Ticket
{
    public int Id { get; set; }
    public Priority Priority { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
}
```