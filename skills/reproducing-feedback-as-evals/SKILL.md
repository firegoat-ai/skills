---
name: reproducing-feedback-as-evals
description: >-
  Use when turning feedback that a team's own agents or users left about a developer product (an export, a CSV, a feedback channel, pasted notes) into Firegoat eval prompts that reproduce each problem, then running them to see which still happen. Covers validating and clustering the feedback, one prompt per problem, running on the agent and model that hit it, and the reproduced / not reproduced report.
---
# Reproducing feedback as evals

Agent feedback says what went wrong once. An eval shows whether it still goes wrong, how often, and on which agents. This skill turns validated feedback into one eval per problem and reports which ones reproduce.

## 1. Take the feedback in
Accept whatever the user has: a JSON or CSV export, a feedback channel, pasted notes. For each item, keep:
- what the agent was trying to do (the user's goal, not the step it was on)
- what failed: the error, the wrong result, the step it got stuck on
- what it expected instead
- the agent and model it ran on, and the date
- an id or link back to the original item

Items without a goal or a failure can't become an eval. List them separately instead of guessing.

## 2. Validate and cluster
- **Group by blocker, not by wording.** Ten items about "auth failed" with the same missing env var are one problem. Two items with the same error but different causes are two.
- **Drop what isn't the product's**: user error, the agent's own bug, a one-off network failure. Say which items you dropped and why.
- **Check today's docs and changelog** for each cluster. Some problems were fixed after the feedback was written; keep them, and expect them not to reproduce.
- Rank the clusters by how many items they hold and how badly they block. Propose the top 3-5 to the user before creating anything.

## 3. One prompt per cluster
Write each prompt with the writing-eval-prompts skill: the task the user's agent was doing, in a line or two, as the user would ask it. Do not describe the failure in the prompt. That would steer the agent around it.
- `checks` encode the failure: the step that broke, as an outcome that happened or didn't (e.g. `"session-persisted": "The signed-in user is still signed in after a page reload."`).
- `description`: the cluster in one line, plus the ids of the feedback items it covers.
- Recreate the conditions the feedback names: the same scaffold or starting app, the same SDK version in `setupCommand`, a test credential if the agent had one.
- Create it with `create_prompt`, `status: "suggested"` and `frequency: "none"`, so it shows up for the team to approve and doesn't run on a schedule yet.

## 4. Run on the agent that hit it
`request_run({ promptId, harnessModel: { harness, model } })` with the harness and model from the feedback; harnesses-and-models has the ids the queue accepts. Run it at least three times: a problem that shows up once in three is real but intermittent. Follow the runs with `list_runs({ promptId })` and read each finished one (interpreting-scores, reading-an-agent-trace).

## 5. Report
One table, one row per cluster:

| Problem | Feedback items | Prompt | Runs | Reproduced |
|---|---|---|---|---|

- **Reproduced**: the failing check failed in the same way as the feedback. Link the trace turn where it happens (linking-to-the-dashboard). These become regression evals: offer to set them `active` with a schedule, so a fix shows up as a check turning green.
- **Not reproduced**: every run passed the check. Say whether the docs or changelog explain the fix, or whether it is not reproducible as written.
- **Failed differently**: the run failed before it reached the step. That is a new finding; file it as its own item.

Keep the feedback ids in the table, so the team can close the loop on the original items.
