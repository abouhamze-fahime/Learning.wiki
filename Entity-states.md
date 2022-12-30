Each entity has a state based on the operation performed on it via the context class. This  will cover how to add and attach entities to a context and how Entity Framework processes these during SaveChanges. Entity Framework takes care of tracking the state of entities while they are connected to a context, but in disconnected or N-Tier scenarios you can let EF know what state your entities should be in. The techniques shown in this topic apply equally to models created with Code First and the EF Designer.
# **Entity states and SaveChanges**
An entity can be in one of five states as defined by the EntityState enumeration. These states are:

* Added: the entity is being tracked by the context but does not yet exist in the database
* Unchanged: the entity is being tracked by the context and exists in the database, and its property values have not changed from the values in the database
* Modified: the entity is being tracked by the context and exists in the database, and some or all of its property values have been modified
* Deleted: the entity is being tracked by the context and exists in the database, but has been marked for deletion from the database the next time SaveChanges is called
* Detached: the entity is not being tracked by the context

**SaveChanges does different things for entities in different states:**

* Unchanged entities are not touched by SaveChanges. Updates are not sent to the database for entities in the Unchanged state.
* Added entities are inserted into the database and then become Unchanged when SaveChanges returns.
* Modified entities are updated in the database and then become Unchanged when SaveChanges returns.
* Deleted entities are deleted from the database and are then detached from the context.

The [EntityEntry](https://learn.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.changetracking.entityentry?view=efcore-6.0) for the entity. The entry provides access to change tracking information and operations for the entity. Generally, no database interaction will be performed until [SaveChanges()](https://learn.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.dbcontext.savechanges?view=efcore-6.0#microsoft-entityframeworkcore-dbcontext-savechanges) is called. For entity types with generated keys if an entity has its primary key value set then it will be tracked in the [Modified](https://learn.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.entitystate?view=efcore-6.0#microsoft-entityframeworkcore-entitystate-modified) state. If the primary key value is not set then it will be tracked in the [Added](https://learn.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.entitystate?view=efcore-6.0#microsoft-entityframeworkcore-entitystate-added) state.