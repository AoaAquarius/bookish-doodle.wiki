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

### Problems with Replication Lag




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