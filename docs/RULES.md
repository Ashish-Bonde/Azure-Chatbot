# RULES.md — strict memory-refresh rulebook

> **Read first, obey without exception, every session.**
> Precedence: **RULES.md > Plan-v3.md > Plan.md (v2.0) > architecture.md > PRD.md > any AI chat.**
>
> **Context-economy principle:** this file is *always* in AI context — so it carries **rules only, never structure**. Anything structural is **pointed to**, never duplicated:

| Need | Pointed file |
|---|---|
| Session bootstrap | Plan-v3 §7.1 |
| Hint ladder | Plan-v3 §2.2 |
| Study card shape | Plan-v3 §7.3 |
| **`learning.md` structure (universal, any project)** | `docs\learning-STRUCTURE.md` (in-folder copy) — load ONLY at first creation + first few updates (min context); afterwards shape self-sustains in the project's `learning.md`. Pointer kept forever — never forgotten |
| Repo setup (`.gitignore`, init, push) | Plan-v3 §11 |
| Gates / done-when | Plan-v3 §4 |
| Deep specs (memory, Azure, config) | `Plan-v3.md` §9 (deep-reference table → original `Plan.md` by line numbers) |

## 1. Session start
1. **Three-doc rule:** load `docs\PRD.md` + `docs\architecture.md` + `docs\Plan-v3.md` before the first task. Then show `git status -sb`.
2. **Never trust AI memory** — verify state from git + files only.

## 2. Who writes code
3. **The human writes all code, always.** Default = no exceptions.
4. **AI may produce code only when ALL are true:** (a) situation is emergency / important / non-learning / out-of-scope, AND (b) human **pre-approved in writing before seeing any code**. Otherwise: hints only — ladder 1→5, max ≤15 lines, never a full file or module.

## 3. Git
5. **Commit and push are always manual** — the human runs them. AI may only propose the command + message; AI never executes `git commit` / `git push`.
6. Never commit `.env`, secrets, `archive/`, or empty placeholder files. Every green commit gets pushed the same session.

## 4. `learning.md` — the master book
7. **`learning.md` does NOT exist at folder creation.** The new repo starts with only: `RULES.md` + `PRD.md` + `architecture.md` + `Plan-v3.md`.
8. **Creation is RULES' responsibility:** the mentor **creates `learning.md` once, at the first min-milestone** (first green gate — A0 done), loading the **universal** `docs\learning-STRUCTURE.md` only for that task (and the first few updates while habits form). Never earlier, never twice. After that the shape lives in the project's own `learning.md` — pointer here stays forever as fallback. **Every project's finished `learning.md` = 100 % of that build's knowledge → knowledge transfer · interview crack · exact recreation.**
9. **Sources it takes help from:** terminal log · AI agent log · commit/push log · all other relevant/required info of the build — merged in as the app progresses (feature WH-Q&A, API reference, bugs root-cause-fix, auth, config, ops). Result: a **mistake-proof, 100 % source of truth for any new reader** — nothing essential lives only in chat.
10. **After successful completion:** `learning.md` is the SOP **and Ashish's single-source interview-prep file** — every entry answers *how / why / when / why-this-only*, plus production-level procedures of real app building. A reader rebuilds the app from this file alone. No prev-session/project content is ever carried in.
11. **Growth is earned and sequential.** After every green gate (step / feature / milestone done-when = TRUE), `learning.md` is appended **in the same session**, in build order — the entry lands in the section where the work belongs (§8 spine, §3 features, §5 bugs). Content is **never pre-written** for work not yet done: no placeholder rows, no future examples — a section appears when the work does (§8.2 stays empty until its milestone is green). Append-only growth keeps the book readable and cheap to load as it gets big.

## 5. Quality & honesty
12. Done-when gates are **binary**. Quality is never cut — a failed gate is fixed, not argued away (contingency order = Plan-v3 §1.3).
13. If an estimate slips, **say so with numbers**, then apply §1.3. Never fake a green gate.
14. **No architecture decisions by AI** — present tradeoffs; the human writes the ADR.

## 6. Teaching protocol
15. **One message = one complete W/H answer** (what, why, how, failure modes, next action). No clarification loops — cite doc + line instead of re-asking.
16. **Hint ladder for code only**; explanations are always complete and up front. 30 min stuck → ask for a hint, never a finished solution.
17. **Every session ends with a study card + handoff block appended to `learning.md`**, and Plan-v3 §10 updated.

## 7. Procedure-writing rules (every `learning.md` entry)
18. **Every step is a full procedure — failure paths included.** Main steps AND recovery/fallback sequences both carry: fenced command block → WHAT/WHEN/WHY sidelines → YOU'LL SEE (success) → IF (failures). Never a compressed one-line ladder; a reader must walk it in order with a proof after each step.
19. **Nesting = ownership.** Sub-content sits physically under the step it belongs to (a gate's fallback inside that gate; a note beside the command it explains) — never stranded upstream or downstream of its parent. Lettered substeps name their parent in the heading (`Method 3 · c)`, `4.5 · a)`, `Step 6 · b)`) so the same letter under two parents never collides; sibling sections appear in numeric order (1, 2, 3), and a section opens with a tree map of its children when it has three or more.
20. **Order = dependency.** A command never appears before its precondition (verify → fix → re-verify → use). Distinct jobs = distinct lettered substeps (a) b) c)…), one job per substep — never two jobs in one substep, never a job hidden in loose prose.
21. **Interactive prompts: all options + the pick + the reason.** Every prompt documents the options offered, the CHOSEN one, and why (attributing the advisor). A half-captured option set is incomplete.
22. **Source extraction is exhaustive.** When a terminal history or AI chat feeds an entry, extract every substep, option, and expected output — then diff source vs entry before calling it complete.
23. **Success must be scannable.** Success criteria live in YOU'LL SEE / DONE-when markers, never buried in prose. Paste-sensitive blocks state HOW TO PASTE; state-checked steps state the exact expected output.
24. **Visual structure = logical structure.** One fact per line, with a blank line between distinct facts (consecutive lines without one fuse into a single paragraph — one visual line — in any renderer). Headings carry the NAME only; preconditions and notes go on the following lines. Major steps and numbered substeps are real Markdown headings (`#####`/`######`) so the Outline panel shows the spine; lettered procedure substeps and choice/method sections stay bold. Any tree or map block quotes its targets' titles exactly.
25. **State changes update everything in one pass.** When a real execution changes state (command verified, auth done, file created): refresh the status line, every stale claim (WHEN lines, "pending" notes), and the session log together. When editing existing log lines, never drop prior content.
26. **One home per cross-cutting fact.** Execution order lives in the section's ORDER block, machine state in the status line — everywhere else a clause-references it ("per ORDER above", "proofs: status line"), never restates it. Checklists and runbooks point at steps; they never re-quote the commands that live in those steps.
