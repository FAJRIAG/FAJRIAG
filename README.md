<!-- ===================================================================== -->
<!-- FAJRI ABDURAHMAN GHURRI (@FAJRIAG) — SYSTEMS & SOFTWARE ENGINEERING   -->
<!-- ===================================================================== -->

<div align="center">
  <img src="./assets/hero-banner.svg" width="100%" alt="Fajri Abdurahman Ghurri — Software & Systems Engineer (Rust, Go, TypeScript, Laravel, PyTorch)" />
</div>

<p align="center">
  <a href="mailto:fajriabdurahmanghurri@gmail.com"><code>fajriabdurahmanghurri@gmail.com</code></a>
  &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/fajri-abdurahman-ghurri/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/FAJRIAG/ferox">Open Source: <code>ferox</code> (Rust)</a>
  &nbsp;·&nbsp;
  <span>Indonesia (UTC+7 · Remote &amp; On-Site)</span>
</p>

---

## Overview

Software and systems engineer focused on **compiled CLI & agentic runtimes (`Rust`)**, **bounded-concurrency backend services (`Go`, `FastAPI`, `Laravel 12`)**, **multi-tenant web & mobile platforms (`TypeScript`, `Next.js`, `Flutter`, `Swift`)**, and **production retrieval & vision pipelines (`PyTorch`, `Hybrid RAG`, `YOLOv8`)**.

Across **79 production and internal repositories**, my work spans the full lifecycle from OS-level process sandboxing and async network services down to relational/vector storage tuning (`PostgreSQL`, `pgvector`, `Redis`) and zero-downtime Linux infrastructure (`Docker`, `Kubernetes`, `Nginx`, `Cloudflare`).

<details>
  <summary><strong>Ringkasan Profil (Bahasa Indonesia)</strong></summary>
  <br/>
  <p>
    Software &amp; Systems Engineer dengan fokus pada pengembangan <strong>runtime CLI &amp; sistem Agentic AI native (<code>Rust</code>)</strong>, <strong>layanan backend berkonkurensi terukur (<code>Go</code>, <code>FastAPI</code>, <code>Laravel 12</code>)</strong>, <strong>platform web &amp; mobile multi-tenant (<code>TypeScript</code>, <code>Next.js</code>, <code>Flutter</code>, <code>Swift</code>)</strong>, serta <strong>pipeline Hybrid RAG &amp; Computer Vision produksi (<code>PyTorch</code>, <code>YOLOv8</code>)</strong>. Berpengalaman merancang, menguji, dan mengoperasikan 79 repositori perangkat lunak dari level antarmuka hingga orkestrasi container dan server Linux.
  </p>
</details>

---

## Featured Open-Source Systems Work

### [`ferox` (`Fe₂O₃`)](https://github.com/FAJRIAG/ferox) — Universal Native Agentic Coding CLI in Rust

A single-binary (`~5.5 MB`), zero-dependency agentic coding CLI and TUI built in **Rust (`tokio`)** that decouples autonomous engineering workflows from vendor-specific runtimes (`Node.js` / `Python`) and works against any OpenAI-compatible inference endpoint.

| Subsystem | Implementation & Engineering Invariants |
| :--- | :--- |
| **Runtime & Binary Footprint** | Async `tokio` state machine compiled into a `~5.5 MB` standalone binary across 5 targets (`aarch64`/`x86_64` macOS, `aarch64`/`x86_64` Linux GNU, `x86_64` Windows MSVC) with sub-millisecond cold start. |
| **OS-Level Execution Sandbox** | Enforces least-privilege shell tool execution via **macOS Seatbelt (`sandbox-exec`)**, **Linux Bubblewrap (`bwrap`)**, environment secret scrubbing, granular permission policies, and deterministic process-tree termination. |
| **Agent Loop, MCP & Subagents** | Ships 11 native tools, subagent task delegation, **Model Context Protocol (`MCP`)** server integration, and 20 built-in domain engineering skills (`skills.sh` compatible) over streaming SSE / JSON-RPC. |
| **Distribution & Self-Update** | Cryptographically verified OTA binary replacement (`ferox --update` against published `SHA256SUMS.txt`) with non-blocking background release checks. |

```bash
curl -fsSL https://raw.githubusercontent.com/FAJRIAG/ferox/master/install.sh | sh
```

---

## Production System Architecture

<div align="center">
  <img src="./assets/architecture-overview.svg" width="100%" alt="System Architecture Schematic — Ingress, Compute, Inference & Persistence" />
</div>

<details>
  <summary><strong>View Request &amp; Data-Flow Schematic (Mermaid)</strong></summary>
  <br/>

```mermaid
flowchart LR
    subgraph L1["L1 · Clients & Edge"]
        C1["Next.js / React (SSR · ISR)"]
        C2["Flutter & Native Swift"]
        C3["ferox Rust TUI/CLI & ESP32"]
    end

    subgraph L2["L2 · Services & Systems Core"]
        S1["Go Bounded Worker Pools"]
        S2["Rust Tokio Sandboxed Runtime"]
        S3["Laravel 12 & FastAPI Services"]
    end

    subgraph L3["L3 · Agentic AI & Inference"]
        M1["Tool-Use Agents & MCP Bus"]
        M2["Hybrid RAG (Dense + BM25 RRF)"]
        M3["PyTorch · YOLOv8 · Phoneme AI"]
    end

    subgraph L4["L4 · State & Infrastructure"]
        D1[("PostgreSQL (pgvector) & MySQL")]
        D2[("Redis Streams, Locks & Cache")]
        D3["Docker · K8s · Nginx · Linux VPS"]
    end

    C1 & C2 & C3 -->|Cloudflare WAF / TLS 1.3| S1 & S2 & S3
    S1 & S2 & S3 -->|gRPC / JSON-RPC / Queues| M1 & M2 & M3
    S1 & S3 --> D1 & D2 & D3
    M1 & M2 & M3 --> D1 & D2
```
</details>

---

## Selected Production Engineering Case Studies

### 1. High-Concurrency Go Messaging, Automation Bots & Multi-Provider API Gateways
- **Problem & Constraints:** Multi-channel conversational automation and webhook ingestion pipelines experience bursty traffic spikes, duplicate upstream deliveries, and third-party LLM/API tail-latency degradation.
- **System Design:** Built concurrent backend services in **Go** using bounded worker pools with explicit channel backpressure, **Redis Streams / PubSub** event fan-out, and an OpenAI-compatible token & provider routing gateway in **TypeScript / Go**.
- **Key Mechanisms:** Idempotent webhook deduplication keys, per-tenant token-bucket rate limiting, automatic upstream circuit-breaking & provider failover, and `< 50 ms` p99 internal dispatch behind `Nginx` and `Cloudflare WAF`.

### 2. Hybrid Retrieval-Augmented Generation (RAG) & Grounded Document Intelligence
- **Problem & Constraints:** Pure vector-similarity RAG pipelines miss exact domain identifiers (SKUs, legal clauses, regulatory codes) and hallucinate when context chunks lose structural boundaries.
- **System Design:** Architected a **Hybrid RAG** pipeline in **Python (`FastAPI`)** paired with a **Laravel 12 / TypeScript** workspace—fusing dense vector embeddings (`pgvector` / `Qdrant`) with lexical `BM25` search via **Reciprocal Rank Fusion (`RRF`)** and cross-encoder re-ranking.
- **Key Mechanisms:** Structure-aware semantic chunking, citation-grounded answer verification, strict structured JSON output schemas, and custom `PyTorch` transformer auditing utilities.

### 3. Multi-Tenant Enterprise SaaS, ERP & Transactional Billing Platforms
- **Problem & Constraints:** Commercial ERP, digital commerce, LMS, and recurring ISP/cloud billing platforms require strict tenant isolation, auditable financial state transitions, and responsive operational dashboards under heavy relational read/write loads.
- **System Design:** Engineered modular monoliths and service-backed web platforms using **TypeScript (`Next.js`, `React`)** and **Laravel 12**, backed by **PostgreSQL / MySQL** and **Redis**.
- **Key Mechanisms:** Idempotent payment gateway reconciliation (`Midtrans`, `Xendit`, `Stripe`), row-level RBAC/ABAC authorization boundaries, optimistic/pessimistic locking on ledger mutations, and SSR/ISR + Redis query caching.

### 4. Edge-to-Cloud Computer Vision, Acoustic Speech Scoring & Geospatial DSS
- **Problem & Constraints:** Running deep learning inference (industrial PPE safety tracking and phoneme-level speech evaluation) alongside mobile clients and municipal GIS platforms demands strict separation between UI responsiveness and GPU/CPU-bound compute.
- **System Design:** Decoupled **Flutter (Clean Architecture)** and native **Swift** mobile clients from containerized **FastAPI / PyTorch** inference workers (`YOLOv8`, `OpenCV`, quantized `MobileNetV2`), alongside **PostGIS / Python** geospatial analytics dashboards.
- **Key Mechanisms:** Frame-level helmet/vest compliance detection over RTSP/video streams, acoustic pronunciation scoring endpoints, multi-criteria spatial decision algorithms (`AHP`, `TOPSIS`, `SMART`) for environmental risk clustering, and `C++ / ESP32` sensor telemetry over `MQTT`.

---

## Technical Specification & Production Stack

| Layer | Production Technologies & Architectural Patterns |
| :--- | :--- |
| **Systems & Backend** | `Rust` (`tokio`, `serde`, `clap`, `ratatui`) · `Go` (goroutine worker pools, `Gin`/`Fiber`, `pgx`) · `PHP 8.3+` (`Laravel 12`) · `Python 3.12+` (`FastAPI`) · `Node.js` / `NestJS` |
| **Web & Mobile Clients** | `TypeScript` · `Next.js` (App Router, SSR/ISR) · `React` · `Vue.js` · `Tailwind CSS` · `Livewire` / `Inertia.js` / `Filament` · `Flutter` (`Dart`, BLoC/Riverpod) · `Swift` (native iOS) |
| **Agentic AI, LLM & ML** | Agentic CLI & OS Sandboxing (`Seatbelt`, `Bubblewrap`) · `MCP` & JSON-RPC Tooling · Multi-LLM Failover Routing · Hybrid RAG (`BM25` + Dense `RRF`, Cross-Rerankers) · `PyTorch` · `YOLOv8` · `OpenCV` · `Scikit-learn` · `PEFT` / `LoRA` |
| **Data, Cache & Messaging** | `PostgreSQL` (`pgvector`, `PostGIS`) · `MySQL` / `MariaDB` · `Redis` (Streams, Pub/Sub, Distributed Locks) · `Qdrant` / `Chroma` · `SQLite` / `Hive` (offline-first mobile) · `MQTT` |
| **Infrastructure & SRE** | `Linux` (`Ubuntu` / `Debian` VPS hardening) · `Docker` & `Docker Compose` · `Kubernetes` · `Nginx` / `Caddy` (TLS 1.3, upstream healthchecks) · `Cloudflare` (WAF, DNS, Zero-Trust tunnels) · `GitHub Actions` / `GitLab CI` · `Terraform` & `Ansible` · `Prometheus` & `Grafana` |

---

## Engineering Footprint & Capabilities

<div align="center">
  <img src="./assets/github-telemetry.svg" width="100%" alt="Engineering Footprint — Language Allocation & Production Capability Matrix" />
</div>

---

## Credentials & Academic Background

| Credential / Degree | Institution | Technical Scope |
| :--- | :--- | :--- |
| **IBM Generative AI Engineering Professional Certificate** | **IBM** | Transformer Internals, Foundation Models, `PEFT`/`LoRA` Fine-Tuning, RAG Pipelines & Autonomous Agents |
| **IBM AI Engineering Professional Certificate** | **IBM** | Deep Learning (`CNNs`, `RNNs`), `PyTorch`, `TensorFlow` & Production ML Systems |
| **Machine Learning, AI & Statistics Specialization** | **University of Pennsylvania** | Statistical Inference, Supervised/Unsupervised Learning, Regression & Optimization |
| **Applied AI & Advanced Prompt Engineering** | **Google** | Structured Schema Enforcement, Context Window Optimization & Production LLM Workflows |
| **B.App.Sc. (D4) in Smart City Information Systems** | **Politeknik Negeri Indramayu** | Software Architecture, Cloud/Linux Infrastructure, Geospatial Systems (`GIS`), IoT & Decision Support (`DSS`) |

---

## Contact

Open to **Senior / Staff Full-Stack & Systems Engineering (`Rust` · `Go` · `TypeScript` · `Laravel`)**, **Agentic AI & Applied ML Infrastructure**, and **Architecture Consulting**.

- **Email:** [fajriabdurahmanghurri@gmail.com](mailto:fajriabdurahmanghurri@gmail.com)
- **LinkedIn:** [linkedin.com/in/fajri-abdurahman-ghurri](https://linkedin.com/in/fajri-abdurahman-ghurri/)
- **GitHub:** [github.com/FAJRIAG](https://github.com/FAJRIAG)

<br/>

<div align="center">
  <img src="./assets/footer-banner.svg" width="100%" alt="Fajri Abdurahman Ghurri — Systems, Full-Stack & Applied AI Engineering" />
</div>
