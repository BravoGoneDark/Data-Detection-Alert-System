# 🛡️ DDAS — Deduplication and Anomaly Detection System for Secure Data Download

**DDAS** is a full-stack enterprise cybersecurity and data-governance platform engineered to eliminate redundant dataset storage through multi-tier deduplication and Content-Addressable Storage (CAS), while defending sensitive datasets against unauthorized access and rapid exfiltration via Zero-Trust RBAC, statistical/sliding-window anomaly detection, automated account quarantine, and HMAC-signed SIEM webhooks.

---

## 🎯 Problem & Engineering Overview

Organizations managing large volumes of datasets face two compounding challenges:
1. **Storage Bloat & Redundant Ingestion:** Near-identical, renamed, slightly edited, or schema-overlapping datasets waste storage and fragment data lineage.
2. **Insider Threats & Data Exfiltration:** Standard download portals lack real-time behavioral monitoring to detect scraping bursts, off-hours spikes, or privilege/classification drift.

DDAS solves both in a unified pipeline combining **sub-linear Locality-Sensitive Hashing (LSH)**, **Content-Addressable Storage (CAS)**, and an **autonomous Security Operations Center (SOC) watchdog**.

---

## 🔬 Core Features & Algorithms

### 1. Multi-Tier Deduplication & Sub-Linear LSH Retrieval
Incoming files (`CSV`, `TSV`, `JSON`, `TXT`, `MD`, `LOG`, `DOCX`) pass through a prioritized 4-tier detection pipeline with synchronous (`POST /datasets/upload`) and asynchronous (`POST /datasets/upload-async`) execution:

* **Tier 1 — Exact Cryptographic Collision (`EXACT`):** Computes the **SHA-256** digest of raw bytes and checks for byte-for-byte collisions (`100%` match) against PostgreSQL and sharded CAS storage.
* **Sub-Linear Candidate Retrieval (Multi-Band LSH):** Rather than performing $O(N)$ full-table comparisons, DDAS queries indexed `lsh_buckets` across four key spaces:
  * **SimHash Bands:** 64-bit fingerprint split into **4 bands × 16 bits** (pigeonhole guarantee for Hamming distance $d \le 3$ bits).
  * **MinHash Bands:** 64-permutation signature split into **16 bands × 4 rows** using universal hashing modulo Mersenne prime $2^{61} - 1$.
  * **Inverted Indexes:** Top TF-IDF domain keywords (`kw_*`) and normalized tabular column names (`col_*`).
* **Tier 2 — Structural & Schema Overlap (`METADATA_SIMILAR`):** Composite weighted score (threshold $\ge 70.0\%$) combining filename similarity (Levenshtein edit distance + token Jaccard), column schema Jaccard overlap, file size proximity, and row-count alignment.
* **Tier 3 — Lexical Content Similarity (`CONTENT_SIMILAR`):** Stop-word-filtered tokenization and **TF-IDF cosine similarity** (threshold $\ge 60.0\%$) with shared salient keyword extraction.
* **Tier 4 — Fuzzy Near-Duplicate Fingerprinting (`FUZZY_SIMILAR`):** **64-bit Charikar SimHash** using FNV-1a over 4-character and 2-word shingles, flagging documents within Hamming distance $\le 4$ bits ($\ge 93.75\%$ bitwise similarity; also includes a native C++ implementation in `backend/native/simhash_core.cpp`).

### 2. Zero-Trust RBAC & Data Classification Clearance
* **Authentication:** **Argon2id** password hashing and **24-hour HS256 JWT** tokens (`/auth/signup`, `/auth/login`, `/auth/me`).
* **Role-Permission Matrix:** 5 roles (`ADMIN`, `FACULTY`, `RESEARCHER`, `STUDENT`, `GUEST`) mapped via `role_permissions` (`dataset:view`, `dataset:upload`, `dataset:download`, `dataset:delete`, `user:manage`, etc.).
* **4-Tier Classification Enforcement:** Clearance hierarchy (`PUBLIC` < `INTERNAL` < `RESTRICTED` < `CONFIDENTIAL`) enforces download and listing visibility by role (`GUEST` → `PUBLIC`; `STUDENT` → up to `INTERNAL`; `RESEARCHER`/`FACULTY` → up to `RESTRICTED`; `ADMIN` → all levels).
* **Member Administration:** Dedicated admin directory (`GET /admin/users`) and role promotion/demotion (`POST /admin/users/{user_id}/role`).

### 3. Behavioral Anomaly Watchdog
Every dataset download triggers `evaluate_download_anomaly` to score real-time exfiltration risk:
* **Gaussian $Z$-Score Spike (`Z_SCORE_SPIKE`):** Computes each user's 30-day hourly download baseline ($\mu, \sigma$) and evaluates $Z = \max(0, (x - \mu)/\sigma)$ on the rolling 1-hour window (flags at $\ge 6$ downloads/hr and $Z \ge 3.5$; `CRITICAL` at $Z \ge 5.0$).
* **Sliding-Window Burst Exfiltration (`BURST_EXFILTRATION`):** Detects high-velocity scraping via Redis Sorted Sets (`ZADD`, `ZREMRANGEBYSCORE`, `ZCARD`): $\ge 6$ downloads in 30 seconds (`CRITICAL`) or $\ge 16$ downloads in 5 minutes (`HIGH`).
* **Off-Hours Temporal Anomaly (`OFF_HOURS_ACCESS`):** Flags atypical download activity ($\ge 2$ hourly downloads) between `23:00` and `05:00` UTC.
* **Classification Drift (`CLASSIFICATION_DRIFT`):** Detects first-time access to `RESTRICTED` or `CONFIDENTIAL` datasets by accounts with previously non-sensitive download histories.
* **SOC Incident Lifecycle:** Threat analyst triage transitions across `ACTIVE` → `INVESTIGATING` → `RESOLVED` / `FALSE_POSITIVE` (`/admin/anomalies`).

### 4. Autonomous Policy Quarantine, SIEM Ledger & HMAC Webhooks
* **Automated & Manual Containment:** Accounts triggering `CRITICAL` anomalies, `BURST_EXFILTRATION`, or `risk_score >= 80.0` are automatically quarantined (`QuarantineRecord`), blocking all dataset downloads with **HTTP 403** and displaying a live UI containment banner until released by an Admin (`/admin/quarantine`).
* **Immutable SIEM Audit Ledger:** Persists every security event (`LOGIN_SUCCESS`, `LOGIN_FAILED`, `USER_SIGNUP`, `DATASET_UPLOAD`, `DUPLICATE_DETECTED`, `DUPLICATE_OVERRIDE`, `DATASET_DOWNLOAD`, `DATASET_DELETE`, `DATASET_BULK_DELETE`, `ACCESS_DENIED`, `USER_QUARANTINED`, `QUARANTINE_RELEASED`, `USER_ROLE_CHANGED`, `ANOMALY_STATUS_UPDATED`, `WEBHOOK_DISPATCHED`, `LSH_BACKFILL`) with client IP (`X-Forwarded-For`) and `User-Agent` (`/admin/audit-logs`).
* **Outbound HMAC-SHA256 Webhooks:** Dispatches asynchronous JSON alert envelopes signed with `X-DDAS-Signature: sha256=<hmac>` to subscribed SIEM/SOC endpoints (`/admin/webhooks`).

### 5. Distributed Redis Caching & Async Worker Queue
* **L1 Cache & Fail-Soft Degradation:** Caches dataset lists and LSH/anomaly stats in Redis 7 (`ddas:cache:*`) with automatic pattern invalidation and transparent in-memory fallback when Redis is offline.
* **Background Task Engine:** 8-worker `ThreadPoolExecutor` handles async dataset ingestion (`/datasets/upload-async`) and LSH index backfills (`/lsh/backfill-async`), publishing progress (`0% → 100%`) to Redis and `ddas:tasks:events` Pub/Sub (`/tasks/{task_id}`, `/admin/tasks`).

### 6. Cyber-Ops SOC Dashboard (Frontend)
* **4-Stage Spring-Physics Deck & Discrete Navigation:** Fluid scroll transitions (`Motion`) and instant zero-lag navigation across **SOC Overview**, **Visual Analytics** (`RiskGauge`, `ThreatTrendChart`, `ClassificationDonut`), **Live Telemetry** (`LshTelemetryWidget`), and **Dataset Inventory** (multi-field search, sorting, pagination, bulk delete).
* **Forensic Ingestion & Batch Queue UI:** Dropzone with prioritized match breakdowns (exact hash, schema bars, TF-IDF keyword chips, 64-bit SimHash alignment), sequential batch review modals, and variant-override controls.
* **Dedicated SOC & Admin Modals:** Interactive views for **Incident Watchdog**, **Policy Quarantine**, **SIEM Audit Ledger**, **LSH Architecture**, **Member Directory**, **Redis & Task Worker**, and **SOC Webhooks**.

---

## 🗄️ Architecture & Data Storage

DDAS uses a **3-layer storage architecture**:

1. **Content-Addressable Storage (CAS) on Disk (`backend/app/storage.py`):**
   * Raw files are written atomically using SHA-256 sharding: `storage/cas/{sha256[0:2]}/{sha256[2:4]}/{sha256}`.
   * Identical content shares a single physical blob on disk; missing ephemeral cloud files self-heal from PostgreSQL metadata/previews on download.
2. **PostgreSQL 16 Relational Store (`backend/app/models.py` + Alembic):**
   * 10 relational tables: `datasets`, `lsh_buckets`, `users`, `roles`, `permissions`, `role_permissions`, `audit_logs`, `anomaly_events`, `quarantine_records`, and `webhook_configs`.
3. **Redis 7 / Valkey In-Memory Store (`backend/app/redis_client.py`):**
   * Sub-millisecond API caching, sliding-window rate-limit sorted sets (`ddas:rate:*`), and async job state/Pub/Sub (`ddas:task:*`), all backed by fail-soft in-memory fallbacks.

```text
[ React 19 + Vite SPA (Vercel) ]
               │  HTTPS REST + JWT Bearer
               ▼
[ FastAPI + Uvicorn Gateway (Render / Docker) ]
     ├──► [ Local / Volume CAS ]  (SHA-256 sharded blobs)
     ├──► [ PostgreSQL 16 ]       (10 tables: Datasets, LSH Buckets, RBAC, Audit, Anomalies, Quarantine, Webhooks)
     └──► [ Redis 7 / Valkey ]    (L1 Cache, Sliding-Window Rate Limiter, Async Task Queue & Pub/Sub)
```

---

## 🛠️ Tech Stack

* **Backend:** Python 3.13, FastAPI, Uvicorn, SQLAlchemy 2.0, Alembic, Pydantic v2, `psycopg2-binary`, `argon2-cffi`, `python-jose` (JWT), `redis`
* **Frontend:** React 19, Vite 8, TailwindCSS v4, Motion (Framer Motion), Recharts, Lucide React
* **Infrastructure & CI/CD:** Docker & Docker Compose, Nginx, GitHub Actions (9-stage backend verification + frontend production build), Vercel (frontend), Render (backend)

---

## 🧪 Automated Verification & CI/CD

Defined in `.github/workflows/ci.yml`, every push/PR runs PostgreSQL 16 + Redis 7 service containers, applies Alembic migrations, boots Uvicorn, and executes 9 end-to-end verification scripts plus a production Vite build:
* `verify_cas_and_rbac.py` • `verify_metadata_similarity.py` • `verify_tfidf_content_similarity.py`
* `verify_fuzzy_similarity.py` • `verify_lsh_indexing.py` • `verify_audit_logging.py`
* `verify_anomaly_detection.py` • `verify_alerting_and_quarantine.py` • `verify_redis_and_tasks.py`
* *(Plus `verify_user_management.py` and `verify_container_health.py` in `backend/`)*

---

## 🚀 Quickstart (Docker Compose)

```bash
git clone https://github.com/BravoGoneDark/Data-Detection-Alert-System.git
cd Data-Detection-Alert-System
docker compose up --build
```

* **Frontend UI:** `http://localhost:3000`
* **Backend API & Swagger Docs:** `http://localhost:8000` / `http://localhost:8000/docs`
* **Default Seeded Admin Accounts:** `Pratyush` (`pratyushn312006@yahoo.com`) and `admin` (`admin@ddas.sec`) — initialized on startup in `backend/main.py`.
