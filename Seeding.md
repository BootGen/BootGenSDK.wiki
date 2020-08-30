On this page we talk about how to create database seeds. On the previous pages we have seen, how to create model, and register them as resources:

```csharp
class User
{
    public int Id { get; set; }
    public string UserName { get; set; }
    public string Email { get; set; }
    public string PasswordHash { get; set; }
}

[HasTimestamps]
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    [Resource]
    public List<User> Assignees { get; set; }
}

var api = new BootGenApi();
Resource users = api.AddResource<User>("Users");
Resource tickets = api.AddResource<Ticket>("Tickets");
Resource assignees = api.AddResource<User>("Assignees", parent: tickets, pivotName: "Asignee");
```
To create database seeds, first create a seed store:

```csharp
var seedStore = new SeedDataStore(api);
```

Then, create instances of your models to use as sample data:


```csharp
var user1 = new User
{
    Id = 1,
    UserName = "Test User 1",
    Email = "example@email.com",
    PaswordHash = PasswordUtil.GetPasswordHash("123")
};

var user2 = new User
{
    Id = 2,
    UserName = "Test User 2",
    Email = "email@example.com",
    PaswordHash = PasswordUtil.GetPasswordHash("123")
};

var ticket = new Ticket {
    Id = 1,
    Deadline = DateTime.Now,
    Title = "My first ticket",
    Description = "This is just an example",
    Assignees = new List<User> { user1, user2 }
}
```
Now, we add the ticket instance to the "tickets" resource as seed data:

```csharp
seedStore.Add(tickets, new List<Ticket> { ticket });
```

Notice that we do not have to explicitly add the user instances to the "users" resource, as they are already added as assignees.