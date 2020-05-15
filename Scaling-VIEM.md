Given a VIEM System how would you practically scale the processing of entity-states?

Remember the algorithm does the following:

Given a system S and an entity-state e to resolve against S (mutation)
* find M which is the set of all entity-states in S that have one or more common identifiers with e
* { body of algorithm }
* output is M2 that replaces M in S

We clearly get into trouble processing multiple entity-states concurrently when the set M overlaps other sets M from the other entity-states. 

Using a relational database your first step might be to start a transaction that locks the members of M then replaces M with M2. However, relational databases are difficult to scale. An approach like sharding is tricky to use effectively because an entity-state may match against arbitrary other entity-states from any of the sharded partitions. The involvement of multiple nodes in the face of transactions requires a single master controller that limits the ability to scale.  

If we can't use locks then there are concurrent scenarios where S will no longer be consistent. In particular, different entity-states may carry overlapping identifiers (identifier uniqueness criterion). However, when this inconsistency occurs we know about it straight away. The concurrent processing of e1 and e2 got us in this situation and whichever finishes last is aware of it as long as we have conditional updates (scalable datastores exist that support conditional single item updates). At that point the processor is aware of e1 and e2 and can then reprocess those entity-states in turn by placing them in a special *resolver* queue which exists purely to resolve conflicting updates. There can be more than one of these resolver queues, it's just that e1 and e2 have to be on the same one to ensure ordered processing. Once e1 and e2 are processed serially (in whatever order) the system will be consistent again. This is a scalable implementation that offers *eventual consistency*.


