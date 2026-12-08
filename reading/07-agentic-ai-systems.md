# 07 · Agentic AI and LLM Systems

**TL;DR:** Treat the model as a slow, expensive, non-deterministic service. Size in tokens. Stream everything. Bound every agent loop. Put policy in code, not in the prompt. Measure quality the way you measure latency.

---

## What changes compared with classic design

| Classic | LLM system |
|---|---|
| Requests per second | Tokens per second (input and output) |
| CPU-bound, cheap per request | GPU-bound, cents per request is possible |
| Milliseconds | Seconds, so streaming matters |
| Deterministic | Same input can give different output |
| Unit tests | Evals on datasets, plus online monitoring |
| Business rules in code | Rules still in code; the model proposes, code disposes |

---

## Anatomy of an LLM app

```mermaid
flowchart LR
  U[User] --> GW[Gateway<br/>auth, token rate limits]
  GW --> APP[App service]
  APP --> CTX[Context builder]
  CTX --> HIST[(Conversation history)]
  CTX --> RAG[Retriever]
  RAG --> VEC[(Vector + keyword index)]
  CTX --> LLM[Model router and serving]
  LLM -->|stream| APP -->|SSE| U
  APP --> TOOLS[Tool executor<br/>sandboxed]
  APP -. traces .-> OBS[Evals and observability]
```

### Sizing in tokens

Example: 1M daily users, 10 requests each, 1,500 input tokens (system prompt + history + retrieved docs) and 300 output tokens.

- Input: 1M × 10 × 1,500 = 15B tokens/day.
- Output: 1M × 10 × 300 = 3B tokens/day ≈ 35,000 output tokens/s on average.
- **So this means:** input dominates volume, so trimming context and caching shared prefixes (like a long system prompt) cut cost most. Output tokens are generated one at a time and dominate GPU time and latency.

### Streaming

Users judge speed by **time to first token**. Stream tokens with server-sent events (simple, one-way) or WebSockets (if the client also sends live input, as in voice). Support cancellation: when the user hits stop, cancel generation to free the GPU.

### Serving and GPUs

- **Batching:** GPUs are far more efficient processing many sequences at once. Continuous batching adds new requests to a running batch as others finish.
- **Routing:** send easy requests to a small, cheap model and hard ones to a large one. A classifier or simple rules decide.
- **Fairness:** per-tenant token quotas and weighted queues stop one customer from starving others.
- **Fallback:** a second provider or model for outages and overload.

---

## Retrieval-augmented generation (RAG)

1. **Ingest:** parse documents, split into chunks (often a few hundred tokens, with some overlap), embed each chunk, store vectors and text.
2. **Retrieve:** embed the query, fetch top-k by similarity. Hybrid search (keyword + vector) is usually more robust than either alone.
3. **Re-rank:** a second model orders candidates by relevance.
4. **Generate:** put the best chunks in the prompt and ask the model to answer with citations.

Design points interviewers probe: access control (users must only retrieve what they are allowed to see), freshness (re-index on change), chunking strategy, and how you measure retrieval quality.

---

## The agent loop

An agent repeats: think, choose a tool, call it, read the result, decide what next, until done.

```mermaid
flowchart TB
  S[Task] --> P[Model plans next step]
  P -->|tool call| T[Execute tool in sandbox]
  T --> O[Observation added to context]
  O --> C{Done or budget hit?}
  C -- no --> P
  C -- yes --> R[Answer or hand off to a human]
```

### Budgets are not optional

| Budget | Why |
|---|---|
| Max steps | Stops infinite loops |
| Max tokens / cost per task | Stops runaway spend |
| Max wall-clock time | Keeps the user experience bounded |
| Max side effects | Caps damage (for example, refunds per day) |

### Tools

- Each tool has a typed schema, a permission scope and a timeout.
- Tools with side effects (refund, send email, merge code) need **idempotency keys** and often **human confirmation**.
- Run code and browsing in a **sandbox** with no access to secrets.
- Treat every tool result and retrieved document as untrusted input: it can contain **prompt injection**.

### Memory

- **Short-term:** the conversation itself, trimmed or summarized to fit.
- **Long-term:** extracted facts or summaries stored per user, retrieved when relevant. Give users a way to view and delete them.

---

## Guardrails and safety

- Input checks: abuse, PII, injection patterns.
- Output checks: policy violations, leaking secrets, unsupported claims.
- **Policy in code:** "refunds over $50 need a human" is an `if` statement, not a prompt line.
- Human handoff with full context when the agent is unsure or the user asks.
- Audit log of every tool call with inputs, outputs and who approved it.

---

## Quality: evals and observability

- **Offline:** a curated dataset of real tasks with expected outcomes. Run it on every prompt or model change; block releases that regress.
- **LLM-as-judge:** useful at scale; calibrate it against human ratings.
- **Online:** task success rate, escalation rate, user feedback, latency, tokens and cost per task.
- **Tracing:** every step of every agent run, with redaction of personal data.

---

## Real-time voice

Voice adds a strict latency budget: people notice gaps above roughly a second. The pipeline is speech-to-text, then the model, then text-to-speech, and **each stage must stream**. Detect the end of the user's turn quickly but not too eagerly, start speaking from the first sentence fragment, and stop instantly when the user interrupts (barge-in). Co-locate services to cut network hops.

---

## Watch

- [Anatomy of an LLM app](https://www.loom.com/share/c73faec7ecc94d38b0cbcc371f197bb6)
- [Agents that use tools](https://www.loom.com/share/0ec6eb25956f453d9c64742af801ec74)
- [Real-time voice AI](https://www.loom.com/share/844c507ce90346dfae58cf37528c3d54)
- [Design ChatGPT walkthrough](https://www.loom.com/share/ce1a040ed8f7461280d1ac6748c01a48)

## Practice

- [SD Coach · Agentic AI](https://app.toughtongueai.com/run/sd-coach-agentic-ai-6ae5ebf559cfb2ce2aea46c7/)
- [SD Coach · Agentic AI Architectures (Slides)](https://app.toughtongueai.com/run/sd-coach-agentic-ai-architectures-slides-6ab751b1fd47f0e57a8cd46b/)
- Mocks: [Design ChatGPT](https://app.toughtongueai.com/run/sd-mock-design-chatgpt-6ab965e611ad3a77fcfea79f/) · [Design Claude Code](https://app.toughtongueai.com/run/sd-mock-design-claude-code-6aba0d5f11ad3a77fcfeaeff/) · [AI Customer Support](https://app.toughtongueai.com/run/sd-mock-design-an-ai-customer-support-system-6ab963316a5e3fc883a90660/) · [Real-Time Voice AI](https://app.toughtongueai.com/run/sd-mock-design-a-real-time-voice-ai-6ab965bbd019e960621fffea/) · [File Uploader for AI Chat](https://app.toughtongueai.com/run/sd-mock-design-a-file-uploader-for-an-ai-chat-app-6ab96338d019e960621fffce/) · [LLM Query Batching](https://app.toughtongueai.com/run/sd-mock-design-an-llm-query-batching-system-6ab965dad019e960621fffec/)
