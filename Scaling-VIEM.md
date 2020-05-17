Given a VIEM System how would you practically scale the processing of entity-states?

Remember the algorithm does the following:

Given a system S and an entity-state e to resolve against S (mutation)
* find M which is the set of all entity-states in S that have one or more common identifiers with e
* { body of algorithm }
* output is M2 that replaces M in S

## Strong consistency
If we desire a strongly consistent System (with identifier uniqueness across entity-states) then we clearly get into trouble processing multiple entity-states concurrently when the set M overlaps other sets M from the other entity-states. 

Using a relational database your first step might be to start a transaction that locks the members of M then replaces M with M2. However, relational databases are difficult to scale. An approach like sharding is tricky to use effectively because an entity-state may match against arbitrary other entity-states from any of the sharded partitions. The involvement of multiple nodes in the face of transactions requires a single master controller that limits the ability to scale.  

## Eventual consistency
If we can't support multi-item consistent updates then there are concurrent scenarios where S will no longer be consistent. In particular, different entity-states may carry overlapping identifiers (identifier uniqueness criterion). 
### Conditional writes and a Resolver queue
If our datastore supports conditional writes and we use them for updating information about identifiers then when an inconsistent situation occurs we know about it straight away. The concurrent processing of e1 and e2 got us in this situation and whichever finishes last is aware of it. At that point the processor is aware of e1 and e2 and can then reprocess those entity-states in turn by placing them in a special *resolver* queue which exists purely to resolve conflicting updates serially. Once e1 and e2 are processed serially (in whatever order) the system will be consistent again. This is an implementation that offers *eventual consistency* and is generally scalable as long as contention (update conflicts) is relatively uncommon (worst case is all new entity-states end up on the resolver queue!).

DynamoDB and Cassandra support conditional writes and are both horizontally scalable datastores. Conditional write can involve significant overhead. Some advice re Cassandra is that conditional write is something you only want happening occasionally to keep performance good (TODO find some numbers about this!).


