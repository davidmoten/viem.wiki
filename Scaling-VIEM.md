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

To apply entity-state e to the system S, we want to effectively lock idA and idB because it may be changing the entity-states associated with them (e.g. via split or merge) in a consistent manner. We conditionally update valueA and valueB so that the associated entity-state priority queues on them include the new entity-state (it may already be there). If we update idA and idB successfully in this manner *and* the entity-state is the first in all the priority queues then we can proceed running the algorithm. When the algorithm finishes we reread valueA and valueB and update them so that the entity-state is removed from the head of the priority queues. If the values cannot be updated (the condition check fails for the write after N retries with a very small pause) or the entity-state is not the first in all the priority queues then the entity-state e is returned to the tail of the queue for reprocessing. Hmm has holes, will think more soon.

 



