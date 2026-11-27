# ShadowFox AI Engineer Internship

[![Portfolio Projects](https://img.shields.io/badge/Projects-3_AI_Applications-1F3FBF.svg)](#project-portfolio)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg?logo=python&logoColor=white)](#technology-stack)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688.svg?logo=fastapi&logoColor=white)](#technology-stack)
[![React 18](https://img.shields.io/badge/React-18.3-61DAFB.svg?logo=react&logoColor=black)](#technology-stack)
[![Google Gemini](https://img.shields.io/badge/Google-Gemini_API-4285F4.svg?logo=google&logoColor=white)](#technology-stack)
[![Vector Stores](https://img.shields.io/badge/Vector_DB-FAISS_%7C_ChromaDB-00599C.svg)](#technology-stack)

**Consolidated Portfolio Repository: Three Independent Production-Style AI Applications**

> **Submission Context:** Official consolidated portfolio repository for the **ShadowFox AI Engineer Internship**  
> **Author:** Harsh Chavan ([`@harshchavan009`](https://github.com/harshchavan009))  
> **Integration Strategy:** Independent Monorepo integrated via `git subtree` (preserving full commit history, dependencies, and runtime isolation for each application)

---

## Table of Contents

1. [Introduction & Engineering Progression](#introduction--engineering-progression)
2. [Repository Structure](#repository-structure)
3. [Project Navigation](#project-navigation)
4. [Project Portfolio](#project-portfolio)
5. [Technology Stack](#technology-stack)
6. [Architecture](#architecture)
7. [Screenshots and Demonstrations](#screenshots-and-demonstrations)
8. [Installation and Execution](#installation-and-execution)
9. [Environment Variables](#environment-variables)
10. [Development and Testing](#development-and-testing)
11. [Security, Governance & Licensing](#security-governance--licensing)
12. [Future Improvements](#future-improvements)
13. [Author Information](#author-information)

---

## Introduction & Engineering Progression

This repository consolidates three independent, full-stack AI engineering applications developed for the **ShadowFox AI Engineer Internship**, demonstrating a progressive arc across applied LLM systems engineering:

1. **[StudyMate AI](./StudyMate-AI/)** — *Structured Prompt Engineering & Active Recall*: A stateless FastAPI + React 18 study workspace using 5-part delimited prompts, strict JSON schema validation, bounded retries, and proxy-aware rate limiting.
2. **[Document AI (DocuMind AI)](./Document-AI/)** — *Scoped Grounded RAG & Verifiable Provenance*: A scholarly document intelligence platform pairing ChromaDB cosine retrieval, PyMuPDF extraction, SSE streaming, server-side citation verification, and 7-day automated session retention.
3. **[NexusRAG AI](./NEXUSRAG-AI/)** — *Observable 9-Node LangGraph RAG & Dual-Engine Retrieval*: An advanced RAG workspace orchestrating query rewriting, FAISS (`IndexIDMap2` + `IndexFlatIP`) vector search, hybrid reranking, calibrated sufficiency/groundedness gates, and millisecond DAG execution tracing.

Each project remains an autonomous, independently installable and runnable application with no merged runtime logic or shared dependency environment.

---

## Repository Structure

```text
ShadowFox-AI-Engineer-Internship/
├── .github/
│   └── workflows/
│       ├── studymate-ci.yml         # Path-filtered CI for StudyMate AI
│       ├── nexusrag-ci.yml          # Path-filtered CI for NexusRAG AI
│       └── document-ai-ci.yml       # Path-filtered CI for Document AI
├── StudyMate-AI/                    # Project 1: Academic Study Assistant (React + FastAPI)
│   ├── backend/                     # FastAPI app, 5-part prompt engine, Pytest suite
│   ├── frontend/                    # React 18 + Vite 6 + Tailwind + Motion SPA
│   ├── docs/                        # Design tokens, evaluation guide, screenshots
│   └── README.md                    # Standalone StudyMate AI documentation
├── NEXUSRAG-AI/                     # Project 2: LangGraph + FAISS RAG Workspace
│   ├── backend/                     # FastAPI v1, LangGraph 9-node engine, Alembic, Pytest
│   ├── frontend/                    # React 18 + TanStack Query + PDF.js + Vitest
│   ├── data/                        # 4 demo sample documents (PDF, MD, TXT)
│   ├── docs/                        # Compliance matrix, evaluation whitepaper, EXPLAIN.md
│   ├── Dockerfile                   # Multi-stage production container
│   ├── docker-compose.yml           # FastAPI + PostgreSQL 16 orchestration
│   └── README.md                    # Standalone NexusRAG AI documentation
├── Document-AI/                     # Project 3: DocuMind Grounded Document Intelligence
│   ├── backend/                     # FastAPI, ChromaDB, PyMuPDF, SQLite WAL, Pytest
│   ├── frontend/                    # React 18 + Vite 5 + PDF.js + axe-core/Puppeteer tests
│   ├── docs/                        # Requirements traceability, security review, screenshots
│   ├── scripts/                     # Repository hygiene scanner (verify_hygiene.py)
│   ├── Dockerfile                   # Multi-stage production container
│   ├── docker-compose.yml           # Local container parity configuration
│   └── README.md                    # Standalone DocuMind AI documentation
├── .editorconfig                    # Cross-editor formatting defaults
├── .gitattributes                   # Consistent LF endings and binary asset handling
├── .gitignore                       # Root monorepo ignore rules (secrets, caches, DBs)
├── CONTRIBUTING.md                  # Monorepo isolation & verification guidelines
├── SECURITY.md                      # Consolidated security controls & reporting policy
└── README.md                        # Portfolio overview & evaluator guide (this file)
```

---

## Project Navigation

| Project | Folder | Individual Documentation | Primary Pattern | Vector Store | Persistence | Default Local Ports | Verified Unit/Integration Tests |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **StudyMate AI** | [`./StudyMate-AI/`](./StudyMate-AI/) | [`StudyMate-AI/README.md`](./StudyMate-AI/README.md) | Structured Prompt Engineering | None (Stateless) | Browser `localStorage` | Backend `:8000` / Frontend `:5173` | 38 / 38 Pytest passed |
| **NexusRAG AI** | [`./NEXUSRAG-AI/`](./NEXUSRAG-AI/) | [`NEXUSRAG-AI/README.md`](./NEXUSRAG-AI/README.md) | LangGraph RAG + Observability | FAISS (`IndexIDMap2` + `IndexFlatIP`) | SQLite WAL / PostgreSQL 16 + Alembic | Backend `:8000` / Frontend `:5173` | 52 / 52 Pytest + 28 / 28 Vitest passed |
| **Document AI** | [`./Document-AI/`](./Document-AI/) | [`Document-AI/README.md`](./Document-AI/README.md) | Scoped Grounded RAG + Provenance | ChromaDB (`PersistentClient` Cosine) | SQLite WAL + Disk Uploads | Backend `:8001` (dev) / `:8000` (Docker), Frontend `:5173` | 46 / 46 Pytest + Hygiene check passed |

---

## Project Portfolio

### 1. StudyMate AI

- **Overview:** An editorial-grade academic revision assistant that converts unstructured lecture notes, textbook excerpts, and draft answers into deterministic, exam-ready study artifacts.
- **Problem Statement:** Students routinely accumulate raw lecture transcripts and dense textbook notes, leading to passive re-reading and poor recall, while generic chatbots often hallucinate external facts when summarizing notes or rewriting draft answers.
- **Objectives:**
  - Generate standardized 6-section summaries grounded strictly in submitted study notes.
  - Produce active recall quizzes (5, 10, or 15 MCQs) with plausible distractors, answer explanations, and flashcard review.
  - Revise student draft answers for grammar and academic tone without adding outside facts, highlighting phrase-level diffs.
  - Explain concepts across Beginner, Intermediate, and Advanced academic depths.
- **Main Features:**
  - Notes Summarizer (Topic Overview, Key Concepts, Definitions, Important Points, Exam Prep Notes, Quick Revision Summary).
  - Practice Quiz Generator (5/10/15 questions, easy/medium/hard, optional focus topic, flashcard mode).
  - Factual Answer Improver with phrase-level diff visualization (`diff` library).
  - Multi-Depth Concept Explainer across subject domains.
  - Client-side Study Sets & recent session persistence (`localStorage`), font-size controls, Markdown copy, and command palette (`Cmd/Ctrl+K`).
- **Technologies & Frameworks Used:** React 18.3, Vite 6, Tailwind CSS 3.4, Motion 11, React Router 7, `react-markdown`, `remark-gfm`, `diff`, Lucide Icons, FastAPI 0.162, Uvicorn, Pydantic v2, SlowAPI, Pytest 9.
- **AI/ML Technologies Implemented:** Google Gemini (`google-generativeai` SDK, `gemini-3.8-flash` default with startup model verification), 5-part structured prompt architecture (`Role`, `Task`, `Context`, `Instructions`, `Output Format`), strict JSON response MIME enforcement (`application/json`), bounded retry loop with error-feedback prompt injection for quiz count/uniqueness validation, and `=== STUDENT INPUT START/END ===` injection delimiters.
- **Architecture Overview:** Stateless SPA-to-FastAPI architecture where React communicates with FastAPI over REST/JSON, SlowAPI enforces right-most `X-Forwarded-For` proxy-aware rate limiting (`30/minute` global, `15/minute` AI endpoints), and all study sets reside in browser `localStorage`.
- **Important Technical Capabilities:** Startup fail-fast model verification against Google Gen AI API, standardized error envelope (`422`, `429`, `502`, `503`, `504`, `500`), zero runtime mock fallbacks, and strict CSP/security header middleware.
- **Source Folder:** [`./StudyMate-AI/`](./StudyMate-AI/)
- **Documentation:** [`./StudyMate-AI/README.md`](./StudyMate-AI/README.md)

---

### 2. NexusRAG AI

- **Overview:** An observability-first, multi-tenant RAG workspace engineered around a 9-node + finalise LangGraph execution graph, atomic FAISS vector indexing, and real-time Server-Sent Events (SSE) token streaming.
- **Problem Statement:** Standard RAG prototypes often suffer from "lost-in-the-middle" retrieval noise, fabricated citation markers, cross-tenant data leaks, and opaque execution pipelines where evaluators cannot inspect why an answer was produced or refused.
- **Objectives:**
  - Enforce a verification-first RAG pipeline with explicit evidence sufficiency (`0.650`) and groundedness (`0.700`) gates.
  - Link every inline citation `[1]` to physical document page numbers and exact character offsets in an integrated PDF.js reader.
  - Provide full execution trace observability via a Retrieval Inspector (`WorkflowRun` node timings, candidate scores, rerank rationales).
  - Support dual-engine AI execution (`gemini` cloud models or `local` SentenceTransformers) with strict session and CSRF isolation.
- **Main Features:**
  - Public editorial site (`/`) + isolated App Workspace (`/app/*`) with collapsible navigation rail and `Cmd+K` command palette.
  - Multi-format ingestion (PDF via PyMuPDF, Markdown, UTF-8/Latin-1 TXT) with SHA-256 deduplication and 4 demo sample documents.
  - Scoped collection/document filtering, multi-turn anaphora query rewriting, and real-time SSE streaming (`stage`, `token`, `final`, `error`).
  - Interactive Document Reader (PDF.js canvas + highlighted passage offsets) and Retrieval Inspector DAG waterfall.
  - Data export and workspace purge with confirmation.
- **Technologies & Frameworks Used:** React 18.3, Vite 6.4, TanStack Query 5, React Router 7, Tailwind CSS 3.4, `pdfjs-dist` 4.10, FastAPI, SQLAlchemy 2.0, Alembic, Uvicorn, PyMuPDF (`fitz`), Pytest, Vitest, ESLint, Docker / PostgreSQL 16 Alpine.
- **AI/ML Technologies Implemented:** LangGraph (`StateGraph` with 9 operational nodes + `finalise`), `tiktoken` (`cl100k_base`, default `700` tokens / `100` overlap), `faiss-cpu` (`IndexIDMap2` + `IndexFlatIP` with L2-normalized vectors for cosine similarity), Google Gen AI (`google-genai` SDK with `gemini-embedding-2` 768-dim MRL + `gemini-3.5-flash-lite`), optional local Hugging Face `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384-dim), hybrid lexical-vector + LLM reranker, and server-side regex citation stripping.
- **Architecture Overview:** Single-container or dual-server FastAPI + React SPA architecture backed by SQLite (WAL mode) or PostgreSQL 16, atomic workspace-scoped FAISS indices on disk, and LangGraph state orchestration.
- **Important Technical Capabilities:** Cryptographic 256-bit `httpOnly` session cookies (`nexus_session`), double-submit `X-CSRF-Token` validation (`hmac.compare_digest`), FAISS drift reconciliation on startup, XML `<context>` prompt-injection encapsulation, and built-in retrieval evaluation harness (`Precision@1`, `Recall@4`, `MRR`).
- **Source Folder:** [`./NEXUSRAG-AI/`](./NEXUSRAG-AI/)
- **Documentation:** [`./NEXUSRAG-AI/README.md`](./NEXUSRAG-AI/README.md)

---

### 3. Document AI (DocuMind AI)

- **Overview:** A grounded document intelligence and question-answering workspace designed as a calm scholarly reading room with strict workspace isolation, verifiable inline citations, and automated data retention.
- **Problem Statement:** Researchers and analysts reading dense multi-page PDFs need semantic retrieval across selected documents without risking fabricated page references, silent guesses on unanswerable questions, or unisolated guest sessions.
- **Objectives:**
  - Restrict answer synthesis exclusively to retrieved document excerpts quarantined inside `[SOURCE X] ... [/SOURCE X]` delimiters.
  - Enforce server-side citation verification against retrieved chunks and truthful refusal when cosine distance exceeds `0.65`.
  - Provide cryptographic cookie-based visitor isolation, CSRF defense, and a 7-day automated TTL retention reaper.
  - Deliver an accessible (WCAG 2.1 AA audited via `axe-core`) reading and research interface with split PDF.js preview.
- **Main Features:**
  - Landing dropzone & one-click sample paper ingestion (`transformer_research.pdf` asset).
  - Notion-style Document Library with magic-byte validation, SHA-256 deduplication, 20 MB / 50-page limits, and orphan job recovery.
  - 3-Zone Research Desk (document checklist, serif-typeset SSE chat thread, expandable evidence drawer + PDF.js canvas viewer).
  - Multi-turn follow-up query rewriting and contextual suggested questions.
  - In-memory ZIP export of workspace documents & JSON transcripts, plus full session purge.
- **Technologies & Frameworks Used:** React 18.3, Vite 5.4, Tailwind CSS 3.4, React Router 6, `pdfjs-dist` 4.10, `@fontsource` self-hosted fonts, FastAPI, SQLAlchemy 2.0 (SQLite WAL), SlowAPI, PyMuPDF, Pytest, `axe-core`, Puppeteer Core, Docker.
- **AI/ML Technologies Implemented:** Google Gen AI (`google-genai` SDK with `gemini-embedding-001` at 768 dimensions using `RETRIEVAL_DOCUMENT` / `RETRIEVAL_QUERY` task types, and `gemini-2.5-flash` streaming synthesis), ChromaDB (`PersistentClient` with `hnsw:space="cosine"` and `$and` workspace/document metadata filtering), sentence-aware sliding window chunking (`600` estimated tokens / `100` overlap), circuit breaker (`gemini_circuit_breaker`) for upstream 429/quota protection, and server-side `[X]` citation validation.
- **Architecture Overview:** React 18 SPA proxying `/api` to FastAPI (port `8001` in local dev, unified port `8000` in Docker), orchestrating PyMuPDF extraction, sentence-window chunking, ChromaDB cosine retrieval, SQLite persistence, and Gemini streaming synthesis.
- **Important Technical Capabilities:** Orphan background job recovery on startup, 7-day retention reaper (`RetentionService`), double-submit `dm_csrf` protection, `dm_session` `httpOnly` cookie isolation, and automated hygiene enforcement (`scripts/verify_hygiene.py`).
- **Source Folder:** [`./Document-AI/`](./Document-AI/)
- **Documentation:** [`./Document-AI/README.md`](./Document-AI/README.md)

---

## Technology Stack

Every technology listed below is directly verified in the project source code and dependency manifests.

| Category | Technologies Confirmed in Codebase |
| :--- | :--- |
| **Programming Languages** | Python (3.11–3.14), JavaScript (ES Modules / JSX), SQL, Shell (`bash`) |
| **Frontend Technologies** | React 18.3, Vite (`5.4` / `6.0` / `6.4`), Tailwind CSS 3.4, React Router (`6.28` / `7.18`), TanStack Query 5, Motion 11 (`StudyMate-AI`), `pdfjs-dist` 4.10 (`NEXUSRAG-AI`, `Document-AI`), Lucide React, `react-markdown` + `remark-gfm` (`StudyMate-AI`), `diff` (`StudyMate-AI`), `@fontsource/inter`, `@fontsource/source-serif-4`, `@fontsource/jetbrains-mono` |
| **Backend Frameworks** | FastAPI, Uvicorn, Starlette, Pydantic v2, `pydantic-settings`, SlowAPI (`StudyMate-AI`, `Document-AI`), `python-multipart`, `python-dotenv` |
| **AI & ML Frameworks** | `google-genai` (`NEXUSRAG-AI`, `Document-AI`), `google-generativeai` (`StudyMate-AI`), LangGraph (`NEXUSRAG-AI`), `sentence-transformers` (optional `local` provider in `NEXUSRAG-AI`), `tiktoken` (`NEXUSRAG-AI`), PyMuPDF / `fitz` (`NEXUSRAG-AI`, `Document-AI`), NumPy (`NEXUSRAG-AI`) |
| **LLM Technologies** | `gemini-3.8-flash` (`StudyMate-AI`), `gemini-3.5-flash-lite` (`NEXUSRAG-AI`), `gemini-2.5-flash` (`Document-AI`), structured JSON output enforcement, 5-part prompt templates, XML/`[SOURCE X]` context fencing, conversational query rewriting, SSE token streaming |
| **RAG Technologies** | Sentence-aware & `tiktoken` (`cl100k_base`) chunking, task-typed embeddings (`RETRIEVAL_DOCUMENT` / `RETRIEVAL_QUERY`), L2 unit normalization, hybrid lexical-vector + LLM reranking (`NEXUSRAG-AI`), cosine distance / sufficiency gating (`0.65`), groundedness verification (`0.70` in `NEXUSRAG-AI`), server-side `[X]` citation validation |
| **Vector Databases** | FAISS (`faiss-cpu` `IndexIDMap2` + `IndexFlatIP`, per-workspace atomic persistence in `NEXUSRAG-AI`), ChromaDB (`PersistentClient` cosine HNSW in `Document-AI`) |
| **Relational Databases & Storage** | SQLite 3 (WAL mode in `NEXUSRAG-AI` & `Document-AI`), PostgreSQL 16 Alpine + `psycopg2-binary` + Alembic migrations (`NEXUSRAG-AI`), Browser `localStorage` (`StudyMate-AI`) |
| **Container & Deployment Configs** | Multi-stage `Dockerfile` & `docker-compose.yml` (`NEXUSRAG-AI`, `Document-AI`), `render.yaml` (all three), `railway.json` (`NEXUSRAG-AI`, `Document-AI`), `vercel.json` (`StudyMate-AI`) — *manifests are included for future hosting; no live deployment is claimed* |
| **Testing, Quality & CI/CD** | Git, Git Subtree, GitHub Actions, Pytest, Pytest-Asyncio, Pytest-Cov, HTTPX, Vitest + React Testing Library + jsdom (`NEXUSRAG-AI`), ESLint (`NEXUSRAG-AI`), `axe-core` + `puppeteer-core` (`Document-AI`), Playwright scripts (`NEXUSRAG-AI`), `pip-audit`, `npm audit` |

---

## Architecture

### Monorepo Separation Overview

All three applications operate as fully decoupled services with independent UIs, API servers, vector/relational stores, and virtual environments.

```mermaid
flowchart LR
    Repo["ShadowFox-AI-Engineer-Internship (Monorepo)"] --> P1["StudyMate-AI (Stateless Prompt Utility)"]
    Repo --> P2["NEXUSRAG-AI (LangGraph + FAISS RAG)"]
    Repo --> P3["Document-AI (ChromaDB + SQLite RAG)"]

    P1 --> P1B["FastAPI :8000 + Gemini 3.8 Flash + localStorage"]
    P2 --> P2B["FastAPI :8000 + LangGraph + FAISS + SQLite/Postgres"]
    P3 --> P3B["FastAPI :8001 + ChromaDB + SQLite WAL"]
```

### 1. StudyMate AI Architecture
```mermaid
graph TD
    Client["React 18 SPA (Vite + Tailwind + Motion)"] -->|"HTTP / JSON"| FastAPI["FastAPI Backend (:8000)"]
    FastAPI --> RateLimit["SlowAPI Limiter (Right-Most X-Forwarded-For)"]
    RateLimit --> Schemas["Pydantic v2 Validation"]
    Schemas --> Prompts["5-Part Prompt Engine (prompts.py)"]
    Prompts -->|"JSON Mode + Retry Loop"| Gemini["Google Gemini API (gemini-3.8-flash)"]
    Client <-->|"Sessions & Study Sets"| LocalStore["Browser localStorage (No Server DB)"]
```

### 2. NexusRAG AI Architecture
```mermaid
graph TD
    UI["React 18 SPA (Vite + TanStack Query + PDF.js)"] -->|"HTTP / SSE + Cookie & X-CSRF-Token"| API["FastAPI v1 API (:8000)"]
    API --> Security["Session Guard + CSRF + Sliding Rate Limit"]
    Security --> Ingestion["Ingestion Service (PyMuPDF / MD / TXT + tiktoken)"]
    Ingestion --> Embed["Dual Embedding Factory (Gemini / Local MiniLM)"]
    Embed --> FAISS["FAISS IndexIDMap2 + IndexFlatIP"]
    Security --> Graph["LangGraph 9-Node + Finalise State Machine"]
    Graph --> FAISS
    Graph --> Reranker["LLM / Lexical-Vector Hybrid Reranker"]
    Graph -->|"Score >= 0.65"| Gen["Gemini LLM + Citation & Groundedness Gate (0.70)"]
    Graph -->|"Score < 0.65"| Abstain["Honest Abstention"]
    API --> DB[("SQLite WAL / PostgreSQL 16 + Alembic")]
```

### 3. Document AI (DocuMind) Architecture
```mermaid
graph TD
    SPA["React 18 SPA (Vite + Tailwind + PDF.js)"] -->|"REST / SSE + dm_session & dm_csrf"| FastAPI["FastAPI Backend (:8001 dev / :8000 Docker)"]
    FastAPI --> Guard["Session & CSRF Middleware + SlowAPI + Circuit Breaker"]
    Guard --> Extract["PyMuPDF Extractor + Sentence Window Chunker (600/100)"]
    Extract --> Embed["Google GenAI Embeddings (gemini-embedding-001, 768d)"]
    Embed --> Chroma[("ChromaDB PersistentClient (Cosine HNSW)")]
    Guard --> RAG["RAGService + Query Rewriting + Threshold (<= 0.65)"]
    RAG --> Chroma
    RAG --> Gemini["Gemini 2.5 Flash Streaming + Server Citation Validator"]
    FastAPI --> SQLite[("SQLite WAL (documind.db) + 7-Day Retention Reaper")]
```

---

## Screenshots and Demonstrations

All screenshots below are real application captures stored directly inside each project directory.

### StudyMate AI
| Notes Summarizer | Active Recall Quiz |
| :---: | :---: |
| ![StudyMate Summarizer](./StudyMate-AI/docs/screenshots/summarizer.png) | ![StudyMate Quiz](./StudyMate-AI/docs/screenshots/quiz.png) |
| **Factual Answer Improver** | **Multi-Depth Concept Explainer** |
| ![StudyMate Improver](./StudyMate-AI/docs/screenshots/improver.png) | ![StudyMate Explainer](./StudyMate-AI/docs/screenshots/explainer.png) |

### NexusRAG AI
| Research Desk & Citations | Retrieval Inspector DAG |
| :---: | :---: |
| ![NexusRAG Research Desk](./NEXUSRAG-AI/frontend/public/screenshots/research.png) | ![NexusRAG Retrieval Inspector](./NEXUSRAG-AI/frontend/public/screenshots/inspector.png) |
| **Knowledge Bases & Onboarding** | **Document Reader** |
| ![NexusRAG Knowledge Bases](./NEXUSRAG-AI/frontend/public/screenshots/library.png) | ![NexusRAG Document Reader](./NEXUSRAG-AI/frontend/public/screenshots/reader.png) |

### Document AI (DocuMind AI)
| Research Workspace & Streaming Citations | Evidence Drawer & PDF Reader |
| :---: | :---: |
| ![Document AI Research Desk](./Document-AI/docs/screenshots-evidence/streamed_answer_citations_desktop_light.png) | ![Document AI Citation Drawer](./Document-AI/docs/screenshots-evidence/citation_opened_drawer_desktop_light.png) |
| **Document Library** | **Insufficient Evidence Refusal** |
| ![Document AI Library](./Document-AI/docs/screenshots-evidence/library_statuses_desktop_light.png) | ![Document AI Refusal](./Document-AI/docs/screenshots-evidence/insufficient_evidence_refusal_desktop_light.png) |

*Note: Live hosted demos are intentionally omitted for this submission; add walkthrough videos or deployed URLs here if published later.*

---

## Installation and Execution

Each project must be installed and launched inside its own directory with its own isolated Python virtual environment and Node dependencies.

### Prerequisites
- **Python:** 3.11+ (`StudyMate-AI` targets 3.12+; `NEXUSRAG-AI` and `Document-AI` target 3.11+; verified locally on Python 3.14.3)
- **Node.js & npm:** Node.js 18+ / 20 LTS and npm 10+ (verified locally on Node v20.20.2 / npm 10.8.2)
- **Google Gemini API Key:** Required for live LLM and Gemini embedding calls ([Google AI Studio](https://aistudio.google.com/))
- **Docker & Docker Compose (optional):** Supported for `NEXUSRAG-AI` and `Document-AI`

---

### Setup 1: StudyMate AI (`./StudyMate-AI/`)
```bash
cd StudyMate-AI

# 1. Backend Setup
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit backend/.env and set GEMINI_API_KEY=your_gemini_api_key_here

# 2. Frontend Setup
cd ../frontend
npm install
cp .env.example .env
```
**Run locally (two terminals):**
```bash
# Terminal 1 (Backend on http://127.0.0.1:8000)
cd StudyMate-AI/backend && source venv/bin/activate
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

# Terminal 2 (Frontend on http://localhost:5173)
cd StudyMate-AI/frontend
npm run dev
```
- **Troubleshooting:** StudyMate AI verifies `GEMINI_MODEL` against the Google API at startup when `GEMINI_API_KEY` is set; if `GEMINI_API_KEY` is blank, startup logs a warning and AI routes return HTTP `503`.

---

### Setup 2: NexusRAG AI (`./NEXUSRAG-AI/`)
```bash
cd NEXUSRAG-AI

# 1. Environment Configuration
cp .env.example .env
# Edit .env and set GEMINI_API_KEY=your_google_gemini_api_key_here
# (Or set AI_PROVIDER=local to use local SentenceTransformers embeddings)

# 2. Backend Setup & Database Migration
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
alembic upgrade head

# 3. Frontend Setup
cd frontend
npm install
cd ..
```
**Run locally (two terminals):**
```bash
# Terminal 1 (Backend on http://127.0.0.1:8000)
cd NEXUSRAG-AI && source .venv/bin/activate
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --reload

# Terminal 2 (Frontend on http://localhost:5173, proxies /api -> 127.0.0.1:8000)
cd NEXUSRAG-AI/frontend
npm run dev
```
- **Docker option:** `cd NEXUSRAG-AI && docker-compose up --build -d` (starts PostgreSQL 16 + unified app on `http://localhost:8000`).
- **Troubleshooting:** If you switch embedding providers (`gemini` 768d vs `local` 384d), re-index documents so FAISS dimensions match. Canonical model defaults live in [`NEXUSRAG-AI/.env.example`](./NEXUSRAG-AI/.env.example) (`gemini-embedding-2`, `gemini-3.5-flash-lite`) matching `backend/app/config.py`.

---

### Setup 3: Document AI (`./Document-AI/`)
```bash
cd Document-AI

# 1. Backend Setup
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
cp backend/.env.example backend/.env
# Edit backend/.env and set GEMINI_API_KEY=your_gemini_api_key_here

# 2. Frontend Setup
cd frontend
npm install
cd ..
```
**Run locally (two terminals):**
```bash
# Terminal 1 (Backend on http://127.0.0.1:8001, matching frontend/vite.config.js proxy)
cd Document-AI && source .venv/bin/activate
PYTHONPATH=. uvicorn backend.app.main:app --host 127.0.0.1 --port 8001 --reload

# Terminal 2 (Frontend on http://localhost:5173, proxies /api -> 127.0.0.1:8001)
cd Document-AI/frontend
npm run dev
```
- **Docker option:** `cd Document-AI && docker-compose up --build -d` (serves unified app on `http://localhost:8000`).
- **Troubleshooting:** Launch the local backend on port `8001` (matching `backend/.env.example` and `frontend/vite.config.js`), or update the proxy target in `vite.config.js`. Scanned PDFs without an embedded text layer are intentionally rejected.

---

## Environment Variables

Real `.env` files are excluded via [`.gitignore`](./.gitignore). Configure each project using its `.env.example` template and safe placeholder values.

### StudyMate AI ([`backend/.env.example`](./StudyMate-AI/backend/.env.example), [`frontend/.env.example`](./StudyMate-AI/frontend/.env.example))
| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | `""` | Google Gemini API key (required for AI endpoints) |
| `GEMINI_MODEL` | `gemini-3.8-flash` | Active Gemini model identifier verified on startup |
| `FRONTEND_URL` | `http://localhost:5173` | Allowed CORS origin |
| `ENVIRONMENT` | `development` | `development`, `production`, or `test` |
| `HOST` / `PORT` | `127.0.0.1` / `8000` | Backend bind address and port |
| `RATE_LIMIT_DEFAULT` / `RATE_LIMIT_AI_ENDPOINTS` | `30/minute` / `15/minute` | SlowAPI rate-limit rules |
| `VITE_API_BASE_URL` | `http://localhost:8000` | Frontend API base URL |

### NexusRAG AI ([`.env.example`](./NEXUSRAG-AI/.env.example))
| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `AI_PROVIDER` | `gemini` | `gemini`, `local` (`sentence-transformers`), or `mock` |
| `GEMINI_API_KEY` | `None` | Google Gemini API key (required when `AI_PROVIDER=gemini`) |
| `OPENAI_API_KEY` | `None` | Optional OpenAI API key |
| `DEFAULT_EMBEDDING_MODEL` | `gemini-embedding-2` | Embedding model (`MiniLM-L12-v2` in `local` mode) |
| `DEFAULT_GENERATION_MODEL` | `gemini-3.5-flash-lite` | Synthesis and query-rewrite model |
| `EMBEDDING_DIMENSION` | `768` | Output vector dimension (`768` MRL Gemini / `384` local) |
| `DATABASE_URL` | `sqlite:///.../nexus_dev.db` | SQLite default or PostgreSQL connection URI |
| `DEFAULT_CHUNK_SIZE` / `DEFAULT_CHUNK_OVERLAP` | `700` / `100` | `tiktoken` chunking window and overlap |
| `DEFAULT_TOP_K` / `DEFAULT_FINAL_CONTEXT_K` | `8` / `4` | FAISS candidate pool and post-rerank context count |
| `EVIDENCE_SUFFICIENCY_THRESHOLD` / `GROUNDEDNESS_THRESHOLD` | `0.65` / `0.70` | LangGraph abstention and groundedness gates |
| `SESSION_COOKIE_NAME` / `SESSION_COOKIE_SECURE` | `nexus_session` / `false` | Session cookie settings (`true` under HTTPS) |

### Document AI ([`backend/.env.example`](./Document-AI/backend/.env.example))
| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | `""` | Google Gemini API key (required for embeddings and synthesis) |
| `APP_ENV` / `DEBUG` | `development` / `false` | Environment mode and debug verbosity |
| `HOST` / `PORT` | `0.0.0.0` / `8000` (`8001` in `.env.example`) | Bind host and port (`vite.config.js` proxies to `8001`) |
| `SECRET_KEY` | `documind-secure-...` | Session signing secret (override in production) |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | Allowed CORS origins |
| `STORAGE_DIR` / `UPLOADS_DIR` / `CHROMA_DIR` / `DATABASE_URL` | `./storage` / `./storage/uploads` / `./storage/chroma` / `sqlite:///./storage/documind.db` | Local file, ChromaDB, and SQLite WAL storage paths |
| `DEFAULT_CHUNK_SIZE` / `DEFAULT_CHUNK_OVERLAP` | `600` / `100` | Sentence-aware chunking parameters |
| `DEFAULT_TOP_K` / `RELEVANCE_THRESHOLD` | `5` / `0.65` | Retrieval count and maximum cosine distance cutoff |
| `EMBEDDING_MODEL` / `GENERATION_MODEL` | `gemini-embedding-001` / `gemini-2.5-flash` | Google Gen AI embedding and streaming synthesis models |

---

## Development and Testing

### Verification Commands & Observed Results

| Project | Check | Command | Observed Result |
| :--- | :--- | :--- | :--- |
| **StudyMate AI** | Backend Pytest | `cd StudyMate-AI/backend && pytest -v` | **38 passed** (mocked AI fixtures) |
| **StudyMate AI** | Frontend Build | `cd StudyMate-AI/frontend && npm run build` | **Passed** (`vite build`, 1.38s) |
| **NexusRAG AI** | Backend Pytest | `cd NEXUSRAG-AI && pytest backend/tests -v` | **52 passed** in 5.13s |
| **NexusRAG AI** | Frontend ESLint | `cd NEXUSRAG-AI/frontend && npm run lint` | **Passed** (0 errors) |
| **NexusRAG AI** | Frontend Vitest | `cd NEXUSRAG-AI/frontend && npm test` | **28 passed** across 2 files in 1.13s |
| **NexusRAG AI** | Frontend Build | `cd NEXUSRAG-AI/frontend && npm run build` | **Passed** (`eslint . && vite build`, 1.46s) |
| **Document AI** | Hygiene Check | `cd Document-AI && python3 scripts/verify_hygiene.py` | **Passed** (0 violations) |
| **Document AI** | Backend Pytest | `cd Document-AI && GOOGLE_API_KEY="fake_gemini_api_key_for_ci_testing_only" PYTHONPATH=. pytest backend/tests -v` | **46 passed** in 3.87s |
| **Document AI** | Frontend Build | `cd Document-AI/frontend && npm run build` | **Passed** (`vite build`, 1.55s) |

*Note: Browser E2E/accessibility scripts (`Document-AI/frontend/tests/e2e.test.js`, `a11y.test.js`, `NEXUSRAG-AI/scripts/run_e2e_user_journeys.py`, `test_route_smoke.py`), `StudyMate-AI/backend/scripts/smoke.sh`, and Docker Compose builds (`docker` CLI not installed in verification environment) were not executed live in this consolidation session.*

### Continuous Integration
Path-filtered GitHub Actions workflows are configured at the repository root in [`.github/workflows/`](./.github/workflows/):
- [`.github/workflows/studymate-ci.yml`](./.github/workflows/studymate-ci.yml)
- [`.github/workflows/nexusrag-ci.yml`](./.github/workflows/nexusrag-ci.yml)
- [`.github/workflows/document-ai-ci.yml`](./.github/workflows/document-ai-ci.yml)

---

## Security, Governance & Licensing

- **Security Policy:** See [`SECURITY.md`](./SECURITY.md) for secret hygiene, session/CSRF isolation, rate-limiting, and reporting instructions.
- **Contribution Guidelines:** See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for monorepo boundaries and pre-PR checks.
- **Licensing Note:**
  - **NexusRAG AI** includes an explicit MIT License in [`NEXUSRAG-AI/LICENSE`](./NEXUSRAG-AI/LICENSE) (`Copyright (c) 2026 Harsh Chavan`).
  - **StudyMate AI** states *"Distributed under the MIT License"* in [`StudyMate-AI/README.md`](./StudyMate-AI/README.md).
  - **Document AI** does not currently include a `LICENSE` file; therefore, no single repository-wide root `LICENSE` file has been assumed until confirmed for all three projects.

---

## Future Improvements

- **StudyMate AI:** Multi-page PDF/slide ingestion, SM-2 spaced-repetition scheduling for quiz flashcards, and `.apkg` Anki export.
- **NexusRAG AI:** Optional Tesseract/vision OCR for scanned PDFs, persistent BM25 hybrid retrieval alongside FAISS `IndexFlatIP`, and optional OAuth/RBAC for multi-user teams.
- **Document AI:** Optional OCR worker for scanned PDFs, cross-encoder reranking stage, and multimodal chart/table extraction.
- **Portfolio-Level:** Confirm and add a unified root `LICENSE` across all three projects, record walkthrough video demonstrations, and add verified live-demo URLs when deployed.

---

## Author Information

- **Author:** Harsh Chavan
- **GitHub:** [`@harshchavan009`](https://github.com/harshchavan009)
- **Internship Track:** ShadowFox AI Engineer Internship
- **Contact Email:** `[Add your email address]`
- **LinkedIn:** `[Add your LinkedIn profile URL]`
- **Submission Date:** `[Add final submission date]`
