---
name: writing-eval-prompts
description: >-
  Use when writing, creating or triggering a Firegoat eval prompt: from a product scan ("propose 2-3 evals for <product>"), a user's request, or a feedback report. The prompt states a real user's problem in a line or two; the checks carry every specific. Covers create_prompt, update_prompt_config, request_run, scaffolds, prompt status and the growth loop.
---
# Writing eval prompts

The prompt is what a real user would type to their agent. The checks are what you know about the right answer. Keep them apart: the agent sees only the prompt, and the judge grades the run against the end goal and the checks.

## The split
- `text`: the user's problem in 1-2 lines, in their words. What hurts and what they want, not how to build it.
- `endGoal`: the outcome in one sentence, as the judge should grade it.
- `checks`: every specific. Which objects should exist and how they are set up, which command, MCP tool, endpoint or SDK call the agent should have used, and what correct looks like.

When the prompt spells out the answer, the run only measures whether the agent can follow instructions. The product's docs, CLI or MCP server never get tested on the decision a real user needs help with.

## Keep out of the text
- Names of objects to create, intervals, regions, plan tiers and other values a user wouldn't specify.
- Output files and their shape ("write /app/result.json with …").
- Fences: "only create these objects", "change nothing else", "keep it minimal".
- Steps, commands, tool names, doc pages, "first … then …".
- Hedges: "or equivalent", "if possible", "and/or".

Name the product only when the eval grades that one product: a surface lane (each CLI / MCP / SDK lane names its surface), a single-provider tier eval (placing-on-the-ax-tier-list) or a competitor lane pair. Leave it out when the question is whether the agent finds it.

## Before and after
Too specific: "Via the Checkly MCP server, create heartbeat `eval-<ts>-backup` (every 24h, 15 min grace) and URL monitor `eval-<ts>-site` for https://example.com (every 5 min, 1 EU + 1 US location), read both back, write /app/result.json `{heartbeat_id, url_monitor_id, url_monitor_locations}`, change nothing else." Every decision is made in the prompt, and the result file exists only for grading.

The problem a user has: "Our nightly backup cron has failed silently twice this month. Set up alerting so we find out when a run is missed."
- `endGoal`: "A heartbeat monitor exists in the Checkly account, set up for a nightly job, and has received a ping."
- `checks`: `heartbeat-created` (a heartbeat check exists in the account), `period-fits-nightly` (period 24h with a grace period), `ping-received` (the heartbeat shows at least one received ping).

The same problem for an MCP lane names the surface and nothing else: "Using the Checkly MCP server, set up alerting so we find out when our nightly backup job doesn't run." Add `created-via-mcp` and `stayed-in-mcp` to the checks (see evaluating-mcp-servers).

## Checks grade what happened
The agent never sees the checks, so it will not produce anything just for them. Grade evidence the task leaves anyway:
- **The trace**: which tool calls, commands and API requests ran and what they returned (`created-via-mcp`, `stayed-in-mcp`, a read back that shows the object).
- **The code archive**: the app code or config the task naturally produces.
- **The product's own state**: read the account back yourself with a read-only key after the run (evaluating-mcp-servers, step 5).

If nothing a check can see shows the outcome, fix the setup: store a test-account key with `add_credential` and pass it in, or seed the data with `setupCommand`. Do not add output instructions to the prompt. With no credentials stored (`list_credentials` is empty), ask the user for a test-account key before you create a prompt that needs one.

Each check is one outcome that happened or didn't: no "or", no partial credit, and no pass for reporting a blocker. Null a default check only when it cannot apply (evaluating-mcp-servers lists the eight defaults).

## Start from a real problem
Take the problem from the product's own material: use-case pages, the quickstart, a customer story, a support thread or a feedback report. Ask what a developer had going wrong before they reached for the product ("cron jobs fail silently", "our Playwright tests only run in CI"), not what the product's feature list says. Cite the source URL in `description`, not in `text`. In chat, `web_search` the product's docs and `web_fetch` the quickstart and use-case pages first, so the task is one the product actually supports.

Propose 2-3 prompts that differ in the problem, not in the settings, and keep each one to a single outcome.

## Tools
- `list_prompts({ status?, includeArchived?, limit?, offset?, includeSubPrompts? })` — existing prompts (`{ id, title, text, endGoal, status, templateVars, createdAt }`). Check here first so you build on / avoid duplicating existing coverage. Competitor sub-prompts are excluded by default; pass `includeSubPrompts: "1"` to include them with lane identity fields `parentPromptId` / `targetProviderId`. Only `active` prompts come back by default — pass `status: "suggested"` to see prompts you or an earlier session already proposed but nobody promoted yet, or you will re-suggest them.
- `get_prompt({ promptId })` — one prompt's full configuration (`text`, `endGoal`, `frequency`, `runsPerEval`, `targetProviderId`, `additionalUrls`, `templateVars`). Read it to see exactly what an existing prompt covers.
- `get_prompt_benchmarks({ promptId })` — the prompt plus its run history and competitor lanes; use it to see how much a prompt has actually been exercised.
- `list_runs({ promptId?, reportStatus?, limit?, offset? })` — recent triggered runs and their lifecycle (`status`: `pending`/`running`/`completed`/`failed`) with the run's `report.slug` once a report lands. Use `promptId` to see a specific prompt's runs.
- `create_prompt({ text, title?, description?, endGoal?, status?, ... })` — authors a prompt and fires its first eval unless the text contains unfilled template variables or `status` is `"archived"` (the row is written without a first eval; a `parentPromptId` naming an archived prompt is refused before any write). When recommending new coverage, create at most three prompts with `status: "suggested"`; web chat renders each result as an actionable card and the dashboard keeps it under One-off prompts (db status `suggested`) until a human saves or dismisses it. Use `status: "active"` only when the user explicitly asks you to create a live prompt immediately. Put the user's problem in `text` (see above), a short display label in `title`, and the recommendation rationale in `description`. Do not duplicate the full prompt text in prose after calling the tool.
- `request_run({ promptId, urlMap?, harnessModel?, templateArgs? })` — triggers a run of a prompt you own: creates a pending `eval_request` the queue picks up. Returns `{ runId, statusUrl, runUrl }`. It does NOT author a new prompt — use it to run one that already exists.
- `update_prompt_config({ promptId, frequency?, runsPerEval?, additionalUrls?, env?, setupCommand?, scaffold?, loginHints? })` — configure cadence, sandbox env/setup, persona instructions (`loginHints`), and `additionalUrls` (extra urls stored on the prompt — they do not create competitor lanes; lanes come from `add_competitor`). cadence (`frequency`, `runsPerEval`), `env`, `setupCommand`, `scaffold`, and `loginHints` may be set per competitor sub-prompt; `additionalUrls` stays top-level only. `env: null` clears this prompt's stored env (sub-prompts then re-inherit parent at next snapshot). Competitor lanes with null `env` / `setupCommand` inherit the parent's values at eval-request snapshot time (`resolved_env` / `resolved_setup_command`); an empty lane env map (`{}`) withholds the parent env, an empty `setupCommand` (`""`) disables it; a per-lane set overrides that field entirely (no deep merge for env). `scaffold` sets the starter codebase; it may be set per lane but does not inherit from a parent prompt (unset falls back to the provider's scaffold, then `react`). What each one gives the agent: `react` is Barkbook, a small dog social network demo app with no auth wired; `nextjs` is Barkbook on Next.js, posts through an API route, no auth wired; `blank` is an empty working directory; `localstack` is a docker-compose LocalStack with no app; `powersync` is Barkbook with Supabase auth and feed but no sync layer; `user-docs` is three interlinked travel/expense PDFs; `polyglot` has Ruby, Go and Java toolchains installed and no app. So a prompt on `react` or `nextjs` is never a cold start: the agent opens an existing app. `loginHints` holds the persona instructions for the browser agent: omit=keep, `null`=clear (a scenario inherits, a top-level prompt uses its provider's), `false`=off (no persona instructions; `""` is accepted too), string=set; the response returns `loginHintsStatus` (`set | inherited | none`, same field as `list_prompts`) — the resolved status, never the text; reads (`get_prompt`, `list_prompts`, `get_trace`) return a copy with detected secrets masked, never the raw text. Read APIs return own stored env key names only. The resolved env is set as environment variables on the **coding agent's own process** (and the shells it spawns) — no `.env` file is written in the sandbox, and `setupCommand` runs earlier, as the sandbox healthcheck before the agent's environment exists, so a setup script **cannot** read the prompt's env values. Have setup write only what it can compute locally and let the agent's inherited process env supply the rest.
- `web_search` — **chat-only** (web chat and Slack; not available over MCP). The research step: search the provider's docs site for quickstarts, getting-started guides, and API reference. Use it for open questions about a provider's current docs, changelogs, or known issues.
- `web_fetch` — **chat-only** (web chat and Slack; not available over MCP). Read a promising page in full. It can ONLY fetch URLs the user pasted or that a prior `web_search` returned — never a guessed one. Always cite source URLs inline, and prefer the provider's own docs domain over third-party sources.

## From a terminal or CI
The same API ships as the `evals` CLI. When the user wants to list or trigger runs from a terminal, a script or CI, point them at the install page, https://firegoat.ai/evals/cli-install, then e.g. `evals runs list`, `evals runs request --prompt-id <prompt-id>` and `evals runs get --run-id <run-id>`. `evals generate-skills` writes SKILL.md files so their own coding agent can drive it.

## Template variables
Declare the parts that vary per run as `templateVars` (a `string[]`) on the prompt and reference them in the text; supply values at run time via `templateArgs` (a name→value map; values are strings, max ~2000 chars, up to 50 args). Use them for things like a target region, a plan tier, or a resource name, not to leak the solution.

## Prompt status values
The prompt `status` field (plain text) is one of:
- `active` — live; eligible for scheduled runs.
- `archived` — retired; kept for history and never scheduled, but still runs when requested.
- `suggested` — AI-generated and shown in the dashboard's "Suggested prompts" section until a human saves it (→ `active`) or dismisses it.

`request_run` can trigger any prompt you own, `active`, `suggested` or `archived`. Scheduled/cron runs only fire for `active` prompts, and never for one whose `frequency` is `none` (kept for manual runs only; a sub-prompt with no cadence of its own follows its parent's, `none` included).

(Note: some UI surfaces show a *derived* status like "evaluated"/"pending" meaning "has runs yet"; that is not the stored prompt status above.)

## Triggering vs authoring
`request_run` runs an existing prompt you own. To point a run at staging/a preview, pass a `urlMap` (hostname-rewrite map, e.g. `{"docs.acme.com": "https://preview-abc123.vercel.app"}`). To pin the harness/model, pass `harnessModel: { harness, model }`. If the org isn't provider-configured, `request_run` returns an error — surface it plainly rather than retrying.

## The growth loop
Suggesting sharp prompts is how coverage grows: identify a concrete end-goal for an uncovered flow, confirm no near-duplicate exists (`list_prompts`, checking `status: "suggested"` as well as the default active list), then call `create_prompt` with `status: "suggested"` so the recommendation appears as a card and in the dashboard. If the coverage already exists as a prompt the user owns, offer to trigger it with `request_run` instead.

## Where this fits
- evaluating-mcp-servers: registering an MCP server in the sandbox, the eight default checks, verifying a run yourself.
- placing-on-the-ax-tier-list: one-line prompts for a tier eval.
- Local `npx firegoat` tests are different: their checks are shell scripts in the agent's folder, so a test may ask for proof a script can see. Use firegoat-onboarding for those.
