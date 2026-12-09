# Decision Card

Write one card per decision in the document's section of its level, before
asking the user:

```markdown
#### D3：<question in one sentence>

服務：I1（<invariant text>）　建立在：D1

| 選項 | 做法 | 證據 | 代價 |
| --- | --- | --- | --- |
| A（建議） | … | file:line、E2（實驗編號） | … |
| B | … | … | … |

建議 A：<one or two sentences: which invariant it keeps and B does not>
```

- Give two or three options. Each one must be buildable; drop an option that
  breaks an invariant, and say why in one line.
- Put evidence in every row; mark a claim without evidence `未查證`. Cite an
  experiment only after its evidence review in
  `design-experiments.md` passed.
- Ids: `D<n>` for decisions; contracts of L2 may use their contract id
  (`C1`). Never reuse an id.

## Asking With AskUserQuestion

| Card | AskUserQuestion |
| --- | --- |
| question | `question`, with the decision id first: "D3：…？" |
| level | `header`, such as "L1 owner" |
| option A (recommended) | first option, label ending in "(Recommended)", description = 做法 and 代價 |
| options B, C | the next options |
| concept the card needs | last option "先教我 <concept>", description "暫停這個決定，用直接教學法教完再問" |

Use `preview` when the options differ in IR or code: show the trimmed IR of
each.

## In The Project File

```yaml
  - id: D3
    level: ownership
    serves: [I1]                 # required on a root decision
    question: Who retypes a template chain to packet storage
    short_question: Who retypes template chains   # English, at most 60 characters
    status: proposed             # open while facts are gathered; decided after the user chooses
    choice: <the chosen option in one sentence, once decided>
    short_choice: <the choice in at most 60 English characters, once decided>
    date: 2026-11-25             # the day it was decided or revalidated
    depends_on: [D1]
    learn: [../docs/X/course/x_material_ch02_alias.md]   # chapters taught for it
    note: <why an earlier choice changed, if it did>
```

Work Hub shows `short_question` or `short_choice` alone on the decision card,
without the full question. Write each as a statement a reader understands on
its own: name the subject (the pass, function, or component), do not open
with Yes or No, and use no pronoun such as "it" or "this". Write "The
parser keeps comments", not "Yes; it keeps them". Use no label that only the
design doc defines, such as a problem, check, level, or decision id (P3, C2,
L3, D4); write what it stands for: "Who handles inputs the format cannot
represent", not "Who handles the P3 inputs". Code names, PR numbers, and
issue numbers may stay. `projects.py check` warns on Yes, No, pronouns, and
doc labels.
