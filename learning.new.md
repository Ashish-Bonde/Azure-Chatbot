# learning.md — living project book (grows with the app)

> Created 2026-12-21 · Day 1/10 · pre-A0 — by explicit owner instruction: setup content needed before first code line (RULES §4.8 timing waived in writing; first green gate = A0, recorded in §9).
> Update every session end + milestone (RULES §4). Sources: terminal log · AI agent log · commit log · all build info.
> Purpose: end-to-end project learning → a fellow person recreates the same project in **least time, least effort, zero mistakes**. Interview reference = by-product of this quality, never a separate file.
> Interview read path (never maintained separately): 15 min → §1 → §2 → §11 last cards → §12 open drills.

## 1. Project at a glance

What it does: production-grade GenAI chatbot (chat + streaming) built as learning + portfolio project; later grows RAG (Segment C) and agents (Segment D). Source: PRD §1.
Stack: Python 3.14 · FastAPI · Redis (exact + semantic cache, rate limit) · Postgres · Streamlit → Next.js (B7) · Docker · GitHub Actions · Render (A) → Azure Container Apps (B). Source: architecture §2, Plan-v3 §3.1.
Run / Test / lint: TBD at A0 (`make lint` / `make test` / `make run`).
Repo URL: `github.com/Ashish-Bonde/Azure-Chatbot` — created §8 Step 4 (public; owner's chosen name). Local folder still `Azuure Chatbot`: rename deferred — see status line.
Live URL: TBD — A5.
Defense-in-a-block (10 min): TBD at B8 — assembled from §2 rows, cited not copied.

## 2. Decisions (ADR index)

Rows land at A0 (ADRs 001, 003, 010, 013, 014, 015, 022, 023 — in my own words, Plan-v3 §4 A0).

| # | Decision | why-this-over-alternatives | file |
|---|---|---|---|
| D-1 | (pending) lockfile manager: `uv` vs `pip-tools` (PRD §14.6) — decided at A0 | TBD — row holds the slot; why-this-only filled when decided | §8 Step 5 |
| D-2 | venv built with `py -3.14` — default `python` on this machine is 3.10.11, architecture §2 requires 3.14 (owner amended 3.12 → 3.14 on 2026-12-24; 3.12 was a dependency-safety suggestion only) | correct version vs accidental 3.10 environment | §8 Step 2 |

## 3. Feature log (WH Q&A)

Append-only, chronological, oldest on top. First entry F-1 at A1a (`GET /healthz` + `POST /v1/chat`).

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

One block per route; update in place when the route changes. First route at A1a.

### <METHOD> <path>
Auth / Body / Response / SSE / curl / Errors

## 5. Bugs & fixes

Append-only, chronological. Numbering B-1, B-2… never reused.

### B-1: <symptom> — <date>
Log: …
Root: …
Fix: …
Prevent: …

## 6. Auth & security

Current: Segment A = static `X-API-Key` header, service protection only, not user auth (architecture §11.1). Target B2 = argon2id + JWT (architecture §11.2). Full state updated per milestone.

## 7. Config & environment

| Var | Default | Meaning | Where set |
|---|---|---|---|
| `LLM_PROVIDER` | `gemini` | selected provider (AM-21: dev = real Gemini, manual calls) | `.env` (`.env.example` line 3) |

Full table grows at A0/A1 (Plan.md §10 lines 1373–1435 = deep reference).

## 8. Operations

> **This section is the timeline spine of the book.** §8.1 = how the project starts (read top to bottom to recreate). §8.2 = how it ships (deliberately at the end, because CI/CD and deploy are built last — B1/B6). Two ways to use: follow the order once end-to-end, or jump to a step by number when returning.

### 8.1 Bootstrap — zero to first line of code (linear procedure)

> Any new Python project folder, Windows + PowerShell + VS Code. Sources: Plan-v3 §11 (order authority) · real terminal history (real errors, real outputs). Rules: work top to bottom — each step's NEXT pointer names the following step; each step's IF line handles what can go wrong *at that step* (no cross-referencing while following the flow). **Sideline rule: every command block carries a `#` comment answering three questions — WHAT it does · WHEN to run it · WHY (or why this form). You never run a line you cannot explain.** Rule zero: path has a space (`D:\Python_app\Azuure Chatbot`) → quote every path. Use the VS Code terminal (Ctrl+`): it opens inside the project folder and is PowerShell.

**Status (2026-12-24, latest):** Steps 0–3 ✓ (where.exe proof still to run) · 4.1 ✓ · gh 2.108.0 ✓ + **auth DONE — Logged in as Ashish-Bonde (HTTPS + credential helper)** · **4.4 ✓ repo `Ashish-Bonde/Azure-Chatbot` (created public as Azuure-Chatbot, renamed) — origin RE-POINTED + verified: `remote -v` = Azure-Chatbot.git fetch+push** · **local folder rename `Azuure Chatbot` → `Azure Chatbot` DEFERRED (opencode locks paths mid-session — rename outside any session, then rebuild venv)** · 4.3 `git init` ✓ / **`git branch -M main` PENDING** (status shows `master`) · **4.5: two commits made (4a436bd 9 files + 1264f87 git.md, message = Azure-Chatbot) → owner REVERSED both via `git update-ref -d HEAD` (root-commit undo) → back to ZERO commits, 10 files staged / `-M` + commit + push pending** · **4.2 pending — `.env.example` STILL missing (both messages named it anyway — message-truth lesson)** · User-PATH written (registry verify + a.6 restart still pending) → tick in §12.

#### 8.1.1 Sequence at a glance

| Step | What you build (in this order, and why this order) | Done when |
|---|---|---|
| 0 | Preflight — tools exist | versions print (DONE 2026-12-21) |
| 1 | Project folder | you are inside it (DONE) |
| 2 | `.venv` with **Python 3.14** | `.venv` exists, version 3.14 (DONE 2026-12-24) |
| 3 | Activate it | `(.venv)` prompt + `where.exe python` inside `.venv` |
| 4 | **Git procedure: zero → first push** — 4.1 `.gitignore` · 4.2 `.env` · 4.3 `git init` · 4.4 GitHub remote (**choose 1 of 3 methods**) · 4.5 stage → gate → commit → connect → push | GitHub shows your files; gate shows no `.env`/`.venv` |
| 5 | Lockfile + auto-update habit | bytes not `FF FE`; install works |
| 6 | Skeleton folders + `.gitkeep` | `git status` clean — door to first code |

Why this order: environment first (Steps 2–3) because every later tool runs inside it; the Git roof (Step 4) runs guard-first — `.gitignore` before any add so secrets and `.venv` can never enter history (4.1), secrets ready and already ignored (4.2), local logbook only after files exist to commit (4.3), remote created empty before push so the README trap cannot fire (4.4) — and local-first means the create-and-wire command has a `.git` to write into: one pass, no return trips, first history last in the roof (4.5); lockfile (5) once packages start landing at A0/A1; skeleton (6) last, immediately before code.

---

#### 8.1.2 Steps 0–6 — the procedure

##### Step 0 — Preflight: confirm the tools exist

FIRST, ask Python and Git for their version numbers:
```powershell
python --version   # WHAT: ask default Python "what version are you?" · WHEN: first command of any project · WHY: proves which version a plain `python -m venv` would copy (here 3.10.11 = wrong for this project)
git --version      # WHAT: ask Git the same · WHEN: before any repo work · WHY: "not recognized" here means install git-scm.com first, everything else will fail
py -0p             # WHAT: launcher lists EVERY Python installed + its path · WHEN: you need a specific version (Step 2) · WHY: shows 3.14 default, 3.12, 3.10 — the project needs `-3.14` (arch §2)
py --list          # WHAT: lists Python versions detected by the launcher or Python Install Manager · WHEN: before creating a virtual environment or selecting a Python version (Step 2) · WHY: confirms which versions are available, so you can choose the correct -3.x instead of accidentally using the default Python version
```
YOU'LL SEE on this machine (recorded): `Python 3.10.11` · `git version 2.56.1.windows.1` · launcher list: 3.14 (default `*`), **3.12**, 3.10.
WHY it matters here: the default `python` is 3.10.11, but architecture §2 mandates 3.14 — so every venv in Step 2 must be built with `py -3.14`, never plain `python`. This one reading prevents building the whole project on the wrong version.
IF:
i. `'python' is not recognized` → not installed / not on PATH → install from python.org, tick "Add to PATH", restart terminal.
ii. `'git' is not recognized` → install git-scm.com, restart VS Code.
An error here is a gauge reading, not a failure.
NEXT → Step 1.

##### Step 1 — Be inside the project folder and if not move to correct one.

FIRST, ask the terminal where it is standing:
```powershell
pwd   # WHAT: print working directory = show the full path of the folder you are in right now (pwd is the short form of Get-Location — both do the same job)
      # WHEN: first thing in a new terminal, BEFORE creating files or running installs
      # WHY: every file you create and every command you run acts on the folder shown here — check first, never assume
```
YOU'LL SEE: a small table:
```
Path
----
D:\Python_app\Azuure Chatbot
```

IF `pwd` already shows `D:\Python_app\Azuure Chatbot` → you are already in the right room — skip the `cd` below.
IF it shows somewhere else — or worse, the OLD project `D:\Python_app\Chatbot Azzure` (a different folder with a confusingly similar name) — move into THIS project's room:
```powershell
# the path contains a space → always quote it, or PowerShell splits it into two words
cd "D:\Python_app\Azuure Chatbot"   # WHAT: change directory = move the terminal INTO that folder · WHEN: only when pwd showed the wrong place · WHY: quoted, the whole path travels as one word; every later command then runs in the project room
```

THEN confirm the jump landed:
```powershell
pwd   # ask the same question again: where am I now? Expected: D:\Python_app\Azuure Chatbot
```

**IMPORTANT:** If `pwd` already shows the correct project folder, skip `cd`.

A navigation shortcut — `cd (git rev-parse --show-toplevel)`, "jump to the project top from anywhere" — exists but only starts working AFTER `git init`; it is filed at Step 4.3 with its full explanation, so this step stays runnable in exact order.

YOU'LL SEE: `PS D:\Python_app\Azuure Chatbot>`.
WHY: the folder is the workshop room — git, `.venv`, and every file live *inside* it; nothing floats above it. Separate projects get separate rooms so their libraries can never clash.
IF: a path with a space splits wrong → always quote it (`cd "D:\Python_app\Azuure Chatbot"`).
NEXT → Step 2.

##### Step 2 — Create the virtual environment with Python 3.14.

FIRST, build a private `.venv` folder that carries its own copy of Python 3.14:
```powershell
py -3.14 -m venv .venv   # WHAT: build a private Python room · WHEN: once, at project start, BEFORE any pip install · WHY: -3.14 = correct version (arch §2), not the 3.10 default · -m venv = the venv module · .venv = the room's name
```
YOU'LL SEE: no output on success; `Test-Path .venv` returns `True`, and `py -3.14 --version` prints a 3.14.x version.
WHY: a sealed clean room for one project — libraries installed here (FastAPI, etc.) cannot leak into your other projects, and other projects' libraries cannot break this one. `py -3.14` (not plain `python`) because the default on this machine is 3.10.11 and architecture §2 requires 3.14 — plain `python -m venv` would silently copy the wrong version (exactly what happened in the old Chatbot Azzure project: its `.venv` was 3.10.11). (History: the doc first suggested 3.12 as a dependency-safety pick; owner amended to 3.14 on 2026-12-24 — dependency compatibility gets verified at A0/lockfile time.)
IF: you built `.venv` with the wrong version — plain `python -m venv` (copies 3.10) or `py -3.12 -m venv` (3.12, the earlier suggestion) — → `deactivate` (if active) → delete the `.venv` folder → re-run with `py -3.14 -m venv .venv`. Proof the right version landed: `.venv\pyvenv.cfg` says `version = 3.14` and `python --version` prints 3.14.x. Re-running on an existing `.venv` is harmless but pointless — check first.
NOTE: a venv pins ABSOLUTE paths of its own folder — renaming/moving the project folder breaks it (venv must be rebuilt); Windows also refuses the rename while VS Code or its terminal holds the folder open (close everything, rename from a separate PowerShell — real lock hit 2026-12-24).
NEXT → Step 3.

##### Step 3 — Activate the environment and verify which Python is live.

**Step 3 · a)** Enter the clean room:
```powershell
.\.venv\Scripts\Activate.ps1   # WHAT: run this room's activate script → prompt gains (.venv) · WHEN: every NEW terminal window (activation dies with the window) · WHY: puts this room's python/pip first in PATH
```
**Step 3 · b)** Then prove the right Python is active:
```powershell
where.exe python    # WHAT: ask Windows "which python.exe files exist, in priority order?" (first line = the one that runs) · WHEN: right after activating, and whenever you suspect the wrong room · WHY: first answer must point inside .venv — that is the proof; the (.venv) prefix is only a hint. NOTE the .exe: bare `where` in PowerShell is a different command (alias of Where-Object) and prints NOTHING — it cost two empty runs in this project's real history
```
Stronger proof — the interpreter names itself (no PATH guessing possible):
```powershell
python -c "import sys; print(sys.executable)"   # WHAT: run the live python, ask "which file are you?" → it prints its own full path · WHEN: whenever you want iron-clad proof · WHY: must print D:\Python_app\Azuure Chatbot\.venv\Scripts\python.exe — anything else means the wrong room
```
YOU'LL SEE: prompt starts with `(.venv)`; `where.exe python` first line = `D:\Python_app\Azuure Chatbot\.venv\Scripts\python.exe`; `python -c ...` prints that same path.
WHY: activation puts *this* project's Python first in the PATH for this window only — from now on `pip install` lands inside `.venv`. The `(.venv)` prefix is your constant reminder of which room you are standing in; `where.exe python` and `sys.executable` are the hard proof behind the reminder.
IF:
i. *"running scripts is disabled on this system"* (execution policy) → run this window-only fix, no admin rights needed:
```powershell
(Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned) ; (& "D:\Python_app\Azuure Chatbot\.venv\Scripts\Activate.ps1")
# WHAT: allow scripts for this window, then run activate · WHEN: only if activation is blocked by policy · WHY: -Scope Process = the fix dies with the window (nothing permanent, no admin) · RemoteSigned = local scripts allowed
```
`-Scope Process` = the fix dies with the window; nothing permanent changes (this exact line appeared 240 times across past terminal histories — it is the standard workaround).
ii. an old prefix like `(venv310)` shows instead → `deactivate` first, then activate the right one.
NEXT → Step 4.

##### Step 4 — Git procedure: from zero to first push.

Why ONE roof: the guard files (4.1–4.2), the local logbook (4.3), the destination (4.4) and the first history (4.5) are one story — split across the book they invite ordering mistakes. Order inside the roof, and why: `.gitignore` **before anything can be staged** (a guard written after history begins is the exact v1 disaster this project escaped) → secrets created and already ignored (4.2) → `git init` only after files exist to commit (4.3) → remote created **empty** (the README trap cannot fire) (4.4) → stage → gate → commit → connect → push (4.5).

**Git in one breath** (concepts before commands — full concepts reference: `docs\git.md`):
- **git** = snapshot history for code — prod runs on it: code review, rollback and CI all start from commits.
- **repo** = this project folder + hidden `.git` logbook — 4.3 opens it.
- **commit** = one sealed snapshot + a WHY message — the atom of history; a seal is permanent.
- **stage** = the review box between edits and seal — 4.5a fills it, 4.5b gates it, 4.5c seals it.
- **remote** = the GitHub copy of this repo, nicknamed `origin` — 4.4 creates it empty, 4.5e uploads to it.
- **branch & main** = a movable LABEL pointing at a commit; `main` is the trunk label (git's old default was `master`) — full story where you use it, at 4.3.
- **merge** = join a branch's line back into `main` — not needed during bootstrap (this project runs on `main` only); taught in `docs\git.md`.
- Everything below is this loop, once: **edit → add (box) → status (gate) → commit (seal) → push (upload)**.

###### 4.1 — Write `.gitignore` BEFORE anything can be staged.

**4.1 · a)** Create `.gitignore` in the project root with exactly these 6 lines (Plan-v3 §11 — no v1 mistakes):
```
.venv/
__pycache__/
*.pyc
.env
.vscode/
archive/
```
**Three ways to create it — pick ONE (all land the same 6 lines):**

**Option A — PowerShell one-shot (recommended; byte-clean by construction):**
```powershell
$c = @'
.venv/
__pycache__/
*.pyc
.env
.vscode/
archive/
'@                     # WHAT: here-string — the 6 lines above held exactly as shown, in variable $c · WHEN: 4.1, once · WHY: content must match Plan-v3 §11 byte for byte
[System.IO.File]::WriteAllText("$PWD\.gitignore", $c, [System.Text.UTF8Encoding]::new($false))
# WHAT: write the file at current folder · WHEN: 4.1, before ANY git add · WHY: no-BOM UTF-8 — plain > writes UTF-16 (FF FE) which git/tools read as garbage
```
(Why Option A's long line instead of `>` or `Out-File`? PowerShell 5.1's `>` writes UTF-16 and `Out-File -Encoding utf8` adds a 3-byte BOM; `WriteAllText` with no-BOM encoding removes every doubt — same technique reappears at Step 5 (lockfile), one method to learn instead of two.)

**Option B — step-by-step (`ni` + Notepad; the beginner-proof path):**
```powershell
pwd                       # WHAT: display current directory · WHEN: before creating .gitignore · WHY: prove you stand in the project root — files land where the prompt points
ni .gitignore -ItemType File
# WHAT: ni = New-Item, -ItemType File = create an EMPTY .gitignore · WHEN: before any git add or first commit · WHY: split "make the file" from "fill the file" — each half checkable on its own
notepad .gitignore        # WHAT: open that empty file in Notepad · WHEN: right after ni · WHY: paste by hand, Ctrl+S, close — zero encoding to think about
```
Paste the 6 lines above into Notepad → **Ctrl+S** → close. (For this plain-ASCII content Notepad writes no `FF FE` either way — step **b** below still proves the bytes.)
```powershell
Get-Content .gitignore    # WHAT: print the file's lines · WHEN: right after saving · WHY: you should see exactly the six rules — proof the paste worked
```

**Option C — one pipeline line (create + fill together):**
```powershell
@(".venv/", "__pycache__/", "*.pyc", ".env", ".vscode/", "archive/") | Set-Content .gitignore
# WHAT: build the 6 lines as an array → pipe into Set-Content = write them to the file (creates it if missing)
# WHEN: you want a single line and no Notepad
# WHY: same six rules, no here-string needed
# ⚠ Set-Content OVERWRITES an existing file's contents — never rerun blindly on a hand-edited .gitignore
# ⚠ PS 5.1's default encoding is not guaranteed no-BOM — step b below is still the judge
```

**4.1 · b)** Then verify BOTH things — content and bytes:
```powershell
Get-Content .gitignore    # WHAT: print the lines · WHY: all six rules present, in order — content proof
$b=[System.IO.File]::ReadAllBytes(".\.gitignore")                 # WHAT: read file as raw bytes into $b · WHEN: right after writing any text file on PowerShell · WHY: catches UTF-16 poison before git ever sees it
($b[0..2] | ForEach-Object { $_.ToString('X2') }) -join ' '        # WHAT: print first 3 bytes as hex · WHY: 2E 76 = ".v" = good · FF FE = UTF-16 = broken
# correct starts 2E 76 (".v") · FF FE = UTF-16 = broken for git
```
YOU'LL SEE (real run, 2026-12-24): `Get-Content` printed exactly the 6 lines · hex `2E 76 65` = `.ve` → content PASS · encoding PASS (no `EF BB BF` BOM, no `FF FE`) · correct location (project root). The file is ready; staging itself still waits for 4.5's gate.
WHY before any add: git tracks *everything* by default; tracking `.venv` caused a real **1,475-changes** disaster in VS Code (old project). The `.env` line is the security line — API keys must never leave your machine. The oil filter: 5 seconds during assembly vs full disassembly to clean later. Never add `*.md`, `*.txt` or any blanket rule (each would untrack a whole class of files you may need), and never `.env.example` (must stay tracked).
IF:
i. files were already staged before this file existed → `git rm -r --cached .venv` (keeps files on disk, removes from git's memory).
ii. `fatal: pathspec '.venv' did not match any files` when you try that → **good news**: gitignore was written in time and `.venv` was never tracked — success in disguise (this exact "error" happened in the old project and was harmless).
NEXT → 4.2.

###### 4.2 — Create `.env.example` (safe template) and `.env` (real keys).

**4.2 · a)** Create both files:
```powershell
ni .env.example -ItemType File   # WHAT: ni = New-Item, -ItemType File = empty file · WHEN: 4.2, before git init · WHY: this template IS committed — it teaches every future reader which env vars exist
ni .env -ItemType File           # WHAT: the real-keys twin · WHY: stays untracked (4.1's fourth line) — real values never enter git
```
**4.2 · b)** Then type into `.env.example` the exact template (Plan-v3 §11 — authoritative content):
```
# This file documents the environment variables needed.
# NEVER put real keys here.
LLM_PROVIDER=gemini
```
Real Gemini/Groq API keys go into `.env` **only** — obtained at A0 by curl (PRD §9 A0); that file is already ignored by 4.1's fourth line, so it can never be committed.
WHY two files: the example teaches every future reader (yourself in 3 months, a reviewer, CI) *which* variables the app needs without leaking a single secret. Rule: real values never enter git, images, or logs.
YOU'LL SEE (later, at 4.5's gate): `git status` lists `.env.example` and must **never** list `.env`.
IF: keys ever pasted into `.env.example` or any tracked file → rotate the key immediately (it is compromised), fix the file, continue.
NEXT → 4.3.

###### 4.3 — Initialize the local repository and name the branch `main`.

FIRST:
```powershell
git init             # WHAT: create hidden .git = the local logbook · WHEN: Step 4.3's slot — after 4.2, before 4.4, once per project · WHY: from here git CAN track changes — the first actual snapshot is 4.5c's commit
git branch -M main   # WHAT: rename branch master → main · WHEN: right after init, before first push · WHY: GitHub's standard is main; -M forces the rename even with zero commits
```
YOU'LL SEE: `Initialized empty Git repository in D:/Python_app/Azuure Chatbot/.git/` (forward slashes are normal). Right after, `git status` shows untracked files *without* `.venv` — proof 4.1 worked.
WHY: `git init` puts an EMPTY logbook on the workshop wall — it creates the repository infrastructure, NOT a snapshot; the first restorable snapshot lands at 4.5c's commit. This line IS "create a git repository from the command prompt": no website or GUI is needed for the LOCAL repo (VS Code's Source Control button just runs this same command behind the scenes); only the remote/GitHub half needs Method 1–3 at 4.4. `-M main` renames the old default `master` to the modern standard `main` *before* the first push, so GitHub and your machine agree on the name from commit #1.

**Branches, in one breath** (the words `main` / `master` keep appearing):
- A **branch** = a movable label pointing at one commit; every new commit drags the label forward. That is the entire branching model.
- Your repo starts with exactly ONE branch. git's historical default name was `master`; since 2020 GitHub names new repos' default `main` (the modern standard) — the `-M` above just aligns your label with it BEFORE commit #1, so nothing ever has to be renamed later.
- **This bootstrap runs on `main` only** — one line of history, no feature branches yet. Branch commands for later (list / create / switch) live in the Step 4 cheatsheet.
- Proof anytime: `git branch` (lists them, `*` = where you stand) or `git branch --show-current` (just the name).

IF:
i. VS Code source control says *"does not have any source control history items"* → normal, zero commits yet.
ii. `git log` says `fatal: your current branch 'master' does not have any commits yet` → normal; history exists only after 4.5's commit. This confused you in the old project — it is not an error.
iii. `git status` already works (`.git` exists — e.g. VS Code's Initialize Repository was clicked) → the repo is ALREADY initialised: do NOT repeat `git init` (harmless but pointless) — jump straight to `git branch -M main`.
iv. `git status` says `On branch master` → `git branch -M main` has not run yet (`git init` always starts on `master`) → run it now, before any commit or push — not an error, just an unfinished FIRST block.

DAILY NAVIGATION (from NOW on — the repository exists, so this works):
```powershell
cd (git rev-parse --show-toplevel)
# WHAT: three steps squeezed into one line —
#   1. git rev-parse --show-toplevel → asks git "where does this project's top folder begin?" and prints the answer
#      (git prints paths with forward slashes: D:/Python_app/Azuure Chatbot — same path, just different furniture)
#   2. the parentheses ( ... )       → PowerShell rule: "run what's inside first, take its printed answer"
#   3. cd                            → move into whatever path came back
# WHEN: daily use — you are deep inside a subfolder (e.g. backend\app\api) and want back to the project top
#       without typing the long path. Before this step it errored with "fatal: not a git repository".
# WHY: git always knows the project root — you never retype it, so no typos, and the same line works in ANY
#      repo on this machine
```
THEN verify with `pwd` — it should show the project top (`D:\Python_app\Azuure Chatbot`) again.

**What the words mean (so the line stops looking like a password):**
- `rev` = short for **revision** — git's word for one saved snapshot (a commit). Branches and tags are just labels pointing at revisions.
- `parse` = take input apart and come back with the interpreted answer (like parsing a sentence to understand it).
- `rev-parse` = git's universal *"resolve this for me"* tool: give it a name (branch, tag, `HEAD`, a path) and it answers with the concrete facts behind that name.
- `show` = print the answer on screen (instead of using it internally).
- `top-level` = the highest folder of the project = the folder that contains `.git` = the project root.
- Whole line, in human words: **"resolve — and print — the top folder of the repository I am standing in."** The `cd` then walks there.
NEXT → 4.4.

###### 4.4 — Create the GitHub repository (choose ONE of three methods).

WHAT: an empty repo on GitHub.com = the destination 4.5's push ships to. `git init` (4.3) already made the LOCAL logbook — nothing online exists yet. Git installed on `C:` and project on `D:` never matter: PATH reaches every drive.
WHY empty: if GitHub auto-creates a README, your first push is rejected *non-fast-forward* (two histories that refuse to merge); an empty remote means your local files become the first and only history. This trap was caught before it fired in the old project.
WHAT is what: `git` = local version control (logbook on your machine) · `gh` = GitHub's official CLI = the New-repository *page* in command form · `git push` = ship local logbook to whichever method set up the remote.

TREE — how this section nests (pick exactly ONE method):

```
4.4 — Create the GitHub repository (choose ONE of three methods)
├── CHOOSER — which method in the next project
├── METHOD 1 — VS Code Publish button (Source Control panel) . . steps 1–8
├── METHOD 2 — GitHub website . . . . . . . . . . . . . steps 1–5
└── METHOD 3 — GitHub CLI (gh) — terminal alternate . . ← this project's path
    ├── Method 3 · install) One-time install (winget)
    ├── Method 3 · a) Verification gate → a.1 … a.6
    ├── [not installed] box — fallback from a.1/a.2/a.3
    ├── Method 3 · b) Sign in
    └── Method 3 · c) Create the remote → Variant A | Variant B
```

**CHOOSER — which method in the next project:**

| Your situation | Pick | Why this one |
|---|---|---|
| Live in VS Code, dislike terminal typing | **Method 1 — VS Code Publish button** | clicks instead of commands; requires `.gitignore` to exist first |
| Zero installs, first time, want to *see* every toggle | **Method 2 — GitHub website** | one page; visible toggles = the README trap is avoided by eye |
| Terminal-native, many repos, automation | **Method 3 — GitHub CLI (`gh`)** | repo creation as a command; one-time install + auth |

**METHOD 1 — VS Code Publish button (Source Control panel).**
WHAT: Source Control view (Ctrl+Shift+G) shows one of two buttons — **Initialize Repository** = local `git init` only (= 4.3's job) · **Publish to GitHub** = create remote + wire origin + push, one click (collapses 4.4 + 4.5d + 4.5e).
WHEN: zero terminal typing, already in VS Code; good default for the NEXT project once you've done it by hand once.
WHY not chosen here: RULES §3.5 keeps you typing real commands — that's where the learning lives; and Publish pushes every not-yet-ignored file, so it is only safe once 4.1 exists.

PROCEDURE:
1. preconditions already met when following top-down: 4.1 (the guard) + 4.3 (init) — you are at 4.4, so both are done
2. Ctrl+Shift+G → Source Control panel
3. button says **Publish to GitHub** → click it
   - if it says **Initialize Repository** instead → Step 4.3 was skipped → run it first, then return here
4. sign-in prompt (first time only):
   - **Sign in with GitHub** → browser opens → **Authorize**
   - back to VS Code
5. repo-name prompt: default = folder name (`Azuure Chatbot`)
   - **overwrite with `Azure-Chatbot`** (owner's chosen name — Plan-v3 §11's `chatbot-lab` superseded, status line)
6. visibility prompt: choose **Private**
7. wait for the notification
8. verify with the 4.5f trio (branch name · `git remote -v` · the repo web page)

YOU'LL SEE:
- toast: `Successfully published github.com/Ashish-Bonde/Azure-Chatbot`
- Source Control header stops offering Publish (repo now has a remote)
- `git remote -v` shows `origin → Azure-Chatbot.git`

IF:
i. Publish before 4.1 → `.venv` (later `.env`) can be committed and pushed → delete the repo on GitHub, redo from 4.1. ⚠ ORDER WARNING: never Publish before 4.1.
ii. no Publish button visible → either Step 4.3 hasn't run (run it, then return here), or a remote already exists (done → verify at 4.5f).
iii. repo landed as `Azuure-Chatbot` → wrong name: EITHER delete it on GitHub and republish with `Azure-Chatbot` (step 5), OR rename it as the owner did in the real run (`gh repo rename`) — if origin was already wired, repair the URL at 4.5d IF afterwards.
iv. "repository already exists" → that name is taken on your account → delete the existing empty repo first, or pick Method 2 / Method 3 instead.

**METHOD 2 — GitHub website.**
WHAT: the New-repository page in a browser — zero installs, every trap-avoiding toggle visible before you commit.
WHEN: this project's choice (Plan-v3 §11), and any zero-install situation.
WHY: one page, no tools installed, every trap-avoiding toggle visible before you commit to it.
PROCEDURE:
1. github.com → **New repository**
2. name `Azure-Chatbot` (owner's fixed name — not a preference; supersedes Plan-v3 §11's `chatbot-lab`)
3. visibility **Private** (portfolio can go public later)
4. **ALL toggles OFF** — NO README, NO .gitignore, NO license
5. **Create** → keep the resulting page open — its URL feeds 4.5d
YOU'LL SEE: a page showing *"...or push an existing repository from the command line"* and **no files**.
README note: GitHub does NOT require a README to push (the old chat claimed it does — wrong). This project's seed files are the tracked governing docs; the README skeleton is an A0 task (PRD §9 A0).
IF:
i. 404 on the repo page → you did not finish creating it; go back and Create.
ii. the repo shows files → it was created with a toggle ON → delete the repo and recreate it empty.
iii. asked to log in → browser session; no `gh` CLI needed for this method.

**METHOD 3 — GitHub CLI (`gh`) — terminal alternate.**
WHAT: GitHub's official CLI = the New-repository page as a command. `git` alone cannot create GitHub-side repos; website / VS Code / `gh` can.
WHEN: terminal-native workflows, creating many repos, scripting. Optional — first requires the one-time install + a) verification gate + b) sign-in below.
WHY optional: the website does the same job for free; `gh` only saves the visit (and adds one-time install + auth).

**Method 3 · install) One-time install (winget)**

PROCEDURE (one time only, if you pick this method — order matters):
```powershell
winget install --id GitHub.cli   # WHAT: install GitHub CLI via Windows package manager · WHEN: once, before the first gh command · WHY: git's C: location is irrelevant to all of this — PATH reaches every drive
# then CLOSE and reopen the terminal (PATH refresh), then:
```
Trust note (about the line above): `winget` = Microsoft's official Windows Package Manager and `GitHub.cli` = GitHub's official CLI package — the pairing is in GitHub's own install docs (verified against both official docs, 2026-12-24). Curious minds can inspect first: `winget show --id GitHub.cli --source winget` (publisher, installer, source).
**Method 3 · a) Verification gate**

Run before ANYTHING else.
```powershell
gh --version                     # WHAT: proof the CLI loads · WHEN: right after install + terminal restart · WHY: the gate — auth and repo create must never run before this prints a version (this machine: gh version 2.108.0 (2026-12-16))
```
- prints a version → continue to **b)**.
- `'gh' is not recognized` → do NOT reinstall blindly → walk the **fallback a.1–a.6** below — it runs ONLY for this failure, and it is the exact path taken on this machine (2026-12-24) → then come back to **b)**.

**Fallback — runs ONLY if the gate fails**

Steps a.1 to a.6, every step with its own proof:

**a.1 — Is it installed at all?**
```powershell
winget list --id GitHub.cli   # WHAT: ask Windows package manager whether GitHub CLI is present · WHEN: first move after 'gh' is not recognized · WHY: splits "never installed" (→ [not installed] box) from "installed but blind" (→ a.2) — reinstalling a healthy install would waste all of this
```
YOU'LL SEE (this machine): a version row `GitHub CLI  GitHub.cli  2.108.0  winget` → installed → go to **a.2**. `No installed package found` → jump to the **[not installed]** box.

**a.2 — Does the binary file physically exist?**
```powershell
Test-Path "C:\Program Files\GitHub CLI\gh.exe"   # WHAT: does gh.exe sit at the standard install location? · WHEN: a.1 showed it installed · WHY: separates "file missing" (broken install → [not installed] box) from "file present, PATH blind" (→ a.3)
```
YOU'LL SEE: `True` (this machine) → file present, only PATH is blind → go to **a.3**. `False` → broken install → **[not installed]** box.

**a.3 — Prove the binary runs when called by full path (PATH bypass)**
```powershell
& "C:\Program Files\GitHub CLI\gh.exe" --version   # WHAT: run gh.exe directly, ignoring PATH entirely · WHEN: before touching any PATH setting · WHY: if THIS fails the binary itself is broken and PATH was never the problem — fix the disease, not the symptom
```
YOU'LL SEE (this machine): `gh version 2.108.0 (2026-12-16)` → binary healthy → the problem is purely PATH → go to **a.4**. An error here → **[not installed]** box.

**a.4 — Unblock NOW (temporary, this terminal only)**
```powershell
$env:Path += ";C:\Program Files\GitHub CLI"   # WHAT: append gh's folder to THIS session's PATH · WHEN: a.4, only after a.3 passed · WHY: fastest way back to work; vanishes when the terminal closes — a band-aid, not the fix, and that is fine for today
gh --version                     # WHAT: does the short name `gh` resolve now? · WHEN: immediately after · WHY: confirms PATH was the only missing piece (this machine: version printed → go to a.5)
```
YOU'LL SEE: `gh version 2.108.0 ...` → PATH blindness confirmed and bypassed → go to **a.5**.

**a.5 — Make it permanent (User PATH only, no admin)**

HOW TO PASTE: copying from THIS file keeps the line breaks, so pasting the whole block once is fine. If your paste source eats newlines (some chat windows do — real hit, 2026-12-24), paste **one line at a time**, waiting for a fresh prompt after each. Three statements glued on ONE physical line = `Unexpected token '$userPath'` / `Unexpected token 'if'` ParserError.

```powershell
$ghPath = "C:\Program Files\GitHub CLI"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if (($userPath -split ";") -notcontains $ghPath) { [Environment]::SetEnvironmentVariable("Path", "$userPath;$ghPath", "User") }
# WHAT: append GitHub CLI's folder to your USER PATH, only if not already there · WHEN: once, after a.4 proved the fix works · WHY: future PowerShell/VS Code terminals find gh with zero manual steps — user scope only, system PATH untouched, no admin needed
```
**YOU'LL SEE (after each of the 3 lines):** a fresh `(.venv) PS …>` prompt with **no red text and no other output** — silence IS the success signal here (the script deliberately prints nothing).
**IF red** `Unexpected token '$userPath'` / `'if'` appears → that paste glued statements onto one physical line; statements that already ran clean are NOT undone — paste one line at a time and run again (the `if` guard never duplicates the entry).

**a.5 is DONE when BOTH of these hold:**
1. three silent prompts in a row, zero red text; **and**
2. the check below prints `C:\Program Files\GitHub CLI`.

**The real success check (a silent prompt only means "no crash", not "saved"):**
```powershell
[Environment]::GetEnvironmentVariable("Path", "User") -split ";" | Where-Object { $_ -eq "C:\Program Files\GitHub CLI" }
# WHAT: read the PERSISTENT User PATH from the registry and keep only an exact match · WHEN: right after a.5, before a.6 · WHY: `$env:Path` (this session) and User PATH (survives restarts) are different things — only this line proves the fix will outlive the terminal
```
YOU'LL SEE: `C:\Program Files\GitHub CLI` (one line) → condition 2 met → go to **a.6**.
Empty output → the write did not land → re-run a.5 line by line, then this check again.

**a.6 — Persistence check (the step people skip)**
1. Close ALL VS Code windows
2. reopen the project
3. open a fresh terminal
4. run `gh --version`
YOU'LL SEE: the version prints in the FRESH terminal → PATH fix persisted, fallback complete → continue to **b)**.
Still not recognized → a.5 did not land → re-run **a.5**, restart again.

**[not installed] box** (reached from a.1/a.2/a.3) — pick ONE:
- **Method 2** (browser — needs no gh at all, zero install), or
- install with `winget install --id GitHub.cli --source winget`
  - then close and reopen the terminal (PATH refresh)
  - re-enter the fallback at **a.1**

**Method 3 · b) Sign in**

Precondition: only after a) passed (gate green; fallback completed if it ran).
```powershell
gh auth login                    # WHAT: one-time sign-in to your GitHub account · WHEN: once per machine, only after gh --version works · WHY: opens a browser ONCE for the OAuth click (unavoidable), then never again — interactive prompts are read-and-answer, not paste
gh auth status                   # WHAT: print whether the login session is recorded · WHEN: right after gh auth login · WHY: "Logged in to github.com as …" = the proof, not a hope
```
`gh auth login` is an interview, not a paste — arrows + Enter on each question. The exact ladder: every option your terminal offered, the pick Copilot directed, as walked on this machine (2026-12-24).

1. `Where do you use GitHub?`

   - Options: **GitHub.com** (highlighted) · **Other**
   - **CHOSEN: GitHub.com**
   - Why: Copilot — "already highlighted, Press Enter". `Other` = self-hosted/enterprise GitHub, not us.

2. `How would you like to authenticate GitHub CLI?`

   - Options: **Login with a web browser** (as shown in your terminal)
   - **CHOSEN: Login with a web browser**
   - Why: Copilot's directed pick — browser OAuth = one click, no token to mint by hand.

3. `What is your preferred protocol for Git operations on this host?`

   - Options: **HTTPS** (highlighted) · **SSH**
   - **CHOSEN: HTTPS**
   - Why: Copilot — "Select HTTPS and press Enter".
   - WHY HTTPS deeper: rides normal web traffic, zero key setup, pairs with step 4's credential helper; SSH would mean a key pair + registering the public key on GitHub (extra ceremony Azure-Chatbot does not need). The step-4 warning offers the same two choices as escape commands — `gh auth login --git-protocol ssh` or `gh auth login --no-expiring` — both rejected: HTTPS + the auto-refreshing helper is the standard path (2026-12-24).

4. expiring-token warning appears → `How would you like to proceed?`

   - Options: **Set up gh as your Git credential helper (recommended)** (highlighted) · **Continue without it (you manage Git credentials yourself)** · **Cancel**
   - **CHOSEN: Set up gh as your Git credential helper**
   - Why: Copilot — "select the first option (recommended)": Continue without it = you manage credentials → token expires in hours → HTTPS git breaks · Cancel = abort, only valid for switching to SSH.
   - WHY this option: gh's expiring token only auto-refreshes while gh IS Git's credential helper — without it, HTTPS git starts failing within hours. ⚠ Expected side effect: Git's credential config for github.com is updated — visible in your OTHER local repos too (harmless, verified 2026-12-24).

5. One-time code (e.g. `870D-108A`) is copied to the clipboard.

   - Enter opens `github.com/login/device`.
   - Browser: sign in to your GitHub account if asked → paste the code → **Authorize GitHub CLI** (never share the code).

6. Back in the terminal, the success ladder:

```
✓ Authentication complete.
✓ Configured git protocol
✓ Received expiring refreshable token
✓ Logged in as Ashish-Bonde        ← your account name (yours will show your own)
```

YOU'LL SEE: those four ✓ lines, no red → login DONE.

Then: run `gh auth status` (second command above) → prints `Logged in to github.com as Ashish-Bonde` = final proof.

Next: substep **c)** below.

WHY this order: a gh that is not on PATH dies before the browser ever opens — verify the tool first, fix PATH via fallback a.1–a.6 if the gate says so, identify yourself last.

**Method 3 · c) Create the remote — the GitHub repo, from this VS Code terminal**

Different job from b): b) proved WHO you are — this one makes the repo on GitHub.
Precondition: only after b) passes (`gh auth status` green), standing at the project root (`pwd` proves it).

**ORDER — which command runs when (read once, then follow your path):**
- Variant A: run A right here → 4.5 (4.5d wires the printed URL)
- Variant B: run B right here → 4.5 (skip 4.5d — origin already wired)
- Method 2: create the repo on the website now → 4.5 (4.5d wires the URL)

**Pick ONE path below.** Method details live in the CHOOSER table + tree at the top of 4.4 (Methods 1–2 procedures there; this substep = Method 3's two variants).
⚠ Variant A and Variant B are mutually exclusive for the same repo — running both means the second run fails with "already exists". Rules for any path: name **`Azure-Chatbot`** · **Private** · empty.

- **Variant B — RECOMMENDED for this project.** Create + connect in one shot; replaces 4.5d.
- **Variant A — create the empty remote only.** Wiring still owed at 4.5d.
- **Method 2 (browser)** — no `gh` needed; full step-by-step + IFs at **METHOD 2** above. Keep the created page open — its URL feeds 4.5d.

**CLI words you'll meet below (beginner):**
- `gh repo create` — the COMMAND: run program `gh`, do action `repo create` (make a new repository on GitHub). After it: words starting with `--` are OPTIONS (switches), words without `--` are VALUES.
- `--private` / `--public` — visibility OPTIONS: `--private` = only you see the repo; `--public` = everyone. A *missing* visibility flag makes gh ask you interactively — that prompt is exactly the toggle trap we avoid.
- `--source=.` — an option WITH a value, written `--option=value`. The value is a single dot `.` — it means **"the folder I am standing in right now"** (the same thing `pwd` prints). So `--source=.` reads: "use HERE as the source folder". (`gh` also accepts `--source .` with a space instead of `=` — identical meaning.)
- `--remote=origin` — option with value: save the new repo's URL in git's address book under the nickname `origin`. `origin` is not a magic word — just the universal convention every tutorial assumes; any nickname would work.
- `Azure-Chatbot` — a bare word (no `--`) = a value by position: here, the repo NAME that follows `create`.

**Variant B — create AND connect in one shot**

WHEN: per ORDER above — precondition already met: `git init` ran at 4.3, so `.git` exists (never before 4.3: gh must write `origin` into an existing `.git`). Never with `--push`: the upload is 4.5e, after the gate + commit.
```powershell
gh repo create Azure-Chatbot --private --source=. --remote=origin
# WHAT: create the private GitHub repo AND register it as origin, one command · WHEN: after git init, before git push · WHY: replaces "create → copy URL → git remote add" with a single step; a CLI command has no toggles = README trap impossible by construction
```

The command, element by element:

- `gh` — GitHub's official CLI (command-line tool); signed in during b). `gh --version` proves it runs any time.
- `repo create` — the ACTION: subcommand pair meaning "make a new repository on GitHub" (git itself cannot do this — only the website, VS Code, or gh can).
- `Azure-Chatbot` — the repo NAME (a value, no `--`), owner's fixed name (Plan-v3 §11's `chatbot-lab` superseded) → the repo lands at `github.com/Ashish-Bonde/Azure-Chatbot`.
- `--private` — visibility SWITCH: only you see the repo. The opposite switch would be `--public`. Omitting it entirely makes gh *ask* interactively — a prompt = the toggle trap we refuse.
- `--source=.` — "use the folder I'm standing in as the source". The value `.` is the current directory (what `pwd` prints). gh needs this to know WHICH folder's `.git` to connect — it reads the remote config into THIS project's address book, not some other folder.
- `--remote=origin` — after creating, save the new URL in git's address book (`.git/config`) under the nickname `origin` — the conventional name every git tutorial assumes.
- (deliberately absent) `--push` — the upload is 4.5e, only AFTER the gate + first commit; pushing now would upload nothing useful and risk order mistakes.
- (deliberately absent) any other flag — no `--public`, no `--confirm`, no prompts: a fixed command = zero toggles = README trap impossible by construction.

YOU'LL SEE (real-run format):
```
✓ Created repository Ashish-Bonde/Azure-Chatbot on github.com
  https://github.com/Ashish-Bonde/Azure-Chatbot
✓ Added remote https://github.com/Ashish-Bonde/Azure-Chatbot.git
```
→ two ✓ = repo exists AND is wired; the indented line is your repo's URL.

Prove the wiring immediately:
```powershell
git remote -v   # WHAT: print the registered fetch/push URLs · WHEN: right after Variant B · WHY: origin must point at YOUR new repo, not a leftover URL
```
YOU'LL SEE:
```
origin  https://github.com/Ashish-Bonde/Azure-Chatbot.git (fetch)
origin  https://github.com/Ashish-Bonde/Azure-Chatbot.git (push)
```
→ c) done for Variant B. Continue at 4.5 (skip 4.5d — origin is already wired).

IF:

i. run before 4.3's `git init` (out of order) → `current directory is not a git repository. Run git init to initialize it` → run Step 4.3 first, then return to this line. (Real hit 2026-12-24: the command itself is fine — `--source=.` needs an existing `.git` to connect.)
ii. `repository already exists` → Variant A (or the website) created it earlier → pick ONE: delete the just-created empty repo on GitHub and rerun B, or keep it and wire it at 4.5d with `git remote add` instead of B.
iii. gh asks whether to push local commits → **No** — nothing exists to push yet (push is 4.5e, after the gate + commit).
iv. `-public` / `-private` written with ONE hyphen → gh does not read it as the visibility switch → error "`--public`, `--private`, or `--internal` required when not running interactively" plus the full flag-usage dump (the dump LOOKS like a broken command; the real cause is the missing second hyphen) → long flags always take TWO: `--public`.

**Variant A — create the empty remote only (no connection)**

WHEN: per ORDER above — plus: the fallback if you already created the repo on the website (Method 2); also the pick when you want the wiring as its own visible step at 4.5d.
```powershell
gh repo create Azure-Chatbot --private
# WHAT: create the empty private repo and print its URL — nothing local is touched · WHEN: at c) (4.4) · WHY: CLI has no toggles = README trap impossible; the URL it prints is the input for 4.5d
```

Elements: same as Variant B above (`gh` · `repo create` · name `Azure-Chatbot` · `--private` — full walk in B's list + the CLI words box), EXCEPT:
- (deliberately absent) `--source=` / `--remote=` — creates ONLY: the wiring stays a separate, visible step at 4.5d (pick A when you want to see the printed URL first, or when the website already made the repo).
- (deliberately absent) `--push` — nothing exists to push; upload is 4.5e.

YOU'LL SEE: `https://github.com/Ashish-Bonde/Azure-Chatbot` printed → **copy it** — this repo is NOT connected yet; the copied URL feeds `git remote add` at 4.5d.
NEXT: → 4.5 (4.5d wires the copied URL).

IF: `repository already exists` → it was created before (website or an earlier run) → you already have the URL; skip creation, continue to 4.5 — 4.5d will wire it.

NEXT → 4.5.

###### 4.5 — First history: stage → gate → commit → connect → push → verify.

Run these ONE BY ONE, in this order:

**4.5 · a)** Stage everything:
```powershell
git add -A    # WHAT: put every changed file into the staging area · WHEN: before every commit · WHY: staging = the box you review before sealing; -A = "all of them"
```
WHY: staging = putting blueprints in the box; `-A` = "all of them". Nothing is history yet — staging is the holding zone where you review before sealing.
IF: `warning: in the working copy of 'X', LF will be replaced by CRLF the next time Git touches it` → Windows line-ending notice, NOT an error — the file staged fine, nothing to fix (real run: every `docs\*.md` printed it; staged set unaffected).

**4.5 · b)** Review the gate:
```powershell
git status    # WHAT: print exactly what WOULD be committed · WHEN: ALWAYS between add and commit — this is the gate · WHY: this is where .env/.venv leaks are caught, before they become history
git diff --cached --name-only   # WHAT: names-only list of EXACTLY the staged set (no diffs, just filenames) · WHEN: at the gate, after status · WHY: the final secret-review — one clean list to read line by line before sealing (Copilot's step-5 review demand, 2026-12-24 — kept because it converts "trust me" into "read this")
git check-ignore .venv/   # WHAT: ask git "do your ignore rules actually catch this path?" · WHEN: at the gate (needs the repo from 4.3) · WHY: prints `.venv/` back = the rule fires — proof instead of hope (suggested in the 2026-12-24 Copilot review, kept because it converts trust into evidence)
```
WHY: **this is the review gate** — the exact list of what will be committed. GATE must show: `.env` NOT listed · `.venv` NOT listed · `archive/` NOT listed · `learning.md`, `docs\`, `.gitignore`, `.env.example` listed (expected — they are tracked). If `.env` appears → STOP, fix 4.1, `git rm --cached .env`, re-commit. Never push secrets.
IF: bare `git check-ignore` with no path → `fatal: no path specified` — the command always needs a path argument; the gate line already carries one (`.venv/`), paste the whole line.

**4.5 · c)** Seal it:
```powershell
git commit -m "a0: scaffold Azure-Chatbot — governing docs + .gitignore + .env.example"
# WHAT: permanent snapshot of the staged box · WHEN: only after the status gate passes, at every milestone · WHY: the -m message tells future-you WHY this snapshot exists
```
WHY: an immutable save point + a message telling future-you *why* this snapshot exists. (Message split from Plan-v3 §11's literal wording because the skeleton does not exist yet — it gets its own commit at Step 6; one assumption, stated honestly. Name = owner's `Azure-Chatbot`, superseding Plan-v3's `chatbot-lab` — decided in the 2026-12-24 real run.)

**Message-truth rules (both learned the hard way, 2026-12-24):** the message may name ONLY files actually in this box — `.env.example` promised while the file did not exist = a lie history keeps forever. And one commit = one purpose: new files arriving later (real case: `docs\git.md` landed after the first seal) get their own commit with its own message — two identical `-m` strings = ambiguous history.

IF — the seal itself was wrong (bad message, wrong files, a duplicate you regret):
- Safe ONLY while nothing is pushed: history you rewrote alone stays consistent; once pushed, shared history must never be rewritten — fix forward instead (new commit that corrects).
- Undo the LAST commit, keep every file staged: `git reset --soft HEAD~1` (needs a parent commit to rewind to).
- Undo ALL commits back to zero — the root-commit case where there is no parent to rewind to (real hit 2026-12-24: two first commits made, owner wanted both gone; `HEAD~2` impossible): `git update-ref -d HEAD` → branch reports "No commits yet", ALL files preserved staged, `.git/config` (origin) untouched. Optional unstage-everything: `git rm --cached -r .`.
- NEVER `git reset --hard` or `git clean` — they destroy working files; that has no undo.
- Then fix the cause (create the missing file, restage) and seal again with a message that matches the box.

**4.5 · d)** Register the destination:
```powershell
git remote add origin <URL from the 4.4 Method 2 page>
# WHAT: register nickname origin → your GitHub URL · WHEN: once per project, after the empty repo exists (4.4; skip if Method 3 Variant B or Method 1 already wired it) · WHY: without a destination, push has nowhere to go
```
WHY: registers the nickname `origin` → your GitHub URL. git knows *where* to ship; without it `git push` has no destination. Once per project. **The URL is data, not a command** — it only works *inside* `git remote add origin <url>` (old project: pasting the bare URL as a command → `CommandNotFoundException`).
IF: `remote origin already exists` — the nickname is already registered (Variant B / Method 1 wired it, or d) re-ran), OR `git remote -v` shows an OLD URL (real hit 2026-12-24: the GitHub repo was renamed after wiring; origin still pointed at the old name) → do NOT re-add — re-point:
```powershell
git remote set-url origin <new URL>   # WHAT: re-point an EXISTING nickname to a new URL · WHEN: after a GitHub repo rename/move, or origin shows a leftover URL · WHY: edits only .git/config — no file, no commit, no push; the local folder name never has to match the repo name
```
Prove with `git remote -v`: origin must show the NEW URL (otherwise 4.5f fails).

**4.5 · e)** Upload:
```powershell
git push -u origin main
# WHAT: upload local commits · WHEN: every green commit, same session (RULES §3.6) · WHY: local-only history is one crash from vanishing · -u remembers origin/main so future pushes are plain `git push` · main = the branch
```
WHY: local-only commits are invisible to the world; push uploads them. `-u` remembers the shortcut so future pushes are just `git push`.
YOU'LL SEE (from the old project's real first push):
```
Enumerating objects: 4, done.
...
To https://github.com/.../....git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```
**4.5 · f)** THEN verify the trio:
```powershell
git status        # WHEN: right after push · WHAT: "up to date with 'origin/main'", nothing to commit = local and remote match exactly
git remote -v     # WHAT: list fetch/push URLs · WHY: proof origin points at YOUR repo, not a leftover URL
git log --oneline # WHAT: your commits, oldest first · WHY: proof the push landed — the history exists on your machine's record
```
YOU'LL SEE for `git remote -v` (your account name in the path):
```
origin  https://github.com/Ashish-Bonde/Azure-Chatbot.git (fetch)
origin  https://github.com/Ashish-Bonde/Azure-Chatbot.git (push)
```
Anything else (another repo's URL, a typo'd path) → origin points at the wrong place → back to 4.5d.
IF (in order):
i. credential prompt → GitHub **Personal Access Token** (Settings → Developer settings), not your password.
ii. push rejected *non-fast-forward* → remote has files → recreate the repo empty (back to 4.4).
iii. `git add.` (no space) → typo, use `git add .`.
iv. a line begins `>>` → the terminal thinks your command is unfinished (missing quote/paren) → press `Ctrl+C` and retype the whole line (old project: `>> git commit …` continuation prompt).
v. you paste the prompt itself (`(.venv) PS D:\...>`) as a command → prompt is decoration; paste only what comes after `>` (happened twice before).
Who runs these commands: **you** — AI may only propose the command + message (RULES §3.5).

###### Step 4 cheatsheet — frequent git commands (interview reference)

Interview pattern: say **WHAT** it does · **WHEN** you'd reach for it · **WHY** that one — the **vs** column holds the contrast the interviewer is fishing for.

| Command | wh- (WHAT · WHEN · WHY) | Syntax | Example | vs — why this, not that |
|---|---|---|---|---|
| `git init` | WHAT: create an empty local repo (`.git`) · WHEN: once, at 4.3, before any commit · WHY: nothing can be tracked without it | `git init` | `git init` | vs `git clone`: init = brand-new empty repo here; clone = copy an existing repo from a URL. Ours = init, because 4.3 creates the remote empty |
| `git clone <url>` | WHAT: copy a remote repo + its full history here · WHEN: starting work on an existing repo · WHY: brings everything in one shot | `git clone <url>` | `git clone https://github.com/x/y.git` | vs `init`: clone needs a URL that already exists; init makes the fresh one (you init, you don't clone, when the remote starts empty) |
| `git status` | WHAT: what changed, what's staged, which branch · WHEN: the 4.5b gate, before every commit, whenever lost · WHY: catches `.env`/`.venv` before they enter history | `git status` | `git status` | vs `git diff`: status = file LIST + states (staged/unstaged); diff = the actual line-by-line content |
| `git add -A` | WHAT: stage ALL changes (new + modified + deleted) · WHEN: 4.5a, once per commit cycle · WHY: staging = the review box you check before sealing | `git add -A` | `git add -A` | vs `git add .` = only from the current folder down (blind to the rest); vs `git add <file>` = one file, least risk. `-A` = whole repo from anywhere |
| `git add .` | WHAT: stage everything under the folder you are standing in · WHEN: only safe FROM the project root · WHY: path scope — from a subfolder it stages nothing outside it, and deletions elsewhere slip through | `git add .` | `git add .` | vs `git add -A`: `.` = "here and below" (your cwd is the boundary); `-A` = WHOLE repo from anywhere, including deletions — that is why 4.5a says `-A`. Third option `git add -u` = tracked files only (new files ignored) |
| `git diff` | WHAT: unstaged changes (disk vs staging box) · WHEN: after edits, before/after add · WHY: see exactly what you're about to stage | `git diff` | `git diff` | vs `git diff --cached`: plain = NOT yet staged; `--cached` = already staged. Know which box you're looking at |
| `git diff --cached --name-only` | WHAT: filenames only of the staged set · WHEN: 4.5b gate, right after status · WHY: one clean list to scan for secrets, no diff noise | `git diff --cached --name-only` | `git diff --cached --name-only` | vs full `git diff --cached`: names-only = scannable gate; full diff = line detail when you need the content |
| `git check-ignore <path>` | WHAT: does an ignore rule fire on this path? · WHEN: 4.5b gate · WHY: proof that `.venv/` is ignored, not hope | `git check-ignore .venv/` | `git check-ignore .venv/` | vs `git status`: status HIDES ignored files (silence is not proof); check-ignore prints the path back = positive proof |
| `git commit -m "<msg>"` | WHAT: permanent snapshot of the staged box + a why-message · WHEN: 4.5c, only after the gate is green · WHY: history and reason in one | `git commit -m "<message>"` | `git commit -m "a0: scaffold Azure-Chatbot"` | vs `git add`: add = files ENTER the box (still undoable); commit = box SEALED (permanent save point) · vs `git commit -a`: `-a` auto-stages tracked changes itself then commits — the 4.5b gate never sees them first; never at 4.5c |
| `git reset --soft HEAD~1` | WHAT: uncommit the LAST commit but keep every file staged (the box refills) · WHEN: the seal at 4.5c was wrong and NOTHING is pushed yet · WHY: history rewound, files untouched — the safe "uncommit" | `git reset --soft HEAD~1` | `git reset --soft HEAD~1` | vs `--mixed` (default): also unstages · `--hard`: DESTROYS working files — never. vs `update-ref -d HEAD` (root-commit edge: no parent to rewind to — real hit 2026-12-24, both first commits reversed with it) · vs `revert`: already-pushed history gets a NEW undoing commit, never a rewrite |
| `git restore --staged <file>` | WHAT: unstage a file, keep edits on disk · WHEN: the gate caught something not meant for this commit · WHY: box item removed, work kept | `git restore --staged .env` | `git restore --staged .env` | vs `git rm --cached`: restore = unstage a merely-staged file; `rm --cached` = UNTRACK an already-committed one (next row) |
| `git rm -r --cached <dir>` | WHAT: untrack an already-tracked path, keep it on disk · WHEN: 4.1 IF i — `.venv` was committed before `.gitignore` existed · WHY: erases from git's memory without deleting files | `git rm -r --cached .venv` | `git rm -r --cached .venv` | vs `restore --staged`: `rm --cached` works on files already IN a commit; `restore --staged` only on this cycle's staging |
| `git remote add origin <url>` | WHAT: register the nickname `origin` → your URL · WHEN: 4.5d, only if not already wired by Variant B / Method 1 · WHY: push needs a destination | `git remote add origin <url>` | `git remote add origin https://github.com/Ashish-Bonde/Azure-Chatbot.git` | vs `git remote -v`: add = WRITE the entry; `-v` = READ it back. Write, then always read-verify |
| `git remote set-url origin <url>` | WHAT: re-point an EXISTING nickname to a new URL · WHEN: after a GitHub repo rename/move, or origin shows a leftover URL · WHY: `add` refuses when the nickname already exists — set-url is the edit | `git remote set-url origin <url>` | `git remote set-url origin https://github.com/x/y.git` | vs `remote add`: add = FIRST registration (fails if nickname exists); set-url = CHANGE an existing one (fails if missing) — renamed the repo → set-url, never re-add |
| `git remote -v` | WHAT: list fetch/push URLs · WHEN: right after wiring (4.5d / Variant B) and at 4.5f · WHY: proof `origin` points at YOUR repo, not a leftover | `git remote -v` | `git remote -v` | vs `remote add`: this is the verification half — never wire a remote blind |
| `git push -u origin main` | WHAT: upload branch `main` + remember the shortcut · WHEN: 4.5e, the first push after a commit · WHY: `-u` links local↔remote so later pushes need no args | `git push -u origin main` | `git push -u origin main` | vs plain `git push`: the FIRST push needs `-u` (sets upstream); afterwards `git push` alone knows where. Without `-u` you repeat the full args every time |
| `git push` | WHAT: upload local commits to the remembered remote · WHEN: every green commit, same session (RULES §3.6) · WHY: local-only history is one crash from vanishing | `git push` | `git push` | vs `git pull`: push = YOUR commits go up; pull = THEIRS come down. Never pull at gate-time — we push our own green commits |
| `git pull` | WHAT: fetch remote commits + merge them into yours · WHEN: solo/empty remote = not yet needed; once others push = before starting work · WHY: keeps your local from diverging | `git pull` | `git pull` | vs `git fetch`: pull = fetch + merge in one; fetch = download only — safer when you want to inspect before merging |
| `git log --oneline` | WHAT: compact commit history · WHEN: 4.5f verify + anytime · WHY: proof the push landed; shows each why-message | `git log --oneline` | `git log --oneline` | vs `git status`: log = PAST snapshots; status = PRESENT state. No commits yet → log errors (4.4 IF ii) |
| `git branch -M main` | WHAT: force-rename the current branch → `main` · WHEN: right after `git init` (4.3), before first push · WHY: GitHub standard; `-M` works even with zero commits | `git branch -M main` | `git branch -M main` | vs `git branch -m`: `-M` = FORCE (ok if target exists); `-m` = safe rename. vs `git checkout -b main` = creates a NEW branch — we rename the existing one |
| `git branch --show-current` | WHAT: print the current branch name · WHEN: anytime, esp. before push · WHY: proof you're actually on `main` | `git branch --show-current` | `git branch --show-current` | vs `git branch`: plain lists ALL branches (`*` marks current); `--show-current` prints just the name (script-friendly) |
| `git branch` | WHAT: list local branches, `*` marks the one you stand on · WHEN: anytime you wonder "what branches exist?" · WHY: one glance = the map of your labels | `git branch` | `git branch` → `* main` | vs `branch --show-current`: plain = ALL branches with `*`; show-current = only the current name (script-friendly) |
| `git branch <name>` | WHAT: create a new label at the current commit — you stay put · WHEN: future feature work (this bootstrap runs on `main` only) · WHY: a second line of history to build on without touching `main` | `git branch <name>` | `git branch feature-x` | vs `branch -M`: no flag = CREATE new; `-M` = RENAME an existing one. vs `switch -c`: `branch` only creates (you remain where you are) |
| `git switch -c <name>` (legacy: `git checkout -b <name>`) | WHAT: create a new branch AND jump onto it · WHEN: starting a feature in real projects · WHY: one command = create + switch; `main` stays frozen behind you | `git switch -c <name>` | `git switch -c fix-typo` | vs `git branch <name>`: that only creates (no move); vs plain `git switch <name>`: no `-c` = move to an EXISTING branch. `checkout -b` = same thing, older spelling |
| `cd (git rev-parse --show-toplevel)` | WHAT: jump to the repo root from any depth · WHEN: daily navigation (4.3), lost in subfolders · WHY: never retype the long path; works in any repo | `cd (git rev-parse --show-toplevel)` | `cd (git rev-parse --show-toplevel)` | vs `pwd`: pwd = where you STAND right now; rev-parse = where the REPO begins — different answers once you're inside a subfolder |

NEXT → Step 5.

##### Step 5 — Dependency lockfile + auto-update habit.

FIRST, once packages start landing (A0/A1), record them so anyone can rebuild the identical environment:
```powershell
pip freeze | Out-File -FilePath requirements.txt -Encoding utf8
# WHAT: pip freeze = list installed packages + exact versions · | = hand that list to · Out-File = write it as UTF-8 · WHEN: immediately after EVERY pip install (the habit below) · WHY: the recipe file that rebuilds this env anywhere — and never `>`, which writes UTF-16
```
THEN verify the bytes:
- `FF FE` = UTF-16, BROKEN (what `>` writes — Linux/Docker/CI read garbage; happened 3 times in old histories — **never use `>` for text files**)
- `EF BB BF` = UTF-8 with BOM, pip accepts it, passes
- first letters as hex (e.g. `61 6E 6E 6F` = "anno") = UTF-8 no header, perfect

Strict no-BOM variant:
```powershell
$t = pip freeze | Out-String        # WHAT: same package list held as one string · WHEN: same moment as freeze, when you need byte-exact control
[System.IO.File]::WriteAllText("$PWD\requirements.txt", $t.TrimEnd() + "`r`n", [System.Text.UTF8Encoding]::new($false))
# WHAT: write file exactly as given · WHY: TrimEnd() = drop trailing blank lines · + "`r`n" = one final newline · UTF-8 no BOM = readable by pip, git, Docker, CI alike
```
THE AUTO-UPDATE HABIT (a human rule, not a tool):
(1) every `pip install <anything>` → immediately re-run the freeze command
(2) commit `requirements.txt` together with the code change that needed the library
(3) one line of discipline = the file is never stale
WHY: the recipe's ingredient list — you on a new machine, Docker, or CI rebuild everything with one command (`pip install -r requirements.txt`). Without it, "works on my machine" is a lie.
THIS-PROJECT CAVEAT: PRD §9 A0 wants a dependency manager with lockfile (`uv` vs `pip-tools` = decision D-1 in §2, pending) — until A0 decides, the generic habit above stands; the chosen lockfile then replaces it and this step updates.
NEXT → Step 6.

##### Step 6 — Skeleton folders + `.gitkeep`, then the door.

**Step 6 · a)** Create the empty directory tree architecture §6 requires:
```powershell
mkdir .github\workflows, backend\app\api, backend\app\services, backend\app\providers, backend\app\cache, backend\app\auth, backend\app\db, backend\app\schemas, backend\app\observability, backend\migrations, backend\tests\unit, backend\tests\integration, backend\tests\smoke, frontend-streamlit, docs\adr, infra
# WHAT: one line creates every folder · WHEN: after the first push, before any code · WHY: architecture §6 floor plan — rooms must exist before the first line of code moves in
```
**Step 6 · b)** Then drop a `.gitkeep` inside each still-empty folder (git cannot track an empty folder; `.gitkeep` is the dummy occupant that keeps the room in the logbook):
```powershell
ni <folder>\.gitkeep -ItemType File
# WHAT: empty marker file · WHEN: any folder that must stay empty but tracked · WHY: git is blind to empty folders — the dummy occupant makes the room show in every clone
```
**Step 6 · c)** Then commit and push the skeleton:
```powershell
git add -A ; git commit -m "a0: skeleton per architecture §6"   # WHAT: stage all + seal in one line ( ; = then ) · WHEN: gate passed · WHY: floor plan becomes restorable history
git push    # WHAT: upload · WHEN: same session, green commit (RULES §3.6) · WHY: backup before A1a starts
```
WHY last: the skeleton is the floor plan you hand to the first line of code — building it earlier would just create empty rooms you walk past; building it later delays A1a.
YOU'LL SEE: `git status` clean; every required folder exists; `backend\app/main.py` may still be absent — **that is the point: you are standing at the door.**
IF: `git status` still shows changes → a `.gitkeep` or folder was missed; add it and amend the commit before pushing.
**You have reached the first line of code (A1a).** Next action = create `backend\app\main.py` and run:
```powershell
cd backend                                   # WHAT: move into the folder that holds app/ · WHEN: before starting the server
uvicorn app.main:app --reload
# WHAT: start the API dev server · WHEN: while developing, after main.py exists · WHY: app.main:app = module file : FastAPI instance to run · --reload = auto-restart on every save = instant feedback, no manual restarts
```

---

#### 8.1.3 If something breaks — master failure table (lookup, not part of the flow)

| You see | Real cause | Fix |
|---|---|---|
| `CommandNotFoundException` on a `https://…` line | URL pasted as a command | URLs are data → only inside `git remote add origin <url>` |
| `'gh' is not recognized` | not installed, OR installed + PATH stale (PATH case hit this machine 2026-12-24: gh 2.108.0 present, not on PATH) | walk fallback a.1–a.6 under 4.3 Method 3 gate a) (winget list → Test-Path → full-path run → temp PATH → User-PATH → restart check); or skip gh entirely with Method 2 |
| `Unexpected token '$userPath'` / `'if'` | several statements pasted on ONE line — the paste lost its line breaks (real hit 2026-12-24 during a.5) | paste one line at a time, or join statements with `;` — a later paste error never undoes statements that already ran clean; a.5's idempotent guard makes re-runs safe |
| 1,475 changes in VS Code | `.venv` being tracked | `.gitignore` before first add (4.1); then `git rm -r --cached .venv` |
| `fatal: pathspec '.venv' did not match` | gitignore already blocked it | nothing to do — success |
| `non-fast-forward` on push | remote has auto-README | recreate GitHub repo empty (4.4) |
| origin points at an old/renamed repo (or `remote origin already exists`) | GitHub repo renamed after origin was wired | `git remote set-url origin <new URL>` — full fix at 4.5d |
| `FF FE` as first bytes of a text file | PowerShell `>` wrote UTF-16 | `Out-File -Encoding utf8` or WriteAllText; verify bytes |
| "running scripts is disabled" | PowerShell execution policy | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned` (this window only) |
| `'git' / 'python' not recognized` | not installed / not on PATH | install, restart terminal |
| `where python` prints nothing (silent empty line) | PowerShell `where` = alias of `Where-Object`, not the Windows lookup tool | `where.exe python` — or iron-clad: `python -c "import sys; print(sys.executable)"` |
| `fatal: no identity` on commit | git has no user.name/email (once per machine) | `git config --global user.name "..."` + `user.email "..."` |
| `pi install …`, `git add.`, `--Itemtype` | typos — PowerShell flags take ONE dash | read the error, retype — errors are gauge readings |
| path with space splits wrong | `Azuure Chatbot` has a space | quote it: `cd "D:\Python_app\Azuure Chatbot"` |
| a line beginning `(.venv) PS D:\...>` fails | you pasted the prompt itself | paste only what comes after `>` |
| `.env` appears in `git status` | gitignore line missing or too late | STOP → fix 4.1 → `git rm --cached .env` → re-commit |
| `>>` at start of terminal line | command left unfinished (unclosed quote/paren) | `Ctrl+C`, retype the whole line |
| want to UNDO a commit (wrong message/files, or a duplicate you regret) | the seal happened before you noticed — real hit 2026-12-24: two same-message commits, both reversed before any push | NOT pushed → full ladder at 4.5c IF: last commit → `git reset --soft HEAD~1`; all-the-way-to-zero (root, no parent) → `git update-ref -d HEAD`; NEVER `--hard`. Already pushed → never rewrite — fix forward |

#### 8.1.4 Automation (deferred — recorded so it is not forgotten)

A single `bootstrap.ps1` running Steps 0→6 with gates (abort if `.env` staged) is specced in `docs\rough-learning.md` §5 (in-folder copy of the old project's source file). It must NOT be written yet: RULES §2 — you type all code, and every step must be understood by hand first. Order: finish A0 by hand → script becomes a guided lesson → future projects get the automated path.

### 8.2 Production procedures (end of the book — by design)

> Position note: these are built LAST (CI, debugging, deploy, cost), so they live at the END of the procedure spine — a reader's natural guess ("CI/CD is late in the project") lands here.
> **Growth rule (RULES §4.11):** rows are added only when that milestone is actually green, in build order — never pre-filled. Until then this section stays empty by design. Supporting detail grows alongside §3 (features) and §5 (bugs).

## 9. Session log

Append 1–3 dated lines per session. Format: `YYYY-MM-DD  Day X/10  milestone  what happened`

```
2026-12-21  Day 1/10  A0 (pre)   Three-doc load (PRD/arch/Plan-v3/RULES) + learning-STRUCTURE. Preflight: python 3.10.11 default, git 2.56.1.windows.1, py -3.12 + 3.14 installed, no .venv. learning.md created early by owner instruction (§4.8 timing waived in writing). Checklist arranged into §8 from rough-learning.md.
2026-12-21  Day 1/10  A0 (pre)   §8.1 rewritten as a linear Step 0→10 narrative (audit A–H from Qwen-chat data: real outputs, VS Code "no history" explanation, >> continuation prompt, PAT note, README clarification) + order realigned to Plan-v3 §11 (empty GitHub repo = Step 4 before push) + §8.2 gains explicit CI/CD row with end-position note.
2026-12-21  Day 1/10  A0 (pre)   Growth rule added to RULES §4.11 (append only what is actually green, in build order; no pre-written future content) → §8.2 stripped of pre-seeded milestone rows; section now empty until its work is done.
2026-12-24  Day 2/10  A0 (exec)   Steps 0–3 executed: preflight green, .venv built, activation OK. Fixed doc bug from real run: PowerShell `where` = Where-Object alias → `where.exe python` + `python -c "import sys; print(sys.executable)"` proof (failure table row added). Owner amended arch §2: Python 3.12 → 3.14 (venv rebuilt 3.14.5; 3.12 was a dependency-safety suggestion) → architecture/PRD/learning synced. Git-root nav block moved Step 1 → Step 7 (sequence purity); Step 1 rewritten with pwd flow + word-by-word rev-parse breakdown. Day-2 continued: Variant B first run failed twice (single-dash `-public` → visibility error + usage dump; ran before init → `not a git repository`) → `git init` ✓ → rerun ✓ created repo (public) → `git add -A` (LF→CRLF warnings benign) + gate green (9 staged, `.env`/`.venv` absent, check-ignore proof; `.env.example` still missing → 4.2 open) → NOT yet: `-M main` (branch=master), commit, push; repo renamed → Azure-Chatbot (set-url pending); folder rename blocked by process lock (venv kept).
2026-12-24  Day 2/10  A0 (exec)   Owner flagged missing terminal-repo answer → gh ALTERNATE (variants A/B) + Copilot-chat reviews → 3-method table + Method 1 (VS Code Publish, order warning) + "gh not needed" verdict; repo name corrected to chatbot-lab; failure-table gh rows.
2026-12-24  Day 2/10  A0 (exec)   OWNER RESTRUCTURE: old Steps 4–8 → one roof "Step 4 — Git procedure: zero → first push" (4.1 gitignore [Options A one-shot / B ni+Notepad / C Set-Content] → 4.2 env → 4.3 remote ×3 methods with WHAT·WHEN·WHY·PROCEDURE + chooser → 4.4 init → 4.5 first history); old 9/10 → Steps 5/6; cross-refs renumbered; Plan-v3 §11 amended guard-first. EXECUTED same day: 4.1 written + verified (Get-Content = 6 lines, hex 2E 76 65); gh 2.108.0 installed via winget (official), PATH-stale trap hit → temp + permanent User-PATH fix → gh --version green; the whole struggle rewritten as gate a)'s fallback a.1–a.6 with per-step proofs; a.5 later hit paste-glue ParserError (harmless — prior runs had succeeded) → paste-one-line warning + User-PATH verify command added to a.5; git check-ignore gate proof added. gh auth login COMPLETED (interview ladder: GitHub.com → browser → HTTPS → credential-helper recommended → device code → ✓ Logged in as Ashish-Bonde); the ladder + four ✓ success lines written into procedure b). Post-auth gap-fill vs Copilot's reply: diff --cached added to 4.5b gate, remote -v expected URL in 4.5f, 4.4 IF iii don't-repeat-init, credential-helper 3-option decode, post-auth runbook 1–7 before NEXT; ladder step 3 expanded with HTTPS-vs-SSH options + --git-protocol ssh / --no-expiring escapes; ladder rebuilt per question as options → CHOSEN pick → Copilot's reason (GitHub.com/Other, browser auth, HTTPS/SSH, credential-helper 3-way); Method 3 repo creation separated as proper substep c) (a gate · b auth · c remote); ladder rewritten with sub-bullets + blank lines (markdown fused them into one visual line); RULES.md gained §7 rules 18–25 from this session's corrections (procedure completeness · nesting=ownership · order=dependency · all-options · exhaustive source diff · scannable success · visual=logical · state-sync) — edited in place at docs/RULES.md only. Cross-link repair: learning-STRUCTURE.md + rough-learning.md copied INTO docs/, all absolute external pointers repointed (RULES ×2, Plan-v3 ×3, learning ×1); external RULES copies (new-repo-files, Chatbot Azzure) verified strictly older — nothing to merge. Final pointer pass: RULES:16 now → Plan-v3 §9 (deep-reference table → original Plan.md by line numbers), RULES:19 three-doc load prefixed `docs\`; merge re-confirmed (Chatbot Azzure RULES = 44-line ancestor, missing rule 11 + §7); docs\rough-learning.md left in place pending owner decision. Copilot chat on repo-creation treated as DATA (its 4.3→4.9 renumber + troubleshooting appendix REJECTED — would break Plan-v3 §11 mapping, §12 rows, runbook, §7 nesting); kept: mutual-exclusion A/B warning, element-by-element breakdown of both `gh repo create` commands, immediate `git remote -v` proof after B, push-prompt→No IF, no-`--push` note. c) rebuilt as full sequenced sub-procedures (decision box with execution points → B block → A block, each with WHEN + sidelines + YOU'LL SEE + IF). 4.4 wording fixed per valid nit: init = infrastructure, first snapshot = 4.5c commit. Owner ask: more beginner detail — c) gained method-count line (3 methods: Publish / browser / gh-with-A,B), browser step recap in decision box, CLI vocabulary box (`.`, `--flag`, `--option=value`, `origin`, positional values), and deeper element-by-element lists incl. deliberately-absent flags. Method 1 was a 5-line skeleton (owner: "couldn't find it simply") → rewritten complete-but-lean: 7 numbered steps (init-button branch, sign-in, name-overwrite trap, Private, verify) + YOU'LL SEE ×3 + IF i–iv — not swollen, per owner. Owner structure pass: hyperlinking DEFERRED (owner: see later) — arrangement fixed instead: 4.3 body reordered Method 1→2→3 (was 2,1,3), chooser rows reordered to match, plain TREE map added under 4.3 heading, every lettered substep now names its parent (Step 3 · a/b, 4.1 · b, 4.2 · a/b, Method 3 · a/b/c, 4.5 · a–f, Step 6 · a/b/c) so a/b/c no longer collide across subsets; RULES §7 rule 19 extended (parent-naming + numeric sibling order + tree map for 3+ children). Uniform-shape pass (owner: 'wh-' = WHAT/WHEN/WHY sidetlines per method): M1 retitled 'VS Code Publish button (Source Control panel)', M2 heading cleaned + WHAT line added (was missing), Method 3 got real 'install)' subheading, 4.1 orphan b) fixed with a) label, chooser rows unified to exact titles, tree rewritten as exact title mirror; Steps 0-6 -> ##### and 4.1-4.5 + Runbook -> ###### (status lines moved below titles per rule 24) so Outline shows the spine; methods + lettered substeps stay bold (no h7). RULES 24 extended. Consolidation pass into learning.new.md (owner: scattered tiny info, no proper sequence): ORDER box added at c) = single home for all timing (B/A/M2 WHEN now clause-point to it), c) THREE-methods recap deleted (one pointer line), Variant A element list slimmed to deltas, never-both + name rules merged into decision box (tail repeat deleted), Method 3 WHEN state-dump replaced with pointer to status line, runbook items 5-7 rewritten as pure pointers with Variant B's real slot after 4.4, 4.4 init WHEN reworded to 'Step 4.4 slot — after 4.3, before 4.5'; RULES new rule 26 (one home per cross-cutting fact). Repo name/visibility concern dropped per owner. LATE DAY-2: `git remote set-url` executed + verified (origin → Azure-Chatbot.git fetch+push) → first commits sealed with owner's name (the `chatbot-lab` message ^C-cancelled mid-typing, retyped as `Azure-Chatbot`; 4a436bd = 9 files, then 1264f87 added learning.new delta + docs/git.md with the SAME message) → owner asked Copilot to reverse BOTH → root-commit undo via `git update-ref -d HEAD` (`HEAD~1`/`HEAD~2` impossible — no parent; all files preserved staged, origin intact) → back to ZERO commits / 10 staged. UNIQUE LEARNINGS extracted into the book: message-truth rule (named `.env.example` before 4.2 created it) + one-commit-one-purpose (identical `-m` = ambiguous history) → prevention lines at 4.5c; repair ladder (soft `HEAD~1` vs root `update-ref -d HEAD` vs never `--hard` vs pushed = fix-forward) → 4.5c IF + failure-table row + cheatsheet `reset --soft` row. Repo name now owner-final: **Azure-Chatbot** (Plan-v3 §11 `chatbot-lab` + its commit line still stale — flagged to owner).
```

## 10. Commit & push log

Human runs every commit/push (RULES §3.5). One line per commit, appended by Ashish.

```
(none yet — first commit lands at §8 Step 4.5)
```

## 11. Study cards

Append Plan-v3 §7.3 blocks at each session end. First card at A0 green.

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

## 12. Open questions & TODO

Checkboxes, tick + move note when done.

#### 12.1 Setup (from §8 — numbers match the new order)

- [x] Step 2 — `py -3.14 -m venv .venv` (NOT plain python — default is 3.10.11)
- [ ] Step 3 — activate + `where.exe python` proof
- [x] Step 4.1 — `.gitignore` (exact 6 lines, byte-verify) — before first add
- [ ] Step 4.2 — `.env` + `.env.example`
- [ ] Step 4.3 — `git init` + `git branch -M main`
- [ ] Step 4.4 — GitHub repo `Azure-Chatbot` (choose method: 2 website / 1 VS Code / 3 gh), private, empty
- [ ] Step 4.5 — stage → status GATE → commit → remote add → push (gate: no `.env`, no `.venv`)
- [ ] Step 5 — lockfile + auto-update habit (manager decided at A0)
- [ ] Step 6 — skeleton folders + `.gitkeep` + push

#### 12.2 A0 remainder (Plan-v3 §4)
- [ ] Gemini + Groq keys verified by curl (keys live in `.env` only)
- [ ] Quotas dated in architecture §22
- [ ] ADRs 001/003/010/013/014/015/022/023 in my own words
- [ ] `pyproject.toml` + ruff + `Makefile` → `make lint` green
- [ ] First study card (§11)

#### 12.3 Open decisions
- [ ] D-1 lockfile manager: `uv` vs `pip-tools` (PRD §14.6)