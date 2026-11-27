# Security Policy

## Scope

This policy covers the consolidated **ShadowFox AI Engineer Internship** repository and the three applications contained within it:

- [`StudyMate-AI/`](./StudyMate-AI/)
- [`NEXUSRAG-AI/`](./NEXUSRAG-AI/)
- [`Document-AI/`](./Document-AI/) (see also [`NEXUSRAG-AI/SECURITY.md`](./NEXUSRAG-AI/SECURITY.md) and [`StudyMate-AI/SECURITY_AUDIT.md`](./StudyMate-AI/SECURITY_AUDIT.md))

## Security Controls Implemented Across Applications

- **Secret Hygiene:** Zero API keys, tokens, or `.env` files are tracked in repository history. All runtime keys (`GEMINI_API_KEY`, `OPENAI_API_KEY`, `SECRET_KEY`) are loaded from environment variables excluded by [`.gitignore`](./.gitignore).
- **Session Isolation & CSRF Protection:** `NEXUSRAG-AI` and `Document-AI` issue cryptographic `httpOnly` session cookies (`nexus_session`, `dm_session`) and enforce double-submit `X-CSRF-Token` validation on state-changing requests.
- **Rate Limiting & Abuse Protection:** `StudyMate-AI` and `Document-AI` enforce `slowapi` rate limiting (with right-most `X-Forwarded-For` proxy extraction in `StudyMate-AI`); `NEXUSRAG-AI` enforces sliding-window rate limits; upload handlers verify magic bytes, size/page bounds, and sanitized filenames.
- **Prompt Injection Defenses:** Untrusted student text and retrieved document chunks are isolated inside explicit boundary delimiters (`=== STUDENT INPUT START/END ===`, `<context>`, `[SOURCE X] ... [/SOURCE X]`).

## Reporting a Vulnerability

If you discover a security vulnerability, exposed credential, or tenant-isolation issue:

1. **Do not** open a public GitHub issue with exploit details or sensitive payloads.
2. Report it privately via GitHub Security Advisories on this repository or contact the repository owner directly (`@harshchavan009`).
3. Include affected project directory, reproduction steps, and potential impact so the issue can be triaged and patched promptly.
