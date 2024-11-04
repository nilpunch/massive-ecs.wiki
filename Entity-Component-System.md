# Intro

The ECS is designed as a set of containers that are used as needed, just like a `List` or any other container. It doesn't attempt in any way to take over on the user codebase, nor to control its main loop or process scheduling.

The core class can be instantiated like this:

```cs
var registry = new Registry();
```

## Structure

The `Entity` type implements the concept of entity identifier. An entity (the E of an ECS) consists of an index and a generation. The index is used to retrieve data, while the generation ensures uniqueness when an index is reused.  
Interestingly, no data structure in the library actually requires the generation for functionality. All operations work exclusively with indices.

Components (the C of an ECS) are of any type, without any constraints. No need to register them nor their types. When the time comes, just use it and that's all.

Systems (the S of an ECS) are lambdas, enumerators, struct actions and so on. It's not required to announce them in any case and have no requirements.

# Entities

A `Registry` stores and manages entities and components.

Here is how to construct and to destroy entities:

```cs
// Creates a new entity with no components and returns its ID
int entityId = registry.Create();

// Destroys an entity and all its components
registry.Destroy(entityId);
```

The ID itself doesn’t uniquely identify an entity but is temporarily associated with one.
Here’s how to get the associated `Entity` identifier:

```cs
Entity entity = registry.GetEntity(entityId);
```

Or, you can just create an `Entity` in the first place:

```cs
Entity entity = registry.CreateEntity();
```

To check if an entity is alive, use `IsAlive` method:

```cs
bool isAlive = registry.IsAlive(entity);
```

**Note:** Almost every method in `Registry` works with either an `Entity` or an entity ID. When using an `Entity`, all methods in `Registry` verify that this specific entity with its current generation is alive. However, when using just an entity ID, operations will be performed on any entity with that ID, regardless of generation.

# Components

Components are assigned to or removed from entities at any time.  
The `Assign` method assign a given component to an entity:

```cs
registry.Assign(entity, new Position());

// Equivalent to:
registry.Assign<Position>(entity); // Assigns without initializing data
registry.Get<Position>(entity) = new Position();
```

Alternatively, you can work directly with components via the `DataSet` method:

```cs
var positions = registry.DataSet<Position>();

positions.Assign(entityId, new Position());
```

To check if an entity has a component, use `IsAssigned` method:

```cs
bool isAssigned = registry.IsAssigned<Position>(entity);

// Using data sets:
bool isAssigned = positions.IsAssigned(entityId);
```

To remove a component from an entity, use `Unassign` method:

```cs
registry.Unassign<Position>(entity);

// Using data sets:
positions.Unassign(entityId);
```

The `Clear` method works similarly and is used to either:

- Unassign all instances of the given component from the entities that own them:  
  ```cs
  registry.Clear<Position>();
  
  // Using data sets:
  positions.Clear();
  ```
- Or destroy all entities in a registry at once:  
  ```cs
  registry.Clear();
  ```

## Use Components as Object Pools

When working with managed types, reducing GC allocations is often a priority.

Fortunately, data sets do not automatically reset memory when entities are assigned or unassigned, allowing us to reuse existing instances.

For example, by adding a simple null check:

```cs
class Inventory { public List<int> Items = new(); }

// ...

registry.Assign<Inventory>(entity);

ref var inventory = registry.Get<Inventory>(entity);
inventory ??= new Inventory();
inventory.Items.Clear();

// Inventory is properly reused and ready
```