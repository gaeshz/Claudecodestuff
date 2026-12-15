# Edition 2026-12-15 — manual publish needed

The platform Artifact that `workflows/daily_edition.md` and `.artifact_url` point to
is **not accessible from this account**. Both `read_db` (continuity, step 3) and
`write_db` (publish, step 7) are blocked by the same root cause, so this is more
severe than the "write_db unavailable" case the workflow's fallback was written for.

## Exact error

Two separate `Artifact` `read` calls against the URL in `.artifact_url`, made in this
run, both returned:

```
Artifact af38e52a-e04f-4904-ad6d-92ebdd13993e: artifact not found — it may have been
deleted, or it has not been shared with you. If it was shared with you by email,
accept the invitation in a browser first, and check that Claude Code is signed in to
the invited account.
```

`Artifact list` (scope `mine` and scope `shared`) for this account returned **no
artifacts at all** — not just this one missing, but zero artifacts of any kind owned
by or shared with the account this scheduled run executes as.

## What this means

- The URL in `.artifact_url` (`https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`)
  has not changed since it was first committed (`1d65ae9`), so this isn't a stale-URL
  problem on this side.
- Either the artifact was deleted, or this scheduled run's account is not the account
  that owns/was shared the artifact. Either way, **a human needs to either recreate the
  artifact and update `.artifact_url`, or fix the account/sharing so this routine's
  account can reach the existing one.**
- Continuity was unavailable too: there was no `meta/latest`, no `threads`, and no
  recent `editions` to read. Today's edition was built with **no continuity context**
  — every thread below is marked `new` because there was nothing to match against, not
  necessarily because the storyline is actually new. Once the artifact is restored,
  the next run's continuity pass may create duplicate threads for storylines that
  already existed before this outage; worth a manual check when that happens.

## What was still produced

Steps 1–6 of `workflows/daily_edition.md` ran in full despite the outage: ~44 WebSearch
queries across all 12 content sections plus free-form/breaking coverage, normalized
and deduplicated via `tools/normalize_dedupe.py`, then selected and synthesized into a
complete edition that passes `tools/validate_edition.py` cleanly:

```
OK - 13 sections, 37 stories (9 deep dives), 9 threads updated. 0 warning(s).
```

The finished edition is committed alongside this file at `.tmp/edition_2026-12-15.json`.
`tools/mark_published.py` and `tools/edition_stats.py` were **not** run, since there is
no ledger/ artifact state to mark against and no published edition to compute stats on.

## To publish manually

1. Restore or re-point artifact access (see above).
2. Re-run `python tools/validate_edition.py --date 2026-12-15` to confirm it still
   passes (schema hasn't changed since this run).
3. `Artifact` `write_db` `batch` the contents of `.tmp/edition_2026-12-15.json` per
   `workflows/daily_edition.md` step 11 (story docs → edition doc → thread docs →
   `meta/latest` last).
4. Run `tools/mark_published.py --date 2026-12-15` and
   `tools/edition_stats.py --date 2026-12-15` once published.
