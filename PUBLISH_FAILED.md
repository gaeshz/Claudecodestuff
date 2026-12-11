# Edition 2026-12-11 needs manual publish

## What happened

The scheduled cloud run for the 2026-12-11 edition built and validated the
edition JSON successfully (`python tools/validate_edition.py --date 2026-12-11`
exits `OK`), but could not reach the Artifact database to publish it.

**Both `read_db` and `write_db` against the configured Artifact failed with the
same error**, on every attempt (including an immediate retry, as the standard
error-recovery guidance suggests):

```
Artifact (ArtifactData get action, meta/latest):
  db read failed (invalid_argument): no such artifact, collection, or document
  (or no access — the two are deliberately indistinguishable), and the same
  call gets the same answer until the link or the access changes.

Artifact (read action, direct URL read):
  Artifact af38e52a-e04f-4904-ad6d-92ebdd13993e: artifact not found — it may
  have been deleted, or it has not been shared with you.

Artifact (list action, scope "mine" and scope "all"):
  No published or shared artifacts yet. (empty for both scopes)
```

The URL attempted was the one in `.artifact_url` / `workflows/daily_edition.md`:
`https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`

This is **not** the previously-documented "write_db from a scheduled cloud run
untested" risk noted in the workflow's lessons-learned section — this run
never got that far. The artifact itself is unreachable from this account: it
either no longer exists, or was never shared with the account this scheduled
routine runs as. This blocked **all** continuity reads in step 2 as well
(`meta/latest`, `threads`, `editions`), so this edition was built with zero
inherited thread/continuity context - every thread in the edition JSON below
is necessarily `status: "new"`.

## What this run did instead

1. Skipped RSS (blocked in this environment, as documented) and ran ~41
   WebSearch queries across the 4 broad + 12-section + free-form plan.
2. Normalized/deduped candidates with `tools/normalize_dedupe.py --max-age-days 10`.
3. Selected 9 deep dives and 30 briefs across all 13 sections, with 15 threads
   (all `new`, since no prior thread data could be loaded).
4. Assembled and validated `.tmp/edition_2026-12-11.json` -
   `tools/validate_edition.py` exits `OK` (13 sections, 39 stories, 15 threads,
   0 warnings).
5. Could not run `tools/mark_published.py` (it marks sources as published
   against the ledger, downstream of a successful publish) - **do not** run it
   against this edition until it's actually published, or future runs will
   wrongly treat these URLs as already covered.

## What a human needs to do

1. **Figure out why the Artifact is unreachable** - most likely either:
   - The Artifact was deleted and needs to be recreated (a new `type_url`/plain
     HTML page with the `db` + `sample` capabilities per `workflows/daily_edition.md`
     and `artifact/newspaper.html`), and `.artifact_url` + the workflow doc need
     updating to the new URL; or
   - The Artifact still exists but under a different Claude account than the
     one this scheduled task runs as, and needs to be re-shared with edit
     access to that account.
2. Once the Artifact is reachable again, publish this edition manually (or ask
   Claude to do it) following `workflows/daily_edition.md` step 11, using
   `.tmp/edition_2026-12-11.json` committed on this branch as the source (copy
   it back to `.tmp/` locally - it's gitignored elsewhere), in this order:
   - `editions/2026-12-11/stories/<story_id>` for each of the 9 deep dives
   - `editions/2026-12-11` (edition minus deep-dive `analysis` blocks)
   - `threads/<slug>` for each of the 15 threads
   - `meta/latest` = `{"date": "2026-12-11", "updated_at": "<ISO8601 now>"}` (last)
3. After a successful publish, run `python tools/mark_published.py --date 2026-12-11`
   to update the seen-URL ledger so these stories aren't re-surfaced tomorrow.

## File on this branch

- `edition_2026-12-11.json` - the full validated edition payload (same shape
  `tools/validate_edition.py` and the publish step expect).
