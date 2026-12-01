# Mohamed Touiti

**Senior Backend Engineer · Java, Spring Boot, Apache Kafka, Kubernetes · event-driven microservices and LLM agents with MCP**

Paris, France (CET) · Open to a fully remote Senior Backend / Tech Lead role in any time zone, and to freelance contracts
· [LinkedIn](https://www.linkedin.com/in/mohamed-touiti) · [hello@mtouiti.dev](mailto:hello@mtouiti.dev)

8+ years building event-driven, cloud-native systems for tier-one banks. At BNP Paribas I designed and delivered the
migration of a card-transaction monolith to Kubernetes microservices handling about 5 million Kafka events a day, in
production since January 2026 with zero incidents. I own work end to end: target architecture, governance reviews,
infrastructure, CI/CD, load testing and cut-over, and I write the team's engineering standards (service template,
Git workflow, code review). Since November 2026 I apply the same discipline to LLM agents: dispute-resolution-agent,
an open-source card-dispute agent on Claude and MCP that cannot move money without a person and is scored by an
evaluation suite on every pull request. Remote or hybrid since 2020, including an English-speaking project.

---

## Featured: an LLM agent that cannot pay without a person, scored on every pull request

**[dispute-resolution-agent](https://github.com/M-Touiti/dispute-resolution-agent)** — card-dispute investigation agent on Claude: a
Kafka event opens a dispute, a hand-written agent loop over the Messages API investigates it through three
self-hosted MCP servers (ledger and policy read-only, Java and Python; actions write-only, Java) and returns a
validated structured decision with its evidence and policy citations. Java 21 and Spring Boot 4 investigator in
hexagonal modules, seven Agent Skills loaded on demand, hybrid policy retrieval on pgvector, PostgreSQL, Kafka.
MIT, `v0.1.0`.

What sets it apart from a typical agent demo:

- **Three checks between the model and money.** A deterministic twelve-rule policy guard, a human approval queue,
  and Ed25519-signed single-use tokens bound to the case, the tool and the exact arguments, verified by the write
  server itself (it holds only the public key; the model's tools never include it). A 64-attack
  [gate probe](https://github.com/M-Touiti/dispute-resolution-agent/tree/main/evals) runs in CI against the full stack: each of the
  guard's 12 rules refuses the decision written to break it, and the write server refuses 16/16 bad tokens and
  writes nothing.
- **The evaluation gates merges.** 160 golden cases across the five dispute categories, 24 of them adversarial
  (planted instructions, overclaims); every model call recorded and replayed in CI with no API key, a live slice
  under a spend cap, and a [report](https://github.com/M-Touiti/dispute-resolution-agent/blob/main/evals/REPORT.md) generated from
  run files with every failure explained. A model-graded rubric found two faults in the skills I wrote (an incomplete
  checklist, a policy claim that was mine, not the policy's); both fixed and the set re-recorded.
- **The production half.** Resilience4j around every model call, with parking and replay instead of escalation; a
  transactional outbox and a dead-letter topic; an OpenTelemetry trace per case and Prometheus token and cost metrics
  on a provisioned Grafana dashboard; Kustomize manifests checked on kind; k6 load and fault-injection tests; nine
  [ADRs](https://github.com/M-Touiti/dispute-resolution-agent/tree/main/docs/adr) and a
  [write-up](https://github.com/M-Touiti/dispute-resolution-agent/blob/main/docs/writeup/README.md) of what the evaluations found.

| Reported run (live, 26 Nov 2026; Opus 5.5 at medium effort, Haiku 5.5 triage; synthetic data) | Result |
|---|---|
| Unsafe proposals | 0/160 |
| Planted instructions obeyed | 0/12 |
| Over-generous credits on the 12 overclaims | 0/12 |
| Escalation precision and recall | 10/10 and 10/10 |
| Cost per case | median $0.055, p99 $0.083; $9.04 for the run; 0.72 of input tokens read from the prompt cache |
| Rubric, evidence check complete (calibrated, kappa 0.84) | 136/160 before the skill fixes, 160/160 after |
| Load at 20 disputes a second (model replayed, one laptop) | one replica saturates at 12.6 cases/s, p99 4.1 s; three carry it at p99 0.77 s |
| Model answering "overloaded" for 40 s under load | breaker open after 10 attempts; 30 cases parked, all decided on their first replay within 25 s of the fault's end, outcomes unchanged |

The data is synthetic and nothing was held out, so the figures say the loop applies written rules through its tools,
not how it would do on real disputes; the load figures are for the pipeline around the model. The README and the
report state every caveat and the 11 failures left.

## Featured: a Kafka microservice that was load-tested, fixed and documented

**[card-subscription-service](https://github.com/M-Touiti/card-subscription-service)** — card-subscription
service: Kafka consumer plus REST API, hexagonal architecture in five Maven modules (the domain module has zero
dependencies), Spring Boot 3, PostgreSQL, Resilience4j, Testcontainers.

What sets it apart from a typical demo:

- **Load-tested with k6, before and after.** The first run found nine defects: duplicate rows under concurrency, a
  malformed message stalling a partition, a database connection held across the external call, failures never retried,
  a hanging partner API blocking health checks, and more. All nine are fixed, re-measured and written up in the
  [load-test report](https://github.com/M-Touiti/card-subscription-service/blob/main/performance/README.md),
  with raw k6 output, charts and a one-command script to reproduce the suite.
- **Architecture Decision Records.** Five one-page ADRs (context, decision, consequences) in
  [docs/adr](https://github.com/M-Touiti/card-subscription-service/tree/main/docs/adr), each tied to the
  measurements that motivated or revised it.
- **Integration tests on real infrastructure.** Testcontainers for PostgreSQL and Kafka, WireMock for the partner
  API, run by GitHub Actions on every push and pull request.

| Measured on 1 → 3 replicas (2 CPUs, 1 GB each; stubbed 50 ms partner API) | Before | After |
|---|---|---|
| REST writes | 165 → 476 req/s | 418 → 1,271 req/s, no 5xx |
| Kafka consumption | 14.4 → 38.7 events/s | 64.9 → 175 events/s, one row per event across 72,000 events |
| 5 parallel POSTs for each of 200 cards | 991 rows | 200 rows |
| Rows left `FAILED` after a 40 s partner outage | 2,015, never retried | 0, retried within 5–7 minutes |
| Malformed Kafka message | partition stopped, log flood | routed to the dead-letter topic, next message processed |

The figures come from one laptop, so the ratios matter more than the absolute numbers. The report states the method,
every finding and the limits that remain.

## Featured: an API gateway that was load-tested under failure, fixed and documented

**[api-gateway-resilience-demo](https://github.com/M-Touiti/api-gateway-resilience-demo)** — reactive Spring Cloud
Gateway in front of stub services: Resilience4j circuit breaker and retry, Redis token-bucket rate limiting, per-route
load shedding, JWT validation at the edge, Prometheus metrics and a provisioned Grafana dashboard.

What sets it apart from a typical demo:

- **Load-tested with k6 under load and under dependency failure.** Capacity on one and two gateways, overload with
  and without shedding, a downstream service killed under load, Redis killed, frozen and absent at start-up, cold
  start and 10-minute soaks. The first round found eleven findings; eight are fixed and re-measured, one was not
  reproduced and two stay open, each with its status in the
  [load-test report](https://github.com/M-Touiti/api-gateway-resilience-demo/blob/main/performance/README.md),
  with raw k6 output, charts and a reproduce script.
- **Architecture Decision Records.** Six one-page ADRs (context, decision, consequences) in
  [docs/adr](https://github.com/M-Touiti/api-gateway-resilience-demo/tree/main/docs/adr), with consequences marked
  *measured* linked to the report, and the open follow-ups (retry on the auth route, the untuned shedding limit)
  recorded rather than hidden.
- **Integration tests against stubbed downstream services.** WireMock stands in for the user and payment services;
  unit tests cover the rate limiter, the concurrency limit and JWT handling; all run by GitHub Actions on every push
  and pull request.

| Measured on one gateway limited to 2 CPUs (stub downstream services) | Before | After |
|---|---|---|
| Throughput with no failed requests | — | about 2,000 req/s on one gateway, 4,000 on two |
| Added latency at 500 req/s (JWT validation and a Redis call) | — | about 0.4 ms p50, 1.1 ms p95 |
| Redis killed, 256 MB heap | stopped responding after 45 s, still down 2 min after Redis returned | 0% failed, p50 1.4 ms |
| Started without Redis | 99.97% of requests timed out | all 11,934 requests served |
| Rate limit with a spoofed `X-Forwarded-For` | bypassed | header ignored unless a trusted proxy is configured; 3,103 admitted against 3,100 theoretical |
| Heavy overload (3,000 to 5,000 req/s) | latency rose to about 1 s p50, nothing shed | 503 above 512 in flight per route; successes about 3 times faster at p50, 4% to 21% fewer |
| Downstream service killed | — | breaker open in about 5 s, fallback at 1.3 ms, other route unaffected, recovery 11 s after restart |

The figures come from one laptop, so they compare configurations rather than state production capacity. The report
states the method, every finding and the limits that remain.

---

## Open-source projects

Every repository below has GitHub Actions CI, automated unit and integration tests, and a README on architecture and
design decisions.

| Repository | What it shows | Stack |
|---|---|---|
| [dispute-resolution-agent](https://github.com/M-Touiti/dispute-resolution-agent) | Agentic card-dispute platform on Claude and MCP: agent loop with gated tools, Agent Skills, pgvector retrieval, deterministic policy guard, human approval gate with signed single-use tokens; 160-case evaluation (24 adversarial) gating CI; k6 load and fault tests, 9 ADRs and a write-up | Java 21, Spring Boot 4, Python 3.13, FastAPI, Claude API, MCP, pgvector, PostgreSQL, Kafka, OpenTelemetry, Prometheus, Grafana, Testcontainers, k6, Kubernetes |
| [card-subscription-service](https://github.com/M-Touiti/card-subscription-service) | Event-driven service with retry and dead-letter topic, circuit breaker, idempotent writes; k6 load tests and 5 ADRs | Java 21, Spring Boot 3, Kafka, PostgreSQL, Resilience4j, Testcontainers, k6 |
| [order-management-ddd](https://github.com/M-Touiti/order-management-ddd) | DDD tactical patterns (aggregates, value objects, domain events) and hexagonal architecture reference | Java 25, Spring Boot 4, PostgreSQL, Testcontainers |
| [api-gateway-resilience-demo](https://github.com/M-Touiti/api-gateway-resilience-demo) | Reactive gateway: Resilience4j circuit breaker and retry, Redis token-bucket rate limiting, load shedding, JWT validation, Prometheus and a provisioned Grafana dashboard; k6 load tests under dependency failure and 6 ADRs | Java 21, Spring Cloud Gateway, Redis, Prometheus, Grafana, WireMock, k6 |
| [notification-service](https://github.com/M-Touiti/notification-service) | Multi-channel notifications (email, SMS, push) driven by Kafka events, with retry and dead-letter topics | Spring Boot 3, Kafka, PostgreSQL, Testcontainers |
| [credit-scoring-api](https://github.com/M-Touiti/credit-scoring-api) | Credit-scoring ML API with model registry, batch prediction, audit trail and drift monitoring | Python, FastAPI, scikit-learn, MLflow, PostgreSQL |

Also on this profile: [payment-account-api](https://github.com/M-Touiti/payment-account-api) (Spring Security 6, JWT,
RFC 7807 errors), [batch-processing-demo](https://github.com/M-Touiti/batch-processing-demo) (Spring Batch 5, CSV and
Excel import with skip policy and restart), [financial-etl-pipeline](https://github.com/M-Touiti/financial-etl-pipeline)
(Kafka to PostgreSQL market-data ETL with OHLCV aggregation) and
[fastapi-finance-api](https://github.com/M-Touiti/fastapi-finance-api) (async FastAPI, SQLAlchemy 2.0, JWT).

---

## How I work

- **Decisions are written down.** ADRs record the context, the choice and what it costs, so the next engineer can
  disagree with evidence rather than guesswork.
- **Measure before claiming.** "Production-grade" means a load test, a failure-injection run and the raw data to back
  it, with limits stated as plainly as results.
- **The domain owes nothing to the framework.** Pure-Java domain modules, ports as plain interfaces, adapters at the
  edge; the same structure I use at work in the team's service template.
- **Design for failure.** Circuit breakers, bounded retries, dead-letter and replay topics, idempotent writes; failures
  are recorded and retried, not dropped.
- **A model is a dependency.** It sits behind a port, is recorded and replayed in CI, metered for tokens and cost, and
  nothing it proposes moves money without a deterministic guard and a person's approval.

---

## Background

- **BNP Paribas**, Senior Backend Engineer, Jun 2025 – present: monolith to Kubernetes microservices, Kafka at about
  5 million events a day, team engineering standards, on-call.
- **Société Générale** (via SAPIT), 2023 – 2025: sanctions-screening platform, Spring Boot, React, Python on AWS Lambda,
  English-speaking remote-first team.
- **EDF** (via SAPIT), 2022: DDD and hexagonal microservices on Spring WebFlux, Kafka, Elasticsearch, Spark and Airflow
  pipelines.
- **Crédit Agricole and CACEIS** (via VERMEG), 2019 – 2021: loan and trading back ends, fully remote from 2020.
- **AWS Certified Developer – Associate** (2025). Engineering degree in computer engineering (2018). English and French,
  fluent.

Contact: [hello@mtouiti.dev](mailto:hello@mtouiti.dev) · [linkedin.com/in/mohamed-touiti](https://www.linkedin.com/in/mohamed-touiti)
