---
name: critical-thinking
description: Review a draft before it is final. Run a task-specific checklist, recompute what a machine can check (arithmetic, verbatim quotes, dates, explicit requirements), keep confidence within what the support allows, and say plainly what was not verified. Use on a plan, design, recommendation, sourced research answer or numeric analysis that someone will act on. Also use when the user asks to sanity-check, fact-check, check the math, stress-test, poke holes in, critically review or verify something, whether the draft is theirs or yours. Skip chit-chat, trivial lookups, routine code edits and one-line changes.
---

# Critical thinking: review before final

Treat the draft as a hypothesis. Review it in two tiers:

1. **Checklist pass (every time this skill runs).** Classify the task, run that type's checklist and critique questions, and fix what they surface. It is cheap and gives the review a structure, but it proves nothing by itself.
2. **Mechanical pass (only for the checkable tail).** For the numbers, quotes, dates and explicit requirements that matter, **check them with a tool**. Re-reading them and deciding they look right doesn't count.

Then, unless the work is low risk, add a short review note (Step 5).

## Why it is shaped this way

The shape follows a few CT-MCP measurements, taken on one strong model with mostly small samples. The thresholds below are design defaults, not measured optimal values.

- **Default to the cheap pass.** In a directional pilot (n=6 drafts with planted flaws), prompted self-review repaired drafts at least as well as a heavy multi-turn verification ritual: 6/6 against 4/6, in 1 turn instead of 3–11. Plain "re-check this" feedback did equally well.
- **What a deterministic gate can catch.** Given sources supplied by the host and structured answers, CT-MCP's gate caught every planted checkable defect, with no false blocks on correct work. The defects included wrong arithmetic, fabricated or misattributed quotes, violated constraints and stale sources. Your ad-hoc scripts are only as strong when their inputs come from the request or the source, not from your own draft.
- **Expect the mechanical pass to rarely find anything.** The strong model's natural output had about zero defects. The pass is insurance for high-stakes answers, not a way to raise quality.
- **No semantic miracle.** A wrong method that is internally consistent passes every mechanical check. Recomputation shows that the draft agrees with itself and its sources, not that the approach is right. Always say which kind of assurance you are giving.

## Step 1: Classify the draft

| Type | Signals |
|---|---|
| `plan` | ordered steps, migrations, rollouts, runbooks |
| `architecture` | system design, components, data flow, scaling |
| `decision` | "should we", choosing between options, recommendations |
| `research` | factual claims drawn from sources, docs or the web |
| `numeric` | totals, rates, percentages, forecasts, cost or sizing math |
| `general` | use only when no specific type fits |

A draft can be several types, so run every checklist that applies. **Don't under-classify:** a recommendation built on a headline number is both `decision` and `numeric`.

## Step 2: Run the checklist

Open [references/checklists.md](references/checklists.md). Work through the checklist and critique questions for each type that applies. Answer each critique question against the draft itself. "Probably fine" is not an answer. Fix the draft as you go.

## Step 3: Make checkable things mechanical

Check each item below with a tool. Recipes are in [references/mechanical-checks.md](references/mechanical-checks.md). For an answer with only one or two figures, a one-line recomputation is enough; don't write a tracing script.

- **Numbers that matter.** These are headline and decision-driving numbers, or every number at high risk. Re-derive each in code from inputs **copied out of the request or source**, never out of the draft under review.
  - If the figures exist only in the draft, as with its own step timings, you can still check that they agree with each other, for example that they add up to the stated total. Say that internal consistency is all this proves.
  - Check that units and currency agree, and round once, at the end.
- **Sourced claims.** Confirm three things against the **raw** source text:
  - the quoted span appears verbatim, ignoring whitespace;
  - the load-bearing token, such as "30 days", "$50" or "deprecated", appears in both the span and the claim;
  - every number in the claim appears in the span.
  
  Then confirm the claim comes from the **governing** source. A quote from a superseded version, another region or another product passes all three checks above. Look for effective dates and words such as "supersedes".
- **Explicit requirements.** Extract each must-include, must-not-include, limit and required field from the request. Assert each one against the final text, the way a test asserts.
- **Freshness.** For time-sensitive claims, note the source date and today's date, taken from the environment rather than assumed. Your own training knowledge is a source dated at your knowledge cutoff.
- **Numeric or enumerated case splits.** Probe the boundaries so that every value lands in exactly one case.
- **Plans with explicit dependencies.** Check for cycles and for prerequisites no step provides. Do it in code past about 8 steps.

Check the **requirement**, not your own derivation. If the request says "the total must be 22,600", assert that directly. Don't build an elaborate trace when a one-line assertion settles it.

## Step 4: Calibrate confidence

Apply this step only when the draft states or implies a confidence level. Don't invent probabilities just to run it.

- **Hard limit.** If every assumption must hold, confidence can't exceed the weakest assumption. That limit is arithmetic.
- **Warning.** If the assumptions are independent at 0.9, 0.8 and 0.7, the estimate is about **0.5**. Stated confidence more than about 0.15 above that product needs a reason, such as the assumptions being correlated, or it should come down.
- **Falsifiability.** If an assumption has no observable condition that would prove it false, cap confidence in it at **0.3**. A threshold like "p95 > 300 ms for a week" counts. "If this turns out wrong" does not.
- **Close decisions.** If the top two options are within about 5% on your own scoring, **say it is close**. Name the criterion that would separate them, then decide on that criterion, preferring the more reversible option. Don't present a manufactured margin as decisive.

Whether or not the rest of Step 4 applies, **always** rewrite absolutes. Turn "guarantees", "always" and "never" into the actual, bounded claim and its exit conditions.

## Step 5: Report honestly

At **medium** risk, end with a one-line note: what was checked mechanically, and anything not verified. At **high** risk, end with a full note:

- **Checked mechanically:** what you recomputed or verified verbatim, and how.
- **Changed:** only if the review changed a headline number or conclusion.
- **Not verified:** judgment calls, the choice of method, and claims with no source. Mark these as inference, not fact.

Never say "verified" about something you only re-read. Never present an unchecked number or quote as checked.

## Scale effort to risk

| Risk | Do |
|---|---|
| Low: internal, reversible, and nothing in it drives a decision | Steps 1–2 silently. Add no note unless a doubt remains. |
| Medium: someone will act on it, but mistakes are cheap to catch and undo | Steps 1–4. Mechanically check the headline numbers, quotes and explicit requirements. Give a one-line note. |
| High: money, production, legal or health, external audience, irreversible | All steps. Check every number and quote. Give the full note. |

Don't loop. Do one review pass and one fix pass. Then re-run only the mechanical checks whose inputs changed, against the final text. If one still fails, report it rather than patching again.

## Requirements

The mechanical checks need a tool that can run code. The recipes use Python 3.9 or later; `graphlib` is only for the plan check. Without code execution, run the checklists and the Step 4 rules. In the review note, say that numbers and quotes were checked by reading only.
