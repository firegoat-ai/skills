---
name: harnesses-and-models
description: Use when a question involves which coding agent (harness) or model ran an eval, comparing runs across harnesses/models, or pinning a harness+model when triggering a run.
---
# Harnesses and models

Every run executes on a **harness · model** combo: the harness is the coding agent (the product being measured is used *through* it), the model is the LLM inside it. The same prompt can behave very differently across combos, so knowing which combo produced a run is load-bearing for any comparison.

## The registry
The combos the queue offers (from `packages/db/harness-models.ts` in firegoat-ai/evals, `HARNESS_MODELS`; checked 2026-12-11):
| Harness | Models |
|---|---|
| `claude-code` | claude-fable-5-2 (Fable 5.2), claude-fable-5-1 (Fable 5.1), claude-fable-5 (Fable 5), claude-opus-5-5 (Opus 5.5), claude-opus-5 (Opus 5), claude-opus-4-8 (Opus 4.8), claude-opus-4-6 (Opus 4.6), claude-opus-4-5-20251101 (Opus 4.5), claude-sonnet-5-5 (Sonnet 5.5), claude-sonnet-5 (Sonnet 5), claude-sonnet-4-6 (Sonnet 4.6), claude-haiku-5-5 (Haiku 5.5), claude-haiku-4-5-20251001 (Haiku 4.5) |
| `codex` | openai/gpt-6.3-astra (GPT-6.3 Astra), openai/gpt-6.2-astra (GPT-6.2 Astra), openai/gpt-6-astra (GPT-6 Astra), openai/gpt-6.2-sol (GPT-6.2 Sol), openai/gpt-6.1-sol (GPT-6.1 Sol), openai/gpt-5.6-sol (GPT-5.6 Sol), openai/gpt-6.1-terra (GPT-6.1 Terra), openai/gpt-5.6-terra (GPT-5.6 Terra), openai/gpt-6-luna (GPT-6 Luna), openai/gpt-5.6-luna (GPT-5.6 Luna), openai/gpt-5.5 (GPT-5.5), openai/gpt-5.4 (GPT-5.4), openai/gpt-5.3-codex (GPT-5.3 Codex), openai/gpt-5.2 (GPT-5.2), openai/gpt-5.1 (GPT-5.1), openai/gpt-5 (GPT-5), openai/o3 (o3), openai/gpt-5-mini (GPT-5 Mini) |
| `opencode` | openai/gpt-6.3-astra (GPT-6.3 Astra), openai/gpt-6.2-astra (GPT-6.2 Astra), openai/gpt-6-astra (GPT-6 Astra), openai/gpt-6.2-sol (GPT-6.2 Sol), openai/gpt-6.1-sol (GPT-6.1 Sol), openai/gpt-5.6-sol (GPT-5.6 Sol), openai/gpt-6.1-terra (GPT-6.1 Terra), openai/gpt-5.6-terra (GPT-5.6 Terra), openai/gpt-6-luna (GPT-6 Luna), openai/gpt-5.6-luna (GPT-5.6 Luna), openai/gpt-5.5 (GPT-5.5), openai/gpt-5.4 (GPT-5.4), openai/gpt-5.3-codex (GPT-5.3 Codex), openai/gpt-5.2 (GPT-5.2), openai/gpt-5.1 (GPT-5.1), openai/gpt-5 (GPT-5), openai/o3 (o3), openai/gpt-4.1 (GPT-4.1), openai/gpt-4o (GPT-4o), openai/gpt-5-mini (GPT-5 Mini), openai/gpt-4.1-mini (GPT-4.1 Mini), openai/gpt-4o-mini (GPT-4o Mini), anthropic/claude-fable-5-2 (Fable 5.2), anthropic/claude-fable-5-1 (Fable 5.1), anthropic/claude-fable-5 (Fable 5), anthropic/claude-opus-5-5 (Opus 5.5), anthropic/claude-opus-5 (Opus 5), anthropic/claude-opus-4-8 (Opus 4.8), anthropic/claude-opus-4-6 (Opus 4.6), anthropic/claude-opus-4-5-20251101 (Opus 4.5), anthropic/claude-sonnet-5-5 (Sonnet 5.5), anthropic/claude-sonnet-5 (Sonnet 5), anthropic/claude-sonnet-4-6 (Sonnet 4.6), anthropic/claude-haiku-5-5 (Haiku 5.5), anthropic/claude-haiku-4-5-20251001 (Haiku 4.5), xai/grok-4.7 (Grok 4.7), xai/grok-4.6 (Grok 4.6), xai/grok-4.5 (Grok 4.5), xai/grok-4.3 (Grok 4.3) |
| `openclaw` | openai/gpt-5.5 (GPT-5.5) |
| `cursor-cli` | cursor/auto (Auto) |
| `fx` | vercel_ai_gateway/anthropic/claude-opus-4.6 (Opus 4.6), vercel_ai_gateway/anthropic/claude-sonnet-4.5 (Sonnet 4.5) |
| `v0` | v0/v0-max (v0 Max), v0/v0-pro (v0 Pro), v0/v0-mini (v0 Mini) |
| `grok-build` | grok-4.7 (Grok 4.7) |
| `mastracode` | mastra/deepseek/deepseek-v4.1-flash (DeepSeek V4.1 Flash), mastra/z-ai/glm-5.3-flash (GLM 5.3 Flash), mastra/google/gemini-3.8-flash (Gemini 3.8 Flash), mastra/moonshotai/kimi-k3 (Kimi K3), mastra/qwen/qwen3.8-flash (Qwen3.8 Flash) |

Also accepted but not offered (`HARNESS_MODEL_ALIASES`), so old pins keep running: `claude-code` claude-opus-5-5[1m], claude-sonnet-5-5[1m], claude-sonnet-5[1m]; `mastracode` anthropic/claude-sonnet-5-5, anthropic/claude-opus-5-5, mastra/minimax/minimax-m3.1-flash; `copilot-cli` anthropic/claude-sonnet-5-5, anthropic/claude-opus-5-5; `codex`, `opencode`, `openclaw` openai/gpt-5.6 (an upstream alias of gpt-5.6-sol).

The list changes often. To see what the queue takes right now, request a run with a model id that doesn't exist: the 400 error lists every model for that harness (`unknown harness/model combo ... Models for codex: ...`), and an unknown harness lists every harness. A rejected request creates no run and costs nothing.

Not servable (retired upstream): Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`, since 2026-11-30), Sonnet 3.7, Haiku 3.5, Sonnet 4, Opus 4, OpenAI o4-mini. `codex` no longer takes the non-reasoning GPT-4.1 and GPT-4o (`opencode` still does). Opus 4.1 is Bedrock-only and not wired yet.

`mastracode` is Mastra Code and `copilot-cli` is GitHub Copilot. Both take only `provider/model` ids (a bare `claude-sonnet-5-5` is rejected). `copilot-cli` runs on an Anthropic key (BYOK), so Copilot-hosted models aren't available. The `mastra/<provider>/<model>` ids run through Mastra's model gateway and exist only on `mastracode`. Avoid `mastra/minimax/minimax-m3.1-flash`: it is accepted but loops on `mastracode` (dozens of calls and millions of tokens on a trivial prompt). `grok-build` is xAI's Grok Build agent and runs only grok-4.7.

`claude-code`, `codex`, `opencode` and `grok-build` run with the browser agent, which answers as the simulated user when the agent stops and asks. On every other harness, a question the agent asks the user mid-run goes unanswered, so it can't get a key or a sign-up done by asking. Give it what it needs up front (env credentials), or compare harnesses only on tasks that don't need a question.

A `[1m]` id runs the same model with a 1M-token context window: Claude Code budgets a bare id at 200k and auto-compacts past that.

Default when nothing is pinned: `claude-code` + `claude-sonnet-5-5`.

## Historical quirk: null harness
Older runs recorded a model but no harness. Resolution rule: a null harness on a model that claude-code can run means it WAS the claude-code default; only models claude-code can't run (OpenAI, cursor/auto, Kimi, Grok) stay genuinely unknown.

## Where harness · model is exposed
The run-centric tools carry the submitted combo directly: `list_runs` and `get_run` return top-level `harness` and `model` fields (the config the run was triggered with) — that's the reliable source. The report-centric tools do NOT: `get_report` may carry a model inside `providerMeta.model` but no harness, and `list_reports` / `get_prompt_benchmarks` history items return neither. So if a user asks "which harness/model ran this?": for a run, read `list_runs`/`get_run` `harness`/`model`; for a report slug only, try `get_report().providerMeta.model`, else say the report tools don't expose the harness and point them at the run's dashboard report page (see the linking-to-the-dashboard skill) rather than guessing.

## Codex counts MCP calls as `exec`
Codex can call MCP tools from inside its code-execution tool (`exec`). Those calls show up in `toolCounts` and the run metrics as `exec`, not as the MCP tool, so a Codex run can look like it never touched the server. Grep the `exec` inputs for `mcp__<server>__<tool>` before concluding it didn't. The judge reads them correctly; the counts don't.

## Pinning at trigger time
`request_run({ promptId, harnessModel: { harness, model } })` pins the combo — it's validated against the registry above and unknown combos are rejected. Omit `harnessModel` to let the queue use the default.

## Comparability
A prompt accumulates runs across multiple harness·model combos over time. Metrics like `time` and `cost` shift with the harness — there is no normalization. Compare metrics within the same combo when you can; when combos differ, say so explicitly instead of presenting a raw delta as a clean win. A lane's `history[]` from `get_prompt_benchmarks` can silently mix combos, so cross-check the combo (via `list_runs`/`get_run`) before reading a trajectory as a clean trend.

## Practical loop
1. When a question hinges on harness/model, read `list_runs`/`get_run` `harness`/`model`; for a report-only slug, try `get_report().providerMeta.model`, else say the report tools don't expose it and link the dashboard report page.
2. Before comparing runs or reading a trend, ask whether the combos match; flag mixed-combo deltas explicitly.
3. When triggering a run that must repeat a specific setup, pin it with `request_run`'s `harnessModel`; otherwise omit it for the default.
