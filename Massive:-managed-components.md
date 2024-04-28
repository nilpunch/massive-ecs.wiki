# Managed and unmanaged types

In C#, there is two main category of types: managed and [unmanaged](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/unmanaged-types).

A type is an unmanaged type if it's any of the following types:

- `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `nint`, `nuint`, `char`, `float`, `double`, `decimal`, or `bool`
- Any [enum](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum) type
- Any [pointer](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code#pointer-types) type
- A [tuple](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-tuples) whose members are all of an unmanaged type
- Any user-defined [struct](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct) type that contains fields of unmanaged types only

Mainly, it is preferable to use unmanaged types as components. They are blittable and therefore can be saved in very efficient manner.  
But it doesn't really matter when using ECS without rollbacks. Managed types also work just fine.

## Rollbacks for managed components

When you want to use rollbacks, it is very different story for managed components. By default, they are saved byte-by-byte, as any unmanaged type. But this means that we copy all the managed references, not the data that these references point to. So, the component data isn't going to be saved and rollbacked properly.

To overcome this, we need to move from blitting to some custom saving. `Massive` provides `IManamged<T>` interface for this job.