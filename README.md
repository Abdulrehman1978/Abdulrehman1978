<div align="center">

  <img src="./assets/hero-command-center.svg" alt="Abdulrehman Satkut — MLOps & Platform Engineer" width="100%" />

  <br />

  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2600&pause=1000&color=38BDF8&center=true&vCenter=true&width=760&lines=MLOps+%26+Platform+Engineer+%E2%80%94+CI%2FCD%2C+Kubernetes+%26+Drift+Recovery;Backend+%26+Applied+AI%2FML+%E2%80%94+FastAPI%2C+Kafka%2C+PostGIS+%26+XGBoost" alt="Animated role summary" />
  </a>

  <br /><br />

  <a href="./Abdulrehman%20Satkut%20Resume.pdf"><img src="https://img.shields.io/badge/Résumé-View_PDF-064E3B?style=for-the-badge&logo=readthedocs&logoColor=6EE7B7" alt="View Résumé PDF" /></a>
  <a href="https://www.linkedin.com/in/abdulrehman-satkut/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:abdulrehmansatkut59@gmail.com"><img src="https://img.shields.io/badge/Email-abdulrehmansatkut59%40gmail.com-1E293B?style=for-the-badge&logo=gmail&logoColor=34D399" alt="Email" /></a>

</div>

<p align="center">
  <b>Availability:</b> Seeking MLOps, Platform, Backend &amp; AI/ML Internships · <b>Location:</b> Mumbai, India (Open to Remote &amp; On-site) · <a href="https://github.com/Abdulrehman1978"><b>547 contributions in the last year</b></a>
</p>

---

## Featured Projects (At a Glance)

| Project | What It Does | My Specific Contribution &amp; Verified Outcomes | Links |
| :--- | :--- | :--- | :--- |
| **Sentinel** | Self-healing XGBoost fraud-detection MLOps platform | Built GitHub Actions CI/CD, MLflow AUC/recall registry gates, PSI/KS drift-triggered retraining, Kubernetes canary rollouts with auto-rollback, and Prometheus/Grafana `p50/p95/p99` telemetry | [`Abdulrehman1978/sentinel`](https://github.com/Abdulrehman1978/sentinel) |
| **KrishiLink 2.0** *(SIH 2026)* | B2B agricultural marketplace (team of 6) | Built **60+ FastAPI REST endpoints**, 4-role RBAC (JWT + Argon2), a **7-factor PostGIS matching engine**, row-locked negotiation-to-escrow state machine, Redis rate limiting, and **73 automated CI tests** | [`omkarambre1/KrishiLink1`](https://github.com/omkarambre1/KrishiLink1) · [`Live App ↗`](https://krishi-link1.vercel.app) |
| **Fraud Streaming Pipeline** | Near real-time transaction scoring &amp; backfill DAG | Designed Kafka ingestion, Redis feature enrichment, idempotent consumers, retries &amp; dead-letter queues (DLQ) with fault injection, plus Airflow/dbt backfills &amp; data-quality checks | Architecture below ↓ |

---

## 01 // About &amp; Education

I am **Abdulrehman Satkut**, a second-year **B.E. Information Technology** student at **Vidyalankar Institute of Technology, Mumbai** (`2025–2029` · **CGPA: 9.33/10** · **MHT-CET 2025: 96.58 percentile**). My primary focus is **MLOps and Platform Engineering**, backed by hands-on experience in **backend APIs, event-driven streaming, and applied AI/ML**.

---

## 02 // System Architectures &amp; Deep Dives

### Sentinel — Self-Healing ML Delivery Platform
> **Nov 2026 – Present** · [`github.com/Abdulrehman1978/sentinel`](https://github.com/Abdulrehman1978/sentinel)

<p align="center">
  <img src="./assets/sentinel-architecture.svg" alt="Sentinel Self-Healing ML Delivery Platform animated architecture diagram" width="100%" />
</p>

<details>
<summary><b>Technical Details &amp; Stack (Click to expand)</b></summary>

- **CI/CD &amp; Model Registry Gates:** Automated testing, container builds, and deployments on merge with **GitHub Actions**; enforced **MLflow** registry gates for **AUC and recall thresholds**.
- **Drift Detection &amp; Canary Recovery:** Implemented **PSI/KS statistical drift tests** to trigger retraining automatically, with **Kubernetes canary deployments** and **automatic rollback** on failed health checks.
- **Observability &amp; IaC:** Instrumented API **p50 / p95 / p99 latency** and error rates with **Prometheus** and **Grafana**, provisioned via **Terraform**.
- **Stack:** `Python` · `FastAPI` · `XGBoost` · `MLflow` · `Docker` · `Kubernetes` · `GitHub Actions` · `Prometheus` · `Grafana` · `Terraform`

</details>

---

### Event-Driven Fraud Streaming Pipeline
> **Nov 2026 – Present** · Near Real-Time Scoring, Fault Injection &amp; Batch Backfills

<p align="center">
  <img src="./assets/fraud-streaming-dag.svg" alt="Event-Driven Fraud Streaming Pipeline animated DAG diagram" width="100%" />
</p>

<details>
<summary><b>Technical Details &amp; Stack (Click to expand)</b></summary>

- **Streaming &amp; Feature Enrichment:** Designed a **Kafka** pipeline ingesting transactions, enriching events with **Redis-cached features**, and scoring them in near real time.
- **Resilience &amp; Fault Injection:** Implemented **idempotent consumers**, retries, and **dead-letter queues (DLQ)**; built fault injection for consumer failures, duplicate deliveries, and malformed messages.
- **Batch &amp; Data Quality:** Orchestrated batch backfills and automated **dbt** data-quality checks with **Apache Airflow**.
- **Stack:** `Kafka` · `Python` · `PostgreSQL` · `Redis` · `Apache Airflow` · `dbt` · `Docker Compose`

</details>

---

### KrishiLink 2.0 — Agricultural Marketplace Platform
> **SIH 2026 (Internal Round) · Team of 6** · [`omkarambre1/KrishiLink1`](https://github.com/omkarambre1/KrishiLink1) · [`Live App ↗`](https://krishi-link1.vercel.app)

<p align="center">
  <img src="./assets/krishilink-engine.svg" alt="KrishiLink 2.0 7-Factor Geospatial Matching and Row-Locked Escrow State Machine diagram" width="100%" />
</p>

<details>
<summary><b>Technical Details &amp; Stack (Click to expand)</b></summary>

- **Backend &amp; Security:** Built **60+ FastAPI REST endpoints** with four-role access (`Farmer`, `Buyer`, `FPO`, `Admin`), **JWT authentication**, and **Argon2** hashing.
- **Matching &amp; Concurrency:** Built a **7-factor, 100-point explainable matching engine** using **PostGIS** distance queries, with **row-level locking** in the negotiation-to-escrow state machine to prevent double allocation.
- **Reliability &amp; CI:** Added **Redis** sliding-window rate limits, **idempotency keys**, **transactional outbox** notifications, and state-change audit logs; passed **73 automated unit, integration, concurrency, and multi-role tests** (`Ruff`, `mypy`, `Alembic`, `pytest`, Docker builds in CI).
- **Stack:** `FastAPI` · `PostgreSQL` · `PostGIS` · `Redis` · `Celery` · `React` · `Docker` · `GitHub Actions`

</details>

---

## 03 // Technical Capability Matrix

<p align="center">
  <img src="./assets/tech-radar-matrix.svg" alt="Abdulrehman Satkut 6-pillar technical capability matrix" width="100%" />
</p>

---

## 04 // Milestones, Hackathons &amp; Certifications

<p align="center">
  <img src="./assets/resume-timeline-footer.svg" alt="Abdulrehman Satkut education, hackathons, and certifications timeline" width="100%" />
</p>

| Category | Highlights |
| :--- | :--- |
| **Education** | **B.E. Information Technology**, Vidyalankar Institute of Technology, Mumbai (`2025–2029`) · **CGPA: 9.33/10** · **MHT-CET 2025: 96.58%ile (PCM)** |
| **Hackathons** | **Codathon** (VIT) — *Semifinalist* · **Smart India Hackathon 2026** (Internal Round) — *KrishiLink 2.0 (Team of 6)* · **API Mashup Hackathon** — *Participant* |
| **Certifications** | **MATLAB Certification** · **TCS iON Soft Skills** · **HackerRank** Python (Basic), SQL (Basic), AI/ML (Basic) |

---

<div align="center">
  <sub><b>Abdulrehman Satkut</b> · MLOps &amp; Platform Engineer · Mumbai, India · <a href="mailto:abdulrehmansatkut59@gmail.com">abdulrehmansatkut59@gmail.com</a> · <a href="https://github.com/Abdulrehman1978">GitHub</a> · <a href="https://www.linkedin.com/in/abdulrehman-satkut/">LinkedIn</a></sub>
</div>
