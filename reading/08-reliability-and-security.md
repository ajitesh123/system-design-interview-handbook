# 08 · Reliability and Security

**TL;DR:** Every box fails. Know what each nine costs, put timeouts and bounded retries on every call, fail over on purpose, and degrade instead of dying. On security, separate who you are from what you may do, encrypt everywhere, and keep secrets out of code.

---

## Availability in nines

| Target | Downtime per year | Downtime per month |
|---|---|---|
| 99% | ~3.65 days | ~7.3 hours |
| 99.9% | ~8.8 hours | ~43 minutes |
| 99.99% | ~53 minutes | ~4.3 minutes |
| 99.999% | ~5.3 minutes | ~26 seconds |

How availability combines:

- **In series** (all required): multiply. 99.9% × 99.9% × 99.9% ≈ 99.7%.
- **In parallel** (any one is enough): 1 − product of failure rates. Two 99% replicas: 1 − 0.01² = 99.99%, assuming independent failures.

Each extra nine roughly means: remove another single point of failure, detect faster, recover automatically, and staff on-call. It costs real money. Ask whether the product needs it.

---

## Redundancy and failover

| Pattern | How | Trade-off |
|---|---|---|
| Active-passive | Standby takes over when primary fails | Simple; standby capacity sits idle; failover takes time |
| Active-active | All sites serve traffic | Better use of capacity; data conflicts and harder consistency |
| Multi-AZ | Copies in separate data centers in one region | Survives a building failure; low latency between copies |
| Multi-region | Copies on different continents | Survives a regional outage; higher replication lag |

**RTO** (recovery time objective): how long you can be down. **RPO** (recovery point objective): how much recent data you can lose. Asynchronous replication means RPO is "a few seconds", not zero. Say that out loud.

### Failover pitfalls

- **Split brain:** two nodes both think they are primary. Use fencing tokens or a consensus-based lock.
- **Cold standby:** a standby that never takes traffic may not work when needed. Test failover regularly.
- **Capacity:** the survivor must handle all the load. Run each region with enough headroom.

---

## Surviving slow and failing dependencies

```mermaid
flowchart LR
  S[Your service] -->|timeout 200 ms| CB{Circuit breaker}
  CB -- closed --> D[Dependency]
  CB -- open --> F[Fallback:<br/>cache, default, degrade]
```

| Tool | What it does |
|---|---|
| Timeouts | Never wait forever. Set them below your own caller's timeout |
| Retries with backoff and jitter | Recover from blips without synchronized storms |
| Retry budgets | Cap retries to a small percent of traffic so they cannot double load during an outage |
| Idempotency | Makes retries safe for writes |
| Circuit breaker | Stops calling a failing dependency for a while; fails fast instead |
| Bulkheads | Separate pools per dependency so one slow service cannot take all threads |
| Load shedding | Reject low-priority work early when overloaded |
| Graceful degradation | Serve a stale feed, hide recommendations, keep the core path alive |

---

## Observability

- **Four golden signals:** latency, traffic, errors, saturation.
- **SLI / SLO / error budget:** measure what users feel (SLI), set a target (SLO, for example 99.9% of checkout requests succeed under 500 ms), and spend the remaining budget on releases. When it is spent, slow down.
- **Logs, metrics, traces:** traces across services find where time goes.
- **Safe deploys:** canaries, automatic rollback on error spikes, feature flags to turn off a bad change without a deploy.

---

## Security essentials

### Authentication vs authorization

- **Authentication:** who are you? Passwords plus MFA, or sign-in through an identity provider.
- **Authorization:** what may you do? Role-based or attribute-based checks, enforced on the server for every request.

### OAuth 2.0 and tokens

- **Authorization code flow with PKCE** for web and mobile apps signing in through another provider.
- **JWTs** are signed tokens any service can verify without a database call. Downside: hard to revoke. Keep access tokens short-lived (minutes) and use refresh tokens that can be revoked.
- **Sessions** stored server-side are easy to revoke but need a lookup.

### Encryption

- **In transit:** TLS everywhere, including between internal services where practical.
- **At rest:** disk and database encryption; for sensitive fields, application-level encryption.
- **Keys:** in a key management service, never in code. Rotate on a schedule and on any suspected leak.

### Secrets and least privilege

- Secrets in a secret manager, injected at runtime, short-lived where possible.
- Each service gets only the permissions it needs.
- Audit logs for admin actions: who, what, when, from where. Append-only.

### Abuse

- Rate limits per user, per IP and per API key.
- Bot defenses at the edge (challenge pages, behavior signals).
- Input validation everywhere; parameterized queries against injection.

---

## The five-minute reliability pass

Use this at the end of any design round:

1. Walk each box: what if it dies? How would we know?
2. Name the single points of failure and remove the worst one.
3. Put timeouts and retry policy on the main path.
4. State RTO and RPO for the core data.
5. Say what you would monitor and alert on.

---

## Watch

- [Nines and failover](https://www.loom.com/share/f6e0e936d1014d058b8c5e7efbacbd21)
- [What each nine costs](https://www.loom.com/share/d89cf0ff734d41428505bb0cd55b0030)
- [Auth and encryption](https://www.loom.com/share/275a967bbcd94e37bffcc47d9bde5911)

## Practice

- [SD Coach · Reliability and Security](https://app.toughtongueai.com/run/sd-coach-reliability-and-security-6ae5ec3b59cfb2ce2aea46d6/)
- Stress-test a whole design: [SD Mock · Design It Live](https://app.toughtongueai.com/run/sd-mock-design-it-live-6aeb29e156c518bfa6c6abe5/)
