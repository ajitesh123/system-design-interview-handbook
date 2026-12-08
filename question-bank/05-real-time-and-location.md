# 05 · Real-Time and Location-Based Systems

**What this tests:** systems that keep long-lived connections open and push data the moment it changes, and systems that answer "what is near me?" over data that moves every few seconds.

**Concepts:** WebSockets, connection gateways, service discovery for stateful servers, message ordering, delivery receipts, offline delivery, presence, group fan-out, operational transforms and CRDTs, geohashes, quadtrees, S2-style cells, high-rate location writes, matching, ETA.

---

## Answer framework

**Real time:** connection layer, routing layer, storage layer.

1. **Connection layer:** stateful gateways hold WebSockets. Clients reconnect to any gateway.
2. **Routing layer:** a registry maps user to gateway. A message is looked up and forwarded.
3. **Storage layer:** messages persist before delivery so offline users can sync later.

**Location:** index, ingest, query.

1. **Index:** split the map into cells (geohash, quadtree, or hierarchical cells).
2. **Ingest:** location updates every few seconds go to an in-memory index, not a disk database.
3. **Query:** look up the user's cell plus neighbors, filter by exact distance, rank.

---

## Warm-up

1. **Why does HTTP polling fail for a chat app with 50 million online users?**
   Tests: request overhead, latency, wasted empty responses.
2. **What is the difference between a WebSocket and server-sent events?**
   Tests: bidirectional vs one-way, proxies, reconnect behavior.
3. **How do you show the "online" dot for friends without melting your servers?**
   Tests: heartbeats, presence TTLs, fan-out only to interested viewers, lazy fetch.
4. **What is a geohash, and what goes wrong at cell edges?**
   Tests: prefix proximity, neighbor cells, edge cases.
5. **How do sent, delivered and read receipts work?**
   Tests: acknowledgment flow, per-message state, group chat aggregation.

## Core

6. **Design a one-to-one and group chat system like Messenger or WhatsApp.**
   Tests: gateways, user-to-gateway registry, message store, offline delivery, push notifications.
7. **How do you keep messages in order within a conversation across devices?**
   Tests: per-conversation sequence numbers, server-assigned ordering, client reconciliation.
8. **A group chat has 100,000 members. What changes from a 10-person group?**
   Tests: fan-out on read, channel subscription model, rate limits, lazy presence.
9. **A chat gateway holding 500,000 connections crashes. What happens next?**
   Tests: reconnect storms, jittered backoff, registry cleanup, missed message sync.
10. **Design the backend for Uber: riders request, drivers move, the system matches them.**
    Tests: location ingest, geo index, matching service, trip state machine, surge.
11. **Drivers send their location every 4 seconds. Estimate the write load for 1 million active drivers and choose a store.**
    Tests: 250,000 writes/s, in-memory geo index, persisting only trip-relevant history.
12. **Design Yelp: find restaurants within 2 km, ranked by rating.**
    Tests: static geo index (quadtree or geohash), read-heavy caching, search filters.
13. **Design "nearby friends" where both sides are moving.**
    Tests: pub/sub per cell or per user, update thresholds, privacy, battery cost.
14. **Design a collaborative document editor like Google Docs.**
    Tests: OT vs CRDT, central sequencer per document, cursors and presence, snapshots.
15. **Design live comments on a video stream with 2 million concurrent viewers.**
    Tests: broadcast fan-out, sampling, edge relays, rate limiting posters.

## Advanced

16. **Your ride matching must never give one driver to two riders. How?**
    Tests: atomic driver state change, conditional writes, short offer leases.
17. **A quadtree node in downtown Manhattan holds 50,000 drivers. Rebalance it.**
    Tests: adaptive splitting, dynamic cells, sharding by region.
18. **Make chat end-to-end encrypted. What can the server no longer do?**
    Tests: key exchange, multi-device keys, no server-side search, metadata still visible.
19. **Design presence for 500 million users where each user has 300 friends.**
    Tests: avoid broadcast storms, subscribe-on-view, coarse status, TTL heartbeats.
20. **Cross-region chat: Alice is in Europe, Bob in India. Where is the message stored and how is it routed?**
    Tests: home region per conversation, inter-region links, latency vs consistency.

---

## Worked example: chat message, Alice to Bob (outline)

```mermaid
sequenceDiagram
  participant A as Alice app
  participant GA as Gateway A
  participant CS as Chat service
  participant DB as Message store
  participant R as Session registry
  participant GB as Gateway B
  participant B as Bob app
  A->>GA: send(msg, client_id)
  GA->>CS: forward
  CS->>DB: append with next seq number
  CS-->>A: ack (seq)
  CS->>R: where is Bob?
  alt Bob online
    CS->>GB: deliver
    GB->>B: push over WebSocket
    B-->>CS: delivered receipt
  else Bob offline
    CS->>CS: enqueue mobile push notification
  end
```

- Persist before delivery. Ack Alice only after the write succeeds.
- The client id makes resends idempotent if Alice's app retries.
- On reconnect, Bob asks for "everything after seq N" in each conversation.

## Worked example: Uber matching (outline)

- **Ingest:** driver apps send location every few seconds to a location service that updates an in-memory geo index (cell to driver set). 1M drivers / 4 s = 250k writes/s, spread across shards by region.
- **Request:** rider asks for a ride; matching queries the rider's cell and neighbors, filters available drivers, ranks by ETA.
- **Offer:** matching sets the chosen driver to "offered" with a conditional write and a 10–15 s lease. If the driver declines or times out, the lease expires and the next driver is offered.
- **Trip:** a state machine (requested, accepted, arrived, in progress, completed) in a durable store. Location history for the trip goes to cheaper storage.
- **Failure:** if a location shard dies, drivers re-report within seconds and the index rebuilds itself. That is why it can live in memory.

---

**Practice this live:** [SD Mock · Design Facebook Messenger](https://app.toughtongueai.com/run/sd-mock-design-facebook-messenger-677e37f03df2a2a45567fbf2/) · [SD Mock · Design Uber Backend](https://app.toughtongueai.com/run/sd-mock-design-uber-backend-67aecdcb99c8b68a630f7588/) · [SD Mock · Design Yelp / Nearby Friends](https://app.toughtongueai.com/run/sd-mock-design-yelp-nearby-friends-67aecdcb99c8b68a630f758a/)

Learn first with a coach: [SD Coach · Real-Time Chat and Collaboration](https://app.toughtongueai.com/run/sd-coach-real-time-chat-and-collaboration-6ae5ed4059cfb2ce2aea46ee/)

Read next: [reading/06-real-time-and-location.md](../reading/06-real-time-and-location.md)
