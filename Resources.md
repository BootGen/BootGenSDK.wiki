## Creating resources
First, create a new API:
```csharp
var api = new BootGenApi();
```
Then, add your model as a resource to the API:
```csharp
Resource tickets = api.AddResource<Ticket>("Tickets");
```
The string parameter of this function is the name of the resource. Resources by default have the following operations:
* **GET** /tickets: list all tickets
* **POST** /tickets: add a new ticket
* **GET** /tickets/{id}: get the ticket with the given id.
* **PUT** /tickets/{id}: update the ticket with the given id.
* **DELETE** /tickets/{id}: delete the ticket with the given id.

You may also create a read-only resource:
```csharp
Resource tickets = api.AddResource<Ticket>("Tickets", isReadonly: true);
```
This resource would only have the two GET operations.


## Creating nested resources (One-To-Many)
BootGen supports a single level of nesting. One use case for that is when you have a parent-child, or one-to-many relation between two resources. For example tickets might be separated into subtasks:

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    [Resource]
    public List<Subtask> Subtasks { get; set; }
}
```

In this case you should add both Ticket and SubTask classes as resources:
```csharp
Resource tickets = api.AddResource<Ticket>("Tickets");
Resource subtasks = api.AddResource<Subtask>("Subtask", parent: tickets);
```
The subtasks of a given ticket will be available, at the following URL: /tickets/{id}/subtasks
### Marking nested resources
You might have noticed the "Resource" decorator on the "Subtasks" property. This decorator will make the generator ignore this property when generating production code, so the model above is equivalent with the following:

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
}
```
This property is only used for [[seeding|seeding]].

## Creating nested resources (Many-To-Many)
