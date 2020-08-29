C# classes are quite expressive, but sometimes we need additional information that is not convenient to write with simple classes. BootGen introduces class and property decorators for the following use cases:

## Created and updated timestamps
This is a convenience feature. For many models we might want to add a timestamp that holds the time when the model was created, and an other one that holds the time when the model was last changed.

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

## Marking nested resources

BootGen supports a single level of resource nesting. To mark resource nesting at the model level, use the "Resource" decorator:

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    [Resource]
    public List<SubTask> SubTasks { get; set; }
}
```

Marking a nested resource at the model level, has no effect on the generated production code. From this perspective the code above is equivalent with the following:

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
}
```

Then why do this, you may ask. This feature is necessary if you wish to use [[seeding|seeding]]. To actually create nested resources, please read the [[Resources|resources]] page.