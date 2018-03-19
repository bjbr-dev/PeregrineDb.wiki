# Available CRUD Methods

## Count
```csharp
public static int Count<TEntity>(this IDbConnection connection, string conditions = null, object parameters = null, IDbTransaction transaction = null, IDialect dialect = null, int? commandTimeout = null)
```

Counts how many entities in the table match the conditions.

:memo: Async version is available

## Find

## Get

## GetRange

## GetPage

## GetAll

## Insert

## InsertRange

## Update

## UpdateRange

## Delete

## DeleteRange

## DeleteAll

- [Count](documentation/Count.md): Counts how many entities in the table match the conditions.
- [Find](documentation/Get.md): Find an entity by it's id, or null.
- [Get](documentation/Get.md): Get an entity by it's id, or throw an exception.
- [GetRange](documentation/Get.md#GetRange): Gets all the entities in the table which match the conditions.
- [GetPage](documentation/Get.md#GetPage): Gets a page of entities which match the conditions.
- [GetAll](documentation/Get.md#GetAll): Gets all the entities in the table.
- [Insert](documentation/Insert.md): Inserts an entity into the table, with the ability to return the generated identity.
- [InsertRange](documentation/Insert.md#InsertRange): Efficiently inserts multiple entities.
- [Update](documentation/Update.md): Updates the entity by using it's primary key.
- [UpdateRange](documentation/Update.md): Efficiently updates multiple entities in the database.
- [Delete](documentation/Delete.md): Deletes an entity
- [DeleteRange](documentation/Delete.md#DeleteRange): Deletes the entities which match the given conditions.
- [DeleteAll](documentation/Delete.md#DeleteRange): Deletes all entities in the table.