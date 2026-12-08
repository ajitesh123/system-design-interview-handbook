# 08 · Reliability, Operations and Security

**What this tests:** what happens after the happy path. These questions rarely come as a whole round. They arrive as the interviewer's last 10 minutes: "this box dies", "a region goes dark", "someone steals a token". Senior candidates are expected to raise them before being asked.

**Concepts:** availability nines and error budgets, serial vs parallel availability, redundancy, failover (active-passive, active-active), RTO and RPO, timeouts, retries with backoff and jitter, circuit breakers, bulkheads, load shedding, graceful degradation, monitoring and SLOs, authentication vs authorization, OAuth and JWTs, encryption in transit and at rest, secrets, abuse prevention.

---

## Answer framework: the failure walk

Point at each box in your diagram and answer three questions:

1. **If it dies, what breaks for users?**
2. **How do we detect it?** (health checks, metrics, alerts on SLOs)
3. **How do we recover?** (redundancy, failover, retry, degrade, restore from backup)

Then add the cross-cutting pieces: timeouts on every network call, retries only for idempotent operations, a circuit breaker on flaky dependencies, and dashboards on the four golden signals (latency, traffic, errors, saturation).

---

## Warm-up

1. **What does 99.9% availability allow in downtime per month? 99.99%?**
   Tests: about 43 minutes vs about 4 minutes per month.
2. **Three services in a chain each have 99.9% availability. What is the availability of the chain?**
   Tests: serial multiplication (about 99.7%), why dependencies cost nines.
3. **What is the difference between authentication and authorization?**
   Tests: identity vs permission, where each check lives.
4. **Why add jitter to retries?**
   Tests: thundering herd, synchronized retries.
5. **What are RTO and RPO? Give values for a payments system and a photo app.**
   Tests: recovery time vs data loss, backup and replication strategy.

## Core

6. **Your primary database fails at 2 a.m. Walk me through automated failover and what users see.**
   Tests: replica promotion, fencing, replication lag data loss, connection retry.
7. **A downstream service gets slow (5 s responses instead of 50 ms). How does your service avoid falling over with it?**
   Tests: timeouts, circuit breakers, bulkheads, thread pool exhaustion.
8. **Design active-active deployment across two regions for a social app.**
   Tests: data replication, conflict handling, routing, failover drills.
9. **How do JWTs work, and what is the main operational downside?**
   Tests: signed tokens, stateless validation, revocation difficulty, short expiry plus refresh.
10. **Design login with "Sign in with Google" for your app.**
    Tests: OAuth 2.0 authorization code flow, PKCE, state parameter, session creation.
11. **Where and how would you encrypt user data in a photo-sharing app?**
    Tests: TLS in transit, encryption at rest, key management service, per-tenant keys.
12. **Define SLOs for a checkout API and explain how an error budget changes team behavior.**
    Tests: SLIs, targets, burn rate alerts, release freezes.
13. **A deploy causes 2% of requests to fail. How should your system have caught it?**
    Tests: canary releases, automatic rollback, feature flags, health metrics.
14. **Traffic spikes 20x from a bot. Protect the system without blocking real users.**
    Tests: rate limiting, WAF, CAPTCHA at the edge, load shedding by priority.

## Advanced

15. **Design a system that must keep accepting writes during a full region outage with zero acknowledged-write loss.**
    Tests: synchronous cross-region quorum, latency cost, consensus.
16. **Retries made an outage worse. Explain how, and redesign the retry policy.**
    Tests: retry storms, retry budgets, backoff, idempotency, server-side load shedding.
17. **How do you store and rotate API secrets and database passwords across 500 services?**
    Tests: secret managers, short-lived credentials, rotation without downtime, least privilege.
18. **Design audit logging for an admin panel that can change customer data.**
    Tests: append-only logs, tamper evidence, who/what/when, retention, access controls.
19. **Go from 99.9% to 99.99% for a critical API. What does it cost, and what would you change?**
    Tests: removing single points of failure, multi-AZ or multi-region, faster detection, on-call cost.
20. **A token signing key leaks. What do you do in the first hour?**
    Tests: key rotation, revocation, forcing re-auth, incident communication, forensics.

---

## Worked example: "a region goes dark" (outline)

- **Before:** two regions, both serving traffic. Each holds a full copy of data. Writes replicate asynchronously (seconds of lag).
- **Detect:** health checks from outside both regions fail; global load balancer marks the region unhealthy within about 30–60 seconds.
- **Route:** DNS or anycast moves all traffic to the surviving region. It must have headroom: run each region at no more than about 50% of total capacity, or autoscale fast.
- **Data:** the survivor promotes its replicas to primaries. Writes from the last few seconds in the dead region may be lost. Say this out loud: RPO is a few seconds, not zero.
- **Degrade:** turn off expensive non-critical features (recommendations, analytics) to save capacity.
- **Recover:** when the region returns, it resyncs as a follower before taking traffic. Reconcile any conflicting writes.

## Worked example: availability math

| Setup | Calculation | Result |
|---|---|---|
| One server at 99% | n/a | 99% (~3.65 days down/year) |
| Two independent servers, either can serve | 1 − (0.01 × 0.01) | 99.99% |
| API (99.9%) calls DB (99.9%) calls cache (99.9%), all required | 0.999³ | ~99.7% |
| Same chain, cache made optional with fallback | 0.999² | ~99.8% |

The lesson: redundancy adds nines; required dependencies remove them.

---

**Practice this live:** [SD Coach · Reliability and Security](https://app.toughtongueai.com/run/sd-coach-reliability-and-security-6ae5ec3b59cfb2ce2aea46d6/) · then stress-test a full design in [SD Mock · Design It Live](https://app.toughtongueai.com/run/sd-mock-design-it-live-6aeb29e156c518bfa6c6abe5/), where the interviewer kills a box and darkens a region.

Read next: [reading/08-reliability-and-security.md](../reading/08-reliability-and-security.md)
