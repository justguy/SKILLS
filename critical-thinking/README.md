# Critical Thinking

> Treat the draft as a hypothesis. Check what a machine can check, and say plainly what nobody checked.

This skill has an AI agent review a draft before it treats the draft as final. The agent runs a checklist for the type of task. It recomputes numbers, verifies quotes against the raw source, and tests the request's explicit requirements, using code rather than re-reading. It lowers stated confidence to what the support allows. It ends with a note that separates what was checked mechanically from what is still a judgment call.

The skill is drawn from [Critical-Thinking-MCP (CT-MCP)](https://github.com/justguy/Critical-Thinking-MCP), a deterministic release gate for agent deliverables, and from what that project's experiments did and did not show. The skill needs no MCP server.

## Quick start

Copy the `critical-thinking/` folder into your agent's skills location. In Claude Code that is `~/.claude/skills/critical-thinking/` for personal use, or `<project>/.claude/skills/critical-thinking/` for one project. The skill activates on its own for plans, designs, recommendations, sourced research and numeric analysis that someone will act on. It also activates when you ask, for example:

- **Sanity-check this before I send it.**
- **Check the math in this budget summary.**
- **Fact-check this against the policy docs.**
- **Poke holes in this rollout plan.**

It stays out of chit-chat, trivial lookups and routine code edits. The effort scales with risk:

- **Low risk:** a silent checklist pass.
- **Medium risk:** headline numbers, quotes and requirements are checked by code, plus a one-line note.
- **High risk:** every number and quote is checked, plus a full note.

## How it works

```mermaid
flowchart TD
    D["📝 Draft answer"] --> C["1 · Classify<br/>plan · architecture · decision<br/>research · numeric · general"]
    C --> L["2 · Checklist pass<br/>checklist + critique questions for each type"]
    L --> Q{"Anything<br/>checkable?"}
    Q -- "yes: numbers, quotes,<br/>dates, requirements" --> M["3 · Mechanical pass<br/>check it with code, not by eye"]
    Q -- no --> K
    M --> K["4 · Calibrate<br/>confidence ≤ the weakest assumption<br/>rewrite 'always' and 'guarantees'"]
    K --> F["Fix once, then re-run only the<br/>checks whose inputs changed"]
    F --> R["5 · Report<br/>✅ checked · ✏️ changed · ❓ not verified"]
    R --> S["🚀 Final answer"]
```

How much of this runs depends on what a mistake would cost:

```mermaid
flowchart LR
    R{"What does a<br/>mistake cost?"} -->|"Low: internal, reversible"| L["Steps 1–2, silently"]
    R -->|"Medium: someone acts on it"| M["Steps 1–4 on headline numbers,<br/>quotes and requirements<br/>one-line note"]
    R -->|"High: money, production,<br/>legal, public, irreversible"| H["Every step, every number<br/>and every quote<br/>full note"]
```

## What it can catch

Each task type has its own checklist. The checks under "Any draft" apply to everything.

```mermaid
mindmap
  root((Critical thinking))
    Plan
      Missing prerequisites
      Dependency cycles
      Unbounded retries
      No failure path
    Architecture
      Unnamed failure modes
      Load limits
      Shared-state races
      Single points of failure
    Decision
      No status-quo baseline
      Dominated options
      Close calls
      No reversal condition
    Research
      Quotes not in the source
      Superseded sources
      Stale dates
      Over-generalization
    Numeric
      Totals that don't recompute
      Percent vs percentage points
      Mixed units and currencies
      Untraced numbers
    Any draft
      Missed requirements
      False premises
      Overconfidence
```

## How it mirrors human critical thinking

Nothing in this skill is new to careful people. It is the habits of good editors, accountants, fact-checkers, engineers and forecasters, written down so an agent applies them every time rather than when it happens to remember.

The core move is the one people make between a first draft and a sent message. They stop trusting the fluent first answer, and slow down to check it.

```mermaid
flowchart LR
    A["⚡ Fast thinking<br/>first draft: fluent,<br/>confident, unchecked"] -->|"pause before<br/>it ships"| B["🔍 Slow thinking<br/>checklists, recomputation,<br/>back to the source"]
    B --> C["🎯 Honest answer<br/>says what it knows<br/>and what it doesn't"]
```

| Human habit | What careful people do | Where it lives in the skill | Seen in the trial |
|---|---|---|---|
| Name the problem | A doctor picks the exam that fits the symptoms | Step 1: classify | The budget draft was both numeric and a decision |
| Use a checklist | Pilots run the pre-flight checklist on every flight, however experienced they are | Step 2: checklists | The rollout plan's "retry until healthy" had no bound |
| Imagine it failed | Run a pre-mortem: "It's six months later and this failed. Why?" | Step 2: critique questions | The rollout plan had no failure handling if the migration broke |
| Show your work | Accountants re-add the columns and tie totals back to records | Step 3: recompute numbers | $24,000 was really $25,000 |
| Go to the primary source | Fact-checkers read the original, and make sure it's the current version | Step 3: verbatim quotes and governing source | The 60-day quote came from a superseded policy |
| Check the date | Ask "is this still true?" | Step 3: freshness | Policy v2, effective 2026-09-01, replaced v1 |
| Re-read the assignment | Check the brief before handing the work in | Step 3: requirement checks | "The total must be accurate" became a test |
| Question the premise | Answer the question that should have been asked | False-premise check | "Guaranteed to find any bug in 10 minutes" |
| Proportion belief to evidence | Forecasters say "70%", not "definitely". A chain is only as strong as its weakest link. | Step 4: calibrate | "You will always find the bug" became a timebox with exit conditions |
| Spot a coin flip | When options are this close, pick the one that's easier to undo | Step 4: close calls | (not exercised in the trial) |
| Admit what you don't know | Scientists write a limitations section | Step 5: "not verified" | "Downloaded" vs "accessed" was flagged as an inference |
| Match effort to stakes | You proofread a contract harder than a text to a friend | Risk levels | The correct cloud-spend draft got a quick check and was left alone |

One human lesson carries over directly: **a tidy, consistent story can still be wrong**. A spreadsheet with every formula agreeing can still be built on the wrong formula. That is why the skill separates what was proven from what was judged.

## Real examples

The excerpts below come from an actual run. A separate Claude agent was given only this skill and five test drafts; the answer key was kept where it could not see it. Four drafts had planted flaws, and one was correct, to test for false alarms. Full outputs for all five are in [EXAMPLES.md](EXAMPLES.md).

### A quote that passes every check, from the wrong source

**Request:** What is our current refund window, and can customers get a refund on an e-book they already downloaded?

**Draft:** Customers can request a refund **within 60 days of purchase** ("Refunds are accepted within 60 days of purchase." — refund policy). Downloaded e-books are refundable as well, since the policy covers digital downloads.

The quote is verbatim, so a simple "is it in the source?" check passes. The agent's review found the deeper problem:

> the draft's quote "Refunds are accepted within 60 days of purchase." is verbatim in v1 (span/token/number checks all True) and absent from v2 (span -> False). So the quote passes every mechanical check against v1 — only the source-choice check catches it. v2's own text, grounded verbatim, says "Effective: 2026-09-01. This version supersedes all earlier versions."

**Revised answer (excerpt):** "Under the current refund policy (**version 2, effective 2026-09-01**, which "supersedes all earlier versions"), customers can request a refund **within 30 days of purchase**. … version 2 says 'Digital downloads are not refundable once accessed.' So an e-book the customer has already downloaded is **not refundable**, assuming downloading counts as accessing it."

**Review note, not verified:** "that 'downloaded' equals 'accessed' and that e-books are 'digital downloads' (inference); that no policy newer than v2 exists outside sources/."

### A board summary with one wrong total and three errors that follow from it

**Draft:** "Q3 operating spend totaled **$24,000**. Payroll was the largest line at $9,000, or **37.5%** of spend, so payroll share **rose 4.5%** versus Q2. Tools spend grew **60%** … no action is needed."

**Revised answer:** "Q3 operating spend totaled **$25,000** (rent $12,000; payroll $9,000; contractors $2,400; tools $1,600). Rent, not payroll, was the largest line. Payroll was **36%** of spend ($9,000 of $25,000), up **3 percentage points** from 33% in Q2. Tools spend grew **60%** quarter over quarter (from $1,000 to $1,600). Q2 total spend was not provided, so this summary does not assess the overall trend or whether action is needed."

The agent caught:

- the wrong total;
- the share computed from that wrong total;
- "percent" used where "percentage points" was meant;
- an unsupported "no action needed".

It also caught an error that had not been planted: rent, not payroll, is the largest line. It confirmed the one correct figure (60%) and left it alone.

### A pricing page and rollout plan

The review found three things:

- **Overlapping tiers:** a probe of the tier boundaries showed that a customer at exactly 1,000 calls fell in two tiers.
- **A missing build step:** a dependency check showed that the deploy step needs a container image no step builds.
- **No failure handling:** an unbounded "retry until healthy" loop, and no rollback path.

The revised plan adds the build step, bounds the retry at 3 with an abort path, and makes the migration backward compatible. It also flags that the request gave no prices, rather than inventing any.

### A correct draft, left alone

**Draft:** "H1 cloud spend was **$28,000**, an average of about **$4,667 per month**. Spend rose in 4 of the 5 month-over-month changes; the only dip was March."

**Review note:** "Checked mechanically: total, average and month-over-month direction recomputed in Python from the bills in the request; all match. Nothing changed."

### Trial scorecard

| Case | Planted problems | Caught | False alarms |
|---|---|---|---|
| A: budget summary | wrong total, share built on it, percent vs points, unsupported verdict | all 4, plus 1 unplanted error (largest line) | 0 (kept the correct 60%) |
| B: refund policy | quote from a superseded version, reversed meaning on downloads | both | 0 |
| C: pricing and rollout | tier overlap, missing prerequisite, unbounded retry, no rollback | all 4 | 0 |
| D: cloud spend (correct) | none | n/a | 0 |
| E: "guaranteed" debug protocol | false premise, step timings add up to 11 instead of 10 | both | 0 |

This was one run, on five drafts we wrote, by one model. It shows the skill works as intended on those cases. It does not prove a defect-catch rate. Small wording fixes were made to the skill after this run, based on problems the agent reported; the checks themselves did not change.

## What's included

- [SKILL.md](SKILL.md): the workflow, which covers classify, checklist, mechanical checks, calibrate and report, scaled to risk.
- [references/checklists.md](references/checklists.md): checklists and critique questions for plans, architecture, decisions, research, numeric work and general drafts.
- [references/mechanical-checks.md](references/mechanical-checks.md): short tested recipes for each check:
  - recomputing arithmetic at the precision the draft shows;
  - tracing every number back to an input;
  - verifying quotes against the raw source;
  - asserting the request's requirements;
  - freshness;
  - probing the boundaries of case splits;
  - checking plan dependencies;
  - advisory confidence and close-call calculators.
- [EXAMPLES.md](EXAMPLES.md): the five test cases with expected findings and the agent's full outputs, so you can rerun the trial.

## Requirements

The mechanical checks need an agent that can run code, and the recipes use Python 3.9 or later. Without code execution, the skill falls back to the checklists and confidence rules. Its review note then says that numbers and quotes were checked by reading only.

## Limits

```mermaid
flowchart LR
    subgraph P["✅ Code can prove it"]
        direction TB
        p1["The total recomputes from the inputs"]
        p2["The quote is verbatim in the source"]
        p3["The required phrase is present"]
        p4["Every value lands in exactly one tier"]
        p5["No step needs something never built"]
        p1 ~~~ p2 ~~~ p3 ~~~ p4 ~~~ p5
    end
    subgraph J["❓ Still a judgment call"]
        direction TB
        j1["The method is the right one"]
        j2["The source itself is true"]
        j3["The framing fits the real goal"]
        j4["The tradeoff weights are right"]
        j1 ~~~ j2 ~~~ j3 ~~~ j4
    end
    P ~~~ J
```

- **No semantic miracle.** A wrong method that agrees with itself passes every mechanical check. The checks show that a draft agrees with its inputs and sources. They can't show that the approach is right, that the sources are true, or that the framing fits the real goal.
- **The checks are only as good as their inputs.** Recomputation proves something only when the inputs come from the request or the source, not from the draft under review.
- **Measured basis, honestly bounded.** In CT-MCP's experiments on a strong model, a cheap self-review checklist repaired flawed drafts at least as well as a heavy verification ritual (a directional pilot, n=6). A deterministic gate caught every planted checkable defect. Natural defects were rare. The thresholds in this skill are design defaults, not measured values. See CT-MCP's `docs/PHASE4_RESULTS.md` and `docs/GAPS.md`.

## License

The skill content is available under the [MIT License](../LICENSE).
