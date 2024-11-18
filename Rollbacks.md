### How they work

Each `Massive` data structure contains a cyclic buffer of its states, allowing entire data to be copied or restored in one operation.  
The `MassiveRegistry` utilizes these data structures internally, providing the same ECS implementation but with rollback capabilities.
