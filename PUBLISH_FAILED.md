# Edition 2026-12-12 needs manual publish

The daily cloud run completed discovery, selection, synthesis, and validation
successfully, but **could not publish to the Artifact database** because the
Artifact at the URL in `.artifact_url` is not reachable from this account.

## Exact errors

**`Artifact` tool, `action: "read"`:**
```
Artifact af38e52a-e04f-4904-ad6d-92ebdd13993e: artifact not found — it may have
been deleted, or it has not been shared with you. If it was shared with you by
email, accept the invitation in a browser first, and check that Claude Code is
signed in to the invited account. Do not retry this read; tell the user now
that the artifact could not be read, then go on without it.
```

**`ArtifactData` tool, `action: "get"` on `meta/latest`:**
```
db read failed (invalid_argument): no such artifact, collection, or document
(or no access — the two are deliberately indistinguishable), and the same call
gets the same answer until the link or the access changes. On a read this is
almost always the artifact's link or this account's access to it, because a
missing collection or document normally comes back empty.
```

**`ArtifactData` tool, `action: "set"` on `meta/latest` (retry, to confirm
before falling back per the run's instructions):**
```
db write failed (invalid_argument): no such artifact, collection, or document
(or no access — the two are deliberately indistinguishable), and the same
call gets the same answer until the link or the access changes.
```

A listing of this account's artifacts (`Artifact` `list`, scopes `mine` and
`all`) returned **zero published artifacts** for both scopes, confirming this
is not a one-off glitch: the account running this scheduled routine has no
visibility into the Artifact at all, whether because it was deleted or
because it was never shared with this account/session.

## What this means

This is a **sharing/ownership problem, not a transient `write_db` failure**.
The workflow's lessons-learned section anticipated `write_db` itself failing
and had a fallback for that; this run hit a harder failure one step earlier
(the artifact is unreachable for *any* operation, read or write). **A human
needs to either re-share the existing Artifact with this account, or
re-create it and update `.artifact_url` and `workflows/daily_edition.md`
with the new link** before future scheduled runs can publish.

## What's attached

- `.tmp/edition_2026-12-12.json` — the complete, validated edition
  (`tools/validate_edition.py` passed: 13 sections, 36 stories, 9 deep dives,
  9 threads, 0 warnings).
- `.tmp/search_hits_2026-12-12.json` — the raw WebSearch discovery items
  collected this run.
- `.tmp/candidates_2026-12-12.json` — the deduplicated/clustered candidates
  from `normalize_dedupe.py`.

To publish manually once Artifact access is restored: read `.tmp/edition_2026-12-12.json`
and follow workflow step 7 (publish stories, then the edition doc, then
threads, then `meta/latest` last), then run `tools/mark_published.py --date 2026-12-12`.

## Note on continuity

Because the Artifact was unreachable from the start, this run also could not
read `meta/latest`, existing `threads`, or recent editions (workflow step 2).
All 9 threads in this edition were created as if new; several are marked
`trend` based on evidence of multiple independent, recent developments or a
visible structural driver (per `config/scoring.yaml`), not on cross-edition
history, since no prior edition history was available. Once Artifact access
is restored, a human should sanity-check these thread slugs against any
existing threads of the same name before the first real publish, in case a
matching thread already exists under a different slug.
