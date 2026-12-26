# learning-STRUCTURE.md — universal shape for `learning.md` (any project)

> **In-folder copy** (this project's source of truth, per "all project files live in `docs/`") of the global master that lives outside all projects at `D:\Python_app\learning-STRUCTURE.md`. Pointed by this project's `RULES.md` for first creation. One structure → many project instances.
>
> **Load lifecycle (min context):**
> 1. **First creation** of a project's `learning.md` → load once.
> 2. **First few updates** → load on demand while habits form.
> 3. **After that** → the shape is self-sustaining *inside* the project's `learning.md`; even RULES rarely points here (pointer kept as fallback — never forgotten).
>
> **Why universal:** creation is momentary, but every project's completed `learning.md` = 100 % of that build's knowledge — reusable for **knowledge transfer · interview cracking · exact recreation of the project**. Lessons that improve *the structure itself* get merged back into this global file, so it evolves across projects.

---

## 1. Global visual structure (order is fixed — sections never renumbered, never reordered)

```
H1  title + blockquote (created date, update cadence, interview-prep purpose)
H2  1.  Project at a glance      ← kept current, overwritten each milestone
H2  2.  Decisions (ADR index)    ← table, append rows
H2  3.  Feature log (WH Q&A)     ← append-only blocks, chronological
H2  4.  API reference            ← one block per route, update in place when route changes
H2  5.  Bugs & fixes             ← append-only blocks, chronological
H2  6.  Auth & security          ← update in place
H2  7.  Config & environment     ← table, append rows
H2  8.  Operations               ← update in place (production procedures)
H2  9.  Session log              ← append 1–3 dated lines per session
H2  10. Commit & push log        ← append 1 line per commit (human)
H2  11. Study cards              ← append Plan-v3 §7.3 blocks
H2  12. Open questions & TODO    ← checkboxes, tick + move note when done
```

**Growth rule:** §1/§4/§6/§7/§8 = *mutate in place* (current truth). §3/§5/§9/§10/§11 = *append-only history*. §2 = append rows. §12 = checkboxes.

## 2. Content arrangement rules

- **Chronology inside append sections:** oldest on top, newest appended at the bottom of that section.
- **Numbering:** features `F-1, F-2…` · bugs `B-1, B-2…` — numbers never reused, never renumbered.
- **Every entry carries a date + milestone tag** (`2026-12-21 · Day 1 · A0`).
- **Cross-links:** entry mentions an ADR → write `ADR-003`; mentions a plan gate → `Plan-v3 C3`. Never paste spec text — cite.
- **One fact, one home:** spec text lives in PRD/arch/Plan — `learning.md` records *what we did, why, proof* + cites.
- **Interview-first ordering inside an entry:** WHY (why-this-only) before HOW — interviewer logic.

## 3. Formatting conventions (visual)

| Element | Convention |
|---|---|
| Entries | `### F-<n>: <name> — <date> — <milestone>` (H3, bold-free) |
| Field labels | `What:` `Why:` `How:` `When used:` `Why this only:` `Touch:` `Test:` `Breaks when:` — plain, colon-aligned |
| Logs / code / curl | fenced code blocks, real output only (never paraphrased errors) |
| Indexes (§2, §7) | GitHub tables |
| Session/commit lines | one fenced block, one line each, `YYYY-MM-DD` |
| TODO | `- [ ]` / `- [x]` |
| Purpose/guarantee lines | `>` blockquote |
| No | emojis, colored text, decorative HTML — plain Markdown only |

## 4. Creation template (copy verbatim when creating `learning.md` at A0)

```markdown
# learning.md — living project book (grows with the app)
> Created <date>, first min-milestone <A0>. Update every session end + milestone (RULES §4).
> Built with help from terminal log · AI agent log · commit log · all relevant build info
> → mistake-proof, 100% source of truth for any new reader.
> Interview prep single source: every entry = how / why / when / why-this-only
> + production-level procedures of real app building.

## 1. Project at a glance
What it does · Stack · Run/Test/Lint · Repo URL · Live URL

## 2. Decisions (ADR index)
| # | Decision | why-this-over-alternatives | file |

## 3. Feature log (WH Q&A)
### F-1: <name> — <date> — <milestone>
What: …
Why: …
How: … (file:line)
When used: …
Why this only: …
Touch: …
Test: …
Breaks when: …

## 4. API reference
### <METHOD> <path>
Auth / Body / Response / SSE / curl / Errors — see §4 convention block

## 5. Bugs & fixes
### B-1: <symptom> — <date>
Log: …
Root: …
Fix: …
Prevent: …

## 6. Auth & security
## 7. Config & environment
| Var | Default | Meaning | Where set |

## 8. Operations
## 9. Session log
## 10. Commit & push log
## 11. Study cards
## 12. Open questions & TODO
- [ ]
```

## 5. Visual example — one filled feature entry (the standard to match)

```
### F-1: Degraded reply path — 2026-12-21 · Day 2 · A1b
What:  One shared handler returns a labelled "providers unavailable" message with degraded:true.
Why:   Never fabricate answers; demo mode + total provider failure must look identical (AM-22).
How:   app/services/provider_errors.py catches 429/5xx/timeout after bounded retries; emits SSE done.
When used: manual LLM_ENABLED=false, or all providers failed.
Why this only: separate fake provider would double paths and drift (AM-21 lesson).
Touch: provider_errors.py, chat.py, frontend banner
Test:  pytest test_degraded.py → 4 cases green; curl proof in §9 session log
Breaks when: mid-stream failure → finish_reason=aborted (tokens already sent)
```
