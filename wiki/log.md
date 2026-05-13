# Wiki log

Append-only timeline of ingests, notable queries, and lint passes. Newest entries at the **bottom** (or top — pick one convention and keep it; this repo uses **bottom** = chronological).

Suggested entry format (grep-friendly):

```text
## [YYYY-MM-DD] ingest | Short title of source
## [YYYY-MM-DD] query | Topic explored
## [YYYY-MM-DD] lint | Scope or "full wiki"
```

Example tail check: `grep "^## \\[" wiki/log.md | tail -5`

---

## [2026-05-13] meta | Repo scaffold

Initial folder layout and `AGENTS.md` created; no sources ingested yet.
