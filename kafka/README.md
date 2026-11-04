# Apache Kafka notes

A practical overview of Kafka's architecture, delivery model, configuration, and operational trade-offs, adapted from [anhthii/kafka-notes](https://github.com/anhthii/kafka-notes) and organized for this backend engineering playbook.

> **Version note:** Some source material describes ZooKeeper-based Kafka clusters and defaults from older Kafka versions. Modern Kafka supports KRaft mode, and defaults/configuration behavior may differ by release. Check the documentation for the Kafka version you operate.

## What Kafka is for

Apache Kafka is a distributed event-streaming platform. Producers write records to named topics, and consumers read them independently. Kafka persists records for a configured retention period, so consumers can process at their own pace or replay data. Common uses include event-driven messaging, activity tracking, metrics and logs, database-change streams, and stream processing.

Kafka is designed for high throughput and horizontal scaling. Batching, sequential disk I/O, and partitioning are central to its performance model. Kafka is not simply a queue: records remain available according to retention policy, and multiple consumer groups can read the same topic independently.

## Core concepts

- **Record:** A message consisting of a value and optional key, timestamp, and headers.
- **Topic:** A named stream of records.
- **Partition:** An ordered, append-only sequence of records within a topic. A topic is split into partitions to distribute storage and work across brokers. Ordering is guaranteed within a partition, not across the whole topic.
- **Offset:** A record's position within a partition. Consumers track offsets to resume reading.
- **Broker:** A Kafka server that stores partition replicas and serves client requests. A Kafka cluster is made up of brokers.
- **Producer:** An application that publishes records to topics.
- **Consumer:** An application that reads records from topics.
- **Consumer group:** Consumers cooperating to process a topic. Within a group, a partition is assigned to at most one consumer at a time; a consumer may own multiple partitions. Extra consumers beyond the partition count remain idle.
- **Replica:** A copy of a partition on another broker. The leader replica handles reads and writes; follower replicas replicate from the leader. In-sync replicas (ISRs) are sufficiently caught up to be eligible for certain durability and leader-election decisions.

### Keys, partitioning, and ordering

A producer can provide a key to control partition assignment. Records with the same key are normally routed to the same partition, preserving their relative order there. If no key is provided, partition selection follows the producer's configured partitioning strategy. Increasing partition count can increase parallelism, but changes to partitioning may affect key-to-partition mapping and ordering assumptions.

## Producer flow and reliability

A producer serializes the record key and value, chooses a partition, batches records for that partition, and sends requests to the partition leader. The broker acknowledges the write according to the producer's `acks` setting.

Important producer settings include:

- `bootstrap.servers`: Initial broker addresses used to discover the cluster; they do not need to list every broker.
- `acks`: The acknowledgement level. `0` does not wait for a broker acknowledgement; `1` waits for the leader; `all` waits for the required in-sync replicas. `acks=all` should be considered together with the topic/broker `min.insync.replicas` setting.
- `enable.idempotence`: Helps prevent duplicate writes caused by producer retries, subject to the Kafka client's configuration and version.
- `retries`: Retry behavior for transient errors. Configure alongside idempotence and in-flight request settings.
- `compression.type`: Compresses batches to reduce network and storage use at the cost of CPU.
- `batch.size` and `linger.ms`: Trade a small amount of latency for larger batches and improved throughput.
- `buffer.memory` and `max.block.ms`: Control producer buffering and how long sends may block when the buffer is full.

Choose settings based on the required durability, latency, throughput, and client version. No single `acks` value or retry configuration is right for every workload.

## Consumer groups, offsets, and delivery semantics

A consumer subscribes to topics and processes records in partition order. Kafka stores committed group offsets (in the internal offsets topic in standard deployments). On restart or reassignment, a consumer uses the committed offset to resume. When group membership or partition assignments change, a **rebalance** occurs; processing may pause while ownership is reassigned.

Offset settings and practices:

- `auto.offset.reset` applies when a group has no valid committed offset: common choices are `earliest` and `latest`; `none` fails instead of selecting a position.
- Automatic commits are convenient, but their timing relative to processing can cause records to be processed more than once or skipped after failures.
- Manual commits give applications more control. Commit only after the work represented by the offset is safely completed if avoiding data loss is important.
- Make handlers idempotent where possible, because retries and rebalances can result in repeated processing.

Typical delivery trade-offs:

- **At-most-once:** Commit before processing. A failure can lose work, but avoids retrying already committed records.
- **At-least-once:** Process, then commit. Work is not silently skipped in the normal failure path, but may be repeated; use idempotent processing or deduplication.
- **Exactly-once:** Requires a carefully designed transaction/idempotence workflow and has defined scope. Do not assume it automatically covers arbitrary external databases or side effects.

## Replication and durability

Each partition has one leader and may have follower replicas. Producers and consumers normally communicate with the leader. If a broker fails, the cluster can elect another eligible replica, depending on cluster state and configuration.

Replication factor, `min.insync.replicas`, and producer acknowledgements jointly determine write availability and durability. Higher replication improves resilience but consumes more storage and network capacity. With `acks=all`, writes can fail when the number of available in-sync replicas falls below the configured minimum; that is an intentional durability safeguard, not necessarily a producer defect.

## Retention, compaction, and storage

Kafka stores partition data in log segments. The active segment receives new records; older segments can be removed or compacted according to topic policy.

- **Delete retention:** Removes old data according to time and/or size limits. Consumers that fall behind beyond retention may no longer be able to read those records.
- **Log compaction:** Retains the latest known value for each key (with tombstones used to represent deletions), rather than retaining every update forever. It is useful for changelog/state topics and is not the same as ordinary time-based deletion.
- **Segment settings:** Segment size and roll time influence file management and when retention/compaction can take effect.

Plan disk capacity using incoming data rate, retention period, replication factor, and headroom. Disk throughput, network capacity, page cache, and partition distribution can all affect performance.

## Capacity and configuration considerations

Partition count is a key design choice, not a universal formula. More partitions can improve parallelism and allow more consumers in a group, but increase metadata, file handles, recovery/election work, and operational overhead. Estimate partition needs from throughput, desired consumer parallelism, broker capacity, and future growth; validate with load testing and monitor skew.

When configuring a topic or cluster, consider:

- Expected ingress/egress and retention requirements.
- Replication factor and failure tolerance.
- `min.insync.replicas` and producer acknowledgement policy.
- Consumer processing time, lag, and recovery time.
- Key distribution and the risk of hot partitions.
- Broker disk, memory/page cache, network, and file-handle capacity.

## Schema and data contracts

Kafka stores bytes; it does not inherently validate application schemas. Producers and consumers need compatible data contracts. A schema registry or equivalent governance can support schema evolution and compatibility checks. Decide how fields are added, removed, or changed so producers can evolve without unexpectedly breaking downstream consumers.

## Quick design checklist

1. Pick a key that preserves the ordering boundary the application actually needs.
2. Choose partition count based on measured throughput and consumer parallelism, not a fixed rule of thumb.
3. Set retention to cover the longest expected consumer outage and replay window, within storage limits.
4. Align `acks`, idempotence, retries, replication, and minimum ISR with durability requirements.
5. Commit consumer offsets in coordination with successful processing; make side effects safe to retry.
6. Monitor consumer lag, under-replicated partitions, broker disk/network health, and request latency.
7. Verify all behavior and defaults against the Kafka/client version in use.

## Further reading

- [Original Kafka notes by anhthii](https://github.com/anhthii/kafka-notes)
- [A more readable version of the original notes](https://anhthi.netlify.app/docs/architecture/message_queue/kafka)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
