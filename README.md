<div align="center">

  <img src="./assets/hero-command-center.svg" alt="Abdulrehman Satkut — AI/ML, MLOps, Backend & Platform Engineering Command Center" width="100%" />

  <br />

  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=900&color=38BDF8&center=true&vCenter=true&width=820&lines=Self-healing+MLOps+with+MLflow+gates+%26+PSI%2FKS+drift+recovery;Event-driven+Kafka+pipelines+with+idempotent+consumers+%26+DLQs;High-integrity+FastAPI+%2B+PostGIS+backends+with+row-level+locking;Seeking+Backend%2C+AI%2FML%2C+MLOps+%26+DevOps+Internships" alt="Animated engineering focus lines" />
  </a>

  <br /><br />

  <a href="https://github.com/Abdulrehman1978"><img src="https://img.shields.io/badge/GitHub-Abdulrehman1978-0B1224?style=for-the-badge&logo=github&logoColor=38BDF8" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/abdulrehman-satkut/"><img src="https://img.shields.io/badge/LinkedIn-Abdulrehman_Satkut-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:abdulrehmansatkut59@gmail.com"><img src="https://img.shields.io/badge/Email-abdulrehmansatkut59%40gmail.com-1E293B?style=for-the-badge&logo=gmail&logoColor=34D399" alt="Email" /></a>
  <a href="https://github.com/Abdulrehman1978?tab=repositories"><img src="https://img.shields.io/badge/Repositories-57-0F172A?style=for-the-badge&logo=git&logoColor=A78BFA" alt="Repositories" /></a>
  <img src="https://img.shields.io/badge/CGPA-9.33%2F10-064E3B?style=for-the-badge&logo=academia&logoColor=6EE7B7" alt="CGPA 9.33/10" />

</div>

---

## <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=21&duration=1&pause=100000&repeat=false&color=38BDF8&width=480&height=34&lines=01+%2F%2F+WHOAMI+%26+RESUME+SNAPSHOT" alt="01 // WHOAMI & RESUME SNAPSHOT" />

I am **Abdulrehman Satkut** — a second-year **B.E. Information Technology** student at **Vidyalankar Institute of Technology, Mumbai** (`2025–2029` · **CGPA 9.33/10** · **MHT-CET 2025: 96.58 percentile**), focused on building **dependable backend services, event-driven data pipelines, CI/CD automation, and monitored ML systems**.

> **Engineering Philosophy:** Software only counts *after* the demo. I design for clear contracts, measurable quality gates, observability (`p50/p95/p99`, drift, audit logs), and graceful recovery when things fail.

| Attribute | Details |
| :--- | :--- |
| **Target Roles** | Backend Engineering · AI/ML Engineering · MLOps · DevOps / Platform Internships |
| **Education** | B.E. Information Technology, Vidyalankar Institute of Technology, Mumbai (`9.33/10 CGPA`) |
| **Core Focus** | FastAPI microservices, Kafka streaming, XGBoost + MLflow MLOps, Kubernetes / Argo Rollouts |
| **Location** | Mumbai, India · Open to remote & on-site opportunities |

---

## <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=21&duration=1&pause=100000&repeat=false&color=A78BFA&width=520&height=34&lines=02+%2F%2F+SELECTED+SYSTEMS+%26+ARCHITECTURES" alt="02 // SELECTED SYSTEMS & ARCHITECTURES" />

### 1. Sentinel — Self-Healing ML Delivery Platform
> **Nov 2026 – Present** · [`github.com/Abdulrehman1978/sentinel`](https://github.com/Abdulrehman1978/sentinel)

<p align="center">
  <img src="./assets/sentinel-architecture.svg" alt="Sentinel Self-Healing ML Delivery Platform animated architecture diagram" width="100%" />
</p>

An end-to-end **XGBoost fraud-detection MLOps platform** connecting automated training and validation to containerized Kubernetes delivery, live observability, and drift-triggered recovery.

<details>
<summary><b>Architecture & Engineering Highlights (Click to expand)</b></summary>

- **Automated CI/CD & Quality Gates:** Automated testing, container builds, and deployments on every merge with **GitHub Actions**; enforced **MLflow** model registry gates for **AUC and recall thresholds** before promotion.
- **Self-Healing Canary & Drift Loop:** Implemented data/prediction drift detection using **PSI and KS statistical tests** to trigger retraining automatically, paired with **canary deployments** and **automatic rollback** on failed health checks.
- **Full Telemetry:** Instrumented API **p50 / p95 / p99 latency** and error rates with **Prometheus** and **Grafana**, provisioned via **Terraform**.
- **Stack:** `Python` · `FastAPI` · `XGBoost` · `MLflow` · `Docker` · `Kubernetes` · `GitHub Actions` · `Prometheus` · `Grafana` · `Terraform`

</details>

---

### 2. Event-Driven Fraud Streaming Pipeline
> **Nov 2026 – Present** · Near Real-Time Scoring, Fault Injection & Batch Backfills

<p align="center">
  <img src="./assets/fraud-streaming-dag.svg" alt="Event-Driven Fraud Streaming Pipeline animated DAG diagram" width="100%" />
</p>

A resilient **Kafka-based transaction streaming pipeline** engineered for sub-second feature enrichment, fault-tolerant consumption, and automated warehouse data-quality checks.

<details>
<summary><b>Architecture & Engineering Highlights (Click to expand)</b></summary>

- **Near Real-Time Enrichment & Scoring:** Designed a **Kafka** pipeline ingesting live transactions, enriching events with **Redis-cached features**, and scoring them in near real time.
- **Fault Tolerance & Chaos Testing:** Built **idempotent consumers**, bounded retries, and **dead-letter queues (DLQ)**; implemented fault injection scenarios for consumer crashes, duplicate deliveries, and malformed payloads.
- **Batch Backfills & Data Quality:** Orchestrated scheduled historical backfills and automated **dbt** data-quality assertions with **Apache Airflow**.
- **Stack:** `Kafka` · `Python` · `PostgreSQL` · `Redis` · `Apache Airflow` · `dbt` · `Docker Compose`

</details>

---

### 3. KrishiLink 2.0 — Agricultural Marketplace Platform
> **SIH 2026 (Internal Round) · Team of 6** · [`omkarambre1/KrishiLink1`](https://github.com/omkarambre1/KrishiLink1) · [`Live App ↗`](https://krishi-link1.vercel.app)

<p align="center">
  <img src="./assets/krishilink-engine.svg" alt="KrishiLink 2.0 7-Factor Geospatial Matching and Row-Locked Escrow State Machine diagram" width="100%" />
</p>

A production-grade B2B agricultural marketplace connecting **Farmers, Buyers, FPOs, and Admins** with explainable geospatial matching and concurrency-safe negotiation workflows.

<details>
<summary><b>Architecture & Engineering Highlights (Click to expand)</b></summary>

- **60+ REST Endpoints & RBAC:** Built **60+ FastAPI endpoints** with four-role access control (`Farmer`, `Buyer`, `FPO`, `Admin`), **JWT authentication**, and **Argon2** password hashing.
- **7-Factor Explainable Matching + Row Locking:** Engineered a **7-factor, 100-point explainable matching engine** powered by **PostGIS** spatial distance queries, and used **PostgreSQL row-level locking** in the negotiation-to-escrow state machine to eliminate double allocation.
- **Production Safeguards:** Added **Redis** sliding-window rate limiting, **idempotency keys**, **transactional outbox** notifications, and immutable state-change audit logs.
- **Verified Quality:** Passed **73 automated unit, integration, concurrency, and multi-role tests** with automated `Ruff`, `mypy`, `Alembic`, `pytest`, and Docker builds in CI.
- **Stack:** `FastAPI` · `PostgreSQL` · `PostGIS` · `Redis` · `Celery` · `React` · `Docker` · `GitHub Actions`

</details>

---

## <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=21&duration=1&pause=100000&repeat=false&color=34D399&width=460&height=34&lines=03+%2F%2F+TECHNICAL+CAPABILITY+MATRIX" alt="03 // TECHNICAL CAPABILITY MATRIX" />

<p align="center">
  <img src="./assets/tech-radar-matrix.svg" alt="Abdulrehman Satkut 6-pillar technical capability matrix" width="100%" />
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,java,c,cpp,js,ts,react,nextjs,postgres,redis,kafka,docker,kubernetes,terraform,githubactions,prometheus,grafana,linux,git&perline=10" alt="Technical stack icons" />
</p>

---

## <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=21&duration=1&pause=100000&repeat=false&color=FBBF24&width=480&height=34&lines=04+%2F%2F+MILESTONES%2C+HACKATHONS+%26+CERTS" alt="04 // MILESTONES, HACKATHONS & CERTS" />

<p align="center">
  <img src="./assets/resume-timeline-footer.svg" alt="Abdulrehman Satkut education, hackathons, and certifications timeline" width="100%" />
</p>

<div align="center">

| Category | Highlights |
| :--- | :--- |
| **Education** | **B.E. Information Technology**, Vidyalankar Institute of Technology, Mumbai (`2025–2029`) · **CGPA: 9.33/10** · **MHT-CET 2025: 96.58%ile (PCM)** |
| **Hackathons** | **Codathon** (VIT) — *Semifinalist* · **Smart India Hackathon 2026** (Internal Round) — *KrishiLink 2.0 (Team of 6)* · **API Mashup Hackathon** — *Participant* |
| **Certifications** | **MATLAB Certification** · **TCS iON Soft Skills** · **HackerRank** Python (Basic), SQL (Basic), AI/ML (Basic) |

</div>

---

<div align="center">
  <sub><b>Abdulrehman Satkut</b> · Mumbai, India · <a href="mailto:abdulrehmansatkut59@gmail.com">abdulrehmansatkut59@gmail.com</a> · <a href="https://github.com/Abdulrehman1978">GitHub</a> · <a href="https://www.linkedin.com/in/abdulrehman-satkut/">LinkedIn</a></sub>
</div>
