# 02 · Classic Web Systems

**What this tests:** the prompts most candidates see first. URL shorteners, feeds, typeahead and search are popular because they are small enough to finish in 45 minutes yet each hides one hard problem: ID generation, fan-out, prefix lookup, or index updates.

**Concepts:** unique IDs, base62 encoding, read-heavy caching, fan-out on write vs read, celebrity accounts, tries, top-k precomputation, inverted indexes, ranking, pagination.

---

## Answer framework: find the "one hard thing"

| Prompt | The hard thing | Usual answer shape |
|---|---|---|
| URL shortener / Pastebin | Short, unique, non-guessable IDs at high write rates | ID service (range allocation or Snowflake-style) + base62 + heavy cache |
| News feed / Twitter timeline | Assembling a feed fast for users who follow thousands | Fan-out on write for most, fan-out on read for celebrities |
| Typeahead | Sub-50 ms answers for every keystroke | Trie or prefix map with precomputed top-k per prefix, rebuilt offline |
| Search | Matching words across billions of docs, fresh | Inverted index, sharded by doc or term, near-real-time indexing |
| Instagram | Media bytes dominate everything | Object storage + CDN for bytes, DB for metadata, feed as above |

Say the hard thing out loud in minute 5. Spend the deep dive on it.

---

## Warm-up

1. **Design a URL shortener. How long must the short code be to last 10 years at 100 million new links a month?**
   Tests: base62 math (62^7 ≈ 3.5 trillion), estimation, ID length.
2. **Should a short link redirect with 301 or 302? What do you lose with each?**
   Tests: browser caching, analytics, HTTP semantics.
3. **Design Pastebin. Where do the paste bodies live, and where does the metadata live?**
   Tests: object storage vs database, size limits, expiry.
4. **How would you let pastes expire after a user-chosen time?**
   Tests: TTL fields, lazy deletion on read, background sweeper.
5. **Design the "like" counter on a post that can get a million likes in an hour.**
   Tests: write contention, sharded counters, eventual consistency.

## Core

6. **Design a news feed for a social network with 300 million daily users.**
   Tests: fan-out on write vs read, feed cache, ranking, pagination.
7. **One account has 50 million followers and posts. Walk me through what your feed system does.**
   Tests: celebrity problem, hybrid push-pull, write amplification.
8. **Design Twitter's home timeline and tweet posting.**
   Tests: timeline cache per user, fan-out workers, storage of tweets vs timelines.
9. **Design search autocomplete for a site that gets 100,000 keystrokes per second.**
   Tests: tries, top-k per prefix, caching at the edge, debounce on the client.
10. **How do new trending queries get into your typeahead suggestions within minutes?**
    Tests: streaming aggregation, offline rebuild vs incremental update, versioned swaps.
11. **Design tweet search: users type words and get recent matching tweets in under 200 ms.**
    Tests: inverted index, sharding by time or term, merge across shards, freshness.
12. **Design Instagram: post photos, follow people, see a feed.**
    Tests: signed upload URLs, thumbnails, CDN, metadata store, feed generation.
13. **How do you generate unique IDs across 100 servers without a single bottleneck?**
    Tests: UUID vs ticket server vs Snowflake-style IDs, clock skew, sortability.
14. **Design a pastebin that must not let anyone guess other people's private pastes.**
    Tests: random vs sequential IDs, ID entropy, access control.
15. **How would you paginate a feed that changes while the user scrolls?**
    Tests: cursors, stable sort keys, dedupe on the client.

## Advanced

16. **Your feed fan-out queue is 30 minutes behind after a celebrity posts. What do you do now, and what do you change for next time?**
    Tests: backpressure, priority queues, skipping inactive users, hybrid model.
17. **Add ranking to the feed (not just reverse chronological). What changes in the architecture?**
    Tests: candidate generation vs scoring, feature store, latency budget, precompute vs online.
18. **Typeahead must support 20 languages and personal history. How does the design change?**
    Tests: per-locale tries, personalization layer, merge of global and personal results.
19. **Build analytics for a URL shortener: clicks per link per hour, top referrers, by country.**
    Tests: click event stream, async logging off the redirect path, aggregation, OLAP store.
20. **A search index shard falls 10 minutes behind on indexing. How do users notice, and how do you fix it?**
    Tests: freshness monitoring, replay from a log, shard rebalancing.

---

## Worked example: URL shortener (outline)

```mermaid
flowchart LR
  C[Client] --> LB[Load balancer]
  LB --> API[Shortener service]
  API --> CACHE[(Cache: code to URL)]
  API --> DB[(Links table, sharded by code)]
  API --> IDS[ID range allocator]
  API -. click event .-> Q[[Event stream]] --> AGG[Analytics]
```

- **Scope:** create short link, redirect, optional custom alias and expiry. Read-heavy, roughly 100:1.
- **Estimate:** 100M new links/month ≈ 40 writes/s, about 4,000 redirects/s average. 5 years × 1.2B links × ~500 bytes ≈ 3 TB. Small.
- **IDs:** each server leases a block of 1 million integers from an allocator, encodes them in base62. 7 characters cover trillions. Mention the trade-off: sequential codes are guessable; add a shuffle or use random IDs with a uniqueness check if that matters.
- **Read path:** cache code to URL with high hit rate. Redirect with 302 if analytics matter, 301 if not.
- **Deep dive options:** hot links (cache, CDN edge redirects), custom alias collisions (unique constraint), expiry (TTL + lazy delete), analytics (fire an event, never block the redirect).
- **Failure:** allocator down? Servers keep serving from their leased blocks for hours.

## Worked example: news feed fan-out (outline)

- **Write path (most users):** post saved, then a fan-out worker writes the post id into each follower's feed cache (a capped list).
- **Write path (celebrities above N followers):** do not fan out. Store the post once.
- **Read path:** read the user's cached feed, merge in recent posts from the celebrities they follow, rank, return a page with a cursor.
- **Numbers that justify it:** a user with 50M followers would cause 50M cache writes per post. A reader follows maybe 5–10 celebrities, so merging on read costs a few extra lookups.
- **Trade-offs to say:** push gives fast reads and wasted work for inactive users; pull gives cheap writes and slow reads. Hybrid buys both at the cost of two code paths.

---

**Practice this live:** [SD Mock · Design Pastebin](https://app.toughtongueai.com/run/sd-mock-design-pastebin-67aecdc999c8b68a630f7584/) · [SD Mock · Design Twitter](https://app.toughtongueai.com/run/sd-mock-design-twitter-67aecdce99c8b68a630f759e/) · [SD Mock · Design Facebook News Feed](https://app.toughtongueai.com/run/sd-mock-design-facebook-news-feed-67aecdcc99c8b68a630f758c/) · [SD Mock · Design Typeahead Suggestion](https://app.toughtongueai.com/run/sd-mock-design-typeahead-suggestion-67aecdcd99c8b68a630f7594/) · [SD Mock · Design Twitter Search](https://app.toughtongueai.com/run/sd-mock-design-twitter-search-67aecdcc99c8b68a630f7590/) · [SD Mock · Design Instagram](https://app.toughtongueai.com/run/sd-mock-design-instagram-67aecdce99c8b68a630f759c/)

Learn first with a coach: [SD Coach · Unique IDs and the URL Shortener](https://app.toughtongueai.com/run/sd-coach-unique-ids-and-the-url-shortener-6ae5ebf559cfb2ce2aea46c8/) · [SD Coach · News Feeds and Typeahead](https://app.toughtongueai.com/run/sd-coach-news-feeds-and-typeahead-6ae5ec3b59cfb2ce2aea46d5/)
