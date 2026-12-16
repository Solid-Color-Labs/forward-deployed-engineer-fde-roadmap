# Optional Track 3: Senior Backend System Design Interview Checklist

**Outside the 65 core hours.** The four core `✏️ Design` sessions in Weeks 3, 8, 10, and 12 focus strictly on **FDE & AI System Design** (Text-to-SQL & evals, RAG & `pgvector` indexing, agent tool security, and production FDE handover). Use this checklist whenever you want a focused senior-level brush-up on classic distributed backend fundamentals for system design interviews.

## Interview delivery framework (start here)

Most senior system design interviews fail on pacing and structure, not raw knowledge. Use a consistent 45-minute cadence: functional requirements → non-functional requirements → core entities & API → working high-level design → 2–3 deep dives.

- 🎬 [How to Answer Any System Design Interview (The Delivery Framework)](https://www.youtube.com/watch?v=FkLAEAcQXcc) (Hello Interview, 14 min, Nov 2026): full watch, or `4:14–13:02` for estimation rules, high-level design discipline, and staff-level deep dives
- 📖 [The seven-step answer](https://github.com/priyankavergadia/fde-cookbook/blob/main/02-engineering/seven-step-answer.md) (The FDE Cookbook): FDE-flavored structure for system design readouts

---

## 1. Scaling & Architecture

**Senior checklist — be ready to explain trade-offs, not just definitions:**
- [ ] **Caching patterns:** Cache-aside vs. write-through vs. write-back vs. write-around; why you delete rather than update on write.
- [ ] **Cache failure modes:** Stampede (thundering herd + request coalescing/locking), avalanche (TTL jitter), penetration (bloom filters / negative caching), hot keys, and cold starts.
- [ ] **Redis operations:** Persistence trade-offs (RDB snapshots vs. AOF multi-part logs vs. hybrid), eviction policies (`allkeys-lru`, `allkeys-lfu`, `volatile-ttl`), and memory sizing.
- [ ] **Consistent hashing:** Why `hash(key) % N` breaks on node add/remove, how the hash ring + virtual nodes rebalance load without hot spots.
- [ ] **Load balancing & statelessness:** L4 vs. L7 load balancing, health checks, connection draining, and keeping app tiers stateless so horizontal autoscaling is trivial.

**Curated references:**
- 📖 [Caching](https://www.hellointerview.com/learn/system-design/core-concepts/caching) (Hello Interview, 15 min)
- 🎬 [Caching Was HARD Until I Learned These 17 Concepts](https://www.youtube.com/watch?v=zgMYBhenPOI) (System Design School, 11 min, Oct 2026): dense walkthrough of all 17 concepts; `4:30–10:30` covers write patterns, stampede/avalanche/penetration, hot keys, and failover
- 📖 [Redis key eviction](https://redis.io/docs/latest/develop/reference/eviction/) (Redis docs)
- 📖 [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) (Redis docs): RDB vs. AOF trade-offs on Redis 7+
- 🎬 [Consistent Hashing](https://www.youtube.com/watch?v=vccwdhfqIrI) (Hello Interview, 7 min, Feb 2025): full 7 min (`3:01–6:28` for ring mechanics and virtual nodes)

---

## 2. Databases & Storage

**Senior checklist — be ready to draw failure scenarios:**
- [ ] **Replication:** Single-leader (sync vs. async, failover/split-brain), multi-leader, and leaderless (quorums `W + R > N`, sloppy quorums); mitigating replication lag (read-your-writes, monotonic reads).
- [ ] **Sharding & partitioning:** Range vs. hash partitioning, choosing a shard key, hot-key / celebrity-shard mitigation, secondary indexes (local vs. global), and online resharding.
- [ ] **Transaction isolation:** Read Committed, Repeatable Read / Snapshot Isolation (MVCC), Serializable (2PL vs. SSI); exact anomalies prevented (dirty read, non-repeatable read, phantom, write skew).
- [ ] **CAP & consistency models:** Why network partitions are unavoidable, linearizability vs. causal vs. eventual consistency, and conflict resolution (LWW, CRDTs).
- [ ] **Query plans & indexing:** B-Tree vs. LSM-Tree write/read amplification trade-offs; reading Postgres `EXPLAIN (ANALYZE, BUFFERS)` output.

**Curated references:**
- 📖 *Designing Data-Intensive Applications* (Martin Kleppmann): **Ch. 5** (Replication), **Ch. 6** (Partitioning), **Ch. 7** (Transactions), **Ch. 9** (Consistency and Consensus)
- 🎬 [Distributed Systems 5.1: Replication](https://www.youtube.com/watch?v=mBUCF1WGI_I) (Martin Kleppmann, 25 min, Oct 2020): timeless primary-source lecture on idempotency, timestamps, and tombstones
- 🎬 [Distributed Systems 7.3: Eventual consistency](https://www.youtube.com/watch?v=9uCP3qHNbWw) (Martin Kleppmann, 15 min, Oct 2020): linearizability vs. availability under partitions and convergent conflict resolution
- 🎬 [Sharding in System Design Interviews](https://www.youtube.com/watch?v=L521gizea4s) (Hello Interview, 31 min, Nov 2025): watch `3:35–29:30` for sharding strategies, hot-shard/resharding challenges, and interview framing
- 📖 [Transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) (PostgreSQL docs, 17 min): concrete MVCC and SSI behavior in Postgres
- 📖 [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) (PostgreSQL docs)

---

## 3. Communication & APIs

**Senior checklist — be ready to justify protocol and delivery guarantees:**
- [ ] **Sync vs. async:** When to use REST/gRPC vs. durable queues/event logs (Kafka, SQS) to decouple spikes, isolate blast radius, and absorb slow downstream dependencies.
- [ ] **Delivery semantics & idempotency:** Why "exactly-once" over a network really means at-least-once delivery + idempotent consumers (idempotency keys, transactional outbox pattern).
- [ ] **Rate limiting:** Token bucket, leaky bucket, fixed window, sliding window log/counter; per-tenant vs. global limits; returning `429 Too Many Requests` + `Retry-After`.
- [ ] **API contracts at scale:** Cursor vs. offset pagination, backwards-compatible schema evolution, webhooks with HMAC signatures and retry schedules, and backpressure.

**Curated references:**
- 📖 *Designing Data-Intensive Applications* (Martin Kleppmann): **Ch. 11** (Stream Processing — partitioned logs, consumer offsets, idempotence)
- 📖 [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency) (Stripe Engineering, 8 min): production-grade idempotency keys and atomic recovery
- 📖 [Rate limiting](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-rate-limiter) (Hello Interview): token bucket / sliding window and Redis atomic counters (Lua)
- 📖 [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) (OWASP): object-level auth (BOLA), rate limits, and SSRF

---

## 4. Reliability & Observability

**Senior checklist — be ready to answer "what breaks first at 10× load?":**
- [ ] **Timeouts, retries & backoff:** Every network call has a connect + read timeout; retries use exponential backoff with **full jitter** and a retry budget so retries don't amplify an outage.
- [ ] **Circuit breakers & bulkheads:** Failing fast when a downstream is degraded, half-open probing, isolating thread/connection pools per dependency, and load shedding.
- [ ] **SLOs, SLIs & SLAs:** Defining user-centric SLIs (latency p99, availability, freshness), setting an SLO below 100%, and using error budgets to govern release velocity.
- [ ] **Observability pillars:** Structured logs with correlation/trace IDs, RED metrics (Rate, Errors, Duration) for services, USE metrics (Utilization, Saturation, Errors) for resources, and distributed traces across async boundaries.

**Curated references:**
- 📖 *Designing Data-Intensive Applications* (Martin Kleppmann): **Ch. 8** (The Trouble with Distributed Systems — partial failures, unreliable clocks, GC pauses)
- 📖 [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) (AWS Builders' Library, 10 min)
- 📖 [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) (Martin Fowler, 5 min)
- 📖 [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) (Google SRE Book, Ch. 4): SLIs, SLOs, SLAs, and error budgets
- 📖 [Avoiding fallback in distributed systems](https://aws.amazon.com/builders-library/avoiding-fallback-in-distributed-systems/) (AWS Builders' Library, 12 min): why untested fallbacks often make outages worse
