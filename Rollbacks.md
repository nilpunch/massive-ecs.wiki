# Massive classes

For each data structure like `SparseSet`, `DataSet<T>`, or `Entities`, there is a corresponding _Massive_ version:

- `MassiveSparseSet`
- `MassiveDataSet<T>`
- `MassiveEntities`

The _Massive_ versions extend the functionality of their base classes, providing the same API with added rollback capabilities.

To use these data structures with a `Registry`, you can use the `MassiveRegistry` class:

```cs
var registry = new MassiveRegistry();
```

It is fully backward-compatible with the standard `Registry` class, just like all other _Massive_ classes are with their standard counterparts.

# Save/Rollback API

Here’s how to use the Massive classes for saving and rolling back frames.  
The term "frames" refers to snapshots of states.

## Saving the current state

Use the `SaveFrame()` method to save the current state:

```cs
var set = new MassiveSparseSet();

// Make changes
set.Assign(0);
set.Assign(1);

// Save the current state
set.SaveFrame();
```

## Rolling back to a previous state

To rollback to the most recent saved state, use the `Rollback(frames)` method:

```cs
// Make more changes
set.Unassign(0);
set.Assign(2);

// Restore everything to the last SaveFrame() call
set.Rollback(0);

// You can call this repeatedly, it does not erase the last saved frame
set.Rollback(0);
```

## Rolling back beyond the last saved frame

To rollback further than the last saved frame, pass a value greater than `0` to `Rollback(frames)`:

```cs
// Make more changes again
set.Unassign(0);
set.Assign(2);

// Save the state
set.SaveFrame();

// Restore to the previous SaveFrame() call.
// This also erases the most recent saved frame
set.Rollback(1);
```

## Checking available rollback frames

To check how many frames you can rollback, use the `CanRollbackFrames` property:

```cs
var canRollbackFrames = set.CanRollbackFrames;

// Calling Rollback() with this value restores to the oldest saved frame.
// Using a value greater than this will throw an error
set.Rollback(canRollbackFrames);
```

**Note:** `CanRollbackFrames` can be negative if there are no saved frames. Calling `Rollback()` in this state will throw an error. To avoid this, ensure at least one saved frame exists immediately after creating a _Massive_ object:
```cs
var set = new MassiveSparseSet();
set.SaveFrame(); // Save an initial empty frame to enable rollbacks
```

# Managed components

In `Massive`, any type can be used as a component. Even classes will do. But there are some differences in their rollbacks.

## Managed and unmanaged types

In C#, there is two main category of types: managed and [unmanaged](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/unmanaged-types).

A type is an unmanaged type if it's any of the following types:

- `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `nint`, `nuint`, `char`, `float`, `double`, `decimal`, or `bool`
- Any [enum](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum) type
- Any [pointer](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#pointer-types) type
- A [tuple](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-tuples) whose members are all of an unmanaged type
- Any user-defined [struct](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct) type that contains fields of unmanaged types only

Prefer to use unmanaged types as components whenever possible. They are blittable and therefore can be saved in very simple and efficient manner, what can not be said about managed components.

## Rollbacks for managed components

By default, managed components are copied by value, which means the references themselves are copied, not the actual data they point to. As a result, the component's data isn’t preserved, and rollbacks won’t work correctly.

To use rollbacks with managed types, `Massive` provides the `ICopyable<T>` interface. This allows you to define exactly how a component is copied.  
Here’s an example:

```cs
public struct Inventory : ICopyable<Inventory>
{
	public List<int> Items;

	public void CopyTo(ref Inventory other)
	{
		other.Items = new List<int>(Items);
	}
}
```

In this example, the `CopyTo` method creates a new list for each copy, which works but isn’t very efficient.  
To improve this, we can reuse an existing list like this:

```cs
public void CopyTo(ref Inventory other)
{
	other.Items ??= new List<int>();
	other.Items.Clear();
	other.Items.AddRange(Items);
}
```

---

To use built-in managed types as rollback components, such as `string`, `List<T>`, `Type`, etc., it is recommended to create a wrapper component that implements ICopyable<T> and name it according to the specific use case of the component.