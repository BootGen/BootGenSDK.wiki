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
Sometimes it is also meaningful to create nested resources when you have a many-to-many relationship between two resources, for example a ticket can have multiple assignees, and a user could be assigned to multiple tickets:

```csharp
class Ticket
{
    public int Id { get; set; }
    public DateTime Deadline { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    [WithPivot]
    public List<User> Assignees { get; set; }
}
```
You can register a model multiple times as resource. Here for example it is meaningful to have two resources for the "User" model:

```csharp
Resource users = api.AddResource<User>("Users");
Resource tickets = api.AddResource<Ticket>("Tickets");
Resource assignees = api.AddResource<User>("Assignees", parent: tickets, pivotName: "Asignee");
```
By setting the "pivotName" parameter we are instructing the generator to create a pivot table for the two classes. The "Assignees" resource would have the following operations:
* **GET** /tickets/{id}/assignees: list all assignees for the given ticket
* **POST** /tickets{id}/assignees: assign a new user for the given ticket
* **DELETE** /tickets/{id}/assignees/{user-id}: remove the given user from the given ticket