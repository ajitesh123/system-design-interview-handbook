# 06 · Real-Time Systems and Location

**TL;DR:** Real-time systems keep connections open and route messages to whichever server holds the recipient. Location systems split the map into cells and keep moving things in memory. Both need a clear story for reconnects, ordering and hot spots.

---

## Part 1: Real-time messaging

### Why not just HTTP?

With polling, every client asks "anything new?" every few seconds. Most answers are "no". At tens of millions of clients that is a flood of wasted requests, and messages still arrive late. A **WebSocket** keeps one connection open and lets the server push the moment something happens. **Server-sent events** do the same one way (server to client), which is enough for live scores or streaming text.

### The three layers

```mermaid
flowchart LR
  subgraph Clients
    A[Alice]
    B[Bob]
  end
  A <-->|WebSocket| G1[Gateway 1]
  B <-->|WebSocket| G2[Gateway 2]
  G1 & G2 --> CS[Chat service]
  CS --> REG[(Session registry: user to gateway)]
  CS --> MS[(Message store)]
  CS --> PN[Push notifications]
```

1. **Gateways** hold connections. They are stateful: each knows which users it holds. Keep them thin.
2. **Chat service** handles logic: persist, look up the recipient's gateway, forward.
3. **Storage** persists every message before delivery, so offline users can sync later.

### One message, step by step

1. Alice's app sends the message with a client-generated id (for safe retries).
2. The chat service appends it to the conversation with the next sequence number.
3. Alice gets an ack with that sequence number (one check mark).
4. The service looks up Bob in the registry. If online, it forwards to his gateway; Bob's app acks (two check marks).
5. If Bob is offline, a push notification is sent. When he reconnects, his app asks for everything after his last seen sequence number.

### Ordering

Use a per-conversation sequence number assigned by the server. Client clocks are not trustworthy. Global ordering across conversations is unnecessary and expensive.

### Groups and channels

- Small groups: fan out each message to members' gateways.
- Huge channels (thousands to millions): do not push every message to everyone. Clients subscribe to channels they are viewing; others get a badge count.

### Presence

Presence is surprisingly expensive. Users send heartbeats; a missing heartbeat for N seconds means offline. Do not broadcast every status change to every friend. Send presence only for people currently on screen, and refresh it lazily.

### When a gateway dies

All its clients reconnect at once. Add jittered backoff on the client so they do not stampede. Registry entries for that gateway expire. Clients sync missed messages by sequence number.

---

## Part 2: Live collaboration

Two users type in the same document at once. Their edits must converge.

| Approach | Idea | Trade-off |
|---|---|---|
| Operational transform (OT) | A central server transforms concurrent operations against each other | Needs a central sequencer per document; well proven |
| CRDTs | Data structures that merge in any order to the same result | Works peer to peer and offline; more metadata |

In an interview, either is fine if you explain why. Also cover cursors and presence (ephemeral, not persisted), periodic snapshots plus an operation log, and permissions.

---

## Part 3: Location-based systems

### Indexing space

| Index | How it works | Good for |
|---|---|---|
| Geohash | Encodes lat/long as a string; shared prefix means nearby | Simple, works with ordinary key-value stores |
| Quadtree | Splits a region into four until each cell has few points | Uneven density (cities vs countryside) |
| Hierarchical cells (S2-style, H3-style) | Sphere divided into nested cells | Global coverage, even-ish cell sizes |

To find nearby things: compute the user's cell, include neighboring cells (to handle edges), fetch candidates, then filter by exact distance.

### Static vs moving

- **Yelp-style (places rarely move):** build the index offline, cache heavily, scale reads with replicas. The hard part is ranking and filters, not freshness.
- **Uber-style (drivers move constantly):** a driver reports every few seconds. One million drivers at one update per 4 seconds is 250,000 writes per second. Keep the current location index **in memory**, sharded by region. Persist only what you need (trip history), asynchronously.

### Matching

1. Rider requests a ride.
2. Matching service finds available drivers in nearby cells, ranks by ETA.
3. It offers the trip to one driver with a conditional state change (available to offered) and a short timeout, so two riders never get the same driver.
4. On accept, a trip record is created and a state machine takes over.

### Nearby friends

Both sides move. Options: each user subscribes to updates from friends (fan-out on change), or each user publishes to a cell channel and subscribes to nearby cells. Send updates only when someone moves meaningfully, to save battery and bandwidth. Make privacy explicit: opt-in, coarse distance, expiry.

---

## Common mistakes

- Treating gateways as stateless and forgetting the registry.
- No plan for reconnect storms.
- Writing every location ping to a disk database.
- Ignoring cell edges ("the nearest driver is 50 m away, in the next cell").

---

## Watch

- [Real-time chat](https://www.loom.com/share/a947ddbb10d347af936c5ead63262b12)
- [Live collaboration](https://www.loom.com/share/1f6545c3473e45c98b7dee126e6d52db)
- [Messenger walkthrough](https://www.loom.com/share/9c43f3c50aa249c8bcfd086436f0720e)

## Practice

- [SD Coach · Real-Time Chat and Collaboration](https://app.toughtongueai.com/run/sd-coach-real-time-chat-and-collaboration-6ae5ed4059cfb2ce2aea46ee/)
- [SD Mock · Design Facebook Messenger](https://app.toughtongueai.com/run/sd-mock-design-facebook-messenger-677e37f03df2a2a45567fbf2/)
- [SD Mock · Design Uber Backend](https://app.toughtongueai.com/run/sd-mock-design-uber-backend-67aecdcb99c8b68a630f7588/)
- [SD Mock · Design Yelp / Nearby Friends](https://app.toughtongueai.com/run/sd-mock-design-yelp-nearby-friends-67aecdcb99c8b68a630f758a/)
