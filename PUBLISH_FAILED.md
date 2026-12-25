# Publish failed — 2026-12-25 edition

## What happened

The scheduled cloud run for the 2026-12-25 edition completed discovery, selection,
and synthesis, and the edition passed `tools/validate_edition.py` cleanly
(`OK - 13 sections, 37 stories (9 deep dives), 11 threads updated. 0 warning(s).`).

Publishing to the Artifact database failed at **every** step, not just
`write_db` as the workflow's fallback anticipates — **reads also failed**,
which is a more serious problem than the documented "write_db might be
unavailable" case.

## Exact errors

- `mcp__claude-artifacts__get_artifact` (slug `af38e52a-e04f-4904-ad6d-92ebdd13993e`,
  the slug in `.artifact_url` / README.md) → `error: not found`
- Same result passing the full URL (`https://claude.ai/code/artifact/af38e52a-...`)
  instead of the bare slug → `error: not found`
- `mcp__claude-artifacts__db_get` on `meta/latest` → `error: not found`
- `mcp__claude-artifacts__db_list` on `threads` (limit 200) → `error: not found`
- `mcp__claude-artifacts__db_list` on `editions` (limit 7) → `error: not found`
- `mcp__claude-artifacts__list_artifacts` (no query, no `shared_only`, paged
  limit 500) → `{"artifacts": []}` — the artifact does not appear in this
  account's owned-or-viewed list **at all**.
- `mcp__claude-artifacts__list_artifacts` with `shared_only: true` →
  `{"artifacts": []}` — not shared with this account either.

Re-checked `db_get meta/latest` again immediately before falling back to this
branch; same `not found`.

## What this means

The Artifact this whole pipeline depends on is not just failing to accept
writes — it is **not resolvable by this session at all**, under either its
owner-access or shared-access path. Possible causes (not diagnosed further
here, since this session has no way to): the artifact was deleted or
soft-deleted, access was revoked, the account context this scheduled run
executes under differs from the one that created/owns the artifact, or the
slug in `.artifact_url` is stale.

**This also means continuity was unavailable for this run.** Step 3 of
`workflows/daily_edition.md` (load `meta/latest`, existing `threads`, and
recent `editions` for dedup and thread-matching) could not run at all. Every
thread in this edition's `threads[]` array was created as brand new
(`status: "new"`) because there was no way to check for an existing matching
storyline. If the artifact's data still exists and access is restored, several
of these "new" threads may actually duplicate threads that already existed —
whoever restores access should check for duplicate/near-duplicate thread slugs
before trusting this edition's thread list at face value.

## What to do

1. Confirm who owns/owned the artifact at `.artifact_url` and whether it still
   exists (check claude.ai directly, outside this session).
2. If it exists: fix access for the scheduled run's account, verify with
   `get_artifact`/`db_get meta/latest` from a session that has access, then
   manually publish `.tmp/edition_2026-12-25.json` (or re-run from this
   branch) following `workflows/daily_edition.md` step 11's write order:
   stories → edition doc (analysis stripped) → threads (checking for
   duplicates against the real thread list first) → `meta/latest` last.
3. If it was deleted/replaced: a new artifact needs to be created with a
   database, and `.artifact_url` / README.md updated to point at it.

## Files on this branch

- `.tmp/edition_2026-12-25.json` — the full, validated edition (force-added;
  `.tmp/` is normally gitignored).
- This file.

No other files were modified. `workflows/daily_edition.md` has **not** been
edited — the "cannot read/write the Artifact" lesson is already documented
there; what's new here is that *reads* failed too, not just writes, which is
worth a human confirming before the workflow doc is updated to generalize
that lesson.
