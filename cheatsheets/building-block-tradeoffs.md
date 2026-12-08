# Cheatsheet · Building-Block Trade-offs

One table per decision you will make in almost every round. Each row: when to pick it, and what it costs. Saying the cost is what earns the credit.

## Data stores

| Store | Pick when | Cost |
|---|---|---|
| Relational (SQL) | Transactions, joins, constraints, moderate scale | Harder to scale writes horizontally |
| Key-value | Point lookups at huge scale, simple values | No joins, limited queries |
| Wide-column | Write-heavy, query by partition + sort key (messages, events) | Must design tables around queries |
| Document | Nested, evolving records read as a whole | Cross-document consistency is weaker |
| Search index | Full-text, ranking, facets | Eventually consistent copy; reindex cost |
| Graph | Multi-hop relationship queries | Niche ops skills; sharding is hard |
| Object storage | Large blobs, cheap durable storage | Higher latency; no queries |
| Vector index | Similarity search over embeddings | Approximate results; memory-heavy |
| In-memory cache | Sub-ms reads of hot data | Volatile; consistency with source |

## Consistency and replication

| Choice | Pick when | Cost |
|---|---|---|
| Strong consistency | Money, inventory, uniqueness | Higher latency; less available during partitions |
| Eventual consistency | Feeds, likes, counters, presence | Stale reads; conflict handling |
| Single leader | Most apps; simple writes | Write bottleneck; failover |
| Multi-leader | Writes in several regions | Conflict resolution |
| Leaderless + quorums | High availability KV stores | Tuning W/R; repair mechanisms |
| Sync replication | Zero data loss on failover | Every write waits for replicas |
| Async replication | Low write latency | Lag; RPO above zero |

## Sharding

| Strategy | Pick when | Cost |
|---|---|---|
| Hash | Even spread of point lookups | No range queries |
| Range | Range scans by key or time | Hot spots on newest range |
| Directory | Need to move tenants freely | Extra lookup service |
| Geo | Locality or data residency | Uneven shard sizes |
| Consistent hashing | Nodes join and leave often | Needs virtual nodes for balance |

## Caching

| Pattern | Pick when | Cost |
|---|---|---|
| Cache-aside | General read-heavy data | Stale until invalidated; first read is slow |
| Read-through | Want caching hidden from app code | Cache library or service owns loading |
| Write-through | Reads right after writes must be fresh | Slower writes |
| Write-back | Absorb write bursts | Data loss if cache dies |
| CDN | Static and media content, global users | Invalidation; cost per GB |
| Local in-process cache | Extremely hot keys | Per-instance staleness; memory per host |

## Communication

| Option | Pick when | Cost |
|---|---|---|
| REST | Public APIs, broad compatibility | Chatty for complex reads |
| gRPC | Internal service-to-service, streaming | Browser support needs a proxy |
| GraphQL | Many clients need different shapes | Caching and query cost control |
| Polling | Rare updates, simple clients | Wasted requests, delay |
| Server-sent events | Server-to-client streams (scores, tokens) | One direction only |
| WebSockets | Two-way real time (chat, games, voice) | Stateful connections to manage |
| Webhooks | Notify third parties | Retries, signing, endpoint failures |

## Async

| Option | Pick when | Cost |
|---|---|---|
| Work queue | Background jobs, one consumer each | No replay; duplicates on retry |
| Pub/sub | Fan out events to many services | Delivery semantics vary |
| Partitioned log | Replay, ordering per key, stream processing | Partition planning; consumer lag |
| Batch processing | Large periodic jobs, full recompute | Hours of latency |
| Stream processing | Seconds-fresh results | Late events, state management |

## Load balancing

| Option | Pick when | Cost |
|---|---|---|
| Layer 4 | Raw speed, any TCP/UDP protocol | No HTTP-aware routing |
| Layer 7 | Path or header routing, TLS termination | More CPU per request |
| Round robin | Uniform requests | Ignores server load |
| Least connections | Long or uneven requests | Needs connection tracking |
| Consistent hash | Cache or session affinity | Uneven if keys are skewed |
| DNS / geo routing | Multi-region | Slow to change (TTL caching) |

## Concurrency control

| Option | Pick when | Cost |
|---|---|---|
| Pessimistic lock | High contention, short critical section | Blocking; deadlock risk |
| Optimistic (version check) | Low contention | Retries under contention |
| Conditional update | Single-row state changes (seat, driver) | Only covers one row |
| Distributed lock | Coordinating across services | Lease expiry and fencing complexity |
| Saga | Multi-service workflows | Compensating actions to design |

## IDs

| Option | Pick when | Cost |
|---|---|---|
| DB auto-increment | Small scale, one database | Bottleneck; guessable |
| UUID v4 | No coordination needed | Large; not sortable |
| Range allocation | Short IDs at high rates | Allocator service |
| Snowflake-style | Sortable 64-bit IDs across machines | Clock skew handling |

---

Read: [reading/02-scaling-and-building-blocks.md](../reading/02-scaling-and-building-blocks.md) · [reading/04-data-layer.md](../reading/04-data-layer.md)

Practice: [SD Coach · Building Blocks](https://app.toughtongueai.com/run/sd-coach-building-blocks-6ae5ebc2a813091933093ca5/) · [SD Coach · The Data Layer](https://app.toughtongueai.com/run/sd-coach-the-data-layer-6ae5ec07a813091933093caf/)
