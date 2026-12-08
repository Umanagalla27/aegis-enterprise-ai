<div align="center">

# 🛡️ Aegis Enterprise AI
### Sovereign Autonomous AIOps, Hybrid RAG & Real-Time SRE Platform

[![CI/CD Quality Gates](https://github.com/Umanagalla27/aegis-enterprise-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/Umanagalla27/aegis-enterprise-ai/actions)
[![Python Version](https://img.shields.io/badge/Python-3.12%20%7C%203.13-blue.svg)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg)](https://fastapi.tiangolo.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-StateGraph%20with%20HITL-orange.svg)](https://langchain-ai.github.io/langgraph/)
[![FastMCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-green.svg)](https://modelcontextprotocol.io/)
[![Docker](https://img.shields.io/badge/Docker-non--root%20%7C%20read--only-2496ED.svg)](Dockerfile)
[![Helm](https://img.shields.io/badge/Helm-ArgoCD%20GitOps-0F1689.svg)](k8s/helm/aegis-platform)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<p align="center">
  <b>An AIOps incident-response platform for SRE teams: anomaly detection, hybrid runbook retrieval, service blast-radius analysis and a LangGraph agent workflow whose rollbacks wait for human approval, shipped with production deployment (Docker, CI/CD, Helm/ArgoCD, Terraform). Data-platform pieces (Kafka, Spark, dbt, Airflow) are modelled in-process; see <a href="#implementation-status">Implementation status</a>.</b>
</p>

</div>

---

> 📘 **Deploying to production?** See the [Production Deployment Guide](docs/PRODUCTION_DEPLOYMENT_GUIDE.md) ([తెలుగు](docs/PRODUCTION_DEPLOYMENT_GUIDE_TE.md)) (Docker, CI/CD, VM, Kubernetes/ArgoCD, troubleshooting catalog) and the [Interview Prep guide](docs/INTERVIEW_PREP.md).

## 📑 Table of Contents
- [Executive Overview](#-executive-overview)
- [System Architecture](#-system-architecture)
- [Key Architectural Highlights](#-key-architectural-highlights)
- [7-Phase Engineering Lifecycle](#-7-phase-engineering-lifecycle)
- [Local Services Reachability Matrix](#-local-services-reachability-matrix)
- [Quickstart & Local Setup](#-quickstart--local-setup)
- [Verification & Test Benchmarks](#-verification--test-benchmarks)
- [Repository File Map](#-repository-file-map)
- [Responsible AI & Security Card](#-responsible-ai--security-card)
- [License](#-license)

---

## 🌟 Executive Overview

In modern hyperscale cloud environments, infrastructure downtime costs between **$300,000 and $1,000,000+ per hour**. Traditional Site Reliability Engineering (SRE) operations suffer from alert fatigue, manual log correlation, and 45–90 minute MTTRs. Conversely, unconstrained autonomous LLMs executing CLI rollbacks pose catastrophic risks of compounding outages or leaking PII.

**Aegis Enterprise AI** resolves this tension by providing:
1. **Mathematical Transformer Foundations**: Custom multi-head self-attention and Pre-LayerNorm residual blocks built directly from scratch in PyTorch.
2. **Hybrid RAG & Topological Graph RAG**: Lexical BM25Plus fused with a token-overlap similarity score (a stand-in for neural embeddings) using **Reciprocal Rank Fusion (RRF)**, combined with a NetworkX microservice dependency graph to calculate upstream failure **blast radii**.
3. **Deterministic Multi-Agent Orchestration**: Stateful **LangGraph** workflows (rule-based agents, no LLM calls) with **Postgres checkpointing** so paused incidents survive restarts and any worker or pod can resume them, enforcing mandatory **Human-In-The-Loop (HITL) interrupt gates** for high-impact remediations (P1/P2 incidents).
4. **Data Platform (modelled in-process)**: Kafka-style producer/consumer with MD5 key partitioning, Dead Letter Queue and offset commits (Python, no broker); P50/P95/P99 and SLA aggregation in pandas (Spark-style API); dbt SQL models executed on SQLite; an Airflow-style task pipeline with a hard SLA breach gate.
5. **Real-Time AIOps & Anomaly Engine**: Dual-layer anomaly detection pairing statistical rolling Z-scores for instant spike alerts with unsupervised multivariate Isolation Forests.
6. **Production Deployment**: hardened Docker image (non-root, read-only, hashed lock file, 0 HIGH/CRITICAL CVEs), CI with smoke tests against Postgres/Redis and Trivy scans, API key auth and rate limits, JSON logs with request IDs, Prometheus alerts and Grafana dashboards, Helm chart (HPA, PDB, NetworkPolicy, staging) with ArgoCD, and Terraform for a single-VM AWS deployment with a budget alarm.

---

## 🏗️ System Architecture

<div align="center">
  <img src="docs/media/architecture.png" alt="Aegis Enterprise AI system architecture" width="100%" />
</div>

An incident enters through the FastAPI gateway, is scored by the hybrid anomaly engine, and then moves through the LangGraph workflow: security check, triage, research through the FastMCP tools, root-cause analysis and action planning. P1/P2 incidents pause at the human-in-the-loop gate, and their state is checkpointed in Postgres so any worker can resume them after approval.

<details>
<summary><b>Detailed component diagram (all phases)</b></summary>

```mermaid
flowchart TD
    subgraph client["Client & Observability Layer"]
        Browser["Enterprise Web Control Center<br/>(localhost:8000)"]
        Prom["Prometheus Engine<br/>(:9091)"]
        MLflow["Run Tracker<br/>(in-memory, MLflow-style API)"]
    end

    subgraph data["Data Platform & Event Streaming (Phase 4)"]
        K_Prod["Kafka-style Producer<br/>(in-process, MD5 partitioning)"]
        DLQ["Dead Letter Queue (DLQ)<br/>(Bounds & Schema Failures)"]
        K_Cons["Kafka-style Consumer<br/>(offset commits, in-process)"]
        Spark["Batch Aggregator (pandas)<br/>(P50/P95/P99, SLA, Parquet)"]
        dbt["dbt SQL Models on SQLite<br/>(stg_incidents -> fct_service_reliability)"]
        Airflow["Airflow-style ETL Tasks<br/>(5 stages, SLA hard gate)"]
    end

    subgraph core["Core AI & Retrieval Engine (Phase 2)"]
        Scratch["TinyTransformerBlock<br/>(Self-Attention from Scratch in PyTorch)"]
        Chunker["Token-Aware Chunker<br/>(tiktoken, 50-token window, 10-overlap)"]
        Hybrid["AegisHybridRetriever<br/>(BM25Plus + Dense Token Similarity via RRF)"]
        GraphRAG["TopologicalGraphRAG<br/>(NetworkX Directed Acyclic Service Graph)"]
        vLLM["LLM Serving Interface<br/>(stub, no model loaded)"]
    end

    subgraph agents["Multi-Agent Orchestration & Security (Phase 3)"]
        Sec["Regex PII Redactor + Injection Defense"]
        Triage["Triage Agent Node<br/>(P1/P2/P3 Severity & Approval Flagging)"]
        FastMCP["FastMCP Tool Server<br/>(search_kb, topology, rollback)"]
        RCA["RCA Diagnostic Node<br/>(Correlates Metrics + Logs + Git Commits)"]
        HITL["Human-in-the-Loop Interrupt<br/>(langgraph.types.interrupt)"]
        Exec["Remediation Execution Node<br/>(Role-Based Tool Allowlist Guarded)"]
    end

    subgraph serving["Serving & AIOps Engine (Phase 5)"]
        FastAPI["FastAPI Production Backend<br/>(Async Endpoints & Prometheus Scrape)"]
        Anomaly["Hybrid Anomaly Engine<br/>(Z-Score Spikes + Multivariate Isolation Forest)"]
    end

    subgraph infra["Cloud Infrastructure & GitOps (Phase 6)"]
        TF["Terraform AWS EC2 VM<br/>+ Budget Alarm"]
        Helm["Helm Charts<br/>(Deployment, Service, Ingress TLS, HPA)"]
        Argo["ArgoCD GitOps<br/>(Automated Sync & Self-Healing Application)"]
    end

    subgraph eval["Continuous Evaluation & Chaos Gates (Phase 7)"]
        RAGAS["Enterprise RAGAS Evaluator<br/>(Faithfulness >= 0.85, Recall >= 0.80)"]
        AgentEval["Multi-Agent Benchmark<br/>(Accuracy >= 90%, HITL = 100%)"]
        Chaos["20-Fault Chaos Engineering Suite<br/>(Detection & Triage >= 95%)"]
    end

    Browser --> FastAPI
    FastAPI --> Anomaly
    FastAPI --> Hybrid
    FastAPI --> GraphRAG
    FastAPI --> Sec
    Sec --> Triage --> FastMCP --> RCA --> HITL --> Exec
    K_Prod -->|Valid Events| K_Cons --> Spark --> Airflow --> dbt
    K_Prod -->|Corrupt Events| DLQ
    FastAPI --> Prom
    FastAPI --> MLflow
    Helm --> Argo
    TF --> Helm
    FastAPI --> RAGAS
    RCA --> Chaos
```

</details>

---

## 📸 Live Platform Gallery & Video Tour

<div align="center">
  <img src="docs/media/aegis_ports_tour.gif" alt="Aegis Multi-Port Live Tour" width="850px" />
  <p><i>Live browser session recording cycling across all platform ports (8000, 9091, 3001, 5000)</i></p>
</div>

| Port | Service Component | Interactive View |
| :--- | :--- | :--- |
| **8000** | **Aegis Control Center & Health Matrix** | <img src="docs/media/port_8000_aegis_dashboard.png" width="400px" /> |
| **8000** | **Hybrid RAG & Microservice Topology** | <img src="docs/media/port_8000_tab_rag_topology.png" width="400px" /> |
| **8000** | **Multi-Agent Orchestrator & HITL Gates** | <img src="docs/media/port_8000_tab_multiagent_security.png" width="400px" /> |
| **8000** | **ETL Pipeline & Quantile Aggregation (Airflow/Spark-style, in-process)** | <img src="docs/media/port_8000_tab_airflow_pyspark.png" width="400px" /> |
| **8000** | **20-Fault Chaos & Evaluation Gates** | <img src="docs/media/port_8000_tab_eval_chaos.png" width="400px" /> |
| **9091** | **Prometheus Metrics Query Engine** | <img src="docs/media/port_9091_prometheus.png" width="400px" /> |
| **3001** | **Grafana Production SRE Dashboards** | <img src="docs/media/port_3001_grafana.png" width="400px" /> |
| **5000** | **MLflow Experiment & Model Registry** | <img src="docs/media/port_5000_mlflow.png" width="400px" /> |

---

## ⚡ Key Architectural Highlights

### 1. Transformer Self-Attention from Scratch
$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$
Built purely in PyTorch ([src/models/transformer_scratch.py](src/models/transformer_scratch.py)) without black-box abstractions, wrapped with Pre-LayerNorm residual connections:
$$x_1 = x + \text{SelfAttention}(\text{LayerNorm}(x)), \quad x_2 = x_1 + \text{FFN}(\text{LayerNorm}(x_1))$$

### 2. Reciprocal Rank Fusion (RRF) for Hybrid Retrieval
$$\text{RRF Score}(d) = \sum_{m \in \{\text{lexical}, \text{dense}\}} \frac{1}{60 + \text{rank}_m(d)}$$
Fuses `rank_bm25.BM25Plus` keyword search with dense semantic affinity in [src/rag/hybrid_retriever.py](src/rag/hybrid_retriever.py), ensuring zero zero-IDF edge cases on small runbook corpora.

### 3. Topological Graph RAG & Cascading Blast Radius
Microservice topologies are modeled as directed graphs in [src/rag/graph_rag.py](src/rag/graph_rag.py). Reversing directed edges traces which customer-facing gateways collapse when an internal database or retrieval pod crashes.

### 4. Deterministic LangGraph with HITL Interrupts
Destructive actions (e.g. `execute_deployment_rollback`) call `langgraph.types.interrupt(...)` in [src/agents/graph.py](src/agents/graph.py). Execution halts and thread state freezes in memory until an authorized SRE explicitly issues a resume command:
```python
app.stream(Command(resume={"approved": True, "reviewer": "Alice_SRE"}), config=config)
```

### 5. Shift-Left SRE Hard Gates
* **Data Platform**: Airflow DAG ([data_platform/airflow/dags/daily_sre_etl.py](data_platform/airflow/dags/daily_sre_etl.py)) throws `SLABreachException` if Availability $< 99.0\%$ or MTTR $> 60\text{m}$.
* **RAGAS Evaluator**: Fails CI if Faithfulness $< 0.85$ or Context Recall $< 0.80$.
* **Chaos Suite**: Verifies $\ge 95\%$ fault detection and $\ge 95\%$ triage accuracy across injected chaos incidents.

---

## 🔄 7-Phase Engineering Lifecycle

| Phase | Core Domain | Architectural Deliverables |
| :--- | :--- | :--- |
| **Phase 1** | **Foundation** | Python monorepo, master dependencies, non-colliding container stack (`:5435`, `:6382`, `:9091`, `:3001`), in-memory fallbacks. |
| **Phase 2** | **RAG & Deep Learning** | PyTorch Transformer block, token-aware chunker with `tiktoken`, query rewriter, hybrid RRF search, topological Graph RAG. |
| **Phase 3** | **Multi-Agent & Security** | FastMCP tool server, regex PII redaction, prompt injection defense, RBAC allowlist, LangGraph HITL interrupt state machine. |
| **Phase 4** | **Data Platform (in-process models)** | Kafka-style producer with MD5 partitioning & DLQ, consumer offset commits, pandas quantile aggregation, dbt SQL on SQLite, Airflow-style SLA gate. |
| **Phase 5** | **AIOps & Serving** | Dual-layer anomaly engine (Z-score + Isolation Forest), RCA agent with commit correlation, Prometheus `/metrics`, FastAPI 6-tab portal. |
| **Phase 6** | **Production IaC & GitOps** | Terraform AWS EC2 VM with remote state and budget alarm, Helm chart (HPA 3–10 pods, PDB, NetworkPolicy, secrets), ArgoCD production + staging applications. |
| **Phase 7** | **Evaluation & Chaos** | Enterprise RAGAS evaluator, 50-scenario agent benchmark, 20-fault chaos engineering test suite, GitHub Actions CI workflow. |

---

## 🌐 Local Services Reachability Matrix

All backing services are configured with **isolated, non-colliding host ports** and zero-downtime in-memory fallbacks:

| Service | Host Port | Protocol / URL | Architectural Role | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Aegis Web Portal** | `8000` | `http://localhost:8000` | FastAPI Control Center & REST API | **ONLINE** |
| **MLflow UI** (optional) | `5000` | `http://localhost:5000` | Started by `start_all_services.ps1`; the code does not log to it yet | Optional |
| **Prometheus Metrics**| `9091` | `http://localhost:9091` | Time-Series Metrics Scraper & UI | **ONLINE** |
| **Grafana Dashboards**| `3001` | `http://localhost:3001` | SRE Dashboards (`admin` / `admin`) | **ONLINE** |
| **PostgreSQL (pgvector)** | `5435` | `localhost:5435` | HITL incident checkpoints (`AEGIS_DATABASE_URL`) | **ONLINE** |
| **Redis 7 Store** | `6382` | `localhost:6382` | Anomaly baselines & rate-limit counters (`AEGIS_REDIS_URL`) | **ONLINE** |
| **Spark UI / Airflow** | `4040` / `8080` | — | Not part of this repo: the pipeline runs in-process (pandas / Python tasks) | Simulated |

---

## 🚀 Quickstart & Local Setup

### 1. Prerequisites
- Python 3.12 or 3.13
- Docker Desktop with WSL2 (Windows) or Docker Engine (Linux/macOS)
- Git

### 2. Environment Installation
```bash
# Clone the repository
git clone https://github.com/Umanagalla27/aegis-enterprise-ai.git
cd aegis-enterprise-ai

# Create and activate virtual environment
python -m venv venv

# Windows PowerShell
.\venv\Scripts\Activate.ps1
# Linux / macOS
source venv/bin/activate

# Install master pinned dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Launch Backing Services
```powershell
# Probe ports and launch background MLflow registry
powershell -ExecutionPolicy Bypass -File .\scripts\start_all_services.ps1

# (Optional) Launch Docker container stack
docker compose -f docker/docker-compose.yml up -d
```
*(If Docker Desktop hangs on Windows, run `scripts\fix_docker_desktop.bat` as Administrator).*

### 4. Start the FastAPI Production Server
```bash
uvicorn src.api.main:app --host 0.0.0.0 --port 8000 --reload
```
Navigate to **`http://localhost:8000`** in your browser to interact with the full 6-tab enterprise control center.

---

## 🧪 Verification & Test Benchmarks

> A full run of every component with its real output, plus the bugs found and fixed,
> is documented in **[docs/WALKTHROUGH.md](docs/WALKTHROUGH.md)**. Raw outputs are in
> [`docs/outputs/`](docs/outputs/).

### 1. Run every component and save outputs
```bash
python scripts/run_full_demo.py      # writes docs/outputs/*.json and DEMO_OUTPUT.txt
```

### 2. Unit, regression and evaluation-gate tests
```bash
pytest tests/ eval/test_eval_gates.py -v
```
Evaluation gates now report measured values instead of fixed numbers:
* **RAGAS-style gate** (lexical-overlap proxy, Faithfulness ≥ 0.85, Recall ≥ 0.80): passes a grounded answer, rejects a hallucinated one.
* **Multi-agent benchmark**: runs the LangGraph workflow on 50 labelled scenarios. Current result: 90% routing accuracy, 90% HITL compliance. The keyword triage misses "sluggish" as a latency symptom; this is tracked as an `xfail` test.
* **Safety invariant**: no scenario executes a rollback without human approval (passes).

### 3. 20-fault chaos suite with 10 healthy controls
```bash
python eval/run_aiops_eval.py        # exits 1 if any gate fails
```
Reports detection rate, RCA runbook accuracy and false-positive rate.

### 4. Agent workflow with Human-in-the-Loop over HTTP
```bash
curl -X POST localhost:8000/v1/agent/incidents -H "Content-Type: application/json" \
  -d '{"service_name":"rag-retrieval","description":"CUDA Out of Memory crash"}'
# -> status AWAITING_APPROVAL, thread_id inc-...
curl -X POST localhost:8000/v1/agent/incidents/<thread_id>/decision \
  -H "Content-Type: application/json" -d '{"approved":true,"reviewer":"Uma_SRE"}'
```

<a id="implementation-status"></a>
### Implementation status

| Real | Simulated / stub |
| :--- | :--- |
| FastAPI, Pydantic, Prometheus metrics + alert rules, LangGraph HITL state machine with Postgres checkpoints, Redis-shared anomaly baselines, API key auth + rate limits, JSON logs with request IDs, BM25 + RRF retrieval, NetworkX blast radius, Z-score + Isolation Forest, dbt SQL on SQLite, Docker image + CI smoke tests + Trivy | Kafka and Spark (in-process Python/pandas), vLLM and MLflow (stubs), rollback tool (returns text, touches no cluster), regex PII/injection checks (not Presidio), token-overlap "dense" score (no embeddings), no LLM calls, Terraform/Helm/ArgoCD validated (`terraform validate`, `helm lint`) but not applied to a live cloud account |

---

## 📂 Repository File Map

```text
aegis-enterprise-ai/
├── .github/workflows/ci.yml         # GitHub Actions CI automation pipeline
├── pyproject.toml                   # Ruff, packaging, and pytest settings
├── requirements.txt                 # Full dev/research dependencies
├── requirements-prod.in / .txt      # Image dependencies / hashed lock file
├── docker/
│   ├── docker-compose.yml           # Multi-container orchestration (5435, 6382, 9091, 3001)
│   └── prometheus.yml               # Scrape config targeting FastAPI backend
├── scripts/
│   ├── start_all_services.ps1       # Universal service orchestrator & TCP port probe
│   ├── fix_docker_desktop.ps1       # Elevated Windows WSL2 Docker deadlock reset
│   └── fix_docker_desktop.bat       # One-click Windows batch wrapper
├── results/
│   ├── framework_comparison.md      # Spike: LangGraph vs CrewAI vs AutoGen
│   └── vector_db_comparison.md      # Spike: pgvector vs FAISS vs Pinecone vs Milvus
├── terraform/
│   ├── providers.tf                 # AWS provider + S3 remote state (native locking)
│   ├── variables.tf                 # Region, instance size, SSH CIDR, budget
│   ├── main.tf                      # EC2 VM, security group, key pair, Elastic IP
│   ├── user_data.sh                 # First boot: Docker + repository checkout
│   └── budget_alarm.tf              # AWS Budgets monthly cost alarm
├── k8s/
│   ├── argocd/                      # ArgoCD applications (production + staging)
│   └── helm/aegis-platform/         # Helm chart (Deploy, Svc, TLS Ingress, HPA, PDB, NetworkPolicy)
├── data_platform/
│   ├── kafka/producer.py            # Kafka-style producer: MD5 partitioning + DLQ (in-process)
│   ├── kafka/consumer.py            # Consumer group & offset commits (in-process)
│   ├── spark/batch_aggregator.py    # pandas quantiles & SLAs (Spark-style batch API)
│   ├── dbt_project/                 # dbt SQL models, executed on SQLite by dbt_runner.py
│   └── airflow/dags/daily_sre_etl.py# Airflow-style 5-stage pipeline with SLA breach gate
├── src/
│   ├── models/
│   │   ├── transformer_scratch.py   # Multi-Head Attention & Transformer block from scratch
│   │   ├── vllm_serving.py          # STUB: LLM serving interface (returns fixed JSON)
│   │   └── prompt_engine.py         # Structured Pydantic LLM output schemas
│   ├── rag/
│   │   ├── chunking.py              # Token-aware chunker with tiktoken overlap
│   │   ├── query_rewriter.py        # SRE query expansion & synonym mapping
│   │   ├── hybrid_retriever.py      # BM25Plus + token-overlap similarity via RRF
│   │   ├── graph_rag.py             # NetworkX topological blast radius tracer
│   │   └── multimodal_rag.py        # Diagram & table PDF runbook parser
│   ├── mcp/
│   │   └── server.py                # FastMCP tool server (search, topology, rollback)
│   ├── security/
│   │   ├── pii_redactor.py          # Regex PII redaction (SSN, card, email, phone, keys)
│   │   ├── injection_defense.py     # Prompt injection & jailbreak quarantine
│   │   ├── tool_allowlist.py        # Role-based tool access control (RBAC)
│   │   └── system_card.md           # Responsible AI System Card & bounds
│   ├── agents/
│   │   ├── state.py                 # TypedDict & Pydantic state contracts
│   │   ├── graph.py                 # LangGraph state machine with HITL interrupt
│   │   ├── checkpointing.py         # Postgres (shared) or in-memory HITL checkpoints
│   │   └── rca_agent.py             # Autonomous RCA metric/log/commit correlator
│   ├── observability/
│   │   ├── anomaly_engine.py        # Dual-layer Z-Score & Isolation Forest
│   │   ├── prometheus_exporter.py   # Prometheus Counter & Histogram metrics
│   │   ├── baseline_store.py        # Redis (shared) or in-memory anomaly baselines
│   │   ├── logging_config.py        # JSON logs with per-request correlation IDs
│   │   ├── otel_instrumentation.py  # OpenTelemetry tracing (when an OTLP endpoint is set)
│   │   └── mlflow_tracker.py        # In-memory run tracker (MLflow-style API, no mlflow)
│   └── api/
│       ├── main.py                  # FastAPI REST gateway & reachability API
│       ├── security.py              # X-API-Key auth and rate limits for /v1
│       ├── dashboard.py             # Dynamic HTML generator for 6-tab portal
│       └── templates/index.html     # Standalone client HTML template
├── tests/                           # Unit tests across Phases 2, 3, 4, and 5
└── eval/                            # RAGAS, agent benchmark, and chaos test suites
```

---

## 🔒 Responsible AI & Security Card

See [src/security/system_card.md](src/security/system_card.md) for complete governance specifications:
* **Human Oversight**: Destructive actions (pod restarts, rollbacks) strictly mandate authenticated human SRE approval via LangGraph interrupts.
* **Privacy & PII**: Incoming tickets are scrubbed of SSNs, credit card numbers, emails, phone numbers and cloud API keys with regex patterns (no NER model, so unusual formats can slip through).
* **Access control**: `/v1` endpoints require an `X-API-Key` when `AEGIS_API_KEY` is set (always, in the production compose file and Helm chart); heavy endpoints are rate limited.
* **Adversarial Hardening**: Prompt injections trigger immediate quarantine before model tokenization.
* **Fairness & Objectivity**: Incident severity is derived strictly from telemetry metrics and error logs rather than user metadata.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).