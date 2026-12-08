# 03 · Back-of-the-Envelope Estimation

**TL;DR:** Estimation is not a math test. It is how you justify design choices. Memorize a handful of numbers, round hard, state assumptions, and end every calculation with "so this means...".

---

## The five numbers you need

1. **A day is about 100,000 seconds** (86,400). So 1 million events/day ≈ 12/s. Round to 10.
2. **Powers of two map to powers of ten:** 2^10 ≈ thousand (KB), 2^20 ≈ million (MB), 2^30 ≈ billion (GB), 2^40 ≈ trillion (TB), 2^50 ≈ PB.
3. **Memory is about 100 ns, SSD about 100 µs, disk seek about 10 ms, cross-continent round trip about 100–150 ms.** Each step is roughly 1,000x the one before, except disk to network.
4. **Peak is 2–3x average** for most consumer apps (more for spiky events).
5. **One commodity server handles thousands to tens of thousands of simple requests per second.** Use this to size fleets loosely.

Full tables: [cheatsheets/latency-and-powers-of-two.md](../cheatsheets/latency-and-powers-of-two.md).

---

## The method

```mermaid
flowchart LR
  A[Assume<br/>users, actions, sizes] --> B[Compute<br/>QPS, storage, bandwidth]
  B --> C[Round<br/>to 1 significant figure]
  C --> D[Conclude<br/>what it forces in the design]
```

### Step 1: assume out loud

"Let's say 100 million monthly users, 20% daily, so 20 million DAU. Each posts once a day and reads 30 posts."

Interviewers often accept any reasonable assumption. What they want is to hear it.

### Step 2: compute the few numbers that matter

| Number | Formula |
|---|---|
| Write QPS | DAU × writes per user ÷ 100,000 |
| Read QPS | DAU × reads per user ÷ 100,000 |
| Peak QPS | average × 2 to 3 |
| Storage per day | writes per day × bytes per write |
| Storage per year | per day × 365 (≈ 400) |
| Bandwidth | QPS × bytes per response |
| Servers | peak QPS ÷ QPS per server, plus headroom |
| Cache size | hot fraction (often 20%) × daily read volume × item size |

More formulas: [cheatsheets/estimation-formulas.md](../cheatsheets/estimation-formulas.md).

### Step 3: round

300 × 86,400 is "about 30 million". Nobody needs 25,920,000. Keep one significant figure and the right power of ten.

### Step 4: conclude

This is the step people skip. Every number should end with a decision.

| Result | Conclusion |
|---|---|
| Write QPS ~200 | One primary DB handles this easily. No sharding yet |
| Write QPS ~50,000 | Shard, or put a log or queue in front |
| Storage ~5 TB/year | Fits a replicated relational DB for years |
| Storage ~5 PB/year | Object storage for blobs; tiered retention |
| Egress ~10 Gbps | CDN is mandatory |
| Read:write 100:1 | Cache aggressively; replicas |

---

## Worked example: a chat app

Assume 50M DAU, 40 messages sent per user per day, 100 bytes per message (text only).

- Messages/day: 50M × 40 = 2B.
- Write QPS: 2B ÷ 100,000 = 20,000/s average, ~60,000/s peak.
- Storage/day: 2B × 100 B = 200 GB. Per year: about 70 TB, more with metadata and replication.
- Concurrent connections: if 20% of DAU are online at peak, 10M open WebSockets. At ~100,000 connections per gateway (a common rough figure, tunable), that is ~100 gateway servers.

**So this means:** a write-heavy store partitioned by conversation id; a fleet of stateful connection gateways with a registry; and a message retention policy, because 70 TB a year grows.

---

## Worked example: availability as estimation

| Target | Downtime per year | Per month |
|---|---|---|
| 99% | ~3.65 days | ~7.3 hours |
| 99.9% | ~8.8 hours | ~43 minutes |
| 99.99% | ~53 minutes | ~4.3 minutes |
| 99.999% | ~5.3 minutes | ~26 seconds |

Required dependencies multiply: three 99.9% services in a chain give about 99.7%.

---

## Mistakes to avoid

- **Precision theater:** five-digit answers waste time and invite arithmetic errors.
- **Orphan numbers:** a number that never changes a decision should not have been computed.
- **Forgetting peak:** design for peak, report average.
- **Forgetting replication:** three copies triple the storage.
- **Mixing bits and bytes:** network is usually quoted in bits per second, storage in bytes. Divide by 8.

---

## A 60-second drill

Try these without a calculator, then check against the cheatsheet:

1. 500 million requests a day. Average QPS?
2. 10 million photos a day at 2 MB each. Storage per year?
3. 5,000 QPS at 50 KB per response. Egress in Gbps?
4. 99.95% availability. Downtime per month?

Answers: about 5,000–6,000/s (the 100,000-second shortcut gives 5,000); about 7 PB; about 2 Gbps; about 22 minutes.

---

## Watch

- [Estimation out loud](https://www.loom.com/share/97b65c4ff1cb4191a927160142b66b34)
- [Latency numbers](https://www.loom.com/share/b8324f93c9574c758a85f4cac1ffeed5)
- [Powers of two and a day in seconds](https://www.loom.com/share/81cde502d6d04190a0920e4d25e9be0f)

## Practice

- [SD Coach · Back-of-the-Envelope Estimation](https://app.toughtongueai.com/run/sd-coach-back-of-the-envelope-estimation-6ae5ebe6a813091933093ca6/)
