# Publish failed: 2026-12-30 edition

The scheduled cloud run for **2026-12-30** completed discovery, selection, synthesis,
and validation successfully, but could not publish to the Artifact database because
the Artifact itself is not reachable from this session/account.

## Exact error

- `mcp__claude-artifacts__get_artifact` on slug `af38e52a-e04f-4904-ad6d-92ebdd13993e`
  (the slug in `.artifact_url` / `workflows/daily_edition.md`) returned: `not found`
- `mcp__claude-artifacts__db_get` on `meta/latest` for the same slug returned: `not found`
- `mcp__claude-artifacts__list_artifacts` (owned, and `shared_only: true`) both returned
  **zero artifacts** for this account - the CMT Briefing artifact is not visible to this
  session's `claude-artifacts` account at all.

This was checked twice (once at the continuity-read step, once again immediately
before publish) with the same result both times, so it is not a transient blip.

## Likely cause

The `claude-artifacts` MCP connector in this session appears to be bound to a
different account than whoever created/owns the CMT Briefing artifact, or the
artifact was deleted/never created in a way this account can see. This needs a human
to check: open `.artifact_url` directly in a browser under the account that should own
it, and confirm the artifact still exists and is shared appropriately with the account
this scheduled routine runs as.

## What's attached here

- `.tmp/edition_2026-12-30.json` - the full, validated edition (passes
  `tools/validate_edition.py` with 0 problems and 0 warnings: 13 sections, 37 stories,
  9 deep dives, 23 threads).
- `.tmp/search_hits_2026-12-30.json` - the 53 raw discovery candidates collected via
  WebSearch (RSS is blocked in this environment).
- `.tmp/candidates_2026-12-30.json` - `normalize_dedupe.py` output.

## To manually publish once the Artifact is reachable again

1. Read `.tmp/edition_2026-12-30.json`.
2. For each item with `"type": "deep"` under `sections[].items[]`, write it to
   `editions/2026-12-30/stories/<story_id>` (the full item, including `analysis`).
3. Write `editions/2026-12-30` = the edition with deep-dive `analysis` blocks stripped
   from `sections[].items[]` (briefs keep everything).
4. For each entry in `threads[]`, write `threads/<slug>` (check for an existing doc
   first and merge timelines if one exists elsewhere).
5. Write `meta/latest = {"date": "2026-12-30", "updated_at": "<now>"}` **last**.
6. Run `python tools/mark_published.py --date 2026-12-30` and
   `python tools/edition_stats.py --date 2026-12-30` afterward.

## Lesson for next run

Added to `workflows/daily_edition.md` → "Edge cases & lessons learned": verify the
Artifact is actually reachable (`read_db get meta/latest` or equivalent) as the very
first step, before spending the discovery/synthesis budget, so a dead connector is
caught early rather than at publish time.
