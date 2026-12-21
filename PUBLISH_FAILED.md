# Publish failed — 2026-12-21 edition

## What happened

The daily run built and validated a complete edition for **2026-12-21**
(`.tmp/edition_2026-12-21.json`, 9 deep dives, 28 briefs, 22 threads, 0
validation warnings — see `tools/validate_edition.py` output below), but
**could not publish it** because the Artifact the whole pipeline depends on
no longer exists.

```
$ Artifact read https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e
Artifact af38e52a-e04f-4904-ad6d-92ebdd13993e: artifact not found — it may
have been deleted, or it has not been shared with you. If it was shared with
you by email, accept the invitation in a browser first, and check that
Claude Code is signed in to the invited account.

$ ArtifactData get ... (same url)
db read failed (invalid_argument): no such artifact, collection, or document
(or no access — the two are deliberately indistinguishable)

$ Artifact list scope=all
No published or shared artifacts yet.
```

The URL in `.artifact_url` and referenced throughout `workflows/daily_edition.md`
and `README.md` (`https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`)
is gone or no longer shared with this account. This broke **both**:

- **Continuity (step 2/3 of the workflow):** could not read `meta/latest`,
  `threads`, or recent `editions` — so this edition has no knowledge of
  prior threads. Every thread in this edition is `first_seen: 2026-12-21`;
  `trend` status was assigned only where *today's own* candidate set showed
  multiple independent developments pointing the same direction plus a
  visible structural driver (per `config/scoring.yaml`'s OR'd criteria), not
  from multi-edition history. **The next run that regains artifact access
  should treat this edition's threads as a fresh baseline, not as confirmed
  continuations of whatever threads existed before the artifact was lost.**
- **Publish (step 11):** could not write `editions/2026-12-21`,
  `editions/2026-12-21/stories/*`, `threads/*`, or `meta/latest`.

## What's in this branch

- `.tmp/edition_2026-12-21.json` — the full, validated edition.
- `.tmp/search_hits_2026-12-21.json` — the ~90 raw discovery candidates
  (WebSearch only; RSS and WebFetch were both unavailable in this cloud
  run per the existing "Where this runs" note in the workflow).
- `.tmp/candidates_2026-12-21.json` — `normalize_dedupe.py` output.

## To publish manually

Once the Artifact is recreated/re-shared and `.artifact_url` is updated:

1. Read `.tmp/edition_2026-12-21.json` from this branch.
2. Follow `workflows/daily_edition.md` step 11 (write each
   `editions/2026-12-21/stories/<story_id>`, then `editions/2026-12-21`
   minus deep-dive `analysis` blocks, then each `threads/<slug>` — these are
   all brand-new threads so no merge is needed, just `set` — then
   `meta/latest` last).
3. Run `python tools/mark_published.py --date 2026-12-21`.

## Root cause / fix needed

This is an infrastructure problem, not a content problem: the Artifact
database the pipeline publishes to is gone. Someone with edit access needs
to either restore/re-share the original artifact, or create a new one (via
the `Artifact` tool with the `db` + `sample` capabilities, per
`workflows/daily_edition.md`'s "## Artifact" section) and update
`.artifact_url` and the URL references in `workflows/daily_edition.md` and
`README.md` to match.
