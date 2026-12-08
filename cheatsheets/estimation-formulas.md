# Cheatsheet · Back-of-the-Envelope Formulas

Plug-in formulas for the estimation step. Round every input to one significant figure. End every result with "so this means...".

## Traffic

| Quantity | Formula | Example |
|---|---|---|
| DAU | MAU × daily fraction (often 20–50%) | 100M MAU × 0.3 = 30M DAU |
| Average QPS | DAU × actions per user per day ÷ 10^5 | 30M × 20 ÷ 10^5 = 6,000/s |
| Peak QPS | Average × 2–3 (×10 or more for flash events) | 6,000 × 3 = 18,000/s |
| Read:write ratio | Reads per user ÷ writes per user | 50 reads ÷ 2 writes = 25:1 |
| Concurrent users | DAU × fraction online at peak (often 5–20%) | 30M × 0.1 = 3M |

## Storage

| Quantity | Formula | Example |
|---|---|---|
| Per day | Writes per day × bytes per record | 60M × 1 KB = 60 GB/day |
| Per year | Per day × ~400 (365, rounded up for headroom) | 60 GB × 400 = 24 TB/year |
| With replication | × replication factor (often 3) | 24 TB × 3 = 72 TB |
| Media | Uploads per day × average file size | 5M photos × 1 MB = 5 TB/day |
| Index overhead | Add ~20–50% for indexes and metadata | |

## Bandwidth

| Quantity | Formula | Example |
|---|---|---|
| Egress (bytes/s) | Read QPS × response size | 10,000/s × 100 KB = 1 GB/s |
| Egress (bits/s) | Bytes/s × 8 | 1 GB/s = 8 Gbps |
| Video egress | Concurrent viewers × bitrate | 1M × 5 Mbps = 5 Tbps |
| Ingress | Write QPS × request size | |

Rule: above a few Gbps of static or media egress, a CDN is not optional.

## Compute

| Quantity | Formula | Example |
|---|---|---|
| Requests per core | 1 s ÷ CPU time per request | 10 ms CPU → 100/s per core |
| Servers | Peak QPS ÷ (cores × requests per core × target utilization) | 18,000 ÷ (16 × 100 × 0.6) ≈ 19, so ~20 + spares |
| Workers for a queue | Arrival rate × processing time per job | 500 jobs/s × 2 s = 1,000 concurrent workers |

The last row is **Little's law**: items in the system = arrival rate × time each item spends there. It also sizes connection pools and in-flight requests.

## Cache

| Quantity | Formula | Example |
|---|---|---|
| Cache size | Hot fraction × daily unique items × item size | 20% × 50M × 1 KB = 10 GB |
| DB load after cache | Read QPS × (1 − hit rate) | 50,000 × 0.05 = 2,500/s |
| Hit-rate sensitivity | Going from 99% to 95% hits = 5x DB reads | |

## Sharding

| Quantity | Formula | Example |
|---|---|---|
| Shards by size | Total data ÷ comfortable size per shard | 20 TB ÷ 1 TB = 20 shards |
| Shards by writes | Peak write QPS ÷ writes per shard | 50,000 ÷ 5,000 = 10 shards |
| Shards needed | Max of the two, then round up for growth | 20 → plan 32 |

## IDs and keys

| Quantity | Formula | Example |
|---|---|---|
| Key space needed | Items per year × years × safety margin | 1B/yr × 10 × 10 = 10^11 |
| Base62 length | Smallest L with 62^L above key space | 62^7 ≈ 3.5 × 10^12, so 7 chars |

## Availability

| Quantity | Formula | Example |
|---|---|---|
| Serial (all required) | A1 × A2 × ... | 0.999 × 0.999 = 0.998 |
| Parallel (any one) | 1 − (1 − A1) × (1 − A2) | 1 − 0.01 × 0.01 = 0.9999 |
| Downtime per year | (1 − A) × 525,600 minutes | 0.001 × 525,600 ≈ 526 min ≈ 8.8 h |

## LLM systems

| Quantity | Formula | Example |
|---|---|---|
| Tokens per day | Requests per day × (input + output tokens) | 10M × 2,000 = 2 × 10^10 |
| Output tokens/s | Requests per day × output tokens ÷ 10^5 | 10M × 300 ÷ 10^5 = 30,000/s |
| Cost per day | Input tokens × input price + output tokens × output price | Use the provider's current price sheet |
| Concurrent generations | Requests/s × average generation time | 100/s × 8 s = 800 in flight |

## The script

> "Assume X users, Y actions each, Z bytes each. That's about A per second and B per year. So [decision]."

---

Read: [reading/03-estimation.md](../reading/03-estimation.md) · Watch: [Estimation out loud](https://www.loom.com/share/97b65c4ff1cb4191a927160142b66b34) · Practice: [SD Coach · Back-of-the-Envelope Estimation](https://app.toughtongueai.com/run/sd-coach-back-of-the-envelope-estimation-6ae5ebe6a813091933093ca6/)
