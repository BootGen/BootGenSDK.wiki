To keep thing simple BootGen does not introduce any additional modelling language, but models are created in pure C# classes. For example, if you are wrighting a simple ticketing system you might introduce the following class:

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


## Created and updated timestamps
This is a convenience feature. For many models we might want to add a timestamp that holds the time when the model was created, and an other one that holds the time when the model was last changed. For this purpose use the "HasTimestamps" decorator:

```csharp
[HasTimestamps]
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
}
```

The equivalent model for the code above is the following:

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    public DateTime Created { get; set; }
    public DateTime Updated { get; set; }
}
```

The "HasTimestamps" decorator will also make these properties set to the correct timestamps whenever necessary.

## One-To-Many and Many-To-Many relations

Imagine, that we can have multiple assignees for a ticket. We intuitively know that we need a Many-To-Many relation for this, but looking at the following code this will not be apparent for the generator:

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    public List<User> Users { get; set; }
}
```

Use the "WithPivot" decorator to generate a pivot table for a relation (which will result in a Many-To-Many relation):

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    [WithPivot]
    public List<User> Users { get; set; }
}
```

