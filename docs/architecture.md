# Architecture: `chatbot-lab`

| | |
|---|---|
| **Status** | Draft v1 |
| **Last updated** | 3 Dec 2026 |
| **Companion doc** | `PRD.md` (what/why and milestones; this file is the how) |
| **Scope** | Chatbot only (Segments A and B). RAG and agents are covered only as extension points (§20). |

> This is a **design reference, not code to paste**. Snippets show contracts and shapes. I write the implementation myself (see the learning contract in the PRD). Where I choose differently from this doc, I record an ADR (§21).

---

## 1. Architecture drivers

| Driver | Consequence |
|---|---|
| **Cost ≈ $0** | Free-tier hosts, scale-to-zero, caching to cut LLM calls, hard caps and alerts. |
| **Learning value** | Real production patterns (CI/CD, auth, caches, tracing), not shortcuts. |
| **Portability** | 12-factor config, Docker everywhere, no vendor SDK lock-in in core code. |
| **Free-tier volatility** | LLM behind an interface; infra reproducible; ADRs record why a vendor was chosen. |
| **Extensible to RAG/agents** | Service layer separate from HTTP layer; extensible event/metadata formats. |
| **Honesty** | Cold starts, quotas, and limits are documented, not hidden. |

## 2. Tech stack summary

| Layer | Choice |
|---|---|
| Language | Python 3.14 |
| API | FastAPI + Uvicorn, Pydantic v2, `pydantic-settings` |
| HTTP clients | `requests` in the Streamlit UI; `httpx` (async) in the API for provider and embedding calls |
| LLM access | OpenAI-compatible HTTP interface (Gemini and Groq both offer compatible endpoints; verify on the day) |
| UI (A, early B) | Streamlit |
| UI (B7) | Next.js + TypeScript + Tailwind + a component kit |
| Cache / rate limit | Redis (exact cache, semantic cache via vector index, limiter) |
| DB (B2+) | Postgres + SQLAlchemy 2.0 + Alembic |
| Auth | Static API key (A) → argon2/bcrypt + JWT (B) |
| Lint/format | Ruff (+ pre-commit) |
| Types | mypy or pyright |
| Tests | pytest (+ pytest-asyncio, pytest-cov), `@pytest.mark.smoke` |
| Containers | Docker multi-stage, docker compose |
| CI/CD | GitHub Actions |
| Hosting | Render (A) → Google Cloud Run (B); frontend on a static/edge host |
| Observability | `structlog` JSON logs + LangSmith |
| Secrets | `.env` locally; host dashboard (A); GitHub Environments + GCP Secret Manager (B) |

## 3. System context

```mermaid
flowchart LR
    U[User browser]
    FE[Frontend<br/>Streamlit → Next.js]
    API[FastAPI API]
    LLM[(LLM providers<br/>Gemini / Groq)]
    R[(Redis<br/>cache + limiter + vectors)]
    PG[(Postgres<br/>users + history)]
    LS[(LangSmith<br/>traces + evals)]
    GH[GitHub Actions]
    GCP[Cloud Run + Artifact Registry]

    U --> FE --> API
    API --> LLM
    API --> R
    API --> PG
    API -.traces.-> LS
    GH -->|build, test, deploy| GCP
    GCP -.hosts.-> API
```

## 4. Two target architectures

### 4.1 Segment A (essential)

```mermaid
flowchart LR
    B[Browser] --> ST[Streamlit container]
    ST -->|requests + API key| API[FastAPI container]
    API --> P[LLM provider]
```

- Stateless API; the **UI owns the conversation** in `session_state` and sends the full message list each call.
- No database, no cache. Hosted as two Docker services on a free PaaS.
- Static API key lives in the UI's environment (acceptable only because there is no per-user data; it is *not* real auth, and the docs say so).

### 4.2 Segment B (production grade)

```mermaid
flowchart TB
    subgraph Client
      FE[Next.js frontend]
    end
    subgraph "Cloud Run service: api"
      MW[Middleware<br/>request-id, CORS, logging]
      AUTH[Auth dependency<br/>JWT]
      RL[Rate limiter]
      CS[ChatService]
      EC[Exact cache]
      SC[Semantic cache]
      PR[Provider router<br/>retry, timeout, fallback]
      REPO[Repositories]
    end
    FE -->|HTTPS + SSE| MW --> AUTH --> RL --> CS
    CS --> EC
    CS --> SC
    CS --> PR
    CS --> REPO
    EC --- R[(Redis)]
    SC --- R
    RL --- R
    REPO --- PG[(Postgres)]
    PR --> G[Gemini]
    PR --> Q[Groq]
    CS -.trace.-> LS[(LangSmith)]
```

## 5. Components and responsibilities

| Component | Responsibility | Must NOT do |
|---|---|---|
| **Routers** (`api/`) | HTTP concerns: parse/validate, call a service, shape the response, map errors to status codes. | Business logic, provider calls, SQL. |
| **ChatService** (`services/chat.py`) | Orchestrates: cache lookup → provider → cache write → persistence → trace metadata. | Know about HTTP or FastAPI types. |
| **LLMProvider** (`providers/`) | `complete()`, `stream()`, `embed()` against a provider; normalise errors/usage. | Cache, auth, or persistence. |
| **Cache layer** (`cache/`) | Exact + semantic caches behind one small interface; fail-open. | Decide *whether* a request is cacheable (policy lives in ChatService). |
| **Rate limiter** (`ratelimit.py`) | Atomic counters per user/IP; returns remaining/reset. | Anything else. |
| **Auth** (`auth/`) | Hashing, JWT issue/verify, current-user dependency. | Touch chat logic. |
| **Repositories** (`db/`) | Persistence for users, conversations, messages. | Business rules. |
| **Config** (`config.py`) | Typed settings from env; fail fast at startup. | Read env anywhere else. |
| **Frontend** | Presentation, session UX, streaming render. | Hold secrets or call LLMs. |

## 6. Repository layout

```
chatbot-lab/
├─ .github/
│  ├─ workflows/
│  │  ├─ ci.yml               # PR: lint, types, tests, audit, build, scan
│  │  ├─ cd.yml               # main: build → deploy no-traffic → smoke → promote
│  │  └─ eval.yml             # manual/nightly LangSmith eval
│  └─ dependabot.yml
├─ backend/
│  ├─ app/
│  │  ├─ main.py              # app factory, middleware, router wiring
│  │  ├─ config.py
│  │  ├─ api/                 # routers: health, chat, auth, conversations
│  │  ├─ services/            # chat.py (later: rag.py, agent.py)
│  │  ├─ providers/           # base.py (Protocol), openai_compat.py, router.py
│  │  ├─ cache/               # exact.py, semantic.py, keys.py
│  │  ├─ auth/                # security.py, deps.py
│  │  ├─ db/                  # models.py, session.py, repos.py
│  │  ├─ schemas/             # Pydantic request/response models
│  │  └─ observability/       # logging.py, tracing.py
│  ├─ migrations/             # Alembic
│  ├─ tests/
│  │  ├─ unit/  integration/  smoke/
│  │  └─ conftest.py
│  ├─ Dockerfile
│  └─ pyproject.toml
├─ frontend-streamlit/        # Segment A UI (kept until B7 completes)
├─ frontend/                  # B7 Next.js app
├─ infra/                     # gcloud scripts / optional Terraform, notes
├─ docs/                      # runbook, learning-log, semantic-cache-tuning, ADRs
├─ docker-compose.yml
├─ Makefile
├─ .env.example
└─ README.md
```

## 7. Request lifecycle (Segment B)

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant RL as Rate limiter
    participant EC as Exact cache
    participant SC as Semantic cache
    participant P as LLM provider
    participant DB as Postgres
    participant LS as LangSmith

    C->>A: POST /v1/chat (JWT, messages)
    A->>A: validate + request_id
    A->>RL: check(user, ip)
    RL-->>A: allowed / 429
    A->>EC: get(key)
    alt exact hit
        EC-->>A: response
        A-->>C: stream/return (X-Cache: HIT-EXACT)
    else exact miss
        A->>SC: search(embedding, user ns)
        alt semantic hit (dist ≤ threshold)
            SC-->>A: response
            A-->>C: stream/return (X-Cache: HIT-SEMANTIC)
        else miss
            A->>P: stream(messages)
            P-->>A: tokens
            A-->>C: SSE tokens
            A->>EC: set(key, full response, ttl)
            A->>SC: add(embedding, response, ttl)
        end
    end
    A->>DB: persist user + assistant messages
    A-->>LS: trace(metadata: model, cache, latency, tokens)
```

Rules that fall out of this flow:
- **Cache writes happen after the stream finishes**, from the accumulated text, and never block token delivery.
- **Any cache error is logged and skipped** (fail-open). Auth and rate-limit errors are not skipped.
- On a cache hit the server can either return the full body or replay it as SSE chunks. Replaying keeps the frontend code path identical (decide in an ADR).
- Persistence and tracing must not add noticeable latency to first token: do them after the stream (or in a background task) where safe.

## 8. API design

Base path `/v1`. JSON everywhere except SSE. Versioned so the later RAG/agent changes don't break clients.

| Method & path | Auth | Purpose |
|---|---|---|
| `GET /healthz` | none | Liveness (process up). Cheap, no dependencies. |
| `GET /readyz` | none | Readiness (Redis + DB reachable). Used by smoke tests and the platform. |
| `POST /v1/auth/signup` | none (rate-limited) | Create user. |
| `POST /v1/auth/login` | none (rate-limited) | Returns access (+ refresh) token. |
| `POST /v1/auth/refresh` | refresh token | New access token. |
| `GET /v1/me` | JWT | Current user. |
| `POST /v1/chat` | JWT (A: API key) | Chat; `stream: true` → SSE, else JSON. |
| `GET /v1/conversations` | JWT | List own conversations (paginated). |
| `GET /v1/conversations/{id}` | JWT | Conversation + messages (ownership enforced; foreign id → 404). |
| `PATCH /v1/conversations/{id}` | JWT | Rename. |
| `DELETE /v1/conversations/{id}` | JWT | Delete. |

**Chat request (shape)**
```json
{
  "conversation_id": "uuid | null",
  "messages": [{"role": "user", "content": "..."}],
  "model": "allow-listed-model-id",
  "temperature": 0.2,
  "max_tokens": 512,
  "stream": true,
  "use_cache": true
}
```
In Segment A the client sends the whole history in `messages`. In Segment B, with `conversation_id`, the server loads history itself and the client sends only the new message (decide and record in an ADR).

**SSE event contract** (the frontend relies on this; keep it stable and extensible)
```
event: meta   data: {"request_id":"...","cache":"MISS|HIT-EXACT|HIT-SEMANTIC","model":"..."}
event: token  data: {"text":"..."}
event: done   data: {"usage":{"input_tokens":0,"output_tokens":0},"latency_ms":0,"conversation_id":"..."}
event: error  data: {"code":"upstream_timeout","message":"..."}
```
Later additions (RAG/agents): `citation`, `tool_call`, `tool_result`. Unknown events must be ignored by clients.

**Uniform error body**
```json
{"error": {"code": "rate_limited", "message": "...", "request_id": "..."}}
```
| Status | When |
|---|---|
| 401 | Missing/invalid/expired credentials |
| 404 | Not found *or not yours* (don't reveal existence) |
| 422 | Validation (size limits, bad role, unknown model) |
| 429 | Rate limit (`Retry-After` header) |
| 502 | Provider error after retries |
| 504 | Provider timeout |

## 9. LLM provider abstraction

Goal: swap or add providers without touching services; make failures uniform.

```python
# shape only, not the implementation
class LLMProvider(Protocol):
    name: str
    async def complete(self, req: ChatRequest) -> Completion: ...
    def stream(self, req: ChatRequest) -> AsyncIterator[StreamChunk]: ...
    async def embed(self, texts: list[str]) -> list[list[float]]: ...
```

- **One OpenAI-compatible implementation** configured with `base_url`, `api_key`, `model` per provider covers Gemini and Groq. If a provider's compat layer lacks something, write a second adapter. That's what the Protocol is for.
- **Normalised errors:** `ProviderRateLimited`, `ProviderTimeout`, `ProviderUnavailable`, `ProviderBadRequest`. Routers map these to 429/504/502/422.
- **Resilience (B):** per-call timeout; bounded retries with jittered backoff on 429/5xx only; optional **fallback chain** (primary → secondary) and a simple **circuit breaker** that skips a failing provider for N seconds. Never retry non-idempotent *side effects* (none exist yet; this matters for agents later).
- **Model allow-list** in config; the client can only choose from it (prevents requests to expensive/unknown models).
- **Token caps:** enforce `max_tokens` ceiling and a max input size before calling.

## 10. Caching design

Three Redis-backed features with different goals:

| Feature | Goal | Key idea |
|---|---|---|
| **Exact cache** | Skip LLM for byte-identical requests | Hash of normalised request |
| **Semantic cache** | Skip LLM for *similar* questions | Vector similarity on the question |
| **Rate limiter** | Protect free quotas and the bill | Atomic counters with expiry |

### 10.1 Exact cache
- **Key:** `chat:v{CACHE_VERSION}:{user_ns}:{sha256(canonical_json)}` where canonical JSON includes: model, temperature, max_tokens, system prompt (hash), and normalised messages (trimmed, consistent whitespace, stable key order).
- **Value:** response text + usage + model + created_at (JSON).
- **TTL:** hours to days (config). Bump `CACHE_VERSION` to invalidate everything after a prompt/model change.
- **Cacheability policy (in ChatService):** cache only when `temperature` is low (e.g. ≤ 0.3) *or* the user opts in; never cache error responses or truncated streams; skip if `use_cache=false`.
- **Scope:** include `user_ns` in the key in B (per-user) unless the content is provably user-independent. Decide and record the tradeoff (hit rate vs. privacy).
- **Stampede:** two identical misses arriving together can both call the LLM. Mitigate with a short `SET NX` lock or accept it at this scale and document it.

### 10.2 Semantic cache
- **Mechanism:** embed the user's latest question; run a KNN (cosine) search in a Redis vector index; if distance ≤ threshold, return the cached answer.
- **Implementation options:** RedisVL `SemanticCache` (fast to adopt, includes TTL and a distance threshold) or hand-rolled RediSearch (more learning, more code). Pick via ADR-7.
- **Requires** a Redis with vector-search support (Redis 8 has it built in; confirm the managed free tier you choose supports it, see ADR-6).
- **Scoping rules (design-critical)**
  1. **Per-user namespace/filter**: never return another user's cached answer.
  2. **Single-turn only:** a follow-up like "and what about its population?" depends on earlier turns. Only use the semantic cache when the request has no meaningful prior context (or hash the context into a filter field).
  3. **Same model + system prompt + params** as a filter field, not just the question text.
  4. **No semantic caching** for requests whose answers depend on time, user data, or tools (future agent work).
- **Threshold tuning:** start strict (small cosine distance) and loosen using a labelled set: pairs that *should* match (paraphrases) and pairs that *must not* (similar wording, different meaning: "capital of France" vs "capital of Spain"). Record precision/recall at several thresholds in `docs/semantic-cache-tuning.md`. A wrong cache hit is worse than a miss.
- **Embeddings:** hosted free embedding API (adds network latency + quota use) or a small local ONNX model (no quota, adds image size and CPU). Measure both; record the choice (ADR-7).
- **Cost accounting:** each miss pays an embedding call plus a vector search. Track *net* benefit: saved LLM latency/tokens minus added overhead.

### 10.3 Lookup order and degradation
`exact → semantic → LLM`. Each stage is optional and fail-open. Expose which stage served the response via `X-Cache` and the `meta` SSE event, and log it.

### 10.4 Rate limiting
- Fixed-window (`INCR` + `EXPIRE`) first; sliding-window or token-bucket as a stretch.
- Separate limits for: auth endpoints (by IP, strict), chat (by user), global safety cap (protects the free LLM quota).
- Return `429` + `Retry-After`; log the key class, not raw IPs.
- **Fail policy:** if Redis is down, limiter falls back to a small in-process limiter (document that it is per-instance only).

### 10.5 Free-tier budgeting for Redis
Hosted free Redis plans meter *commands*, not just storage (e.g. Upstash free: 500K commands/month as checked 3 Dec 2026). A chat request may use roughly 4–8 commands (limiter, exact get/set, semantic search/add). Estimate: `requests/day × commands/request × 30 < monthly cap`, and include that estimate in the README.

## 11. Authentication and security

### 11.1 Segment A
- `X-API-Key` header checked with constant-time compare. Key from env. Documented as *service protection*, not user auth.

### 11.2 Segment B
- **Signup/login:** email + password; hash with **argon2id** (or bcrypt with a sane cost); never log or return hashes.
- **Tokens:** short-lived JWT access token (e.g. 15 min) with `sub`, `exp`, `iat`; refresh token with rotation (P1). Sign with a strong secret from Secret Manager; support key rotation (`kid`) as a stretch.
- **Frontend storage:** prefer httpOnly, Secure, SameSite cookies (needs CSRF thought) or in-memory access token + httpOnly refresh cookie. Avoid `localStorage` for tokens. Record the decision in an ADR.
- **Authorization:** every conversation/message query filters by `user_id`; foreign IDs return 404.
- **Brute force:** strict per-IP + per-email limits on login.

### 11.3 Security checklist (B8 review)
- [ ] Secrets only via env/secret manager; none in git history (`gitleaks`)
- [ ] Container runs as non-root; minimal base image; no build tools in final stage
- [ ] CORS allow-list of exact frontend origins; no `*` with credentials
- [ ] Input limits (message size, count, `max_tokens`); model allow-list
- [ ] Security headers on the frontend host (CSP, `X-Content-Type-Options`, `Referrer-Policy`)
- [ ] Dependency pins + `pip-audit` + Trivy in CI; Dependabot on
- [ ] Logs exclude passwords, tokens, API keys; user IDs hashed
- [ ] Traces: enable input/output redaction in LangSmith if any real user text could appear
- [ ] Prompt-injection awareness: the chatbot has no tools or private data yet, so the blast radius is low. Revisit before RAG/agents
- [ ] Error responses don't leak stack traces or provider keys

## 12. Data model (Postgres, Segment B)

```sql
users(
  id            uuid pk,
  email         citext unique not null,
  password_hash text not null,
  created_at    timestamptz not null default now()
);

conversations(
  id          uuid pk,
  user_id     uuid not null references users(id) on delete cascade,
  title       text,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now()
);
create index on conversations(user_id, updated_at desc);

messages(
  id               uuid pk,
  conversation_id  uuid not null references conversations(id) on delete cascade,
  role             text not null check (role in ('system','user','assistant','tool')),
  content          text not null,
  model            text,
  cache_status     text,            -- MISS | HIT-EXACT | HIT-SEMANTIC
  input_tokens     int,
  output_tokens    int,
  latency_ms       int,
  metadata         jsonb not null default '{}',   -- reserved for citations / tool calls later
  created_at       timestamptz not null default now()
);
create index on messages(conversation_id, created_at);
```

- Migrations via Alembic only; CI runs them against an empty DB.
- Keep a `metadata jsonb` for forward compatibility (RAG citations, agent steps).
- Define a retention policy (e.g. delete conversations older than N days) given free-tier storage limits.

## 13. Observability

**Logs (structured JSON to stdout)**
`timestamp, level, request_id, user_hash, route, status, latency_ms, cache_status, provider, model, input_tokens, output_tokens, error_code`.
Cloud Run collects stdout automatically; no log agent needed.

**Request IDs:** generate at the edge middleware (or accept `X-Request-ID` from the frontend), put in a contextvar, return in the response header and in error bodies.

**LangSmith**
- Env-driven setup (`LANGSMITH_TRACING`, `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT`); separate projects for `dev`, `ci-eval`, `prod`.
- Trace each chat call with metadata: `request_id`, model, cache status, token counts. Wrap provider calls (SDK wrapper or `@traceable`).
- **Volume guard:** the free Developer plan allows ~5K base traces/month with 14-day retention. Options: sample (e.g. 100% in dev, 20% in prod), or trace only misses, or set the usage limit in the console. **Do not add a card.**
- **Privacy:** if real users could type sensitive text, hide inputs/outputs (SDK/env redaction options) or hash content.
- **Evals:** a dataset of ~20 prompts; evaluators for non-empty answer, length bounds, expected-fact substring, refusal behaviour; run by `eval.yml` manually/nightly (it consumes LLM quota, so keep it small and don't run on every PR).

**Metrics worth recording** (log-derived or a simple stats endpoint behind auth): requests/min, p50/p95 latency, time-to-first-token, cache hit rate by type, tokens saved, error rate by code, provider fallback count.

## 14. Testing strategy

| Layer | Tooling | Network? | Runs in |
|---|---|---|---|
| **Unit** | pytest, fakes (fake provider, in-memory cache) | No | CI + local |
| **Integration** | pytest + real Redis/Postgres service containers | Local only | CI |
| **Contract** | Assert SSE event order/shape, error JSON shape | No | CI |
| **Smoke** | `@pytest.mark.smoke`, `--base-url` | Yes (target URL) | After deploy (CD) + manual |
| **Eval** | LangSmith dataset | Yes (LLM) | Manual/nightly |
| **Frontend** | component tests + Playwright E2E | Mocked/real | CI (B7) |

**Smoke suite (fast, ≤ ~10 requests, safe to run against production)**
1. `GET /healthz` → 200
2. `GET /readyz` → 200 (B)
3. `POST /v1/chat` without credentials → 401
4. Authenticated short chat (stream) → `meta`, ≥ 1 `token`, `done`
5. Repeat the identical request → `X-Cache: HIT-EXACT` (B, when caching enabled)
6. Rapid-fire to a *test* limit → 429 observed (optional; use a dedicated low-limit path or skip in prod)

**Rules:** unit tests never hit a real LLM; smoke tests use a dedicated low-privilege test user and tiny prompts to protect quota; flaky tests get fixed or deleted, not retried forever.

## 15. Containers

**API image (principles; write it yourself)**
- Multi-stage: build/resolve dependencies in a builder stage, copy only the runtime environment + app code to a slim final stage.
- Install from the lockfile; order layers so dependency install is cached unless the lockfile changes.
- Non-root user; `PYTHONUNBUFFERED=1`; no `.env` or tests in the image (`.dockerignore`).
- Listen on `$PORT` (Render and Cloud Run both inject it); bind `0.0.0.0`.
- `HEALTHCHECK` hitting `/healthz`.
- Run Uvicorn directly (single process; Cloud Run scales by instances). Tune workers/concurrency deliberately and note why.
- Tag images with the **git SHA** (and `latest` only for dev convenience).

**docker-compose (dev)**
```
services: api, ui (A) | frontend (B7), redis (redis:8 image with vector search), postgres
volumes: named volumes for redis/postgres data in dev only
env_file: .env
healthchecks + depends_on: condition: service_healthy
```

## 16. CI/CD

### 16.1 Pipeline overview

```mermaid
flowchart LR
    PR[Pull request] --> L[Lint + format<br/>ruff]
    L --> T[Type check]
    T --> U[Unit + integration tests<br/>coverage gate]
    U --> S[Security<br/>pip-audit, gitleaks]
    S --> D[Docker build]
    D --> V[Trivy image scan]
    V --> OK{All green?}
    OK -- yes --> M[Merge to main]
    M --> B[Build + push image<br/>tag = git SHA]
    B --> N[Deploy revision<br/>no traffic, tagged]
    N --> SM[Smoke tests<br/>against tagged URL]
    SM -- pass --> P[Shift 100% traffic]
    SM -- fail --> X[Keep old revision<br/>fail the run]
```

### 16.2 CI (`ci.yml`, on PR and pushes to branches)
- Concurrency group per ref (cancel superseded runs).
- Jobs run in parallel where possible: `lint`, `typecheck`, `test` (with Redis/Postgres service containers), `audit`, `docker`.
- Cache: dependency cache keyed on the lockfile; Docker layer cache via `actions/cache` or buildx cache.
- **Required status checks** on `main` branch protection: all of the above.
- Artifacts: coverage XML/HTML, scan reports.

### 16.3 CD (`cd.yml`, on push to `main`)
1. Authenticate to GCP with **Workload Identity Federation** (OIDC token from GitHub, no JSON key stored).
2. Build and push to Artifact Registry (`…/chatbot-lab/api:<sha>`).
3. `gcloud run deploy` with `--no-traffic --tag=sha-<short>`, env vars, secrets from Secret Manager, `--max-instances`, memory/CPU limits.
4. Run `pytest -m smoke --base-url <tagged-revision-url>`.
5. On success: `gcloud run services update-traffic --to-latest` (or explicit revision).
6. On failure: do nothing to traffic, upload logs, fail the workflow (optionally open an issue).
7. Use a GitHub **Environment** (`production`) to scope secrets, optionally with manual approval for the first few deploys.
- Database migrations: run as a separate, explicit step *before* traffic shift (a Cloud Run job or a CI step). Prefer backward-compatible migrations (expand → migrate → contract) so rollback is safe.

### 16.4 Rollback
- **Automatic:** failed smoke gate never promotes.
- **Manual:** shift traffic to the previous revision (one `gcloud` command, documented in the runbook and rehearsed once).
- Image tags are immutable (SHA), so "what is running" is always traceable to a commit.

### 16.5 Housekeeping
- Artifact Registry cleanup policy (keep last N images), because storage beyond the free allowance can cost money (check current terms).
- Dependabot weekly; pin GitHub Actions to versions (or SHAs).
- Conventional commits + a changelog (optional).

## 17. Deployment and environments

| Env | Where | Purpose | Notes |
|---|---|---|---|
| **local** | docker compose | Development | Real Redis/Postgres containers; real LLM keys in `.env` (or fake provider) |
| **ci** | GitHub runners | Tests | Service containers; fake provider; no external quota |
| **prod** | Cloud Run (B) / Render (A) | Live demo | Single environment due to free tier; the *no-traffic tagged revision* acts as a pre-prod stage |

**Segment A → B migration is intentional learning:** the same container moves from Render to Cloud Run with only config changes. If it needs code changes, that reveals a 12-factor violation to fix.

**Cloud Run settings to decide and justify** (ADR): request-based billing (CPU only during requests, which fits the free quota), `min-instances=0` (free, cold starts), `max-instances` small (cost + quota cap), concurrency (I/O-bound chat → tens of concurrent requests per instance), memory minimal that passes load test, request timeout long enough for streaming but bounded, region (latency to users vs. Tier-1 pricing for free-quota efficiency).

### 17.1 Cost guardrails (in order of setup)
1. GCP **budget with alerts** (tiny threshold) before the first deploy.
2. `max-instances`, request timeout, and token caps in code.
3. Gemini key from AI Studio free tier (no billing attached), so quota exhaustion produces errors, not charges.
4. No payment method on LangSmith or Upstash; trace sampling.
5. Rate limits on auth and chat; global daily cap.
6. Monthly review: GCP billing report, Redis command count, trace count.

### 17.2 Cold-start strategy
- UI shows "waking up" and retries with backoff (A and B).
- Optional external pinger (UptimeRobot / scheduled GitHub Action). Understand the tradeoffs: it can burn free instance hours on Render and doesn't help scale-to-zero billing on Cloud Run. Prefer honesty in the README over hiding cold starts.

## 18. Frontend replacement (B7)

**Choice:** Next.js (App Router) + TypeScript + Tailwind + shadcn/ui (alternative: Vite + React for a simpler static build). Recorded in an ADR.

```mermaid
flowchart LR
    Pages[Pages: login, chat] --> State[Client state<br/>conversations, stream status]
    State --> API[api client<br/>fetch + SSE reader]
    API --> BE[(FastAPI)]
    State --> UI[Components<br/>MessageList, Composer, Sidebar, CacheBadge]
```

- **Streaming:** use `fetch` with a `ReadableStream` reader and parse the SSE contract from §8 (cookies/headers work, unlike `EventSource` with custom auth headers). Support abort ("stop generating").
- **Auth:** see §11.2; handle 401 → refresh → retry once.
- **UX details that signal quality:** optimistic user message, typing/streaming indicator, markdown + syntax-highlighted code with copy, scroll anchoring, empty/error/offline/"waking up" states, keyboard shortcuts, responsive layout, light/dark, a11y labels and focus management.
- **CORS:** API allow-lists the exact frontend origin(s); frontend env holds the API base URL only (no secrets).
- **Quality:** ESLint + `tsc` + component tests + one Playwright happy-path E2E in CI.
- **Hosting:** static/edge host free tier (verify terms); preview deployments per PR are a nice bonus.
- **Retiring Streamlit:** after parity, move it to `legacy/` or delete; keep the Segment-A tag in git for history.

## 19. Configuration

All settings come from environment variables via `pydantic-settings`; the app **fails fast** on missing/invalid config.

| Variable | Example | Notes |
|---|---|---|
| `ENV` | `local` / `ci` / `prod` | Drives log format, docs endpoints |
| `PORT` | `8000` | Injected by hosts |
| `API_KEY` | secret | Segment A only |
| `JWT_SECRET`, `JWT_ALG`, `ACCESS_TTL_MIN` | secret, `HS256`, `15` | B2 |
| `DATABASE_URL` | `postgresql+psycopg://…` | B2 |
| `REDIS_URL` | `rediss://…` | B3+ |
| `LLM_PRIMARY_BASE_URL`, `LLM_PRIMARY_API_KEY`, `LLM_PRIMARY_MODEL` | | Provider 1 |
| `LLM_FALLBACK_*` | | Provider 2 (B) |
| `ALLOWED_MODELS` | comma list | Allow-list |
| `MAX_INPUT_CHARS`, `MAX_MESSAGES`, `MAX_OUTPUT_TOKENS` | `8000`, `40`, `1024` | Abuse/cost caps |
| `CACHE_ENABLED`, `CACHE_VERSION`, `CACHE_TTL_SEC` | | Exact cache |
| `SEMANTIC_CACHE_ENABLED`, `SEMANTIC_DISTANCE_THRESHOLD` | | Tuned via data |
| `RATE_LIMIT_CHAT_PER_MIN`, `RATE_LIMIT_AUTH_PER_MIN` | | Limiter |
| `CORS_ORIGINS` | comma list | Exact origins |
| `LANGSMITH_TRACING`, `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT` | | Observability |
| `TRACE_SAMPLE_RATE` | `0.2` | Stay under trace cap |

`.env.example` documents every variable with safe dummy values. Real values never enter git, images, or logs.

## 20. Extension points for RAG and Agentic AI (later)

| Future need | Where it plugs in |
|---|---|
| Retrieval pipeline | New `services/rag.py` called by the same router; `providers.embed()` reused; vector store = Redis vectors or pgvector (decide in RAG PRD) |
| Ingestion jobs | Cloud Run Job or CI-triggered script; not part of the request path |
| Citations | New SSE `citation` event; `messages.metadata` stores sources |
| Tool use / agents | New `services/agent.py`; `tool_call`/`tool_result` events; step/cost limits; per-step tracing in LangSmith |
| Memory | Conversation tables + summary/entity store |
| Guardrails | Pre/post hooks around ChatService; same pattern as cache/rate-limit hooks |
| Evals | Extend the LangSmith datasets; add eval gates to CI/CD |
| Frontend | Same SSE reader gains new event handlers; no rewrite |

**Cache implications to revisit then:** RAG answers depend on the corpus version (include it in the cache key); agent/tool answers are often not cacheable at all.

## 21. Architecture Decision Records (index)

Keep each ADR in `docs/adr/NNN-title.md` (context, decision, alternatives, consequences, date). Starter list with my current leaning. These are **starting points for me to challenge, not final**:

| # | Decision | Leaning | Main alternatives | Revisit when |
|---|---|---|---|---|
| 001 | Python + FastAPI | FastAPI | Flask, Django | n/a |
| 002 | LLM access via OpenAI-compatible interface + Protocol | Yes | Vendor SDKs directly | A provider lacks needed features |
| 003 | Primary / fallback LLM | Gemini free tier / Groq | OpenRouter free models, others | Quotas change |
| 004 | Segment A host | Render (no card) | Cloud Run directly (needs card) | Render free terms change |
| 005 | Production host | Cloud Run | Fly.io, Railway, Koyeb (not evaluated here) | Free quota changes |
| 006 | Managed Redis for prod | Redis Cloud free or Upstash | Self-host on a VM, Valkey | Check **vector-search support on the free plan**; if absent, split roles (see below) |
| 007 | Semantic cache implementation + embeddings | RedisVL + API embeddings | Hand-rolled RediSearch, local ONNX embeddings | Latency/quota measurements |
| 008 | Postgres host | Neon or Supabase free (verify) | SQLite is *not* viable on stateless hosts | Limits/pausing behaviour |
| 009 | Auth storage in browser | httpOnly cookie | In-memory + refresh cookie | Frontend hosting domain setup |
| 010 | Conversation ownership of history (client vs. server) | Server after B2 | Client-held | n/a |
| 011 | Frontend framework | Next.js | Vite + React | Hosting choice |
| 012 | Cache-hit delivery (replay as SSE vs. full JSON) | Replay as SSE | Full JSON | Frontend complexity |

**If ADR-006 shows the managed free Redis lacks vector search:** keep exact cache + rate limiting on the managed Redis, and for the semantic cache either (a) run Redis 8 in a small container alongside the API for demo purposes (documenting that it is ephemeral), (b) use a separate free vector service, or (c) use pgvector in the free Postgres. Each option is a legitimate learning outcome, and whichever is chosen goes in the ADR with measurements.

## 22. Free-tier facts snapshot (verify before relying)

Checked **3 Dec 2026** against vendor docs and pricing pages. Re-check on the day you start each milestone and update this table.

| Service | Fact | Implication |
|---|---|---|
| Render free web service | 750 free instance hours/workspace/month; sleeps after 15 min idle; ~1 min wake; ephemeral disk; free Postgres expires after 30 days | No persistence on A; cold-start UX required |
| Cloud Run | 2M requests/month always free plus free vCPU-seconds/GiB-seconds (amounts depend on billing mode and are on the pricing page); $300 new-customer credit; needs billing account | Budget alerts first; `max-instances` small |
| Upstash Redis free | 500K commands/month, 256 MB, 1 free DB per account; adding a card moves to pay-as-you-go | Do the command-budget math; keep card-less |
| Redis Cloud free | 30 MB free database offered | Confirm vector-search support on the free plan before committing |
| LangSmith Developer | 1 seat, 5K base traces/month, 14-day retention; card lifts cap and bills overage | Sample traces; no card |
| Hugging Face Spaces | Docker/Gradio Spaces on compute now need a paid plan; only static Spaces are free | Rejected as a host |
| Gemini / Groq free tiers | Free quotas exist but per-model limits change and sources disagree | Read provider pages; design for 429s |

---

### Appendix A: Definition of "production grade" for this project

A system is production grade here if it is: **automated** (CI/CD, no manual deploys), **verified** (tests + smoke gate + rollback), **secure by default** (auth, least privilege, no secrets in git, scanned), **observable** (logs + traces + request IDs), **resilient** (timeouts, retries, fallback, fail-open caches), **cost-controlled** (caps, alerts, caching), and **documented** (README, ADRs, runbook), with its free-tier limits stated honestly.

### Appendix B: Suggested build order inside each milestone

1. Write the failing test or the smoke check first when practical.
2. Implement the smallest slice that passes.
3. Run lint + tests locally (`make check`).
4. Open a PR even though I'm the only reviewer. Self-review the diff.
5. Merge, watch CI/CD, write the teach-back note.
