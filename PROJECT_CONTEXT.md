# PROJECT_CONTEXT.md — Complete Project Knowledge Base

## A. Project Overview
- **Project Name:** Invoice Audit Intelligence
- **Problem Statement:** B2B organizations face financial leakage from vendor billing errors, uncontracted surcharges, rate card violations, incorrect GST tax rates, subtotal miscalculations, and duplicate invoice submissions. Manual auditing at scale is slow and error-prone.
- **Purpose & Objectives:** Provide an automated, deterministic financial audit and reconciliation platform that detects billing discrepancies with zero floating-point/heuristic ambiguity and presents itemized evidence in an interactive finance dashboard.
- **Target Users:** Finance teams, accounts payable (AP) auditors, procurement/vendor managers, and technical evaluators.
- **Core Functionality:**
  1. **Demo Audit Mode:** Interactive exploration of a precomputed 508-invoice benchmark dataset (Mosaic Fellowship 2026 dataset) showing ₹17,560,098.94 in potential financial exposure across 65 flagged invoices.
  2. **Interactive Auditing Mode:** On-demand auditing of user-submitted invoices (via manual web form or JSON/CSV batch upload) against default or custom vendor rate cards and statutory GST schedules.
- **Expected Outcomes:** Accurate, reproducible identification of overcharges, clear separation between confirmed recoverable overcharges and potential financial exposure, and (in active development) persistent audit history and human review workflows.

---

## B. Technology Stack
- **Languages:** Python 3.10+ (CI uses 3.11), TypeScript 5
- **Frontend:** Next.js 16.3.8 (App Router, Turbopack), React 19.2.8, Tailwind CSS v4, Recharts 3.10.1, Lucide React 1.51.0
- **Backend:** FastAPI (>=0.110.0), Uvicorn (>=0.28.0), Pydantic v2 (>=2.6.0)
- **Database & ORM:** SQLAlchemy 2.x (>=2.0.0), Alembic (>=1.13.0), `psycopg[binary]` (>=3.1.0) for PostgreSQL; SQLite supported for testing
- **Testing & CI:** Pytest (>=7.0.0), `httpx` (>=0.27.0), GitHub Actions (`.github/workflows/ci.yml`)
- **Deployment:** Frontend deployed on Vercel (`https://invoice-audit-intelligence.vercel.app/`); backend runs locally via Uvicorn

---

## C. Project Structure
```text
Invoice Audit Intelligence/
├── .github/workflows/ci.yml       # CI: pytest + Next.js production build
├── alembic/                       # Alembic migrations
│   ├── env.py                     # Migration environment config
│   └── versions/
│       └── b48512491a20_create_audit_persistence_schema.py
├── alembic.ini                    # Alembic settings (default postgresql URL)
├── audit/                         # Core deterministic Python audit engine
│   ├── checks.py                  # 6 deterministic audit check functions
│   ├── engine.py                  # Aggregates checks & overlap analysis
│   ├── generate_results.py        # Generates output/audit_results.json
│   ├── loader.py                  # Baseline data loader & CLI report
│   └── verify.py                  # Independent Decimal verification script
├── backend/                       # FastAPI REST API & persistence layer
│   ├── __init__.py
│   ├── audit_service.py           # Audit orchestration, reference merging, enrichment
│   ├── database.py                # SQLAlchemy engine, SessionLocal, get_db()
│   ├── main.py                    # FastAPI app, CORS, exception handler, routes
│   ├── models.py                  # SQLAlchemy 2.x ORM models
│   └── schemas.py                 # Pydantic v2 request/response schemas
├── data/                          # Static benchmark JSON datasets
│   ├── finance_invoices.json      # 508 benchmark invoices
│   ├── finance_rate_card.json     # Contracted vendor rate cards
│   └── finance_gst_reference.json # Statutory GST rates by HSN/SAC code
├── frontend/                      # Next.js 16 TypeScript application
│   ├── AGENTS.md                  # Next.js 16 agent rules
│   ├── app/
│   │   ├── api/
│   │   │   ├── audit/route.ts             # Proxies POST to FastAPI /api/audit
│   │   │   ├── audit-results/route.ts     # Serves output/ or public/audit_results.json
│   │   │   └── reference-data/route.ts    # Proxies FastAPI or falls back to data/*.json
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx               # Main dashboard & mode/tab state
│   ├── components/                # 18 React UI components (tables, charts, modals, forms)
│   ├── lib/utils.ts               # Formatting & utility helpers
│   ├── public/
│   │   ├── audit_results.json     # Static copy of demo results for Vercel
│   │   └── templates/             # sample_invoices.json, sample_invoices.csv, sample_custom_references.json
│   └── types/audit.ts             # TypeScript interfaces matching backend schemas
├── output/audit_results.json      # Generated precomputed demo audit output
├── tests/                         # Pytest suite
│   ├── test_api.py                # FastAPI endpoint tests
│   ├── test_checks.py             # Unit tests for 6 checks
│   ├── test_database.py           # SQLAlchemy model & Alembic migration tests
│   └── test_full_audit.py         # 508-invoice regression tests
├── requirements.txt               # Production Python dependencies
├── requirements-dev.txt           # Dev & test Python dependencies
├── AGENTS.md                      # AI working instructions
├── PROJECT_CONTEXT.md             # This knowledge base
└── README.md                      # Project overview & setup guide
```

---

## D. System Architecture
- **Frontend Architecture:** Single-page App Router application (`frontend/app/page.tsx`) managing `demoData`, `customData`, `referenceData`, `auditMode` (`'demo' | 'custom'`), and `activeTab` (`'overview' | 'invoices' | 'issues' | 'summary' | 'new-audit'`).
- **Frontend-to-Backend Communication:**
  - `GET /api/audit-results` reads `../output/audit_results.json` (fallback `public/audit_results.json`) for Demo Mode.
  - `GET /api/reference-data` proxies to FastAPI `GET /api/reference-data`, falling back to `../data/finance_rate_card.json` and `../data/finance_gst_reference.json` if the backend is offline.
  - `POST /api/audit` proxies to FastAPI `POST /api/audit`; returns `503` if FastAPI is unreachable.
- **Backend Architecture:** Stateless FastAPI service (`backend/main.py`) delegating to `backend/audit_service.py`, which loads/merges reference data, partitions invoices by rate card availability, runs the 6 checks from `audit/checks.py`, enriches issues with invoice metadata, and computes `ExposureDistinction`.
- **Database Architecture:** SQLAlchemy 2.x relational schema (`backend/models.py`) with Alembic migrations (`alembic/`). Currently defined and tested in isolation (`tests/test_database.py`), not yet wired into `POST /api/audit`.

---

## E. Features and Functionality
1. **Six Deterministic Audit Checks (`audit/checks.py`):**
   - `check_calculation_errors`: Flags line items where `billed_amount > round(quantity * unit_price, 2)`.
   - `check_rate_card_violations`: Flags contracted items where `invoice_unit_price > contracted_price`.
   - `check_gst_mismatches`: Compares line-item `gst_rate` against `gst_reference` by `hsn_code`.
   - `check_mystery_surcharges`: Flags uncontracted line items for vendors that have an active rate card.
   - `check_subtotal_mismatches`: Compares sum of line-item amounts against stated `subtotal`.
   - `check_duplicate_invoices`: Detects duplicate submissions via normalized content fingerprint.
2. **Interactive Dashboard:** KPI cards, category breakdown, Recharts overcharge visualization, filterable invoice table, categorized issues list, and `InvoiceDetailModal` for itemized evidence.
3. **Custom Audit Submission (`NewAuditView`):** Supports `ManualEntryForm` (multi-line invoice entry with vendor autocomplete), `FileUploadTab` (JSON/CSV batch upload with downloadable templates), and `CustomReferenceModal` (ad-hoc vendor rate cards and GST schedules).
4. **Authentication & Authorization:** None implemented.

---

## F. Database and APIs

### Database Schema (`backend/models.py`)
- `audit_runs` (`AuditRun`): `id` (UUID), `created_at`, `source` (`manual|json|csv`), `total_invoices`, `flagged_invoices`, `clean_invoices`, `potential_financial_exposure` (`Numeric(14,2)`), `reference_data_snapshot` (`JSON`).
- `invoices` (`Invoice`): `id` (UUID), `audit_run_id` (FK), `invoice_number`, `vendor_name`, `invoice_date`, `subtotal`, `gst_amount`, `total`, `payment_terms`, `vendor_type`, `raw_data` (`JSON`).
- `audit_findings` (`AuditFinding`): `id` (UUID), `audit_run_id` (FK), `invoice_id` (FK), `finding_category`, `description`, `evidence` (`JSON`), `potential_financial_exposure` (`Numeric(14,2)`), `review_status` (`Pending|Approved|Confirmed Discrepancy`).
- `finding_reviews` (`FindingReview`): `id` (UUID), `finding_id` (FK), `decision`, `review_notes`, `reviewed_at`, `previous_status`.
- `vendor_references` (`VendorReference`): `id` (UUID), `vendor_name`, `service_description`, `contracted_unit_price` (`Numeric(14,2)`), `hsn_code`, `source_justification`, `created_at`, `updated_at` (unique on `vendor_name, service_description`).

### FastAPI Endpoints (`backend/main.py`)
- `GET /api/health` — Returns service health, engine type, and version.
- `GET /api/reference-data` — Returns `{ vendors, rate_cards, gst_reference }`.
- `POST /api/audit` — Accepts `AuditRequest` (`invoices`, `custom_rate_card`, `custom_gst_reference`, `use_default_reference_data`) and returns `AuditResponse`.

---

## G. Setup and Execution
- **Prerequisites:** Python 3.10+, Node.js 18+ (CI uses 20), npm, Git.
- **Environment Variables:**
  - `DATABASE_URL` (Backend/Alembic; defaults to `postgresql://postgres:postgres@localhost:5432/invoice_audit`)
  - `BACKEND_API_URL` / `NEXT_PUBLIC_API_URL` (Frontend API proxy; defaults to `http://127.0.0.1:8000`)
- **Backend Run:**
  ```powershell
  pip install -r requirements-dev.txt
  python -m uvicorn backend.main:app --reload --port 8000
  ```
- **Frontend Run:**
  ```powershell
  cd frontend
  npm install
  npm run dev
  ```
- **Testing & Verification:**
  - `python -m pytest -v`
  - `python -X utf8 audit/verify.py`
  - `cd frontend && npm run build`

---

## H. Current Development Status
- **Fully Implemented:**
  - Deterministic 6-check audit engine (`audit/`) and independent `Decimal` verification (`audit/verify.py`).
  - FastAPI REST API (`GET /api/health`, `GET /api/reference-data`, `POST /api/audit`) with Pydantic v2 validation.
  - Next.js 16 dashboard, Demo Mode (508 invoices), Manual Entry, JSON/CSV upload, Custom Reference modal, and Evidence modal.
  - SQLAlchemy 2.x models and initial Alembic migration (`b48512491a20`).
- **Partially Implemented / In Progress:**
  - Database persistence: Schema and tests exist, but `POST /api/audit` still executes in-memory without saving `AuditRun`/`Invoice`/`AuditFinding` records.
- **Not Yet Implemented (Planned Milestones):**
  - End-to-end database persistence for custom audits (Milestone 2).
  - Persistent Audit History sidebar & reopen workflow (Milestone 3).
  - Human review status decisions (`Pending`, `Approved`, `Confirmed Discrepancy`) with `FindingReview` logs (Milestone 4).
  - Persistent vendor rate card updates and re-audit versioning (Milestone 5).

---

## I. Important Development Decisions
- **Deterministic Rules Over AI/Heuristics:** All discrepancy detection is strictly rule-based for auditability and exact cent-level reproducibility.
- **No False-Positive Mystery Surcharges:** Vendors without a rate card are skipped for rate-card and mystery-surcharge checks (`checks_skipped`) rather than flagging all their items.
- **Vercel Static Demo vs. Local Backend:** The Vercel deployment serves static demo results; custom interactive audits require the local FastAPI backend.
- **SQLite Test Compatibility:** `backend/database.py` and `alembic/versions/b48512491a20_create_audit_persistence_schema.py` use `check_same_thread=False` and `batch_alter_table` so tests run cleanly on SQLite without requiring a live PostgreSQL server.

