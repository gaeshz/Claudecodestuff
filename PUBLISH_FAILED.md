# Edition 2026-12-19 — manual publish needed

## What happened

The scheduled cloud run for the 2026-12-19 edition completed discovery, selection,
synthesis and validation successfully, but **could not publish to the Artifact
database** because the target Artifact itself is gone or inaccessible — this is a
step up from the previously-known "write_db untested" risk noted in
`workflows/daily_edition.md`; the artifact cannot be read at all, by anyone, right now.

### Exact errors

`Artifact` tool, `action: "read"` on `https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`:

```
Artifact af38e52a-e04f-4904-ad6d-92ebdd13993e: artifact not found — it may have been
deleted, or it has not been shared with you. If it was shared with you by email, accept
the invitation in a browser first, and check that Claude Code is signed in to the
invited account. Do not retry this read; tell the user now that the artifact could not
be read, then go on without it.
```

`Artifact` tool, `action: "list"`, `scope: "all"` (listing every artifact this account
can see):

```
No published or shared artifacts yet. (Artifacts shared org-wide that the user has not
opened may not appear — an empty listing does not prove nothing was shared.)
```

`ArtifactData` tool, `get`/`list` on `meta/latest` and `threads` against the same URL
(both before and after the full run, to rule out a transient blip):

```
db read failed (invalid_argument): no such artifact, collection, or document (or no
access — the two are deliberately indistinguishable), and the same call gets the same
answer until the link or the access changes.
```

**This account currently has zero artifacts in its "all" listing.** Either the
platform Artifact (and its `db` capability holding every prior edition and thread) was
deleted, or this session's account lost access to it. Both the `read_db` `get meta/latest`
call and the `threads`/`editions` `list` calls in workflow step 2 were skipped for the
same reason — there is nothing to read continuity from, so **every thread in today's
edition is `thread_status: "new"`** rather than matched against history.

## What this means going forward

Every future scheduled run will hit the same wall until a human either:
1. Recreates the Artifact (re-publishes the CMT Briefing page, with its `db` and
   `sample` capabilities) at a **new** URL, and updates `.artifact_url` + `README.md` +
   `workflows/daily_edition.md` to point at it, or
2. Restores access to the original artifact if it still exists under another account /
   was unshared rather than deleted.

Either way, **today's edition and all prior editions/threads are only recoverable from
this repo's git history and today's `.tmp/edition_2026-12-19.json`** — there is no
database to restore them from.

## What's in this branch

- `.tmp/edition_2026-12-19.json` — the full, validated edition (9 deep dives, 27
  briefs, 14 threads, all 13 sections present). Passed
  `python tools/validate_edition.py --date 2026-12-19` with 0 problems, 0 warnings.
- `.tmp/search_hits_2026-12-19.json` — the 40 raw WebSearch-derived candidate items
  discovery was built from.
- `.tmp/candidates_2026-12-19.json` — the normalize_dedupe.py output.
- This file.

## To manually publish once the Artifact exists again

1. Recreate (or regain access to) the platform Artifact; update `.artifact_url`.
2. Using the `Artifact` tool's `write_db` (`batch` where possible), write, in order:
   a. `editions/2026-12-19/stories/<story_id>` for each of the 9 deep dives (full item
      incl. `analysis`).
   b. `editions/2026-12-19` — the edition minus deep-dive `analysis` blocks.
   c. `threads/<slug>` for each of the 14 threads in the JSON (all `first_seen = last_seen
      = 2026-12-19` since this is effectively a fresh start).
   d. `meta/latest = {"date": "2026-12-19", "updated_at": "<ISO8601 now>"}` — **last**.
3. Run `python tools/mark_published.py --date 2026-12-19`.
