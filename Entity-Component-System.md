# Intro

The ECS is designed as a set of containers that are used as needed, just like a `List` or any other container. It doesn't attempt in any way to take over on the user codebase, nor to control its main loop or process scheduling.

The core class can be instantiated like this:

```cs
var world = new World();
```

## Structure

The `Entifier` type implements the concept of entity identifier. An entity (the E of an ECS) consists of an ID and a version. The ID is used to retrieve data, while the version ensures uniqueness when an ID is reused.  
Actually, no data structure in the library requires the version for functionality. All operations work exclusively with IDs.

Components (the C of an ECS) are of any type, without any constraints. No need to register them nor their types. When the time comes, just use it and that's all.

Systems (the S of an ECS) are anything that operate on entities and their components. In `Massive`, that’s queries and `Systems`. Queries don’t need to be declared and have no requirements. `Systems` is its own tool and can be used even without a `World`.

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
Here’s how to get the more permanent `Entifier` from the associated ID:

```cs
Entifier entifier = world.GetEntifier(entityId);
```

Or, you can just create an `Entifier` in the first place:

```cs
Entifier entifier = world.CreateEntifier();
```

To check if an entity is alive, use `IsAlive` method:

```cs
bool isAlive = world.IsAlive(entifier);
```

To represent dead entity, use `default(Entifier)` or `Entifier.Dead`.

> [!IMPORTANT]
> Almost every method in `World` works with either an `Entifier` or an entity ID. When using an `Entifier`, all methods in `World` verify that this specific entity with its current version is alive. However, when using just an entity ID, operations will be performed on any entity with that ID, regardless of version.

Also, there is a rich `Entity` handle that bundles an `Entifier` with a `World` reference. It’s lightweight but managed, meant to be used as a temporary wrapper, not to be stored in components.  
Here are a few ways to create an `Entity`:

```cs
Entity entity = world.GetEntity(entityId);

Entity entity = world.CreateEntity();

Entity entity = new Entity(entifier, world);

Entity entity = entifier.In(world);
```

`Entity` has all the methods that `World` provides for working with entities, but with a nice object-oriented syntax:

```cs
if (entity.IsAlive)
{
    entity.Destroy();
}
```

## Components

Components can be added to or removed from entities at any time.

The `Add` method adds a given component to an entity.  
Similarly to a `HashSet`, it returns `true` if the component is added and `false` if it is already present.

```cs
world.Add<Position>(entity); // Adds component without initializing data.
world.Get<Position>(entity) = new Position();

world.Set(entity, new Position()); // Adds component and sets its data.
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

## Queries

Queries are a way to iterate over entities and components without affecting other functionality or increasing memory usage.

The `World` itself is a query:

```cs
// Using a foreach to iterate over all entity IDs.
foreach (var entityId in world)
{
}

// Using ForEach method to do the same.
world.ForEach((int entityId) =>
{
});
```

To iterate components, you can use `ForEach` with extended parameters:

```cs
// Iterates only entities with at least Position and Velocity components.
world.ForEach((int entityId, ref Position position, ref Velocity velocity) =>
{
});
```

Same thing but with rich entities:

```cs
foreach (var entity in world.Entities)
{
}

world.ForEach((Entity entity) =>
{
});

world.ForEach((Entity entity, ref Position position, ref Velocity velocity) =>
{
});
```

### Filtering

Queries allow you to refine which entities are iterated by specifying included and excluded components:

```cs
var includeOnly = world.Include<Position, Velocity>();

var excludeOnly = world.Exclude<Renderer>();

var combined = world.Include<Position, Velocity>().Exclude<Renderer>();
```

Or you can do it manually:

```cs
// Super manual.
var include = new BitSet[] { world.BitSet<Position>(), world.BitSet<Velocity>() };
var exclude = new BitSet[] { world.BitSet<Renderer>() };
var filter = new Filter(include, exclude);
var query = new Query(world, filter);
```

```cs
// Builder-like.
var filter = new DynamicFilter(world)
	.Include<Position>()
	.Include<Velocity>()
	.Exclude<Renderer>();
var query = new Query(world, filter);
```

After defining a filtered query, you can iterate matching entities just like with the `World`:

```cs
foreach (var entityId in query)
{
}

foreach (var entity in query.Entities)
{
}

query.ForEach((int entityId) =>
{
});

query.ForEach((Entity entity) =>
{
});
```

You can further filter entities using `ForEach` with extended parameters:

```cs
// Iterate entities that have at least Position and Velocity and no Renderer.
world.Exclude<Renderer>().ForEach((int entityId, ref Position position, ref Velocity velocity) =>
{
});
```

And here is the full `foreach` form:

```cs
// Iterate over rich entities. (simpler)
foreach (var entity in world.Include<Position>().Exclude<Renderer>().Entities)
{
	ref var position = ref entity.Get<Position>();
	// ...
}

// Iterate over IDs with data sets. (faster)
var positions = world.DataSet<Position>();
foreach (var entityId in world.Include<Position>().Exclude<Renderer>())
{
	ref var position = ref positions.Get(entityId);
	// ...
}
```

### Extensions
The library includes several built-in extension methods to simplify some common operations with entities:

* Counting matching entities:
  ```cs
  world.Include<Position>().Count();
  ```
* Destroying matching entities:
  ```cs
  world.Exclude<Velocity>().Destroy();
  ```
* Filling a collection with matching entities:
  ```cs
  var entifiers = new List<Entifier>();
  world.Fill(entifiers);
  ```
* Fetching the first matching entity:
  ```cs
  // Returns first matching entity or Entity.Dead if none.
  var first = world.Include<Player>().FirstEntity();

  // Returns first matching entity ID or Constants.InvalidId if none.
  var firstId = world.Include<Player>().First();
  ```

### What is allowed during iterations

Overall, there are no restrictions, just a few behaviors to keep in mind:

* Nested queries of any depth are allowed.

* References to components are never invalidated until that component is removed.

* Creating entities and adding components is allowed.  
  It will not cause new matching entities to appear in the current query.

* Destroying entities and removing components is also allowed.  
  It can reduce the number of matching entities in the current query.

* You can only decrease the number of matching entities in the current query.  
  Even briefly removing and re-adding a component on the same entity will make it disappear from the current query.

## Systems

Systems allows you organize entity processing, making the architecture more manageable and complete.

The `Systems` class is separated from the `World` and can be instantiated like this:

```cs
var systems = new Systems();
```

### Basic System

To create a system that interacts with the `World`, inherit from the `WorldSystem` class:

```cs
public class SpawningSystem : WorldSystem
{
	public void DoSomething()
	{
		var entity = World.CreateEntity<Player>();
	}
}
```

### Registration

Working with systems happens in three phases: registration, building, and running.

To register systems, use one of the following methods:

```cs
systems.New<SpawningSystem>();           // Creates a system using the default constructor.
systems.Instance(new SpawningSystem());  // Adds a concrete system instance.
systems.New(() => new SpawningSystem()); // Registers a system using a factory delegate.
```

You can also pass `order` to all of them:

```cs
systems.New<SpawningSystem>(order: 0);
systems.Instance(new SpawningSystem(), order: -1);
systems.New(() => new SpawningSystem(), order: 0);

```

Systems with the same `order` are built in registration order.

### Building

Registration does not make systems immediately available for running. To run them, you must call `Build()`:

```cs
systems.Build(world);
```

Adding or removing registered systems after building does not invalidate already built systems.
The `Build()` method can be called multiple times to rebuild systems after any registration changes.

### Running

To call methods on built systems, you must first define these methods:

```cs
public interface IUpdate : ISystemMethod<IUpdate, float>
{
	void Update(float deltaTime);

	void ISystemMethod<IUpdate, float>.Run(float args) => Update(args);
}

public interface ICleanup : ISystemMethod<ICleanup>
{
	void Cleanup();

	void ISystemMethod<ICleanup>.Run() => Cleanup();
}
```

Now, a system can implement any number of these:

```cs
public class SpawningSystem : WorldSystem, IUpdate
{
	public void Update()
	{
		var entity = World.CreateEntity<Player>();
	}
}
```

And finally, you can run these methods at any time on built systems:

```cs
var deltaTime = 1f / 60;

systems.Run<IUpdate, float>(deltaTime);

systems.Run<ICleanup>();
```

### Advanced System Definition

If you don't want to use built-in `WorldSystem`, you can implement `ISystem` yourself:

```cs
public class MovementSystem : ISystem
{
	void ISystem.Build(int id, Allocator allocator)
	{
	}
}
```

# Storage

Component instances are stored in `DataSet`.
A `DataSet` is a specialized `BitSet` that contains all instances of a single component type along with the entity IDs they belong to.
Data arrays are paged to maintain pointer stability when adding items.
All sets store their items sparsely, and gaps are skipped efficiently using bitwise operations.

There are no restrictions on component types. However, unmanaged components are preferred and come with built-in support for rollbacks and serialization.

## Component Initialization

All components always reset their data to `default(T)` after being added or removed.  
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

## Component Copying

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

When tag is detected, it’s backed by a `BitSet` instead of a `DataSet`. The key difference is that a `BitSet` does not store any component data, only the entity IDs to which this component is added. So, there doesn't exist a way to `Get` instances of this component. Views will also throw if you try to retrieve their instances using `ForEach(ref T ...)` methods.  
On the other hand, less memory is used, mainly because there doesn't exist any instance of the component, no matter how many entities it is added to.

In general, none of the features offered by the library is affected, but for the ones that require to return actual instances.
Here are some tips for using tags:
- Use `world.BitSet<T>()` instead of `world.DataSet<T>()`.
- Avoid using `world.Get<T>()` or `world.Set<T>()` with tags.
- Avoid using tags as generic arguments in `ForEach(ref T ...)` methods.

This optimization can be disabled by setting `StoreEmptyTypesAsDataSets` to _true_ in `WorldConfig` when creating the `World`. In this case, tags are treated like all other types.
```cs
var world = new World(new WorldConfig() { StoreEmptyTypesAsDataSets = true; })
```