# Publish failed — 2026-12-09 edition

## What happened

The scheduled cloud run for **The CMT Briefing** completed discovery, selection,
synthesis, and validation for the 2026-12-09 edition, but could not publish it
to the Artifact database. This is a **worse failure mode than the one the
workflow's fallback anticipates**: it is not that `write_db` alone was
unavailable — `read_db` was unreachable too, for the whole run, so the step-2
continuity load (prior threads, recent editions, the dedup ledger) never
happened either. This edition was built with **no memory of prior editions**.

## Exact error

Every `ArtifactData` call against the configured artifact URL
(`https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`, from
`.artifact_url`) returned the same error, on first attempt and on a retry
several steps later:

```
db read failed (invalid_argument): no such artifact, collection, or document
(or no access — the two are deliberately indistinguishable), and the same
call gets the same answer until the link or the access changes.
```

This is not a quota/rate-limit error and not a permission-prompt stall — it is
a hard "not found / no access" from the server, consistent on every retry.
`Artifact list --scope all` for this account also returned **no published or
shared artifacts at all**, which rules out a stale `.artifact_url` pointing at
a renamed/relisted artifact under this account.

## What this likely means (needs a human to check)

One of:
1. The artifact was deleted or unpublished since the last successful run.
2. The artifact's sharing/access was changed so this account (or this
   session's auth) can no longer open it.
3. `.artifact_url` is stale for some other reason (e.g. it pointed at an
   artifact owned by a different account than the one this scheduled task
   runs as).

Someone with access to the Claude account that owns (or used to own) this
artifact should open `https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`
directly and check whether it still exists and is shared with the account this
routine runs as. If it needs to be recreated from scratch, note that **all
prior threads and edition history are also gone** from this run's perspective
— there was nothing to read.

## What's attached

- `.tmp/edition_2026-12-09.json` — the full built, **validated** edition
  (`python tools/validate_edition.py --date 2026-12-09` → `OK - 13 sections,
  39 stories (10 deep dives), 21 threads updated. 0 warning(s).`). It can be
  published manually once the Artifact access issue is fixed, by replaying
  step 7 of `workflows/daily_edition.md` against this file.
- `.tmp/search_hits_2026-12-09.json` — the raw discovery items gathered via
  ~40 WebSearch queries, in case the selection needs to be revisited.
- `.tmp/candidates_2026-12-09.json` — the `normalize_dedupe.py` output.

## Caveat on sourcing

Several WebFetch calls to news domains were not attempted in this run (per
the workflow's cloud-path guidance, WebFetch is frequently blocked for news
domains via the egress proxy there); the edition was built directly from
WebSearch result snippets. Deep dives note this is the normal cloud-path
confidence level, not a departure from it. Standard caveats apply: some
WebSearch summaries disagreed on figures (e.g. Anthropic IPO deal size
$81.3B vs $107.3B depending on source) and the edition flags those spreads
in the relevant `sources`/`analysis` text rather than picking one arbitrarily.
