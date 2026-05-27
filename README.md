# whats-new

A **Claude Code skill** that writes your daily **"What's New."**

Run it at the end of the day (or before a release) and it summarizes everything *meaningful* that
changed in your website or product — pulled straight from **git history** — keeps only what users
actually care about, collapses a multi-commit feature into a single line, and **proposes dated
entries for your approval before writing** them to your changelog or release-notes page. The goal is
a short, high-signal daily log, not a dump of every commit.

## Install

```text
# 1. Point Claude Code at this marketplace (once)
/plugin marketplace add amir-noyman/whats-new

# 2. Install the plugin
/plugin install whats-new@snail-plugins

# 3. Use it
/whats-new:whats-new        # or just ask: "update what's new with what shipped today"
```

## What counts as "meaningful"

| Change | In What's New? |
|---|---|
| New feature / page / capability (`feat`) | ✅ Yes |
| A bug a user would notice (crash, broken flow, wrong data) | ✅ Yes |
| A user-visible refactor (icon/typography swap) | ✅ Yes |
| Several small fixes (alignment, hover, polish) | ✅ Folded into one "Fixes & polish" line |
| Internal refactor / perf / chore (invisible to users) | ❌ Dropped |
| Trivial cosmetics (a button restyle in one modal) | ❌ Dropped |
| The changelog's own commit | ❌ Excluded |

## Where it writes

The skill **mirrors whatever "What's New" / changelog you already have** — a Markdown `CHANGELOG.md`,
a release-notes page in your app source, or a structured array of entries. If you don't have one, it
creates a simple dated `CHANGELOG.md`. To point it at a specific file, add a `.whats-new.json` at your
repo root:

```json
{ "file": "docs/CHANGELOG.md", "dateFormat": "YYYY-MM-DD" }
```

## License

MIT
