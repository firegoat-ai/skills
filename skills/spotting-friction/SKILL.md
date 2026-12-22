---
name: spotting-friction
description: Use when you need to identify what hurt an agent's experience in an eval run, classify it with a friction type code (A01-A09, C01-C11, S01-S07, X), and turn it into a concrete fix the dev-tool owner can ship, or when asked how a provider's AX looks or what they should fix.
---
# Spotting friction

Friction is discovered, not fetched. Scan the raw agent trace with `get_trace` — tool errors (`isError`), the agent stalling or looping (repeated `toolNames`, rising `gapAfterMs`), interruption turns — the same mechanics the reading-an-agent-trace skill uses (`toolCounts`, `totalErrors`, `totalInterruptions`, the `isError` merge-by-`tool_use_id`). A pre-graded friction list isn't evidence you've verified against this run; a trace turn is.

## Tools
- `get_trace({ slug })` — the primary source: find the turn where the agent actually hit a problem (see the reading-an-agent-trace skill for the scanning mechanics).
- `get_report({ slug })` — for `legacy.keyFinding` and `metrics` (friction rarely means anything without the metrics it explains). `get_report().legacy.frictionPoints` and `get_report().recommendations` also exist but are pre-graded, pre-written report-time fields — treat them as hints only (see below).

## The report's canned legacy.frictionPoints shape (use only as a hint)
`get_report({ slug }).legacy.frictionPoints` is a report-time snapshot (null when the report recorded none) generated once and never re-checked against what actually happened in this run. Each item: `{ id?, severity, title, desc, impact? }` — `severity` is `critical`/`major`/`minor`, `id` a shortcode like `F-01`. Treat these as a rough pointer to where problems might be, not as verified findings; your actual citation should be the trace evidence (tool name, error text, turn) you find at that location, not the `F-XX` id.

## Ignore the report's canned friction points and recommendations — derive both from the raw trace
`get_report().legacy.frictionPoints` is pre-graded and unverified against this specific run. `get_report().recommendations` (`{ id?, effort, title, desc, estimatedImpact? }`) is a legacy, pre-written field. Don't quote either as authoritative, and don't lead your narrative with `F-XX` or `R-XX` ids. Instead, derive both the friction and the fix yourself:
1. Scan `get_trace` (per the reading-an-agent-trace skill's mechanics — `toolCounts`, `totalErrors`, error-flagged `tool_use` blocks, interruption turns, stalling `gapAfterMs`) to find the actual moments where the agent had a bad experience.
2. Reason about the concrete product change from that raw evidence — what would have made *that specific tool call, error, or dead end* not happen.
3. Quote the trace turn (tool name, error text, URL, timestamp) as your evidence, not a pre-written friction point or recommendation.

You may optionally use `get_report().legacy.frictionPoints`/`.recommendations` as a rough map of where problems might be, but every claim in your final output must be grounded in something you can point to in the trace.

## Classify each friction with a friction type
Give every friction one code from the table below. One friction is one mechanism: if two things went wrong, record two frictions, each with its own code and evidence turn.

Pick the code by answering these in order:
1. Was the cause the test environment or test setup (harness, sandbox, fixture, task text, provisioned keys, simulated user)? **X1** environment, **X2** setup.
2. Did it cost nothing (no extra step, wrong turn, blocked goal or security exposure)? **X4** not friction. Record it, but write no fix for it.
3. Was it an agent mistake? Still code the product change that would have prevented it (a findable method, an actionable error, a status check). Use **X3** only when the product had already done that, e.g. the error named the exact fix and the agent didn't apply it.
4. Is something old or superseded involved? A **Stale** code.
5. Is there no working path, or did the agent only get through because a person (or the simulated user) supplied a key, a login or a dashboard step? An **Access** code, even when the goal was met: A01 for credentials and accounts, A02 for other steps outside the session.
6. Otherwise it's **Confusion**. Take the first code that fits, in this order: C10, C03, C06, C02, C01, C04, C05, C08, C09, C07, C11.

| Access: the agent couldn't complete the task on its own | Confusion: the agent completed the task but wasted time and tokens | Stale: an old version or old way, often still working |
|---|---|---|
| A01 Human step needed for a credential, account or keys | C01 Docs omit a needed detail | S01 First-party artifact describes a removed or renamed API |
| A02 Human action needed outside the agent session | C02 Docs contradict current behavior | S02 Version skew or stale bundled data |
| A03 CLI needs a TTY or interactive input | C03 Docs snippet not runnable as written | S03 Stale priors break the run |
| A04 Feature not available to agents | C04 Docs navigation: fragmented, no canonical entry, conflicting sources | S04 Superseded or decoy package still published |
| A05 State not observable or verifiable | C05 Opaque or misdirecting error | S05 Stale priors that work |
| A06 Plan, quota, rate or region gate | C06 False success, silent coercion or misleading output | S06 Reinvented built-in |
| A07 Docs unreachable or not machine-readable | C07 Surprising or unsafe default | S07 Stale beliefs about the world |
| A08 Environment setup undocumented | C08 Async readiness or consistency undocumented | |
| A09 Product defect on a valid path | C09 Credential type or account context unclear | |
| | C10 Generated output incomplete or broken | |
| | C11 Provider wastes the agent's steps or context | |

Boundaries that are easy to get wrong:
- C02 needs a docs claim you can quote; if the docs are silent, it's C01.
- No failure reason anywhere is A05; a reason that exists but misleads is C05.
- Correct output that is too big to use is C11; output that misstates what happened is C06.
- State that settles after a wait or retry in the trace is C08; state that never settles is A09.
- A 404 on a docs URL the agent remembers (it existed and moved) is S07; on a path it made up, C04; on a URL the docs or task pointed to, A07.
- S06 only applies when the product ships the feature; if it doesn't, it's A04.
- A flake on the vendor's own infrastructure is product friction (A09 or C08), not X1.

Set the **security** flag on any code when the friction involves cleartext secrets, an auth bypass, revocation lag, routes public by default, an old version with known CVEs (S05) or hand-rolled auth or secret handling (S06).

## Translate friction into a shippable change
The reader is the SaaS team whose tool was evaluated. They control their **docs, APIs, SDKs, CLIs, error messages, and dashboards**. They do NOT control the agent, its prompt, or the model. So never recommend "have the agent retry" or "tell the model to X". Reframe every friction point as a product change:
- Agent installed the wrong SDK from a stale search result → fix the docs/package metadata so the canonical slug wins.
- Agent looped on a 404 for a guessed URL → redirect moved pages, publish an llms.txt index, and return a real 404 in markdown that lists the closest pages (a 200 makes a missing page look real). Note WebFetch tools drop 404 bodies, so the index and redirects do most of the work.
- Agent couldn't find the API key → add a "Copy API key" affordance / document the exact path.

## Default answer: "how is our AX" / "what should we fix"
When asked how a provider's AX looks or what they should fix, answer in under 10 lines: one line per run with the model and whether the goal was met, then the single biggest finding, then the top 3 fixes they control, ranked by impact, each one sentence naming the exact page or file with a linked trace turn as proof. No cost, no process notes, no minor quirks: only what would change whether an agent succeeds with the provider. Give more detail only when the user asks for it.

## Practical loop
1. `get_trace` (with `offset: 0` for the full run, or scan `toolCounts`/`totalErrors`/`totalInterruptions` first per the reading-an-agent-trace skill) to find the turns where things went wrong — tool failures (`isError`) or the agent stalling/looping.
2. Optionally cross-check against `get_report().legacy.frictionPoints`/`.recommendations` as a hint of where the report thought problems were, but don't lead with them.
3. For each real friction moment you found in the trace, give it a friction type code (see above) and back it with `metrics`.
4. State the concrete doc/API/CLI/error-message change, citing the specific trace evidence (tool name, error text, turn) you found — not an `F-XX` or `R-XX` id.
