# PRD: `chatbot-lab`, a production-grade GenAI chatbot (learning + portfolio project)

| | |
|---|---|
| **Status** | Draft v1 |
| **Owner** | Me (the human who builds everything) |
| **Last updated** | 3 Dec 2026 |
| **Scope of this document** | Chatbot only. RAG and Agentic AI get their own PRDs later, but this design leaves hooks for them (see §13). |
| **Companion doc** | `architecture.md` (the "how"; this file is the "what" and "why") |

---

## 1. Problem and vision

I want to prove I can build GenAI systems the way a real team ships them, not just a notebook or a Streamlit toy. A recruiter or hiring manager who opens my repo should see:

1. a working, publicly reachable chatbot,
2. engineering discipline (linting, tests, containers, CI/CD, auth, caching, observability),
3. evidence that I understand *why* each piece exists and what it costs.

The project is built in **two segments**:

- **Segment A: Essential basics.** A small, correct, containerised chatbot running on a free host.
- **Segment B: Production grade.** The same chatbot hardened with CI/CD, real auth, Redis caching (exact + semantic), observability (LangSmith), cost guardrails, and a proper frontend replacing Streamlit.

The same codebase later grows into RAG (Segment C) and Agentic AI (Segment D). Those are out of scope here.

## 2. Goals and non-goals

### Goals
- G1. Learn the full lifecycle: code → test → container → CI/CD → cloud → observe → improve.
- G2. Run the whole thing at **≈ $0/month** using free tiers, with hard guardrails so a bug cannot create a surprise bill.
- G3. Produce portfolio artifacts: live demo URL, clean README, architecture diagram, short write-ups, a demo video.
- G4. Keep the design extensible so RAG and agents are *additions*, not rewrites.

### Non-goals (for this PRD)
- Training or fine-tuning models.
- Multi-tenant SaaS features (billing, orgs, roles beyond a single user type).
- Handling real user PII or any regulated data.
- Self-hosting LLMs (cost and complexity; free hosted APIs are used instead).
- High availability / multi-region. Free tiers cannot honestly promise it, and the docs will say so.

## 3. Audience

| Persona | What they need |
|---|---|
| **Me (primary)** | A structured path with clear "done when" criteria, so I learn by building rather than by copying. |
| **Reviewer / recruiter** | A 2-minute skim: live link, screenshots, architecture diagram, CI badge, test + coverage badge. |
| **Technical interviewer** | Depth: I can explain every design decision, tradeoff, and failure mode (see §4 and ADRs in `architecture.md`). |
| **End user (demo)** | Sign in, chat with streaming responses, see conversation history, fast replies on repeated questions. |

## 4. Learning contract: how AI is allowed to help

The point of the project is *my* skill, so the rules are explicit.

**AI may be used to**
- explain concepts, error messages, and docs in plain language,
- review code *I wrote* and point out bugs, smells, and missing tests,
- suggest test cases and edge cases I missed,
- act as a rubber duck and as an interviewer ("ask me 5 questions about my caching design"),
- compare options and list tradeoffs.

**AI may not**
- write whole modules, Dockerfiles, workflows, or tests that I then paste in without understanding,
- make architecture decisions for me (it can argue sides; I decide and record it as an ADR).

**Working rules**
1. **30-minute rule.** Try for 30 minutes (docs, logs, debugger) before asking AI. When asking, ask for a *hint* first, the *solution* last.
2. **Explain-it test.** I must be able to explain every line I commit, out loud, without looking at it. If not, I delete it and rewrite it after learning.
3. **Teach-back log.** After each milestone I write 5–10 lines in `docs/learning-log.md`: what I built, what broke, what I'd do differently.
4. **Typed by me.** Commits are small, frequent, and mine. The git history should read like a person learning, not like a code dump.
5. **Interview drill.** At the end of each milestone, ask AI to quiz me on it, then record weak spots as follow-up tasks.

## 5. Scope overview

```
Segment A: Essential basics          Segment B: Production grade
──────────────────────────────       ───────────────────────────────────────────────
A0 Setup & tooling                   B1 Quality gates + CI (GitHub Actions)
A1 FastAPI backend (chat + stream)   B2 Real auth (JWT) + Postgres + chat history
A2 Streamlit UI via `requests`       B3 Redis: exact cache + rate limiting
A3 Tests (pytest, smoke) + ruff      B4 Redis: semantic cache
A4 Docker + docker-compose           B5 Observability (structured logs, LangSmith)
A5 Deploy container on free host     B6 CD to Google Cloud Run (smoke-gated, rollback)
                                     B7 Replace Streamlit with a real frontend
                                     B8 Hardening, docs, demo
```

Indicative effort (part-time, learning pace, not a promise): **A ≈ 1–2 weeks**, **B ≈ 5–7 weeks**.

## 6. Functional requirements

Priority: **P0** = must have in that segment, **P1** = should, **P2** = stretch.

### Segment A

| ID | Requirement | Pri |
|---|---|---|
| FA-1 | `POST /v1/chat` accepts a message list + options and returns an assistant reply. | P0 |
| FA-2 | Streaming variant over Server-Sent Events (tokens arrive incrementally). | P0 |
| FA-3 | `GET /healthz` for liveness. | P0 |
| FA-4 | Access protected by an API key header (static key from env var). | P0 |
| FA-5 | LLM provider is configurable by env (provider/model/base URL), behind an interface. | P0 |
| FA-6 | Streamlit UI calls the API **only via HTTP using `requests`** (no direct LLM calls from the UI). | P0 |
| FA-7 | UI shows streaming output, keeps history for the browser session, has a "clear chat" button. | P0 |
| FA-8 | UI sidebar: system prompt, temperature, model selector (from allow-list). | P1 |
| FA-9 | Input validation and limits (max message length, max messages, max output tokens). | P0 |
| FA-10 | Clear error responses (401, 422, 429, 502/504 for upstream failures) with a consistent JSON shape. | P0 |
| FA-11 | Both services run in Docker; `docker compose up` starts the full stack locally. | P0 |
| FA-12 | Containers deployed to a free host with a public URL. | P0 |

### Segment B

| ID | Requirement | Pri |
|---|---|---|
| FB-1 | CI on every PR: ruff lint + format check, type check, unit tests with coverage gate, dependency audit, Docker build, image vulnerability scan. | P0 |
| FB-2 | CD on merge to `main`: build image → push → deploy as a no-traffic revision → run smoke tests against it → promote traffic → auto-rollback on failure. | P0 |
| FB-3 | User signup/login with hashed passwords; short-lived JWT access token (+ refresh token, P1). Static API key removed from user flows. | P0 |
| FB-4 | Conversations and messages persisted per user in Postgres; list, open, rename, delete. Users can only see their own data. | P0 |
| FB-5 | **Exact cache** in Redis: identical request (same model, params, normalised messages) returns instantly with `X-Cache: HIT-EXACT`. | P0 |
| FB-6 | **Semantic cache** in Redis: a *similar* single-turn question returns a cached answer if similarity ≥ threshold, with `X-Cache: HIT-SEMANTIC`. Scoped per user (no cross-user leakage). | P0 |
| FB-7 | Per-user and per-IP rate limiting backed by Redis. | P0 |
| FB-8 | Cache bypass option (`Cache-Control: no-cache` or a UI toggle) so I can compare cached vs. fresh answers. | P1 |
| FB-9 | LangSmith tracing of every LLM call (latency, tokens, cache status, model) with input redaction available. | P0 |
| FB-10 | Structured JSON logs with request IDs; `GET /readyz` checks Redis + DB. | P0 |
| FB-11 | Provider fallback (primary → secondary) on 429/5xx, with timeouts and bounded retries. | P1 |
| FB-12 | Small LangSmith eval set (~20 prompts) run on demand/nightly to catch quality regressions. | P1 |
| FB-13 | New frontend (Next.js + TypeScript) replaces Streamlit: login, streaming chat, history sidebar, cache-status badge, light/dark. | P0 |
| FB-14 | Cost guardrails: GCP budget alert, `max-instances`, token and request caps, no payment method on services that would auto-bill (see §8). | P0 |
| FB-15 | Google OAuth sign-in. | P2 |
| FB-16 | Load test (k6 or Locust) with a short written result. | P2 |

## 7. Non-functional requirements (targets, measured, not guessed)

| Area | Target |
|---|---|
| **Latency** | Time-to-first-token p95 < 2.5 s on a warm instance (provider-dependent). Exact-cache hit < 150 ms server time. Semantic-cache hit < 500 ms. |
| **Cold start** | Documented honestly. Free hosts sleep; the UI shows a "waking up the server…" state rather than failing. |
| **Quality gates** | Ruff clean; type check clean; ≥ 80% coverage on `app/` (excluding thin glue); zero known high/critical CVEs in image at merge. |
| **CI speed** | < 6 min per PR run (use dependency + Docker layer caching). |
| **Image** | API image < 250 MB, non-root, no secrets baked in, has `HEALTHCHECK`. |
| **Security** | Passwords hashed with argon2/bcrypt; JWT expiry; CORS allow-list; secrets only via env/secret manager; rate limits on auth and chat endpoints. |
| **Reliability** | Graceful degradation: Redis down → serve uncached (fail-open for cache, fail-closed for auth). Upstream LLM error → clean 502 with retry hint. |
| **Observability** | Every request has a request ID in logs and in the LangSmith trace metadata. Cache hit rate and token usage visible. |
| **Reproducibility** | Fresh clone → `docker compose up` works with only a `.env`. Lockfile committed. |
| **Cost** | Monthly bill ≈ $0 with alerts that fire before any real spend. |

## 8. Constraints: the free-tier budget

Facts below were checked on **3 Dec 2026**. Free tiers change often, so re-verify on the day you start each milestone and record the date in the README.

| Need | Choice | Free-tier facts (as checked) | Watch out for |
|---|---|---|---|
| LLM | Google Gemini API (primary), Groq (secondary) | Both have free tiers without a paid plan; limits are per model and change; third-party trackers disagree on exact numbers, so read each provider's rate-limit page. | Free-tier data-use terms (don't send anything sensitive). Quotas can be cut without notice, so keep the provider swappable. |
| Host, Segment A | Render (Docker web service) | Free web services; 750 free instance hours per workspace per month; spins down after 15 min idle and takes about a minute to wake; ephemeral filesystem; no card needed to start. | Cold start. Local files and SQLite vanish on restart. Free Render Postgres expires after 30 days, so don't build on it. |
| Host, Segment B | Google Cloud Run | Always-free monthly quota includes 2M requests plus free vCPU-seconds and GiB-seconds (exact amounts depend on billing mode and are listed on the pricing page); scales to zero. | Requires a billing account (card). Set budget alerts and `max-instances` on day one. Free quota is computed on Tier-1 region pricing, so a Tier-2 region burns it faster. |
| Redis | Local `redis:8` container in dev; Redis Cloud free (30 MB) or Upstash free in prod | Upstash free: 500K commands/month, 256 MB, 1 database; adding a payment method moves the account to pay-as-you-go. | **Check whether the free instance you pick supports vector search** (needed for the semantic cache). If not, keep exact cache + rate limiting on it and run semantic cache elsewhere (see `architecture.md` ADR-6). Every chat request costs several Redis commands, so budget against 500K/month. |
| Postgres (B2) | Neon or Supabase free tier | Not re-verified in this research. | Check limits and sleep/pause behaviour on the day. |
| Tracing | LangSmith Developer plan | 1 seat, 5K base traces/month, 14-day retention. | Adding a card lifts the cap and bills overage. Don't add one; use the usage-limit setting; sample traces if needed. |
| CI/CD | GitHub Actions | Free minutes for public repos. | Keep the repo public for the portfolio; never commit secrets. |
| Frontend host (B7) | Vercel Hobby or Cloudflare Pages | Not re-verified in this research. | Check terms (hobby plans are usually non-commercial). |
| ~~Hugging Face Docker Spaces~~ | **Rejected** | Creating Docker/Gradio Spaces that run on compute now requires a paid plan; only static Spaces are free. | Don't plan on it. |

**Guardrail philosophy:** every paid-capable service gets a cap *and* an alert. Services that bill automatically when you add a card (LangSmith, Upstash) stay card-less.

## 9. Milestones, tasks, and "done when"

Each milestone has **Learn** (concepts to understand first), **Build** (what I do), and **Done when** (objective exit check). Tick boxes in this file as I go.

---

### Segment A: Essential basics

#### A0: Setup and tooling
**Learn:** git workflow (trunk-based, short branches), virtualenvs, `uv` or `pip-tools` lockfiles, `.env` vs. secrets, `pyproject.toml`, pre-commit.
**Build**
- [ ] Create public GitHub repo `chatbot-lab` with the layout from `architecture.md` §6
- [ ] Python 3.14 + dependency manager with a lockfile
- [ ] `ruff` configured (lint + format) in `pyproject.toml`; `pre-commit` runs it on commit
- [ ] `.gitignore`, `.env.example`, `.dockerignore`, `README` skeleton, `Makefile` (or `justfile`) with `lint`, `test`, `run`
- [ ] Get API keys (Gemini, Groq); store only in local `.env`

**Done when:** `make lint` passes on an empty-but-structured repo; a secret committed by mistake would be caught (try `gitleaks` locally); first commit is on `main`.

#### A1: FastAPI backend
**Learn:** ASGI, FastAPI dependency injection, Pydantic v2 models, `pydantic-settings`, async I/O, SSE format, HTTP status semantics, timeouts and retries.
**Build**
- [ ] `GET /healthz`
- [ ] Provider interface (`LLMProvider`) + one OpenAI-compatible implementation, selected via env
- [ ] `POST /v1/chat` non-streaming (FA-1)
- [ ] Streaming via SSE (FA-2) with a final `done` event carrying token usage
- [ ] API-key auth dependency (FA-4)
- [ ] Validation limits and uniform error JSON (FA-9, FA-10)
- [ ] Upstream timeout + one bounded retry on 429/5xx

**Done when:** `curl` hits all endpoints correctly; wrong key → 401; oversize input → 422; killing the network → clean 502/504, not a stack trace.

#### A2: Streamlit UI using `requests`
**Learn:** Streamlit rerun model and `session_state`, `requests.Session`, `stream=True`, parsing SSE lines, handling connection errors.
**Build**
- [ ] Chat UI with history in `session_state` (FA-7)
- [ ] Streaming render through `requests` → `st.write_stream` (FA-6)
- [ ] Sidebar controls (FA-8), "clear chat"
- [ ] Friendly states: "waking up the server…", error banner with retry
- [ ] `API_BASE_URL` and key from env, never hard-coded

**Done when:** I can hold a multi-turn conversation locally with visible token streaming; the UI never imports an LLM SDK.

#### A3: Tests and lint discipline
**Learn:** pytest fixtures, markers, `TestClient`/`httpx.AsyncClient`, FastAPI `dependency_overrides`, fakes vs. mocks, what a smoke test is (and isn't).
**Build**
- [ ] Unit tests with a **fake provider** (no network, no quota)
- [ ] Tests: auth, validation, error mapping, streaming event order, settings parsing
- [ ] `@pytest.mark.smoke` tests that run against any base URL (`--base-url`): health, 401 without key, one real short chat, streaming returns a `done` event
- [ ] Coverage report locally (gate comes in B1)

**Done when:** `pytest -m "not smoke"` passes offline in < 30 s; `pytest -m smoke --base-url http://localhost:8000` passes against the running stack.

#### A4: Docker
**Learn:** images vs. containers, layers and cache order, multi-stage builds, non-root users, `HEALTHCHECK`, `.dockerignore`, env vs. build args, compose networking.
**Build**
- [ ] `Dockerfile` for API (multi-stage, slim base, non-root, healthcheck)
- [ ] `Dockerfile` for UI
- [ ] `docker-compose.yml` (api + ui; Redis added in B3)
- [ ] Container reads port from `$PORT`; logs go to stdout
- [ ] Record image size and build time in README

**Done when:** `docker compose up --build` from a clean clone with only `.env` gives a working chatbot; image size is documented; container runs as non-root (`docker exec … id`).

#### A5: Deploy on a free host
**Learn:** 12-factor config, how PaaS builds/starts containers, health checks, cold starts, secrets in dashboards, CORS if relevant.
**Build**
- [ ] Deploy API and UI as Docker web services on Render (free); set env vars in the dashboard
- [ ] UI points to the API's public URL
- [ ] Run smoke tests against the live URL
- [ ] README: live link, screenshot, "first load may take ~1 min (free tier)" note

**Done when:** a stranger can open the URL, chat, and see streaming; smoke suite is green against production; **Segment A exit review** is written in `docs/learning-log.md`.

> Note: because Render's free instances sleep and the UI → API chain can cold-start twice, the UI's "waking up" message and a retry-with-backoff in the API client are part of the done criteria, not polish.

---

### Segment B: Production grade

#### B1: Quality gates and CI
**Learn:** GitHub Actions (jobs, caching, matrices, secrets, environments), branch protection, type checking (mypy/pyright), `pip-audit`, Trivy, coverage gates, Dependabot/Renovate.
**Build**
- [ ] Workflow on PR: `ruff check`, `ruff format --check`, type check, `pytest -m "not smoke" --cov` with gate ≥ 80%, `pip-audit`, `docker build`, Trivy scan
- [ ] Dependency + Docker layer caching to meet the CI-time target
- [ ] Branch protection on `main`: PR required, checks required
- [ ] Dependabot (or Renovate) enabled; CI badge + coverage badge in README
- [ ] Secret scanning (`gitleaks` action)

**Done when:** a PR with a lint error, a failing test, or a vulnerable dependency **cannot** be merged; green PR runs in < 6 min.

#### B2: Real authentication, Postgres, history
**Learn:** password hashing (argon2/bcrypt), JWT claims/expiry/rotation, OAuth2 password flow in FastAPI, SQLAlchemy 2.0, Alembic migrations, row-level ownership checks, CORS.
**Build**
- [ ] Postgres (free tier) + SQLAlchemy models + Alembic migrations (schema in `architecture.md` §12)
- [ ] `POST /v1/auth/signup`, `/login`, `/refresh`, `GET /v1/me`
- [ ] JWT dependency replaces the static API key for user traffic
- [ ] Persist conversations/messages; endpoints to list/get/rename/delete (FB-4)
- [ ] Tests: wrong password, expired token, tampered token, accessing someone else's conversation → 404
- [ ] Update Streamlit (temporarily) with a login form

**Done when:** two test users cannot see each other's data (proved by tests); migrations run from scratch in CI; password hashes are never logged or returned.

#### B3: Redis: exact cache and rate limiting
**Learn:** Redis data types, TTL, key design and namespacing, atomic ops (`INCR`/`EXPIRE`, Lua/`SET NX`), sliding-window vs. fixed-window limits, cache stampede, fail-open design.
**Build**
- [ ] Redis in `docker-compose` for dev; managed free Redis for prod
- [ ] Exact cache: deterministic key from normalised request (see `architecture.md` §10), TTL, version prefix, `X-Cache` header
- [ ] Only cache what is safe to cache (e.g. low-temperature requests); cache write after streaming completes
- [ ] Rate limiter (per user + per IP) with `429` + `Retry-After`
- [ ] Redis failure → log + continue uncached
- [ ] Tests with a real Redis in CI (service container)

**Done when:** a repeated identical question is answered in < 150 ms and visibly marked as a hit; hammering the endpoint triggers 429s; stopping Redis does not take the API down.

#### B4: Redis: semantic cache
**Learn:** embeddings, cosine similarity/distance, vector indexes (HNSW vs. flat), threshold tuning, false-positive risk, privacy scoping, embedding cost/latency.
**Build**
- [ ] Embedding provider (free API embeddings or a small local ONNX model; decide via ADR-7)
- [ ] Vector index in Redis (RedisVL `SemanticCache` or hand-rolled with RediSearch); per-user namespace
- [ ] Lookup order: exact → semantic → LLM; store on miss
- [ ] Tune the distance threshold using a labelled set of paraphrase pairs and *non*-paraphrase pairs; record precision/recall in `docs/semantic-cache-tuning.md`
- [ ] Skip semantic cache for multi-turn context-dependent prompts (design rule in `architecture.md` §10)
- [ ] Metrics: hit rate by type, saved tokens, added latency on misses

**Done when:** "What's the capital of France?" and "capital city of France?" hit; "capital of Spain?" does not; the tuning doc shows my chosen threshold with evidence; a miss adds < 300 ms overhead.

#### B5: Observability
**Learn:** structured logging, correlation IDs, traces vs. logs vs. metrics, LangSmith tracing/projects/datasets/evals, PII in traces, sampling.
**Build**
- [ ] JSON logs (`structlog` or std logging + JSON formatter) with `request_id`, `user_id` (hashed), latency, cache status
- [ ] `GET /readyz` checks Redis and DB
- [ ] LangSmith tracing around provider calls with metadata (model, cache status, request ID); input redaction flag
- [ ] Trace budget guard (sample rate or usage limit) to stay under 5K/month
- [ ] LangSmith dataset of ~20 prompts + simple evaluators (non-empty, length, contains-expected-fact, refusal check); a manual/nightly workflow runs it
- [ ] A short "how I debug a bad answer" runbook

**Done when:** I can take any user-visible request ID and find its log lines and its LangSmith trace within a minute; the eval run produces a comparable score across two prompt versions.

#### B6: CD to Google Cloud Run
**Learn:** Artifact Registry, Cloud Run revisions/traffic splitting/tags, Workload Identity Federation (keyless GitHub → GCP auth), Secret Manager, IAM least privilege, budgets and alerts, rollbacks.
**Build**
- [ ] GCP project, **budget alert first**, billing guardrails, chosen region (note the free-quota-vs-latency tradeoff)
- [ ] Artifact Registry repo with a cleanup policy (keep last N images)
- [ ] GitHub → GCP auth via Workload Identity Federation (no long-lived JSON keys)
- [ ] Service account with minimum roles; secrets in Secret Manager
- [ ] CD workflow on `main`: build → push (tag = git SHA) → `gcloud run deploy --no-traffic --tag` → smoke tests against the tagged URL → shift 100% traffic → on failure, leave traffic on the previous revision and fail the job
- [ ] Cloud Run settings: `max-instances` small, sensible concurrency, memory/CPU minimal, `min-instances=0`
- [ ] Documented manual rollback (one command) and tried once on purpose

**Done when:** merging a PR deploys with zero manual steps; a deliberately broken build is stopped by the smoke gate and never receives traffic; rollback drill is recorded.

#### B7: Replace Streamlit with a proper frontend
**Learn:** Next.js (App Router) + TypeScript, Tailwind + a component kit (e.g. shadcn/ui), consuming SSE with `fetch` streams, auth token storage tradeoffs (httpOnly cookie vs. memory), CORS, optimistic UI, accessibility basics.
**Build**
- [ ] Pages: login/signup, chat, conversation sidebar (list/rename/delete)
- [ ] Streaming message rendering, stop-generation button, markdown + code blocks with copy
- [ ] Cache-status badge (exact/semantic/miss), error and "waking up" states
- [ ] Light/dark, responsive layout, keyboard shortcuts, basic a11y pass
- [ ] Frontend CI (lint, type check, build, a few component tests, one Playwright E2E happy path)
- [ ] Deploy to a free static/edge host; update CORS allow-list; retire Streamlit (keep in `legacy/` or delete)

**Done when:** the new UI has feature parity with Streamlit plus history; Lighthouse performance and accessibility are reasonable (target ≥ 90 each); E2E test is in CI.

#### B8: Hardening, docs, demo
**Build**
- [ ] Security pass (checklist in `architecture.md` §11): headers, CORS, input limits, auth throttling, dependency pins
- [ ] Cost pass: confirm budgets, quotas, trace volume; document monthly cost = $0 (or exactly what it is)
- [ ] Optional load test (FB-16) and a one-page result
- [ ] Final README: architecture diagram, live link, screenshots/GIF, "what I'd do with budget", tradeoffs, free-tier caveats
- [ ] ADRs finalised; runbook; 2-minute demo video; one blog post or LinkedIn write-up

**Done when:** a reviewer can understand the system in 2 minutes from the README and verify engineering quality from the repo without running anything.

---

## 10. Success metrics and Definition of Done

**Project-level Definition of Done (Segment A + B)**
- [ ] Live demo URL works from a fresh browser; sign-up → chat → history → cached answer all demonstrable
- [ ] `main` is protected; CI required; CD is automatic and smoke-gated; rollback is proven
- [ ] Coverage ≥ 80% on `app/`; no high/critical CVEs at last scan
- [ ] Exact and semantic caches measurably reduce latency and LLM calls (numbers in README)
- [ ] LangSmith traces + a small eval set exist and are referenced in README
- [ ] Monthly cost within budget and alerts verified
- [ ] `docs/learning-log.md` has an entry per milestone
- [ ] I can, unprompted, walk through the architecture and defend each ADR in 10 minutes

**Learning success check:** after each segment, run an AI-led mock interview (§4 rule 5) and pass it without reading the code.

## 11. Portfolio deliverables

1. README with badges (CI, coverage), live link, architecture diagram, GIF
2. `architecture.md` + ADRs (decision log with alternatives considered)
3. `docs/semantic-cache-tuning.md` (data-backed threshold choice)
4. `docs/runbook.md` (deploy, rollback, "bad answer" debugging, free-tier limits)
5. `docs/learning-log.md`
6. 2-minute demo video + short write-up

## 12. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Free LLM quota cut or rate-limited | Chat fails | Provider abstraction + fallback (FB-11); exact/semantic cache reduces calls; clear 429 UX |
| Free-tier terms change | Surprise cost or outage | Re-verify per milestone; budgets/alerts; keep infra portable (Docker, 12-factor) |
| Surprise cloud bill | Real money | Budget alert before first deploy; `max-instances`; no card on LangSmith/Upstash; rate limits; token caps |
| Semantic cache returns a wrong answer | Quality/trust | Strict threshold from data; per-user scope; skip multi-turn; bypass toggle; log similarity score |
| Cache leaks between users | Privacy | Per-user namespace in keys and vector index; test for it explicitly |
| Cold starts feel broken | Bad demo | "Waking up" state, retries, README note; optional uptime pinger (understand tradeoffs) |
| Scope creep / never finishing | Project dies | Milestone exits are binary; P2 items only after P0/P1; ship A first |
| Over-reliance on AI | No real skill gained | §4 contract; teach-back log; mock interviews |
| Secrets leaked | Compromised keys | `.gitignore`, gitleaks (pre-commit + CI), rotate on suspicion |

## 13. Extension hooks (for later PRDs; not built now)

These design choices keep RAG and agents cheap to add:

- **Provider interface** already supports `embed()`, reused by RAG ingestion and by the semantic cache.
- **Redis with vector search** can later host the RAG index (or be replaced by pgvector, decided in the RAG PRD).
- **Conversation/message tables** carry `metadata` JSON, ready for citations, tool calls, and agent steps.
- **Prompt/chain code lives in `app/services/`**, not in route handlers, so a `rag_service` and `agent_service` can slot in beside `chat_service`.
- **SSE event types** are extensible (`token`, `done`, later `citation`, `tool_call`, `tool_result`).
- **LangSmith project structure + eval datasets** already exist, so RAG/agent evals reuse them.
- **CI/CD** is generic: new services ship through the same pipeline.

Preview of later segments:
- **Segment C (RAG):** same chatbot + ingestion pipeline, chunking, embeddings, retrieval, reranking, citations, retrieval evals, CI additions for index builds and eval gates.
- **Segment D (Agentic):** same chatbot/RAG + tool use, planning loop, memory, guardrails, tracing of multi-step runs, cost/step limits, human-in-the-loop approvals.

## 14. Decisions I must make myself (record each as an ADR)

1. Primary LLM provider/model (Gemini vs. Groq vs. others) and the fallback.
2. Segment-A host (Render, as planned) and whether to move straight to Cloud Run if a card is available.
3. Postgres provider for B2 (Neon vs. Supabase vs. other), after checking current limits.
4. Embedding approach for the semantic cache (hosted API vs. local ONNX model), and whether the managed free Redis supports vector search.
5. Frontend framework for B7 (Next.js as planned vs. Vite + React) and its host.
6. Dependency manager (`uv` suggested) and type checker (mypy vs. pyright).
