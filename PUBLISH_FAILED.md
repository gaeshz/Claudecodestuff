# Edition 2026-12-16 could not be published — manual action needed

## What happened

The scheduled cloud run for **2026-12-16** completed discovery, selection and
synthesis for a full edition (10 deep dives, 23 briefs, 13 threads — validated
clean by `tools/validate_edition.py`), but **could not reach the Artifact
database at all**, for reads or writes.

This is not the "`write_db` unavailable" case the workflow's fallback was
originally written for — it's worse: `read_db` also failed, from the very
first continuity step, which means this run had **no access to prior
editions or threads** and had to treat today as a cold start (every thread in
this edition is marked `"new"` with no real history behind it).

## Exact errors

Both calls used the URL in `.artifact_url`:
`https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`

**`ArtifactData` `get` on `meta/latest`** (continuity step, and again
immediately before publish):
```
db read failed (invalid_argument): no such artifact, collection, or document
(or no access — the two are deliberately indistinguishable), and the same
call gets the same answer until the link or the access changes. On a read
this is almost always the artifact's link or this account's access to it,
because a missing collection or document normally comes back empty.
```

**`ArtifactData` `set` on `meta/latest`** (publish step):
```
db write failed (invalid_argument): no such artifact, collection, or document
(or no access — the two are deliberately indistinguishable)
```

**`Artifact` `list` with `scope: "all"`** (checking whether this account has
*any* artifacts, to rule out a bad link vs. an access problem): returned
`No published or shared artifacts yet.`

That last result is the most telling: this account currently has **zero**
artifacts it can see. Either the artifact at that URL was deleted, or it
belongs to a different account than the one this scheduled run executes
under, or sharing was revoked. The tool deliberately doesn't distinguish
"doesn't exist" from "no access," so I can't tell you which — only that the
link in `.artifact_url` / `README.md` / `workflows/daily_edition.md` does not
currently resolve for this session.

## What this means going forward

**Every future scheduled run will fail the same way until this is fixed.**
This isn't a one-off hiccup — it's a broken pointer. Someone with access to
the account that should own this artifact needs to either:

1. **Re-share** the existing artifact (if it still exists) with the account
   the scheduled routine runs as, or
2. **Recreate the Artifact page** (the `artifact/newspaper.html` source is
   still in this repo) and update the URL in `.artifact_url`, `README.md`,
   and `workflows/daily_edition.md` to point at the new one — understanding
   that this means **all prior editions, threads and POV notes are gone**
   and the platform restarts from scratch.

Either way, I'd recommend verifying by hand (open the current `.artifact_url`
link in a browser logged into the account the routine runs as) before
deciding between those two paths, since re-sharing is non-destructive and
recreating is not.

## What's in this branch instead

- `.tmp/edition_2026-12-16.json` — the full, validated edition that would
  have been published today: masthead, 4-6 `need_to_know` bullets, all 13
  sections, 10 deep dives (each with the complete analysis scaffold), 23
  briefs, and 13 new threads with their `timeline_add` entries.
- This file.

If access is restored, the edition can be published from this file with
`Artifact` `write_db` `batch` per `workflows/daily_edition.md` step 11 (the
story docs, the edition-minus-analysis doc, the thread docs, then
`meta/latest` last) — the content doesn't need to be regenerated.

## Caveats on today's content itself

Discovery for this edition relied entirely on `WebSearch` result snippets
(RSS is blocked in the cloud routine; `WebFetch` is also blocked for the news
domains tested — confirmed again today with a `getaddrinfo ENOTFOUND` on
`stockanalysis.com`). Several sourced claims come from secondary aggregators
rather than primary filings or wire copy, and are flagged as such inline
where the underlying search results themselves flagged inconsistency (e.g.
the Nvidia/Megaspeed/Huang reporting, some Broadcom guidance figures). Treat
single-sourced items with appropriate skepticism until corroborated.
