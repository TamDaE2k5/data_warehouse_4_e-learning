# Online Learning Data Warehouse

[![Warehouse checks](https://github.com/TamDaE2k5/data_warehouse_4_e-learning/actions/workflows/smoke.yml/badge.svg)](https://github.com/TamDaE2k5/data_warehouse_4_e-learning/actions/workflows/smoke.yml)

> [Phiên bản tiếng Việt (README.md)](README.md)

**Data Warehouse (`DAE1408`) Course Project** — An analytical data warehouse for an online learning (*E-Learning*) platform built with a layered architecture from **PostgreSQL (OLTP and Staging/Silver/Quarantine)** to **ClickHouse (Gold analytical warehouse)** and visualized through a **Streamlit Dashboard**.

---

## Table of Contents

1. [Project Information](#1-project-information)
2. [Team Members and Responsibilities](#2-team-members-and-responsibilities)
3. [Project Direction & Technical Focus](#3-project-direction--technical-focus)
4. [System Architecture & Data Flow](#4-system-architecture--data-flow)
5. [Multidimensional Data Modeling (Galaxy Schema & SCD Type 2)](#5-multidimensional-data-modeling-galaxy-schema--scd-type-2)
6. [Fault Tolerance & Pipeline Reliability](#6-fault-tolerance--pipeline-reliability)
7. [Data Exploration & Analytics (Q1–Q7, 10 Reports R01–R10 & Dashboard)](#7-data-exploration--analytics-q1q7-10-reports-r01r10--dashboard)
8. [Pipeline Experiments & Performance Benchmark (ClickHouse vs PostgreSQL)](#8-pipeline-experiments--performance-benchmark-clickhouse-vs-postgresql)
9. [Installation and Usage](#9-installation-and-usage)
10. [Source Code Structure](#10-source-code-structure)

---

## 1. Project Information

| Item | Details |
|---|---|
| **University** | Posts and Telecommunications Institute of Technology (PTIT) |
| **Faculty / Department** | Faculty of Telecommunications 1 — Department of Data Engineering |
| **Course** | Data Warehouse (`DAE1408`) |
| **Project Title** | Building a Data Warehouse for an Online Learning System (*Online Learning Data Warehouse*) |
| **Supervisor** | Dr. Nguyễn Thị Thu Hiên |
| **Team** | Group 8 |
| **GitHub Repository** | [TamDaE2k5/data_warehouse_4_e-learning](https://github.com/TamDaE2k5/data_warehouse_4_e-learning) |

---

## 2. Team Members and Responsibilities

| No. | Full Name | Student ID | Assigned Responsibility | Contribution |
| :---: | :--- | :---: | :--- | :---: |
| 1 | **Chu Minh Đạt** | `B23DCKD011` | Multidimensional data modeling (Galaxy Schema, SCD Type 2) | 100% |
| 2 | **Nguyễn Hoàng Long** | `B23DCKD039` | Infrastructure and platform setup (Docker, PostgreSQL, ClickHouse) | 100% |
| 3 | **Nghiêm Đình Tâm** | `B23DCKD059` | ETL pipeline development (Watermark, Quarantine) | 100% |
| 4 | **Nguyễn Đình Ước** | `B23DCKD079` | System operational testing and query performance benchmarking | 100% |

---

## 3. Project Direction & Technical Focus

When designing this Project, our team intentionally focused on **the engineering side of building a reliable, fault-tolerant pipeline** combined with **the multidimensional data modeling principles taught in the course**, rather than focusing primarily on extracting business insights from the dataset:

- **Why we prioritize pipeline reliability and fault tolerance:**  
  In practice, moving data into analytical tables is only the first step. The harder part is ensuring that re-running the pipeline always produces the exact same state, never crashes when bad records arrive, never corrupts data when two runs overlap, and never introduces financial discrepancies. To achieve this, we built protective layers throughout the pipeline:
  - **Watermark tracking** so incremental runs extract only newly created or updated records while safely handling long-running source transactions that commit late.
  - **Schema Guard** to validate required columns and cast types safely before loading, preventing unexpected source column or type changes from breaking the entire batch.
  - **Quarantine** to isolate invalid rows (along with the original JSON payload and error reason) for inspection, allowing clean rows in the same batch to proceed normally. If an existing clean record is later updated with invalid data, the warehouse preserves its last known clean version.
  - **Advisory Lock** to prevent overlapping runs, a temporary candidate build area checked by **123 automated validation checks** (covering row counts, foreign keys, SCD history continuity, and zero-error revenue reconciliation) before switching into the serving warehouse, plus recovery support if a run stops mid-publication.
- **Applying multidimensional data modeling:**  
  Data from 11 normalized source tables is modeled as a **Galaxy Schema** with 4 separate fact tables (each keeping its own grain) sharing 7 conformed dimensions, preventing revenue duplication when combining different activities. Learner tier and address history are preserved via **SCD Type 2** and matched at event time using `ASOF JOIN`, while enrollment progress updates are handled cleanly in ClickHouse via `ReplacingMergeTree`.
- **On the analytical questions side:**  
  Because the dataset (~5.72 million rows across 2022–2024) is synthetically generated to test pipeline behavior and large-scale query speed, business insights derived from generated data naturally carry less real-world decision value than real company data. Even so, we did not skip analytics: the Project still answers all **7 analytical queries (`Q1–Q7`) from Chapter 3 of the report**, exports **10 SQL reports (`R01–R10`)**, and provides a **6-page Streamlit Dashboard** to verify model correctness and benchmark ClickHouse against PostgreSQL.

---

## 4. System Architecture & Data Flow

The entire stack runs locally with Docker Compose, combining two databases (**PostgreSQL 16.6** and **ClickHouse 24.8.14.39**), a Python runner container for ETL and testing, and a Streamlit container for the web interface.

| Layer | Location | Main Responsibility |
|---|---|---|
| **Operational Source (OLTP)** | PostgreSQL `learning_oltp.oltp` | Stores 11 normalized 3NF source tables (users, courses, enrollments, payments, lessons, quizzes, etc.) |
| **Quarantine** | PostgreSQL `dwh_staging.quarantine` | Holds rejected records with error codes, reasons, and original JSON payloads |
| **Cleaned Layer (Silver)** | PostgreSQL `dwh_staging.silver` | Holds validated, type-cast, deduplicated source rows ready for transformation |
| **Control State** | PostgreSQL `dwh_staging.staging` | Tracks `etl_watermarks`, run history, pending changes, and table exchange plans |
| **Candidate Build** | ClickHouse `gold_build` | Builds the full dimensional model and runs 123 checks before publishing |
| **Serving Warehouse (Gold)** | ClickHouse `gold` | Stores 4 fact tables, 7 dimension tables, and 2 summary tables for reports and the dashboard |
| **Benchmark Mirror** | PostgreSQL `dwh_staging.benchmark` | Holds an identical copy of the 11 Gold tables for fair query comparisons against ClickHouse |

### End-to-End Data Flow

![Data flow part 1: from OLTP through Watermark filtering to Staging and Quarantine](docs/images/pipeline-flow-1.png)

![Data flow part 2: loading into ClickHouse, passing 100% of checks, and publishing to Gold](docs/images/pipeline-flow-2.png)

---

## 5. Multidimensional Data Modeling (Galaxy Schema & SCD Type 2)

### 5.1. Four Fact Tables and Seven Shared Dimensions

The four core learning activities—enrollments, fee payments, lesson completions, and quiz attempts—occur at different levels of detail. One enrollment has one payment, yet can involve dozens of lessons and multiple quiz attempts. Merging them into a single fact table would multiply payment amounts. Instead, the warehouse keeps **4 independent fact tables** connected through **7 shared dimensions**:

![Mapping from 11 OLTP tables to the Galaxy Schema](docs/images/data-modeling.png)

![Overall Galaxy Schema architecture with 4 facts and 7 conformed dimensions](docs/images/galaxy-schema.png)

| Fact Table (ClickHouse) | One Row Represents | Connected Dimensions | Key Measures |
|---|---|---|---|
| `fact_enrollments` (`ReplacingMergeTree`) | One enrollment (always keeping its latest state) | User, Course, Instructor, Enrolled Date & Completed Date | Completed lesson count, completion flag |
| `fact_payments` (`MergeTree`) | One tuition payment transaction | User, Course, Instructor, Payment Method, Payment Date | Original price, discount, charged amount, refund flag, net revenue |
| `fact_lesson_completions` (`MergeTree`) | One completed lesson | User, Course, Lesson, Completion Date | Study duration in seconds |
| `fact_quiz_attempts` (`MergeTree`) | One quiz submission | User, Course, Quiz, Attempt Date | Attempt number, correct answers, total questions, pass flag (≥70%) |

### 5.2. Combining Facts via Drill-Across

When a report needs revenue alongside enrollment counts per course and month, the query aggregates payments and enrollments separately by `(course_sk, date_sk)` first, then merges their keys and joins them together so amounts are never duplicated:

![Fact-to-Fact Drill Across technique](docs/images/drill-across.png)

### 5.3. Learner History (SCD Type 2) with `ASOF JOIN` and Updates via `ReplacingMergeTree`

- **Tracking learner changes (SCD Type 2):** Over time, a learner may move cities or upgrade from `Free` to `Premium`. `dim_user` keeps each version as a separate row with surrogate key `user_sk` and half-open validity interval `[valid_from, valid_to)` (using `2100-01-01` for the active version). When loading facts into ClickHouse, `ASOF LEFT JOIN` locates the exact learner version active at the moment each event occurred, keeping historical reporting accurate:

![SCD Type 2 and ASOF JOIN by event timestamp](docs/images/scd2-asof-join.png)

- **Updating enrollment progress (`ReplacingMergeTree`):** Enrollments change from in-progress to completed. Instead of expensive single-row updates on a columnar engine, the pipeline inserts the updated row with a newer timestamp into `fact_enrollments` (`ReplacingMergeTree`), and ClickHouse consolidates versions to retain only the latest state:

![Version consolidation and deduplication with ReplacingMergeTree](docs/images/replacing-mergetree.png)

---

## 6. Fault Tolerance & Pipeline Reliability

The pipeline is built defensively so bad source data, concurrent runs, or unexpected interruptions never leave the serving warehouse in an inconsistent state:

1. **Preventing overlapping runs with Advisory Lock (`etl/common.py`):**  
   Each pipeline run acquires an exclusive PostgreSQL lock; any concurrent writer stops safely right away. Analytical queries and the dashboard acquire a shared lock so they never read mid-exchange. If a process terminates unexpectedly, PostgreSQL releases the lock automatically when the connection closes.

   ![PostgreSQL Advisory Lock workflow](docs/images/advisory-lock.png)

2. **Safe incremental loading with Watermark (`etl/watermark.py`):**  
   `staging.etl_watermarks` tracks the last processed timestamp and ID for each table. Subsequent runs pull only records beyond that checkpoint while checking PostgreSQL's active transaction boundary so earlier open transactions that commit late are never skipped when a later transaction commits first.

   ![Handling delayed commits safely with Watermark](docs/images/watermark-delayed-commit.png)

3. **Schema checks and Quarantine isolation (`etl/schema_guard.py`, `etl/validator.py`, `etl/stage.py`):**  
   - Before reading data, the pipeline verifies required columns and types. Missing required columns or incompatible types stop the run safely, while unexpected extra columns are ignored.
   - Rows failing business rules (invalid emails, negative amounts, completion before enrollment, etc.) are routed to `quarantine.quarantine_records` with their raw JSON payload and reason, letting valid rows proceed normally. When the source fixes a rejected row, the next run accepts it and marks the issue resolved.

   ![Quarantine isolation flow for invalid records](docs/images/quarantine-flow.png)

4. **Candidate build, 123 automated checks, and crash recovery (`etl/validate.py`, `etl/load_clickhouse.py`):**  
   New data is assembled in `gold_build` and swapped into `gold` only after passing all **123 checks** (Silver–Gold row counts, uniqueness, no orphan foreign keys, continuous non-overlapping SCD2 intervals, exact zero-VND revenue reconciliation, and full-column content hashes). Before swapping the first table, the exchange plan is persisted in PostgreSQL so an interrupted publication can recover cleanly on retry.

---

## 7. Data Exploration & Analytics (Q1–Q7, 10 Reports R01–R10 & Dashboard)

### 7.1. Seven Analytical Queries Q1–Q7 (Chapter 3 of the Report)

Equivalent SQL queries for both ClickHouse and PostgreSQL live in `benchmark/sql/`:

| ID | Query Name | Technique Verified | What It Answers |
| :---: | :--- | :--- | :--- |
| **Q1** | `Q1_monthly_revenue` | Time rollup aggregation | Monthly payment counts and net revenue (`net_vnd`) across years |
| **Q2** | `Q2_slice_category` | Slicing & Dicing | Q1 2024 net revenue and refunds for `beginner` and `intermediate` courses |
| **Q3** | `Q3_four_dimensions` | 4-Way Star Schema Join | Revenue breakdown by year, course category, instructor expertise, and payment method |
| **Q4** | `Q4_window_running_total` | Window Function | Year-to-date running total of monthly revenue |
| **Q5** | `Q5_cube` | Multi-dimensional `CUBE` | All combinations of Year × Category revenue and transaction counts with subtotals and grand total |
| **Q6** | `Q6_drill_across` | Fact-to-Fact Drill Across | Side-by-side net revenue (`fact_payments`) and enrollments/completions (`fact_enrollments`) per course |
| **Q7** | `Q7_learning_full_scan` | Full Scan + `COUNT(DISTINCT)` | Scans all lesson completions (3.6M rows in the full dataset) for total study hours and distinct learners per category |

### 7.2. Ten Exportable CSV Reports R01–R10 (`analytics/queries.sql`)

Running `cli.py reports` exports all 10 reports with a `manifest.json` containing row counts and SHA-256 checksums: `R01_revenue_rollup`, `R02_completion_rate`, `R03_quiz_performance`, `R04_role_playing_dates`, `R05_historical_city`, `R06_top_courses_rank`, `R07_revenue_enrollment_drill_across`, `R08_slice_dice`, `R09_cube`, and `R10_learning_time`.

### 7.3. Six-Page Streamlit Dashboard (`demo/app.py`)

Available at `http://localhost:8501`, covering *Overview*, *Finance*, *Learning*, *Quizzes*, *Markets*, and *Quality & operations* with date/category filters, prior-period comparisons, quiz search, safe CSV export, and quarantine/pipeline status views.

![Revenue and enrollment overview on the Streamlit Dashboard](docs/images/dashboard-overview.jpg)

![Quiz performance and search on the Streamlit Dashboard](docs/images/dashboard-quizzes.jpg)

---

## 8. Pipeline Experiments & Performance Benchmark (ClickHouse vs PostgreSQL)

### 8.1. Three-Batch Pipeline Verification (Chapter 3)

- **Baseline setup (~5.72M source rows) and Watermarks:** After the full load, `staging.etl_watermarks` stores the latest timestamp and ID across all 11 source tables:

  ![etl_watermarks state after Full Load](docs/images/exp-watermarks.png)

- **Batch 1 & Batch 2 (Incremental load and deduplication):** Batch 1 inserts 100 valid rows per table; Batch 2 adds 50 new quiz attempts plus 50 duplicate IDs with updated scores and 50 refunded payments. Querying `fact_quiz_attempts FINAL` increases by exactly 50 rows (from `1,000,100` to `1,000,150`) with zero duplicates:

  ![Batch 2 deduplication result in ClickHouse Gold](docs/images/exp-batch2-dedup.png)

- **Batch 3 (Injecting bad records to test Quarantine):** Injects 50 clean learners, 5 learners with intentionally malformed emails, and 50 clean quiz attempts. The pipeline finishes without crashing, captures all 5 invalid rows in `quarantine.quarantine_records`, and lets 0 invalid rows leak into `gold.dim_user`:

  ![5 invalid learner records captured in quarantine.quarantine_records](docs/images/exp-batch3-quarantine.png)

### 8.2. Q1–Q7 Output & Large-Scale Benchmark Results

Sample ClickHouse outputs for **Q5 (`CUBE`)** and **Q7 (3.6M-row lesson completion scan)**:

![ClickHouse result for Q5 CUBE](docs/images/exp-q5-cube.png)

![ClickHouse result for Q7 full table scan](docs/images/exp-q7-scan.png)

Median execution times on the full synthetic dataset (~5.72–5.76M source rows, 5 measured runs after 2 warm-ups across identical 11-table Gold copies with 100% matching SHA-256 checksums; see [docs/verification/benchmark.md](docs/verification/benchmark.md)):

| Query | PostgreSQL (ms) | ClickHouse (ms) | ClickHouse Speedup |
|---|---:|---:|---:|
| `Q1_monthly_revenue` | 56.712 | 15.321 | **3.702x** |
| `Q2_slice_category` | 12.355 | 9.926 | **1.245x** |
| `Q3_four_dimensions` | 141.474 | 56.871 | **2.488x** |
| `Q4_window_running_total` | 57.772 | 15.503 | **3.726x** |
| `Q5_cube` | 281.256 | 24.086 | **11.677x** |
| `Q6_drill_across` | 80.165 | 18.045 | **4.442x** |
| `Q7_learning_full_scan` | 7111.603 | 223.077 | **31.88x** |

![Median query latency comparison for Q1 to Q6](docs/images/bench-q1-q6.png)

![Median query latency comparison for Q7 full scan](docs/images/bench-q7.png)

![PostgreSQL-to-ClickHouse speedup ratio](docs/images/bench-speedup.png)

> **Measurement note:** Timings were collected on a single Docker host (PostgreSQL 2 GiB RAM limit, ClickHouse 3 GiB RAM limit, no OS cache flush). See [docs/benchmark.md](docs/benchmark.md) and [docs/verification/README.md](docs/verification/README.md) for methodology details and the distinction between the historical full-scale run and the small-fixture (`5,000` enrollments) upgrade verification.

---

## 9. Installation and Usage

### Prerequisites
- Linux, macOS, or Windows (WSL2 / Docker Desktop with Linux containers).
- **Docker Engine** and **Docker Compose v2** (`docker compose`).
- No local PostgreSQL or ClickHouse installation is required. (Host Python 3 is only needed if running `scripts/verify.py`.)

### 9.1. Full-Scale Local Run (~5.72M source rows)

Run from the repository root:

```sh
# 1. (Optional) Copy .env.example to .env to customize ports, passwords, or resource limits
cp .env.example .env

# 2. Start PostgreSQL and ClickHouse
docker compose up -d --wait postgres clickhouse

# 3. Build runner and dashboard images
docker compose build runner dashboard

# 4. Initialize schemas, generate 500,000 enrollments (5,722,103 source rows),
#    run full ETL, verify 123 checks, export 10 CSV reports, and benchmark PG vs CH
docker compose run --rm runner python cli.py all

# 5. Start the Streamlit Dashboard at http://localhost:8501
docker compose --profile demo up -d --wait dashboard
```

### 9.2. Quick Small-Fixture Run (Recommended for fast evaluation)

On a fresh environment with empty volumes, run this **instead of** the default `cli.py all`:

```sh
docker compose up -d --wait postgres clickhouse
docker compose build runner dashboard
docker compose run --rm -e DW_MIN_SOURCE_ROWS=0 runner python cli.py all --enrollments 5000 --runs 3
docker compose --profile demo up -d --wait dashboard
```

> If you run `pipeline` again later on this small fixture, set `DW_MIN_SOURCE_ROWS=0` in `.env` (the default `5000000` guard protects full-scale runs).

### 9.3. Incremental Updates, Fault Testing & Diagnostics

```sh
# Option A: Automatically generate synthetic incremental changes (inserts/updates/deletes)
docker compose run --rm runner python -m demo.seed_incremental

# Option B: Load the 3 Chapter 3 CSV batches (Batch 1: clean, Batch 2: duplicates, Batch 3: invalid emails)
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 1
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 2
docker compose run --rm runner python demo/load_dataset_to_oltp.py --batch 3

# Run incremental ETL to ClickHouse Gold
docker compose run --rm runner python cli.py pipeline --mode incremental

# Inspect connectivity, role boundaries, publication state, and open quarantine items
docker compose run --rm runner python cli.py doctor

# Export the 10 CSV reports (R01–R10) to artifacts/reports/
docker compose run --rm runner python cli.py reports

# Re-run the 7-query benchmark between PostgreSQL and ClickHouse
docker compose run --rm runner python cli.py benchmark --runs 5 --warmups 2
```

### 9.4. Automated Verification & Testing

1. **Isolated 12-step End-to-End Docker verification** (allocates free ports, starts from fresh volumes, runs `cli.py all --enrollments 5000 --runs 3`, unit & integration tests, 14 dashboard unit checks, failure/recovery scenarios, 15 live UI/Silver checks, and `doctor`, then stops its own containers):
   ```sh
   python3 scripts/verify.py
   ```
   *(On Windows PowerShell, use `scripts/verify.ps1`.)*

2. **Code style (Ruff) and 69 offline unit tests:**
   ```sh
   python -m pip install -r requirements.lock.txt -r demo/requirements.lock.txt -r requirements-dev.txt
   python scripts/check.py --fail-on-skip
   ```

3. **Stop containers while keeping database volumes:**
   ```sh
   docker compose --profile demo stop
   ```

### 9.5. Connecting Directly to PostgreSQL & ClickHouse to Explore Queries

While `postgres` and `clickhouse` are running, you can inspect tables and execute SQL queries directly inside either engine:

#### A. Accessing PostgreSQL (`psql` inside the container)

```sh
# 1. Connect to the operational source database (learning_oltp)
docker compose exec -it postgres psql -U learning -d learning_oltp
```
Sample commands inside `learning_oltp`:
```sql
\dt oltp.*                                           -- List the 11 OLTP tables
SELECT count(*) FROM oltp.enrollments;               -- Count enrollments
SELECT count(*) FROM oltp.lesson_completions;        -- Count lesson completions
\q                                                   -- Exit psql
```

```sh
# 2. Connect to the staging database (dwh_staging: staging, silver, quarantine)
docker compose exec -it postgres psql -U learning_stage -d dwh_staging
```
Sample commands inside `dwh_staging`:
```sql
\dt staging.*                                        -- List control & watermark tables
\dt silver.*                                         -- List the 11 cleaned Silver tables
SELECT table_name, last_processed_time, last_processed_id
FROM staging.etl_watermarks ORDER BY table_name;     -- Inspect Watermark checkpoints
SELECT table_name, source_id, error_code, rejection_reason
FROM quarantine.quarantine_records LIMIT 10;         -- Inspect quarantined records
\q
```

#### B. Accessing ClickHouse Gold (`clickhouse-client` & Web UI)

- **Web UI (ClickHouse Play):** Open **`http://localhost:58123/play`** in your browser (host port `58123` maps to container port `8123`; sign in with user `learning`, password `local_learning_demo`).
- **Interactive CLI inside the container:**
```sh
docker compose exec -it clickhouse clickhouse-client -u learning --password local_learning_demo -d gold
```
Sample queries to explore ClickHouse (`gold`):
```sql
SHOW TABLES;                                         -- List 4 facts, 7 dimensions, and summary tables

-- Inspect SCD Type 2 history for learner user_id = 5 (city change)
SELECT user_sk, user_id, city, valid_from, valid_to, is_current
FROM dim_user WHERE user_id = 5 ORDER BY valid_from;

-- Run Q1: Monthly net revenue
SELECT d.year, d.month, count(*) AS payments, sum(f.net_vnd) AS net_vnd
FROM fact_payments f JOIN dim_date d ON f.date_sk = d.date_sk
GROUP BY d.year, d.month ORDER BY d.year, d.month;

-- Run Q5: Multi-dimensional CUBE by Year × Category
SELECT d.year, CAST(c.category AS String) AS category, sum(f.net_vnd) AS net_vnd, count(*) AS transactions
FROM fact_payments f
JOIN dim_date d ON f.date_sk = d.date_sk
JOIN dim_course c ON f.course_sk = c.course_sk
GROUP BY CUBE(d.year, CAST(c.category AS String))
ORDER BY d.year, category;

-- Run Q7: Full lesson scan & distinct learner count
SELECT c.category, count(*) AS completed_lessons,
       round(sum(f.time_spent_seconds) / 3600.0, 1) AS total_study_hours,
       count(DISTINCT u.user_id) AS distinct_learners
FROM fact_lesson_completions f
JOIN dim_course c ON f.course_sk = c.course_sk
JOIN dim_user u ON f.user_sk = u.user_sk
GROUP BY c.category ORDER BY c.category;

exit;
```

---

## 10. Source Code Structure

```text
.
├── cli.py                       # Unified CLI entry point: setup, generate, pipeline, validate, reports, benchmark, doctor, all
├── docker-compose.yml           # Compose services: postgres, clickhouse, runner, dashboard
├── Dockerfile                   # Multi-stage Python 3.12 image for runner and dashboard
├── .env.example                 # Sample environment variables (loopback ports, demo passwords, RAM/CPU limits)
├── pyproject.toml               # Ruff lint/format configuration
├── requirements.txt             # Python dependencies for ETL & Benchmark
├── requirements.lock.txt        # Pinned dependencies for runner
├── requirements-dev.txt         # Static check tools (ruff)
├── SECURITY.md                  # Local deployment security boundaries
├── .github/workflows/smoke.yml  # GitHub Actions CI workflow (static checks + isolated Docker smoke)
├── .streamlit/config.toml       # Streamlit theme & server configuration
│
├── oltp/                        # Operational source (PostgreSQL learning_oltp)
│   ├── schema.sql               # DDL for 11 normalized 3NF tables in schema oltp
│   ├── change_journal.sql       # Triggers recording source modifications
│   └── generate_data.py         # Synthetic data generator (default: 500,000 enrollments / 5.72M rows)
│
├── etl/                         # ETL pipeline & quality assurance modules
│   ├── config.py                # Environment configuration and validation thresholds
│   ├── common.py                # DB connections, Advisory Lock, atomic manifest writes
│   ├── bootstrap.py             # Database, role, trigger, and schema initialization
│   ├── schema_guard.py          # Column contract enforcement and safe type casting
│   ├── validator.py             # Row-level business rule checks
│   ├── watermark.py             # Watermark checkpoint tracking for incremental extraction
│   ├── extract.py               # Batched extraction from OLTP
│   ├── stage.py                 # Silver loading and Quarantine routing for invalid rows
│   ├── transform_gold.py        # Silver-to-Gold transformation (SCD2, ASOF JOIN, ReplacingMergeTree)
│   ├── load_clickhouse.py       # Candidate gold_build load and recoverable swap to gold
│   ├── validate.py              # 123 automated fail-closed quality checks
│   ├── integrity.py             # Table UUID and full-column content fingerprint checks
│   ├── pipeline.py              # Full / Incremental orchestration and crash recovery
│   └── doctor.py                # System health diagnostics
│
├── dw/ddl/                      # SQL DDL for Staging, Control, and Gold layers
│   ├── staging_schema.sql       # DDL for staging, silver, and quarantine schemas
│   ├── control_schema.sql       # Run history, pending changes, tombstones, and publication plan
│   ├── gold_schema.sql          # DDL for 7 dimensions and 4 fact tables in ClickHouse
│   ├── load_gold.sql            # Silver-to-Gold SQL mappings
│   ├── materialized_views.sql   # Summary tables and materialized views in ClickHouse
│   └── aggregate_feeds.sql      # Aggregate feed management during table exchange
│
├── analytics/                   # Analytical reporting
│   ├── queries.sql              # 10 analytical SQL reports (R01–R10)
│   └── reports.py               # Exports complete CSV sets with manifest and SHA-256 hashes
│
├── benchmark/                   # ClickHouse vs PostgreSQL benchmark suite
│   ├── postgres_schema.sql      # PostgreSQL mirror schema for the 11 Gold tables
│   ├── queries.py               # Query runner and multiset parity verification
│   ├── run_benchmark.py         # Alternating Q1–Q7 runs and full-table SHA-256 parity checks
│   ├── evidence.py              # Immutable benchmark bundle publisher (JSON/CSV/Markdown)
│   └── sql/                     # 14 equivalent SQL files for Q1–Q7 on PostgreSQL and ClickHouse
│
├── demo/                        # Streamlit Dashboard and demo data loaders
│   ├── app.py                   # 6-page Streamlit analytics & operations application
│   ├── data.py                  # Shared-lock Gold queries for the dashboard
│   ├── charts.py                # Chart builders
│   ├── presentation.py          # Number/VND formatting and safe CSV export helpers
│   ├── styles.css               # Dashboard CSS styling
│   ├── requirements*.txt        # Python dependencies for dashboard container
│   ├── seed_incremental.py      # Synthetic incremental mutation generator
│   ├── generate_csv_datasets.py # Generator for the 3 sample CSV batches under data/
│   └── load_dataset_to_oltp.py  # Loader for data/batch_1..3 CSV files into OLTP
│
├── data/                        # 3 sample CSV batches (batch_1, batch_2, batch_3) for Chapter 3 tests
├── docker/                      # PostgreSQL init script and ClickHouse resource configuration
│
├── scripts/                     # Automated check and verification scripts
│   ├── check.py                 # Runs Ruff lint/format and unittest suites
│   ├── verify.py                # Runs the isolated 12-step Docker verification workflow
│   └── verify.ps1               # Windows PowerShell wrapper for verify.py
│
├── tests/                       # Automated test suites
│   ├── test_*.py                # Unit tests across CLI, config, domains, schema guard, pipeline, reliability, evidence, dashboard
│   ├── scenarios.py             # Fault-injection scenarios (interrupted publish, schema drift, deletes, late commits)
│   ├── dashboard_check.py       # Live 6-page dashboard checks and Silver reconciliation
│   └── check_cube_parity.py     # ClickHouse vs PostgreSQL CUBE output parity check
│
└── docs/                        # Architecture docs, experiment guides, images, and verification evidence
    ├── architecture.md          # Layered architecture and boundaries
    ├── mapping.md               # OLTP-to-Gold column mapping
    ├── data_dictionary.md       # Full data dictionary
    ├── data_contract.md         # Data contracts and schema drift protection
    ├── data_lineage.md          # End-to-end data lineage
    ├── data_quality.md          # Quality rules and Quarantine specification
    ├── data_catalog.md          # Data catalog
    ├── oltp_schema.md           # Detailed OLTP 11-table reference
    ├── quy_trinh_mo_hinh_hoa_silver_sang_gold.md # Step-by-step Silver-to-Gold diagrams
    ├── kiem_thu_chiu_loi_va_tang_dan.md          # Guide for the 3-batch CSV tests
    ├── huong_dan_thuc_thi_chuong_3.md            # Chapter 3 direct DB verification guide
    ├── commands_chuong_3.md                      # Chapter 3 copy-paste commands playbook
    ├── benchmark.md             # Benchmark methodology and limitations
    ├── operations.md            # Operational guidelines
    ├── runbook.md               # Incident handling and recovery runbook
    ├── images/                  # Architecture diagrams, experiment outputs, and dashboard screenshots
    └── verification/            # Saved verification receipts and benchmark evidence
```
