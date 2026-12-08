# Reading Guides

Eight short, original guides to the ideas that come up in almost every system design round. Each takes 10–15 minutes to read and ends with the matching videos and a live session to practice.

| # | Guide | You will be able to | Pairs with |
|---|---|---|---|
| 01 | [The Four-Step Framework and the Rubric](01-framework-and-rubric.md) | Run a 45-minute round with a clear structure and know what is scored | [SD Coach · The System Design Interview](https://app.toughtongueai.com/run/sd-coach-the-system-design-interview-6ae5eb5aa813091933093c98/) |
| 02 | [Scaling From One Server, and the Building Blocks](02-scaling-and-building-blocks.md) | Grow a design step by step and justify every component | [SD Coach · From One Server to Millions](https://app.toughtongueai.com/run/sd-coach-from-one-server-to-millions-6ae5eba359cfb2ce2aea46b3/) |
| 03 | [Back-of-the-Envelope Estimation](03-estimation.md) | Size QPS, storage and bandwidth in two minutes and draw conclusions | [SD Coach · Back-of-the-Envelope Estimation](https://app.toughtongueai.com/run/sd-coach-back-of-the-envelope-estimation-6ae5ebe6a813091933093ca6/) |
| 04 | [The Data Layer: Choose, Replicate, Split](04-data-layer.md) | Pick a store, plan replication and sharding, explain CAP and quorums | [SD Coach · The Data Layer](https://app.toughtongueai.com/run/sd-coach-the-data-layer-6ae5ec07a813091933093caf/) |
| 05 | [Async Work, Events and Data Pipelines](05-async-events-and-pipelines.md) | Use queues and logs safely: duplicates, retries, ordering, outbox | [SD Coach · Event-Driven Systems and Notifications](https://app.toughtongueai.com/run/sd-coach-event-driven-systems-and-notifications-6ae5eb8b2c88ebb83ea8593a/) |
| 06 | [Real-Time Systems and Location](06-real-time-and-location.md) | Design chat, presence, collaboration and geo search | [SD Coach · Real-Time Chat and Collaboration](https://app.toughtongueai.com/run/sd-coach-real-time-chat-and-collaboration-6ae5ed4059cfb2ce2aea46ee/) |
| 07 | [Agentic AI and LLM Systems](07-agentic-ai-systems.md) | Size in tokens, design RAG and agent loops, add guardrails and evals | [SD Coach · Agentic AI](https://app.toughtongueai.com/run/sd-coach-agentic-ai-6ae5ebf559cfb2ce2aea46c7/) |
| 08 | [Reliability and Security](08-reliability-and-security.md) | Reason about nines, failover, retries, auth and encryption | [SD Coach · Reliability and Security](https://app.toughtongueai.com/run/sd-coach-reliability-and-security-6ae5ec3b59cfb2ce2aea46d6/) |

## Where the classic designs live

The guides teach concepts. Full design outlines for specific prompts are in the question bank:

| Design | Outline in |
|---|---|
| URL shortener, news feed | [question-bank/02-classic-web-systems.md](../question-bank/02-classic-web-systems.md) |
| Key-value store | [question-bank/03-data-and-storage.md](../question-bank/03-data-and-storage.md) |
| Rate limiter, notification system | [question-bank/04-async-and-event-driven.md](../question-bank/04-async-and-event-driven.md) |
| Chat message flow, Uber matching | [question-bank/05-real-time-and-location.md](../question-bank/05-real-time-and-location.md) |
| Ticketmaster, video upload to playback | [question-bank/06-transactional-and-media.md](../question-bank/06-transactional-and-media.md) |
| ChatGPT, voice latency budget | [question-bank/07-ai-and-llm-systems.md](../question-bank/07-ai-and-llm-systems.md) |
| Region failover, availability math | [question-bank/08-reliability-and-security.md](../question-bank/08-reliability-and-security.md) |

The course also has a pre-read for every classic design (Pastebin, Twitter, Dropbox, Uber, YouTube and more). Open them from [course-map.md](../course-map.md).

## Suggested order

New to system design: 01 → 03 → 02 → 04 → 05, then pick from 06–08 based on your target role.

Short on time: 01, 03, 04. Then go straight to mocks.
