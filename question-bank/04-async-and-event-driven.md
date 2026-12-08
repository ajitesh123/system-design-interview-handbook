# 04 · Async, Event-Driven and Pipeline Systems

**What this tests:** work that does not happen inside one request. Rate limiters, notification systems, crawlers, job schedulers and metrics pipelines all ask the same questions: what happens when something is slow, fails halfway, or runs twice?

**Concepts:** queues vs pub/sub vs partitioned logs, at-least-once delivery, idempotency, retries with backoff, dead-letter queues, leases and visibility timeouts, rate-limiting algorithms, distributed counters, URL frontiers, politeness, batch vs stream, windowing, backpressure.

---

## Answer framework: the async checklist

For every arrow that goes through a queue, answer:

| Question | Typical answer |
|---|---|
| What is the delivery guarantee? | At-least-once. Exactly-once is expensive and rarely end to end |
| What makes the consumer safe to run twice? | Idempotency key, dedupe table, or a conditional write |
| What happens on failure? | Retry with exponential backoff and jitter, then a dead-letter queue |
| What if consumers fall behind? | Queue depth alerts, autoscale workers, shed or delay low-priority work |
| Does order matter? | If yes, partition by the key that needs order (user id, order id) |

---

## Warm-up

1. **Queue, pub/sub topic, or partitioned log: what is the difference, and when do you pick each?**
   Tests: point-to-point vs fan-out, replay, ordering, retention.
2. **What does "at-least-once delivery" force the consumer to do?**
   Tests: idempotency, dedupe keys.
3. **Explain token bucket and sliding window rate limiting in two sentences each.**
   Tests: burst handling, accuracy, memory cost.
4. **A user clicks "Export my data" and the export takes 10 minutes. Design the API.**
   Tests: 202 Accepted, job id, status polling or callback, result storage.
5. **What is a dead-letter queue and who should look at it?**
   Tests: poison messages, alerting, replay tooling.

## Core

6. **Design an API rate limiter for a fleet of 50 gateway servers.**
   Tests: algorithm choice, shared counter store, atomic increments, local vs global limits, 429 and headers.
7. **Two requests hit two gateways at the same instant and both see "99 of 100 used". How do you stop both from passing?**
   Tests: race conditions, atomic operations, scripts on the counter store, accepting small overage.
8. **Design a notification system that sends push, SMS and email to 100 million users.**
   Tests: fan-out, per-channel queues, provider integration, user preferences, templates, rate limits.
9. **How do you make sure a user never gets the same SMS twice, even if a worker crashes mid-send?**
   Tests: idempotency keys, send log, provider dedupe, at-least-once realities.
10. **Design a web crawler that fetches a billion pages a month.**
    Tests: URL frontier, politeness per host, DNS cache, dedupe of URLs and content, robots rules.
11. **How does your crawler avoid hammering one small website while staying busy?**
    Tests: per-host queues, back queues, crawl delay, priority vs politeness.
12. **Design a distributed job scheduler (cron at scale) that runs 10 million jobs a day.**
    Tests: leader election, leases, timing wheels or sorted sets, exactly-once-ish execution, top-of-the-hour spikes.
13. **Design a webhook delivery service for third-party developers.**
    Tests: retries with backoff, signing payloads, per-endpoint isolation, disabling bad endpoints.
14. **Design a metrics and alerting pipeline for 100,000 hosts.**
    Tests: agents, ingestion, stream aggregation, time series storage, alert evaluation, downsampling.
15. **Batch or stream for a daily revenue report? For fraud detection? Why?**
    Tests: latency needs, correctness, cost, lambda vs kappa.
16. **Design a "booking created" event flow that updates email, billing, analytics and search without the booking service calling each one.**
    Tests: pub/sub decoupling, schema evolution, the outbox pattern.

## Advanced

17. **Your rate limiter's counter store goes down. Fail open or fail closed? Defend it.**
    Tests: availability vs protection, local fallback limits, blast radius.
18. **A notification campaign must reach 100 million users in 10 minutes without breaking SMS provider limits. Plan it.**
    Tests: throughput math, provider quotas, prioritization, pacing.
19. **A Spark job that aggregates clicks by country runs for hours because one key is huge. Fix it.**
    Tests: data skew, salting keys, two-stage aggregation.
20. **Events arrive up to 10 minutes late. How do you compute correct per-minute counts in a stream?**
    Tests: event time vs processing time, watermarks, allowed lateness, corrections.
21. **How do you guarantee a database write and its event publish both happen or neither does?**
    Tests: dual-write problem, transactional outbox, change data capture.

---

## Worked example: distributed rate limiter (outline)

- **Scope:** limit each API key to N requests per window across all gateways. Low added latency (a few ms). Return 429 with retry hints.
- **Algorithm:** token bucket per key. Allows short bursts, smooth refill, two numbers of state per key.
- **Where:** in the API gateway, before the request reaches services.
- **State:** a shared in-memory store. Each check runs one atomic script that refills, checks and decrements in a single step. That closes the race between gateways.
- **Scale:** 1M active keys × ~50 bytes = tiny. QPS to the store equals API QPS, so shard the store by key.
- **Latency trick:** for very high traffic keys, let each gateway hold a small local allowance and sync periodically. You accept a small overage for less load on the store.
- **Failure:** if the store is unreachable, fall back to per-gateway local limits (fail open, but bounded). Say why: blocking all traffic is worse than briefly allowing slight overuse.
- **Client contract:** `429 Too Many Requests` with `Retry-After` and remaining-quota headers.

## Worked example: notification system (outline)

```mermaid
flowchart LR
  S[Services] --> API[Notify API]
  API --> PREF[(Preferences and templates)]
  API --> Q1[[Push queue]] --> W1[Push workers] --> P1[Push providers]
  API --> Q2[[SMS queue]] --> W2[SMS workers] --> P2[SMS provider]
  API --> Q3[[Email queue]] --> W3[Email workers] --> P3[Email provider]
  W1 & W2 & W3 --> LOG[(Send log, idempotency keys)]
  W1 & W2 & W3 -. failures .-> DLQ[[Dead-letter queue]]
```

- One queue per channel, so a slow SMS provider never delays push.
- Every message carries an idempotency key; workers check the send log before sending.
- Retries back off exponentially; after N attempts the message goes to the DLQ with an alert.
- User preferences and quiet hours are checked before enqueueing, not inside workers.

---

**Practice this live:** [SD Mock · Design an API Rate Limiter](https://app.toughtongueai.com/run/sd-mock-design-an-api-rate-limiter-67aecdcc99c8b68a630f7592/) · [SD Mock · Design a Notification System](https://app.toughtongueai.com/run/sd-mock-design-a-notification-system-6ae5eb2a2c88ebb83ea85911/) · [SD Mock · Design a Web Crawler](https://app.toughtongueai.com/run/sd-mock-design-a-web-crawler-676a42c0ae833c968b618f1b/)

Learn first with a coach: [SD Coach · Rate Limiting](https://app.toughtongueai.com/run/sd-coach-rate-limiting-6ae5ec7d2c88ebb83ea8594a/) · [SD Coach · Event-Driven Systems and Notifications](https://app.toughtongueai.com/run/sd-coach-event-driven-systems-and-notifications-6ae5eb8b2c88ebb83ea8593a/) · [SD Coach · Async Jobs, Schedulers and Crawlers](https://app.toughtongueai.com/run/sd-coach-async-jobs-schedulers-and-crawlers-6ae5ebd659cfb2ce2aea46b8/) · [SD Coach · Batch and Stream Pipelines](https://app.toughtongueai.com/run/sd-coach-batch-and-stream-pipelines-6ae5ecf42c88ebb83ea85955/)

Read next: [reading/05-async-events-and-pipelines.md](../reading/05-async-events-and-pipelines.md)
