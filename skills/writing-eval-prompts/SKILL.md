---
name: writing-eval-prompts
description: >-
  Use when writing the text, end goal and checks of a Firegoat eval prompt: from a product scan ("propose 2-3 evals for <product>"), a user's request, or a feedback report. The prompt states a real user's problem in a line or two; the checks carry every specific.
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
Take the problem from the product's own material: use-case pages, the quickstart, a customer story, a support thread or a feedback report. Ask what a developer had going wrong before they reached for the product ("cron jobs fail silently", "our Playwright tests only run in CI"), not what the product's feature list says. Cite the source URL in `description`, not in `text`.

Propose 2-3 prompts that differ in the problem, not in the settings, and keep each one to a single outcome.

## Where this fits
- suggesting-eval-prompts: the tools (`create_prompt`, `update_prompt_config`, `request_run`), scaffolds, prompt status and the growth loop.
- evaluating-mcp-servers: registering an MCP server in the sandbox, the eight default checks, verifying a run yourself.
- placing-on-the-ax-tier-list: one-line prompts for a tier eval.
- Local `npx firegoat` tests are different: their checks are shell scripts in the agent's folder, so a test may ask for proof a script can see. Use firegoat-onboarding for those.
