# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The starter runs as it is, without learning anything. It prints the score of
`INITIAL_INSTRUCTIONS` on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

> **Public-desk run completed.** `improve()` used 464 model calls (369,434 input
> tokens and 186,687 output tokens) and 1.7 minutes. The learned loop raised the
> check score from 55% to 100%, and the final public test score was 99/100
> (99.0%).

### Task 1: The self-improving loop

```mermaid
flowchart TD
    A[Baseline neutral instructions<br/>answer all learn and check questions] --> B[Group remaining learn mistakes<br/>by question kind]
    B --> C[For each affected kind: current rule, per-kind accuracy,<br/>up to 3 mistakes and up to 2 correct examples]
    C --> D[llm_creative proposes readable general rules<br/>only for kinds with remaining mistakes]
    D --> E{Valid and executable<br/>rule change?}
    E -- No --> F[Record a skipped round<br/>keep current instructions]
    E -- Yes --> G[Build new instructions<br/>preserving fixed safety rules]
    G --> H[Re-answer check questions with the new instructions]
    H --> I{Check improves by<br/>at least 2.0 points?}
    I -- Yes --> J[Keep new instructions]
    I -- No --> K[Discard candidate]
    J --> L{At least 99.5, two stale rounds,<br/>or five rounds?}
    K --> L
    F --> L
    L -- No --> B
    L -- Yes --> M[Return best instructions]
```

The implementation separates fixed mechanics from learnable desk rules. Fixed
mechanics locate the exact rows, columns, years, signs, and units, preserve the
table scale, and evaluate formulas exactly with the provided `calc()` helper.
The only learnable state is one readable natural-language rule for each of the
six question kinds.

For every question, `answer()` gives `llm` the complete current instructions,
the report, and the question. The model returns an arithmetic formula and a
number. The program evaluates the formula with `calc()` and uses the number only
as a fallback when the formula is invalid. There is no fixed formula catalogue
and no cross-instruction answer cache, so changed instructions genuinely change
the prompt sent to the model. Each question uses one model call and no
intermediate rounding.

The baseline row in `history.csv` records the neutral instructions scored on
`learn` and `check`. Every optimization round then:

1. Groups remaining `learn` mistakes by question kind. Only kinds with at least
   one mistake may be revised.
2. Makes one focused `llm_creative` call per affected kind. Each call sees that
   kind's current rule, accuracy, up to three mistakes, and up to two correct
   examples.
3. Asks the optimizer to identify the likely interpretation error, such as
   amount versus percentage, total versus annualized growth, percentage-point
   versus relative share change, base-year choice, sign direction, or
   numerator/denominator order.
4. Accepts only a changed, concise, general rule for that kind. Company-specific
   facts, question IDs, and one-off exceptions are rejected by validation or
   prohibited by the prompt.
5. Combines accepted rules from the focused calls into one candidate and
   re-answers all `check` questions. The candidate is kept only if it improves
   the check score by at least **2.0 percentage points**, or two questions out
   of 100.

Empty, invalid, or non-executable optimizer replies are recorded as skipped
rounds. The loop stops after at most five rounds, after two consecutive stale
rounds, or once the best check score reaches 99.5%. The `optimizer_called`,
`optimizer_calls`, `changed_kinds`, and `rules` columns in `history.csv` make
this process auditable.

The worst-case call budget is below the 1,500-call limit:

- baseline: 80 `learn` calls plus 100 `check` calls;
- round 1: at most 6 focused optimizer calls plus 100 `check` calls;
- each later kept round: 80 `learn` calls, at most 6 optimizer calls, and 100
  `check` calls.

Thus five rounds use at most `180 + 106 + 4 * 186 = 1,030` calls inside
`improve()`. The runner separately scores the 100 `test` questions after
`improve()`.

### Task 2: Results and analysis

#### Check score by round

```mermaid
xychart-beta
    title "Harbour check score by round"
    x-axis [R0, R1, R2]
    y-axis "Check score (%)" 0 --> 100
    line [55.0, 87.0, 100.0]
```

| Round | Stage | Learn score used | Candidate check | Best check | Kept | Optimizer calls | Changed kinds |
|---:|---|---:|---:|---:|:---:|---:|---|
| 0 | Baseline | 57.5% | 55.0% | 55.0% | Yes | 0 | None |
| 1 | Optimize | 57.5% | 87.0% | 87.0% | Yes | 2 | `change`, `growth` |
| 2 | Optimize | 81.25% | 100.0% | 100.0% | Yes | 2 | `share` |

**Test score on `test.json`:** **99/100 (99.0%)**.

The history shows that the creative optimizer contributed directly to the
result. In round 1 it wrote rules for `change` and `growth`, raising check
accuracy by 32 percentage points. In round 2 it wrote the `share` rule and
raised check accuracy to 100%. The run used 464 calls: 180 for baseline, 102
for round 1, and 182 for round 2 after re-scoring the retained instructions on
`learn`.

#### Final learned instructions

The final `best_instructions.txt` contains these three rules written by the
optimizer:

```text
- change: For “change in [item] from [earlier year] to [later year]” questions,
  report the signed percentage change relative to the earlier/base year:
  (later value − earlier value) ÷ earlier value × 100, not the absolute amount
  difference.
- growth: For multi-year growth questions, report the compound annual growth
  rate—(ending value ÷ base value)^(1 / number of years) − 1, preserving sign—
  rather than the cumulative percentage change over the whole interval.
- share: For a share-change question, compute the component share in each period
  as numerator divided by the stated total, then report the signed change as the
  later period's share minus the earlier period's share in percentage points;
  do not report the relative percentage change in the share.
```

The other three kinds retain the statement that no desk-specific rule has yet
been learned, because the baseline already answered them correctly. Their
natural interpretations therefore remain active: `by how much` returns the
absolute amount change, `average` returns the arithmetic mean of the requested
values, and `ratio` divides the first named item by the second.

The learned `change`, `growth`, and `share` rules match the public desk:
signed percentage change, CAGR, and percentage-point share change respectively.
No rounding rule was added, and every formula is evaluated exactly with
`calc()` without intermediate rounding. No learned formula was observed to be
slightly wrong: all 20 `growth` and all 20 `share` test questions were correct,
and 24 of 25 `change` questions were correct.

#### One remaining mistake on `test.json`

`results.csv` contains one incorrect row, T098:

> What was the change in Balance of unrecognized tax benefits as of December 31,
> from 2018 to 2019?

The table reports `$2,495` for 2019 and `$1,226` for 2018. The desk answer is
`103.5073`, matching `(2495 - 1226) / 1226 * 100`. The analyst's stored
`model_answer` is empty rather than a different number. Thus the failure is not
caused by the learned `change` rule or by arithmetic: on this single question,
the model reply did not yield a parseable formula or fallback number, so
`answer()` returned `None`. The raw model reply is not stored in `results.csv`,
so the exact malformed response cannot be inspected after the run.

### Task 3: Reflection on human-AI collaboration

An ideal human-AI partnership treats AI as a capable collaborator under human
responsibility, not as an oracle that replaces judgment. The human should define
the objective, disclose relevant constraints, inspect the evidence, and remain
accountable for the final decision. The AI can search a wider space of
explanations, perform repetitive analysis, and expose inconsistencies that the
human might overlook. The collaboration works best when each contribution is
visible: the AI states assumptions and uncertainty, the human challenges weak
reasoning, and both can trace conclusions back to evidence.

Balancing reliance with independent thinking requires deliberate friction. It is
useful to ask the AI for alternatives, counterarguments, and the conditions under
which its answer would fail rather than accepting the first fluent response. I
should attempt a small part of the reasoning myself, compare my conclusion with
the model's, and use disagreement as a signal to investigate rather than as a
reason to defer automatically. Routine tasks can be delegated more freely when
they are easy to verify, while consequential judgments should preserve explicit
human review.

AI expands human potential when it increases agency instead of quietly replacing
it. This means keeping decisions contestable, avoiding hidden automation, and
making it easy to stop, correct, or reverse an AI action. It also means measuring
success by whether people become more capable: do they understand the problem
better, notice assumptions sooner, and handle a wider range of work with the
same responsibility? Freedom is weakened if systems create dependence without
transparency, so users need meaningful choices, explanations, and exit paths.

Building agents has helped me practice a better division between intention and
execution. I must specify what success means, anticipate failure modes, inspect
intermediate evidence, and decide when automation should stop. The process
strengthens judgment because a vague instruction produces visibly weak results,
while a careless acceptance rule can make an apparently intelligent system
overfit or drift. The broader lesson is to use AI as a mirror for my own
reasoning: define values explicitly, test claims against evidence, preserve
responsibility, and let the tool expand disciplined human agency rather than
replace it.
