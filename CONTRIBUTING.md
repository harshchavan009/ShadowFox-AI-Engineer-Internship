# Contributing to ShadowFox AI Engineer Internship Portfolio

This repository consolidates three independent AI applications under a single monorepo while preserving each project's autonomy, dependency isolation, and `git subtree` history.

## Repository Principles

1. **Application Isolation:** Never merge backend code, frontend packages, or Python/Node dependencies across [`StudyMate-AI/`](./StudyMate-AI/), [`NEXUSRAG-AI/`](./NEXUSRAG-AI/), and [`Document-AI/`](./Document-AI/). Each project maintains its own virtual environment and `package-lock.json`.
2. **No Shared `.env` Secrets:** Never commit `.env` files, API keys, tokens, or local database/vector-store artifacts (`*.db`, `*.sqlite3`, `*.faiss`, `chroma_db/`). Always use each project's `.env.example` template.
3. **Preserve Project Hygiene Rules:**
   - For `Document-AI`, ensure `python3 scripts/verify_hygiene.py` passes (zero Unicode em-dashes and zero secret patterns).
   - For `NEXUSRAG-AI`, ensure `npm --prefix frontend run lint` and `python3 scripts/audit_originality_and_real_data.py` pass.

## Local Verification Before Opening a Pull Request

Run checks inside the project directory you modified:

```bash
# StudyMate AI
cd StudyMate-AI/backend && pytest -v
cd ../frontend && npm run build

# NexusRAG AI
cd NEXUSRAG-AI && pytest backend/tests -v
cd frontend && npm run lint && npm test && npm run build

# Document AI
cd Document-AI && python3 scripts/verify_hygiene.py
PYTHONPATH=. pytest backend/tests -v
cd frontend && npm run build
```

## Working with Git Subtree

Each project folder was integrated with `git subtree` to preserve its original commit history. Avoid creating nested `.git` directories or submodules inside project folders.
