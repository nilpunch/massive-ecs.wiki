## The uniqueness of entities is overrated

Typically, an _entity identifier_ consists of an index and a generation. In `Massive`, entity identifier is implemented by the `Entity` type. The index is used to retrieve data from arrays, while the generation ensures uniqueness after index reuse.

Upon closer inspection, you'll find that no data structure in the library actually needs the generation to function correctly. All operations work solely with indices.

And moreover, in many cases where you need to perform some atomic operation with entities, uniqueness is not required. During iteration, adding components, creating, or deleting entities - using just the index is often sufficient. However, using the full `Entity` identifier is required when, for example, temporarily storing entities for further operations with them.