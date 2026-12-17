&lt;div align=&quot;center&quot;&gt;

# Ankit Pathak

### Senior Software Engineer — Distributed Systems, Control Planes & High-Throughput Backends

**10+ years** building high-throughput control planes, event-driven platforms, and resilient cloud-native microservices across **Ciena R&D**, **Nucleus Software**, and **Amdocs** · Gurugram, India

[LinkedIn](https://www.google.com/search?q=https%3A%2F%2Fwww.linkedin.com%2Fin%2Fchieflyambitious%2F)
[LeetCode](https://www.google.com/search?q=https%3A%2F%2Fleetcode.com%2Fu%2Fchieflyambitious%2F)
[](mailto:ankitpathak7696@gmail.com)
[](https://github.com/chieflyambitious)

&lt;/div&gt;

---

### Production Impact at Scale

| Scale & Reliability | Performance & JVM Tuning | Sync-Storm Resilience | Engineering Leadership |
| :--- | :--- | :--- | :--- |
| **10,000+** concurrent network nodes synced in real time | **80%** reduction in OOM crashes via heap-dump & leak fixes | **60%** cut in redundant RPCs via coalescing & micro-batching | Led **3-engineer** control-plane pod & mentored **4+** engineers |
| **99.99%** inventory consistency across distributed pipelines | **50%** lower p99 latency & **40%** faster API responses | **90%+** fewer false disconnects & **55%** faster MTTR | Authored **RFCs / ADRs** aligning **4+** cross-org teams |

---

### Featured Architecture & Systems Projects

> Production-oriented reference architectures built to demonstrate distributed systems resilience, JVM mechanical sympathy, and safe production AI—complete with benchmarks, profiling artifacts, and evaluation harnesses.

#### 1. [Distributed Control-Plane State Reconciler](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fchieflyambitious%2FDistributed-Control-Plane-Reconciler)
`Java 17` · `Spring Boot 3` · `Prometheus` · `Grafana` · `Micrometer`
- Reconciles desired vs. actual state across a simulated fleet of **10,000 virtual nodes** under bursty network-flap sync storms.
- Implements **per-node request coalescing** (**86.2% RPC load reduction**, 42.5k ev/s → 5.2k RPC/s), **monotonic fencing-token CAS guards** to prevent stale-cache races, and **deterministic delta-sync → full-sync fallback** on missed sequence numbers (keeping P99 at **342 ms** under a 500 ms SLO).

#### 2. [JVM Tail-Latency \& GC Tuning Benchmark Lab](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fchieflyambitious%2FJVM-Tail-Latency-GC-Benchmark-Lab)
`Java 21` · `Spring Boot 3` · `G1GC vs. Generational ZGC` · `async-profiler` · `JFR` · `Eclipse MAT`
- Reproducible two-branch lab (`baseline` vs. step-by-step `optimized`) diagnosing and fixing unbounded queues, global monitor contention, 64KB/req allocation churn, and static `HashMap` memory leaks.
- Cuts **P99 latency by 96% (482 ms → 19 ms)**, reduces max GC STW pauses from **312 ms → 0.85 ms** with Generational ZGC, and boosts throughput **4.3× (1,840 → 7,920 RPS)**—complete with flame graphs and dominator-tree heap-dump findings.

#### 3. [High-Throughput Event-Driven Orchestrator](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fchieflyambitious%2FHigh-Throughput_EventDrivenOrchestrator)
`Java 17` · `Spring Boot 3` · `Apache Kafka (KRaft)` · `Micrometer` · `Docker`
- Event-driven orchestration engine featuring **hysteresis-based Kafka consumer pause/resume** (80% high / 40% low watermarks) to prevent consumer rebalance storms and OOMs.
- Pairs an **AIMD adaptive concurrency limiter**, `MANUAL_IMMEDIATE` offset commits with an idempotency store, and non-blocking tiered retry / Dead-Letter Queue (DLQ) routing.

#### 4. [Agentic Telemetry Triage \& RCA Engine](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fchieflyambitious%2FAgentic-Telemetry-Triage-RCA)
`Python 3.11` · `FastAPI` · `OpenTelemetry` · `Prometheus` · `Pydantic`
- Moves beyond naive LLM wrappers by correlating **OpenTelemetry trace DAGs**, **Prometheus latency spikes**, and trace-linked logs deterministically before synthesis.
- Ships with an **anti-hallucination grounding verifier**, fail-closed **read-only vs. human-approved remediation guardrails**, structured JSON incident summaries, and a 12-scenario eval harness (**100% RCA accuracy**, **0% hallucination rate**, **100% guardrail enforcement**).

---

### Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages & Frameworks** |       |
| **Distributed Systems** |     |
| **Cloud, DevOps & Observability** |         |
| **Data Stores** |     |

---

### How I Engineer Systems

- **Design for failure storms, not happy paths**: Bounded queues, request coalescing, fencing tokens, and deterministic full-sync fallbacks beat ad-hoc retries under partial network partitions.
- **Measure before tuning**: Drive latency and memory wins with JFR recordings, `async-profiler` flame graphs, heap-dump dominator trees, and p99/p99.9 SLOs.
- **Ship AI with production guardrails**: Pair deterministic telemetry correlation with grounding checks, structured schemas, automated evals, and human-in-the-loop approval for mutating actions.
- **Align through clarity**: Use crisp RFCs, ADRs, and TDD guardrails to scale engineering quality across teams.

---

### GitHub Activity

&lt;div align=&quot;center&quot;&gt;

&lt;img height=&quot;165&quot; src=&quot;https://github-readme-stats.vercel.app/api?username=chieflyambitious&amp;show_icons=true&amp;theme=transparent&amp;hide_border=true&amp;title_color=58A6FF&amp;icon_color=58A6FF&amp;text_color=8B949E&quot; alt=&quot;Ankit Pathak GitHub Stats&quot; /&gt;
&lt;img height=&quot;165&quot; src=&quot;https://github-readme-stats.vercel.app/api/top-langs/?username=chieflyambitious&amp;layout=compact&amp;theme=transparent&amp;hide_border=true&amp;title_color=58A6FF&amp;text_color=8B949E&quot; alt=&quot;Top Languages&quot; /&gt;

&lt;/div&gt;
