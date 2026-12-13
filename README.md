# Jesús Boadas

**Senior Python Backend & Linux Systems Engineer** · 25+ years · Remote (UTC-4)

Margarita Island, Venezuela · [jboadas@gmail.com](mailto:jboadas@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jesus-boadas/) · [GitHub](https://github.com/jboadas)

I build and operate backend systems that have to stay up: Python services, PostgreSQL and Redis data layers, and Linux fleets automated with Ansible. Most of my work has been in banking, aviation, and financial transaction processing, where correctness and uptime are the product.

## What I do

- **Python backends.** FastAPI, Django, and Flask services with AsyncIO and Pydantic; event-driven microservices, REST and streaming APIs, and the tests that keep them honest.
- **Data quality.** Normalisation, fuzzy matching, blocking, and record linkage on dirty operational data, with precision and recall measured instead of guessed.
- **Linux and automation.** Debian, Ubuntu, and SUSE fleets; Ansible for configuration management and zero-downtime deploys; Bash, Git, GitHub Actions, and CI/CD.
- **AI-assisted engineering.** Multi-provider agent orchestration; OpenCode with DeepSeek/MiMo and Antigravity with Gemini, always behind automated tests and manual architectural review.

## Selected work

### [dedupe-lab](https://github.com/jboadas/dedupe-lab)

Record linkage on dirty data, with the ground truth included. Normalisation, multi-key blocking, Jaro-Winkler scoring, a human review queue, and union-find clustering. No dependencies, 25 tests, CI on Python 3.10–3.13. On 400 synthetic entities it reaches **1.000 pairwise precision and 0.860 recall** (0.930 B-cubed recall) while cutting the comparison space 20×.

### [aitalk](https://github.com/jboadas/aitalk)

Two agents — Supervisor and Developer — coordinating over Redis pub/sub, with FastAPI, server-sent events, and multiple LLM providers behind one interface. MIT licensed.

### [volumen-binance](https://github.com/jboadas/volumen-binance)

A simulated trading bot built on asyncio, FastAPI, Redis, and the Binance WebSocket, with backtesting kept separate from the live strategy. The interesting part is the architecture, not the returns.

## Reference implementations

Small, self-contained labs built to verify architectural patterns and CI gates. They are explicitly separated from production claims. The three projects above belong to the same reference-implementation set.

- **[job-fit](https://github.com/jboadas/job-fit)** — Deterministic job-fit evaluator combining BM25 retrieval over Markdown evidence with explicit regex rules and an optional LLM rationale hook. 65 tests, CI on Python 3.10–3.13.
- **[async-ingest-workers](https://github.com/jboadas/async-ingest-workers)** — FastAPI + RabbitMQ ingestion pipeline with atomic PostgreSQL idempotency, fixed-TTL retry queues, DLQ routing and Testcontainers integration tests. 22 tests, CI on Python 3.11–3.13.
- **[hybrid-pgvector-search](https://github.com/jboadas/hybrid-pgvector-search)** — Hybrid lexical + cosine vector retrieval on PostgreSQL/pgvector using SQLAlchemy 2.0 async, Alembic, Reciprocal Rank Fusion and a Recall/MRR/nDCG CI regression gate. 42 tests, CI with a real pgvector service.
- **[otel-grafana-stack](https://github.com/jboadas/otel-grafana-stack)** — OpenTelemetry traces, custom RED metrics and correlated JSON logs routed through the Collector to Tempo, Prometheus, Loki and Grafana provisioned as code. 24 tests, CI against the full Compose stack.
- **[k8s-terraform-blueprint](https://github.com/jboadas/k8s-terraform-blueprint)** — Reproducible platform blueprint pairing Terraform against LocalStack with a local kind cluster, Helm chart and automated smoke tests in CI. 9 unit tests plus Terraform and Kubernetes CI jobs.
- **[retrieval-console](https://github.com/jboadas/retrieval-console)** — Agent-readable React 19 + TypeScript console for hybrid retrieval, with URL state, TanStack Query, Zod contracts, deterministic MSW fixtures and Playwright E2E. 13 unit/component and 4 E2E tests in CI.

## Experience

**FutureLink Corporation** — Senior Python Developer & Linux Systems Engineer · Remote · 2018–present

Asynchronous Python backends and APIs with FastAPI, Flask, and Django. AI coding agents integrated into daily delivery behind strict pytest coverage and architectural review. Ansible-based provisioning and zero-downtime deploys. PostgreSQL and Redis storage and caching layers.

**Liit SA** — Distributed Systems & Python Backend Engineer · Remote · 2015–2018

Event-driven microservices processing **100,000+ daily financial transactions at 99.99% availability**. Relational and NoSQL schemas with sub-100 ms API responses. Python automation for self-healing infrastructure.

**Perla Airlines** — Head of Systems & Linux Infrastructure · 2007–2018

**75+ enterprise Linux and Windows servers** at a **99.5% uptime SLA**. Configuration management and automated deployments with Ansible and Python, cutting manual operational work by 60%. Internal Python backends for airline operations and data workflows.

**Conviasa** — Linux Systems Administrator · 2004–2007

Enterprise Linux servers, virtualisation, and Python automation for mission-critical airline operations.

Earlier: enterprise systems and network administration at Grupo de Empresas J.S. / CANIA-Fundación Polar (1999–2004), and financial transaction systems at Banco Unión, Santander Investment Securities, and ING Bank (1996–1999).

## Stack

- **Languages:** Python 3 (expert), Bash, SQL
- **Backend & messaging:** FastAPI, Django, Flask, AsyncIO, Pydantic, RabbitMQ, REST, SSE
- **Data & retrieval:** PostgreSQL, `pgvector`, SQLAlchemy 2.0 async, Alembic, MySQL, Redis, NoSQL
- **Systems & infra:** Linux (Debian, Ubuntu, SUSE), Ansible, Docker, GitHub Actions; Kubernetes (`kind`), Helm and Terraform in labs only
- **Observability & testing:** Prometheus, Grafana, Node Exporter; OpenTelemetry traces/metrics/logs in labs; `pytest`, Testcontainers, Playwright, Vitest
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, TanStack Query in labs; vanilla JavaScript, HTML and CSS in production
- **AI tooling:** multi-LLM orchestration; agent harnesses (OpenCode with DeepSeek & Xiaomi MiMo; Antigravity with Gemini); automated code auditing backed by test suites

## Writing

- Author of *Vaadin Programming Cookbook*.
- Technical articles on backend architecture, software engineering, and Linux administration at JavaCodeGeeks.

## Languages

Spanish (native) · English (professional working proficiency; strong written communication for distributed, async-first teams)

## Currently

Open to remote, async-friendly senior or principal roles in Python backend engineering, data engineering, or Linux infrastructure. I work best in small teams with real production constraints, written communication, and time to do the job properly.

*Last updated: December 2026.*
