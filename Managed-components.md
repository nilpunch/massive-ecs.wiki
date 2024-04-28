# Managed and unmanaged types

In C#, there is two main category of types: managed and [unmanaged](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/unmanaged-types).

A type is an unmanaged type if it's any of the following types:

- `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `nint`, `nuint`, `char`, `float`, `double`, `decimal`, or `bool`
- Any [enum](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum) type
- Any [pointer](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#pointer-types) type
- A [tuple](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-tuples) whose members are all of an unmanaged type
- Any user-defined [struct](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct) type that contains fields of unmanaged types only

In `Massive`, any type can be used as a component. Even classes will do.

In general, it is preferable to use unmanaged types as components. They are blittable and therefore can be saved in very efficient manner.  
But it doesn't really matter when using ECS without rollbacks. All types of components work just fine.

## Rollbacks for managed components

When you want to use rollbacks with managed components, there is a problem. By default, they are saved byte-by-byte, as any unmanaged type. But this means that we copy all the managed references, not the data that these references point to. So, the component data will not be saved and the rollbacks will not work correctly.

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

we define the method that will be used to perform component copying.  
In this example, a new list is allocated for each copy, which is not very good, so we can cache it:

```cs
public void CopyTo(ref Inventory other)
{
	other.Items ??= new List<int>();
	other.Items.Clear();
	other.Items.AddRange(Items);
}
```

And thats basically it.