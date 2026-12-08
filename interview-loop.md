# The System Design Interview Loop

What to expect, round by round, and how each piece is scored. Loops differ by company, team and level, so treat this as the common pattern candidates report and confirm the specifics with your recruiter.

**Contents**

- [Where design sits in a loop](#where-design-sits-in-a-loop)
- [Inside the design round, minute by minute](#inside-the-design-round-minute-by-minute)
- [What interviewers score](#what-interviewers-score)
- [How the bar shifts by level](#how-the-bar-shifts-by-level)
- [Round variants you may see](#round-variants-you-may-see)
- [Common prompts and the mock to practice](#common-prompts-and-the-mock-to-practice)
- [Common failure modes](#common-failure-modes)
- [Questions to ask your recruiter](#questions-to-ask-your-recruiter)

---

## Where design sits in a loop

| Stage | Format | Length | Who runs it | Design content | Practice |
|---|---|---|---|---|---|
| Recruiter screen | Call | 20–30 min | Recruiter | None. Learn the loop and the target level | n/a |
| Phone or video screen | Shared editor | 45–60 min | Engineer | Mostly coding. Senior roles sometimes get a 15–20 min design question | [SD Coach · The System Design Interview](https://app.toughtongueai.com/run/sd-coach-the-system-design-interview-6ae5eb5aa813091933093c98/) |
| Onsite design round 1 | Whiteboard or online diagram tool | 45–60 min | Senior or staff engineer | One open "Design X" prompt | [SD Mock · Design It Live](https://app.toughtongueai.com/run/sd-mock-design-it-live-6aeb29e156c518bfa6c6abe5/) |
| Onsite design round 2 (senior+) | Same | 45–60 min | Staff engineer or manager | A second prompt, often in the team's domain, or a deeper dive | Pick from [question-bank/](question-bank/README.md) |
| Other onsite rounds | Varies | 45–60 min each | Engineers, manager | Coding, behavioral; sometimes ML or infra design | See [Related handbooks](README.md#-related-handbooks) |
| Debrief / hiring committee | Written feedback | n/a | Panel | Design signal is often the main input to level | n/a |

Rule of thumb that candidates report: mid-level loops usually have one design round; senior and staff loops have two, and the design rounds carry the most weight in leveling.

---

## Inside the design round, minute by minute

A 45-minute round, after a few minutes of introductions:

| Minutes | Step | What you do | What the interviewer listens for |
|---|---|---|---|
| 0–5 | **Scope** | Ask who the users are, which features matter, read vs write mix, scale, latency and consistency needs. Write functional and non-functional requirements down | Do you narrow the problem before solving it? |
| 5–10 | **Estimate** | Users, QPS (average and peak), storage per year, bandwidth. Round hard | Do the numbers drive later choices? |
| 10–25 | **High-level design** | API, data model, boxes and arrows for the main read and write paths | Is there a working end-to-end design early? |
| 25–40 | **Deep dive** | Go deep on the hardest one or two parts: the hot path, the bottleneck, the failure | Depth, trade-offs, awareness of limits |
| 40–45 | **Wrap up** | Bottlenecks, failure modes, monitoring, what you would do next | Self-critique and judgment |

In 60-minute rounds, each step simply gets more room, mostly the deep dive. The interviewer will often steer the deep dive; follow their lead.

Watch: [Four steps in 45 minutes](https://www.loom.com/share/4183d51c3cb447ea834653df0019c7cd) · [Draw so they can follow](https://www.loom.com/share/5dfcc1d7023e453194f506cd06348d64)

---

## What interviewers score

The exact rubric is company-specific. Most write-ups cover these five signals:

| Signal | Strong | Weak |
|---|---|---|
| Problem scoping | Asks focused questions, states assumptions, writes requirements | Starts drawing boxes in minute one |
| High-level design | A complete, simple design that works before any optimization | Over-engineered, or missing the write path |
| Deep dive and trade-offs | Names two options, picks one, says why and what it costs | One option presented as the only answer |
| Scale and reliability | Finds the bottleneck with numbers; handles failure and hot spots | "Add more servers" without saying where or why |
| Communication | Drives the conversation, checks in, keeps the diagram readable | Silent for minutes, or needs the interviewer to lead |

Watch: [What the interviewer is scoring](https://www.loom.com/share/c815e758750c482390eafd599a172736) · Read: [reading/01-framework-and-rubric.md](reading/01-framework-and-rubric.md)

---

## How the bar shifts by level

| Level | What "good" usually looks like |
|---|---|
| New grad / junior | Rarely a full design round. If asked: a sensible high-level design and clear reasoning |
| Mid-level | A complete working design, correct use of standard components, one solid deep dive with guidance |
| Senior | Drives the whole round. Finds the bottleneck unprompted. Trade-offs backed by numbers. Covers failure |
| Staff and above | Frames the problem, questions requirements, reasons about cost, operations, evolution and team boundaries |

---

## Round variants you may see

| Variant | What changes | How to prepare |
|---|---|---|
| Product design ("Design Instagram") | Broad scope, user-facing features | Scope hard. Pick two or three features |
| Infrastructure design ("Design a rate limiter", "Design a KV store") | Narrow scope, deeper internals | Know the algorithms and their failure modes |
| API / object design | Endpoints, data model, pagination, versioning | Practice writing clean APIs on the board |
| Domain round (ML, data, mobile) | Domain-specific components | Use the matching handbook in [Related handbooks](README.md#-related-handbooks) |
| AI / LLM system design | Tokens, GPUs, streaming, retrieval, agents, evals | Read [reading/07-agentic-ai-systems.md](reading/07-agentic-ai-systems.md) |
| Review an existing design | You critique and improve a diagram | Practice finding single points of failure and hot spots |

---

## Common prompts and the mock to practice

The course has no company-specific rooms. Instead, these are the classic prompts that candidates commonly report across companies, each with a matching voice mock.

| Prompt | Category | Mock |
|---|---|---|
| Design Pastebin / a URL shortener | Classic web | [SD Mock · Design Pastebin](https://app.toughtongueai.com/run/sd-mock-design-pastebin-67aecdc999c8b68a630f7584/) |
| Design a news feed | Classic web | [SD Mock · Design Facebook News Feed](https://app.toughtongueai.com/run/sd-mock-design-facebook-news-feed-67aecdcc99c8b68a630f758c/) |
| Design Twitter | Classic web | [SD Mock · Design Twitter](https://app.toughtongueai.com/run/sd-mock-design-twitter-67aecdce99c8b68a630f759e/) |
| Design search autocomplete | Classic web | [SD Mock · Design Typeahead Suggestion](https://app.toughtongueai.com/run/sd-mock-design-typeahead-suggestion-67aecdcd99c8b68a630f7594/) |
| Design tweet search | Classic web | [SD Mock · Design Twitter Search](https://app.toughtongueai.com/run/sd-mock-design-twitter-search-67aecdcc99c8b68a630f7590/) |
| Design Instagram | Media | [SD Mock · Design Instagram](https://app.toughtongueai.com/run/sd-mock-design-instagram-67aecdce99c8b68a630f759c/) |
| Design a rate limiter | Infrastructure | [SD Mock · Design an API Rate Limiter](https://app.toughtongueai.com/run/sd-mock-design-an-api-rate-limiter-67aecdcc99c8b68a630f7592/) |
| Design a notification system | Async | [SD Mock · Design a Notification System](https://app.toughtongueai.com/run/sd-mock-design-a-notification-system-6ae5eb2a2c88ebb83ea85911/) |
| Design a web crawler | Async | [SD Mock · Design a Web Crawler](https://app.toughtongueai.com/run/sd-mock-design-a-web-crawler-676a42c0ae833c968b618f1b/) |
| Design a key-value store | Storage | [SD Mock · Design a Key-Value Store](https://app.toughtongueai.com/run/sd-mock-design-a-key-value-store-6ae5e7b62c88ebb83ea858cb/) |
| Design Dropbox / Google Drive | Storage | [SD Mock · Design Dropbox](https://app.toughtongueai.com/run/sd-mock-design-dropbox-67aecdce99c8b68a630f759a/) |
| Design Ticketmaster | Transactional | [SD Mock · Design Ticketmaster](https://app.toughtongueai.com/run/sd-mock-design-ticketmaster-67aecdcb99c8b68a630f7586/) |
| Design a chat app | Real time | [SD Mock · Design Facebook Messenger](https://app.toughtongueai.com/run/sd-mock-design-facebook-messenger-677e37f03df2a2a45567fbf2/) |
| Design Uber | Location | [SD Mock · Design Uber Backend](https://app.toughtongueai.com/run/sd-mock-design-uber-backend-67aecdcb99c8b68a630f7588/) |
| Design Yelp / nearby friends | Location | [SD Mock · Design Yelp / Nearby Friends](https://app.toughtongueai.com/run/sd-mock-design-yelp-nearby-friends-67aecdcb99c8b68a630f758a/) |
| Design YouTube / Netflix | Media | [SD Mock · Design YouTube / Netflix](https://app.toughtongueai.com/run/sd-mock-design-youtube-netflix-67aecdcd99c8b68a630f7596/) |
| Design ChatGPT | AI systems | [SD Mock · Design ChatGPT](https://app.toughtongueai.com/run/sd-mock-design-chatgpt-6ab965e611ad3a77fcfea79f/) |
| Design a coding agent | AI systems | [SD Mock · Design Claude Code](https://app.toughtongueai.com/run/sd-mock-design-claude-code-6aba0d5f11ad3a77fcfeaeff/) |
| Design an AI support agent | AI systems | [SD Mock · Design an AI Customer Support System](https://app.toughtongueai.com/run/sd-mock-design-an-ai-customer-support-system-6ab963316a5e3fc883a90660/) |
| Design a real-time voice assistant | AI systems | [SD Mock · Design a Real-Time Voice AI](https://app.toughtongueai.com/run/sd-mock-design-a-real-time-voice-ai-6ab965bbd019e960621fffea/) |
| Design file upload for an AI chat app | AI systems | [SD Mock · Design a File Uploader for an AI Chat App](https://app.toughtongueai.com/run/sd-mock-design-a-file-uploader-for-an-ai-chat-app-6ab96338d019e960621fffce/) |
| Design LLM request batching | AI systems | [SD Mock · Design an LLM Query Batching System](https://app.toughtongueai.com/run/sd-mock-design-an-llm-query-batching-system-6ab965dad019e960621fffec/) |
| Your choice, with stress tests | Capstone | [SD Mock · Design It Live](https://app.toughtongueai.com/run/sd-mock-design-it-live-6aeb29e156c518bfa6c6abe5/) |

Companies tend to favor prompts close to their own product, so a social company may ask about feeds and a marketplace may ask about matching or payments. That is a pattern, not a guarantee.

---

## Common failure modes

| Failure | What it looks like | Fix |
|---|---|---|
| Jumping to boxes | Drawing a load balancer before asking a single question | Spend the first 5 minutes on scope. Write requirements |
| Number theater | Pages of math that never influence a decision | Compute only what changes a choice: QPS, storage, bandwidth |
| Buzzword stacking | Kafka, Redis, Cassandra, Kubernetes in minute 12 with no reason | Name a component only with the problem it solves |
| No write path | Read path is lovely; how data gets in is unclear | Trace one write and one read end to end before deep diving |
| One-option answers | "We use NoSQL" | Name the alternative and why you rejected it |
| Ignoring failure | Nothing happens when a node, a region or a dependency dies | Ask yourself "what if this box dies?" for every box |
| Losing the clock | 30 minutes on requirements, no deep dive | Glance at the time at each step boundary |
| Going silent | Thinking quietly for minutes | Narrate: "I'm weighing two options here..." |

Watch: [Trade-off phrases](https://www.loom.com/share/34546f466be94862b640fdb95f175fa3) · [A full interview, annotated](https://www.loom.com/share/cee4f10e4f2642f99be20ab1d32b5b60)

---

## Questions to ask your recruiter

- How many design rounds are in my loop, and how long is each?
- Is the design round product-style, infrastructure-style, or domain-specific?
- Which diagram tool will we use (whiteboard, a specific online tool, a shared doc)?
- What level am I being considered for, and does the design round influence leveling?
- Is there an AI or ML system design round for this role?

Next: pick a category in [question-bank/README.md](question-bank/README.md) or follow the [study plan](study-plan.md).
