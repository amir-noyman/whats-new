---
name: whats-new
description: Use when updating a product's or website's "What's New" page, changelog, or release notes from recent git history — at the end of a day, before a release/deploy, or after shipping features or significant fixes. It summarizes the meaningful changes shipped that day and proposes dated entries for approval before writing. Triggers include "update what's new", "what shipped today", "changelog audit", "log the day's changes", "add release notes".
---

# What's New

## Overview

Turn recent git history into a short, high-signal "What's New": audit the commits, keep only what a **user** would care about, collapse multi-commit features into one line, and **propose dated entries — then write them only after approval**. Designed to run on a **daily** basis (or per release).

**Core principle: What's New is for users, not the git log.** A reader should learn "what got better for me," never "we refactored a module." When unsure, leave it out — a short summary beats a noisy one.

**Always propose first.** Draft the entries, show how they read, and wait for a yes / edits before touching the file.

## When to use / when not

- **Use** at the end of a working day, before a release/deploy, or on any trigger above.
- **Don't** add an entry per commit, and **don't** run this inside a git pre-commit hook — wrong granularity, it can't judge meaningfulness, and it blocks commits.

## Step 1 — Find the changelog and the audit window

1. **Locate the "What's New" / changelog file**, in this order:
   - a path in `.whats-new.json` at repo root (`{ "file": "...", "dateFormat": "..." }`), else
   - `CHANGELOG.md` / `CHANGELOG` at repo root, else
   - a "What's New" / "Release notes" page in the app source.
   - If none exists, ask the user where it is, or offer to create `CHANGELOG.md`.
2. **Find what changed since it was last updated:**
   ```bash
   FILE="<changelog path>"
   LAST=$(git log -1 --format='%H' -- "$FILE")
   git log ${LAST}..HEAD --format='%h %s'
   ```
   Cross-check against the newest date already in the file. Read unclear commits with `git show <sha> --stat`.

## Step 2 — Classify each commit (the meaningfulness bar)

| Commit shape | Default verdict |
|---|---|
| `feat` — new capability / page / feature | **Entry** |
| `fix` a user would notice and care about (crash, broken flow, wrong data) | **Entry** |
| Small-but-real `fix` (alignment, hover color, one-off polish) | **Fold** into one umbrella entry ("Fixes & polish") |
| `refactor`/`chore`/perf that is **invisible** to users | **Drop** |
| `refactor` that **changes the visible UI** (icon swap, typography) | **Entry** |
| The changelog's own commit (a `docs` change to the changelog file) | **Exclude — never log the changelog** |
| Trivial cosmetics (secondary→tertiary button in a modal, label tweak) | **Drop** |

Commit-message prefixes are hints, not rules — read the diff when unsure. Then **collapse**: many commits for one feature → one entry; several small fixes → one umbrella entry. Most days yield far fewer entries than commits — that's correct.

## Step 3 — Draft entries (mirror the existing format)

**Read the existing file and match its style exactly** — same date format, same entry shape, same grouping:
- **Markdown** changelog → a `## <date>` section with `- **Title** — one sentence of user benefit.` bullets.
- **Structured/code** changelog (e.g. a TS array of objects, like a React "What's New" page) → produce objects in the same shape and fill **every** field (icon, accent, etc.) consistently with neighbors.
- **Empty / new** file → default to simple dated Markdown:
  ```markdown
  # What's New

  ## 2026-05-27
  - **Title** — one sentence of user benefit.
  ```

Write the **user benefit**, not the implementation ("defer heavy render with useDeferredValue" → don't log it at all; "Tasker → Jira agent" → "File tickets straight from chat").

## Step 4 — Propose

Show the user (a) the entries as they'll read, and (b) the audit window plus anything you dropped and why. Wait for approval or edits.

## Step 5 — Write (only after approval)

- If a section for **today's date already exists**, append to it; otherwise add a new dated section at the **top** (newest first).
- Mirror the file's existing format. In a code-based file, add any imports the new entries need so it still compiles, and move any "latest"/"newest" marker to the new section.
- Date: match the file's existing format (ISO `2026-05-27`, or `May 27, 2026`, etc.).
- Stage **only** the changelog file if committing — never `git add -A`. Committing is the user's call.

## Common mistakes

- **Logging the changelog's own commit** — always excluded.
- **One entry per commit** — collapse to one per feature; batch small fixes.
- **Logging internal work** — refactors/perf/chore with no visible change don't belong.
- **Dev-speak titles** — write the user benefit, not the implementation.
- **Inventing a new format** — mirror what the file already uses.
- **`git add -A`** on a shared/dirty tree — stage only the changelog file.

## Optional config

Drop a `.whats-new.json` at the repo root to point the skill at a specific file:
```json
{ "file": "docs/CHANGELOG.md", "dateFormat": "YYYY-MM-DD" }
```
