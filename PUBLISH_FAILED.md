# Publish failed — 2026-12-22 edition could not reach the Artifact database

## What happened

The daily edition was built successfully and passed `tools/validate_edition.py`
(`OK - 13 sections, 38 stories (10 deep dives), 30 threads updated. 0 warning(s).`),
but it could not be published to the Artifact database described in
`.artifact_url` / `workflows/daily_edition.md`:

```
https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e
```

## This is not the "write_db flaky" case the workflow's lessons-learned anticipated

The workflow's existing note says "`write_db` from a scheduled cloud run is the
one link not yet proven end-to-end" and implies the failure mode would be a
write-time error. What was actually observed today is more fundamental: **this
scheduled session cannot see the artifact at all.**

Exact sequence of calls and results, in order, this run:

1. `get_artifact(slug=af38e52a-e04f-4904-ad6d-92ebdd13993e)` → `error: not found`
2. `read_artifact(slug=af38e52a-e04f-4904-ad6d-92ebdd13993e)` → `error: not found`
3. `list_artifacts()` (no filter) → `{"artifacts":[]}` — this account sees **zero**
   artifacts at all, owned or shared.
4. `db_get` / `db_list` on `meta/latest`, `threads`, `editions` → all `error: not found`
5. `db_write` (merge `meta/latest`) → first attempt:
   `error: The call did not run. The user does not own this artifact. ... set
   page_facts to "this artifact belongs to somebody other than the user"`
6. Retried with that exact `page_facts` value as instructed →
   `error: not found`

Step 5 is the key data point: the server *does* know the artifact exists and
knows it belongs to a different account than the one this session is running
as — it just won't disclose anything about it to this session once that's
acknowledged. Steps 1-4 ("not found") were this session being refused any
visibility into an artifact it doesn't own and isn't shared on; step 5
momentarily surfaced the real reason before falling back to the same generic
"not found" refusal.

**Root cause, most likely:** the Claude Artifacts database for
`af38e52a-e04f-4904-ad6d-92ebdd13993e` was created under a different Claude.ai
identity than the one this Claude Code Remote / scheduled-task session
authenticates as — e.g. it was created in an interactive claude.ai chat session
under the user's regular account, while this scheduled task's `claude-artifacts`
MCP connection resolves to a different account, or the artifact was never
explicitly shared with whatever identity this session runs as.

## What this means for the daily routine

This is **not** a one-day fluke — it will reproduce on every future scheduled
run until one of the following is fixed:

- The artifact is shared (or ownership transferred) to the identity this
  scheduled session's `claude-artifacts` connector authenticates as, or
- The scheduled task is reconfigured to run under the same Claude.ai account
  that owns the artifact, or
- A new Artifact database is created from *this* session's identity and
  `.artifact_url` / `workflows/daily_edition.md` are updated to point at it
  (this would lose the existing `threads/*` and `editions/*` history already
  stored in the old artifact, so it's the last-choice option).

**Recommended fix:** check who owns
`https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e` in a
regular claude.ai session, and either (a) share it with/transfer it to the
account this scheduled task runs as, or (b) confirm the scheduled task is
bound to the right account in the first place.

## What's attached instead

- `.tmp/edition_2026-12-22.json` — the complete, validated edition (10 deep
  dives, 28 briefs, 30 threads, across all 13 required sections).
- `.tmp/search_hits_2026-12-22.json` — the curated WebSearch discovery set
  this edition was built from (RSS was unavailable in this cloud routine, per
  existing workflow guidance).

Once the Artifact access issue above is fixed, `.tmp/edition_2026-12-22.json`
can be published manually by running steps 11-12 of
`workflows/daily_edition.md` (the `write_db` batch, then
`tools/mark_published.py --date 2026-12-22`) against it directly — the content
itself does not need to be regenerated.
