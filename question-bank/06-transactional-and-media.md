# 06 · Transactional and Media Systems

**What this tests:** two very different pressures. Transactional systems (ticketing, booking, payments) must be correct under heavy contention. Media systems (YouTube, Netflix, TikTok, Twitch) must move enormous bytes cheaply. Both punish candidates who skip the numbers.

**Concepts:** seat or inventory state machines, conditional updates, optimistic vs pessimistic locking, holds with expiry, virtual waiting rooms, idempotent payments, sagas, double-entry ledgers, signed upload URLs, transcoding DAGs, adaptive bitrate, CDN tiers, live streaming latency.

---

## Answer framework

**Transactional:** state, race, hold, pay.

| Step | Say |
|---|---|
| State | Draw the state machine: available, held, sold (or equivalent) |
| Race | Name the exact race: two users take the same item at once |
| Hold | Close it with a conditional write and a hold that expires |
| Pay | Make payment idempotent and reconcile with the provider |

**Media:** in, process, out.

| Step | Say |
|---|---|
| In | Clients upload straight to object storage with signed URLs. Resumable chunks |
| Process | A pipeline transcodes into many resolutions and bitrates in parallel |
| Out | A CDN serves short segments; the player switches bitrate as bandwidth changes |

---

## Warm-up

1. **Draw the states a concert seat goes through from listing to sale.**
   Tests: state machines, hold expiry, release on failure.
2. **Optimistic or pessimistic locking for a seat map? Why?**
   Tests: contention level, version columns, retry cost.
3. **Why should a video upload bypass your API servers?**
   Tests: signed URLs, bandwidth cost, resumable uploads.
4. **What is adaptive bitrate streaming, in one minute?**
   Tests: segmented video, manifests, client-side switching.
5. **What does an idempotency key on a payment request protect against?**
   Tests: retries, double charges, stored request results.

## Core

6. **Design Ticketmaster for a stadium show: 60,000 seats, 2 million people arrive at on-sale time.**
   Tests: waiting room, holds, conditional updates, payment, fairness.
7. **Two users click the same seat in the same millisecond. Walk through exactly what your database does.**
   Tests: `UPDATE ... WHERE status = 'available'`, row counts, losing user's experience.
8. **How long should a hold last, and what happens when it expires during payment?**
   Tests: TTLs, payment callbacks, grace windows, releasing inventory.
9. **Design a hotel or flight booking system that supports overbooking rules.**
   Tests: inventory counts vs specific units, business rules, compensation.
10. **Design YouTube: upload, process and watch.**
    Tests: upload path, transcoding pipeline, metadata, CDN, view counts.
11. **Estimate the egress bandwidth for 100 million daily viewers who each watch 30 minutes at 3 Mbps.**
    Tests: bandwidth math (roughly 6 Tbps average), CDN necessity, cost.
12. **Design Netflix's playback path. How does a click on "Play" turn into video in under 2 seconds?**
    Tests: manifest fetch, CDN edge selection, license check, first segment at low bitrate.
13. **Design Instagram Reels or TikTok's upload-to-feed path for short videos.**
    Tests: fast transcoding for short clips, preview generation, moderation, recommendation hand-off.
14. **Design a payment flow for an e-commerce checkout.**
    Tests: idempotency, provider callbacks, order state, reconciliation, ledger.
15. **Design view counting for videos with billions of views a day.**
    Tests: approximate vs exact, batching, stream aggregation, dedupe of fake views.

## Advanced

16. **Your seat database is the bottleneck during a mega on-sale. How do you scale it without selling a seat twice?**
    Tests: shard by event or section, in-memory seat state with durable log, queue-based admission.
17. **Design a virtual waiting room that is fair and resists bots.**
    Tests: randomized queue positions, tokens, rate limits, bot detection.
18. **Design live streaming like Twitch with under 5 seconds of delay.**
    Tests: ingest servers, real-time transcoding, short segments, low-latency protocols, edge fan-out.
19. **A booking touches inventory, payment and loyalty points in three services. Keep them consistent.**
    Tests: sagas, compensating actions, outbox, why not two-phase commit.
20. **Most videos are watched rarely; a few are watched millions of times. How does that shape storage and CDN design?**
    Tests: long tail, tiered storage, cache warming for popular content, origin shielding.

---

## Worked example: Ticketmaster (outline)

```mermaid
flowchart LR
  U[Fans] --> WR[Waiting room]
  WR -- admitted token --> API[Booking API]
  API --> SEAT[(Seat inventory, sharded by event)]
  API --> PAY[Payment service] --> PSP[Payment provider]
  PSP -. webhook .-> PAY
  PAY --> SEAT
  API --> CACHE[(Seat map cache)]
  SWEEP[Hold expiry sweeper] --> SEAT
```

- **Scope:** browse event, see seat map, hold seats, pay, get ticket. No seat sold twice. Fair under a spike.
- **Spike math:** 2M users, 60k seats. Most will lose. Admit users in batches through a waiting room so the booking path sees thousands per second, not millions.
- **Hold:** `UPDATE seats SET status='held', holder=?, hold_expires=now()+10min WHERE id=? AND status='available'`. If zero rows change, the seat is gone; tell the user immediately.
- **Pay:** create a payment with an idempotency key. On provider success, move seats from held to sold in one transaction. On failure or timeout, release.
- **Seat map reads:** cached and slightly stale is fine; the conditional write is the source of truth.
- **Trade-off to say:** pessimistic locks hold rows during the whole checkout and cut throughput; the conditional-update hold gives the same safety with short transactions.

## Worked example: video upload to playback (outline)

- **Upload:** client asks the API for a signed URL, uploads in resumable chunks straight to object storage.
- **Process:** a "video uploaded" event starts a DAG: split into segments, transcode each segment into a ladder (for example 240p to 4K) in parallel, package for streaming, generate thumbnails, run moderation.
- **Store:** originals in cold storage; renditions in standard object storage; metadata in a database.
- **Serve:** player fetches a manifest, then segments from the nearest CDN edge, starting low and stepping up as bandwidth allows.
- **Numbers:** a 10-minute 1080p upload is roughly a few hundred MB; the full rendition ladder adds about the same again. Bandwidth, not storage, drives the bill.

---

**Practice this live:** [SD Mock · Design Ticketmaster](https://app.toughtongueai.com/run/sd-mock-design-ticketmaster-67aecdcb99c8b68a630f7586/) · [SD Mock · Design YouTube / Netflix](https://app.toughtongueai.com/run/sd-mock-design-youtube-netflix-67aecdcd99c8b68a630f7596/) · [SD Mock · Design Instagram](https://app.toughtongueai.com/run/sd-mock-design-instagram-67aecdce99c8b68a630f759c/)

Learn first with a coach: [SD Coach · Transactional Systems](https://app.toughtongueai.com/run/sd-coach-transactional-systems-6ae5eb212c88ebb83ea8590d/) · [SD Coach · Media Streaming](https://app.toughtongueai.com/run/sd-coach-media-streaming-6ae5ebaf2c88ebb83ea8593b/)
