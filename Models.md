To keep thing simple BootGen does not introduce any additional modelling language, but models are created as pure C# classes. For example, if you are creating a ticketing system you might introduce the following class:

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
* Guid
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
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    public DateTime Created { get; set; }
    public DateTime Updated { get; set; }
}
```

The "HasTimestamps" decorator will also make these properties set to the correct timestamps whenever necessary.

## Server-only and client-only properties

Sometimes you might wish to introduce properties to a model, that you either only use on the client side, or the server side. For this purpose you can use the "ClientOnly" and the "ServerOnly" property decorators:

```csharp
class Ticket
{
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    [ClientOnly]
    public bool Selected { get; set; }
}

class User
{
    public string UserName { get; set; }
    public string Email { get; set; }
    [ServerOnly]
    public string PasswordHash { get; set; }
}
```

"ClientOnly" and "ServerOnly" properties will not be sent over the REST API.