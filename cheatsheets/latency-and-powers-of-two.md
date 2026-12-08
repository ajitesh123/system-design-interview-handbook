# Cheatsheet · Latency Numbers and Powers of Two

Order-of-magnitude numbers for interviews. Real hardware varies by generation and vendor; what matters is the ratio between rows. Memorize the bold ones.

## Latency ladder

| Operation | Approx. time | Relative feel |
|---|---|---|
| L1 cache reference | ~1 ns | Instant |
| Branch mispredict | ~5 ns | |
| L2 cache reference | ~5–10 ns | |
| Mutex lock/unlock | ~25 ns | |
| **Main memory reference** | **~100 ns** | 100x L1 |
| Compress 1 KB (fast codec) | ~2–10 µs | |
| Send 1 KB over a 1 Gbps network | ~10 µs | |
| **SSD random read (4 KB)** | **~100 µs** | 1,000x memory |
| Read 1 MB sequentially from memory | ~10–250 µs | |
| **Round trip within a data center** | **~0.5 ms** | |
| Read 1 MB sequentially from SSD | ~1 ms | |
| **Disk seek (spinning)** | **~10 ms** | 100x SSD |
| Read 1 MB sequentially from spinning disk | ~5–20 ms | |
| Round trip, same continent | ~20–50 ms | |
| **Round trip, across an ocean** | **~100–150 ms** | |

### What to take away

- Memory is roughly 1,000x faster than SSD random reads; SSD is roughly 100x faster than a disk seek.
- A network round trip inside a data center costs about as much as several SSD reads. Avoid chatty service calls in hot paths.
- Crossing an ocean costs over 100 ms no matter how fast your servers are. Put data near users.
- Sequential reads are much faster than random reads on every medium.
- Compress before sending over a network when bandwidth is the bottleneck.

## Powers of two

| Power | Exact | Approx. | Name |
|---|---|---|---|
| 2^10 | 1,024 | 1 thousand | 1 KB |
| 2^16 | 65,536 | 65 thousand | |
| 2^20 | 1,048,576 | 1 million | 1 MB |
| 2^30 | ~1.07 billion | 1 billion | 1 GB |
| 2^32 | ~4.3 billion | 4 billion | IPv4 space, 32-bit int range |
| 2^40 | ~1.1 trillion | 1 trillion | 1 TB |
| 2^50 | | 1 quadrillion | 1 PB |
| 2^64 | ~1.8 × 10^19 | | 64-bit int range |

## Time

| Period | Seconds | Shortcut |
|---|---|---|
| 1 minute | 60 | |
| 1 hour | 3,600 | ~4 × 10^3 |
| **1 day** | **86,400** | **~10^5** |
| 1 month | ~2.6 million | ~2.5 × 10^6 |
| 1 year | ~31.5 million | ~3 × 10^7 |

| Per day | Per second (approx.) |
|---|---|
| 1 million | ~12 |
| 10 million | ~120 |
| 100 million | ~1,200 |
| 1 billion | ~12,000 |

## Typical sizes

| Thing | Rough size |
|---|---|
| A char (ASCII / UTF-8 Latin) | 1 byte |
| A 64-bit integer or timestamp | 8 bytes |
| A UUID | 16 bytes (36 as text) |
| A short text post with metadata | ~0.5–1 KB |
| A compressed photo | ~200 KB – 2 MB |
| One minute of compressed audio | ~0.5–1 MB |
| One minute of 1080p video | ~40–80 MB |
| An embedding vector (1,536 floats × 4 bytes) | ~6 KB |

## Encoding

| Alphabet | Length 6 | Length 7 | Length 8 |
|---|---|---|---|
| Base62 (a–z, A–Z, 0–9) | ~57 billion | ~3.5 trillion | ~218 trillion |

## Availability

| Nines | Down per year | Down per month |
|---|---|---|
| 99% | ~3.65 days | ~7.3 h |
| 99.9% | ~8.8 h | ~43 min |
| 99.99% | ~53 min | ~4.3 min |
| 99.999% | ~5.3 min | ~26 s |

---

Watch: [Latency numbers](https://www.loom.com/share/b8324f93c9574c758a85f4cac1ffeed5) · [Powers of two and a day in seconds](https://www.loom.com/share/81cde502d6d04190a0920e4d25e9be0f)

Practice: [SD Coach · Back-of-the-Envelope Estimation](https://app.toughtongueai.com/run/sd-coach-back-of-the-envelope-estimation-6ae5ebe6a813091933093ca6/)
