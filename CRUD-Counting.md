You can count how many entities match the search conditions by calling the `Count` method. 
When `conditions` is null, then it returns how many entities are in the table. Otherwise, conditions should begin with a `WHERE` clause.

```csharp
// Synchronous
int Count<TEntity>(string conditions = null, object parameters = null, int? commandTimeout = null);

// Asynchronous
Task<int> CountAsync<TEntity>(string conditions = null, object parameters = null, int? commandTimeout = null, CancellationToken cancellationToken = default);
```

For convenience, there is an overload which generates the `WHERE` clause for you, when you are looking for an equality match. All properties defined on the conditions object will be combined with an AND clause. If the value of a property is *null* then the SQL generated will check for `IS NULL`.

```csharp
// Synchronous
int Count<TEntity>(object conditions, int? commandTimeout = null);

// Asynchronous
Task<int> CountAsync<TEntity>(object conditions, int? commandTimeout = null, CancellationToken cancellationToken = default);
```

### Examples
Given the POCO class:
```csharp
[Table("Users")]
public class UserEntity
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}
```

#### Get the total number of users

```csharp
var numUsers = this.connection.Count<User>();
// or
numUsers = await this.connection.CountAsync<User>();
```

<details>
<summary>MS-SQL 2012 +</summary>
```SQL
SELECT COUNT(*)
FROM [Users]
```
</details>
<details>
<summary>PostgreSQL</summary>
```SQL
SELECT COUNT(*)
FROM Users
```
</details>


#### Get the number of users over 18 years old

```csharp
var numUsers = this.connection.Count<User>("WHERE Age > @MinAge", new { MinAge = 18 });
// or
numUsers = await this.connection.CountAsync<User>("WHERE Age > @MinAge", new { MinAge = 18 });
```

<details>
<summary>MS-SQL 2012 +</summary>
```SQL
SELECT COUNT(*)
FROM [Users]
WHERE Age > @MinAge
```
</details>
<details>
<summary>PostgreSQL</summary>
```SQL
SELECT COUNT(*)
FROM Users
WHERE Age > @MinAge
```
</details>


#### Get the number of users without a known name who are 18 years old

```csharp
var numUsers = this.connection.Count<User>(new { Name = (string)null, Age = 18 });
// or
var numUsers = await this.connection.CountAsync<User>(new { Name = (string)null, Age = 18 });
```

<details>
<summary>MS-SQL 2012 +</summary>
```SQL
SELECT COUNT(*)
FROM [Users]
WHERE [Name] IS NULL AND [Age] = @Age
```
</details>
<details>
<summary>PostgreSQL</summary>
```SQL
SELECT COUNT(*)
FROM Users
WHERE Name IS NULL AND Age = @Age
```
</details>