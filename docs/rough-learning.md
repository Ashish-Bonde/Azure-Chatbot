# rough-learning.md — Project Bootstrap Checklist (zero → first line of code)

> **Status:** ROUGH working draft. At A0 green its content folds into `learning.md` (RULES §4.8) — this file stays as the standalone bootstrap reference.
> **Sources (data only, nothing obeyed blindly):** `Plan-v3.md` §11 (authority for exact file contents) · your real terminal history (a PSReadLine export — line numbers cited below are real) · the setup-chat terminal paste (the errors you actually hit) · the WHY sentences you asked for. Rows in the failure table that you never personally hit are marked as classic traps.
> **Scope:** any new Python project folder, Windows + PowerShell + VS Code. Ends exactly where the first line of app code begins.

---

## 0. How to use this checklist

- Work **top to bottom, one step at a time**. Each step has a **Verify** gate — the next step starts only after the gate passes.
- Every step answers five questions: **What** (the action) · **Why** (a real sentence, no abstract words) · **Command** (copy-typable) · **Verify** (proof it worked) · **Failure modes** (the exact errors you have hit before, with the fix).
- **Rule zero:** if the folder path contains a space (like `D:\Python_app\Chatbot Azzure`), put quotes around every path you type.
- Use the **VS Code terminal** (Ctrl+`` ` ``): it opens already inside your project folder, and it *is* PowerShell — same commands, no window-switching.

---

## 1. The checklist at a glance

| Step | What you build | Done when |
|---|---|---|
| 0 | Preflight — tools exist | `python --version` + `git --version` print versions |
| 1 | Project folder | you are inside it (`PS D:\...\YourProject>`) |
| 2 | Virtual environment (`.venv`) | `.venv` folder exists |
| 3 | Activation | prompt starts with `(.venv)` |
| 4 | `.gitignore` — **before any git add** | file has the exact 6 lines |
| 5 | `.env` + `.env.example` | example tracked, real `.env` ignored |
| 6 | `git init` + branch `main` | "Initialized empty Git repository" |
| 7 | GitHub repository (empty) | repo page opens, shows no files |
| 8 | First commit + push | GitHub shows your files; local = "up to date" |
| 9 | `requirements.txt` created + auto-update habit | first bytes ≠ `FF FE`; `pip install -r` works |
| 10 | Skeleton folders + `.gitkeep` | `git status` clean; **door to first line of code** |

---

## 2. Step cards (the full procedure)

### Step 0 — Preflight: confirm the tools exist

**What:** ask Python and Git for their version numbers.
**Why:** you cannot build with tools that are not installed. Two minutes here saves an hour of confusing errors later. An error at this step is not failure — it is a gauge reading.
**Command:**
```powershell
python --version
git --version
```
**Verify:** both print a version (`Python 3.10.11`, `git version 2.x`).
**Failure modes:**
- `'python' is not recognized` → Python not installed or not on PATH → install from python.org, tick "Add to PATH".
- `'git' is not recognized` → install from git-scm.com, restart VS Code.
- Two or more Pythons installed → this is *normal*. The one you get is the "default" (highest in PATH). To pick a specific one later: `py --list` then `py -3.12 -m venv .venv`.

### Step 1 — Create the project folder

**What:** make the folder and walk into it.
**Why:** the folder is your workshop room. Git, the venv, and every file live *inside* this room — nothing floats above it. Separate projects get separate rooms so their libraries can never clash.
**Command:**
```powershell
cd D:\Python_app
mkdir "YourProject Name"
cd "YourProject Name"
```
**Verify:** prompt shows `PS D:\Python_app\YourProject Name>`.
**Failure modes:**
- Path with a space errors when unquoted → always quote (`mkdir "YourProject Name"`).
- Creating the project *inside* an existing practice folder is fine (it stays isolated) — but it must get its **own** `.venv` (Step 2), never reuse another project's.

### Step 2 — Create the virtual environment

**What:** `python -m venv .venv` builds a private folder `.venv` containing its own copy of Python.
**Why:** like a sealed clean room for one project. Libraries installed here (FastAPI, etc.) cannot leak into your other projects, and other projects' libraries cannot break this one. "No library contradiction" is the whole point.
**Command:**
```powershell
python -m venv .venv
# want a specific version instead of the default:
py --list
py -3.12 -m venv .venv
```
**Verify:** `Test-Path .venv` returns `True`.
**Failure modes:**
- Wrong Python version picked → check first with `python --version`, or use `py -3.x` form. (This project: architecture says 3.12, machine gave 3.10.11 — recorded as decision D-1, venv can be rebuilt any time: `deactivate` → delete `.venv` → recreate.)
- Re-running `python -m venv .venv` on an existing `.venv` is harmless but pointless — check first.

### Step 3 — Activate it

**What:** run the activation script; your prompt gains the `(.venv)` prefix.
**Why:** activation puts *this* project's Python first in the path for this window only. From then on, `pip install` lands inside `.venv`, and `python` means the room's Python. The prefix is your constant reminder of which room you are standing in.
**Command:**
```powershell
.\.venv\Scripts\Activate.ps1
```
**Verify:** prompt starts with `(.venv)` and `where python` points inside `.venv`.
**Failure modes:**
- *"running scripts is disabled on this system"* (execution policy) → run **this window only**, no admin rights needed:
```powershell
(Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned) ; (& "D:\Python_app\YourProject Name\.venv\Scripts\Activate.ps1")
```
  `-Scope Process` = the fix dies with the window; nothing permanent is changed. This exact line appears **8 times just for this project and 240 times across all your terminal histories** — it is the standard workaround, so keep it saved somewhere handy.
- Activated the wrong venv (old `(venv310)` still showing) → `deactivate` first, then activate the right one.

### Step 4 — Write `.gitignore` BEFORE the first `git add`

**What:** a file that tells git "never track these." Exact content (Plan-v3 §11 — has no v1 mistakes):
```
.venv/
__pycache__/
*.pyc
.env
.vscode/
archive/
```
**Why:** git tracks *everything* in the folder by default. Your `.venv` holds thousands of downloaded library files — tracking them creates the **1,475-changes** disaster you actually hit, bloats the repo forever, and looks unprofessional to anyone who opens your GitHub. The oil filter: 5 seconds during assembly, full disassembly to clean later. **`.env` in the list is the security line** — API keys must never leave your machine.
**Never add:** `*.md` (would untrack every document) or `.env.example` (it must stay tracked — it is the safe template).
**Command (create the file in VS Code — that route writes clean UTF-8 with no BOM header; or, from PowerShell):**
```powershell
$c = @'
.venv/
__pycache__/
*.pyc
.env
.vscode/
archive/
'@
[System.IO.File]::WriteAllText("$PWD\.gitignore", $c, [System.Text.UTF8Encoding]::new($false))
```
(Why the long line instead of `Out-File`? Windows PowerShell 5.1's `Out-File -Encoding utf8` adds a 3-byte BOM header. Git normally tolerates that header, but writing the file with **no header at all** removes every doubt — and it is the same method Step 9 uses, so you learn one technique instead of two.)
**Verify:** `Get-Content .gitignore` shows all 6 lines, and the first bytes are not `FF FE`:
```powershell
$b=[System.IO.File]::ReadAllBytes(".\gitignore"); ($b[0..2] | ForEach-Object { $_.ToString('X2') }) -join ' '
# FF FE = UTF-16 = broken for git. 2E = '.', so a correct file starts with 2E 76 (".v")
```
**Failure modes:**
- Wrote `.gitignore` *after* files were already staged → clean up with `git rm -r --cached .venv` (keeps files on disk, removes from git's memory).
- `fatal: pathspec '.venv' did not match any files` → **good news**: gitignore was written in time, `.venv` was never tracked. No action needed. (This exact "error" happened to you and was a success in disguise.)

### Step 5 — `.env` (real keys) + `.env.example` (safe template)

**What:** `.env` holds real API keys; `.env.example` holds the same variable names with dummy values, and *is* committed to git.
**Why:** the example teaches every future reader (yourself in 3 months, a reviewer, CI) *which* variables the app needs — without leaking a single secret. The real `.env` stays ignored (Step 4 line 4). Rule: real values never enter git, images, or logs.
**Command** (`ni` is PowerShell's short name for `New-Item`, the built-in file-creator command — same thing, just shorter):
```powershell
ni .env.example -ItemType File
ni .env -ItemType File
```
Then type into `.env.example` the exact template from Plan-v3 §11 (this is the authoritative content, not an example):
```
# This file documents the environment variables needed.
# NEVER put real keys here.
LLM_PROVIDER=gemini
```
Real API keys go into `.env` only — that file is already ignored by Step 4's fourth line, so it can never be committed.
**Verify:** `git status` will later list `.env.example` (tracked) and must **never** list `.env`.
**Failure modes:** keys pasted into `.env.example` or a committed file → rotate the key immediately (it is compromised), fix the file, then continue.

### Step 6 — Initialize git (the local logbook)

**What:** `git init` creates the hidden `.git` folder; `git branch -M main` names the branch.
**Why:** git is the logbook on the workshop wall — every change becomes a restorable snapshot. `-M main` renames the old default `master` to the modern standard `main` *before* the first push, so GitHub and your machine agree on the name from commit #1.
**Command:**
```powershell
git init
git branch -M main
```
**Verify:** `Initialized empty Git repository in .../.git/`
**Failure modes:** none expected here — but `git status` right after should show untracked files *without* `.venv` (proof Step 4 worked).

### Step 7 — Create the GitHub repository (empty!)

**What:** on github.com → **New repository** → name it → **Private** (portfolio can go public later) → create **with NO README, NO .gitignore, NO license** toggles.
**Why:** you are pushing an existing local repo. If GitHub auto-creates a README, your push is rejected with a *non-fast-forward* error (two histories that refuse to merge). Empty remote = your local files become the first and only history. **This exact trap was caught before it fired during your setup — the README toggle must be OFF.**
**Alternative (optional):** GitHub CLI from local, same result:
```powershell
gh repo create YourProject --private --source=. --remote=origin
```
`gh` = GitHub's official command-line tool (install + `gh auth login` first). You do **not** need it — the browser path is one page and zero setup. (Your attempt: `'gh' is not recognized` → expected, not installed.)
**Verify:** the repo page opens and shows the "…or push an existing repository" instructions — and **no files**.

### Step 8 — Connect, review, first commit, push

**What / Why / Command — each command with its reason:**

| Command | What it does | Why it exists |
|---|---|---|
| `git remote add origin <url>` | registers a nickname `origin` → your GitHub URL | git knows *where* to ship; without it `git push` has no destination. Once per project. |
| `git status` | lists what would be committed | **the review gate** — this is where you catch mistakes *before* they become history |
| `git add -A` | stages everything changed | staging = putting blueprints in the box; `.`/`-A` = "all of them" |
| `git commit -m "..."` | seals the box with a label | an immutable save point + a message telling future-you *why* |
| `git push -u origin main` | uploads to GitHub; `-u` remembers the shortcut | local-only commits are invisible to the world; `-u` means future pushes are just `git push` |

**Command sequence** (same order as Plan-v3 §11 Step 4 and your real history — the commit is sealed *before* the destination is registered):
```powershell
git add -A
git status                 # GATE — this is exactly what will be committed: .env NOT listed · .venv NOT listed · archive/ NOT listed
git commit -m "a0: scaffold — governing docs + gitignore + venv ignored"
git remote add origin https://github.com/YourName/YourProject.git
git push -u origin main
```
**Who runs these:** you do — every line. In an AI session the mentor may only *propose* the command and message; commit and push are always typed by you (RULES §3.5).
**Verify (the trio):**
```powershell
git status       # "up to date with 'origin/main'", nothing to commit
git remote -v    # shows fetch/push URLs
git log --oneline   # your commits, oldest first
```
**Failure modes (all real, all yours):**
- Pasting the URL **as a command** → `CommandNotFoundException` → a URL is data; it only works *inside* `git remote add origin <url>`.
- Pasting the **prompt line itself** (`cd (.venv) PS D:\...>`) as a command → the prompt is decoration that the terminal shows you, not part of the code → paste only the command after the `>`. (You did this twice: history lines 1612 and 1626.)
- `git push` rejected *non-fast-forward* → remote has files (README) → recreate repo empty (Step 7). *(Classic trap — your README toggle was caught before it fired.)*
- Credential prompt → use a GitHub **Personal Access Token** (Settings → Developer settings), not your password.
- `git add.` (no space) → typo, git does not see a command named `add.` → `git add .`. (Real: history line 1616.)

### Step 9 — `requirements.txt`: create it + the auto-update habit

**What:** a plain-text list of every installed library with its exact version (`fastapi==0.162.5`, …).
**Why:** it is the recipe's ingredient list. Anyone (you on a new machine, Docker, CI) rebuilds the identical environment with one command: `pip install -r requirements.txt`. Without it, "works on my machine" is a lie.
**Create (correct way — UTF-8):**
```powershell
pip freeze | Out-File -FilePath requirements.txt -Encoding utf8
```
**Verify:**
```powershell
$b=[System.IO.File]::ReadAllBytes(".\requirements.txt"); ($b[0..3] | ForEach-Object { $_.ToString('X2') }) -join ' '
pip install -r requirements.txt   # must succeed silently
```
Read the three possible results:
- `FF FE` → **UTF-16, broken** — this is what the `>` redirect actually wrote; Linux/Docker/CI will read garbage. Fix with the strict variant below.
- `EF BB BF` → UTF-8 **with** a 3-byte BOM header — this is what `Out-File -Encoding utf8` produces in PowerShell 5.1; **pip accepts it**, so this result passes the gate.
- `61 6E 6E 6F` (the hex of `anno`, your first package) → UTF-8 with **no** header — perfect; this is what the strict variant produces.
**Strict no-BOM variant (when you want the perfect result):**
```powershell
$t = pip freeze | Out-String
[System.IO.File]::WriteAllText("$PWD\requirements.txt", $t.TrimEnd() + "`r`n", [System.Text.UTF8Encoding]::new($false))
```
**The auto-update habit (this is the "autoupdate" part — a human rule, not a tool):**
1. Every time you run `pip install <anything>` → **immediately** re-run `pip freeze | Out-File -FilePath requirements.txt -Encoding utf8`.
2. Commit `requirements.txt` together with the code change that needed the new library.
3. One line of discipline = the file is never stale; a stale file breaks Step-8-style rebuilds for everyone else.
**Failure modes:**
- `pip freeze > requirements.txt` → **PowerShell `>` writes UTF-16 (`FF FE`)** → Linux/Docker/CI read garbage → `invalid requirement` errors months later. This is exactly how your file got poisoned — and it happened **three times** in your histories (lines 38, 48, and 1601), which is why this is written as a rule instead of a memory. Never use `>` for text files.
- `pi install` (typo) → command not found → retype `pip install`.

### Step 10 — Skeleton folders + `.gitkeep`, then the door

**What:** create the empty directory tree the architecture requires; drop a `.gitkeep` file inside each empty folder; commit.
**Why:** git cannot track an empty folder — `.gitkeep` is a dummy occupant that keeps the room in the logbook. (Your real records: the `mkdir backend\app\api, … labs\langchain_memory` block from your setup chat, then `ni backend\app\main.py -ItemType File` at terminal-history line 1602.)
**Command:**
```powershell
mkdir backend\app\api, backend\app\services, backend\app\providers, backend\app\cache, backend\app\auth, backend\app\db, backend\app\schemas, backend\tests, docs\adr, labs\langchain_memory
# then, in each empty folder:
ni <folder>\.gitkeep -ItemType File
git add -A ; git commit -m "a0: skeleton per architecture §6"
```
**Verify:** `git status` → clean; every required folder exists; `Test-Path backend\app\main.py` may still be False — **that is the point: you are standing at the door.**

**🚪 You have reached the first line of code.** Next action = create `backend\app\main.py` and run:
```powershell
cd backend
uvicorn app.main:app --reload
```
(From this project's history: that command opened the server; the first route shown in the browser was the original root `/` route from your setup chat, later replaced by today's `GET /healthz` in the organized `main.py`.)

---

## 3. Failure modes — master table (rows cite your real events with line numbers where they exist; the rest are classic first-week traps you were one step from)

| You see | Real cause | Fix |
|---|---|---|
| `CommandNotFoundException` on a `https://…` line | URL pasted as a command | URLs are data → only inside `git remote add origin <url>` |
| `'gh' is not recognized` | GitHub CLI not installed | use the browser (Step 7) — no install needed |
| VS Code shows **1,475 changes** | `.venv` being tracked | `.gitignore` **before** first add; then `git rm -r --cached .venv` |
| `fatal: pathspec '.venv' did not match` | gitignore already blocked it | nothing to do — it means success |
| `non-fast-forward` on push | remote has auto-README | recreate the GitHub repo **empty** |
| `requirements.txt` breaks on Linux/Docker | `>` wrote UTF-16 (`FF FE`) | `Out-File -Encoding utf8`; verify first bytes |
| *"running scripts is disabled"* | PowerShell execution policy | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned` (this window only) |
| `'git' / 'python' not recognized` | not installed / not on PATH | install, restart terminal |
| `fatal: no identity` on commit | git has no user.name/email set (once per machine) | `git config --global user.name "..."` + `user.email "..."` |
| `pi install …`, `git add.`, `--Itemtype` (double dash) | typos — PowerShell flags take ONE dash (`-ItemType`) | read the error, retype — errors are gauge readings |
| `cd D:\Python_app\Chatbot Azzure` splits wrong | space in path | quote it: `cd "D:\Python_app\Chatbot Azzure"` |
| A line beginning `cd (.venv) PS D:\...>` fails as a command | you pasted the **prompt itself** along with (or instead of) the command | the prompt is decoration the terminal shows you — paste only what comes after `>` |
| `pi install …`, `git add.` (no space), `ni f --Itemtype` (double dash) | typos — PowerShell flags take **one** dash (`-ItemType`) | read the error, retype — errors are gauge readings, not failures |
| `.env` appears in `git status` | gitignore line missing or added too late | STOP before commit → fix `.gitignore` → `git rm --cached .env` → re-commit |
| `fatal: no identity` on first commit *(classic — your machine was already configured)* | git has no `user.name` / `user.email` set (once per machine) | `git config --global user.name "Your Name"` + `git config --global user.email "you@example.com"` |

---

## 4. Worked example — this project's real bootstrap (annotated)

```text
python --version                 → Python 3.10.11                 (Step 0: tool exists)
python -m venv .venv             →                               (Step 2: clean room built)
.\.venv\Scripts\Activate.ps1     → (.venv) prefix                (Step 3: entered the room)
git init                         → Initialized empty Git repo…    (Step 6: logbook on wall)
https://github.com/...git        → CommandNotFoundException       (✗ URL typed as command → belongs in remote add)
git rm -r --cached .venv         → fatal: pathspec did not match  (✓ gitignore already worked)
gh repo create …                 → 'gh' is not recognized        (✗ CLI not installed → browser instead)
pi install fastapi uvicorn        → 'pi' is not recognized        (✗ typo, line 1598 → retype as pip install)
cd (.venv) PS D:\…backend>        → CommandNotFoundException      (✗ the prompt itself pasted as a command, lines 1612/1626)
git add.                          → 'add.' not recognized         (✗ missing space, line 1616 → git add .)
git add . → git commit           → c987836 "Initial commit…"      (Step 8: first seal)
git remote add origin <url>      →                               (Step 8: destination registered)
git branch -M main               →                               (Step 8: master → main)
git push -u origin main          → * [new branch] main -> main    (Step 8: shipped ✓)
mkdir backend/app/…, ni files    →                               (Step 10: skeleton)
pip install fastapi uvicorn      →                               (Step 9 prelude)
pip freeze > requirements.txt    →                               (✗ UTF-16 poisoned — see Step 9; line 1601)
ni backend\app\main.py           →                               (🚪 first line of app file; line 1602)
uvicorn app.main:app --reload    → app running                   (the door is open)
```

---

## 5. Can this be automated? Yes — one script, dynamic input

**What:** a single PowerShell script `bootstrap.ps1` that runs Steps 1→10 by itself. **Dynamic input** = the parts that change every project are passed in as *parameters* instead of being typed inside the script:

```powershell
param(
    [string]$ProjectName,      # e.g. "Chatbot Azzure"
    [string]$PythonVersion = "3.12",
    [string]$GithubUrl,        # e.g. https://github.com/You/Repo.git
    [switch]$SkipPush          # local-only start
)
# inside: mkdir $ProjectName → py -$PythonVersion -m venv .venv → write .gitignore
#         → write .env.example → git init → git branch -M main → git add -A
#         → gate: abort if .env listed → commit → (unless $SkipPush) remote add + push
```
Run it as: `.\bootstrap.ps1 -ProjectName "My New Bot" -GithubUrl https://github.com/You/my-new-bot.git`

The same script can also carry the **requirements autoupdate** (Step 9's habit): a `-Freeze` switch re-runs `pip freeze` and writes `requirements.txt` with the safe UTF-8 method whenever you install something new — the human rule, mechanized, so the file can never silently go stale.

**Why it is worth doing:**
- The order is identical in every project — a script **cannot forget Step 4** (the gitignore), which is the step humans forget and the one that leaks secrets or bloats repos.
- The script can hold the **gates** too: it stops and prints a red message if `git status` shows `.env`, instead of pushing secrets.
- Same idea you will meet later in CI (GitHub Actions runs the same kind of ordered checklist automatically).

**Why it must NOT be written yet (this project):**
- RULES §2: **you write all code** — and the once-in-a-lifetime value of this checklist is that you *understand* every line before a machine runs it for you. You have now done every step by hand, with real errors (Section 4).
- Order: finish A0 by hand → then `bootstrap.ps1` becomes a small guided lesson (hint ladder, ≤15 lines at a time) → every future project after this one gets the automated path.

**What automation never replaces:** knowing *why* each step exists. The script executes; this file explains. Interview version of you must be able to say "I put `.gitignore` before the first add because git tracks everything by default and I once saw 1,475 files show up."

---

## 6. Where this sits in the sprint

- **Done by this checklist:** repo born, secrets untrackable from commit #1, environment isolated, ingredient list in place → this is the floor A0 stands on.
- **Still inside A0 (Plan-v3 §11 Step 5 + §4):** curl-verify Gemini/Groq keys · quotas recorded in architecture §22 · ADRs in your words · `pyproject.toml` + ruff + `Makefile` → `make lint` green.
- **First line of code:** `backend/app/main.py` (A1a) — everything above exists so that line is written in a clean, safe, reproducible room.
