---
name: linking-to-the-dashboard
description: Use when citing a run, prompt, or trace moment in your answer — always give the user a clickable dashboard link instead of a bare slug or id.
---
# Linking to the dashboard

Every run, prompt, and trace turn has a canonical dashboard page. When you cite one in an answer, give the full clickable URL — a bare slug or uuid forces the reader to hunt. The base URL is `https://firegoat.ai/evals` (`BASE_URL` in `lib/url.ts`).

## Link formats
With `{orgDomain}` = the org's domain (e.g. `mastra.ai`):
- Prompt detail: `https://firegoat.ai/evals/{orgDomain}/prompts/{promptId}` (promptId is a uuid)
- Run (agent trace): `https://firegoat.ai/evals/{orgDomain}/reports/{slug}`. Opens the trace. Cite this by default; for a run with no trace (e.g. setup failed), link `/report` instead.
- Trace with turn anchor: `https://firegoat.ai/evals/{orgDomain}/reports/{slug}/trace#turn-{N}`
- Legacy report page: `https://firegoat.ai/evals/{orgDomain}/reports/{slug}/report`. Link it only when the user asks for the report.
- Run status (in-flight): `https://firegoat.ai/evals/{orgDomain}/runs/{runId}`
- Org home: `https://firegoat.ai/evals/{orgDomain}`

## `#turn-N` anchors
`N` is the turn's **1-based `index` field** returned by `get_trace` — NOT the 0-based `offset` parameter. Don't confuse them.

**Screenshot-merge caveat:** the dashboard trace page always interleaves browser screenshots into its turn numbering, but `get_trace` only does that with `includeBrowser: true`. So for a report that has screenshots, build `#turn-N` anchors from a trace fetched with `includeBrowser: true`, or your turn numbers will point at the wrong turns. For runs without screenshots the indices match either way.

## Where the ids come from
- Every tool that returns a prompt id (`create_prompt`, `update_prompt`, `get_prompt`, `list_prompts`, `list_prompt_summaries`, `list_sub_prompts`, `get_prompt_stats`, and `get_prompt_benchmarks` as `prompt.url`, `list_friction` as `prompts[].url`) also returns the prompt's absolute `url`. Copy that `url` verbatim. Never build a prompt link from an id: a 36-character uuid copied by hand breaks.
- `list_runs` / `get_run` already return **absolute** `runUrl`, `statusUrl`, and (when a report exists) `report.url` (the run's link, which opens the agent trace) and `report.apiUrl` (the REST resource) — prefer those returned URLs over hand-constructing.
- `list_reports` / `get_report` / `get_trace` return `slug` but NOT `orgDomain` — use your conversation's org context for the link.

The org segment must be the **canonical org domain that owns the prompt/report** — the pages redirect if it's wrong, so use the orgDomain a tool returned (or the returned absolute URL), not a guess.

## Practical loop
1. Whenever you cite a prompt, copy the `url` the tool returned. For a run or trace turn, use the returned absolute URL when there is one, else construct the full URL from the formats above. A run is cited as its trace: `report.url` or the bare `/reports/{slug}`.
2. Get `orgDomain` from the tool response when available, otherwise from your conversation's org context.
3. Citing evidence from a specific trace turn? Link `.../trace#turn-N` (with the screenshot-merge caveat above) so the human lands on the exact moment — this is also how you let them see browser screenshots you can only read as text (see the reading-browser-screenshots skill).
