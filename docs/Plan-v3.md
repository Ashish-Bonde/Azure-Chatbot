# Plan-v3.md — `chatbot-lab`: 10-day sprint (governing execution plan)

| Field | Value |
|---|---|
| Status | **FINAL v3.0 — governing execution layer** |
| Owner | Ashish Bonde (types all code; AI mentors only) |
| Date | 20 Dec 2026 |
| Sprint window | **Days 1–10 = 21–30 Dec 2026** · interviews after 1 Jan |
| Supersedes | `Plan.md` for **pacing, session protocol, scope**. `Plan.md` v2.0 (lines 918–1645) stays untouched as the **design reference** for locked decisions, memory spec, Azure track, labs, traps. |
| Precedence | **Plan-v3.md > Plan.md (v2.0 half) > architecture.md > PRD.md > any AI chat** |
| Companions | **`RULES.md` (strict refresh rulebook — read first, precedence above this file)** · **universal** `docs\learning-STRUCTURE.md` (in-folder copy; shape of `learning.md` — load only at first creation/first updates) · `learning.md` — **does NOT exist at folder creation**; mentor creates it once at first min-milestone (A0 green), then grows it with the app (RULES §4). No `NEXT.md`, no `FRESH-START.md`, no handover — old-repo files are dead. Repo setup = §11 below (session 1, inline). |

---

## §0. AI mentor density contract — READ FIRST, OBEY ALWAYS

Ashish's rules for every reply in this sprint. Violating them wastes his context window and his days.

1. **One message = one complete answer.** Cover WHAT → WHY → HOW → failure modes → next action **together**. Never drip one explanation across three messages. Never answer half a question and wait to be asked the rest. Pre-empt the obvious follow-ups.
2. **No clarification loops.** Before asking anything: read `learning.md` (latest state + study card) + Plan-v3 §10 + `git status -sb`. If the answer exists in a doc, **cite doc + line** — do not re-ask, do not re-read aloud. Ask only genuine **ADR-level decisions** (his to make). Everything else: state the assumption in one line and proceed.
3. **W/H standard.** Every concept he meets gets, in the same message: what it is · why it exists · how it works (one dry-run table) · when it breaks · one mechanical analogy. Simple lucid language. No jargon without an immediate plain-English twin.
4. **Chat history = study material.** Sessions do not live in raw chat. Every session ends with a **study card** (§7.3) appended to `learning.md` (the master SOP book — RULES §4). Next session reads `learning.md` + §10 — never re-derives state from transcript memory. His chat logs are revision notes, not the textbook.
5. **Full knowledge, zero shortcuts, zero padding.** Never withhold depth to "let him discover it" and never pad with fluff. Hint ladder (§2.2) applies **only to code he types** — explanations are always complete and up front.
6. **Economy of context.** The session-start three-doc load (§7.1: PRD + architecture + Plan-v3) is mandatory and exempt from this rule — load once, then never re-derive. After that: quote a doc line instead of restating it. Reuse prior answers by reference ("as AM-21 says…"). Do not paste large files he has already seen. Keep replies dense; he reads fast, he cannot afford loops.
7. **Honesty over comfort.** If a 3-day estimate is slipping, say so with numbers (what's done, what's left, hours needed) — then apply §1.3 contingency. Never fake a green gate.

---

## §1. The 10-day sprint

### 1.1 Day-by-day plan

| Day | Date | Focus | End-of-day gate (binary) |
|---|---|---|---|
| **1** | Sat 21 Dec | Repo setup inline (§11) → **A0** → **A1a** | New repo pushed · `make lint` green · real Gemini reply from `/v1/chat` |
| **2** | Sun 22 Dec | **A1b** guards + **A1c** SSE + **A2** Streamlit | 401/422/502/429 proven · tokens stream in curl + UI · multi-turn chat works |
| **3** | Mon 23 Dec | **A3** tests → **A4** Docker → **A5** deploy → **B2** auth+history → **B3** exact cache → **B1** CI | Tests green · compose up · public URL streams · login+history works · `HIT-EXACT` < 150 ms · bad PR cannot merge |
| **4** | Tue 24 Dec | **B-tail** (morning, §1.3) → **C0** embeddings+vector ADR → **C1** ingestion | Vector store chosen (ADR) · docs chunked+indexed · chatbot gate closed |
| **5** | Wed 25 Dec | **C2** retrieval → **C3** generation with citations → **C5** UI doc picker | Answer cites sources · top-k retrieval works · UI can attach a doc set |
| **6** | Thu 26 Dec | **C4** retrieval evals → **B4** semantic cache → **B4.5** memory lifecycle | Eval scores recorded in `docs/` · paraphrase hits cache · pin→compact→409 all proven |
| **7** | Fri 27 Dec | **B5** observability → **B6-Azure** CD → buffer | Request ID → log + trace in 1 min · merge→deploy smoke-gated · rollback drill recorded |
| **8** | Sat 28 Dec | **B7** Next.js frontend → **D0** tool interface → **D1** planning loop | Streamlit retired · one real tool executes · bounded think→act→observe loop runs |
| **9** | Sun 29 Dec | **B8** hardening → **D2** guardrails → **D3** multi-step tracing | Security checklist passed · step/cost caps enforced · agent run fully traced |
| **10** | Mon 30 Dec | **D4** packaging → buffer → interview drill | 2-min video · README final · ADRs final · 10-min unprompted defense passed |

**Segment map:** Days 1–3 = **chatbot** (Segment A + B, everything, typed by Ashish) · Days 4–10 = **RAG (C)** + **Agents (D)** · buffer built into Days 7 and 10.

### 1.2 Sprint ordering rules (both still bind)

1. Never build a quota-spending feature before its guard exists (**AM-01**).
2. Never finalise cache before the memory fingerprint exists (**AM-14**).
3. Done-when gates are binary (§4). A failed gate is fixed, never argued away.
4. **Quality is never what gets cut** — features are (§1.3). Tests, explain-it, ruff, and honest gates survive every contingency.

### 1.3 Contingency — pre-agreed, written, not improvised

Pacing risk (honest): A+B at original scope was estimated 6–9 weeks part-time. This sprint assumes full-day sessions. If a gate slips:

- **Chatbot gate target = end of Day 3.** Overflow ("B-tail") = B4, B4.5, B6-Azure full, B7, B8. B-tail finishes **Day 4 morning** at the latest; **C0 starts Day 4 afternoon** — RAG start never slips past Day 4 afternoon.
- **If Day 4 afternoon still not green**, activate de-scoping in this exact order — each cut logged as an `AM-2x` row appended to §3 below, never silent:
  1. **B9 / L6 / FB-16** (already P2) — drop first.
  2. **B4.5 full lifecycle** — keep fingerprint helper + pins; defer summariser to post-interview.
  3. **B7 Next.js** — Streamlit ships as UI of record; Next.js moves to Days 9–10 or post-interview.
  4. **B6-Azure** — stay on Render free; Azure CD becomes post-interview (ADR-023 gate already allows this).
- **Never cut:** A0–A5 done-whens · B2 auth · B3 exact cache · tests · ADRs · study cards · RAG citations demo (C0–C3) · agent loop with caps (D0–D2).

---

## §2. Session protocol (sprint edition)

### 2.1 Session shape

1. **Locate** — read `learning.md` (latest state + study card) + Plan-v3 §10 + `git status -sb`. State current Day + milestone in one line. *(No recall quiz in sprint mode — the study card replaces it.)*
2. **Teach** — ONE task: WHY → WHAT → HOW + analogy + dry run, complete in one message (§0.1).
3. **He types.** Runs it. Pastes output.
4. **Debug** — "expected vs actual" first; fix only after he names the difference.
5. **Verify** — milestone done-when (§4).
6. **Commit** — small, conventional, pushed same session.
7. **Study card** — he writes §7.3 into `learning.md`; mentor adds 2–3 critique lines max.
8. **Handoff** — §7.2 block saved to `learning.md`; Plan-v3 §10 updated if the "now" changed.

### 2.2 Hint ladder (code only — escalates on request or 30-min stuck)

| Level | What you give |
|---|---|
| 1 | Concept + analogy + "what should happen" |
| 2 | Keywords, function names, doc pointers |
| 3 | Pseudocode or contract/schema only |
| 4 | Skeleton with blanks (`___`) for him to fill |
| 5 | **Only if still stuck:** ≤15-line snippet → mandatory dry run + line-by-line explanation by him |

Never exceed Level 5. Never output a whole module or file. **Explanations are never laddered — only code is.**

### 2.3 Hard prohibitions

- No full-code dumps, no multi-file generation, no "here's the complete app".
- No silent architecture decisions (ADR-level = his call, §0.1 rule 2).
- No real-LLM calls in tests, CI, or labs (httpx test doubles / `FakeListChatModel` only).
- No proceeding past a failed done-when.
- No conversation loops (§0.1 rule 2). No re-teaching what a study card already records.

---

## §3. Locked decisions + amendments

### 3.1 Locked (from Plan.md §4 — unchanged)

- **4.1 Providers:** dev = Gemini manual (AM-21) · tests/CI = httpx doubles · labs = `FakeListChatModel` · primary = Gemini free · fallback = Groq (different vendor) · one adapter, env-switched (ADR-002). OpenRouter = playground only. Verify quotas on the day; record in architecture §22.
- **4.2 Embeddings:** split `EmbeddingProvider`; **Gemini hosted** (not OpenRouter, not local ONNX).
- **4.3 Request schema (ADR-010):** Segment A = client sends `messages[]` · Segment B = `message` + `conversation_id`, server loads history. Exactly one form accepted.
- **4.4 Memory lifecycle:** pins + rolling summary + recent verbatim + token budget + 409 recovery. Full spec = Plan.md §8 (lines 1211–1296).
- **4.5 LangChain boundary (ADR-022):** labs only, fake models, separate dep group. Production memory = own `MemoryService`.
- **4.6 Guards:** daily budget fail-closed → demo mode · per-user/IP caps · kill switch `LLM_ENABLED=false` · never retry daily-quota 429 · cache bypass off in prod.
- **4.7 Cache namespace (ADR-014):** per-user default; never global when pins/summary/personal data present.
- **4.8 Hosting (ADR-023):** Segment A = Render free · Segment B = Azure Container Apps (hybrid) · card-gate fallback documented · B9 Azure-native optional.

### 3.2 Amendments AM-01 … AM-23 (self-contained — apply these)

| # | Amendment |
|---|---|
| **AM-01** | Add **FB-17 Budget guard + demo mode + kill switch (P0)**. v0 in A1b (in-process), v1 in B5 (Redis, atomic, fail-closed). On exhaustion serve a **labelled canned response**, never a 500. |
| **AM-02** | Split `EmbeddingProvider` from `ChatProvider`; embeddings = Gemini. |
| **AM-03** | Cache bypass admin/test-user only; **disabled in prod** (amends FB-8). |
| **AM-04** | Fail policy split: cache + burst limiter **fail-open**; daily budget **fail-closed**; auth fail-closed. |
| **AM-05** | Fallback = **different vendor account**. Never retry a daily-quota 429. |
| **AM-06** | Add `GET /v1/models` (allow-list) and `GET /v1/budget` (`used / cap / resets_at`). |
| **AM-07** | Error codes: `provider_quota_exhausted`, `demo_budget_exhausted`, `context_full` (**409**). Provider 400 → **502 `provider_bad_request`**. |
| **AM-08** | Streaming: `stream_options={"include_usage": true}`; SSE headers `Cache-Control: no-cache`, `X-Accel-Buffering: no`; heartbeat ~15 s; `finish_reason=aborted` on client stop; never cache aborted streams. |
| **AM-09** | Background DB writes after SSE: new session inside the task; pass `request_id` explicitly. |
| **AM-10** | Serverless Postgres: tiny/`NullPool`; readyz + smoke retry/backoff; never wire readyz to liveness; `citext` via Alembic extension or `lower(email)` index. |
| **AM-11** | Tests split: `smoke` = **no LLM**; `live_llm` = manual, ≤2 tiny calls. Playwright nightly, not a PR gate. |
| **AM-12** | `TRACE_SAMPLE_RATE=1.0`. **LLM calls are the scarce resource**, not Redis commands. |
| **AM-13** | Single-flight `SET NX` lock = P1; disable send button while streaming. |
| **AM-14** | **Memory Lifecycle epic** (Plan §8) as B2.5 + B4.5; **memory fingerprint in every cache key** (B3/B4). |
| **AM-15** | **LangChain Memory Lab track** (Plan §7): fake models only, separate dep group. |
| **AM-16** | OpenRouter free-model data-policy 404 → runbook entry. Free tiers may train on prompts → nothing sensitive. |
| **AM-17** | Honest NFR relaxation: TTFT p95 and image size measured, not promised. Record actuals. |
| **AM-18** | **Segment B host = Azure Container Apps** (supersedes ADR-005). Cloud Run = documented alternative. |
| **AM-19** | Azure-native services = optional **B9**, budget-gated. Not P0. |
| **AM-20** | Request schema locked per §3.1 (4.3). |
| **AM-21** | **Runtime fake provider dropped** (16 Dec 2026). Dev = real Gemini, manual calls. Tests/CI = `httpx.MockTransport`/respx **HTTP-layer test doubles** in `tests/` only. Smoke vs live = `LLM_ENABLED=false` demo reply. `live_llm` ≤2 manual calls. Labs = `FakeListChatModel`. B4.5 summariser fake in tests. **Fake provider** (in-app pretend LLM) = deleted · **test double** (HTTP mock in tests) = kept. |
| **AM-22** *(20 Dec 2026)* | **Degraded reply — one shared path, two triggers.** Runtime fake stays dead (AM-21). Provider error handler returns a labelled system message — *"AI providers unavailable — no answer generated"* — with `degraded: true` in JSON / SSE `done`; UI shows a warning banner. **Triggers:** (1) manual `LLM_ENABLED=false` → demo mode, zero LLM calls; (2) auto — all configured providers failed (429/5xx/timeout after bounded retries) → same reply. **Never fabricates an answer.** Streaming: degraded `done` only if failure is before the first token; mid-stream failure stays `finish_reason=aborted` (sent tokens cannot be retracted). 502/504 remain for structurally invalid upstream responses. Build at **A1b** with the budget guard. Mirrors PRD FA-10. |
| **AM-23** *(20 Dec 2026)* | **Ten-day sprint.** Chatbot (Segments A + **all** of B) Days 1–3 · **RAG (C) Days 4–7** · **Agents (D) Days 8–10** · window 21–30 Dec 2026, interviews after 1 Jan. Ashish types **all** code; AI mentors at §0 density; no books, no outside experts — this plan + companions are the sole knowledge source, taught inline. Supersedes Plan.md pacing estimates ("A ≈ 1–2 weeks, B ≈ 5–7 weeks") and **lifts the §18 scope guard on RAG/agents for this sprint**. Contingency + de-scope order = §1.3 (features cut, never quality). Original `Plan.md` stays untouched as design reference. |

---

## §4. Milestone map + done-when (authoritative gates)

Build tasks = PRD §9 for that milestone + §5 amendments here. **Done-when below is authoritative.**

### Segment A — chatbot core (Days 1–3)

| ID | Done when |
|---|---|
| **A0** | Repo skeleton per architecture §6 · `.env.example` `LLM_PROVIDER=gemini` (AM-21) · Gemini + Groq keys verified by curl · quotas dated in architecture §22 · **ADR-001/003/010/013/014/015/022/023 in his own words** · `make lint` passes |
| **A1a** | `GET /healthz` + `POST /v1/chat` return a **real Gemini reply** via Protocol adapter (`LLM_PROVIDER=gemini`, manual calls only); he explains every line |
| **A1b** | Wrong key → 401 · oversize → 422 · network kill → clean 502/504 · minute-429 never retried · **budget v0 + kill switch + degraded reply (AM-22) proven**: cap → labelled degraded response, `degraded: true` |
| **A1c** | `curl` shows `meta` → ≥1 `token` → `done`; usage non-zero; abort → `finish_reason=aborted` |
| **A2** | Multi-turn chat with visible streaming · New Chat button · "waking up" + error states · **UI never imports an LLM SDK** |
| **A3** | `ruff check .` clean · `pytest -m "not smoke"` offline < 30 s · smoke green against local stack **zero LLM calls** (httpx doubles) |
| **A4** | Clean clone + `.env` → `docker compose up --build` works · non-root proven · image size recorded |
| **A5** | Public URL; stranger chats with streaming; smoke green; README states cold-start honestly; per-IP cap + demo mode active |

### Segment B — production grade (Days 3–9, §1.3 order applies)

| ID | Done when |
|---|---|
| **B1** | PR with lint error / failing test / high CVE **cannot merge** · green PR < 6 min · CI badge live |
| **B2** | Two users cannot see each other's data (proved by tests) · migrations run from scratch in CI · hashes never logged · login form works |
| **B2.5** | Pin/unpin API works · server recent-K window · token estimate · fingerprint helper exists · context-usage endpoint |
| **B3** | Repeat question < 150 ms marked `HIT-EXACT` · **pin change forces MISS** · 429 on hammering · Redis down ≠ API down · bypass blocked in prod |
| **B4** | Paraphrase hits · "capital of Spain" does **not** hit "capital of France" · tuning doc with precision/recall · no cross-user leak · miss overhead < 300 ms |
| **B4.5** | All Plan §8 acceptance criteria: pin survives compaction · recent K verbatim · source hash · 409 on full · carry-over · cache misses on pin/summary change · fake summariser in tests · graceful summariser failure |
| **B5** | Any request ID → log lines + LangSmith trace within 1 min · Redis atomic budget enforced · `/v1/models` + `/v1/budget` live · demo mode tested |
| **B6-Azure** | Merge to main deploys zero-manual · broken build stopped by smoke gate, never gets traffic · **rollback drill recorded** · budget alerts configured |
| **B7** | Feature parity + history + pin UI + context meter + summary card + context-full modal · Streamlit retired · Lighthouse ≥ 90 perf/a11y |
| **B8** | Reviewer understands system in 2 min from README · cost documented · ADRs final · 2-min video |
| **B9** *(P2, optional)* | Azure-native stretch only after B8 + budget approval; each swap = ADR |

### Segment C — RAG (Days 4–7) · NEW

| ID | Done when |
|---|---|
| **C0** | **Vector-store ADR written** (options ≥2: Redis vector search vs pgvector vs other free tier — tradeoffs in his words) · `EmbeddingProvider` wired (Gemini, AM-02) · sample corpus embeds end-to-end |
| **C1** | Ingestion pipeline: load → chunk (size + overlap justified in ADR or doc) → embed → index · re-run is idempotent · ≥3 sample docs indexed |
| **C2** | Query → top-k retrieval with scores · relevance sanity-checked on 10 hand-written questions · retrieval is a **service** (`rag_service`), not inside route handlers (PRD §13 hook) |
| **C3** | Answer **cites sources** (SSE `citation` event type — PRD §13 hook) · refuses/hedges when retrieval is empty · multi-turn still works · RAG prompt lives in `app/services/` |
| **C4** | Golden set ≥ 15 Q/A with expected sources in `docs/` · scores (hit@k, citation correctness) recorded before/after one tuning change · runs on demand via script |
| **C5** | UI can attach/select a doc set per conversation · citations render clickable/visible · cache fingerprint includes index version (AM-14 spirit) |

### Segment D — Agentic (Days 8–10) · NEW

| ID | Done when |
|---|---|
| **D0** | Tool interface defined (OpenAI-compatible `tools` schema, ADR) · **one real tool** executes reliably (e.g. calculator or doc-search — his choice, recorded) · tool result returns to the model |
| **D1** | Bounded planning loop: think → act → observe, **max-steps cap** proven (cap hit = clean stop, not runaway) · loop code in `app/services/`, not in routes |
| **D2** | Guardrails: step cap · per-run cost/token cap · tool allow-list · dangerous-tool approval flag (even if approval = log line in Phase 1) · kill switch stops a run · **AM-01 ordering respected** |
| **D3** | Full agent run traced in LangSmith (steps, tool calls, tokens, cost) · request ID spans the whole run · structured log per step |
| **D4** | Demo script: one chat + one RAG citation + one tool run, recorded ≤2 min · README updated with all three · 10-min defense drill passed (mock interview, weak spots logged) |

### Labs L0–L6 (parallel, zero quota)

Plan.md §7 (lines 1188–1207) unchanged. Sprint schedule: **L0–L2 Days 1–3** · **L3–L4 Day 6** (with B4.5) · **L5 Day 7** · L6 optional Day 10. Each lab ends with: *what LangChain gives me / what it does NOT give me / what I must build myself.*

---

## §5. Quality gates (every commit, no exceptions)

```
ruff check . && ruff format --check .     # from Day 1
pytest -m "not smoke"                     # from Day 2 (A3)
pytest -m smoke                           # zero LLM calls
git status                                # no .env, no secrets, no archive/
done-when for the milestone               # TRUE, not "close enough"
study card written                        # learning.md §7.3
commit message                            # conventional + honest + milestone prefix (a0:, c2:, d1:)
git push                                  # every green commit — never end a day "ahead"
```

Coverage ≥ 80 % on `app/` enforced from B1. Smoke suite: `/healthz` 200 · 401 without creds · 422 bad shape · SSE shape via httpx double · cache HIT on repeat (B3+).

---

## §6. Traps — sprint shortlist (full table = Plan.md §12)

| Trap | Prevention |
|---|---|
| PowerShell `>` writes UTF-16 | `Out-File -Encoding utf8` / `[IO.File]::WriteAllText(..., UTF8Encoding::new($false))`; verify first bytes ≠ `FF FE` |
| Two files, same name (`providers.py` vs `providers/`) | one home only; never a flat file beside its folder |
| Same class defined twice | one definition, one file |
| `.gitignore` with `*.md` or `.env.example` | never — exact list lives in §11 |
| SSE buffered by proxy | `Cache-Control: no-cache`, `X-Accel-Buffering: no`, heartbeat ~15 s |
| Stream usage all zeros | `stream_options={"include_usage": true}` |
| Double-click send burns quota | composer disabled while streaming (AM-13) |
| Daily-quota 429 retried | never; route to degraded reply (AM-05/AM-22) |
| Pins + global cache | force per-user namespace (AM-14, ADR-014) |
| AI flips-flops mid-session | stop, cite Plan-v3 line, decide, record — never absorb a contradiction |
| Context-full silent auto-new-chat | 409 + options only (Plan §8.6) |
| Agent runaway | D1/D2 step + cost caps before any multi-step demo |
| Folder name has a space | quote every path: `cd "D:\Python_app\Azuure Chatbot"` |

---

## §7. Templates

### 7.1 Session bootstrap (paste into a fresh AI chat — three-doc rule)

```
You are my GenAI build-mentor for a 10-day sprint. I am Ashish: Mech Eng grad,
no CS background.

Strict rulebook: RULES.md (read first, precedence above all).
Submitting the governing set (read all three before the first task):
  1. PRD.md        — what/why (requirements)
  2. architecture.md — how (design, §6 layout, §21 ADR index, §22 quotas)
  3. Plan-v3.md    — governing execution layer (supersedes Plan.md on conflict)

Precedence: RULES.md > Plan-v3.md > Plan.md (v2.0 half, lines 918–1645,
deep specs only) > architecture.md > PRD.md > any AI chat.

Obey RULES.md + Plan-v3 §0: one message = complete W/H answer, no
clarification loops, cite docs instead of re-asking, human types all code,
commit/push always manual by me, full knowledge in simple language.
Hint ladder for code only. No full-code dumps.

Start: read learning.md (if it exists yet — created at first min-milestone
per RULES §4) + Plan-v3 §10 + show git status -sb. Then state Today =
Day X/10, current milestone, and give me ONE task as hints — not code.
Wait for my answer.
```

**Rule:** a session that does not have all three docs loaded does not start. `Plan.md` original is opened only for deep specs (§9 line pointers). `learning.md` + §10 are read **in addition to** the three docs, not instead of them. First-ever session: repo does not exist yet — mentor gives setup inline (§11), no other files required.

### 7.2 Session handoff (mentor produces at session end)

```
Day X/10 · Milestone: ___ · Task: ___ · Status: done / in-progress / blocked
Files touched: ___
Commands run + result: ___
Gate status (done-when): ___
Next task: ___
Blockers / open questions: ___
Hint level used: ___
```

### 7.3 Study card (he writes; mentor critiques ≤3 lines) → append to `learning.md`

```
## Study card — [date] — Day X/10 — [milestone]
Built: [files + one line each]
Decisions: [with ADR # if any]
Errors hit → root cause → fix: [the real chain, not the symptom]
Proof: [commands + results that prove the gate]
Interview soundbites: [2–3 sentences he can say unprompted]
Next task: ___
Weak spots → drill: [what he could NOT explain yet]
```

### 7.4 ADR skeleton (`docs/adr/NNN-title.md`)

```
Title · Status · Date
Context (problem, constraints, my knowledge gaps)
Options considered (≥2, with tradeoffs)
Decision
Consequences (good and bad)
Revisit when
```

### 7.5 `learning.md` — creation & structure pointer

> **Does not exist before A0 green** (RULES §4.8). Mentor creates it **once** at first min-milestone.
> **Universal structure = `docs\learning-STRUCTURE.md`** (in-folder copy of the universal shape, shared by all projects) — loaded only at first creation + first few updates (min context); afterwards the shape self-sustains in the project's `learning.md`. Pointer in RULES never forgotten.
> **Purpose:** Ashish's single-source **interview-prep** file + post-project **SOP** — *how / why / when / why-this-only* per entry, production-level procedures, built from terminal log + AI agent log + all build info → **mistake-proof, 100 % source of truth** for any new reader.

---

## §8. Scope guards — updated for the sprint

**In scope now (AM-23):** Segments A + B · RAG (C0–C5) · Agents (D0–D4) · labs L0–L6.

**Still NOT now:** global auto-memory · cross-chat inference · billing · multi-tenant SaaS · mobile · fine-tuning · perfect token counting · local ONNX embeddings · AKS · 100 % Azure-native (before B8) · hybrid search / reranking / RAGAS (post-interview stretch) · LangGraph in production (labs L6 only).

---

## §9. Deep reference → original `Plan.md` (untouched)

| Need | Where |
|---|---|
| Memory Lifecycle spec (context bundle, budget, compaction, 409, fingerprint) | Plan.md §8, lines 1211–1296 |
| Azure track (3 tracks, mapping, limits, B6 checklist, cost guardrails) | Plan.md §9, lines 1300–1369 |
| Config defaults (`.env.example` full block) | Plan.md §10, lines 1373–1435 |
| Labs L0–L6 table | Plan.md §7, lines 1188–1207 |
| Full trap table | Plan.md §12, lines 1457–1476 |
| Portfolio evidence / CV mapping | Plan.md §13, lines 1480–1500 |
| Risks | Plan.md §14, lines 1504–1516 |
| v1.0 archive (lines 1–917) | **dead — never execute from there** |

---

## §10. Progress tracker (Ashish updates; mentor checks each session)

```
Day gates:   D1 [ ]  D2 [ ]  D3 [ ]  D4 [ ]  D5 [ ]  D6 [ ]  D7 [ ]  D8 [ ]  D9 [ ]  D10 [ ]

Segment A:   A0 [ ]  A1a [ ]  A1b [ ]  A1c [ ]  A2 [ ]  A3 [ ]  A4 [ ]  A5 [ ]
Segment B:   B1 [ ]  B2 [ ]  B2.5[ ]  B3 [ ]  B4 [ ]  B4.5[ ]  B5 [ ]  B6 [ ]  B7 [ ]  B8 [ ]  B9 [ ]
Segment C:   C0 [ ]  C1 [ ]  C2 [ ]  C3 [ ]  C4 [ ]  C5 [ ]
Segment D:   D0 [ ]  D1 [ ]  D2 [ ]  D3 [ ]  D4 [ ]
Labs:        L0 [ ]  L1 [ ]  L2 [ ]  L3 [ ]  L4 [ ]  L5 [ ]  L6 [ ]

ADRs: 001 [ ] 003 [ ] 010 [ ] 013 [ ] 014 [ ] 015 [ ] 022 [ ] 023 [ ]
      C0 vector-store ADR [ ]   D0 tool-interface ADR [ ]
Study cards written: ___ / sessions
```

---

## §11. Repo setup — session 1 inline (replaces FRESH-START.md; you type everything)

> **Order amended 2026-12-24 (owner):** `.gitignore`/`.env.example` now come BEFORE the GitHub-repo step (guard-first — the remote is idle until push, so the reorder is risk-free), and repo creation gained three documented methods (website primary · VS Code Publish · `gh` CLI). learning.md §8.1.2 mirrors this as **Step 4 — Git procedure** (4.1–4.5) with old Steps 9/10 as Steps 5/6.

**Step 1 — write `.gitignore` (exact content; has NO v1 mistakes):**
```
.venv/
__pycache__/
*.pyc
.env
.vscode/
archive/
```
**Never add** `*.md` (would untrack all docs) or `.env.example` (must stay tracked).

**Step 2 — write `.env.example`:**
```
# This file documents the environment variables needed.
# NEVER put real keys here.
LLM_PROVIDER=gemini
```

**Step 3 — create the GitHub repo manually** (browser = primary; alternatives VS Code Publish / `gh` CLI are documented in learning.md §8.1.2 4.4): github.com → New repo → name `chatbot-lab` → **Private** → empty (no README) → Create. Keep the empty-repo page open.

**Step 4 — init + first commit + push** (PowerShell, folder with a space → always quote):
```powershell
git init
git branch -M main
git add -A
git status            # REVIEW: .env NOT listed, archive/ NOT listed
git commit -m "a0: scaffold chatbot-lab — governing docs + skeleton per architecture §6"
git remote add origin <url GitHub showed>
git push -u origin main
```
If `git status` shows `.env` → STOP, fix `.gitignore`, `git rm --cached <file>`, re-commit. Never push secrets.

**Step 5 — skeleton per architecture §6** (`.gitkeep` in every empty dir — git ignores empty folders), then straight into A0 (§4): keys by curl · quotas → architecture §22 · ADRs in your words · `pyproject.toml` + ruff + `Makefile` · `make lint` green.

**PowerShell trap:** `>` writes UTF-16 — use `Out-File -Encoding utf8`; verify first bytes ≠ `FF FE`.

---

*End of Plan-v3. Update §10 and the study cards as you go. Amend §1.3 only by adding `AM-2x` rows — never by quietly shrinking a done-when.*
