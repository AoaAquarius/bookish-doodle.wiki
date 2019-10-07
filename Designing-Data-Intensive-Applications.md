# Chapter 5 Replication

There are several reasons why you might want to replicate data:
* To keep data geographically close to your users (and thus reduce latency)
* To allow the system to continue working even if some of its parts have failed (and thus increase availability)
* To scale out the number of machines that can serve read queries (and thus increase read throughput)

## Leaders and Followers

### Synchronous Versus Asynchronous Replication
It is impractical for all followers to be synchronous: any one node outage would cause the whole system to grind to a halt. In practice, if you enable synchronous replication on a database, it usually means that one of the followers is synchronous, and the others are asynchronous. If the synchronous follower becomes unavailable or slow, one of the asynchronous followers is made synchronous. This guarantees that you have an up-to-date copy of the data on at least two nodes: the leader and one synchronous follower. This configuration is sometimes also called semi-synchronous.

### Setting Up New Followers
1. Take a consistent snapshot of the leader's database at some point in time - if possible, without taking a lock on the entire database. Most databases have this feature, as it is also required for backups. In some cases, third-party tools are needed, such as _innobackupex_ for MySQL.

2. Copy the snapshot to the new follower node.

3. The follower connects to the leader and requests all the data changes that have happened since the snapshot was taken. This requires that the snapshot is associated with an exact position in the leader's replication log. That position has various names: for example, PostgreSQL calls it the _log sequence number_, and MySQL calls it the _binlog coordinates_.

4. When the follower has processed the backlog of data changes since the snapshot, we say it has _caught up_. It can now continue to process data changes from the leader as they happen.

### Handling Node Outages

Follower failure: Catch-up recovery
Leader failure: Failover
Failover can happen manually (an administrator is notified that the leader has failed and takes the necessary steps to make a new leader) or automatically. An automatic failover process usually consists of the following steps:
1. Determining that the leader has failed.
2. Choosing a new leader.
3. Reconfiguring the system to use the new leader.


### Implementation of Replication Logs

Statement-based replication
* Any statement that calls a non-deterministic function, is likely to generate a different value on each replica.
* Autoincrementing column must be executed in exactly the same order on each replica. This can be limiting when there are multiple concurrently executing transactions.
* Statements that may have side effects (triggers, stored procedures, user-defined functions) may result in different side effects on each replica.

Write-ahead log (WAL) shipping
* Used in PostgreSQL and Oracle.
* Describe the data on a very low level. It makes replication closely coupled to the storage engine. It is not possible to run different version of the database software on the leader and the followers.
   
Logical (row-based) log replication
* MySQL's binlog (when configured to use row-base replication) uses this approach.
* For an inserted row, the log contains the new values of all columns.
* For a deleted row, the log contains enough information to uniquely identify the row that was deleted.
* For an update row, the log contains enough information to uniquely identify the updated row, and at least the new values updated.

Trigger-based replication
* Application level.

## Problems with Replication Lag

The delay between a write happening on the leader and being reflected on a follower is called replication lag.

### Reading Your Own Writes

How can we implement read-after-write consistency?
* When reading something that the user may have modified, read it from the leader; otherwise, read it from a follower.
* Track the time of the last update and, for one minute after the last update, make all reads from the leader.
* The client can remember the timestamp of its most recent write - then the system can ensure that the replica serving any reads for that user reflects updates at least until that timestamp.

Additional issues to consider when we want to provide cross-device read-after-write consistency:
* The data storage for remembering the timestamp of the user's last update will need to be centralized.
* If your approach requires reading from the leader, you may first need to route requests from all of a user's devices to the same datacenter (different datacenters scenario).

### Monotonic Reads

Monotonic reads is a guarantee that user won't see any stale data when querying multiple times. It's a lesser guarantee than strong consistency, but a stronger guarantee than eventual consistency.

One way of achieving monotonic reads is to make sure that such user always makes their reads from the same replica (different users can read from different replicas). For example, the replica can be chosen based on a hash of the user ID, rather than randomly.However, if that replica fails, the user's queries will need to be rerouted to another replica.

### Consistent Prefix Reads

Consistent prefix reads says that if a sequence of writes happens in a certain order, then anyone reading those writes will see them appear in the same order.

One solution is to make sure that any writes that are causally related to each other are written to the same partition - but in some applications that cannot be done efficiently.


## Multi-Leader Replication

### Use Cases for Multi-Leader Replication
* Multi-datacenter operation (Performance, Tolerance of datacenter outages, Tolerance of network problems)
* Clients with offline operation
* Collaborative editing

### Handling Write Conflicts
There are various ways of achieving convergent conflict resolution:
* Give each write a unique ID (a timestamp, a long random number, a UUID, or a hash of the key and value), pick the write with the highest ID as the winner, and throw away the other writes. This implies data loss.
* Give each replica a unique ID, and let writes that originated at a higher-numbered replica always take precedence over writes that originated at a lower-numbered replica. This also implies data loss.
* Somehow merge the values together - e.g., order them alphabetically and then concatenate them (like B/C).
* Record the conflict in an explicit data structure that preserves all information, and write application code that resolves the conflict at some later time (perhaps by prompting the user).

With multi-leader replication, writes may arrive in the wrong order at some replicas. To order these events correctly, a technique called _version vectors_ can be used. However, conflict detection techniques are poorly implemented in many multi-leader replication systems. For example, at the time of writing, PostgreSQL BDR does not provide causal ordering of writes, and Tungsten Replicator for MySQL doesn't even try to detect conflicts.


## Leaderless Replication

### Read repair and anti-entropy
Two mechanisms are often used in Dynamo-style datastores:
* Read repair: stale nodes are detected by reading operation
* Anti-entropy: back-end job will find the differences and sync stale nodes.

### Quorums for reading and writing
If there are n replicas, every write must be confirmed by w nodes to be considered successful, and we must query at least r nodes for each read. You can think of r and w as the minimum number of votes required for the read or write to be valid. As long as w + r > n, we expect to get an up-to-date value when reading, because at least one of the r nodes we're reading from must be up to date.

### Sloppy Quorums and Hinted Handoff
In a use case that requires high availability and low latency, and that can tolerate occasional stale reads, sloppy quorums may apply. We accept writes anyway instead of meeting w, and write them to some nodes that are reachable but aren't among the n nodes. Once some of the original nodes recover from a failover, those writes will send to them from the sloppy quorums. This is called _hinted handoff_.

## Detecting Concurrent Writes
Whenever you have two operations A and B, there are three possibilities: either A happened before B, or B happened before A, or A and B are concurrent.

Note that the server can determine whether two operations are concurrent by looking at the version numbers - it does not need to interpret the value itself (so the value could be any data structure). The algorithm works as follows:
* The server maintains a version number for every key, increments the version number every time that key is written, and stores the new version number along with the value written.
* When a client reads a key, the server returns all values that have not been over-written, as well as the latest version number. A client must read a key before writing.
* When a client writes a key, it must include the version number from the prior read, and it must merge together all values that it received in the prior read.
* When the server receives a write with a particular version number, it can over-write all values with that version number or below (since it knows that they have been merged into the new value), but it must keep all values with a higher version number (because those values are concurrent with the incoming write).


# Chapter 6 Partitioning

The main reason for wanting to partition data is scalability.

## Partitioning of Key-Value Data

### Partitioning by Key Range

### Partitioning by Hash of Key

Consistent Hashing

### Skewed Workloads and Relieving Hot Spots

## Partitioning Secondary Indexes by Document

There are two main approaches to partitioning a database with secondary indexes: document-based partitioning and term-based partitioning.

Document-partitioned index is also know as a local index. Each partition is completely separate: each partition maintains its own secondary indexes, covering only the documents in that partition. It doesn't care what data is stored in other partitions. If you want to search for a second indexes, you need to send the query to all partitions, and combine all the results you get back.

Term-based partitioning is also known as a global index. A global index must also be partitioned, but it can be partitioned differently from the primary key index. As before, we can partition the index by the term itself, or using a hash of the term. Partitioning by the term itself can be useful for range scans (e.g., on a numeric property, such as the asking price of the car), whereas partitioning on a hash of the term gives a more even distribution of load.

The advantage of a term-partitioned index over a document-partitioned index is that it can make reads more efficient: rather than doing scatter/gather over all partitions, a client only needs to make a request to the partition containing the term that it wants. However, the downside of a term-partitioned index is that writes are slower and more complicated, because a write to a single document may now affect multiple partitions of the index. It would require a distributed transaction across all partitions affected by a write.

## Rebalancing Partitions

No matter which partitioning scheme is used, rebalancing is usually expected to meet some minimum requirements:
* After rebalancing, the load should be shared fairly between the nodes in the cluster.
* While rebalancing is happening, the database should continue accepting reads and writes.
* No more data than necessary should be moved between nodes, to make rebalacing fast and to minimize the network and disk I/O load.

### Strategies for Rebalancing
* How not to do it: hash mod N
* Fixed number of partitions: new node steals partitions from old nodes.
* Dynamic partitioning: split when the size is over a threshhold, merge when the size if below a threshhold.
* Partitioning proportionally to nodes: make the number of partitions proportional to the number of nodes - in other words, to have a fixed number of partitions per node. It is similar to consistent hashing.

## Request Routing
This is an instance of a more general problem called service discovery, which isn't limited to just databases.

On a high level, there are a few different approaches to this problem:

* Allow clients to contact any node. If that node owns the partition, it can handle the request; otherwise, it forwards the request to the appropriate node, receives the reply, and passes the reply along to the client.
* Use a routing tier to transfer the requests. The routing tier does not directly handle requests.
* Clients maintain the routing itself. Clients can directly contact partitions.

## Parallel Query Execution
The massively parallel processing (MMP) query optimizer breaks this complex query into a number of execution stages and partitions, many of which can be executed in parallel on different nodes of the database cluster. Queries that involve scanning over large parts of the dataset particularly benefit from such parallel execution.

# Chapter 7 Transactions

A transaction is a way for an application to group several reads and writes executed together into a logical unit.

## The Meaning of ACID

### Atomicity

### Consistency
The idea of ACID consistency is that you have certain statements about your data that must always be true - for example, in an accounting system, credits and debits across all accounts must always be balanced.

Atomicity, isolation, and durability are properties of the database, whereas consistency is a property of the application. The application may rely on the database's atomicity and isolation properties in order to achieve consistency, but it's not up to the database alone.

### Isolation

The database ensures that when the transactions have committed, the result is the same as if they had run serially, even though in reality they may have run concurrently.

### Durability

Durability is the promise that once a transaction has committed successfully, any data it has written will not be forgotten, even if there is a hardware fault or the database crashes.

## Isolation Levels

### Read Committed

The most basic level of transaction isolation is read committed. It makes two guarantees:
1. When reading from the database, you will only see data that has been committed (no dirty reads).
2. When writing to the database, you will only overwrite data that has been committed (no dirty writes).

Read committed does not prevent the race condition between two counter increments.

Implementing read committed: Most commonly, databases prevent dirty writes by using row-level locks: 

### Snapshot Isolation and Repeatable Read

Read skew: User see inconsistent snapshots. But if the user reloads the application, he/she will see consistent account balances. However some situations cannot tolerate such temporary inconsistency:
* Backups
* Analytic queries and integrity checks

Snapshot isolation is the most common solution to this problem. The idea is that each transaction reads from a consistent snapshot of the database - that is, the transaction sees all the data that was committed in the database at the start of the transaction. Even if the data is subsequently changed by another transaction, each transaction sees only the old data from that particular point in time.

# Chapter 8 The Trouble with Distributed Systems

## Differences between Cloud Computing and Supercomputing

Supercomputing: vertical scale, high cost, off-line, deterministic.

Cloud computing: horizontal scale, infinite scale by adding cheap nodes, on-line, non-deterministic.


The internet and most internal networks in datacenters are asynchronous packet networks. In this kind of network, one node can send a message (a packet) to another node, but the network gives no guarantees as to when it will arrive, or whether it  will arrive at all. If you send a request and expect a response, many things could go wrong:

Your request may have been lost (perhaps someone unplugged a network cable).
Your request may be waiting in a queue and will be delivered later (perhaps the network or the recipient is overloaded).
The remote node may have failed (perhaps it crashed or it was powered down).
The remote node may have temporarily stopped responding (perhaps it is experiencing a long garbage collection pause), but it will start responding again later.
The remote node may have processed your request, but the response has been lost on the network (perhaps a network switch has been misconfigured).
The remote node may have processed your request, but the response has been delayed and will be delivered later (perhaps the network or your own machine is overloaded)
IP, TCP, UDP

Network has unbounded delay. Consequently, there is no "correct" value for timeouts - they need to be determined experimentally.

## Unreliable Clocks

Monotonic Versus Time-of-Day Clocks


## Logical Clock

Google True Time API (time span)



## Fencing token (similar to a version control number)

## Byzantine Faults (some nodes are not telling the truth)

Weak forms of lying

* checksums
* sanity-checking inputs from end-users


## System Models in Reality

With regard to timing assumptions, three system models are in common use:

Synchronous model
Partially synchronous model (timing assumption may be shattered occasionally)
Asynchronous model (timing assumption not allowed)
Based on node failures, three most common system models are:

Crash-stop faults (failed nodes never come back)
Crash-recovery faults (failed nodes can come back, thus nodes mush have stable storage that saves states)
Byzantine faults


# Chapter 9 Consistency and Consensus

## Linearizability (strong consistency)

The basic idea behind linearizability is simple: to make a system appear as if there is only a single copy of the data.

Serializability (isolation property of transactions) and Linearizability (recency guarantee on reads and writes of a register, snapshot isolation is not linearizable)

Use cases for linearizability:

Locking and leader election: one way of electing a leader is to use a lock: every node that starts up tries to acquire the lock, and the one that succeeds becomes the leader. All nodes must agree which node owns the lock, otherwise it is useless.
Constraints and uniqueness guarantees: race conditions happen on updating a single object. All nodes must agree on the new value.
Cross-channel timing dependencies: for example, race conditions between web server uploading a file and message queue delivering a message.
Linearizability is slow.

## Ordering Guarantees

Ordering helps preserve causality.

The causal order is not a total order.

Linearizability provides total order. Causality provides partial order.

Causal consistency is weaker than linearizability. However, it is the strongest possible consistency model that does not affect performance.

Capturing causal dependencies: (make sure the sequential number for the cause is always smaller than the effect)

version vectors
sequence numbers
timestamps (logical clock)
Noncausal sequence number generators (multi-leader or leaderless)

Each node can generate its own independent set of sequence numbers. It may apply a node identifier.
Attach a timestamp from a time-of-day clock to each operation.
Preallocate blocks of sequence numbers.
Lamport timestamp (consistent with causality): use a counter, node id pair. The one has the greater counter value is the greater timestamp. If the counter values are the same, the one with the greater node ID is the greater timestamp.
Total order broadcast

Use cases:

Concurrently updating a single object.
Database replication
Serializable transactions
Lock service that provides fencing tokens
Informally, it requires that two safety properties always be satisfied:

Reliable delivery: no messages are lost, if a message is delivered to one node, it is delivered to all nodes.
Totally ordered delivery: messages are delivered to every node in the same order.
Difference between total order broadcast and linearizability

total order broadcast is asynchronous, messages are guaranteed to be delivered reliably in a fixed order.
linearizability is a recency guarantee, a read is guaranteed to see the latest value written.


## Distributed Transactions and Consensus

Use cases: 1. Leader election in a single-leader replication. 2. Atomic commit

Atomic Commit and two-phase commit

In a single node database system, making the transaction to be atomic is easy. There are 3 steps during a transaction: write-ahead log, execute transaction, commit record. If database is out of service due to a crash, it will recover by reading the logs. If it don't see a commit record, no matter what process has been done for the transaction (even if it has been already done), it will roll back all the operations done by the transaction.

Two-phase commit is an algorithm applying to atomic commit for multiple nodes. It uses a new component that does not normally appear in single-node transactions: a coordinator(also known as transaction manager). A 2PC(two-phase commit) begins with the application reading and writing data on multiple database nodes, as normal. We call these database nodes participants in the transaction. When the application is ready to commit, the coordinator begins phase 1: it sends a prepare request the each of the nodes, asking them whether they are able to commit. The coordinator then tracks the responses from the participants: If all participants reply "yes", indicating they are ready to commit, then the coordinator sends out a commit request in phase 2, and the commit actually takes place. If any of the participants replies "no", the coordinator sends an abort request to all nodes in phase 2.

Before coordinator sends out commit or abort, it will record the decision. This is called the commit point. No going back if decision has been made.


Distributed Transactions in Practice

Database-internal distributed transactions

Heterogeneous distributed transactions(messaging system and database together to make a transaction)

XA(short for extended Architecture) is a standard for implementing two-phase commit across heterogeneous technologies.



Fault-Tolerant Consensus

A consensus algorithm must satisfy the following properties:

Uniform agreement: No two nodes decide differently.

Integrity: No node decides twice.


# Chapter 11 Stream Processing

Differences between batch processing and stream processing:

The input is bounded for batch processing while unbounded for stream processing.

Batch processing can be repeated running while stream processing(JMS/AMQP style messaging) cannot.



JMS/AMQP style of message broker: suits the situations where messages may be expensive to process and you want to parallelize processing on a message-by-message basis, and where message ordering is not so important.

Log-based style of message broker(Apache Kafka, Amazon Kinesis Streams, Twitter's DistributedLog): works well for the situations with high message throughput, where each message is fast to process and where message ordering is important.



With the data in the stream, you have three options:

1. you can take the data in the events and write it to a database, cache, search index, or similar storage system, from where it can then be queried by other clients.
2. you can push the events to users in some way, for example by sending email alerts or push notifications. In this case, human is the ultimate consumer of the stream.
3. you can process one or more input streams to produce one or more output streams.
Uses of Stream Processing:

Stream processing has long been used for monitoring purposes, where an organization wants to be alerted if certain things happen. For example:

* Fraud detection systems need to determine if the usage patterns of a credit card have unexpectedly changed, and block the card if it is likely to have been stolen.
* Trading systems need to examine price changes in a financial market and execute trades according to specified rules.
* Manufacturing systems need to monitor the status of machines in a factory, and quickly identify the problem if there is a malfunction.
* Military and intelligence systems need to track the activities of a potential aggressor, and raise the alarm if there are signs of an attack.


Stream Joins

* Stream-stream join: a stream processor needs to maintain state, for example, all the events that occurred in the last hour, indexed by session ID.
* Stream-table join: copy a snapshot of the database to the server running the stream processor and deal with the join logic locally.
* Table-table join: 


Fault Tolerance

Microbatching and checkpointing 

Idempotence: exact-once mechanism (keep states)