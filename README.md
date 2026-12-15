# Lumina — AI Research & Knowledge Assistant

Lumina is a personal research workspace where you can upload academic PDFs and DOCX files, organize materials and take notes, and ask questions about your papers backed by verifiable, page-level source citations.

> **Brand note:** The product UI and API are branded **Lumina**. Earlier planning documents and default database names use the original working name "ResearchOS".

---

## What works today

| Capability | Status | Notes |
| --- | --- | --- |
| Account auth & sessions | Verified | Register, login, logout, `/me` with Argon2id hashes, HttpOnly `SameSite=Lax` cookies, CSRF `Origin` checks, rate limits, and server-side `is_active` enforcement. |
| PDF & DOCX upload + extraction | Verified | Up to 15 MB, magic-byte validation, safe UUID disk storage, `pypdf` / `python-docx` text extraction, and honest status reporting (`completed`, `requires_ocr`, `failed`). |
| Automatic RAG indexing | Verified | Runs automatically after text extraction during upload; splits text into overlapping chunks with PDF page numbers and stores embeddings. Retriable via `/documents/<id>`. |
| Cited document Q&A (`/assistant`) | Verified | Scoped to selected papers or your library, persisted in conversations, returning numbered passages and a **Sources** panel with document title, page number, and excerpt. |
| Notes, library & dashboard | Verified | PostgreSQL/SQLite-backed per-document and standalone notes, search/filter/sort/rename/download/delete, live dashboard counts. |
| Collections, knowledge graph, compare, admin | Implemented (tests pass) | Covered by the 94-test backend `pytest` suite (`app/tests`). |
| External AI providers (`openai`, `ollama`) | Configurable (unverified live) | Implemented via `httpx` in `backend/app/services/embedding.py` and `llm.py`; not live-tested without API keys or a running Ollama instance. |
| Docker Compose full stack | Configured (unverified live) | `docker-compose.yml`, `backend/Dockerfile`, and `frontend/Dockerfile` are included but were not run in this environment (no Docker daemon). See [Known limitations](#known-limitations). |

---

## Try it with one paper

This walkthrough was verified end-to-end against a running local Lumina instance using the default offline provider (`EMBEDDING_PROVIDER=local`, `LLM_PROVIDER=local`) and an openly licensed research paper:

- **Paper:** [*FlashBack: Efficient Retrieval-Augmented Language Modeling for Fast Inference*](https://arxiv.org/abs/2405.04065) ([direct PDF](https://arxiv.org/pdf/2405.04065.pdf)) by Runheng Liu, Xingchen Xiao, Heyan Huang, Zewen Chi, and Zhijing Wu — licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Steps:**
  1. Sign in at `http://localhost:3002/register` (or `/login`).
  2. Open **Library** (`/documents`), click **Put the first one here +** (or **Add another +**), and upload `flashback_2405.04065.pdf` (14 pages).
  3. Open the paper from the library and confirm the status pills read **Ready** and **Indexed**.
  4. Open **Assistant** (`/assistant`), tick **flashback 2405.04065** under **Which papers?**, and ask:

> **Question:** `How does FlashBack use the KV cache and Marking Token to improve inference efficiency?`

> **Verified answer excerpt (local extractive provider):**
> - `[1]` *"FLASHBACK, a modular RALM designed to improve the inference efficiency of RALM with the appending context pattern while maintaining decent performance after fine-tuning by Low-Rank Adaption. FLASHBACK appends retrieved documents at the end of the context to efficiently utilize the KV cache."* — cited to **flashback 2405.04065, Page 1**
> - `[3]` *"instead of prepending the retrieved content directly on the input, we utilize the Appending Context Pattern, in which the retrieved content is appended at the end of the input (see Figure 3). In our method, the KV cache of each input is static during inference..."* — cited to **flashback 2405.04065, Page 2**
> - `[5]` *"models with Marking Tokens and LoRA fine-tuning have lower PPL, which means that fine-tuning the Marking Token could further boost the performance of the RALM..."* — cited to **flashback 2405.04065, Page 8**

All cited page numbers (pages 1, 2, 3, and 8) were checked directly against the source PDF and match the corresponding passages.

![Lumina Assistant answering a question about the FlashBack paper with numbered passages and page-level source citations](docs/demo-qa-citation.png)

---

## Quick start (local development)

### Prerequisites

- **Python 3.11+** (tested on Python 3.13)
- **Node.js 20+** and **npm**
- **PostgreSQL 16 with pgvector** (primary database, via Docker or local install) — or **SQLite** (`sqlite:///./dev.db`) for zero-dependency local testing

### 1. Configure environment files

From the repository root (PowerShell):

```powershell
# Backend environment
Copy-Item backend\.env.example backend\.env

# Frontend environment
Copy-Item frontend\.env.example frontend\.env.local
```

Edit `backend/.env`:
- Set `SECRET_KEY` to a long random string.
- Set `DATABASE_URL`:
  - **PostgreSQL (recommended):** `postgresql+psycopg://researchos:researchos@localhost:5432/researchos` (start Postgres first with `docker compose up -d postgres` or a local PostgreSQL 16 server).
  - **SQLite (quickest local setup, verified in this walkthrough):** `sqlite:///./dev.db`
- Keep `FRONTEND_ORIGIN=http://localhost:3002` and `ENV=development`.
- Leave `EMBEDDING_PROVIDER=local` and `LLM_PROVIDER=local` for offline testing, or configure OpenAI / Ollama below.

`frontend/.env.local` defaults to:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000/api/v1
```

### 2. Install dependencies & run database migrations

```powershell
# Backend (from backend/)
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m alembic upgrade head
```

```powershell
# Frontend (from frontend/)
cd frontend
npm install
```

### 3. Start the backend and frontend

Run in two terminals:

```powershell
# Terminal 1 — Backend API on http://127.0.0.1:8000 (from backend/)
.\.venv\Scripts\Activate.ps1
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

```powershell
# Terminal 2 — Frontend UI on http://localhost:3002 (from frontend/)
npm run dev
```

Open `http://localhost:3002`, create an account, upload a PDF or DOCX under **Library** (`/documents`), and ask questions under **Assistant** (`/assistant`).

### How to tell when indexing is complete

Auto-indexing runs synchronously during upload right after text extraction finishes:

1. **Upload panel (`/documents`):** Progress advances through `Extracting text` → `Indexing passages` → `Linking concepts` → `Document indexed`, and the paper appears in your library.
2. **Document detail page (`/documents/<id>`):** Check the status badge next to the extraction badge:
   - **Indexed** — chunks and embeddings are stored and ready for `/assistant`.
   - **Indexing…** — indexing is still in progress.
   - **Not indexed** or **Index failed** — click **Index for Q&A** to retry (`POST /api/v1/research/documents/{id}/reindex`).
3. **API check:** `GET /api/v1/research/documents/{id}/indexing-status` returns `indexing_status` (`pending`, `processing`, `completed`, or `failed`), `indexing_error`, and `embedding_model`.

---

## Supported AI & embedding providers

Lumina reads provider settings from `backend/.env` (`backend/app/core/config.py`):

| Provider | `EMBEDDING_PROVIDER` / `LLM_PROVIDER` | Default / Example Models | Required Configuration |
| --- | --- | --- | --- |
| **Local (default, offline)** | `local` | `local-simhash-v1` (384-dim simhash) / `local-extractive-v1` (extractive passages + citations) | None — works out of the box with no API key. |
| **OpenAI (or compatible API)** | `openai` | `text-embedding-3-small` / `gpt-4o-mini` | Set `OPENAI_API_KEY`; optionally set `OPENAI_BASE_URL` (defaults to `https://api.openai.com/v1`). |
| **Ollama (local models)** | `ollama` | `nomic-embed-text` / `llama3` | Run Ollama locally and set `OPENAI_BASE_URL=http://localhost:11434` (both `OllamaEmbeddingProvider` and `OllamaLLMProvider` read `OPENAI_BASE_URL` as their base URL). |

> **Note on the local provider:** `local-simhash-v1` uses deterministic token hashing rather than semantic neural embeddings, and `local-extractive-v1` returns verbatim excerpts from the top matching chunks. For generative synthesis and semantic retrieval across paraphrases, configure `openai` or `ollama`.

<details>
<summary>All RAG environment variables (<code>backend/.env</code>)</summary>

| Variable | Default | Description |
| --- | --- | --- |
| `EMBEDDING_PROVIDER` | `local` | `local`, `openai`, or `ollama` |
| `EMBEDDING_MODEL` | `local-simhash-v1` | Embedding model name |
| `LLM_PROVIDER` | `local` | `local`, `openai`, or `ollama` |
| `LLM_MODEL` | `local-extractive-v1` | LLM model name |
| `OPENAI_API_KEY` | *(unset)* | Required when using `openai` |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | Base URL for `openai` or `ollama` (e.g. `http://localhost:11434`) |
| `RAG_CHUNK_SIZE` | `1000` | Characters per chunk |
| `RAG_CHUNK_OVERLAP` | `200` | Character overlap between chunks |
| `RAG_TOP_K` | `5` | Chunks retrieved per question |
| `RAG_SIMILARITY_THRESHOLD` | `0.30` | Minimum cosine similarity to include a chunk |
| `RAG_MAX_QUESTION_CHARS` | `2000` | Max question length |
| `RAG_MAX_CONTEXT_CHARS` | `6000` | Max context characters sent to LLM |
| `RAG_RATE_LIMIT` | `30/minute` | Rate limit for `/api/v1/research/ask` |
| `RAG_REQUEST_TIMEOUT` | `60` | Upstream provider timeout (seconds) |
| `RAG_TRACK_USAGE` | `true` | Track per-user AI usage in `ai_usage` |

</details>

---

## Testing & verification

```powershell
# Backend test suite (from backend/) — 94 tests using isolated temporary SQLite DBs
.\.venv\Scripts\Activate.ps1
python -m pytest app/tests -q

# Live end-to-end check (requires running backend on :8000 + PostgreSQL)
python e2e_check.py
```

```powershell
# Frontend checks (from frontend/)
npx tsc --noEmit
npm run build
```

Interactive API docs (when `ENV=development`):
- Swagger UI: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/healthz`

---

## Architecture & feature details

### Technology stack

| Layer | Choice |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Backend | Python 3.11+, FastAPI, Pydantic v2, SQLAlchemy 2.x, Alembic, Uvicorn |
| Database | PostgreSQL 16 + pgvector (primary); JSON vector fallback on SQLite |
| Auth | Argon2id password hashes, JWT in HttpOnly `SameSite=Lax` cookie (`ros_session`), `slowapi` rate limits |
| Files | `pypdf`, `python-docx`, `python-multipart`, local disk `StorageService` |
| Containers | Multi-stage Dockerfiles (`backend/Dockerfile`, `frontend/Dockerfile`) + `docker-compose.yml` |

### Project layout

```text
ai-research-assistant/
  frontend/                 # Next.js App Router (port 3002)
    src/app/                # Routes: /login, /register, /dashboard, /documents,
                            #   /documents/[id], /assistant, /collections, /notes,
                            #   /compare, /knowledge, /insights, /history, /admin/*
    src/components/         # Layout, documents, dashboard, assistant, UI primitives
    src/context/            # AuthContext (cookie session), ThemeContext
    src/hooks/              # useDocuments, useNotes, useCollections, useHistory, useAuth
    src/lib/api.ts          # Typed backend API client
    Dockerfile              # Multi-stage standalone Node image
  backend/                  # FastAPI service (port 8000)
    app/main.py             # App factory, CORS, cookie auth, exception & rate-limit wiring
    app/core/               # config.py (pydantic-settings), security.py (Argon2 + JWT)
    app/api/v1/             # auth, documents, notes, dashboard, research, collections,
                            #   knowledge, activity, compare, admin, admin_extensions
    app/services/           # extraction, chunking, embedding, vector_store, indexing,
                            #   llm, rag, conversation, knowledge_graph, comparison, admin
    app/tests/              # pytest suite (94 tests)
    alembic/                # Migrations 0001_initial through 0007_is_active
    Dockerfile              # Multi-stage Python image (runs alembic upgrade head + uvicorn)
  docs/                     # README screenshots and demo assets
  docker-compose.yml        # Postgres 16 (pgvector), backend, frontend
```

### Privacy model & admin setup

- **Owner-only content:** Users own their documents, notes, conversations, and collections. No user—including admins—can read or download another user's extracted text, note bodies, or conversation messages.
- **Admin visibility:** Admins see metadata and aggregate statistics via `/api/v1/admin/*` and can disable/reactivate accounts (`is_active`), with every administrative action recorded in `audit_logs`.
- **Bootstrap an admin:** Set `ADMIN_EMAILS=you@example.edu` (comma-separated) in `backend/.env`. Matching accounts are promoted to `admin` on registration and login.

### Docker & deployment

To run all services with Docker Compose (requires Docker Desktop):

```powershell
docker compose up -d
```

> **Local HTTP note for `docker-compose.yml`:** The backend service in `docker-compose.yml` sets `ENV=production` and `COOKIE_SECURE="true"` for HTTPS deployments. If testing Docker Compose locally over plain `http://localhost:3002`, override `COOKIE_SECURE=false` so the browser sends the session cookie over HTTP.

For production deployment:
1. **Database:** Managed PostgreSQL 16 with `pgvector`; run `python -m alembic upgrade head` before starting the backend.
2. **Backend:** Deploy `backend/Dockerfile` with `ENV=production`, `COOKIE_SECURE=true`, `SECRET_KEY`, `DATABASE_URL`, `FRONTEND_ORIGIN`, and `ADMIN_EMAILS`.
3. **Frontend:** Build with `npm run build` (or `frontend/Dockerfile`) and set `NEXT_PUBLIC_API_BASE_URL` to your HTTPS backend URL.
4. **Storage & HTTPS:** Mount persistent storage at `UPLOAD_DIRECTORY` (or implement `StorageService` for object storage) and terminate TLS at your reverse proxy or load balancer.

---

## Known limitations

- **No OCR:** Image-only/scanned PDFs are detected and reported as `requires_ocr` rather than returning empty or garbled text.
- **Synchronous indexing:** Text extraction and chunk embedding run inline during the upload request; very large PDFs may take a few seconds before the upload response returns.
- **Local provider scope:** Default `local-simhash-v1` + `local-extractive-v1` providers work offline without API keys, but real semantic retrieval and synthesized prose require configuring `openai` or `ollama`.
- **Document detail quick Q&A vs. Assistant:** The quick question box at the bottom of `/documents/<id>` uses lightweight client-side text matching without backend citations; use **Assistant** (`/assistant`) for full RAG retrieval and page-level source citations.
- **Password reset:** Not yet implemented; sessions use a fixed 7-day HttpOnly cookie (`SESSION_EXPIRE_DAYS`).

---

## Phase reports & planning docs

- [Phase 4 Completion Report](PHASE4_COMPLETION_REPORT.md) — full summary of Phase 4 fixes, security hardening, and test coverage
- [Phase 4 Plan](PHASE4_PLAN.md) — Phase 4 implementation checklist
