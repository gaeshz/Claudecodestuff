# Edition 2026-12-28 needs manual publish

## What happened

The daily edition was fully researched, synthesized, and validated (see
`.tmp/edition_2026-12-28.json`, 9 deep dives + 27 briefs across all 13
sections, `validate_edition.py` reports `OK`), but it could not be published
to the Artifact database at the URL in `.artifact_url`
(`af38e52a-e04f-4904-ad6d-92ebdd13993e`).

## The error

This is **not** the "write_db unavailable" case the workflow anticipated.
The artifact itself is not accessible to this scheduled task's account at all:

- `get_artifact` → `not found`
- `db_get` on `meta/latest` → `not found`
- `db_list` on `meta`, `editions`, `threads` → `not found` for all three
- `db_write` (a harmless probe write to `meta/connectivity_probe`) first
  returned: *"The call did not run. The user does not own this artifact."*
  — i.e. the artifact **does exist**, but belongs to a different Claude.ai
  account than the one this scheduled task/session runs under.
- Retrying that same `db_write` with the required `page_facts` acknowledgment
  then returned `not found` again — the non-owner role has no visibility
  into the artifact at all, not even enough to attempt a write.

**Conclusion:** the Artifact referenced by `.artifact_url` was created under
one Claude.ai account, but this scheduled cloud routine ("The CMT Briefing —
daily edition") is running under a different account (or the artifact's
ownership/sharing changed since it was created). No amount of retrying or
reformatting the call will fix this from inside the routine — it needs either:

1. The artifact to be shared with (or transferred to) the account this
   scheduled task runs as, or
2. The scheduled task to be reconfigured to run under the account that owns
   `af38e52a-e04f-4904-ad6d-92ebdd13993e`.

This is worth checking **today**, since it likely means **every prior run of
this scheduled task has failed to publish silently** unless someone already
noticed the Artifact page wasn't updating.

## What's in this branch

- `.tmp/edition_2026-12-28.json` — the complete, validated edition.
- This file.

## To manually publish once access is restored

Read `.tmp/edition_2026-12-28.json` and follow workflow step 11
(`workflows/daily_edition.md`) to batch-write it via the Artifact tool's
`write_db`: each deep dive to `editions/2026-12-28/stories/<story_id>`, the
edition shell (minus deep-dive `analysis` blocks) to `editions/2026-12-28`,
each thread to `threads/<slug>`, and finally `meta/latest`.

Then run:
```
python tools/mark_published.py --date 2026-12-28
python tools/edition_stats.py --date 2026-12-28
```
