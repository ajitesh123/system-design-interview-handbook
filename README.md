<a href="https://app.toughtongueai.com/collections/677e38473df2a2a45567fbf4/?utm_source=github&utm_medium=banner&utm_campaign=system-design-interview-handbook"><img src="assets/banner.png" alt="System Design Interview Handbook: question bank, interview loop, videos and AI mock interviews" width="100%"></a>

# System Design Interview Handbook

A free, practical handbook for the system design round: the framework, the numbers, the building blocks, 160+ real-style questions by category, and voice mock interviews you can take tonight.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Practice: free AI mocks](https://img.shields.io/badge/practice-free%20AI%20mocks-2ea44f.svg)](https://app.toughtongueai.com/collections/677e38473df2a2a45567fbf4/?utm_source=github&utm_medium=readme&utm_campaign=system-design-interview-handbook)
[![Questions: 160+](https://img.shields.io/badge/questions-160%2B-blue.svg)](question-bank/README.md)
[![Videos: 43](https://img.shields.io/badge/videos-43-orange.svg)](videos.md)

Most candidates do not fail system design because they lack knowledge. They fail because they never practiced saying it out loud, under a clock, while someone pokes holes in the design. This repo gives you the knowledge in a compact form and points every topic at a live mock where you can rehearse it.

---

## 👥 Who this is for

| You are | Start with |
|---|---|
| A backend or full-stack engineer with a design round coming up | [study-plan.md](study-plan.md), 2-week sprint |
| New to system design (new grad, frontend, mobile, data) | [reading/01-framework-and-rubric.md](reading/01-framework-and-rubric.md), then the 4-week plan |
| Senior or staff, rusty on interviews | The Advanced questions in [question-bank/](question-bank/README.md) and the capstone mock |
| Preparing for AI or LLM system design | [reading/07-agentic-ai-systems.md](reading/07-agentic-ai-systems.md) and [question-bank/07-ai-and-llm-systems.md](question-bank/07-ai-and-llm-systems.md) |
| An interviewer calibrating a rubric | [interview-loop.md](interview-loop.md#what-interviewers-score) |

---

## ⏱️ Start in 10 minutes

1. **Take a baseline.** Run the capstone mock [SD Mock · Design It Live](https://app.toughtongueai.com/run/sd-mock-design-it-live-6aeb29e156c518bfa6c6abe5/). Pick a photo app, a chat app or a ride-hailing app and design it out loud. Your scored report tells you where to start.
2. **Open the full course.** [System Design Interview Prep: AI Coach Edition](https://app.toughtongueai.com/collections/677e38473df2a2a45567fbf4/?utm_source=github&utm_medium=readme&utm_campaign=system-design-interview-handbook) has 20 modules: short videos, readings, a coach per topic and a mock per classic design.
3. **Pick a round from the question bank.** Open [question-bank/README.md](question-bank/README.md), choose the category your report flagged, and work three questions on paper before you mock one.

---

## 📦 What's inside

| Path | What it is |
|---|---|
| [interview-loop.md](interview-loop.md) | How a system design round runs, minute by minute, and where it sits in a full loop |
| [question-bank/](question-bank/README.md) | 162 questions in 8 categories, each tagged with the concepts it tests, plus worked outlines |
| [reading/](reading/README.md) | 8 short original guides: framework, scaling, estimation, data layer, async, real time, AI systems, reliability |
| [cheatsheets/](cheatsheets/README.md) | One-pagers: latency and powers of two, estimation formulas, building-block trade-offs |
| [study-plan.md](study-plan.md) | 2-week sprint and 4-week plan, day by day, plus a night-before checklist |
| [course-map.md](course-map.md) | Every module of the course in order: video, reading, coach, mock |
| [videos.md](videos.md) | All 43 short videos with the session to practice next |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to suggest a question, fix a number or improve a guide |

---

## 🗺️ The interview loop at a glance

| Stage | Typical length | System design content |
|---|---|---|
| Recruiter screen | 20–30 min | None. Ask which rounds include design and at what level |
| Technical phone screen | 45–60 min | Usually coding. Some teams add a short design question for senior roles |
| Onsite: system design | 45–60 min | One open prompt ("Design X"). One round for mid-level, often two for senior and staff |
| Onsite: other rounds | 45–60 min each | Coding, behavioral, sometimes a domain deep dive (ML, infra, mobile) |
| Debrief | n/a | Design performance often decides the level you are offered |

Formats vary by company and team. Confirm the exact loop with your recruiter. Details: [interview-loop.md](interview-loop.md).

---

## 🎙️ Practice out loud with AI

Each session on [Tough Tongue AI](https://www.toughtongueai.com/system-design-interview/) is a live voice conversation, not a quiz.

- **Coaches** (Coach Nora) teach one topic by building it with you, step by step, then ask you to explain it back.
- **Mocks** put you in front of an interviewer persona who keeps a shared notepad of your requirements and math, watches an architecture board as you draw, gives hints only when you stall, and pushes with follow-ups ("what happens when this node dies?").
- **After every session** you get a scored report and a transcript: what you covered, what you missed, and what to say next time.

### The 12 mocks worth doing first

| # | Mock | Why it matters |
|---|---|---|
| 1 | [Design It Live (capstone)](https://app.toughtongueai.com/run/sd-mock-design-it-live-6aeb29e156c518bfa6c6abe5/) | Full round with stress tests: 10x traffic, a dead box, a dark region |
| 2 | [Design Pastebin](https://app.toughtongueai.com/run/sd-mock-design-pastebin-67aecdc999c8b68a630f7584/) | The cleanest warm-up: IDs, storage split, caching |
| 3 | [Design Twitter](https://app.toughtongueai.com/run/sd-mock-design-twitter-67aecdce99c8b68a630f759e/) | Fan-out on write vs read, the celebrity problem |
| 4 | [Design Typeahead Suggestion](https://app.toughtongueai.com/run/sd-mock-design-typeahead-suggestion-67aecdcd99c8b68a630f7594/) | Tries, precomputed top-k, update pipelines |
| 5 | [Design an API Rate Limiter](https://app.toughtongueai.com/run/sd-mock-design-an-api-rate-limiter-67aecdcc99c8b68a630f7592/) | Algorithms, shared counters, race conditions |
| 6 | [Design a Notification System](https://app.toughtongueai.com/run/sd-mock-design-a-notification-system-6ae5eb2a2c88ebb83ea85911/) | Queues, retries, idempotency, third-party providers |
| 7 | [Design a Key-Value Store](https://app.toughtongueai.com/run/sd-mock-design-a-key-value-store-6ae5e7b62c88ebb83ea858cb/) | Consistent hashing, quorums, repair |
| 8 | [Design Ticketmaster](https://app.toughtongueai.com/run/sd-mock-design-ticketmaster-67aecdcb99c8b68a630f7586/) | Contention, holds, never selling a seat twice |
| 9 | [Design Facebook Messenger](https://app.toughtongueai.com/run/sd-mock-design-facebook-messenger-677e37f03df2a2a45567fbf2/) | WebSockets, ordering, presence, offline delivery |
| 10 | [Design Uber Backend](https://app.toughtongueai.com/run/sd-mock-design-uber-backend-67aecdcb99c8b68a630f7588/) | Geo-indexing, high-rate location writes, matching |
| 11 | [Design YouTube / Netflix](https://app.toughtongueai.com/run/sd-mock-design-youtube-netflix-67aecdcd99c8b68a630f7596/) | Upload, transcoding DAG, adaptive bitrate, CDN |
| 12 | [Design ChatGPT](https://app.toughtongueai.com/run/sd-mock-design-chatgpt-6ab965e611ad3a77fcfea79f/) | Token streaming, GPU capacity, context and memory |

Every other mock and coach is listed in [course-map.md](course-map.md).

---

## 🎬 Watch

Short animated explainers, 2–6 minutes each, free on Loom.

| Video | Covers |
|---|---|
| [Four steps in 45 minutes](https://www.loom.com/share/4183d51c3cb447ea834653df0019c7cd) | The framework and its clock |
| [What the interviewer is scoring](https://www.loom.com/share/c815e758750c482390eafd599a172736) | The signals that end up in the write-up |
| [Estimation out loud](https://www.loom.com/share/97b65c4ff1cb4191a927160142b66b34) | Back-of-the-envelope math without freezing |
| [Sharding and consistent hashing](https://www.loom.com/share/86e03a191e5d4b3f8f4d0f3a08995aab) | Splitting data without reshuffling it all |
| [News feed: push or pull](https://www.loom.com/share/f4993cd4168d4ff8aa0f71803ecf5cad) | The most asked trade-off in the round |
| [Sell every seat once](https://www.loom.com/share/85801b2a73424e78bc832e796df3d4ce) | Concurrency and correctness under load |
| [Agents that use tools](https://www.loom.com/share/0ec6eb25956f453d9c64742af801ec74) | The agent loop as a system design problem |
| [A full interview, annotated](https://www.loom.com/share/cee4f10e4f2642f99be20ab1d32b5b60) | What a strong round sounds like end to end |

All 43 videos: [videos.md](videos.md).

---

## 📅 Study plan

Two tracks in [study-plan.md](study-plan.md):

- **2-week sprint** for an interview already on the calendar: one topic, one video, one mock per day.
- **4-week plan** if you are starting from scratch or aiming at senior and staff levels.

Both end with a night-before checklist.

---

## 🧭 How to use this repo well

- **Read less, speak more.** One reading guide, then one mock. Repeat.
- **Keep your numbers in your head.** The [cheatsheets](cheatsheets/README.md) fit on one screen each. Rehearse them until you can recite them.
- **Say the trade-off, every time.** "I chose X because Y; the cost is Z; I would revisit it if W." Interviewers write down that sentence.
- **Review your transcript.** The fastest improvement comes from reading what you actually said.

More on prep: [system design interview course](https://www.toughtongueai.com/blog/system-design-interview-course), [system design interviews 101](https://www.toughtongueai.com/blog/system-design-interviews-101), [mock interviews](https://www.toughtongueai.com/blog/system-design-mock-interviews), [prep with AI](https://www.toughtongueai.com/blog/system-design-interview-prep-with-ai).

---

## 🔗 Related handbooks

- [PM Interview Handbook](https://github.com/ajitesh123/pm-interview-handbook): product sense, execution, strategy and behavioral rounds
- [FDE Interview Handbook](https://github.com/ajitesh123/fde-interview-handbook): forward deployed engineer loops, customer scenarios, deployment design
- [AI Engineer Interview Handbook](https://github.com/ajitesh123/ai-engineer-interview-handbook): LLM apps, RAG, evals, agents and ML system design

---

## 🤝 Contributing

Found a wrong number, a broken link, or a question you were asked that is missing? Open an issue or a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

Text is licensed under [CC BY 4.0](LICENSE). Copyright Ajitesh Abhishek. Share and adapt with attribution.
