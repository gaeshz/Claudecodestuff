# Publish failed: 2026-12-18 edition

## What happened

The daily edition for **2026-12-18** was fully assembled (discovery, selection,
synthesis, validation) but **could not be published** to the platform Artifact
database. This is a different failure than the ones anticipated in
`workflows/daily_edition.md` ("Edge cases & lessons learned") — it is not just
`write_db` being flaky, the **entire artifact is unreachable, including reads**.

## Exact errors captured

**`Artifact` tool, `action: "read"`, `url` = the URL in `.artifact_url`:**
```
Artifact af38e52a-e04f-4904-ad6d-92ebdd13993e: artifact not found — it may have
been deleted, or it has not been shared with you. If it was shared with you by
email, accept the invitation in a browser first, and check that Claude Code is
signed in to the invited account. Do not retry this read; tell the user now
that the artifact could not be read, then go on without it.
```

**`Artifact` tool, `action: "list"`, `scope: "all"`:**
```
No published or shared artifacts yet. (Artifacts shared org-wide that the user
has not opened may not appear — an empty listing does not prove nothing was
shared.)
```
(The account this session is running as has **zero** visible artifacts at all.)

**`ArtifactData` tool, `action: "get"`, `collection: "meta"`, `doc_id: "latest"`:**
```
db read failed (invalid_argument): no such artifact, collection, or document
(or no access — the two are deliberately indistinguishable), and the same call
gets the same answer until the link or the access changes. On a read this is
almost always the artifact's link or this account's access to it, because a
missing collection or document normally comes back empty.
```

**`ArtifactData` tool, `action: "set"`, `collection: "meta"`, `doc_id: "latest"`
(the actual publish attempt, step 7d of the run — tried first/alone to confirm
before sending the full batch):**
```
db write failed (invalid_argument): no such artifact, collection, or document
(or no access — the two are deliberately indistinguishable), and the same call
gets the same answer until the link or the access changes
```

## Diagnosis

This is **not** the previously-logged "write_db from a scheduled cloud run is
unproven" risk from the workflow's lessons-learned section. Reads fail with
the identical error to writes, and the `Artifact` tool's own page-read also
says the artifact itself is not found/not shared with this account. The most
likely causes, in rough order of likelihood:

1. The artifact at the URL in `.artifact_url` was deleted or unpublished.
2. The artifact exists but was shared with a *different* Claude account than
   the one this scheduled session authenticates as, so it is invisible here
   (the error text explicitly says reads and access-denials are
   indistinguishable by design).
3. Some other account/session change broke the link between this repo's
   `.artifact_url` and the live artifact.

**This needs a human to fix** — re-publish/re-share the Artifact, or correct
`.artifact_url`, from an account that can see it. No amount of retrying from
this session will change the result ("the same call gets the same answer
until the link or the access changes").

## What this run produced instead

The full edition was built and **passes validation**:

```
$ python tools/validate_edition.py --date 2026-12-18
OK - 13 sections, 40 stories (10 deep dives), 28 threads updated. 0 warning(s).
```

- 10 deep dives, 30 briefs, 13 sections (all present), 28 new threads.
- Discovery: ~44 WebSearch queries across 4 broad + all 12 content sections'
  specific queries + free-form "what's breaking today" queries.
- **No continuity data was available** (step 2/3 of the workflow could not
  read `meta/latest`, `threads`, or recent `editions` from the DB), so every
  thread in this edition is necessarily `first_seen = 2026-12-18`. Thread
  `status` (`new`/`trend`/`one_day`) was set on narrative judgment from
  *today's* corroborating signals alone (per `config/scoring.yaml`), not from
  real cross-edition history. **Once DB access is restored, a human/agent
  should sanity-check whether any of today's "new" threads actually match an
  existing thread from before this outage**, and merge if so.

The finished edition JSON is committed on this branch at
`.tmp/edition_2026-12-18.json`.

## To manually publish once access is restored

Follow `workflows/daily_edition.md` step 11 (now renumbered; see the cloud
routine's step 7) using `.tmp/edition_2026-12-18.json` on this branch as the
source: write each deep-dive story doc, the edition doc (analysis blocks
stripped), each thread doc, and `meta/latest` last.
