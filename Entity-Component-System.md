# Intro

The ECS is designed as a set of containers that are used as needed, just like a `List` or any other container. It doesn't attempt in any way to take over on the user codebase, nor to control its main loop or process scheduling.

The core class can be instantiated like this:

```cs
var registry = new Registry();
```

## Structure

The `Entity` type implements the concept of entity identifier. An entity (the E of an ECS) consists of an ID and a version. The ID is used to retrieve data, while the version ensures uniqueness when an ID is reused.  
Actually, no data structure in the library requires the version for functionality. All operations work exclusively with IDs.

Components (the C of an ECS) are of any type, without any constraints. No need to register them nor their types. When the time comes, just use it and that's all.

Systems (the S of an ECS) are anything that operate on entities and their components. It's not required to announce them in any case and have no requirements.

# Basics

A `Registry` stores and manages entities and components.

## Entities

Here is how to construct and to destroy entities:

```cs
// Creates a new entity with no components and returns its ID.
int entityId = registry.Create();

// Destroys an entity and all its components.
registry.Destroy(entityId);
```

The ID uniquely identifies an entity only during its lifespan. Once the entity is destroyed, its ID will be reused.  
Here’s how to get the more permanent `Entity` identifier from the associated ID:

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

**Note:** Almost every method in `Registry` works with either an `Entity` or an entity ID. When using an `Entity`, all methods in `Registry` verify that this specific entity with its current version is alive. However, when using just an entity ID, operations will be performed on any entity with that ID, regardless of version.

## Components

Components are assigned to or removed from entities at any time.  
The `Assign` method assign a given component to an entity:

```cs
registry.Assign(entity, new Position());

// Equivalent to:
registry.Assign<Position>(entity); // Assigns without initializing data.
registry.Get<Position>(entity) = new Position();
```

Alternatively, you can work directly with component via the `DataSet`:

```cs
var positions = registry.DataSet<Position>();

positions.Assign(entityId, new Position());
```

To check if an entity has a component, use `Has` method:

```cs
bool hasComponent = registry.Has<Position>(entity);

// Using data set:
bool isAssigned = positions.IsAssigned(entityId);
```

To remove a component from an entity, use `Unassign` method:

```cs
registry.Unassign<Position>(entity);

// Using data set:
positions.Unassign(entityId);
```

The `Clear` method works similarly and is used to either:

- Unassign all instances of the given component from the entities that own them:  
  ```cs
  registry.Clear<Position>();
  
  // Using data set:
  positions.Clear();
  ```
- Or destroy all entities in a registry at once:  
  ```cs
  registry.Clear();
  ```

## Systems

Systems are implemented as a set of tools that allow users iterate over entities and components.

### Views

Views are a non-intrusive tool for working with entities and components without affecting other functionalities or increasing memory consumption.  
They are extremely cheap, so you can create a new one whenever you need it.

This is how to create a view:

```cs
var view = registry.View();
```

You can then iterate through entities in a few ways:

```cs
// Using a foreach to iterate over all entities.
foreach (var entityId in view)
{
}

// Using ForEach method to do the same.
view.ForEach(entityId =>
{
});
```

To iterate components, you can use `ForEach` with extended parameters:

```cs
// Iterates only entities with at least Position and Velocity components.
registry.View().ForEach((int entityId, ref Position position, ref Velocity velocity) =>
{
});
```

### Filters

Filters allow you to refine which entities are iterated in a `View` by specifying included and excluded components.  
They are also cheap and non-intrusive, but you may want to cache them to remove allocations.

Here is a generic API to automatically create and cache filters:

```cs
var filter = registry.Filter<Include<Position, Velocity>, Exclude<Renderer>>();
```

Or you can manage them manually:

```cs
// Super manual.
var include = new SparseSet[] {	registry.Set<Position>(), registry.Set<Velocity>() };
var exclude = new SparseSet[] {	registry.Set<Renderer>() };
var filter = new Filter(include, exclude);
```

```cs
// Builder-like.
var filter = new DynamicFilter(registry)
	.Include<Position>()
	.Include<Velocity>()
	.Exclude<Renderer>();
```

After defining a filter, you can apply it to a view:

```cs
var view = registry.View().Filter(filter);

// Iterate entities matching the filter.
foreach (var entityId in view)
{
}
```

Or you can combine a filter with a view on-the-fly:
```cs
// Full form.
registry.View().Filter<Include<Position, Velocity>, Exclude<Renderer>>();

// Include-only.
registry.View().Include<Position, Velocity>();

// Exclude-only.
registry.View().Exclude<Renderer>();
```

You can further filter entities using `ForEach` with extended parameters:

```cs
// Iterate entities that have at least Position and Velocity and no Renderer.
registry.View().Exclude<Renderer>().ForEach((int entityId, ref Position position, ref Velocity velocity) =>
{
});
```

And here is the most versatile form to iterate components using filters:

```cs
// Cache data sets of interest.
var positions = registry.DataSet<Position>();
var velocities = registry.DataSet<Velocity>();

foreach (var entityId in registry.View().Filter<Include<Position, Velocity>, Exclude<Renderer>>())
{
	ref var position = ref positions.Get(entityId);
	ref var velocity = ref velocities.Get(entityId);
	// ...
}
```

### Extensions
The library includes several built-in extension methods to simplify some common operations with entities:

* Counting matching entities:
  ```cs
  registry.View().Include<Position>().Count();
  ```
* Destroying matching entities:
  ```cs
  registry.View().Exclude<Velocity>().Destroy();
  ```
* Filling a collection with matching entities:
  ```cs
  var entities = new List<Entity>();
  registry.View().Fill(entities);
  ```
* Fetching the first matching entity:
  ```cs
  // Returns first matching entity or Entity.Dead if none.
  var first = registry.View().Include<Player>().FirstEntity();

  // Returns first matching entity ID or Constants.InvalidId if none.
  var firstId = registry.View().Include<Player>().First();
  ```

### What is allowed during iterations

Remember, you’re working directly with live entities and components without deferred commands or shadow copies, so there are naturally some quirks to be aware of:

* Creating many entities and assigning components is allowed and will never invalidate existing references.  
  May or may not cause the involved entities to appear in the current iteration, when leading set has holes.  
  To prevent new matching entities from appearing, check out [consistent iteration](#consistent-iteration).
  ```cs
  view.ForEach((ref Position position, ref Velocity velocity) =>
  {
  	for (int i = 0; i < 1000; ++i)
  	{
  		var entityId = registry.Create();
  		registry.Assign<Position>(entityId);
  		registry.Assign<Velocity>(entityId);
  	}

  	// References to current entity components still actual.
  	position.X += velocity.X * deltaTime;
  	position.Y += velocity.Y * deltaTime;
  });
  ```
* Destroying many entities and unassigning components is also allowed but could invalidate existing references.  
  Can decrease the number of matching entities in the current iteration.  
  ```cs
  view.ForEach((int entityId, ref Position position) =>
  {
  	view.ForEach((int otherEntityId, ref Position otherPosition, ref Renderer otherRenderer) =>
  	{
  		registry.Destroy(otherEntityId);
  	});

  	// Even if current entity may still be alive, its Position reference could be invalid.
  	// But we can revalidate it and continue using it in the current iteration cycle.
  	if (registry.IsAlive(entityId))
  	{
  		position = ref registry.Get<Position>(entityId);
  	}
  });
  ```
* Using these operations in separate iterations **guarantees** that each matching entity will appear only once.  
  ```cs
  // Create/assign any amount.
  view.ForEach((int entityId, ref Position position) =>
  {
  	registry.Assign<Velocity>(entityId);
  });

  // Destroy/unassign any amount.
  view.ForEach((ref Position position, ref Velocity velocity) =>
  {
  	registry.Unassign<Position>(entityId);
  });
  ```
* Combining these operations is also fine but may introduce matching entities that the user might not anticipate.  
  Check out [consistent iteration](#consistent-iteration) to mitigate this behavior. Everything else follows the previous points.  
  ```cs
  view.ForEach((ref Position position) =>
  {
  	view.ForEach((int entityId, ref Position position, ref Velocity velocity) =>
  	{
  		registry.Unassign<Position>(entityId);
  	});

  	view.ForEach((int entityId, ref Velocity velocity) =>
  	{
  		registry.Assign<Position>(entityId);
  	});
  });
  ```
* References to stable components are never invalidated, regardless of the operation (except for compacting).

* Compacting and clearing components is allowed and most likely invalidate existing references, even to stable components.

Overall, there are no restrictions, just certain behaviors to keep in mind.

### Consistent iteration

To prevent new matching entities from appearing during the current iteration, you must ensure that there are no holes beforehand, or use a stricter packing option when creating the view:  
```cs
var view = registry.View(Packing.WithPersistentHoles);
```

With this option, you can only decrease the number of matching entities in the current iteration. Even briefly unassigning and reassigning a component to the same entity will cause it to disappear from the current iteration.

This option can increase the number of holes in packed arrays, since holes are not automatically filled in this mode. Use it only when absolutely necessary. By default, views use `Packing.WithHoles` when iterating, which balances predictability and packing efficiency.

# Storage

Component instances are stored in `DataSet`.  
A `DataSet` is a specialized version of `SparseSet`, containing all instances of a single component type along with the entity IDs to which they're assigned.  
Data arrays are paged to maintain pointer stability upon additions, while Sparse and Packed arrays remain unpaged to optimize lookup performance.  
All sets rearrange their items in order to keep the internal arrays tightly packed for optimal performance, unless a different packing strategy is used (when component stability is enabled, or during iterations).

## Empty type optimization

Empty type is a user-defined struct that has no fields, commonly known as _tag_.

`Massive` handles these types in a special way, optimizing both in terms of performance and memory usage. However, this optimization brings specific behaviors worth noting.

When an empty type is detected, it’s backed by a `SparseSet` instead of a `DataSet`. The key difference is that a `SparseSet` does not store any component data, only the entity IDs to which this component is assigned. So, there doesn't exist a way to `Get` instances of this component. Views will also throw if you try to retrieve their instances using `ForEach(ref T ...)` methods.  
On the other hand, less memory is used, mainly because there doesn't exist any instance of the component, no matter how many entities it is assigned to.

In general, none of the features offered by the library is affected, but for the ones that require to return actual instances.
Here are some practical tips for using empty types:
- Use `registry.Set<T>()` instead of `registry.DataSet<T>()`.
- Avoid using `registry.Get<T>()` with empty types.
- Avoid using empty types as generic arguments in `ForEach(ref T ...)` methods.

This optimization can be disabled by setting `StoreEmptyTypesAsDataSets` to _true_ in `RegistryConfig` when creating the `Registry`. In this case, empty types are treated like all other types.
```cs
var registry = new Registry(new RegistryConfig() { StoreEmptyTypesAsDataSets = true; })
```

## Packing and holes

WIP ¯\\\_(ツ)\_/¯

## Components as Object Pools

When working with managed types, reducing GC allocations is often a priority.

Fortunately, data sets do not automatically overwrite the memory when entities are assigned or unassigned for managed types, allowing us to reuse existing instances.

Here is an example of how to reuse the `Inventory` component:

```cs
class Inventory { public List<int> Items = new(); }

registry.Assign<Inventory>(entity); // Don't pass the data argument to Assign.

ref var inventory = registry.Get<Inventory>(entity); // Retrieve what was there.
inventory ??= new Inventory();
inventory.Items.Clear();

// Done. Inventory instance is properly reused and ready.
```