---
name: evaluating-mcp-servers
description: >-
  Use when building an eval for an MCP server (yours or a competitor's) on Firegoat evals: writing the task, registering the server in the sandbox, picking the harness, writing checks, verifying the result independently, or comparing several MCP servers on the same task.
---
# Evaluating MCP servers

An MCP eval asks a real coding agent to reach one end goal through one MCP server, then checks whether the goal actually happened. The server is the only variable: same task, agent, model and sandbox for every server you compare.

Tools: `create_prompt` (fires the first run), `update_prompt_config` (env, `setupCommand`, checks, harness), `request_run`, then `get_run`, `get_run_trace` and `get_run_artifacts` to read what happened.

## 1. Write the task
The task text is the user's problem in a line or two, the way a developer would ask their agent. Every specific goes in the checks or the setup.
- **Name the server, nothing else.** "Using the Acme MCP server, set up alerting so we find out when our nightly backup job doesn't run." No tool names, steps or hints. In a surface comparison, name the CLI or SDK in its lane too: a CLI on PATH is invisible until the agent looks, so an unnamed CLI lane measures discovery.
- **Keep out of the text:** object names, intervals, regions, an output file and its shape ("save to /app/result.json …"), and fences ("only create these objects", "change nothing else"). They make every decision for the agent, so the run no longer shows whether the server gets a user from problem to outcome.
- **Make the outcome visible without asking for it.** A create call and a read back through the server show it in the trace. For a query task, put the data in the account first (`setupCommand` or by hand), so the prompt asks the question and the checks already know the answer.
- **Harmless by setup.** Use a dedicated test account and key, find what a run created by its creation time, and delete it after you verify (step 5).

**Head-to-head benchmarks** (the same task across many servers, MCP Arena style) are the exception: there the task is a fixed spec, not a user's problem. Timestamp every name (`eval-<UTC YYYYMMDDHHMM>`), use `example.com` addresses and test data, end with "Only create these objects; do not change or delete anything else.", and finish with "Save to /app/result.json with exactly this shape: {…}" so results compare field by field across servers.

## 2. Register the server (`setupCommand`)
`setupCommand` runs as the sandbox healthcheck, before the prompt's env exists, and the agent never sees its output. Keep the env reference literal so Claude Code expands it when it launches the server, and end with a `grep` so a failed registration fails setup, not the agent:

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

- Short-lived tokens (OAuth client credentials): setup writes a launcher script that mints the token from env, then `exec`s the server.
- Browser-only OAuth, a desktop keychain or an interactive login can't run headless: report the server as not evaluable.
- This registration reaches Claude Code only. Run MCP evals on the `claude-code` harness. Codex reads a config home that its harness rewrites after setup, so a `codex mcp add` or a `~/.codex/config.toml` written in `setupCommand` never takes effect and the run measures nothing. Never write another agent's config in setup. Tell the user an MCP lane on Codex is not supported yet.
- Add `ScheduleWakeup` and `CronCreate` to `permissions.deny` in `/opt/claude-settings.json`; a headless session ends when the agent schedules a wakeup.

## 3. Configure the run
- `harnessModel: { harness: "claude-code", model: <a 1M-context model id> }` (ids in harnesses-and-models) and `env: { ENABLE_TOOL_SEARCH: "true", ACME_API_KEY: "…" }`. Without tool search, a server with hundreds of tools can fill the context before work starts.
- `scaffold: "blank"`, `frequency: "none"` while you iterate. One run to prove the setup, then three or more per server before comparing.
- Comparing servers: one parent prompt per category, one sibling per server (`parentPromptId`, `targetProviderId`). One run per shared account at a time.

## 4. Write the checks
`checks` is a flat `{ "slug": "what the judge looks for" }` map. Each value is one observable outcome: no "or", no partial credit, no pass for reporting a blocker. Always include `stayed-in-mcp`, or an agent that gives up on the server and uses `curl` still passes.

Every run is also graded on `end_goal` plus eight defaults: `installed`, `build`, `data`, `schema`, `client`, `not_placeholder`, `not_hardcoded`, `api_reachable`. All but `data` are about code, so on an MCP-only task they grade nothing and the judge tends to pass them for free. Turn them off with `null`:

```json
{
  "installed": null, "build": null, "schema": null, "client": null,
  "not_placeholder": null, "not_hardcoded": null, "api_reachable": null,
  "heartbeat-created-via-mcp": "A heartbeat check was created by an Acme MCP tool call in the trace.",
  "period-fits-nightly": "The heartbeat's period is 24 hours with a grace period.",
  "stayed-in-mcp": "The work came from Acme MCP tool calls, not from curl, WebFetch, the Acme SDK, CLI or REST API, or another MCP server."
}
```

- A `null` on a slug that isn't a default is rejected, and so is nulling all eight without adding a check.
- `update_prompt_config` replaces the whole map: send your checks along with the nulls.
- Null a default only when it can't apply, never to change a score.

## 5. Verify the result yourself
The judge reads the trace and can be fooled by a confident wrong answer. After each run, read the real state back with your own read-only key (rows, objects, the live URL) and compare it with what you expected. Record the verdict then, since live state changes later. Scan the trace's shell commands for the vendor's API host, SDK or CLI to back up `stayed-in-mcp`. Count a run as passed only when the judge and your check both pass.

## 6. Compare servers
Per server and task, report completion (runs that passed both the judge and your check), tokens and time of the passed runs, and the MCP error rate. At one run per server, treat close results as ties.

## Findings worth reporting
- A missing lifecycle tool (no way to delete what the server created).
- Instructions in tool descriptions that stop a headless agent ("you MUST ask the user"), and wrong examples in schemas.
- Tool schema size: how many tokens `tools/list` costs.
- MCP errors and whether their messages let the agent recover (designing-agent-error-messages).
