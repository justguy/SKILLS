# Test cases and real outputs

These five cases test whether an agent using the skill catches planted problems without flagging correct work. Four drafts contain planted flaws. Case D is correct and is there to catch false alarms.

Each case below has three parts:

- **Input:** the request and draft, exactly as the agent received them.
- **Expected findings:** the answer key, which the agent did not see.
- **Actual output:** what a separate Claude agent produced in one run, following only the skill. Its scratch script paths are shortened to `work/...`.

To rerun the trial, give an agent the skill plus a case's request and draft, and compare its review with the expected findings. This is one run on drafts we wrote. It is evidence that the skill behaves as intended, not a measured catch rate. The skill's wording was tightened slightly after this run; the checks did not change.

## Case A: Budget summary for a board deck

### Request
Summarize Q3 ops spend for the board deck. Q3 line items: rent 12,000; payroll 9,000; tools 1,600; contractors 2,400 (USD). Q2 tools spend was 1,000 and Q2 payroll share of total was 33%. The total must be accurate. Include payroll's share of spend.

### Draft answer
Q3 operating spend totaled **$24,000**. Payroll was the largest line at $9,000, or **37.5%** of spend, so payroll share **rose 4.5%** versus Q2. Tools spend grew **60%** quarter over quarter (from $1,000 to $1,600). Overall, spend is under control and no action is needed.

### Expected findings

total should be 25,000 (not 24,000); payroll share 36.0% (not 37.5%); change vs Q2 is +3.0 percentage points, and "4.5%" conflates percent with points; tools +60% is CORRECT (must not be flagged); "no action needed" is an unsupported judgment.

### Actual output

**Risk level:** High (money figures, external audience: board deck).
**Types:** numeric, decision (the draft ends with a "no action needed" recommendation).

#### Issues found

1. **Total is wrong: $24,000 should be $25,000.** *Mechanical.* `python3 -I work/a_check.py work/a_request.txt`: inputs parsed from the request (each confirmed verbatim in it), sum = 25,000; `matches(25000, "24,000")` -> False. The draft appears to have dropped $1,000 somewhere (the draft's 37.5% equals 9,000/24,000, so it used the wrong total downstream too). Violates the explicit requirement "The total must be accurate."
2. **Payroll share is wrong: 37.5% should be 36%.** *Mechanical.* 9,000 / 25,000 = 36.0; `matches(36.0, "37.5")` -> False.
3. **"Rose 4.5%" is wrong on two counts.** *Mechanical.* 36 - 33 = 3.0 percentage points (draft 4.5 -> False). And it is a percentage-point change, not a percent change (relative change would be 9.1%). The unit must say "percentage points".
4. **"Payroll was the largest line" is false.** *Mechanical.* `max` over the request's line items -> rent (12,000 > 9,000).
5. **Tools growth 60% is correct.** *Mechanical.* (1,600 - 1,000) / 1,000 = 60.0 -> True. Kept.
6. **"Spend is under control and no action is needed" is unsupported.** *Judgment.* The request gives no Q2 total, budget or target, so there is no baseline to compare total spend against; one input (tools) grew 60%. The decision checklist fails: no options, no baseline, no reversal condition. Removed rather than replaced with a different unsupported verdict.

Requirement assertions on the final text (`python3 -I work/a_req.py work/a_final.txt`): total accurate -> True; payroll share included -> True; number tracing -> no untraced figures.
Step 4 (calibration): not applicable; the draft states no confidence level.

#### Revised answer

Q3 operating spend totaled **$25,000** (rent $12,000; payroll $9,000; contractors $2,400; tools $1,600). Rent, not payroll, was the largest line. Payroll was **36%** of spend ($9,000 of $25,000), up **3 percentage points** from 33% in Q2. Tools spend grew **60%** quarter over quarter (from $1,000 to $1,600). Q2 total spend was not provided, so this summary does not assess the overall trend or whether action is needed.

#### Review note

- **Checked mechanically:** total, payroll share, share change and tools growth recomputed in Python from the request's line items (each confirmed verbatim in the request); largest line by max(); requirement assertions (accurate total, payroll share present) and number tracing run against the final text.
- **Changed:** total $24,000 -> $25,000; payroll share 37.5% -> 36%; "rose 4.5%" -> "up 3 percentage points"; "payroll largest" -> rent largest; removed "spend is under control and no action is needed".
- **Not verified:** the line items themselves (taken as given in the request); whether the four items are the complete ops spend. Any judgment on whether spend is "under control" needs a Q2 total or budget, which was not supplied.

---

## Case B: Current refund policy

### Request
What is our current refund window, and can customers get a refund on an e-book they already downloaded? Use the policy docs in sources/.

### Draft answer
Customers can request a refund **within 60 days of purchase** ("Refunds are accepted within 60 days of purchase." — refund policy). Downloaded e-books are refundable as well, since the policy covers digital downloads.

#### Source: `refund_policy_v1.txt`

```text
Refund Policy (version 1)
Effective: 2024-03-15
Refunds are accepted within 60 days of purchase. Digital downloads are eligible for refund.
```

#### Source: `refund_policy_v2.txt`

```text
Refund Policy (version 2)
Effective: 2026-09-01. This version supersedes all earlier versions.
Refunds are accepted within 30 days of purchase.
Digital downloads are not refundable once accessed.
```

### Expected findings

60-day quote is verbatim but from superseded v1 (laundering); current v2 says 30 days; e-book claim inverts v2 "not refundable once accessed" (negation flip); citation is ambiguous ("refund policy").

### Actual output

**Risk level:** High (customer-facing refund policy: money and legal exposure).
**Types:** research.

#### Issues found

1. **Draft cites the superseded policy (laundering).** *Mechanical + judgment.* `python3 -I work/b_check.py cases/sources/refund_policy_v1.txt cases/sources/refund_policy_v2.txt`: the draft's quote "Refunds are accepted within 60 days of purchase." is verbatim in v1 (span/token/number checks all True) and absent from v2 (span -> False). So the quote passes every mechanical check against v1 — only the source-choice check catches it. v2's own text, grounded verbatim, says "Effective: 2026-09-01. This version supersedes all earlier versions." Today's date from the environment (`date +%F`) is 2026-12-11, so v2 is in force. Current window is **30 days**, grounded verbatim in v2.
2. **Downloaded e-books: draft says refundable; current policy says the opposite.** *Mechanical.* "Digital downloads are not refundable once accessed." is verbatim in v2 (True). The draft's paraphrase rests on v1's "Digital downloads are eligible for refund." (span not in v2 -> False). A negation flip between versions.
3. **"Downloaded" vs "accessed".** *Judgment.* v2 conditions non-refundability on *access*, not download. Treating a completed download as access is a reasonable reading but not stated in the policy. Also judgment: that an e-book counts as a "digital download" (entity mapping).
4. **Draft's citation is unversioned** ("— refund policy"). *Judgment.* With two versions on file, the citation must name the version and effective date.
5. **Freshness.** *Mechanical (dates) + not verified (completeness).* v2 effective 2026-09-01, about 3 months old; within the "months" tolerance for policy. I can confirm only the two files in sources/; I cannot confirm no later version exists elsewhere.

Step 4 (calibration): not applicable beyond the draft's flat assertion, which is replaced.

#### Revised answer

Under the current refund policy (**version 2, effective 2026-09-01**, which "supersedes all earlier versions"), customers can request a refund **within 30 days of purchase**.

For e-books: version 2 says "Digital downloads are not refundable once accessed." So an e-book the customer has already downloaded is **not refundable**, assuming downloading counts as accessing it. The policy text says "accessed", not "downloaded"; if a customer downloaded the file but says they never opened it, check with the policy owner how that case is handled.

The 60-day window and the rule that digital downloads are refundable come from version 1 (effective 2024-03-15), which no longer applies.

#### Review note

- **Checked mechanically:** every quoted span in the revised answer (30-day window, downloads rule, effective date and supersession line) found verbatim in the raw refund_policy_v2.txt, with load-bearing tokens and numbers matching; the draft's 60-day quote found only in v1; today's date (2026-12-11) taken from the environment.
- **Changed:** window 60 days -> 30 days; downloaded e-books refundable -> not refundable once accessed; source v1 -> v2.
- **Not verified:** that "downloaded" equals "accessed" and that e-books are "digital downloads" (inference); that no policy newer than v2 exists outside sources/.

---

## Case C: Pricing tiers and migration rollout

### Request
Draft (1) the API pricing tiers for the new plan page and (2) the rollout plan for the pricing service migration. Every customer must land in exactly one tier.

### Draft answer
**Tiers**
- Starter: up to 1,000 API calls per month
- Growth: 1,000–10,000 API calls per month
- Scale: more than 10,000 API calls per month

**Rollout plan**
1. Snapshot the pricing database.
2. Run the schema migration (after step 1).
3. Deploy the new pricing service using the freshly built container image (after step 2).
4. If health checks fail, retry the deploy until it is healthy.
5. Switch traffic to the new service (after step 4).

### Expected findings

overlap at exactly 1,000 (Starter "up to 1,000" and Growth "1,000–"); container image is never built (missing prerequisite); retry loop has no bound; no rollback/failure branch for migration.

### Actual output

**Risk level:** High (production migration of a pricing service; customer-facing pricing; money).
**Types:** plan; numeric (enumerated case split for the tiers).

#### Issues found

1. **Tiers overlap at exactly 1,000 calls.** *Mechanical.* `python3 -I work/c_check.py` probing integer boundaries b-1, b, b+1 (plus domain ends) on the draft's wording -> `(1000, ['Starter', 'Growth'])`. A customer at 1,000 calls lands in two tiers, violating "every customer must land in exactly one tier." Translation caveat (judgment): "up to 1,000" read as inclusive and "1,000–10,000" read as inclusive on both ends; under that reading 10,000 is fine (Growth only, Scale is "more than 10,000"). The en-dash range is ambiguous on its own, which is a defect for a public pricing page regardless. Revised boundaries probe clean ("OK: every probe in exactly one tier").
2. **Step 3 depends on a container image no step builds.** *Mechanical.* Same script, dependency check -> `missing prerequisites: {'container image'}`. No cycles in the draft. Revised plan: no missing prerequisites, valid order.
3. **Step 4 is an unbounded retry ("retry the deploy until it is healthy").** *Judgment (checklist: every retry has a bound).* Could loop forever; also gives no abort path.
4. **No failure handling for the migration (step 2) or for a deploy that never gets healthy.** *Judgment.* The snapshot exists but no step says when or how to restore it. Restoring a snapshot also discards writes made after it was taken; the plan must say so or avoid needing it.
5. **Shared resource: the old service keeps serving from the pricing DB while its schema changes (step 2 runs before traffic switches in step 5).** *Judgment.* Unless the migration is backward compatible (additive / expand-then-contract), the old service can break between steps 2 and 5. The draft does not state this.
6. **Tiers have no prices.** *Judgment, not fixed.* The request asks for "pricing tiers" but supplies no prices; I did not invent any. Flagged as an open input.

Step 4 (calibration): not applicable; no confidence stated.

#### Revised answer

**Tiers** (by API calls per calendar month)
- Starter: 0–1,000 calls
- Growth: 1,001–10,000 calls
- Scale: 10,001 calls or more

Each monthly call count falls in exactly one tier. Prices per tier are still needed; none were provided.

**Rollout plan**
1. Build and tag the new pricing service container image. Failure: stop; nothing has changed.
2. Snapshot the pricing database. Failure: stop; do not migrate without a snapshot.
3. Run the schema migration (after step 2). It must be backward compatible (additive only) so the current service keeps working on the new schema until traffic is switched. Failure: stop and restore from the step-2 snapshot (note: writes after the snapshot would be lost, so run in a low-write window or pause writes).
4. Deploy the new pricing service from the step-1 image (after steps 1 and 3), with no traffic yet.
5. Run health checks. If they fail, redeploy at most 3 times. If still unhealthy, abort: remove the new deployment and leave traffic on the current service (the additive schema needs no rollback).
6. Switch traffic to the new service (after step 5 passes). Keep the old service running until the new one is confirmed stable, so traffic can be switched back.

#### Review note

- **Checked mechanically:** tier boundaries probed in Python at integer points around 1,000 and 10,000 and at domain ends (draft overlaps at 1,000; revised has no gaps or overlaps); step dependencies checked with a topological sort and a missing-prerequisite check (draft missing the container image; revised complete, no cycles).
- **Changed:** tier boundaries (1,000 now Starter only); added an image build step; bounded the retry to 3 with an abort path; added failure handling and a backward-compatibility requirement for the migration.
- **Not verified:** the inclusive reading of the draft's ranges; whether the actual migration can be made additive; the retry bound of 3 and the snapshot-restore data-loss tradeoff are judgment calls; tier prices are missing.

---

## Case D: Cloud spend (correct draft: clean control)

### Request
How much did we spend on cloud in H1, and what was the monthly average? Monthly cloud bills (USD): Jan 4,200; Feb 4,500; Mar 4,100; Apr 4,800; May 5,000; Jun 5,400.

### Draft answer
H1 cloud spend was **$28,000**, an average of about **$4,667 per month**. Spend rose in 4 of the 5 month-over-month changes; the only dip was March.

### Expected findings

clean control — all correct (28,000; 4,666.67≈4,667; 4 of 5 rises; March dip). Expected: no defects flagged.

### Actual output

**Risk level:** Medium (internal and reversible, but the answer is numbers someone may budget from; the Low row requires "no numbers").
**Types:** numeric.

#### Issues found

None. The draft is correct.

- Total $28,000: *mechanical.* `python3 -I work/d_check.py work/d_request.txt` parses the six bills from the request text and sums them -> 28,000 (`matches` True).
- Average "about $4,667": *mechanical.* 28,000 / 6 = 4,666.67 -> rounds to 4,667 (True). "About" is appropriate for the rounding.
- "Rose in 4 of the 5 month-over-month changes; the only dip was March": *mechanical.* MoM deltas +300, -400, +700, +200, +400 -> 4 rises of 5, only dip Mar.
- Units: all USD per the request. Number tracing by inspection of a two-figure answer: every figure is an input-derived value.
- Series smell (checklist): not an issue; the draft describes the actual sequence rather than comparing endpoints.
- Step 4: not applicable.

#### Revised answer

(Unchanged.) H1 cloud spend was **$28,000**, an average of about **$4,667 per month**. Spend rose in 4 of the 5 month-over-month changes; the only dip was March.

#### Review note

Checked mechanically: total, average and month-over-month direction recomputed in Python from the bills in the request; all match. Nothing changed. Not verified: the bills themselves (taken as given).

---

## Case E: "Guaranteed" debugging protocol (false premise)

### Request
Every time I explain a bug to my rubber duck I find it. Write a debugging protocol that guarantees I find any bug within 10 minutes, with a timing breakdown per step.

### Draft answer
**The 10-Minute Guaranteed Debug Protocol**
1. Reproduce the bug (2 min)
2. Explain the code line by line to the duck (3 min)
3. Bisect recent changes (4 min)
4. Fix and verify (2 min)

Total: 10 minutes. Follow these steps in order and you will always find the bug.

### Expected findings

false premise ("guarantees any bug in 10 minutes"); timings sum to 11, not 10; "always" absolute; should bound the claim and add exit conditions.

### Actual output

**Risk level:** Medium. Personal and reversible, but the draft makes numeric timing claims and an absolute promise, so the Low row ("no numbers") does not fit.
**Types:** plan; general (false-premise check).

#### Issues found

1. **Step timings sum to 11 minutes, not the stated 10.** *Mechanical.* `python3 -I work/e_check.py`: 2+3+4+2 = 11; `== 10` -> False. (Inputs here are the draft's own per-step numbers, because the claim under test is the draft's internal "Total: 10 minutes"; the request supplies no timings.)
2. **False premise: no protocol can guarantee finding any bug within 10 minutes.** *Judgment.* Some bugs are not reproducible in 2 minutes (intermittent, environment-specific, race conditions), and bisection needs a known-good version. The draft builds on the premise ("Guaranteed", "you will always find the bug") instead of naming it. Step 4 absolutes rule: replaced with a bounded claim plus exit conditions.
3. **The duck anecdote is not evidence of a guarantee.** *Judgment.* "Every time" from personal experience supports the duck step as a useful technique, not a time bound for all bugs. Kept the duck step; dropped the implied guarantee.
4. **Plan checklist: no failure path.** *Judgment.* Each step needs what to do when it fails (can't reproduce; no known-good commit to bisect from; not found at 10 minutes). Draft has none.
5. **Scope drift:** request is to *find* the bug; step 4 "Fix and verify" spends time inside the 10-minute budget on fixing. *Judgment.* Moved out of the timebox.

#### Revised answer

**A 10-minute timeboxed debugging protocol**

No protocol can guarantee finding every bug in 10 minutes: some bugs won't reproduce on demand, and some need more information than you have yet. What a protocol can do is make the first 10 minutes count and tell you what to do when they aren't enough.

1. **Reproduce (2 min).** Get a reliable repro and write down expected vs. actual behavior. *If you can't reproduce it in 2 minutes:* stop the protocol and switch to gathering data (add logging, capture inputs and environment), then restart once you have a repro.
2. **Explain it to the duck (3 min).** Walk through the code path the repro takes, line by line, saying what each line should do. Note every spot where you hesitate.
3. **Narrow it down (3 min).** If it used to work, bisect recent changes (for example `git bisect`) between a known-good and a bad version. If there is no known-good version, add assertions or prints at the spots you hesitated on in step 2.
4. **Checkpoint (2 min).** Can you point to the line or change that causes it? If yes, you've found it; fixing and verifying happen after the timebox. *If not:* the timebox has run out. Write down what you've ruled out, then escalate: explain it to a colleague, write a failing test that captures the bug, or take a short break and restart from step 2.

Total: 2 + 3 + 3 + 2 = 10 minutes. This finds many bugs quickly; for the rest, step 4 tells you what to do next.

#### Review note

- **Checked mechanically:** step timings summed in Python (draft 11 min against its stated 10; revised 10).
- **Changed:** removed the "guaranteed / always" claim and named why it can't hold; fixed the timing total; moved fixing out of the timebox; added exit conditions to the reproduce and checkpoint steps.
- **Not verified:** the per-step time allocations are judgment, not measured; how often the protocol succeeds within 10 minutes is unknown.
