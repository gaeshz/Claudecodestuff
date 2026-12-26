# Edition 2026-12-26 — manual publish needed

The scheduled cloud run for **2026-12-26** built, synthesized and validated a full
edition (10 deep dives, 19 briefs, 17 threads — see `tools/validate_edition.py`
output: `OK - 13 sections, 29 stories (10 deep dives), 17 threads updated. 0 warning(s).`)
but could **not** write it to the Artifact database.

## What failed

Every continuity read at the start of the run (step 2/3 of `workflows/daily_edition.md`)
failed against the Artifact at the URL in `.artifact_url`
(`https://claude.ai/code/artifact/af38e52a-e04f-4904-ad6d-92ebdd13993e`):

- `mcp__claude-artifacts__get_artifact` → `not found`
- `mcp__claude-artifacts__read_artifact` → `not found`
- `mcp__claude-artifacts__db_get` on `meta/latest` → `not found`
- `mcp__claude-artifacts__db_list` on `threads` and `editions` → `not found`
- `mcp__claude-artifacts__list_artifacts` (no query) → `{"artifacts": []}` — this
  session's claude-artifacts connector sees **zero** artifacts at all, owned or shared.

At publish time (step 11), a direct test write was attempted:

```
db_write slug=af38e52a-e04f-4904-ad6d-92ebdd13993e
  ops=[{op:"set", path:"editions/2026-12-26/stories/2026-12-26-001", data:{"test": true}}]
```

First attempt → `The call did not run. The user does not own this artifact. ...
set page_facts to "this artifact belongs to somebody other than the user" ... Then
send the call again.`

Retried with that exact `page_facts` value → `not found`.

**Conclusion:** the artifact referenced by `.artifact_url` exists under some account,
but it is not owned by, or shared with, the account this session's `claude-artifacts`
MCP connector is authenticated as. This is an account/connector-scope mismatch, not a
transient outage — read and write both fail identically, and `list_artifacts` confirms
this connector has no visibility into any artifact. No amount of retrying inside this
session will fix it; someone with access to the artifact's owning account needs to
either (a) share the artifact with the account this scheduled routine runs as, or
(b) re-point `.artifact_url` / `README.md` at an artifact that account does own.

## Consequence for this run

Because continuity (previous `threads/*` and recent `editions/*`) could not be read,
**every thread in this edition is marked `new`** even where the underlying storyline
(e.g. the AI memory shortage, the US-China chip/rare-earth standoff) is clearly a
long-running trend in the real world. Three threads were still promoted to `trend`
status on their first tracked entry, per `config/scoring.yaml`'s second promotion
criterion ("multiple independent developments point the same direction within ~2
weeks"), since today's own search results independently corroborated each other.
Once DB access is restored, a human or the next run should sanity-check whether any
of today's "new" threads actually match an existing thread already in the live
database under different assumptions, to avoid duplicate threads.

## What to do with this PR

`.tmp/edition_2026-12-26.json` is the complete, validated edition payload. Once
Artifact DB access is fixed, publish it by hand (or have the next scheduled run
read it and publish it) following `workflows/daily_edition.md` step 11:

1. For each deep dive in `sections[].items[]` where `type == "deep"`: write
   `editions/2026-12-26/stories/<story_id>` = the full item (including `analysis`).
2. Write `editions/2026-12-26` = this document with each deep-dive's `analysis` block
   stripped out (briefs keep everything).
3. For each entry in `threads[]`: read `threads/<slug>` if it exists, merge
   `timeline_add` into its `timeline`, update `status`/`last_seen`/`summary`; else
   create fresh with `first_seen = "2026-12-26"` and `timeline = [timeline_add]`.
4. Write `meta/latest = {"date": "2026-12-26", "updated_at": "<now>"}` **last**.
5. Then run `python tools/mark_published.py --date 2026-12-26` (NOT run by this
   session, since the publish never actually happened — running it now would wrongly
   mark today's source URLs as "seen" and suppress them from future editions).

## Discovery note (unrelated to the DB issue)

RSS was not attempted (blocked per prior lessons-learned). Discovery was done with
42 `WebSearch` queries (4 broad, 2-3 per content section, several free-form
"what's breaking today" queries), compiled by hand into
`.tmp/search_hits_2026-12-26.json`, then run through
`tools/normalize_dedupe.py --date 2026-12-26 --max-age-days 30` (the default 6-day
window dropped all but 5 clusters, since good search-result dates clustered across
the first three weeks of December rather than only the last 2 days — worth noting
in the workflow's lessons-learned if this recurs).
