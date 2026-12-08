# 07 · Agentic AI and LLM Systems

**What this tests:** the newest kind of design round. The building blocks are familiar (queues, caches, storage, streaming), but the unit of cost is the token, the scarce resource is GPU time, and the main component is non-deterministic. Interviewers want to see you design around those facts, not around the model's magic.

**Concepts:** token-based estimation, streaming over SSE or WebSockets, the agent loop and its budgets, tool calling, retrieval-augmented generation, chunking and embeddings, vector search, context windows and memory, prompt caching, GPU batching and routing, rate limits per tenant, guardrails, human handoff, evals and observability, voice latency budgets.

---

## Answer framework: the LLM system checklist

| Layer | Questions to answer out loud |
|---|---|
| Traffic | Requests/s, input and output tokens per request, tokens/s overall, peak |
| Model serving | Hosted API or self-served? GPUs needed? Batching? Routing small vs large models? |
| Context | What goes into the prompt: history, retrieved docs, tool results? How is it trimmed? |
| Agent loop | Max steps, max tokens, max wall time, max cost per task. What stops a runaway loop? |
| Tools | Which tools, with which permissions, run where (sandbox)? Idempotent? |
| Safety | Input and output filters, PII handling, policies enforced in code, human escalation |
| Quality | Offline eval set, online metrics, tracing each step, feedback loop |
| Latency | Time to first token, tokens per second, end-to-end budget (voice is strict) |

---

## Warm-up

1. **Estimate GPU or API cost for a chat assistant with 1 million daily users, 10 messages each, 500 input and 300 output tokens per message.**
   Tests: tokens/day, input vs output pricing, caching repeated prefixes.
2. **Why do chat apps stream responses token by token? What protocol do you use?**
   Tests: time to first token, SSE vs WebSockets, cancellation.
3. **What is retrieval-augmented generation, and when is it better than fine-tuning?**
   Tests: freshness, citations, access control, cost.
4. **What does an "agent loop" do, and what are its failure modes?**
   Tests: plan-act-observe, infinite loops, tool errors, cost runaway.
5. **How do you stop a long conversation from overflowing the context window?**
   Tests: truncation, summarization, retrieval of past turns, memory stores.

## Core

6. **Design ChatGPT: accounts, conversations, streaming answers, file uploads.**
   Tests: conversation store, streaming gateway, model routing, rate limits, attachments.
7. **Design a coding agent that edits a repository, runs tests and proposes a change.**
   Tests: sandboxed execution, tool permissions, step budgets, diff review, context selection.
8. **Design an AI customer support agent that answers from help docs and can issue refunds under $50.**
   Tests: RAG over docs, tool calling with limits, policy in code, human handoff, audit logs.
9. **Design a real-time voice assistant with under 800 ms from end of speech to first audio.**
   Tests: streaming speech-to-text, turn detection, streaming LLM, streaming text-to-speech, interruption handling.
10. **Design the file uploader for an AI chat app: users drop a 200-page PDF and ask questions about it.**
    Tests: upload path, async parsing, chunking, embeddings, vector index per user, status to the client.
11. **Design a batching system that groups LLM requests to keep GPUs busy without hurting latency.**
    Tests: dynamic batching, max wait time, priority lanes, continuous batching, fairness.
12. **How do you serve 50 enterprise tenants fairly from one shared GPU pool?**
    Tests: per-tenant quotas, token-based rate limits, weighted fair queuing, isolation.
13. **Design a semantic search over 100 million support tickets.**
    Tests: embedding pipeline, vector index choice, hybrid keyword plus vector, re-ranking.
14. **Users report the assistant "forgot" what they said yesterday. Design long-term memory.**
    Tests: memory extraction, storage, retrieval at prompt time, user control and deletion.
15. **How do you evaluate a support agent before and after each prompt or model change?**
    Tests: golden datasets, LLM-as-judge with human calibration, regression gates, online A/B.
16. **Design prompt and response caching for an LLM API.**
    Tests: exact-match cache, prefix caching, semantic cache risks, invalidation on model change.

## Advanced

17. **Your agent sometimes calls the refund tool twice for the same ticket. Fix it at the system level.**
    Tests: idempotency keys on tools, state machine per ticket, confirmation steps.
18. **The model provider has an outage. What does your product do?**
    Tests: multi-provider fallback, degraded modes, queueing, clear user messaging.
19. **Route requests between a small fast model and a large slow model. How do you decide per request?**
    Tests: classifiers, confidence thresholds, cost vs quality, escalation on failure.
20. **Design guardrails for an agent that can browse the web and send emails on a user's behalf.**
    Tests: prompt injection, allowlists, human confirmation for side effects, sandboxing, audit.
21. **A voice agent talks over the user and responds late. Break down the latency budget and redesign.**
    Tests: VAD and turn detection, streaming everywhere, co-located services, barge-in.
22. **Design observability for a multi-step agent: what do you log, trace and alert on?**
    Tests: per-step traces, token and cost metrics, tool error rates, PII redaction in logs.

---

## Worked example: Design ChatGPT (outline)

```mermaid
flowchart LR
  C[Client] -->|HTTPS + SSE| GW[API gateway: auth, rate limit]
  GW --> CHAT[Chat service]
  CHAT --> CONV[(Conversation store)]
  CHAT --> CTX[Context builder]
  CTX --> RET[Retrieval: files, memory]
  CTX --> ROUTER[Model router]
  ROUTER --> POOL1[Small model pool]
  ROUTER --> POOL2[Large model pool]
  POOL1 & POOL2 -->|token stream| CHAT
  CHAT -->|token stream| C
  CHAT -. traces, tokens, cost .-> OBS[Observability]
```

- **Scope:** sign in, start a conversation, stream answers, keep history, upload files. Free and paid tiers.
- **Estimate in tokens:** 10M DAU × 10 messages × 800 tokens ≈ 80B tokens/day ≈ 1M tokens/s average. That number sizes the GPU fleet or the API bill.
- **Request path:** gateway checks auth and per-user token limits; chat service loads recent turns, builds context, calls the router; tokens stream back over SSE; the final message is saved.
- **GPU efficiency:** continuous batching on the serving tier; separate pools per model; queue with a max wait so batching never adds more than a few hundred ms.
- **Deep dives:** context trimming, prefix caching for long system prompts, tier-based priority when GPUs are saturated, cancellation when the user hits stop (free the GPU slot).
- **Failure:** model pool saturated, so fall back to a smaller model or queue with a visible message. Save partial answers so a dropped connection can resume.

## Worked example: voice agent latency budget (outline)

| Stage | Budget (illustrative) | How to stay in budget |
|---|---|---|
| End-of-speech detection | 200–300 ms | Tuned voice activity detection plus a turn-taking model |
| Speech-to-text final | ~100 ms after end of speech | Streaming STT, partial transcripts while the user talks |
| LLM first token | 200–400 ms | Small or fast model, short prompts, prefix cache |
| Text-to-speech first audio | ~100 ms | Stream TTS from the first sentence fragment |
| Network | 50–100 ms | Co-locate services, keep media on a persistent connection |

Total: roughly 700–900 ms. Say which stage you would cut first and why. Handle barge-in: when the user speaks, stop playback and cancel generation.

---

**Practice this live:** [SD Mock · Design ChatGPT](https://app.toughtongueai.com/run/sd-mock-design-chatgpt-6ab965e611ad3a77fcfea79f/) · [SD Mock · Design Claude Code](https://app.toughtongueai.com/run/sd-mock-design-claude-code-6aba0d5f11ad3a77fcfeaeff/) · [SD Mock · Design an AI Customer Support System](https://app.toughtongueai.com/run/sd-mock-design-an-ai-customer-support-system-6ab963316a5e3fc883a90660/) · [SD Mock · Design a Real-Time Voice AI](https://app.toughtongueai.com/run/sd-mock-design-a-real-time-voice-ai-6ab965bbd019e960621fffea/) · [SD Mock · Design a File Uploader for an AI Chat App](https://app.toughtongueai.com/run/sd-mock-design-a-file-uploader-for-an-ai-chat-app-6ab96338d019e960621fffce/) · [SD Mock · Design an LLM Query Batching System](https://app.toughtongueai.com/run/sd-mock-design-an-llm-query-batching-system-6ab965dad019e960621fffec/)

Learn first with a coach: [SD Coach · Agentic AI](https://app.toughtongueai.com/run/sd-coach-agentic-ai-6ae5ebf559cfb2ce2aea46c7/) · [SD Coach · Agentic AI Architectures (Slides)](https://app.toughtongueai.com/run/sd-coach-agentic-ai-architectures-slides-6ab751b1fd47f0e57a8cd46b/)

Read next: [reading/07-agentic-ai-systems.md](../reading/07-agentic-ai-systems.md)
