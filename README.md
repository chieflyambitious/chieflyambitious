<div align="center">

# Ankit Pathak

### Senior Software Engineer — Distributed Systems, Control Planes & High-Throughput Backends

**10+ years** building high-throughput control planes, event-driven platforms, and resilient cloud-native microservices across **Ciena R&D**, **Nucleus Software**, and **Amdocs** · Gurugram, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-chieflyambitious-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chieflyambitious/)
[![LeetCode](https://img.shields.io/badge/LeetCode-chieflyambitious-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/chieflyambitious/)
[![Email](https://img.shields.io/badge/Email-ankitpathak7696%40gmail.com-1F2937?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ankitpathak7696@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-chieflyambitious-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/chieflyambitious)

</div>

---

### Production Impact at Scale

| Scale & Reliability | Performance & JVM Tuning | Sync-Storm Resilience | Engineering Leadership |
| :--- | :--- | :--- | :--- |
| **10,000+** concurrent network nodes synced in real time | **80%** reduction in OOM crashes via heap-dump & leak fixes | **60%** cut in redundant RPCs via coalescing & micro-batching | Led **3-engineer** control-plane pod & mentored **4+** engineers |
| **99.99%** inventory consistency across distributed pipelines | **50%** lower p99 latency & **40%** faster API responses | **90%+** fewer false disconnects & **55%** faster MTTR | Authored **RFCs / ADRs** aligning **4+** cross-org teams |

---

### Featured Architecture & Systems Projects

> Production-oriented reference architectures built to demonstrate distributed systems resilience, JVM mechanical sympathy, and safe production AI—complete with benchmarks, profiling artifacts, and evaluation harnesses.

#### 1. [Distributed Control-Plane State Reconciler](https://github.com/chieflyambitious/Distributed-Control-Plane-Reconciler)
`Java 17` · `Spring Boot 3` · `Prometheus` · `Grafana` · `Micrometer`
- Reconciles desired vs. actual state across a simulated fleet of **10,000 virtual nodes** under bursty network-flap sync storms.
- Implements **per-node request coalescing** (**86.2% RPC load reduction**, 42.5k ev/s → 5.2k RPC/s), **monotonic fencing-token CAS guards** to prevent stale-cache races, and **deterministic delta-sync → full-sync fallback** on missed sequence numbers (keeping P99 at **342 ms** under a 500 ms SLO).

#### 2. [JVM Tail-Latency & GC Tuning Benchmark Lab](https://github.com/chieflyambitious/JVM-Tail-Latency-GC-Benchmark-Lab)
`Java 21` · `Spring Boot 3` · `G1GC vs. Generational ZGC` · `async-profiler` · `JFR` · `Eclipse MAT`
- Reproducible two-branch lab (`baseline` vs. step-by-step `optimized`) diagnosing and fixing unbounded queues, global monitor contention, 64KB/req allocation churn, and static `HashMap` memory leaks.
- Cuts **P99 latency by 96% (482 ms → 19 ms)**, reduces max GC STW pauses from **312 ms → 0.85 ms** with Generational ZGC, and boosts throughput **4.3× (1,840 → 7,920 RPS)**—complete with flame graphs and dominator-tree heap-dump findings.

#### 3. [High-Throughput Event-Driven Orchestrator](https://github.com/chieflyambitious/High-Throughput_EventDrivenOrchestrator)
`Java 17` · `Spring Boot 3` · `Apache Kafka (KRaft)` · `Micrometer` · `Docker`
- Event-driven orchestration engine featuring **hysteresis-based Kafka consumer pause/resume** (80% high / 40% low watermarks) to prevent consumer rebalance storms and OOMs.
- Pairs an **AIMD adaptive concurrency limiter**, `MANUAL_IMMEDIATE` offset commits with an idempotency store, and non-blocking tiered retry / Dead-Letter Queue (DLQ) routing.

#### 4. [Agentic Telemetry Triage & RCA Engine](https://github.com/chieflyambitious/Agentic-Telemetry-Triage-RCA)
`Python 3.11` · `FastAPI` · `OpenTelemetry` · `Prometheus` · `Pydantic`
- Moves beyond naive LLM wrappers by correlating **OpenTelemetry trace DAGs**, **Prometheus latency spikes**, and trace-linked logs deterministically before synthesis.
- Ships with an **anti-hallucination grounding verifier**, fail-closed **read-only vs. human-approved remediation guardrails**, structured JSON incident summaries, and a 12-scenario eval harness (**100% RCA accuracy**, **0% hallucination rate**, **100% guardrail enforcement**).

---

### Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages & Frameworks** | ![Java](https://img.shields.io/badge/Java_17%2F21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white) ![React](https://img.shields.io/badge/React.js-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| **Distributed Systems** | ![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Control Planes](https://img.shields.io/badge/Control_Planes-1E3A8A?style=flat-square) ![Backpressure](https://img.shields.io/badge/Backpressure_%26_Coalescing-312E81?style=flat-square) ![NETCONF](https://img.shields.io/badge/NETCONF_%2F_REST-0F766E?style=flat-square) |
| **Cloud, DevOps & Observability** | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white) |
| **Data Stores** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?style=flat-square&logo=apachecassandra&logoColor=white) ![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white) ![ELK](https://img.shields.io/badge/ELK_Stack-005571?style=flat-square&logo=elasticsearch&logoColor=white) |

---

### How I Engineer Systems

- **Design for failure storms, not happy paths**: Bounded queues, request coalescing, fencing tokens, and deterministic full-sync fallbacks beat ad-hoc retries under partial network partitions.
- **Measure before tuning**: Drive latency and memory wins with JFR recordings, `async-profiler` flame graphs, heap-dump dominator trees, and p99/p99.9 SLOs.
- **Ship AI with production guardrails**: Pair deterministic telemetry correlation with grounding checks, structured schemas, automated evals, and human-in-the-loop approval for mutating actions.
- **Align through clarity**: Use crisp RFCs, ADRs, and TDD guardrails to scale engineering quality across teams.

---

### GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=chieflyambitious&show_icons=true&theme=transparent&hide_border=true&title_color=58A6FF&icon_color=58A6FF&text_color=8B949E" alt="Ankit Pathak GitHub Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=chieflyambitious&layout=compact&theme=transparent&hide_border=true&title_color=58A6FF&text_color=8B949E" alt="Top Languages" />

</div>
