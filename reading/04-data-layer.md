# 04 · The Data Layer: Choose, Replicate, Split

**TL;DR:** Pick the store from the access pattern. Replicate for availability and read scale, and accept lag. Shard for write scale and size, and pick the key with care. Know what CAP actually says and where it bites.

---

## 1. Choose a store

Start from the top queries, not from a favorite database.

| Access pattern | Good fit | Example |
|---|---|---|
| Transactions, joins, constraints | Relational (SQL) | Orders, payments, inventory |
| Point lookups by key at huge scale | Key-value | Sessions, carts, feature flags |
| Writes by partition, reads by partition + time | Wide-column | Messages, activity logs, time series |
| Flexible nested records | Document | Product catalog, user settings |
| Full-text search, facets | Search index | Product search, log search |
| Relationships, multi-hop | Graph | Social graph, fraud rings |
| Large files | Object storage | Photos, video, backups |
| Similarity over embeddings | Vector index | Semantic search, RAG |

Saying "SQL vs NoSQL" is too coarse. Say: "Messages are written once and read by conversation in time order, so a wide-column store partitioned by conversation id and sorted by message id fits."

Many real systems use several stores, each for one job. That is fine, as long as you can say which is the source of truth.

---

## 2. Replicate

Replication copies data to several machines.

```mermaid
flowchart LR
  W[Writes] --> P[(Primary)]
  P -- async log --> R1[(Replica 1)]
  P -- async log --> R2[(Replica 2)]
  R[Reads] --> R1 & R2
```

| Model | How | Upside | Downside |
|---|---|---|---|
| Single leader | One primary takes writes, followers copy | Simple, no write conflicts | Primary is a write bottleneck; failover needed |
| Multi-leader | Several primaries (often one per region) | Local writes in each region | Write conflicts must be resolved |
| Leaderless | Any replica takes writes; quorums decide | High availability | Tunable but weaker consistency; repair needed |

**Replication lag** is the price of asynchronous replication. A user posts a comment, refreshes, and it is gone because the read hit a replica that is behind. Fixes:

- Read your own writes from the primary for a short window.
- Pin a user's reads to one replica.
- Track a version and wait for a replica that has caught up.

**Synchronous** replication avoids lag for acknowledged writes but makes every write wait for the slowest replica.

---

## 3. Split (shard)

Sharding spreads rows across machines by a **shard key**.

| Strategy | How | Good | Bad |
|---|---|---|---|
| Range | Key ranges per shard | Range scans | Hot spots on recent keys |
| Hash | hash(key) picks shard | Even spread | No range scans |
| Directory | Lookup table maps key to shard | Flexible moves | Extra lookup, another component |
| Geo | By region | Locality, residency rules | Uneven region sizes |

### Picking the key

- High cardinality (many distinct values).
- Even load (no celebrity keys taking 30% of traffic).
- Your top query hits one shard. "All messages in a conversation" wants conversation id as the key.

### Consistent hashing

With `hash(key) mod N`, adding one server moves almost every key. Consistent hashing places servers and keys on a ring; each key belongs to the next server clockwise. Adding a server moves only the keys in its slice. **Virtual nodes** (many points per server) smooth out the load and let bigger machines take more.

### Hot shards

Even a good key can produce a hot shard (one celebrity, one viral product). Options: add a random suffix to spread a hot key across shards and merge on read; cache that key; split the shard; give it dedicated hardware.

### Resharding

Plan for it. A common trick: create many **logical** shards (say 1,024) up front and map them to a few physical machines. Growing means moving logical shards, not rehashing data.

---

## 4. CAP and PACELC in plain words

- **CAP:** when the network partitions, a distributed store must choose between answering (availability) and refusing to answer with possibly stale data (consistency).
- **PACELC:** adds the normal case. Else (no partition), you trade **latency** against **consistency**. Synchronous replication is consistent but slower.

| Need | Lean toward |
|---|---|
| Bank balance, seat inventory | Consistency |
| Likes, view counts, feeds | Availability, eventual consistency |
| Shopping cart | Availability with merge on conflict |

### Quorums (leaderless)

With N replicas, write to W and read from R. If **W + R > N**, every read overlaps at least one replica with the latest write. N = 3, W = 2, R = 2 is a common balance.

---

## 5. Unique IDs

| Option | Pros | Cons |
|---|---|---|
| Auto-increment in one DB | Simple, ordered | Single bottleneck, leaks volume |
| UUID (random) | No coordination | 128 bits, not sortable, poor index locality |
| Ticket server / range allocation | Short, ordered blocks | Extra service (but cacheable) |
| Snowflake-style (time + machine + sequence) | 64-bit, roughly time-sorted, no coordination per ID | Clock skew handling, machine id assignment |

---

## Watch

- [SQL or NoSQL](https://www.loom.com/share/fa2b479a20124dc28dba2e77c5019989)
- [Replication](https://www.loom.com/share/77a281a9b02844839ffa55e9f49d8ef4)
- [Sharding and consistent hashing](https://www.loom.com/share/86e03a191e5d4b3f8f4d0f3a08995aab)
- [CAP in one picture](https://www.loom.com/share/949b796e6ccd4699bb5382980c394a7d)
- [Unique IDs at scale](https://www.loom.com/share/013455fa8fb5494085d122a2b1eaf078)
- [Inside a key-value store](https://www.loom.com/share/404dea76597742e099b89bf461cc720e)

## Practice

- [SD Coach · The Data Layer](https://app.toughtongueai.com/run/sd-coach-the-data-layer-6ae5ec07a813091933093caf/)
- [SD Coach · Distributed Storage](https://app.toughtongueai.com/run/sd-coach-distributed-storage-6ae5ead52c88ebb83ea85908/)
- [SD Mock · Design a Key-Value Store](https://app.toughtongueai.com/run/sd-mock-design-a-key-value-store-6ae5e7b62c88ebb83ea858cb/)
