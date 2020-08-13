# Creating Models
Models are essential in a BootGen project. From model BootGen can generate:
* Server side entity classes
* Client side entity classes
* ORM Layer
* Database Seeds
* Controllers
* API Client
* Client side state management
* Rest API documentation (Open API Specification / Swagger)

To keep thing simple BootGen does not introduce any additional modelling language, but models are created in pure C#. These models are C# classes with public properties. For example, if you are wrighting a simple ticketing system you might introduce the following class:

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
}
```

In your modely you can use the following built in types:
* int
* long
* bool
* string
* DateTime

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