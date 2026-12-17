# Edition 2026-12-17 — manual publish needed

## What happened

The scheduled cloud run produced a complete, validated edition for 2026-12-17, but
could not publish it: **the platform Artifact itself is inaccessible from this
session's account**, not just `write_db`.

- `.artifact_url` points to `https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`.
- `Artifact` tool, `action: "read"` on that URL returned:
  > Artifact af38e52a-e04f-4904-ad6d-92ebdd13993e: artifact not found — it may have
  > been deleted, or it has not been shared with you. ... Do not retry this read.
- `Artifact` tool, `action: "list"`, `scope: "mine"` / `"shared"` / `"all"` — all
  three returned **zero artifacts** for this account.
- `ArtifactData` (`action: "get"`, `collection: "meta"`, `doc_id: "latest"`) on the
  same URL returned:
  > db read failed (invalid_argument): no such artifact, collection, or document
  > (or no access — the two are deliberately indistinguishable) ... the same call
  > gets the same answer until the link or the access changes.

This is different from the known, already-documented risk in
`workflows/daily_edition.md`'s lessons-learned ("`write_db` from a scheduled cloud
run is the one link not yet proven end-to-end"). That entry anticipated a *write*
failure. Here, **reads failed too** — continuity (step 2: `meta/latest`, `threads`,
recent `editions`) was skipped entirely for the same reason, and no dedup ledger
could be built. Every thread in this edition is therefore marked `"new"` even
though some (e.g. the chip-export-control and AI-capex-monetization storylines)
are almost certainly continuations of real-world threads the Artifact's database
may already hold — they just couldn't be read.

**Likely cause:** the artifact was deleted, or this account/session lost its
share/access to it, or `.artifact_url` is stale and points to an artifact that no
longer exists under this account. A human with access to the Claude account that
owns (or owned) this artifact needs to either restore access to the existing
artifact, or publish a new platform Artifact and update `.artifact_url` (and
`workflows/daily_edition.md`'s `## Artifact` section) to point at it. If a new
artifact is created, the threads/editions history in this JSON (all `"new"`
status) and any prior continuity data will need to be reconciled or re-seeded
manually, since none of it could be read from the old artifact in this session.

## What's in this branch

- `.tmp/edition_2026-12-17.json` — the full, validated edition (forced in despite
  `.tmp/` normally being gitignored, since this is the manual-publish deliverable).
  Validated clean: `tools/validate_edition.py --date 2026-12-17` → "OK - 13
  sections, 38 stories (9 deep dives), 9 threads updated. 0 warning(s)."
- `.tmp/search_hits_2026-12-17.json` — the raw WebSearch-derived candidate items
  this edition was built from (79 items, cloud discovery only — RSS is blocked
  there per the existing workflow lesson).
- `.tmp/candidates_2026-12-17.json` — the clustered/scored output of
  `normalize_dedupe.py --max-age-days 60` over those items.

## To publish manually once access is restored

1. Confirm `.artifact_url` (or the Artifact's new URL) is readable:
   `Artifact` `read_db` `get` `meta/latest` should return the last published date
   (or empty, if this really is the first edition).
2. Follow `workflows/daily_edition.md` step 11 (publish order): per-story deep-dive
   docs → `editions/2026-12-17` (analysis blocks stripped from deep dives) →
   `threads/<slug>` (merge with any existing timeline — none was found, since
   reads failed, so check again before overwriting) → `meta/latest` last.
3. Run `python tools/mark_published.py --date 2026-12-17` and
   `python tools/edition_stats.py --date 2026-12-17` once published.

## Exact error strings (for whoever investigates)

```
Artifact.read -> "Artifact af38e52a-e04f-4904-ad6d-92ebdd13993e: artifact not
found — it may have been deleted, or it has not been shared with you. If it was
shared with you by email, accept the invitation in a browser first, and check
that Claude Code is signed in to the invited account. Do not retry this read;
tell the user now that the artifact could not be read, then go on without it."

Artifact.list (scope=mine) -> "No published artifacts yet."
Artifact.list (scope=shared) -> "No artifacts shared with you yet. (Artifacts
shared org-wide that the user has not opened may not appear — an empty listing
does not prove nothing was shared.)"
Artifact.list (scope=all) -> "No published or shared artifacts yet. (Artifacts
shared org-wide that the user has not opened may not appear — an empty listing
does not prove nothing was shared.)"

ArtifactData.get (collection=meta, doc_id=latest) -> "db read failed
(invalid_argument): no such artifact, collection, or document (or no access —
the two are deliberately indistinguishable), and the same call gets the same
answer until the link or the access changes. On a read this is almost always the
artifact's link or this account's access to it, because a missing collection or
document normally comes back empty. The Artifact tool's \"list\" action with
scope \"all\" shows the links of the user's artifacts; access is changed by
someone who can share the artifact"
```
