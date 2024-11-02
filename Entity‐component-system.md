# Overview

The ECS is designed as a set of containers that are used as needed, just like a `List` or any other container. It doesn't attempt in any way to take over on the user codebase, nor to control its main loop or process scheduling.

The core class can be instantiated like this:

```cs
var registry = new Registry();
```

It isn't necessary to announce the existence of a component type. When the time comes, just use it and that's all.

## Vademecum

The `Entity` type implements the concept of entity identifier. An entity (the E of an ECS) consists of an index and a generation. The index is used to retrieve data, while the generation ensures uniqueness when an index is reused.  
Interestingly, no data structure in the library actually requires the generation for functionality. All operations work exclusively with indices.

Components (the C of an ECS) are of any type, without any constraints. No need to register them nor their types.

Systems (the S of an ECS) are lambdas, enumerators, struct actions and so on. It's not required to announce them in any case and have no requirements.

# Basics

A `Registry` stores and manages entities and components.

Here is how to construct and to destroy entities:

```cs
// Creates a new entity with no components and returns its ID
int entityId = registry.Create();

// Destroys an entity and all its components
registry.Destroy(entityId);
```

The ID itself doesn’t uniquely identify the entity but is associated with one.
Here’s how to get the associated Entity identifier:

```cs
Entity entity = registry.GetEntity(entityId);
```

Or, you can create an entity directly in the first place:

```cs
Entity entity = registry.CreateEntity();
```

Components are assigned to or removed from entities at any time.
The `Assign<T>` method can initialize and assign the given component to an entity:

```cs
registry.Assign<Position>(entity);

// ...

registry.Assign(entity, new Position());
```