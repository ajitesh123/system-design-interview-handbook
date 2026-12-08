# 01 · The Four-Step Framework and the Rubric

**TL;DR:** A design round rewards a clear process more than a clever architecture. Scope, estimate, design, deep dive. Keep the clock. Say every trade-off out loud.

---

## Why a framework at all

The prompt is deliberately vague. "Design Instagram" could fill a semester. The interviewer is not checking whether you can rebuild Instagram. They are checking whether you can turn ambiguity into a plan, make sound choices under time pressure, and explain them so a teammate could follow.

A framework helps in three ways:

- It stops you from skipping scoping, the most common early mistake.
- It gives the interviewer a map, so they can steer without interrupting you.
- It frees your attention for the hard part, because you are not deciding what to do next.

---

## The four steps

```mermaid
flowchart LR
  A[1. Scope<br/>~5 min] --> B[2. Estimate<br/>~5 min]
  B --> C[3. High-level design<br/>~15 min]
  C --> D[4. Deep dive<br/>~15 min]
  D --> E[Wrap-up<br/>~5 min]
```

### 1. Scope the problem

Ask questions until you can write two short lists.

**Functional requirements** (what it does). Pick 2–4:

- "Users can post a photo with a caption."
- "Users see a feed of people they follow."
- "Users can like and comment."

**Non-functional requirements** (how well it does it):

- Scale: daily users, read/write ratio.
- Latency: "feed loads in under 300 ms at p99".
- Consistency: "a like can show up a few seconds late; a payment cannot".
- Availability: "feed reads should keep working when writes are degraded".

Also say what is **out of scope**: "I'll skip DMs, ads and search unless you want them."

Good scoping questions:

| Ask | Why it matters |
|---|---|
| Who are the users and how many? | Sets the scale |
| Which features matter most? | Narrows the design |
| Read-heavy or write-heavy? | Decides caching and storage |
| How fresh must data be? | Decides consistency model |
| Global or one region? | Decides deployment |
| Any hard constraints (cost, compliance)? | Removes options early |

### 2. Estimate

Only compute numbers that will change a decision. Usually:

- Average and peak QPS for reads and writes.
- Storage per year.
- Bandwidth for media-heavy systems.

Round aggressively. 86,400 seconds is "about 100,000". Say the result and what it implies: "About 50 TB a year. That rules out a single database for media, so bytes go to object storage."

Details: [03-estimation.md](03-estimation.md).

### 3. High-level design

Draw the simplest system that satisfies the functional requirements end to end.

1. Write the API (3–5 endpoints).
2. Sketch the data model (main entities and keys).
3. Draw boxes and arrows for the main **write path** and **read path**.

Stop and check in: "This works for the basic case. I'd like to go deeper on the feed generation, since that's where scale bites. Does that match what you want?"

### 4. Deep dive

Pick the one or two hardest parts. For each:

- State the problem with a number: "50M followers means 50M writes per post."
- Offer two or three options.
- Choose one, and say the cost.
- Handle failure: "if this worker dies mid-fan-out..."

### Wrap-up

Summarize the design in four sentences. Name the bottlenecks you would watch, what you would monitor, and what you would build next.

---

## What gets written down

Most interviewers fill in something close to these five signals. Rubrics differ by company, so treat this as the common shape.

| Signal | What earns it |
|---|---|
| Scoping | Clear requirements, sensible assumptions, explicit out-of-scope list |
| Design | Complete, simple, working design before optimizing |
| Trade-offs and depth | Options compared, choices justified with numbers, limits admitted |
| Scale and reliability | Bottlenecks found, hot spots handled, failure handled |
| Communication | Drives the session, structured, readable diagram, checks in |

---

## Phrases that score

- "Let me confirm the scope before I draw anything."
- "I'm assuming X. If that's wrong, the design changes in Y."
- "Two options here. A is simpler; B scales further. Given our numbers, A is enough for now."
- "The cost of this choice is Z. I'd revisit it if traffic passed W."
- "Let me walk one request through the whole system."
- "Here's what breaks first, and how we'd know."

Watch the full set: [Trade-off phrases](https://www.loom.com/share/34546f466be94862b640fdb95f175fa3).

---

## Drawing so they can follow

- Left to right: client, edge, services, storage.
- Label every arrow with what flows (request, event, bytes).
- Number the steps of the main path.
- Keep the write path and read path visually separate.
- Leave room. You will add boxes in the deep dive.

---

## Watch

- [Four steps in 45 minutes](https://www.loom.com/share/4183d51c3cb447ea834653df0019c7cd)
- [What the interviewer is scoring](https://www.loom.com/share/c815e758750c482390eafd599a172736)
- [Draw so they can follow](https://www.loom.com/share/5dfcc1d7023e453194f506cd06348d64)

## Practice

- Learn the steps live: [SD Coach · The System Design Interview](https://app.toughtongueai.com/run/sd-coach-the-system-design-interview-6ae5eb5aa813091933093c98/)
- Then run a full round: [SD Mock · Design Pastebin](https://app.toughtongueai.com/run/sd-mock-design-pastebin-67aecdc999c8b68a630f7584/)
