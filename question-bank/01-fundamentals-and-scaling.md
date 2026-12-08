# 01 · Fundamentals, Scaling and Estimation

**What this tests:** whether you can take a vague prompt, size it, and grow a design from one server to many without hand-waving. These questions show up as warm-ups, as the first ten minutes of a bigger prompt, or as follow-ups ("what if traffic grows 10x?").

**Concepts:** requirements, back-of-the-envelope math, stateless tiers, load balancing, caching, CDNs, replicas, sharding, queues, API styles.

---

## Answer framework: SCALE-UP

| Step | Ask yourself |
|---|---|
| **S**cope | Who uses it, which 2–3 features, read/write ratio, latency target |
| **C**ount | DAU, average and peak QPS, storage per year, bandwidth |
| **A**rchitect | Simplest design that works: client, API, service, store |
| **L**oad | Where does it break first? Which number tells you? |
| **E**volve | Add one component at a time, each tied to a specific bottleneck |
| **U**p-time | What dies, and what happens when it does? |
| **P**rove | Restate the design and the trade-offs you made |

Quick numbers: see [cheatsheets/latency-and-powers-of-two.md](../cheatsheets/latency-and-powers-of-two.md) and [cheatsheets/estimation-formulas.md](../cheatsheets/estimation-formulas.md).

---

## Warm-up

1. **You have one server running a web app and its database. Traffic doubles every month. Walk me through the next five changes you make, in order.**
   Tests: separating DB from app tier, load balancer, stateless web tier, read replicas, cache.
2. **Estimate the QPS and yearly storage for a service with 10 million daily users who each post twice and read 50 items a day.**
   Tests: DAU to QPS, read/write ratio, peak factor, storage per record.
3. **What does "stateless web tier" mean, and why does it matter for scaling?**
   Tests: session storage, horizontal scaling, load balancer choice.
4. **When would you put a CDN in front of your app? What would you not put on it?**
   Tests: static vs dynamic content, cache headers, invalidation, cost.
5. **REST, gRPC, or GraphQL for a public mobile API? Defend your choice.**
   Tests: API styles, payload size, versioning, client flexibility.
6. **Explain the difference between latency and throughput with an example from a system you know.**
   Tests: fundamentals, queuing, batching.

## Core

7. **Design the caching layer for a product catalog read 1,000 times for every write. What is your eviction policy and how do you keep it fresh?**
   Tests: cache-aside vs read-through, TTLs, invalidation on write, LRU.
8. **Your cache hit rate drops from 95% to 80%. What happens to database load, and how do you find the cause?**
   Tests: hit-rate math (miss traffic quadruples), key cardinality, eviction pressure.
9. **One product page goes viral and a single cache key gets 200,000 reads per second. What breaks and what do you do?**
   Tests: hot keys, key replication, local caches, request coalescing.
10. **Layer 4 vs layer 7 load balancing: when does the difference matter?**
    Tests: TCP vs HTTP routing, TLS termination, sticky sessions, health checks.
11. **Size the servers needed to handle 50,000 peak requests per second at 20 ms of CPU each.**
    Tests: per-core throughput, utilization headroom, redundancy.
12. **A slow image-resize step makes uploads time out. Redesign the flow.**
    Tests: async processing, queues, 202 Accepted, job status, retries.
13. **Polling, long polling, server-sent events or WebSockets for live sports scores? Why?**
    Tests: push vs pull, connection cost, one-way vs two-way.
14. **How many bytes does a year of server logs take for a fleet doing 20,000 requests per second at 1 KB per log line? Where do you keep them?**
    Tests: storage math, hot vs cold tiers, compression, retention.

## Advanced

15. **Take a photo-sharing app from 1,000 users to 50 million. Name the bottleneck at each 10x step and the change that fixes it.**
    Tests: whole-system evolution, sharding, CDN, async, multi-region.
16. **Your traffic is 5x higher at 8 p.m. than at 4 a.m. How does that change capacity planning and cost?**
    Tests: peak-to-average ratio, autoscaling, warm pools, cost trade-offs.
17. **When does adding a cache make a system worse?**
    Tests: consistency bugs, cold-start stampedes, write-heavy loads, extra failure modes.
18. **Design the API for a paginated feed that clients can scroll for hours without missing or duplicating items.**
    Tests: cursor vs offset pagination, stable ordering, idempotent reads.
19. **You must serve users in the US, Europe and India with under 100 ms reads. Sketch the deployment.**
    Tests: multi-region, geo-DNS, replica placement, write routing, data residency.

---

## Worked example: estimate a voice-notes app

**Prompt:** "Users record short voice notes and share them. 20 million DAU. Estimate."

- **Assumptions (say them):** each user sends 5 notes and plays 20 per day. Average note 30 seconds at about 16 KB/s compressed, so about 500 KB per note.
- **Writes:** 20M × 5 = 100M notes/day. 100M / 100,000 s ≈ 1,000 writes/s average. Peak 2–3x, so plan for about 3,000/s.
- **Reads:** 20M × 20 = 400M plays/day ≈ 4,000/s average, about 12,000/s peak. Read-heavy, 4:1.
- **Storage:** 100M × 500 KB = 50 TB/day. About 18 PB/year before replication. This number dominates.
- **Egress:** 400M × 500 KB = 200 TB/day ≈ 2.3 GB/s average, about 20 Gbps sustained.
- **So what:** audio goes in object storage, not the database. Metadata (100M rows/day) needs a store that shards by note id or user id. A CDN carries the playback bandwidth. Old notes move to a colder, cheaper storage tier.

The last bullet is the point. Every number above changed a decision.

## Worked example: "traffic grows 10x tomorrow"

- **Find the first wall:** which tier is closest to its limit? Usually the primary database on writes, or one hot shard.
- **Stateless tier:** add instances behind the load balancer. Easy.
- **Reads:** raise cache hit rate, add read replicas, push more to the CDN.
- **Writes:** batch, queue and smooth; then shard the hot table by a key that spreads load.
- **Protect yourself:** rate-limit abusive clients, shed non-critical work, degrade gracefully (serve a stale feed rather than none).
- **Say the cost:** more replicas mean more replication lag; sharding makes cross-shard queries hard.

---

**Practice this live:** [SD Coach · From One Server to Millions](https://app.toughtongueai.com/run/sd-coach-from-one-server-to-millions-6ae5eba359cfb2ce2aea46b3/) · [SD Coach · Back-of-the-Envelope Estimation](https://app.toughtongueai.com/run/sd-coach-back-of-the-envelope-estimation-6ae5ebe6a813091933093ca6/) · [SD Coach · Building Blocks](https://app.toughtongueai.com/run/sd-coach-building-blocks-6ae5ebc2a813091933093ca5/)

Read next: [reading/02-scaling-and-building-blocks.md](../reading/02-scaling-and-building-blocks.md) · [reading/03-estimation.md](../reading/03-estimation.md)
