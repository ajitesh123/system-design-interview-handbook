# 02 · Scaling From One Server, and the Building Blocks

**TL;DR:** Every large system is a small set of parts: load balancers, stateless services, caches, CDNs, databases with replicas and shards, and queues. Add each one only when a specific number says you need it.

---

## The growth story

Picture a photo app. Here is how it typically grows, and why each step happens.

```mermaid
flowchart TB
  subgraph Stage1[Stage 1: one box]
    A1[App + DB on one server]
  end
  subgraph Stage3[Stage 3: horizontal web tier]
    LB[Load balancer] --> W1[Web 1] & W2[Web 2] & W3[Web 3]
    W1 & W2 & W3 --> C[(Cache)]
    W1 & W2 & W3 --> P[(Primary DB)]
    P --> R1[(Replica)] & R2[(Replica)]
  end
  subgraph Stage5[Stage 5: async + shards + CDN]
    CDN[CDN] --> LB2[Load balancer]
    LB2 --> WS[Stateless web fleet]
    WS --> Q[[Queue]] --> WK[Workers]
    WS --> SH1[(Shard A)] & SH2[(Shard B)]
  end
  Stage1 --> Stage3 --> Stage5
```

| Step | Trigger | Change | New cost |
|---|---|---|---|
| 1 | Launch | One server runs app and DB | Single point of failure |
| 2 | CPU or memory contention | Move DB to its own server | One more network hop |
| 3 | One web server is not enough | Load balancer + several **stateless** web servers; sessions move to a shared store | Need health checks, deploy coordination |
| 4 | DB reads dominate | Add a **cache** and **read replicas** | Stale reads, replication lag |
| 5 | Static files eat bandwidth | Put images, JS and CSS on a **CDN** | Invalidation, cost per GB |
| 6 | Slow work blocks requests | Move it to a **queue** and **workers** | Eventual completion, retries |
| 7 | One primary cannot take the writes | **Shard** the database by a key | Cross-shard queries, rebalancing |
| 8 | Users far away, or a region can fail | **Multi-region** deployment | Replication across regions, conflicts |
| 9 | Nobody knows what is broken | Logs, metrics, tracing, alerts | Tooling and on-call |

The interviewer is not checking whether you know this list. They are checking whether you can say which step a given system needs **now**, based on its numbers.

---

## Building blocks

### Load balancers

- **Layer 4** routes by IP and port. Fast, protocol-agnostic.
- **Layer 7** routes by HTTP path, header or cookie. Can terminate TLS, do retries, route `/api` and `/static` differently.
- Algorithms: round robin, least connections, consistent hashing (for cache affinity).
- Health checks remove dead servers. The load balancer itself needs redundancy (a pair, or a managed service).

### Caches

| Pattern | How it works | Good for |
|---|---|---|
| Cache-aside | App reads cache; on miss reads DB and fills cache | Most read-heavy cases |
| Read-through | Cache loads from DB itself on miss | Simpler app code |
| Write-through | Write goes to cache and DB together | Reads right after writes |
| Write-back | Write to cache, flush to DB later | Write-heavy, can tolerate loss |

Watch for:

- **Hit rate math:** at 1,000 reads/s, a 99% hit rate sends 10 reads/s to the DB. At 90% it sends 100. Small hit-rate drops are big DB load jumps.
- **Stampede:** a popular key expires and thousands of requests hit the DB at once. Fix with request coalescing, early refresh, or jittered TTLs.
- **Hot keys:** one key gets most traffic. Fix with local in-process caches or replicated keys.
- **Invalidation:** delete on write is simpler and safer than update on write.

### CDNs

- Cache static and media content at edges near users.
- Pull model (edge fetches from origin on first miss) is the default. Push model for big known releases.
- Version file names (`app.3f9c.js`) instead of purging.
- Some CDNs can cache API responses for anonymous users. Be careful with anything personal.

### APIs and protocols

| Style | Strength | Weakness |
|---|---|---|
| REST over HTTP/JSON | Universal, cacheable, easy to debug | Over- or under-fetching |
| gRPC | Fast binary, strict contracts, streaming | Harder from browsers |
| GraphQL | Client picks fields, one round trip | Caching and cost control harder |

For pushing data to clients: polling (simple, wasteful), long polling, server-sent events (one-way stream), WebSockets (two-way).

### Queues

Queues decouple producers from consumers. They absorb spikes, let slow work happen later, and let you scale workers separately. The cost: work finishes eventually, not now, and consumers must handle duplicates. Details in [05-async-events-and-pipelines.md](05-async-events-and-pipelines.md).

---

## Stateless is the key idea

A web server is **stateless** if any request can go to any server. That means sessions, uploads in progress and user state live somewhere shared (a cache, a DB, object storage). Stateless tiers scale by adding boxes. Stateful tiers (databases, chat gateways) need routing, replication and careful failover. In an interview, push state down to a few well-understood stores and keep everything else stateless.

---

## Common mistakes

- Adding a cache before saying what is slow.
- Forgetting that the load balancer, the cache and the queue can fail too.
- Sharding before you need it. A single well-tuned primary with replicas goes a long way.
- Using a CDN for personalized content.

---

## Watch

- [One server to millions](https://www.loom.com/share/9121867d32184bd58a4f8e27cf10d03b)
- [Caching](https://www.loom.com/share/2658f5de9ea247e585accf7c51ada9e6)
- [Load balancers and CDNs](https://www.loom.com/share/e4bdb1075ff94608ae5f8733142e4ee2)
- [APIs and protocols](https://www.loom.com/share/01c02ec0110748f483591c1b8c4f13ad)
- [Queues absorb the spike](https://www.loom.com/share/abfa76c3aa9145a7aa4751e371088de1)

## Practice

- [SD Coach · From One Server to Millions](https://app.toughtongueai.com/run/sd-coach-from-one-server-to-millions-6ae5eba359cfb2ce2aea46b3/)
- [SD Coach · Building Blocks](https://app.toughtongueai.com/run/sd-coach-building-blocks-6ae5ebc2a813091933093ca5/)
- [SD Coach · Building Blocks, One Server to Millions (Slides)](https://app.toughtongueai.com/run/sd-coach-building-blocks-one-server-to-millions-slides-6ab7644dfd47f0e57a8ce471/)

Quick reference: [cheatsheets/building-block-tradeoffs.md](../cheatsheets/building-block-tradeoffs.md)
