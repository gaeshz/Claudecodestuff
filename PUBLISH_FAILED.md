# Edition 2026-12-23 needs manual publish

## What happened

The scheduled cloud run for 2026-12-23 built a full edition (9 deep dives, 27
briefs, 8 threads, all 13 sections) and it passed `tools/validate_edition.py`
cleanly, but the Artifact database at the URL in `.artifact_url`
(`af38e52a-e04f-4904-ad6d-92ebdd13993e`) was **completely inaccessible** for
both read and write, not just write as the workflow's existing lessons-learned
section anticipated.

## Exact error

Every call against the artifact returned the same error, with no further
detail given:

```
not found
```

This was returned by, in order, all of the following (each retried once):

- `get_artifact(slug="af38e52a-e04f-4904-ad6d-92ebdd13993e")` -> `not found`
- `get_artifact(slug="https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e")` -> `not found`
- `read_artifact(slug="af38e52a-e04f-4904-ad6d-92ebdd13993e")` -> `not found`
- `db_get(slug=..., path="meta/latest")` -> `not found` (tried twice, same result)
- `db_list(slug=..., collection="threads", limit=200)` -> `not found`
- `db_list(slug=..., collection="editions", limit=7)` -> `not found`
- `list_artifacts(query="CMT")` -> `{"artifacts": []}`
- `list_artifacts(limit=50)` -> `{"artifacts": []}` (no artifacts at all for
  this account, not just no match)
- `list_artifacts(shared_only=true, limit=50)` -> `{"artifacts": []}`

The artifact was created from this same account (`123gayathrim@gmail.com`) on
2026-09-07 per `git log -p -- .artifact_url`, and `.artifact_url` has not
changed since. This is a different and more severe failure than the one
documented in `workflows/daily_edition.md`'s lessons-learned section ("`write_db`
from a scheduled cloud run is the one link not yet proven end-to-end") - here
**reads fail too**, and the artifact does not appear in this account's
artifact list at all. That points to an account/workspace/sharing issue on the
Artifact platform side (e.g. the artifact was deleted, moved, or this session's
Claude account is no longer the one that owns/can see it), not a code bug in
this repo's tools.

## Continuity impact

Because `read_db` also failed, step 3 of the workflow (load `meta/latest`,
`threads`, and recent `editions` for continuity/dedup) could not run at all.
**Every thread in this edition is marked `new`** - none could be matched
against prior editions' storylines, because none were visible. If threads
with the same slugs already exist in the live database from past editions,
whoever publishes this manually should check for collisions and merge
timelines rather than overwrite, rather than trusting this run's `threads[]`
array as if it were the full history.

## What to do

1. Confirm why the Artifact at `af38e52a-e04f-4904-ad6d-92ebdd13993e` is
   inaccessible (check the artifact still exists and this account still owns
   it / has it shared, on claude.ai).
2. Once access is restored, re-run step 3 (continuity) by hand against the
   live database, check each of the 8 new thread slugs below against any
   existing thread of the same name, and merge timelines if a collision
   exists, before publishing:
   - `us-fab-reshoring-race`, `ai-memory-supercycle`, `data-center-power-crunch`,
     `ai-safety-reckoning`, `ai-driven-layoffs-wave`, `nvidia-governance-crisis`,
     `ai-software-business-model-shift`, `telecom-media-consolidation-wave`
3. Publish `.tmp/edition_2026-12-23.json` (committed on this branch) per
   workflow step 11 (stories, then edition, then threads, then `meta/latest`
   last).
4. Run `python tools/mark_published.py --date 2026-12-23` against the
   database's seen-URL ledger once actually published (this run already
   updated the *local*, disposable `.tmp/seen_urls.json`, which does not
   persist across cloud sessions and has no effect on the live ledger).

## Discovery note

Discovery itself worked normally (45 WebSearch queries across all sections,
`.tmp/search_hits_2026-12-23.json`, `tools/normalize_dedupe.py` ran cleanly).
The failure is isolated to the Artifact database layer.
