# claude-rss-wrap

A scheduled script that reads new entries from tagged Feedbin feeds, asks an
LLM to triage them, and publishes the result as an Atom feed you subscribe to
back in Feedbin. Runs on GitHub Actions, commits its output to `docs/`, and
serves it via GitHub Pages.

## How it works

1. Authenticates to the Feedbin API and resolves your Feedbin tags to feed IDs
   via the Taggings API. Adding or dropping a feed requires no code change:
   tag it in Feedbin and the next run picks it up.
2. Fetches entries created after each tag's last `since` timestamp
   (per-feed, capped by `max_entries_per_tag`), then collapses duplicates in
   the batch: same normalized URL, same normalized title, or title+text
   similarity at or above `dedupe_text_similarity`. This catches the same
   article showing up in several feeds of one publisher.
3. Sends the batch to the configured AI model with the tag's prompt
   (a private interests profile and a public writing job). The prompt forbids
   selecting two items about the same event or artefact: two items count as
   the same event when they report the same underlying proposal, decision or
   announcement by the same person or institution in the same timeframe, even
   when the URL, headline, figures or angle differ between outlets (when in
   doubt, treat them as the same). The picks are checked again on output, so
   one event appears at most once per wrap. When several outlets cover the
   same event (e.g. reviews of one film, game or album), the single pick lists
   their indexes in `also` and their links are rendered as linked source
   names under the blurb. The model replies with strict JSON: which items to
   include, a summary, and the hook.
4. Writes an Atom feed and an archive page per tag into `docs/`, commits
   them, and marks the considered entries read in Feedbin. Each item in a
   wrap renders as a plain (unlinked) title, the summary paragraph, and the
   source link at the bottom labelled "Source: Title", in small caps where
   the reader supports it; an item merged from several outlets lists all
   their "Source: Title" links on that bottom line.

Order of operations matters. The state file is only advanced and entries are
only marked read *after* the Atom file has been written successfully. If the
AI call or the render fails, the next run re-covers the same window rather
than silently dropping a day.

## Files

| File | Purpose |
|---|---|
| `wrap.py` | The whole application |
| `config.yml` | Everything you are likely to want to change |
| `state.json` | Per-tag `since` timestamps and published entries (managed by the script) |
| `docs/` | Published output: `index.html`, one `<slug>.html` and `<slug>.xml` per tag |
| `.github/workflows/wrap.yml` | Schedule and run definition |
| `docs/migration-mistral.md` | Plan for switching the AI provider from Anthropic to Mistral |

## Configuration

See the comments in `config.yml`. Key knobs:

- `provider` — AI provider for the triage step: `anthropic` (Claude) or
  `mistral`. The matching secret (`ANTHROPIC_API_KEY` or `MISTRAL_API_KEY`)
  is picked automatically.
- `compare_providers` — side-by-side mode: query both providers on the same
  batch and publish one entry per provider, suffixed `(anthropic)` /
  `(mistral)` in the title. Needs both secrets and the `compare_models`
  section. Temporary tool for the provider switch; see
  `docs/migration-mistral.md`.
- `model` — AI model ID used for the triage step, for the chosen provider.
- `max_entries_per_tag` — hard ceiling on entries sent per tag per run.
- `snippet_chars` — characters of article text sent per entry.
- `dedupe_text_similarity` — title+text similarity at which two items in a
  batch count as the same story and one is dropped before triage (URL and
  exact-title duplicates are always dropped). `0` disables the content check.
- `max_tokens` — output budget per triage call. Raise it if logs show
  the model running out of room mid-JSON.
- `extract_full_content` — fetch Feedbin's full-text extraction instead of
  the feed's own summary. Better input, slower runs, more tokens. Leave off
  for the first few runs, then turn on if summaries feel thin.
- `tags` — one block per Feedbin tag: `label`, `slug`, `max_items`,
  `mark_read`, `language`, `job` (public writing instructions), and
  `interests` (private selection profile, never shown in output).

The run schedule lives in `config.yml`: each tag's `schedule.days` lists the
UTC weekdays it runs on (`mon` … `sun`; omit it to run daily), and the
optional `schedule.time: "HH:MM"` sets the UTC time of day (default `05:30`).
The workflow in `.github/workflows/wrap.yml` sweeps every 30 minutes and
`wrap.py` runs a tag at the first sweep at or after its time, at most once
per tag per day (tracked via `last_run` in `state.json`). To run a single tag
by hand, use the `only_tags` input on the workflow's manual run (Actions
tab), e.g. `Wrap: News` — it bypasses the schedule and leaves the other tags'
state untouched.

## Secrets

Set as GitHub repository secrets (Settings → Secrets and variables →
Actions):

- `FEEDBIN_EMAIL`
- `FEEDBIN_PASSWORD`
- `ANTHROPIC_API_KEY` — used when `provider: anthropic` and in compare mode
- `MISTRAL_API_KEY` — used when `provider: mistral` and in compare mode

## Running

The workflow sweeps daily on the cron schedule in `.github/workflows/wrap.yml`
and can also be triggered manually from the Actions tab (`workflow_dispatch`).
Which tags actually run is decided per tag by `wrap.py` from `schedule.days`
in `config.yml`; the manual run's `only_tags` input overrides that for a
one-off test of a single tag.
Locally, with the three environment variables set:

```
pip install -r requirements.txt
python wrap.py
```

## Documentation convention

The app is documented in Markdown files in this repository (`README.md` and
`docs/*.md`). Every meaningful change to the app must be accompanied by an
update to these files in the same commit.
