# Checklists and critique questions by task type

Use every section that applies to the draft. The checklist items are pass/fail statements about the draft. The critique questions should get a concrete answer, pointing to a specific line or step.

## plan

**Checklist**
- Every step lists its prerequisites before it. No step depends on something that never appears.
- No two steps depend on each other in a cycle.
- Each step says how it can fail and what happens then: abort, retry, roll back or compensate.
- Every retry or loop has an explicit bound, such as a maximum number of attempts.
- Steps that share a resource are ordered or guarded, not left to contend implicitly.
- The final step actually produces the requested outcome.

**Critique questions**
- Which step is most likely to fail, and does the plan say what happens when it does?
- Is a prerequisite assumed but never set up by an earlier step?
- Does any loop or retry lack a termination bound?
- If two steps run out of order, does anything break?

## architecture

**Checklist**
- The main failure modes are named, with how each is detected and recovered.
- Behavior under load is stated: what degrades first, and at what limit.
- Concurrent access to shared state is addressed: check-then-act, read-modify-write, ordering.
- Durability is covered: what is lost on a crash, and what can be recovered.
- External dependencies have defined behavior when they are slow or down.
- The design solves the stated requirement, not an easier neighboring one.

**Critique questions**
- What happens to in-flight work when a node crashes mid-operation?
- Where does the design fall over first if traffic grows 10x?
- Can two concurrent requests corrupt shared state, and what prevents it?
- Which single dependency takes the whole system down if it fails?

**Concurrency smells to scan for:** check-then-act without a lock or conditional write. Retries without idempotency keys. Read-modify-write that can lose updates. Dual writes to two stores with no outbox or transaction. Locks taken in inconsistent order, which risks deadlock.

## decision

**Checklist**
- The viable options are listed explicitly, not only the favored one.
- The status quo, or doing nothing, is included as a baseline, or the draft says why it doesn't apply.
- No recommended option is worse than another on every dimension that matters.
- The scoring dimensions, such as cost, risk, reversibility and time, are stated, not implied.
- The condition under which the decision should be reversed is named.
- The recommendation follows from the comparison rather than coming before it.

**Critique questions**
- Is the recommended option actually better than the status quo, or just different?
- Is any option worse on every axis, and therefore safe to drop?
- What would have to be true for the opposite choice to win?
- What signal, observed later, would show that this decision was wrong?

## research

**Checklist**
- Every factual claim names the source it rests on.
- Each claim is backed by an actual span of that source, not a paraphrase that drifts.
- Time-sensitive claims state the source's date and whether it is still current.
- No claim generalizes beyond what its source actually says.
- Numbers, dates, names and status words are carried over verbatim, not approximated.
- Claims with no supporting source are marked as inference, not stated as fact.

**Critique questions**
- Which claim has the weakest source, and would it survive a verbatim check?
- Does any "current" claim rest on a source that may now be stale?
- Does any sentence assert more than its cited source supports?
- Are any numbers or dates reconstructed from memory rather than quoted?

**Laundering check:** a quote can be verbatim and still be from the wrong source. That happens when a distractor document says something similar to the controlling one, such as an old policy, a different product or another region. Confirm that the cited source is the one that governs the claim.

## numeric

**Checklist**
- Every number in the answer is recomputed from its stated inputs, not asserted.
- Each derived number traces to specific inputs and one named operation: sum, difference, product, ratio, mean or percent change.
- Units and currency are consistent across every figure and its inputs.
- Intermediate results are shown, so the final number can be checked.
- Rounding happens once, at the end, not compounded along the way.
- No figure appears in the answer that was never declared or derived.

**Critique questions**
- Can you re-derive the headline number right now from the listed inputs?
- Is every unit and currency the same across the inputs and the result?
- Is there a number in the prose that doesn't trace to an input?
- Does every percentage or growth figure reconcile with its operands?

**Series smell:** when a claim describes a trend ("stable", "improving", "no regression"), look at the actual sequence. A slow, steady drift is easy to call "stable" if you compare only the endpoints.

## general

**Checklist**
- The answer addresses the actual request, including every part of it.
- Load-bearing claims are backed by evidence or marked as assumptions.
- Every specific number, date or quantity can be checked against its source.
- Stated confidence matches the strength of the support.
- Known limitations and failure cases are surfaced, not hidden.
- Nothing the request requires is silently dropped.

**Critique questions**
- Which part of the request does the draft cover least well?
- What is the strongest objection a careful reviewer would raise?
- Does any confident statement rest on an unstated assumption?
- If this had to be correct, what would you check first?

**False-premise check:** if the request assumes something false or impossible, such as "a protocol that guarantees X" or "exactly how many Y ensures Z", don't build a confident answer on top of it. Keep the useful structure, name the broken premise, and answer the bounded version, with its exit conditions.
