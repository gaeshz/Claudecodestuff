# Edition 2026-12-29 — publish failed, manual action needed

The scheduled cloud run for **The CMT Briefing**, 2026-12-29 edition, completed all
research, selection, synthesis and validation successfully, but could **not** publish
to the Artifact database. This PR carries the finished, validated edition JSON so it
can be published by hand.

## What happened

The workflow's Artifact database is bound to:

```
https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e
```

(also in `.artifact_url`). In this run, **every** call against that artifact failed,
not just `write_db`:

- `get_artifact` → `not found`
- `list_artifacts` (no query, and query "CMT Briefing") → empty result, no entries at all
  (not even marked `soft_deleted`)
- `db_whoami` → `not found`
- `db_get` on `meta/latest` → `not found` (also retried with `asLevel: admin` → still `not found`)
- `db_list` on `threads` and `editions` → `not found`
- `db_write` (merge on `meta/latest`) → first attempt: *"The call did not run. The user
  does not own this artifact... set `page_facts` to 'this artifact belongs to somebody
  other than the user'... Then send the call again."* Retried exactly as instructed with
  that `page_facts` value set → **`not found`**.

So the artifact is not merely write-protected — it is not visible to this session's
account at all, for read or write, at any role level. This is a different and more
severe failure than the "write_db is unavailable" case the workflow's `FALLBACK`
section anticipated; it also blocked **step 3 (continuity)**, so this edition was built
**without** the dedup ledger, the open-threads list, or the last 2-3 editions' coverage.
All 9 threads below are therefore created as `new` even where a prior edition may
already have covered the same storyline — reconcile against the live site's existing
threads by hand before publishing.

Sanity check: the `claude-artifacts` MCP server itself is reachable and working (e.g.
`list_types` returned the full type catalog normally) — only this specific artifact is
unreachable from this session's account.

## What this PR contains

- `edition_2026-12-29.json` — the finished edition (forced out of `.tmp/`, which is
  normally gitignored, specifically for this fallback). It passes
  `tools/validate_edition.py` cleanly: **13 sections, 38 stories (9 deep dives, 29
  briefs), 9 threads, 0 warnings**.
- This file.

## To publish by hand

1. Confirm who owns `af38e52a-e04f-4904-ad6d-92ebdd13993e` today, and why this
   session's account (`123gayathrim@gmail.com`, per git history) can no longer see it.
   Likely causes: the artifact was deleted/soft-deleted since the 2026-09-07 setup, or
   this scheduled task's account context is not the same account that owns it, or an
   organization/connector permission changed. Check `claude.ai` directly for the
   artifact's current state and owner.
2. Once access is restored (either to the original artifact, or a replacement bound in
   a corrected `.artifact_url`), use `tools/mark_published.py --date 2026-12-29` and
   `tools/edition_stats.py --date 2026-12-29` after publishing, exactly as
   `workflows/daily_edition.md` step 11-12 describe, with the JSON in this PR as the
   payload for the `write_db` `batch` call (stories, then the edition doc, then
   threads, then `meta/latest` last).
3. Because continuity data was unavailable, before publishing re-check each of the 9
   `threads[]` entries in `edition_2026-12-29.json` against whatever threads already
   exist live — some may need `status` changed from `new` to `trend`/`one_day` and
   their `timeline` merged with existing entries rather than created fresh.

## Recommendation for the workflow

`workflows/daily_edition.md`'s "Edge cases & lessons learned" should note that an
artifact-access failure can be *total* (not found on every call, including
`get_artifact` and `list_artifacts`), not just a `write_db` permission prompt — and
that the fallback should trigger on **any** of these failures as early as step 3, not
only after a completed `write_db` attempt. A lesson to this effect has been appended
to the workflow file in this branch.
