# git.md — git from zero (concepts reference)

> Standalone beginner reference. The **procedure** lives in `learning.md` §8.1.2 Step 4; command rows with WHAT · WHEN · WHY live in that file's **Step 4 cheatsheet**. This file is the *model* behind those commands — read it once when git still feels like magic, then keep it as a lookup.

## 1. Why git matters (prod reality)

- **Traceable history** — every shipped change is a commit someone can inspect years later.
- **Collaboration** — people work in parallel on branches, review each other's work (pull requests), and merge.
- **Rollback** — any commit is a restore point: "what broke it?" is a `git log` + `git diff` question.
- **Automation** — CI/CD, releases, hotfixes and `git blame` all start from commits.

One sentence: git is the industry's shared memory of a codebase.

## 2. The nouns (everything else is a verb acting on these)

| noun | what it is | where our bootstrap touches it |
|---|---|---|
| **repository (repo)** | the project folder + its hidden `.git` history database | 4.3 `git init` opens it |
| **commit** | one sealed snapshot of the whole project + a WHY message | 4.5c `git commit -m` |
| **stage** (the index) | the review box between "I edited files" and "sealed forever" | 4.5a `git add` fills · 4.5b `git status` gates |
| **branch** | a movable *label* pointing at one commit — a parallel line of history, no file copying | 4.3 `git branch -M main` |
| **main** | the default / trunk branch — the line everyone trusts | 4.3 renames to it |
| **remote / origin** | the GitHub copy of the repo; `origin` is its nickname | 4.4 creates it empty · 4.5d wires it · 4.5e pushes to it |

## 3. The core loop (everything is built on this)

```
edit files  →  git add      (fill the review box)
            →  git status   (GATE: read exactly what will be sealed)
            →  git commit   (seal the box: permanent snapshot + message)
            →  git push     (upload the seal to GitHub)
```

- **add** exists so you can *choose* what enters history (you never have to commit everything).
- **status** exists so the choice is always readable before it is permanent.
- **commit** is the only step that creates history; **push** only moves existing history off your machine.
- Beginner trap: "I saved my file" ≠ commit, and "I committed" ≠ pushed. Three separate acts.

## 4. Branches and `main`

- A **branch** = a movable label pointing at a commit. Every new commit drags the label forward. That is the entire model.
- Your repo starts with exactly **one** branch. git's historical default name was **`master`**; since 2020 GitHub names new repositories' default **`main`** (modern standard). Our 4.3 `git branch -M main` aligns the label *before* the first commit, so nothing is ever renamed later.
- **This bootstrap runs on `main` only** — one line of history, nothing to merge yet.

```
main:      A───B───C            ← trunk, always shippable
                \
feature-x:       D───E          ← label moved onto your parallel line
```

Commands (list / create / switch) are in the learning.md **Step 4 cheatsheet** — the branch family rows.

## 5. Merge (joining two lines back together)

```
main:      A───B───C            ← trunk
                \
feature-x:       D───E          ← your work, isolated
                       \
main:      A───B───C───F        ← merge commit F joins E into main
```

The story, in order:

1. `git switch -c feature-x` — create the label **and** jump on it (you now stand on a parallel line).
2. Commit D, E there — `main` untouched, trunk stays safe.
3. `git switch main` — jump back to the trunk.
4. `git merge feature-x` — pull your line back in as one joining commit (F).
5. Delete the label when done — history keeps the work.

**Prod pattern:** never work directly on `main` → branch → work → merge back → review (pull request) → ship. Our bootstrap is the simple exception (single `main`), which is why learning.md only teaches `branch -M` and lists the rest as "for later".

## 6. Local ↔ remote vocabulary

| word | direction | one-liner |
|---|---|---|
| **local** | your machine | where you edit and commit |
| **remote** (`origin`) | GitHub | the shared copy |
| `git clone <url>` | remote → local | copy an EXISTING repo (we never needed it — our folder came first) |
| `git push` | local → remote | upload commits |
| `git pull` | remote → local | download + apply others' commits (used once teammates exist) |
| `git fetch` | remote → local (peek) | download WITHOUT applying — look before you merge |

Full WHAT · WHEN · WHY for the commands our flow actually runs = learning.md Step 4 cheatsheet (single truth for command rows).

## 7. Beginner traps (concept-level)

| trap | the truth | our guard |
|---|---|---|
| "I saved it, so it's safe" | files on disk ≠ history | the add → status → commit loop (§3) |
| "commit = pushed" | commit is local; push is upload | 4.5e same session, RULES §3.6 |
| committing secrets | history is forever | 4.1 `.gitignore` + 4.5b gate |
| working blind (no status) | you can't review what you didn't list | 4.5b gate before every commit |
| editing `main` directly in real projects | trunk must stay shippable | branch first (§4–5) — later, in feature work |

## 8. How our project maps to all this

| git concept | learning.md home |
|---|---|
| repo + branch `main` | Step 4 · 4.3 |
| guard files (`.gitignore`, `.env`) | Step 4 · 4.1–4.2 |
| remote + `origin` | Step 4 · 4.4 (3 methods) |
| add → status → commit → push | Step 4 · 4.5 + **Step 4 cheatsheet** |
| branches / merge (future) | this file §4–5 + cheatsheet branch rows |
| failure lookups (exact errors) | learning.md §8.1.3 failure table |

Procedure order, gates and state = `learning.md` only. This file never re-states them — it explains *why the commands are shaped that way*.
