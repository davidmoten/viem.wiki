Given a VIEM System how would you practically scale the processing of entity-states?

Remember the algorithm does the following:

Given a system S and an entity-state e to resolve against S (mutation)
* find M which is the set of all entity-states in S that have one or more common identifiers with e
* { body of algorithm }
* output is M2 that replaces M in S

We clearly get into trouble processing multiple entity-states concurrently when the set M overlaps other sets M from the other entity-states. 

Using a relational database your first step might be to start a transaction that locks the members of M then replaces M with M2. However, relational databases are difficult to scale. An approach like sharding is tricky to use effectively because an entity-state may match against arbitrary other entity-states from any of the sharded partitions. The involvement of multiple nodes in the face of transactions requires a single master controller that limits the ability to scale. 

## Scalable distributed locks
Scalable distributed locks exist at the level of a single item. Can we use one of these services as the building block of a distributed lock across multiple items?

Imagine that entity-states are on a single queue and multiple consumer threads/processes are reading from the queue so that concurrent processing of batches of entity-states are occurring. 

Consider an entity-state e that is has identifiers idA = valueA, idB = valueB. Suppose we have a key-value datastore that supports atomic conditional writes (only update if current value is blah). Let's store in the value field of idA not only valueA but also a pointer to the matching entity-state in the system S and a priority queue of entity-states that want to lock idA for use while processing. The priority queue will be ordered based on timestamp (assume the metadata includes timestamp) and then some deterministic strict ordering of entity-states using the identifiers.

 



