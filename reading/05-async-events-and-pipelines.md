# 05 · Async Work, Events and Data Pipelines

**TL;DR:** Anything slow, spiky or fan-out shaped belongs off the request path. Queues and logs make that possible, at the price of duplicates, delays and ordering questions. Answer those three questions every time you draw a queue.

---

## When to go async

Move work off the request path when it is:

- **Slow:** video transcoding, exports, report generation.
- **Spiky:** flash sales, notification campaigns, top-of-the-hour cron jobs.
- **Fan-out shaped:** one event must update five downstream systems.
- **Unreliable:** calls to third parties that can fail or rate-limit you.

The client contract changes: instead of `200 OK` with a result, return `202 Accepted` with a job id, then let the client poll or receive a callback.

---

## Three kinds of pipes

| Pipe | Delivery | Replay | Order | Use for |
|---|---|---|---|---|
| Work queue | Each message to one consumer | No (deleted on ack) | Mostly none | Background jobs, task distribution |
| Pub/sub topic | Each message to every subscriber | Usually no | Varies | Fan-out notifications between services |
| Partitioned log | Consumers track their own offset | Yes, within retention | Per partition | Event sourcing, analytics, stream processing |

```mermaid
flowchart LR
  B[Booking service] -->|BookingCreated| T[[Event log, partitioned by booking id]]
  T --> E[Email consumer]
  T --> BI[Billing consumer]
  T --> AN[Analytics consumer]
  T --> S[Search indexer]
```

The booking service publishes one event and does not know or care who listens. New consumers can be added without touching it.

---

## The hard parts

### Duplicates

Most systems give **at-least-once** delivery. A consumer can crash after doing the work but before acknowledging, so the message comes back. Make consumers **idempotent**:

- Carry an idempotency key in every message.
- Record processed keys (with a TTL) and skip repeats.
- Prefer naturally idempotent writes: "set status to shipped" instead of "increment shipped count".

### Failures and retries

- Retry with **exponential backoff and jitter** so failed consumers do not retry in lockstep.
- Cap retries. After N attempts, move the message to a **dead-letter queue** and alert.
- Distinguish retryable errors (timeouts, 503) from permanent ones (bad payload).

### Ordering

Global order is expensive. Usually you need order per entity. Partition by that entity's id (user, order, conversation) so all its events land in one partition and are processed in sequence.

### Backpressure

When consumers fall behind, the queue grows. Watch queue depth and consumer lag. Options: autoscale workers, shed or delay low-priority work, slow producers.

### The dual-write problem

Writing to the database and publishing an event are two separate actions; one can fail. The **transactional outbox** fixes this: write the event into an outbox table in the same transaction as the data change, and let a relay publish it. Change data capture from the database log is a related approach.

---

## Jobs and schedulers

- **Leases (visibility timeouts):** a worker takes a job for, say, 60 seconds. If it does not finish or extend the lease, the job becomes visible again for another worker.
- **Scheduler at scale:** store jobs by next run time; a leader (elected) moves due jobs into a work queue. Duplicate schedulers must not double-fire: use leader election or conditional claims.
- **Top-of-the-hour spike:** many jobs are scheduled at :00. Add jitter or spread within a window when exact timing is not required.

## Crawlers, briefly

- **Frontier:** a prioritized set of URLs to fetch.
- **Politeness:** one queue per host, with a delay between fetches to the same host.
- **Dedupe:** seen-URL set (often a Bloom filter for memory) and content fingerprints for mirrors.
- **Traps:** cap depth and URL length; detect calendar-style infinite pages.

## Rate limiters, briefly

| Algorithm | Behavior | Memory per key |
|---|---|---|
| Fixed window counter | Simple; allows 2x burst at window edges | 1 counter |
| Sliding window log | Exact; stores every timestamp | Grows with traffic |
| Sliding window counter | Weighted blend of two windows; close to exact | 2 counters |
| Token bucket | Allows bursts up to bucket size; smooth refill | 2 numbers |
| Leaky bucket | Smooths output to a fixed rate | Queue |

---

## Batch vs stream

| | Batch | Stream |
|---|---|---|
| Latency | Minutes to hours | Seconds or less |
| Correctness | Easy to recompute fully | Late and out-of-order events need care |
| Cost | Efficient for large scans | Always-on resources |
| Example | Daily revenue, model training data | Fraud alerts, live dashboards |

- **Lambda architecture:** a batch path for correctness plus a stream path for speed. Two codebases.
- **Kappa architecture:** one stream path; reprocess by replaying the log.
- **Event time vs processing time:** count events by when they happened, not when they arrived. Watermarks decide when a window is "done enough".
- **Skew:** one huge key makes one task run for hours. Salt the key and aggregate in two stages.

---

## Watch

- [Events and pub/sub](https://www.loom.com/share/5aa2c01823ab450fa7438ffaac0dfba5)
- [Notification system walkthrough](https://www.loom.com/share/777809df5d9744d4a1f2309304b75115)
- [Jobs, retries and schedulers](https://www.loom.com/share/2fc16cd6becf494e81e91943b95cfd47)
- [Rate limiting](https://www.loom.com/share/e7e68b62d96a408d9f0578b09bef6100)
- [Batch and stream](https://www.loom.com/share/6dd9f4209911467f8ec9850736f5baa5)

## Practice

- [SD Coach · Event-Driven Systems and Notifications](https://app.toughtongueai.com/run/sd-coach-event-driven-systems-and-notifications-6ae5eb8b2c88ebb83ea8593a/)
- [SD Coach · Async Jobs, Schedulers and Crawlers](https://app.toughtongueai.com/run/sd-coach-async-jobs-schedulers-and-crawlers-6ae5ebd659cfb2ce2aea46b8/)
- [SD Coach · Rate Limiting](https://app.toughtongueai.com/run/sd-coach-rate-limiting-6ae5ec7d2c88ebb83ea8594a/)
- [SD Coach · Batch and Stream Pipelines](https://app.toughtongueai.com/run/sd-coach-batch-and-stream-pipelines-6ae5ecf42c88ebb83ea85955/)
- Mocks: [Notification System](https://app.toughtongueai.com/run/sd-mock-design-a-notification-system-6ae5eb2a2c88ebb83ea85911/) · [Web Crawler](https://app.toughtongueai.com/run/sd-mock-design-a-web-crawler-676a42c0ae833c968b618f1b/) · [API Rate Limiter](https://app.toughtongueai.com/run/sd-mock-design-an-api-rate-limiter-67aecdcc99c8b68a630f7592/)
