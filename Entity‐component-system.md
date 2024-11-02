## The uniqueness of entities is overrated

In `Massive`, an _entity identifier_ consists of an index and a generation, and it's implemented by the `Entity` type. The index is used to retrieve data from arrays, while the generation ensures uniqueness when an index is reused.

Interestingly, no data structure in the library actually requires the generation for functionality. All operations work exclusively with indices.

In many cases, uniqueness is unnecessary for atomic operations with entities. For tasks like iterating, adding components, or creating and deleting entities, using only the index is often sufficient. However, the full Entity identifier becomes essential when entities are temporarily stored for further processing.