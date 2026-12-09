---
name: consistency-pass
description: >-
  Read a document (and the files that record the same decisions) once more
  after many edits, and fix contradictions, stale statements, and unclear
  wording without reopening any decision. Use when the user asks for a last
  pass, a final read-through, "順一次", or a consistency check before freezing,
  publishing, or sending a document; and as the step before Freeze in
  top-down-design. Not a design review: for correctness of the design itself,
  use system-design-review or cross-agent-design-doc.
---

# Consistency Pass

After many rounds of edits, a document often holds a decision in one place
and its older form in another. This pass finds those places and fixes the
wording. It never decides anything new.

It checks that places agree with each other and with the latest decisions.
Whether a text reads well for a reader without context is the cold-reader
check of `reader-first-writing`; the final read of `cross-agent-design-doc`
already includes that check for its own flow.

## Inputs

1. **Targets.** The document, plus every file that records the same
   decisions (for example a Work Hub project file). Name the sections in
   scope and the sections that are context only.
1. **Baseline.** A short list of the latest decisions, written by you before
   the reader starts: each decision in one line, latest version wins. The
   reader checks the files against this list, so a stale sentence cannot pass
   as current.

## Run

Start one fresh reader with the Agent tool (`subagent_type:
general-purpose`, not a fork), read-only, with this prompt filled in:

> Do a consistency and clarity pass on <targets>. This is not a design
> review: do not propose designs or reopen decisions. Scope: <sections>;
> context only: <sections>. The latest decisions, which win over anything
> older in the files: <baseline>. Report only:
> 1. Contradictions: two places, or the document and <other files>, that say
>    different things.
> 2. Stale statements: text a later decision replaced that still reads as
>    current, including tables that still mark a settled question as open.
> 3. Unclear wording: an undefined term or label, a missing referent, an
>    owner a reader cannot identify.
> For each issue give the location (section plus a short quote or line), the
> conflict, and the minimal wording fix. Say explicitly when a group is
> empty. Keep it under about 50 lines, in the document's language.

## Apply

- Fix wording that only restates a decision already in the baseline. Apply
  each fix to every file that records it, and keep short summaries (such as
  `short_choice`) in step with the full text.
- An issue whose fix would change what a decision says goes to the user;
  do not apply it.
- Run the targets' own checks (for example `projects.py check`).
- Record one line in the document's review log: the date, that a
  consistency pass ran, the kinds of fixes, and "no new decisions".

## Report

Tell the user, in their language: how many issues per group, what was fixed,
and any issue left for them. Do not repeat the reader's full list.
