# Edition 2026-12-27 — manual publish needed

The scheduled cloud run for **2026-12-27** completed discovery, selection, synthesis
and validation, but could **not** publish to the Artifact database. The Artifact
itself was unreachable from this session, not just the write step.

## Exact error

- `mcp__claude-artifacts__get_artifact` on slug `af38e52a-e04f-4904-ad6d-92ebdd13993e`
  (the slug recorded in `.artifact_url` and `README.md`) returned: `not found`.
- `mcp__claude-artifacts__db_get` on `meta/latest` for the same slug returned:
  `not found`.
- `mcp__claude-artifacts__list_artifacts` (no filter, and with `shared_only: true`)
  returned **zero** artifacts for this account — not just this one missing, the
  account has no artifacts visible to it at all from this session.
- Re-checked `db_get meta/latest` a second time immediately before falling back
  (to rule out a transient blip): same `not found` result.

This is a harder failure than the known "`write_db` from a scheduled cloud run is
unproven" risk already logged in `workflows/daily_edition.md`'s lessons-learned
section — continuity reads (`read_db`/`db_get`/`db_list`) failed too, at the very
first step, before any write was attempted. Likely causes to check:

1. The artifact was deleted or soft-deleted since the last successful run.
2. This scheduled session's claude-artifacts identity/connector is not the same
   account that owns the artifact (a permissions/connector-binding issue specific
   to the scheduled-task execution context, as opposed to an interactive session).
3. The artifact's slug changed (e.g. it was recreated under a new slug) and
   `.artifact_url` / `README.md` were never updated to match.

**Recommended next step:** open the artifact URL directly
(https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e) from an
interactive, logged-in session to confirm whether it still exists and who owns it,
then either fix the scheduled task's account/connector binding or update
`.artifact_url` / `README.md` with the correct slug.

## What's in this branch

- `.tmp/edition_2026-12-27.json` — the complete, validated edition (passes
  `tools/validate_edition.py` with 0 problems, 0 warnings): 13 sections, 39
  stories, 10 deep dives, 13 threads (all newly opened today, since thread
  continuity from the database was also unavailable — see below).
- `.tmp/search_hits_2026-12-27.json` — the ~55 WebSearch-derived candidate items
  used for discovery (35 WebSearch calls run across the 4 broad + per-section +
  free-form queries specified in the workflow).
- `.tmp/candidates_2026-12-27.json` — `normalize_dedupe.py` output.
- `.tmp/seen_urls.json` — empty ledger (continuity from past editions could not
  be loaded, so there was nothing to seed it with).

## Continuity caveat

Because `threads/*` and `editions/*` could not be read, **every thread in this
edition is opened as new today**, even where the underlying story (e.g. the
Nexperia dispute, which has been running since September 2025) almost certainly
already has an open thread in the live database with real history. Several
threads are flagged `status: "trend"` anyway because the structural driver behind
them is independently visible in this week's reporting alone (per
`config/scoring.yaml`'s trend-promotion rule), **not** because multi-edition
history was checked. Whoever publishes this manually should first check the live
`threads/*` collection for a matching slug/storyline before writing these thread
docs, and merge into the existing thread (carrying forward its real timeline)
rather than overwriting it with this edition's fresh-start version.

## To publish manually once the Artifact is reachable again

Follow `workflows/daily_edition.md` step 11, using `.tmp/edition_2026-12-27.json`
as the source:

1. For each deep dive, write `editions/2026-12-27/stories/<story_id>` (full item
   incl. `analysis`).
2. Write `editions/2026-12-27` (edition minus deep-dive `analysis` blocks).
3. For each entry in `threads[]`: **first read the live `threads/<slug>`** — if it
   already exists, merge (append `timeline_add` to the real timeline, update
   `status`/`last_seen`/`summary`) rather than overwrite; if absent, create fresh
   as written.
4. Write `meta/latest = {"date": "2026-12-27", "updated_at": "<ISO8601 now>"}` last.

Then run `python tools/mark_published.py --date 2026-12-27` and
`python tools/edition_stats.py --date 2026-12-27`.
