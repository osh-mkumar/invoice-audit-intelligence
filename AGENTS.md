# AGENTS.md — AI Working Instructions

## Project Identity
**Invoice Audit Intelligence** is an automated B2B invoice reconciliation, deterministic audit engine, and financial exposure detection platform. It combines a deterministic Python audit engine (`audit/`), a FastAPI REST backend (`backend/`), a SQLAlchemy 2.x + Alembic persistence layer (`backend/models.py`, `alembic/`), and a Next.js 16 + TypeScript + Tailwind CSS v4 frontend (`frontend/`).

> **Mandatory First Step:** Before making any significant changes, read [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) to understand the full system architecture, database schema, API contracts, and current milestone status.

---

## 1. Understanding the Codebase Before Making Changes
1. **Locate before reading:** Use search tools (`rg`, `grep`, or PowerShell `Select-String`) to find relevant symbols, endpoints, or components before opening files.
2. **Trace end-to-end flows:** When modifying an audit check, schema, or UI component, trace the data flow across:
   - `audit/checks.py` / `audit/engine.py` (core deterministic logic)
   - `backend/schemas.py` & `backend/audit_service.py` (API validation & orchestration)
   - `backend/main.py` (FastAPI routes)
   - `frontend/app/api/*` (Next.js proxy routes)
   - `frontend/types/audit.ts` & `frontend/components/*` (UI types & rendering)
3. **Check `frontend/AGENTS.md`:** Next.js 16 has breaking changes compared to older Next.js versions. Follow the notice in `frontend/AGENTS.md` (and do not remove its `<!-- BEGIN:nextjs-agent-rules -->` block).

---

## 2. Coding Standards & Naming Conventions

### Python (`audit/`, `backend/`, `tests/`)
- **Style:** PEP 8, 4-space indentation, type hints on all new functions and Pydantic/SQLAlchemy models.
- **Naming:** `snake_case` for functions, variables, modules, and database columns; `PascalCase` for classes (Pydantic models, SQLAlchemy models); `UPPER_SNAKE_CASE` for module-level constants (e.g., `DATA_DIR`, `DATABASE_URL`).
- **Financial Precision:** Use Python `Decimal` (`Numeric(precision=14, scale=2, asdecimal=True)` in SQLAlchemy) for persistent monetary values. Avoid introducing floating-point drift in financial calculations.
- **Docstrings:** Provide concise docstrings for new functions, classes, and API endpoints.

### TypeScript / React (`frontend/`)
- **Style:** Strict TypeScript (`tsconfig.json`), 2-space indentation, functional React components with hooks.
- **Naming:** `PascalCase` for component filenames and component names (e.g., `InvoiceDetailModal.tsx`), `camelCase` for variables/functions/props, `kebab-case` for Next.js API route folders (e.g., `api/audit-results/`, `api/reference-data/`).
- **UI & Styling:** Use Tailwind CSS v4 utility classes (`globals.css`), `lucide-react` for icons, and `recharts` for charts.

---

## 3. Existing Architectural Patterns
- **Deterministic Audit Engine:** All 6 audit checks in `audit/checks.py` must remain 100% deterministic (rule-based, no LLM/heuristic guesswork).
- **Graceful Check Coverage:** In `backend/audit_service.py`, if a vendor has no rate card in `rate_card`, skip `check_rate_card_violations` and `check_mystery_surcharges` for that vendor and record it in `checks_skipped` rather than falsely flagging uncontracted items.
- **Exposure Distinction:** Maintain the separation between:
  - `confirmed_recoverable_overcharges` (calculation errors, rate card violations, subtotal mismatches, duplicate invoices)
  - `potential_financial_exposure` (GST mismatches, mystery surcharges)
- **Demo vs. Custom Separation:** Never mix user-submitted custom audit results into the precomputed 508-invoice demo dataset (`output/audit_results.json` / `frontend/public/audit_results.json`).
- **Next.js API Proxy Pattern:** Frontend components call Next.js Route Handlers (`/api/audit`, `/api/reference-data`, `/api/audit-results`), which proxy to the FastAPI backend (`BACKEND_API_URL` / `NEXT_PUBLIC_API_URL`, defaulting to `http://127.0.0.1:8000`) or fall back to local files when appropriate.

---

## 4. File & Folder Organization Rules
- `audit/` — Pure Python audit rules, engine, data loader, and independent verification (`verify.py`). Keep free of web framework dependencies.
- `backend/` — FastAPI app, Pydantic schemas, SQLAlchemy models, database session setup, and audit orchestration service.
- `alembic/` — Database migration scripts only.
- `data/` — Static benchmark JSON datasets (`finance_invoices.json`, `finance_rate_card.json`, `finance_gst_reference.json`). Do not modify benchmark data.
- `frontend/app/` — Next.js App Router pages and API route handlers.
- `frontend/components/` — Reusable React UI components.
- `frontend/types/` — Shared TypeScript interfaces (`audit.ts`).
- `frontend/public/templates/` — Sample JSON/CSV templates for batch upload.
- `tests/` — Pytest unit, integration, database, and full-dataset regression tests.

---

## 5. Dependencies & Package Management
- **Python:** Manage dependencies in `requirements.txt` (production) and `requirements-dev.txt` (dev/test).
- **Frontend:** Manage dependencies in `frontend/package.json` using `npm`.
- **No Unnecessary Dependencies:** Do not add new libraries when existing standard library, FastAPI, Pydantic, SQLAlchemy, or Tailwind/Lucide capabilities suffice.

---

## 6. API Integration & Database Modification Rules
- **Pydantic Validation:** All FastAPI request/response payloads must be typed with Pydantic v2 models in `backend/schemas.py`.
- **Database Schema Changes:**
  - Modify models in `backend/models.py` using SQLAlchemy 2.x `Mapped` / `mapped_column` syntax.
  - Generate an Alembic migration (`alembic revision --autogenerate -m "..."`) for any schema change; never alter tables manually.
  - Use `Numeric(14, 2)` for monetary columns and `String(36)` UUIDs for primary keys.
  - Keep `alembic/env.py` and `backend/database.py` compatible with both PostgreSQL (`psycopg` v3) and SQLite (used in `tests/test_database.py`).

---

## 7. Error Handling & Validation
- FastAPI uses a custom `RequestValidationError` handler in `backend/main.py` returning HTTP `422` with structured `error`, `message`, and `details` fields. Preserve this contract.
- Next.js API routes (`/api/audit`) must return HTTP `503` with a clear message when the Python FastAPI backend is unreachable.
- Never silently swallow exceptions in backend business logic.

---

## 8. Security Considerations
- **Never commit or expose secrets:** Do not hardcode database credentials, API keys, or tokens. Use environment variables (`DATABASE_URL`, `BACKEND_API_URL`, `NEXT_PUBLIC_API_URL`).
- **Input Validation:** Rely on Pydantic field constraints (`gt=0`, `ge=0`, `min_length=1`) and SQLAlchemy parameterized queries.
- **CORS:** Currently configured with `allow_origins=["*"]` in `backend/main.py` for local development; restrict this if deploying the backend to a public production environment.

---

## 9. Testing, Debugging & Verification Requirements
Before concluding any code change, run the relevant verification suite:
1. **Python Test Suite:**
   ```powershell
   python -m pytest -v
   ```
2. **Independent Decimal Verification** (when touching `audit/`):
   ```powershell
   python -X utf8 audit/verify.py
   ```
3. **Frontend Production Build** (when touching `frontend/`):
   ```powershell
   cd frontend
   npm run build
   ```
4. **CI Parity:** Ensure changes pass both jobs defined in `.github/workflows/ci.yml` (`python-tests` and `frontend-build`).

---

## 10. Scope, Refactoring & Documentation Rules
- **No Duplicate Code:** Reuse existing helpers in `audit/checks.py`, `backend/audit_service.py`, and `frontend/lib/utils.ts`.
- **Do Not Break Existing Functionality:** Do not modify unrelated files, benchmark data (`data/`), or passing regression assertions (`tests/test_full_audit.py`) unless explicitly requested.
- **Keep Documentation Updated:** Whenever you add/modify endpoints, database models, environment variables, or features, update `PROJECT_CONTEXT.md` (and `README.md` if user-facing) to stay in sync.
- **Git Conventions:** Keep commits focused and descriptive. Do not commit `.env` files, `venv/`, `node_modules/`, or `.next/`.

