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

Then why do this, you may ask. This feature is necessary if you wish to use [[seeding|seeding]].