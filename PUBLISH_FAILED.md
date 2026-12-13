# Publish failed — 2026-12-13 edition

## What happened

The scheduled cloud run for the 2026-12-13 edition of The CMT Briefing could not
publish to the Artifact database. The platform Artifact itself — the one
referenced in `.artifact_url` and `CLAUDE.md`
(`https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`) — is no
longer reachable from this account.

Both `Artifact` `action: "read"` and `ArtifactData` `get meta/latest` returned
"artifact not found" for that URL:

```
Artifact af38e52a-e04f-4904-ad6d-92ebdd13993e: artifact not found — it may have
been deleted, or it has not been shared with you.

ArtifactData get meta/latest ->
db read failed (invalid_argument): no such artifact, collection, or document
(or no access — the two are deliberately indistinguishable)
```

`Artifact action: "list"` (scope `mine` and `shared`) returned **no published
artifacts at all** for this account. This is not the "write_db flaky" case the
workflow's fallback anticipates — the artifact appears to have been deleted,
or this session's account no longer has access to it. **This likely means the
historical `editions/*`, `threads/*` and `pov/*` data is also gone**, not just
today's publish.

A push notification was sent to the user flagging this as soon as it was
discovered (before the rest of the run continued), since it affects more than
just today's edition.

## What this run did anyway

Per the workflow's run rules, the rest of the pipeline was executed normally:

1. Continuity load (step 2): skipped — no threads/editions could be read, so
   this edition starts with no prior threads (all marked `status: "new"`).
2. Discovery (step 3): 46 WebSearch queries across the 12 content sections,
   broad/breaking-news queries, and follow-up searches to pin down primary
   sources for the strongest candidate deep dives. Results written to
   `.tmp/search_hits_2026-12-13.json`.
3. `tools/normalize_dedupe.py --date 2026-12-13 --max-age-days 45` (widened
   from the default 6 days because very little was dated exactly "today" —
   see lesson below).
4. Selection, synthesis and thread design (steps 5-9): 10 deep dives, 31
   briefs, across all 13 sections, 11 new threads.
5. `tools/validate_edition.py --date 2026-12-13` → **OK**, 0 problems, 0
   warnings.

The finished, validated edition is at `.tmp/edition_2026-12-13.json` on this
branch.

## What's needed to actually publish

1. Someone with access needs to confirm whether the Artifact was deleted on
   purpose or by mistake, and either restore it or create a fresh one.
2. If a fresh Artifact is created, `.artifact_url` and the URL in
   `CLAUDE.md` need to be updated to the new URL — and the historical
   `editions/*`/`threads/*` data will need to be considered lost (there is no
   local backup of it in this repo; `.tmp/` is disposable and the Artifact
   was the only store).
3. Once a working Artifact URL exists, run step 7 of
   `workflows/daily_edition.md` by hand (or via a fresh scheduled run) using
   `.tmp/edition_2026-12-13.json` as the payload, then
   `tools/mark_published.py` and `tools/edition_stats.py`.

## Lesson worth keeping (added to the workflow)

Very little WebSearch-returned content for this run carried a true same-day
("2026-12-13") timestamp — most usable, well-sourced items were dated across
the prior 1-2 weeks. `normalize_dedupe.py`'s default `--max-age-days 6` was too
tight and dropped most of the day's actually-usable candidates as "too old."
Widening to `--max-age-days 45` for this run surfaced a workable shortlist.
This has been appended to `workflows/daily_edition.md`'s lessons-learned
section.
