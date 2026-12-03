# Design Experiments

The agent that owns a design (the design agent) never runs an experiment
itself. A fresh subagent runs it from a written brief and returns evidence,
not a conclusion. The design agent writes the conclusion. When the result is
evidence for a decision, a second fresh agent checks that the evidence
supports the conclusion before the user sees it.

This keeps logs and IR dumps out of the design agent's context, and keeps the
design agent's hypothesis out of the run.

## What Is An Experiment

An experiment runs a command to produce evidence: a build, a compiler tool on
IR, a test, a model run, or a prototype edit followed by any of these. Reading code, `grep`, and `git log` are not experiments; the
design agent does them itself.

This file binds the design agent only: the agent that runs `top-down-design`,
or the author of `cross-agent-design-doc`. A reviewer of either skill is
already a fresh agent and runs its own probes as its prompt says.

When `direct-instruction` teaches a concept for a design, a command that
produces its example IR is an experiment too. It skips the evidence review:
the example is not evidence for a decision, and the course has its own
source audit.

## Where The Files Live

| Caller | Experiment directory |
| --- | --- |
| `top-down-design` | `<doc dir>/<doc name without .zh.md>/experiments/E<n>/` |
| `cross-agent-design-doc`, standalone | `<run-dir>/probes/E<n>/` |
| `cross-agent-design-doc`, entered from `top-down-design` | the `top-down-design` directory, so ids stay unique |

Each experiment gets the next free id `E<n>`; never reuse an id. The
directory holds `brief.md`, `report.md`, the full logs and outputs, a
`patch.diff` when the experiment edited source, and `review.md` when it had
an evidence review.

## Step 1: Write The Brief

Write `brief.md` before starting the subagent:

```markdown
# E<n>

## Question
<one question the result answers, such as "Which loads in this model does the
pass reject, and what does the pass see for each?">

## Measure
<what to record: counts, the ops, the IR around each case, the diagnostics>

## Setup
- Repository and commit: <path, commit or branch>
- Build: <build dir>; rebuild targets <targets> first / use as is
- Environment: <the exports the tools need>
- Source edits: none / <the edit, or the prototype to write>

## Input
<the input files or how to produce them>
```

- State the question and what to measure. Do not state the expected result,
  the hypothesis, the options of the decision, or which option you prefer.
- Name the exact commit and build. A result from a stale binary or the wrong
  pass order answers a different question.

## Step 2: Run The Subagent

Start it with the Agent tool, `subagent_type: general-purpose`, not a fork (a
fork inherits the design agent's context and its hypothesis), in the
background. Prompt:

```
Run the experiment in <dir>/brief.md. Follow the "Subagent Rules" section of
<this file's absolute path>. Your final message is the path of report.md.
```

Experiments share build directories, so run them one at a time on one build.
Run two in parallel only when each has its own worktree with its own build;
when a new worktree needs its own build, do not use `isolation: "worktree"`
for an experiment that needs the built tools.

While the subagent runs, continue other work that does not depend on it.

## Subagent Rules

You run one experiment and report what happened. You do not judge the design.

1. Read `brief.md`. Check the setup first: the commit is checked out, the
   build is current for it (rebuild the named targets), and each tool runs.
1. Run the experiment. Save every full output under the experiment directory
   and name each file after what it holds.
1. When you edit source, save the edit as `patch.diff` in the experiment
   directory, then restore the files you edited. Do not commit, push, switch
   branches in the main checkout, or edit the design document or the project
   file.
1. Write `report.md`:

```markdown
# E<n> report

## Setup as run
- Commit: <hash>   Build: <dir>, rebuilt <targets> at <time> / not rebuilt because <why>
- Source edits: none / patch.diff

## Commands
<every command, exactly as run, each with its output file>

## Observations
<one fact per line, each with a short excerpt and file:line in the outputs,
such as "12 loads reach the pass; 3 are rejected (outputs/pass.log:40-52)">

## Setup problems
<anything that may make the run miss the question: a pass that never ran, an
input that does not reach the code path, a failed rebuild. Write "none" when
none.>

## Surprises
<anything outside the question that looks wrong or unexpected, with its
excerpt. Write "none" when none.>
```

- Report facts with excerpts. Do not write whether a design, an option, or a
  hypothesis holds; do not write "so" or "therefore" about the design.
- When the brief is unclear or the setup cannot be built, stop and report
  that under `Setup problems` instead of changing the question.

## Step 3: Read The Report

The design agent:

1. Reads `report.md` and checks `Setup as run` against the brief. A mismatch
   or any `Setup problems` line means the run did not answer the question:
   fix the brief and run a new experiment.
1. Opens each cited excerpt in its output file and reads the lines around it,
   not the whole output.
1. Writes the conclusion into the document, citing `E<n>` and the
   observations it rests on. State only what the observations show; mark the
   rest `未查證`.

## Step 4: Evidence Review

Run it when the result is evidence for a decision: a row of an option card, a
reopen request, or, in `cross-agent-design-doc`, a ledger row whose Decision
column names a decision. Run it before the user sees the card or the reopen.

Start a fresh agent (Agent tool, `subagent_type: general-purpose`, not a
fork). Prompt:

```
You check whether an experiment answers its question and whether a
conclusion follows from it. Read <dir>/brief.md, <dir>/report.md, and the
outputs it cites. The conclusion under review:

<the conclusion text, quoted from the document>

1. Setup: does the run as described measure the question? Check the commit,
   the build freshness, the pass order, and that the input reaches the code
   path. Name each gap.
2. Rerun: rerun at least one command whose output the conclusion depends on,
   save its output under <dir>/review/, and say whether it matches.
3. Claims: for each claim in the conclusion, mark it `supported` (name the
   observation), `overreaches` (say what the evidence shows instead), or
   `unsupported`.

Do not edit any file outside <dir>/review/. Do not judge which design option
is better. Your final message is the review.
```

Save the final message as `review.md`. Then:

- Every claim `supported` and no setup gap: the evidence stands; cite `E<n>`
  on the card.
- A claim `overreaches` or `unsupported`: narrow the conclusion to what is
  supported, or mark the rest `未查證`.
- A setup gap or a rerun mismatch: the result does not stand. Run a new
  experiment with a fixed brief.

Tell the user in one line when a review changed a conclusion.
