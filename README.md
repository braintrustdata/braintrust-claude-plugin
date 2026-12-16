# Braintrust tracing for Claude Code

> **This repository is generated.** It is built from
> [braintrustdata/braintrust-coding-agent-plugins](https://github.com/braintrustdata/braintrust-coding-agent-plugins).
> Don't edit files here — make changes and file issues in that repository, and they
> will be rebuilt into this one.

A Claude Code plugin marketplace for tracing Claude Code sessions to [Braintrust](https://braintrust.dev).

Images and documents available in Claude's native transcript are uploaded as
Braintrust attachments. Prompt attachments appear on their turn and in LLM
inputs; tool attachments appear in tool outputs and subsequent LLM inputs.

## Prerequisites

- A [Braintrust account](https://braintrust.dev)
- Claude Code
- The [Braintrust CLI](https://docs.braintrust.dev/reference/cli/quickstart)

## Supported Claude surfaces

This marketplace plugin supports Claude Code CLI and Claude Code mode in the
desktop app. It does not currently support the Cowork tab, which runs tools and
hooks inside a separate VM without the host's `bt` installation, Braintrust
configuration, or environment variables.

In Cowork, use the Braintrust connector provided through Claude for MCP access.
Automatic Cowork session tracing is not currently supported.

## Quickstart

Authenticate and install the published tracing plugin:

```bash
bt login
bt trace install claude --project my-coding-agent
```

Setup adds the marketplace and installs or enables `trace-claude-code`.
The plugin forwards lifecycle events locally; `bt` owns authentication,
trace construction, and delivery.

Use `--profile` or `--org` when needed. Setup stores only non-secret routing
settings under `~/.claude/braintrust.json`. Restart Claude Code after installation.

Every registered lifecycle event is forwarded synchronously to
`bt trace hook --source claude-code`, preserving per-session ordering. Hook
failures never fail a Claude Code turn.

This marketplace does not install or configure the Braintrust MCP server. Use
your agent's native connector or MCP configuration when you want MCP access.

## Data handling

Tracing forwards Claude Code's native hook payloads and reads the session
transcript to construct traces. This can include user prompts, tool inputs and
outputs, model requests and responses, and session metadata. Each turn records
the effective Claude permission mode. Root-span metadata includes, when Claude
provides it, the complete client system prompt.

System prompts and the other captured content can contain confidential
instructions, file contents, or secrets. The plugin does not redact these
values locally. Configure the applicable Braintrust content-redaction controls
before enabling tracing, and do not trace content that must not be sent to
Braintrust. Redaction cannot remove data that has already been delivered.

## Additional root metadata

For a persistent route, pass a JSON object to `bt trace install claude
--additional-metadata '<JSON>'` to tag the root span of every Claude Code
session. Standard session metadata takes precedence if keys conflict.

For one invocation without changing the persistent configuration, use
`bt trace run --additional-metadata '{"ci":true,"run_id":"abc-123"}' claude`,
or set `BRAINTRUST_ADDITIONAL_METADATA` before that command (`bt trace run`
still accepts it; a launched `claude` session's live hooks do not).

## Root-span tags

Use repeatable `--tag` options to apply filterable tags to every root span in a
route. Tags can be persisted with setup, supplied to one invocation, or added
while importing a transcript:

```bash
bt trace install claude --tag ci --tag release-validation
bt trace run claude --tag ci -- "review this change"
bt trace import claude session-id --tag historical-import
```

For automation, set `BRAINTRUST_TAGS` to a comma-separated list before
invoking setup, a run, or an import:

```bash
BRAINTRUST_TAGS=ci,release-validation bt trace run claude -- "review this change"
```

## One-off runs and transcript import

```bash
bt trace run --project my-coding-agent claude -- -p "summarize this repository"
bt trace import claude SESSION_ID
bt trace import claude SESSION_ID --attach
```

`run` leaves your saved settings alone. `import` reads a saved transcript;
`--attach` follows it until Ctrl-C. Imports include only what the agent recorded.

## Plugin evals

`bt trace eval claude` runs a
[`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals) suite and
syncs it to Braintrust when it finishes. Arguments after `--` go to
`claude plugin eval` unchanged:

```bash
bt trace eval --project my-plugin-evals claude -- ./my-plugin --runs 3
bt trace eval claude --tag ci --base-experiment main-baseline -- . --trust-plugin --model claude-sonnet-5-5
```

Each sync writes:

- A dataset named `claude-plugin-eval · <plugin>`, with one record per case
  (the case prompt and its grader definitions). Use `--dataset NAME` to choose
  another name, or `--no-dataset` to skip it.
- One experiment per ablation arm: `with plugin` and, when the suite runs a
  no-plugin baseline, `baseline`. The with-plugin experiment uses the baseline
  as its comparison base, so Braintrust shows the delta for every score.
  `--base-experiment NAME` compares against a different experiment instead.
- One `eval` row per agent run. Its children are a score span for each grader
  verdict (`1` or `0`), a `run_score` span with the run's weighted score, and
  the run's Claude Code session (turns, LLM calls with token usage, and tool
  calls), traced with the same translator as live sessions.

To capture each run's session, `bt` passes `--keep-temp` to `claude plugin eval`
and deletes the kept sandboxes after syncing. If you pass `--keep-temp`
yourself, they are left in place. Results go to the `--output-dir` you pass, or
to a temporary directory whose path appears in the output. `bt` never passes
`--trust-plugin` for you.

To sync a result that already exists, such as one produced in CI, use `--from`
with an `aggregate-result.json`, a `--json` result file, or a results
directory:

```bash
bt trace eval claude --from evals/results/2026-12-01T17-02-11-482Z
```

Agent sessions are imported only when the suite ran with `--keep-temp` and its
sandboxes still exist. Otherwise the rows and scores are synced without them.
Syncing the same result again updates the same dataset records, experiments,
and rows instead of duplicating them.

## Skill evals

[skill-creator](https://code.claude.com/docs/en/skills#run-evals-with-skill-creator)
evals run inside a Claude Code session instead of from a command, so `bt`
syncs the results they leave on disk. Point `--from` at a benchmark iteration
directory, or at a description trigger eval result:

```bash
bt trace eval --project my-skill-evals claude --from my-skill-workspace/iteration-2
bt trace eval claude --from trigger-eval.json        # run_eval.py output
bt trace eval claude --from results/2026-12-01_103000 --experiment-prefix my-skill  # run_loop.py --results-dir
```

You can also ask Claude to run the command after it grades and aggregates an
iteration.

A benchmark iteration writes:

- A dataset named `claude-skill-eval · <skill>`, with one record per eval
  (its prompt and assertions), shared across iterations.
- One experiment per configuration, such as `with skill` and `without skill`.
  The `without_skill` (or `old_skill`) experiment is the comparison base of
  the others, so Braintrust shows the skill's effect on every score.
- One `eval` row per run. Its children are a score span for each graded
  expectation (`1` or `0`, named by its text), a `pass_rate` span, and the
  run's subagent session (turns, LLM calls with token usage, and tool calls).

`bt` finds each run's session by its launch prompt. skill-creator tells
each executor subagent `Save outputs to: <run>/outputs/`, and `bt` matches
that path among the subagent transcripts under `~/.claude/projects` (or
`CLAUDE_CONFIG_DIR`). Runs without `grading.json` are synced without scores,
and runs without a matching transcript are synced without a session.

A trigger eval writes one experiment per evaluated description, with a row
per query: `expected` is whether the skill should trigger, and the
`trigger_passed` and `trigger_accuracy` scores record how it did. For a
`run_loop.py` result, each iteration's experiment is compared to the first
(the original description), and rows record their `train` or `test` split.
`run_loop.py` results do not name their skill, so pass `--experiment-prefix <SKILL>` to name it, or choose a dataset with `--dataset` or `--no-dataset`.
Trigger evals run `claude -p` without recording which session answered
which query, so these experiments have no agent sessions.

## Manage tracing

```bash
bt trace doctor claude
bt trace status
bt trace update claude
bt trace disable claude
```

See the [tracing plugin guide](plugins/trace-claude-code/README.md) for the
capture architecture and supported surfaces.

For repository-scoped tracing, see the [daemon configuration guide](https://github.com/braintrustdata/braintrust-coding-agent-plugins/blob/main/bt-daemon/README.md#project-scoped-tracing).
