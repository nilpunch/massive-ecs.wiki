### How they work

Each `Massive` data structure contains a cyclic buffer of its states, allowing entire data to be copied or restored in one operation.  
The `MassiveRegistry` utilizes these data structures internally, providing the same ECS implementation but with rollback capabilities.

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

By default, managed components are copied bitwise, just like any blittable type. But this means that we copy all the managed references, not the data that these references point to. So, the components data will not be saved and the rollbacks will not work properly.

To use rollbacks with managed types, `Massive` provides `IManaged<T>` interface, that allow you to customize saving of the component:

```cs
public struct Inventory : IManaged<Inventory>
{
	public List<int> Items;

	public void CopyTo(ref Inventory other)
	{
		other.Items = new List<int>(Items);
	}
}
```

We define the method that will be used to perform component copying.  
In this example, a new list is allocated for each copy, which is not very good, so we can cache it:

```cs
public void CopyTo(ref Inventory other)
{
	other.Items ??= new List<int>();
	other.Items.Clear();
	other.Items.AddRange(Items);
}
```

---

If you want to use some built-in managed types as rollback components, such as `string`, `List<T>`, `Type` etc. I would rather suggest you create a wrapper component that implements `IManaged<T>` and name it according to your use case of this component.

Currently I have no plans to add individual customization features to the registry sets. But this is a subject for revision in the future.