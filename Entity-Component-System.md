# Documentation for Massive ECS v19.2.0

# Intro

The ECS is designed as a set of containers that are used as needed, just like a `List` or any other container. It doesn't attempt in any way to take over on the user codebase, nor to control its main loop or process scheduling.

The core class can be instantiated like this:

```cs
var world = new World();
```

## Structure

The `Entity` type implements the concept of entity identifier. An entity (the E of an ECS) consists of an ID and a version. The ID is used to retrieve data, while the version ensures uniqueness when an ID is reused.  
Actually, no data structure in the library requires the version for functionality. All operations work exclusively with IDs.

Components (the C of an ECS) are of any type, without any constraints. No need to register them nor their types. When the time comes, just use it and that's all.

Systems (the S of an ECS) are anything that operate on entities and their components. It's not required to announce them in any case and have no requirements.

# Basics

A `World` stores and manages entities and components.

## Entities

Here is how to construct and to destroy entities:

```cs
// Creates a new entity with no components and returns its ID.
int entityId = world.Create();

// Destroys an entity and all its components.
world.Destroy(entityId);
```

The ID uniquely identifies an entity only during its lifespan. Once the entity is destroyed, its ID will be reused.  
Here’s how to get the more permanent `Entity` identifier from the associated ID:

```cs
Entity entity = world.GetEntity(entityId);
```

Or, you can just create an `Entity` in the first place:

```cs
Entity entity = world.CreateEntity();
```

To check if an entity is alive, use `IsAlive` method:

```cs
bool isAlive = world.IsAlive(entity);
```

> [!IMPORTANT]
> Almost every method in `World` works with either an `Entity` or an entity ID. When using an `Entity`, all methods in `World` verify that this specific entity with its current version is alive. However, when using just an entity ID, operations will be performed on any entity with that ID, regardless of version.

## Components

Components can be added to or removed from entities at any time.

The `Add` method adds a given component to an entity.  
Similarly to a `HashSet`, it returns `true` if the component is added and `false` if it is already present.

```cs
world.Add<Position>(entity); // Adds the component without initializing data.
world.Get<Position>(entity) = new Position();

// There is a shortcut for these two operations:
world.Set(entity, new Position());
```

Alternatively, you can work directly with component via the `DataSet`:

```cs
var positions = world.DataSet<Position>();

positions.Set(entityId, new Position());
```

To check if an entity has a component, use `Has` method:

```cs
bool hasComponent = world.Has<Position>(entity);

// Using data set:
bool hasPosition = positions.Has(entityId);
```

To remove a component from an entity, use `Remove` method:

```cs
bool wasPresent = world.Remove<Position>(entity);

// Using data set:
positions.Remove(entityId);
```

The `Clear` method works similarly and is used to either:

- Removes all instances of the given component from the entities that own them:  
  ```cs
  world.Clear<Position>();
  
  // Using data set:
  positions.Clear();
  ```
- Or destroy all entities in a world at once:  
  ```cs
  world.Clear();
  ```

## Systems

Systems are implemented as a set of tools that allow users iterate over entities and components.

### Views

Views are a non-intrusive tool for working with entities and components without affecting other functionalities or increasing memory consumption.  
They are extremely cheap, so you can create a new one whenever you need it.

This is how to create a view:

```cs
var view = world.View();
```
> [!IMPORTANT]
> Starting from version 20.0.0, `World` itself can be used as a `View`.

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
world.View().ForEach((int entityId, ref Position position, ref Velocity velocity) =>
{
});
```

### Filters

Filters allow you to refine which entities are iterated in a `View` by specifying included and excluded components.  
They are also cheap and non-intrusive, but you may want to cache them to remove allocations.

Here is a generic API to automatically create and cache filters:

```cs
var filter = world.GetFilter<Include<Position, Velocity>, Exclude<Renderer>>();
```

Or you can manage them manually:

```cs
// Super manual.
var include = new SparseSet[] {	world.SparseSet<Position>(), world.SparseSet<Velocity>() };
var exclude = new SparseSet[] {	world.SparseSet<Renderer>() };
var filter = new Filter(include, exclude);
```

```cs
// Builder-like.
var filter = new DynamicFilter(world)
	.Include<Position>()
	.Include<Velocity>()
	.Exclude<Renderer>();
```

After defining a filter, you can apply it to a view:

```cs
var view = world.View().Filter(filter);

// Iterate entities matching the filter.
foreach (var entityId in view)
{
}
```

Or you can combine a filter with a view on-the-fly:
```cs
// Full form.
world.View().Filter<Include<Position, Velocity>, Exclude<Renderer>>();

// Include-only.
world.View().Include<Position, Velocity>();

// Exclude-only.
world.View().Exclude<Renderer>();
```

You can further filter entities using `ForEach` with extended parameters:

```cs
// Iterate entities that have at least Position and Velocity and no Renderer.
world.View().Exclude<Renderer>().ForEach((int entityId, ref Position position, ref Velocity velocity) =>
{
});
```

And here is the most versatile form to iterate components using filters:

```cs
// Cache data sets of interest.
var positions = world.DataSet<Position>();
var velocities = world.DataSet<Velocity>();

foreach (var entityId in world.View().Filter<Include<Position, Velocity>, Exclude<Renderer>>())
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
  world.View().Include<Position>().Count();
  ```
* Destroying matching entities:
  ```cs
  world.View().Exclude<Velocity>().Destroy();
  ```
* Filling a collection with matching entities:
  ```cs
  var entities = new List<Entity>();
  world.View().Fill(entities);
  ```
* Fetching the first matching entity:
  ```cs
  // Returns first matching entity or Entity.Dead if none.
  var first = world.View().Include<Player>().FirstEntity();

  // Returns first matching entity ID or Constants.InvalidId if none.
  var firstId = world.View().Include<Player>().First();
  ```

### What is allowed during iterations

Remember, you’re working directly with live entities and components without deferred commands or shadow copies, so there are naturally some quirks to be aware of:

* Creating many entities and adding components is allowed and will never invalidate existing references.  
  May or may not cause the involved entities to appear in the current iteration, when leading set has holes.  
  To prevent new matching entities from appearing, check out [consistent iteration](#consistent-iteration).
  ```cs
  view.ForEach((ref Position position, ref Velocity velocity) =>
  {
  	for (int i = 0; i < 1000; ++i)
  	{
  		var entityId = world.Create();
  		world.Add<Position>(entityId);
  		world.Add<Velocity>(entityId);
  	}

  	// References to current entity components still actual.
  	position.X += velocity.X * deltaTime;
  	position.Y += velocity.Y * deltaTime;
  });
  ```
* Destroying many entities and removing components is also allowed but could invalidate existing references.  
  Can decrease the number of matching entities in the current iteration.  
  ```cs
  view.ForEach((int entityId, ref Position position) =>
  {
  	view.ForEach((int otherEntityId, ref Position otherPosition, ref Renderer otherRenderer) =>
  	{
  		world.Destroy(otherEntityId);
  	});

  	// Even if current entity may still be alive, its Position reference could be invalid.
  	// But we can revalidate it and continue using it in the current iteration cycle.
  	if (world.IsAlive(entityId))
  	{
  		position = ref world.Get<Position>(entityId);
  	}
  });
  ```
* Using these operations in separate iterations **guarantees** that each matching entity will appear only once.  
  ```cs
  // Create/add any amount.
  view.ForEach((int entityId, ref Position position) =>
  {
  	world.Add<Velocity>(entityId);
  });

  // Destroy/remove any amount.
  view.ForEach((ref Position position, ref Velocity velocity) =>
  {
  	world.Remove<Position>(entityId);
  });
  ```
* Combining these operations is also fine but may introduce matching entities that the user might not anticipate.  
  Check out [consistent iteration](#consistent-iteration) to mitigate this behavior. Everything else follows the previous points.  
  ```cs
  view.ForEach((ref Position position) =>
  {
  	view.ForEach((int entityId, ref Position position, ref Velocity velocity) =>
  	{
  		world.Remove<Position>(entityId);
  	});

  	view.ForEach((int entityId, ref Velocity velocity) =>
  	{
  		world.Add<Position>(entityId);
  	});
  });
  ```
* References to stable components are never invalidated, regardless of the operation (except for compacting).

* Compacting and clearing components is allowed and most likely invalidate existing references, even to stable components.

Overall, there are no restrictions, just certain behaviors to keep in mind.

### Consistent iteration

To prevent new matching entities from appearing during the current iteration, you must ensure that there are no holes beforehand, or use a stricter packing option when creating the view:  
```cs
var view = world.View(Packing.WithPersistentHoles);
```

With this option, you can only decrease the number of matching entities in the current iteration. Even briefly removing and re-adding a component to the same entity will cause it to disappear from the current iteration.

This option can increase the number of holes in packed arrays, since holes are not automatically filled in this mode. Use it only if you know that the created holes will be filled by another system or manually remove them by calling the Compact() method.
By default, views iterate with `Packing.WithHoles`, balancing predictability and packing efficiency.

# Storage

Component instances are stored in `DataSet`.  
A `DataSet` is a specialized version of `SparseSet`, containing all instances of a single component type along with the entity IDs to which they're added.  
Data arrays are paged to maintain pointer stability upon additions, while Sparse and Packed arrays remain unpaged to optimize lookup performance.  
All sets rearrange their items in order to keep the internal arrays tightly packed for optimal performance, unless a different packing strategy is used (when component stability is enabled, or during iterations).

## Managed vs Unmanaged

There are no restrictions on the type of components, but they are handled differently for performance reasons.

### Component Initialization

* Unmanaged components always reset their data to `default(T)` after being added.  
  You can customize the reset value by defining a static property marked with the `[DefaultValue]` attribute:  
  ```cs
  public struct Orientation
  {
  	public Quaternion Rotation;

  	[DefaultValue]
  	public static Orientation Default => new Orientation()
  	{
  		Rotation = Quaternion.Identity
  	};
  }
  ```

* Managed components do not reset their data, allowing them to be reused and avoid unnecessary allocations. ([example here](#components-as-object-pools))

### Component Copying

Triggered when cloning entities or the entire world using the `Clone()` or `CopyTo()` method.

* Unmanaged components are always copied by value.

* Managed components are also copied by value by default, but this behavior can be customized by implementing `ICopyable<T>`:  
  ```cs
  public struct Inventory : ICopyable<Inventory>
  {
  	public List<int> Items;

  	public void CopyTo(ref Inventory other)
  	{
  		other.Items ??= new List<int>();
  		other.Items.Clear();
  		other.Items.AddRange(Items);
  	}
  }
  ```

## Tags _(empty components)_

Tag is a user-defined struct that has no fields.

`Massive` handles these types in a special way, optimizing both in terms of performance and memory usage. However, this optimization brings specific behaviors worth noting.

When tag is detected, it’s backed by a `SparseSet` instead of a `DataSet`. The key difference is that a `SparseSet` does not store any component data, only the entity IDs to which this component is added. So, there doesn't exist a way to `Get` instances of this component. Views will also throw if you try to retrieve their instances using `ForEach(ref T ...)` methods.  
On the other hand, less memory is used, mainly because there doesn't exist any instance of the component, no matter how many entities it is added to.

In general, none of the features offered by the library is affected, but for the ones that require to return actual instances.
Here are some tips for using tags:
- Use `world.SparseSet<T>()` instead of `world.DataSet<T>()`.
- Avoid using `world.Get<T>()` or `world.Set<T>()` with tags.
- Avoid using tags as generic arguments in `ForEach(ref T ...)` methods.

This optimization can be disabled by setting `StoreEmptyTypesAsDataSets` to _true_ in `WorldConfig` when creating the `World`. In this case, tags are treated like all other types.
```cs
var world = new World(new WorldConfig() { StoreEmptyTypesAsDataSets = true; })
```

## Packing and holes

WIP ¯\\\_(ツ)\_/¯

## Components as Object Pools

When working with managed components, reducing GC allocations is often a priority.

Fortunately, data sets do not automatically overwrite memory for managed components when entities are added or removed. This allows you to reuse existing instances instead of allocating new ones.

Here's an example of how to reuse the `Inventory` component:

```cs
class Inventory { public List<int> Items = new(); }

// Add managed component.
world.Add<Inventory>(entity);

// Retrieve existing instance.
ref var inventory = world.Get<Inventory>(entity);

// Allocate new (if necessary) and clear it.
inventory ??= new Inventory();
inventory.Items.Clear();

// Done. Inventory instance is properly reused and ready.
```