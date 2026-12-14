# Publish failed — 2026-12-14 edition

## What happened

The daily edition was fully built, synthesized, and validated (`tools/validate_edition.py`
reports `OK - 13 sections, 34 stories (10 deep dives), 16 threads updated. 0 warning(s).`),
but it could **not** be published to the Artifact database.

This is **not** the previously-documented "`write_db` from a scheduled cloud run is the
one link not yet proven end-to-end" risk noted in `workflows/daily_edition.md`. The
failure happened at `read_db`, before any write was attempted, on the very first
continuity-load call in step 2 of the workflow.

## Exact error

Calling `ArtifactData` (`get`, `collection: "meta"`, `doc_id: "latest"`) against the
artifact URL in `.artifact_url` —

```
https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e
```

— returns:

```
db read failed (invalid_argument): no such artifact, collection, or document (or no
access — the two are deliberately indistinguishable), and the same call gets the same
answer until the link or the access changes.
```

This was reproduced twice (once before discovery, once again immediately before this
fallback was triggered), several hours apart, with an identical result both times.

Separately, `Artifact` (`action: "list"`, `scope: "all"`) for this account returns:

```
No published or shared artifacts yet.
```

So this account currently has **zero** artifacts visible to it at all — not just a
missing collection/document inside this one. That is consistent with one of:

1. The artifact at that URL was deleted or unpublished.
2. The scheduled-task session runs under a different Claude account than the one that
   originally published the artifact, and it was never (re-)shared with this account.
3. The `.artifact_url` file is stale (points to an artifact that no longer exists at
   that id).

This is a bigger problem than "the DB flaked this one run" — it means **every** future
scheduled run will hit the same wall until a human fixes the artifact/access, because the
error is deterministic given the current link and account.

## What to do

- Confirm which Claude account owns `https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`
  (or whether it still exists at all), and either:
  - re-share it with whatever account the scheduled task "The CMT Briefing — daily
    edition" runs as, or
  - republish the Artifact page fresh (it will get a new URL) and update `.artifact_url`
    and the URL in `workflows/daily_edition.md` to match.
- Once the Artifact is reachable again, this branch's `.tmp/edition_2026-12-14.json` can
  be published by hand by rerunning step 11 of `workflows/daily_edition.md` against it
  (no need to redo discovery/synthesis — it's already built and validated).

## What's in this branch

- `.tmp/edition_2026-12-14.json` — the complete, validated edition: 10 deep dives, 24
  briefs, across all 13 sections, with 16 threads (all necessarily `first_seen` today
  since no continuity data could be read).
- `.tmp/search_hits_2026-12-14.json` — the WebSearch discovery results it was built from.
- `.tmp/candidates_2026-12-14.json` — `normalize_dedupe.py`'s clustering output.

## Caveat on thread continuity

Because `read_db` failed at the very first continuity call, **no prior threads or
editions could be read**. Every thread in this edition is marked `first_seen: 2026-12-14`
even where the underlying storyline (e.g. the Meta/WhatsApp antitrust case, the memory
supercycle) almost certainly has real history in the database from earlier editions. Once
the Artifact is reachable again, whoever publishes this by hand should **read the actual
existing thread docs first** and merge timelines properly rather than trusting this
edition's `threads[]` as if it were authoritative — it was built blind.
