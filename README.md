# NEXORA AI

**Your Intelligent Personal Assistant.** NEXORA is a self-hosted, open-source assistant you can run on local or cloud AI models. It combines chat, long-term memory, agents that use tools, web research, a personal knowledge base, voice, writing, coding, data analysis, productivity tools and automations.

> **Status: v0.1 (early release).** Every feature listed below is implemented and wired end-to-end. The [verification status](#verification-status) table says exactly what has been tested and what has not. Please read it before relying on NEXORA.

---

## 1. Project Introduction

NEXORA is one workspace for thinking, researching, writing, building and getting things done. You can ask it something, give it a goal, or hand it a document. NEXORA works out the objective, plans the steps and uses the right tools. It asks for your approval before anything external or destructive happens, then reports back what it did and what it produced.

It runs on the models you choose: OpenAI, Anthropic Claude, Google Gemini, any OpenAI-compatible server, or **fully local models through Ollama** with no cloud access at all.

## 2. Vision and Mission

**Vision.** A personal intelligence system that is genuinely useful, trustworthy by design, and yours. It runs on your infrastructure, uses the models you pick, and keeps your memories under your control.

**Mission.**
- **Accuracy first.** NEXORA says when it doesn't know. It cites the sources it actually read, labels claims as verified, estimate, opinion or outdated, and never invents URLs or citations.
- **Privacy by default.** NEXORA remembers nothing without your consent. Credentials, memories and files are encrypted. A local-only privacy mode is available.
- **Safe autonomy.** Agents act, but safety rules are enforced in code: external or destructive actions wait for your approval, and financial actions are never executed.
- **Honesty about capability.** If a feature needs a model, API or service that isn't configured, NEXORA says so clearly instead of pretending.

## 3. Features

| Workspace | What it does |
|---|---|
| **AI Chat** | <ul><li>Streaming replies with stop and regenerate.</li><li>Conversation history with search, pinning and export (MD/PDF/DOCX/TXT).</li><li>Modes: general, writing, coding, research, data, planning.</li><li>Model selector with automatic fallback.</li><li>File and image attachments.</li><li>Optional web search and knowledge-base grounding with citations.</li><li>Markdown with syntax highlighting and copy buttons.</li><li>Understands English, **Bengali (বাংলা)** and **Banglish**, including mixed messages.</li></ul> |
| **Memory Center** | <ul><li>Categories: long-term, preferences, personal knowledge, project and important information.</li><li>Short-term context comes from a rolling conversation summary.</li><li>"Remember that…" / "forget…" commands.</li><li>Suggestions that you approve or reject.</li><li>Duplicate and update detection.</li><li>Sensitive-topic gating; passwords, card, bank and ID numbers and API keys are refused.</li><li>View, edit, delete, search, export and clear.</li><li>Conversation and task history.</li></ul> |
| **Agent Workspace** | <ul><li>Agent types: research, writing, coding, data analysis, productivity, file management, automation and planning, plus a general agent.</li><li>Agents plan with validated tool use, can require your plan approval, and pause for approval of external or destructive steps (you see the exact arguments).</li><li>Retries for safe operations and one bounded re-plan.</li><li>Verification against the objective, a completion report, downloadable files and a live execution log.</li></ul> |
| **Research Center** | <ul><li>Multi-query web search (Tavily, Brave or SearXNG).</li><li>SSRF-safe page and PDF reading and multi-source synthesis.</li><li>Each claim is labelled *verified (2+ independent sources)*, *single source*, *estimate*, *opinion*, *outdated* or *unverified*.</li><li>Sources with credibility heuristics, gaps, and export to PDF/DOCX/MD.</li></ul> |
| **Voice Assistant** | <ul><li>Browser or server speech-to-text and text-to-speech, in English and Bengali.</li><li>Push-to-talk and hands-free mode with silence detection.</li><li>Interruption (barge-in), voice choice and speed, spoken notifications.</li><li>Voice commands ("add task …", "open tasks", "agent: …").</li><li>Optional experimental wake word ("Hey NEXORA").</li></ul> |
| **Knowledge Base** | <ul><li>Upload PDF, DOCX, XLSX, PPTX, CSV, TXT/MD, JSON, HTML, images (OCR) and audio/video (transcribed).</li><li>Organised in collections; semantic or keyword hybrid search.</li><li>Answers cite the document and page.</li><li>Document tools: summarise, extract, Q&A, compare two versions.</li><li>Image understanding, OCR, and audio/video summaries.</li></ul> |
| **Writing Studio** | <ul><li>Emails, messages, reports, assignments, research papers, blogs, social posts, proposals, documentation and presentations.</li><li>Tone, style, length, language and audience.</li><li>Rewrite, grammar, summarise, expand, shorten, change tone and translate.</li><li>Export to **PDF, DOCX, XLSX, PPTX, TXT, Markdown** (files are generated with real libraries and verified by round-trip tests).</li></ul> |
| **Coding Workspace** | <ul><li>Coding-mode chat.</li><li>Isolated sandbox for Python, JavaScript and Bash.</li><li>Import repositories from a zip or GitHub.</li><li>Repository analysis and codebase Q&A with file and line references.</li><li>Multi-file edit proposals as diffs that you accept, then export.</li></ul> |
| **Data Analysis** | <ul><li>Upload CSV, Excel or JSON.</li><li>Automatic profiling: types, missing values, outliers, correlations and trends.</li><li>Cleaning operations and charts (Matplotlib).</li><li>Baseline models (scikit-learn) with a held-out test set.</li><li>Plain-language explanation and reports (PDF/DOCX/XLSX/MD).</li></ul> |
| **Automation Center** | <ul><li>Workflow builder: manual, cron, interval and webhook triggers.</li><li>Actions, conditions, retries and error routing.</li><li>Actions include web research, website monitors, AI transforms, reports, tasks, notifications, HTTP requests and email.</li><li>Run history; external actions ask for approval unless you explicitly pre-approve them (audit-logged).</li></ul> |
| **Task Manager** | <ul><li>Tasks, projects, goals and habits (with streaks), reminders.</li><li>Today dashboard.</li><li>**Week planner** that schedules tasks around your working hours, calendar events and deadlines, and flags conflicts.</li><li>Google Calendar read access; writes only with your approval.</li></ul> |
| **Settings** | <ul><li>Providers and models, your own API keys (encrypted) and usage monitoring.</li><li>Capability overview.</li><li>Privacy mode.</li><li>Integrations: Google Calendar, SMTP, GitHub.</li><li>Sessions, security log, password, data export and account deletion.</li></ul> |

## 4. Screenshots

No screenshots are included yet. They will be added only from a real running instance, never mock-ups. See [screenshots/README.md](screenshots/README.md).

## 5. Architecture

```
Next.js frontend ──REST / SSE / WebSocket──▶ FastAPI backend ──▶ PostgreSQL · Redis · encrypted file storage
                                                 │
                     ┌───────────────────────────┼─────────────────────────────┐
                ai_engine                  automation engine          document_processing
   providers · RAG · embeddings ·        cron · conditions ·          extract · generate ·
   orchestration · prompt defences        approvals · history           compare
                     │
     Ollama (local) · OpenAI · Anthropic · Gemini · OpenAI-compatible
                                                 │
                         sandbox container (internal network, no internet)
```

Full details, diagrams and the directory structure are in [docs/architecture.md](docs/architecture.md).

## 6. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, React 18, TypeScript, Tailwind CSS, react-markdown + highlight.js, Vitest |
| Backend | Python 3.11+, FastAPI, SQLAlchemy 2 (async), Alembic, Pydantic v2, httpx |
| AI | Provider adapters for OpenAI-compatible APIs, Anthropic, Gemini and Ollama; in-house agent orchestration; hybrid RAG |
| Data | PostgreSQL 16 (SQLite in tests), Redis 7 (optional), NumPy vector scoring |
| Documents | PyMuPDF/pypdf, python-docx, openpyxl, python-pptx, ReportLab, Tesseract OCR, ffmpeg |
| Analysis | pandas, NumPy, Matplotlib, scikit-learn |
| Security | bcrypt, PyJWT, cryptography (Fernet) |
| DevOps | Docker, docker compose, GitHub Actions (ruff, pytest, pip-audit, ESLint, tsc, Vitest, npm audit, gitleaks) |

## 7. Installation Instructions

**Prerequisites:** Docker and docker compose. For a local install without Docker you need Python 3.11+, Node 20+ and PostgreSQL 14+.

```bash
git clone https://github.com/<you>/nexora-ai.git
cd nexora-ai
cp .env.example .env
python3 scripts/check_env.py .env      # tells you what is missing
```

Edit `.env`: set `SECRET_KEY`, `ENCRYPTION_KEY` (two different random values), `POSTGRES_PASSWORD`, `SANDBOX_TOKEN` and at least one AI provider. Then follow the [Docker setup](#12-docker-setup), or for a local install:

```bash
scripts/setup.sh   # venv, dependencies, migrations
scripts/dev.sh     # backend :8000, frontend :3000
```

Open http://localhost:3000 and create an account. Emails listed in `ADMIN_EMAILS` become administrators.

## 8. Environment Configuration

All configuration lives in `.env` in the repository root. It is git-ignored, so **never commit it**. `.env.example` documents every variable. The key ones:

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | ✅ | `postgresql+asyncpg://user:pass@host:5432/nexora` |
| `SECRET_KEY` | ✅ | JWT signing key, at least 32 random characters |
| `ENCRYPTION_KEY` | ✅ | Encrypts credentials, memories and files at rest. Must be different from `SECRET_KEY`. Back it up: losing it makes encrypted data unreadable |
| `OLLAMA_BASE_URL` / `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` / `GEMINI_API_KEY` / `COMPAT_BASE_URL` | at least one | AI providers. Model names are configuration, not code |
| `SEARCH_PROVIDER` + key | optional | `tavily`, `brave` or `searxng` for web research |
| `SANDBOX_TOKEN` | optional | Enables code execution in the sandbox container |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | optional | Google Calendar |
| `OPENAI_STT_MODEL` / `OPENAI_TTS_MODEL` | optional | Server-side voice (any compatible endpoint, including local Whisper servers) |
| `PDF_FONT_PATH` | optional | Unicode TTF so generated PDFs can contain Bengali |
| `NEXT_PUBLIC_API_URL` | frontend | Public API URL. **Never put secrets in `NEXT_PUBLIC_*`.** |

Users can also add **their own** provider API keys in Settings. These are encrypted and are never returned to the browser.

## 9. Local AI Setup

```bash
ollama pull llama3.1 && ollama pull nomic-embed-text   # optional: ollama pull llava (vision)
```
Set `OLLAMA_BASE_URL`, `OLLAMA_MODEL` and `OLLAMA_EMBEDDING_MODEL`, then turn on **Settings → Privacy & safety → Privacy mode** so only local models ever see your data. LM Studio, vLLM, llama.cpp and other OpenAI-compatible local servers also work through `COMPAT_BASE_URL`. The full guide is in [docs/local-ai.md](docs/local-ai.md).

## 10. API Configuration

| Capability | What it needs | If missing |
|---|---|---|
| Chat, agents, writing, analysis text | Any chat provider | The UI shows "No AI provider configured" |
| Image understanding | A vision-capable model (GPT-4o-class, Claude, Gemini, or an Ollama vision model) | Falls back to OCR text, or explains what's needed |
| Semantic search | An embedding model (OpenAI, Gemini, Ollama, compatible) | Local keyword vectors are used and labelled "(keyword)" |
| Server speech-to-text and TTS | `OPENAI_STT_MODEL` / `OPENAI_TTS_MODEL` on an OpenAI-compatible endpoint | Browser speech engine |
| Web research | `SEARCH_PROVIDER` + key/URL | Research is disabled with a clear message |
| OCR | Tesseract (included in the backend image) | Vision model fallback |
| Video summaries | ffmpeg (included in the backend image) + STT model | Error explains the requirement |
| Code execution | Sandbox service + `SANDBOX_TOKEN` | Execution is disabled; code is never run on the host |
| Calendar | Google OAuth client | Planner works without calendar events |
| Email actions | The user's SMTP account (Settings → Integrations) | Email steps fail with an explanation |

**Settings → AI providers → "What works right now"** shows the live status. The API reference is in [docs/api.md](docs/api.md); interactive docs are at `/docs` outside production.

## 11. Usage Guide

- **Chat:**
  - Pick a mode and a model, or leave it on *Auto* for fallback.
  - Attach files or images.
  - Toggle **Web search** or **Knowledge base** for cited answers.
  - Type in English, বাংলা or Banglish.
- **Memory:**
  - Say *"Remember that I prefer concise answers"*.
  - Approve suggestions as they appear.
  - Manage everything in the Memory Center.
- **Agents:**
  - Describe an objective, for example *"Research the top 10 AI automation tools and create a professional comparison report"*.
  - Review the plan and approve any external steps.
  - Download the result.
- **Knowledge base:**
  - Upload files into collections.
  - Ask questions; answers cite `[S1]` with document and page.
- **Planning:** go to Tasks → Week planner → *Plan my week*. Review the plan and conflicts, then apply it. Adding it to Google Calendar is optional and needs your explicit tick.
- **Automations:**
  - Start from a template (weekly briefing, website monitor, webhook → task, email digest), adjust it, enable it and watch the run history.
  - Approve external steps when asked.
- **Voice:**
  - Press the mic, or enable hands-free mode.
  - In hands-free mode, talk over the assistant to interrupt it (or press the mic).
  - Try *"add task call the bank"*.

## 12. Docker Setup

```bash
cp .env.example .env    # then edit it
docker compose up --build                     # uses Ollama on your host if it is running
docker compose --profile ollama up --build    # also runs Ollama in a container (set OLLAMA_BASE_URL_DOCKER=http://ollama:11434)
```

| Service | Port | Notes |
|---|---|---|
| frontend | 3000 | Next.js standalone build |
| backend | 8000 | Runs `alembic upgrade head` on start; includes Tesseract (English and Bengali) and ffmpeg |
| postgres | internal | persistent volume `pgdata` |
| redis | internal | rate limits and scheduler lock |
| sandbox | internal | **No internet** (internal network), read-only filesystem, no capabilities, memory/CPU/PID limits |
| ollama | 11434 | only with `--profile ollama` |

For production:
- Set `ENVIRONMENT=production`.
- Use HTTPS behind a reverse proxy.
- Set real `CORS_ORIGINS`, `FRONTEND_URL` and `PUBLIC_API_URL`.
- Back up `pgdata`, `storage` and your `ENCRYPTION_KEY`.

## 13. Security and Privacy

- **Accounts:** bcrypt passwords, revocable sessions, login lockout, rate limits.
- **Data separation:** strict per-user data isolation; an admin role (API only for now) manages users and views the global audit log.
- **Encryption:** credentials, OAuth tokens, memories and files are encrypted at rest with a dedicated key. Secrets never reach the frontend.
- **Agent safety:**
  - Agents only use allow-listed tools.
  - External and destructive actions require approval of the exact arguments.
  - Financial actions are never executed.
  - Third-party text is wrapped as untrusted data to blunt prompt injection.
- **Network protection:** SSRF protection on every outbound fetch.
- **Code execution:** only in the isolated sandbox.
- **Memory consent:** nothing is stored without consent; sensitive topics need explicit approval; secrets and ID numbers are refused.
- **Your data:** privacy mode keeps everything on local models. Audit logs, full data export and account deletion are available.

Full details, including known limitations, are in [docs/security.md](docs/security.md). Report vulnerabilities via [SECURITY.md](SECURITY.md).

## 14. Roadmap

All 12 development phases (architecture → conversational AI → providers → memory → agents → research and knowledge base → voice and multimodal → productivity and writing → coding and data → automation → security and performance → testing and release) have working functionality in v0.1. Phases 11–12 are still partial.

Next up:
- pgvector for very large knowledge bases
- a durable job queue
- GitHub PR creation
- Gmail/Outlook OAuth
- a Tauri desktop app ([design notes](docs/desktop.md))
- server-side wake word
- a drag-and-drop workflow canvas

The status per phase is in [docs/roadmap.md](docs/roadmap.md).

### Verification status

| Area | Status |
|---|---|
| Provider adapters (payload formats for OpenAI, Anthropic, Gemini, Ollama), fallback, vision routing, privacy mode | ✅ unit-tested with a scripted provider |
| Agent engine: plan validation, approvals, rejection, financial block, retries, re-planning, untrusted-data wrapping, cancel | ✅ unit-tested |
| RAG (chunking, BM25 + vector hybrid, Bengali), prompt-injection defences, language detection | ✅ unit-tested |
| Memory policy (secret/ID refusal, sensitive topics, remember/forget parsing incl. Bengali, dedupe/update) | ✅ unit-tested |
| Document generation and extraction for all 6 formats (round-trip), spoofed-file rejection | ✅ unit-tested |
| Automation (cron, sandboxed expressions, branching, approvals, error modes, loop guard), week planner, data analysis | ✅ unit-tested |
| Sandbox limits (timeout, memory, file handling) | ✅ tested as a local process. Container isolation is defined in compose but not exercised by the tests |
| API end-to-end (auth/sessions/lockout, chat streaming + memory, user isolation, knowledge RAG, agent approvals, webhooks, exports, privacy mode) | Written in `tests/test_api.py`; runs in CI (needs the full dependency set) |
| Frontend | Unit tests for the API client/SSE parser, Markdown sanitising and UI components; lint, typecheck and build run in CI |
| Live calls to OpenAI, Anthropic, Gemini, Ollama, search APIs, Google Calendar, SMTP, GitHub | ⚠️ implemented against the providers' public API docs but **not yet exercised against the live services** |

## 15. Contribution Guidelines

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). The core rules:
- no simulated features or fabricated data
- safety enforced in code (risk levels, approvals)
- per-user isolation with tests
- memory only with consent
- never commit secrets

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## 16. License

[MIT](LICENSE) © NEXORA AI contributors.

## 17. Disclaimer

NEXORA AI is provided **as is**, without warranty of any kind.

- AI models can be wrong, incomplete or out of date, even when they cite sources. Verify important information, especially medical, legal, financial and safety-related content. NEXORA is **not** a substitute for professional advice.
- Research labels ("verified", "estimate", …) and source credibility scores are heuristics, not guarantees of truth.
- Agents and automations act on your behalf **only within the permissions and approvals you grant**. Review approval requests carefully; you are responsible for actions you approve, including emails sent and calendar events created.
- When you use cloud AI providers or web search, your prompts and content are sent to those third parties under their terms. Use privacy mode with local models for sensitive data.
- Generated code may contain bugs or vulnerabilities. Review it before using it outside the sandbox.
- You are responsible for complying with the terms of the AI providers, APIs and websites you connect, and with applicable laws.
