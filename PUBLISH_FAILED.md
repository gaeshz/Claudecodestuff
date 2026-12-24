# Publish failed — 2026-12-24 edition needs manual publish

## What happened

The scheduled cloud routine completed discovery, selection, synthesis and
validation for the 2026-12-24 edition of The CMT Briefing (10 deep dives, 30
briefs, 13 sections, 16 threads — `python tools/validate_edition.py --date
2026-12-24` reports `OK`). It could not publish to the Artifact database
because the Artifact itself is unreachable from this session.

## Exact error

- `mcp__claude-artifacts__get_artifact` on the slug in `.artifact_url`
  (`af38e52a-e04f-4904-ad6d-92ebdd13993e`, from
  `https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`)
  returns `not found`.
- `mcp__claude-artifacts__db_get`, `db_list` and `describe_capabilities` on
  that same slug all return `not found` as well (tried `meta/latest`,
  `threads` list, `editions` list).
- `mcp__claude-artifacts__list_artifacts` (no query, and queried for "CMT")
  returns an **empty list** — this session's account has no artifacts
  visible to it at all, let alone this one.

This is consistent with the artifact having been created under a different
account/session than the one this scheduled routine is running as, or the
artifact no longer existing. It is not a transient error — the check was
repeated (once before discovery, once again right before publish) with the
same result both times.

## What to do

1. Confirm which claude.ai account owns the artifact at
   `https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`,
   and whether that account differs from the one this scheduled task (`The
   CMT Briefing — daily edition`, trigger `trig_01LnjSiqbgg29F8oSPf28nZQ`)
   runs as.
2. Once the Artifact is reachable again (same account, or `.artifact_url`
   updated to a reachable artifact), publish `.tmp/edition_2026-12-24.json`
   manually, following `workflows/daily_edition.md` step 11:
   - `editions/2026-12-24/stories/<story_id>` for each of the 10 deep dives
     (full item incl. `analysis`)
   - `editions/2026-12-24` (edition minus deep-dive `analysis` blocks)
   - `threads/<slug>` for each of the 16 threads in the edition's `threads[]`
   - `meta/latest = {"date": "2026-12-24", "updated_at": "<ISO8601 now>"}`
     (last)
3. After a successful manual publish, run `python tools/mark_published.py
   --date 2026-12-24` and `python tools/edition_stats.py --date 2026-12-24`.

## Edition content

The full edition JSON is committed at `.tmp/edition_2026-12-24.json` on this
branch (`edition/2026-12-24`) — see that file for the complete content.

Summary: 10 deep dives, 30 briefs, 13 sections, 16 threads (all newly
created, since continuity data from the Artifact was also unreachable — see
lesson appended to `workflows/daily_edition.md`).
