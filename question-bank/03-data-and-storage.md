# 03 · Data Layer and Distributed Storage

**What this tests:** whether you choose a store from the access pattern, not from habit, and whether you understand what happens when data is copied and split across machines. Every design prompt touches this; some prompts (key-value store, Dropbox) are entirely about it.

**Concepts:** SQL vs NoSQL, indexes, replication (leader-follower, multi-leader, leaderless), replication lag, sharding keys, hot shards, consistent hashing, quorums, CAP and PACELC, conflict resolution, object storage, chunking and dedupe.

---

## Answer framework: data decisions in four questions

1. **What are the access patterns?** List the top 3 queries. Point lookups, range scans, joins, full-text, time series?
2. **What consistency does each need?** Money and inventory need strong. Likes and view counts can be eventual.
3. **How big and how hot?** Size per year, QPS per key, skew. This decides replication and sharding.
4. **What is the shard key?** It must spread load evenly and keep the top query on one shard.

Then say what you give up. Every choice here has a cost.

---

## Warm-up

1. **SQL or NoSQL for a user profile service? For an orders service? Why might the answers differ?**
   Tests: relational integrity, transactions, flexible schema, access patterns.
2. **What is replication lag, and when would a user notice it?**
   Tests: read-your-writes, async replication, routing reads to the leader.
3. **Explain CAP using one concrete example where you would pick availability over consistency.**
   Tests: partitions, eventual consistency, user-visible effects.
4. **What makes a good shard key? Give one good and one bad key for a chat app.**
   Tests: cardinality, even distribution, query locality.
5. **Why does `hash(key) mod N` hurt when you add a server?**
   Tests: rehashing cost, motivation for consistent hashing.
6. **When would you add a secondary index, and what does it cost?**
   Tests: read speed vs write amplification, global vs local indexes in sharded stores.

## Core

7. **Design a distributed key-value store like Dynamo or Cassandra.**
   Tests: consistent hashing, virtual nodes, replication factor, quorums, gossip, hinted handoff, anti-entropy.
8. **With N = 3 replicas, which W and R values give you strong reads? What does each choice cost?**
   Tests: W + R > N, latency vs durability, availability under failure.
9. **Two clients write the same key at the same time on different replicas. How does your store resolve it?**
   Tests: last-write-wins, vector clocks, application-level merge, CRDTs.
10. **Design Dropbox: upload, sync across devices, share folders.**
    Tests: chunking, content hashing, dedupe, metadata DB, notification of changes, conflict copies.
11. **A user edits a 2 GB file and changes 1 MB. How much data should cross the network?**
    Tests: block-level delta sync, rolling hash, chunk manifests.
12. **One shard holds a celebrity's data and runs at 10x the load of others. Fix it.**
    Tests: hot partitions, key salting, splitting, caching, read replicas.
13. **Design a unique ID generator that outputs roughly time-sorted 64-bit IDs at 1 million per second.**
    Tests: Snowflake layout (timestamp, machine, sequence), clock skew, machine id assignment.
14. **How do you reshard a live database from 8 shards to 32 with no downtime?**
    Tests: double writes, backfill, cutover, logical shards mapped to physical hosts.
15. **Where do you store 10 PB of user photos, and how do you keep a lost disk from losing photos?**
    Tests: object storage, replication vs erasure coding, durability math.

## Advanced

16. **Your KV store must survive a full data center loss with no data loss for acknowledged writes. What changes?**
    Tests: cross-DC synchronous replication, latency cost, quorum placement.
17. **How does a node that was down for two hours catch up without a full copy?**
    Tests: hinted handoff, Merkle trees, read repair.
18. **Design the storage engine for a write-heavy time series workload.**
    Tests: LSM trees vs B-trees, compaction, write amplification, downsampling.
19. **Two users edit the same file offline in Dropbox and reconnect. What does each see?**
    Tests: version vectors, conflict detection, conflicted-copy strategy.
20. **Pick a database for a global leaderboard with 100 million players updated in real time.**
    Tests: sorted sets, sharding a ranking, approximate ranks, top-N caching.

---

## Worked example: key-value store (outline)

- **Scope:** `put(key, value)`, `get(key)`. Values under 1 MB. Highly available, tunable consistency, scale to hundreds of nodes.
- **Partitioning:** consistent hashing ring with virtual nodes so load evens out and adding a node moves only a small slice of keys.
- **Replication:** each key lives on the next N distinct nodes clockwise (N = 3 is common).
- **Consistency:** client picks W and R. W = 2, R = 2 with N = 3 overlaps, so reads see the latest acknowledged write. W = 1, R = 1 is fast but may read stale data.
- **Conflicts:** version each write. Vector clocks detect concurrent writes; the client or a merge rule resolves them. Simpler option: last-write-wins with the risk of silently dropping one write.
- **Failures:** gossip spreads membership; a stand-in node holds writes for a down node (hinted handoff); Merkle trees compare replicas cheaply and repair differences.
- **Write path on a node:** append to a commit log, write to an in-memory table, flush to sorted files, compact later.

## Worked example: picking a store in 60 seconds

| Data | Pattern | Pick | Why |
|---|---|---|---|
| Orders and payments | Transactions, joins | Relational DB | Strong consistency, constraints |
| Chat messages | Write-heavy, read by conversation and time | Wide-column store | Partition by conversation, sort by time |
| Session tokens | Point lookup, short TTL | In-memory KV | Speed, built-in expiry |
| Photos and video | Large blobs | Object storage + CDN | Cheap, durable, offloads bandwidth |
| Product search | Full text, facets | Search index | Inverted index, ranking |
| Social graph | Multi-hop traversal | Graph DB or adjacency lists in KV | Traversal cost |

---

**Practice this live:** [SD Mock · Design a Key-Value Store](https://app.toughtongueai.com/run/sd-mock-design-a-key-value-store-6ae5e7b62c88ebb83ea858cb/) · [SD Mock · Design Dropbox](https://app.toughtongueai.com/run/sd-mock-design-dropbox-67aecdce99c8b68a630f759a/)

Learn first with a coach: [SD Coach · The Data Layer](https://app.toughtongueai.com/run/sd-coach-the-data-layer-6ae5ec07a813091933093caf/) · [SD Coach · Distributed Storage](https://app.toughtongueai.com/run/sd-coach-distributed-storage-6ae5ead52c88ebb83ea85908/) · [SD Coach · File Sync: Dropbox and Google Drive](https://app.toughtongueai.com/run/sd-coach-file-sync-dropbox-and-google-drive-6ae5eca959cfb2ce2aea46dc/)

Read next: [reading/04-data-layer.md](../reading/04-data-layer.md)
