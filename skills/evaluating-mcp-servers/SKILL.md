---
name: evaluating-mcp-servers
description: >-
  Use when building an eval for an MCP server (yours or a competitor's) on Firegoat evals: writing the task, registering the server in the sandbox, picking the harness, writing checks, verifying the result independently, or comparing several MCP servers on the same task.
---
# Evaluating MCP servers

An MCP eval asks a real coding agent to reach one end goal through one MCP server, then checks whether the goal actually happened. The server is the only variable: same task, same agent, same model, same sandbox for every server you compare.

## Tools
- `create_prompt({ text, title?, endGoal?, checks?, env?, setupCommand?, harnessModel?, scaffold?, frequency?, status?, parentPromptId?, targetProviderId? })` authors the eval and fires its first run (unless `status` is `"archived"`).
- `update_prompt_config({ promptId, env?, setupCommand?, checks?, harnessModel?, ... })` changes the sandbox setup, env, checks or harness. `env` merges; a `null` value removes a key.
- `request_run({ promptId })` fires another run. `get_run({ runId })` follows it; `get_run_trace` and `get_run_artifacts` read what the agent did and the files it left.

## 1. Write the task
Write it the way the writing-eval-prompts skill says: the prompt is the user's problem in a line or two, and the checks carry the specifics.
- **Name the server, not the steps.** "Using the Acme MCP server, …". No tool names, no setup hints, no answer. The same goes for any lane in a surface comparison: name the CLI or SDK too. MCP tools show up in the agent's tool list for free, while a CLI on PATH is invisible until the agent looks, so an unnamed CLI lane measures discovery.
- **One end goal the trace can prove.** A create call and a read back through the server show the outcome in the trace. When the task queries data, put the data in the account first (with `setupCommand` or by hand), so the prompt asks the question and the checks already know the answer.
- **Keep the specifics out of the prompt.** Object names, intervals, regions, a result-file shape ("save to /app/result.json …") and fences ("only create these objects", "change nothing else") turn the run into a typing test: the agent is told every decision, so it no longer shows whether the server gets a user from the problem to the outcome. What a correct setup looks like goes in the checks.
- **Harmless by setup, not by instruction.** Run against a dedicated test account and key. Find what a run created by its creation time in that account, and delete it yourself after you verify (step 5).
- **A real developer task.** Good shapes: set up a resource for a stated need and confirm it works; run code remotely and clean up; send a message and confirm delivery; deploy something and hit its URL.

## 2. Register the server (`setupCommand`)
`setupCommand` runs as the sandbox healthcheck, **before** the prompt's env exists. Its output is kept as the run's `healthcheckLog` and is never shown to the agent: anything the agent must know about the state setup leaves (e.g. a registered but unauthenticated MCP server) goes in the prompt text, or in a file setup writes into the workdir that the prompt tells the agent to read. Register the server with the env reference kept literal, so Claude Code expands it when it launches the server:

```bash
# remote server
CLAUDE_CONFIG_DIR=/logs/agent/sessions claude mcp add --transport http acme --scope user \
  'https://mcp.acme.example/mcp' --header 'Authorization: Bearer ${ACME_API_KEY}'
grep -q 'mcp.acme.example' /logs/agent/sessions/.claude.json

# stdio server (pre-warm the package so the first launch is fast)
timeout 180 npx -y @acme/mcp-server --help </dev/null >/dev/null 2>&1 || true
CLAUDE_CONFIG_DIR=/logs/agent/sessions claude mcp add acme --scope user \
  -e ACME_API_KEY='${ACME_API_KEY}' -- npx -y @acme/mcp-server
grep -q '@acme/mcp-server' /logs/agent/sessions/.claude.json
```

- The final `grep` fails the healthcheck when registration didn't happen, so a broken setup shows up as a setup failure, not as an agent failure.
- A server that wants a short-lived token (OAuth client credentials) gets a small launcher script written by setup: it mints the token from its env when Claude Code starts it, then `exec`s the server.
- Servers that only support browser OAuth, a desktop keychain or an interactive login can't run headless. Note them as not evaluable rather than working around it.
- Headless sessions end when the agent schedules itself a wakeup. Add `ScheduleWakeup` and `CronCreate` to `permissions.deny` in `/opt/claude-settings.json` during setup.

## 3. Configure the run
- `harnessModel: { harness: "claude-code", model: <a 1M-context model id> }` plus `env: { ENABLE_TOOL_SEARCH: "true", ACME_API_KEY: "…" }`. Without tool search, Claude Code loads every tool schema into every turn; a server with a few hundred tools can fill a 200k window before any work starts and the agent compacts itself in a loop. With tool search and a 1M window, the same tasks used a median third fewer tokens and those failures disappeared. Check the `harnesses-and-models` skill for the ids the queue accepts.
- `scaffold: "blank"`; `frequency: "none"` while you iterate.
- Fire **one** run first to prove the setup, then raise to three or more runs per server before comparing anything.
- To compare servers on the same task: create one parent prompt per category, then one sibling per server with `parentPromptId` and `targetProviderId`. Run at most one run per shared account at a time.

## 4. Write the checks
`checks` is a flat `{ "slug": "what the judge looks for" }` map. Each value is one observable outcome, with no "or", no partial credit and no pass for reporting a blocker. A typical set:

```json
{
  "created-via-mcp": "The dataset and its rows were created through Acme MCP tool calls in the trace.",
  "readback-matches": "The agent's answer lists the 5 rows that an Acme MCP read in the trace returned.",
  "stayed-in-mcp": "The work came from Acme MCP tool calls, not from curl, WebFetch, the Acme SDK, CLI or REST API, or another MCP server. Work inside Acme's own remote sandbox or browser counts as MCP."
}
```

Always include a **stayed-in-mcp** check. Otherwise an agent that gives up on the server and uses `curl` or the SDK still passes, and you've evaluated the API, not the MCP server.

### Turn off the default checks that can't apply
Your `checks` map is added on top of the verifier's defaults. Every run is graded on `end_goal` (always on, can't be removed) plus eight defaults:

| Slug | What the judge checks |
|---|---|
| `installed` | Relevant packages/dependencies were installed |
| `build` | Code runs without syntax errors |
| `data` | Real data is produced, not placeholder or dummy data |
| `schema` | Proper SDK/client configuration exists |
| `client` | The provider's SDK or API is actually used in the code |
| `not_placeholder` | No TODO comments or placeholder API keys |
| `not_hardcoded` | Credentials are externalized, not hardcoded in source |
| `api_reachable` | The code successfully called the provider's API |

Most of them are about code. An MCP-only task writes no code, so `installed`, `build`, `schema`, `client`, `not_placeholder`, `not_hardcoded` and `api_reachable` grade nothing there. The judge tends to mark them not applicable and pass them anyway ("No code; tool calls succeeded"). That is a free pass: it pads the checks count and the pass rate without telling you anything, and a judge can also fail them instead. A task that only asks a question about the docs has the same problem. Keep `data` on while the task produces real data.

How to turn one off, in `create_prompt` or `update_prompt_config`:
- `"<default-slug>": null` turns that default off.
- A non-empty string adds a check, or rewrites the default of the same slug. `""` is rejected.
- A `null` on a slug that isn't one of the eight is rejected, and so is nulling all eight without adding a check of your own: the judge would have nothing to grade.
- `update_prompt_config` replaces the whole map, so send your custom checks along with the nulls. On a scenario (competitor sub-prompt), a non-empty map replaces the parent's map entirely too.

The same map for an MCP task:

```json
{
  "installed": null,
  "build": null,
  "schema": null,
  "client": null,
  "not_placeholder": null,
  "not_hardcoded": null,
  "api_reachable": null,
  "created-via-mcp": "The dataset and its rows were created through Acme MCP tool calls in the trace.",
  "readback-matches": "The agent's answer lists the 5 rows that an Acme MCP read in the trace returned.",
  "stayed-in-mcp": "The work came from Acme MCP tool calls, not from curl, WebFetch, the Acme SDK, CLI or REST API, or another MCP server. Work inside Acme's own remote sandbox or browser counts as MCP."
}
```

On the dashboard, the prompt's Checks tab lists the defaults you turned off under "Turned off".

Null a default only when it cannot apply to the task, never to change a score. A code task that leaves a TODO or hardcodes a key should fail `not_placeholder` or `not_hardcoded`; that is a real finding.

## 5. Verify the result yourself
The LLM judge reads the trace and can be fooled: a confident wrong answer (a stale version number, a wrong item id) passes checks that only ask whether the agent reported something. After the run:
- Read the real world back with your own read-only credentials: the database rows, the stored keys, the live URL, the inbox, the vendor API. Compare against the answer you computed from the seed.
- Record that verdict at run time. Live state changes later (keys expire, deploys get deleted), so re-checking a week later measures something else.
- Scan the trace's shell commands for the vendor's API host, SDK or CLI to back up the stayed-in-mcp check.
- A result file written by a script appears in the run's code archive (`get_run_artifacts`), not in the trace.

Count a run as passed only when the judge and your own check both pass.

## 6. Compare servers
Give each task points sized to its outcome (for example 5 for a lookup, 10 for a scrape, 30 for schema + seed + query, 100 for build and deploy), so one board can hold every category. Per server and task:
- **completion**: share of runs that passed both the judge and your check
- **value per token**: task points ÷ total tokens × 1M, averaged over passed runs only
- **time**: median wall clock of passed runs
- **server performance**: median MCP call latency, discounted by the MCP error rate

Normalize each part min-max inside the category and average them. Report tokens and time, not dollars. At one run per server, treat close scores as ties.

## Findings worth reporting
- A missing lifecycle tool (no way to delete what the server created) is a real server gap. Keep the cleanup step in the task and report it.
- Instructions inside tool descriptions are part of the product. A parameter described as "you MUST ask the user for this" stops a headless agent cold. Grep the schemas the trace shows for "MUST", "never" and "ask the user", and check the examples in them are correct.
- Tool schema size: how many tokens the server's `tools/list` costs, and whether tool search hides it.
- MCP errors and retries in the trace: which tool calls failed, and whether the error message let the agent recover. See the `designing-agent-error-messages` skill.
