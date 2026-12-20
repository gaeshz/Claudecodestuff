# Edition 2026-12-20 — manual publish needed

## What happened

The cloud routine built a complete, validated edition for 2026-12-20, but could not
publish it: the platform Artifact at the URL in `.artifact_url`
(`https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`) is **unreachable**,
not just failing on `write_db`.

- `Artifact` `read_db get meta/latest` → `invalid_argument`: "no such artifact, collection,
  or document (or no access)".
- `Artifact` `action: read` on the same URL → **"artifact not found — it may have been
  deleted, or it has not been shared with you."**
- `Artifact` `list scope: all` → no artifacts visible to this account at all.

This is a harder failure than the workflow's documented "write_db unavailable" case: the
routine could not even read continuity data (`meta/latest`, `threads`, recent `editions`),
so this edition was built **without thread-matching against prior editions** - every
thread below is marked `new` even though some (e.g. chip-export enforcement, AI
infrastructure capex) likely continue storylines from recent editions that this run could
not see.

**Action needed from a human:** confirm whether the Artifact was deleted, or whether this
session's account lost sharing/access to it. If it needs to be recreated, a fresh Artifact
will need the `db` + `sample` capabilities (see `workflows/daily_edition.md` → `## Artifact`)
and `.artifact_url` (and the URL embedded in `workflows/daily_edition.md`) will need updating
to point at it. Once that's fixed, the attached `edition_2026-12-20.json` can be published
by hand (or by re-running the routine) via `Artifact` `write_db` `batch`, per
`workflows/daily_edition.md` step 11:

1. `editions/2026-12-20/stories/<story_id>` for each of the 10 deep dives (full item incl. `analysis`).
2. `editions/2026-12-20` — masthead, `need_to_know`, `sections[]` (deep-dive `analysis` blocks removed, briefs keep everything).
3. `threads/<slug>` for each of the 9 threads in this edition (all `new` — no prior timeline to merge, since continuity couldn't be read).
4. `meta/latest = {"date": "2026-12-20", "updated_at": "<ISO8601 now>"}` — **last**.

## What the run produced anyway

Despite the publish failure, discovery and synthesis ran to completion and the edition
**validates cleanly**:

```
OK - 13 sections, 39 stories (10 deep dives), 9 threads updated. 0 warning(s).
```

- 10 deep dives, 29 briefs, across all 13 sections, 39 distinct stories, 37 distinct
  publishers cited.
- 9 new threads opened (none could be matched to prior editions - see caveat above).
- Discovery: 41 WebSearch queries (RSS is blocked in this environment per
  `workflows/daily_edition.md`); WebFetch was not attempted since the workflow notes most
  news domains are blocked for it in this environment - analysis was built from WebSearch
  result content directly, so confidence on a few fast-moving stories (e.g. exact Megaspeed
  Entity List scope/date, the TF1/M6 deal terms) is moderate rather than high; this is
  flagged inline in the relevant deks/analysis.

The full edition JSON is `.tmp/edition_2026-12-20.json` in this branch (also
`.tmp/search_hits_2026-12-20.json` and `.tmp/candidates_2026-12-20.json` for an audit
trail of what was found and how it was deduped/scored).
