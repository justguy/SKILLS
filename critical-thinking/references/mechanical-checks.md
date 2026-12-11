# Mechanical checks

The checks in sections 1–7 come back pass or fail. Each may **fail** a draft only on something you can't argue with: a substring that isn't there, a number that doesn't reconcile, a requirement the text breaks, or a cycle in stated dependencies. Section 8 covers advisory calculators. Those run on numbers you assigned yourself, so they produce **warnings**, never proof.

Prefer short throwaway code over mental arithmetic and eyeballing. Use Python with `python3 -I`, or `node -e`, plus search tools. Write the text you are checking, whether the final answer or the raw source, to a scratch file first, then pass the path as an argument.

**Where inputs come from decides what a check proves.** Copy every input value out of the request or the source, and confirm it with the section 3 check. Never take an input from the draft under review. A recomputation against values retyped from the draft only shows that the draft agrees with itself. If the figures exist only in the draft, as with its own step timings, you can still check internal consistency, but report it as only that.

## 1. Arithmetic recomputation

Re-derive each number that matters from its inputs. Compare it at the precision the claim shows, so that a correctly rounded "39.8" matches 39.823 while 22,500 does not match 22,600.

```python
def matches(derived, claimed):  # claimed: the figure exactly as written, e.g. "39.8" or "22,600"
    d = len(claimed.split(".")[1]) if "." in claimed else 0
    return abs(derived - float(claimed.replace(",", ""))) <= 0.5 * 10 ** -d + 1e-9

inputs = {"rent": 12000, "payroll": 9000, "tools": 1600}  # copied from the request or source
total = sum(inputs.values())
print("total", matches(total, "22,600"))
print("payroll share %", matches(inputs["payroll"] / total * 100, "39.8"))
```

Watch for these common errors:

- Compound versus simple growth: use `p * (1 + r) ** n`, not `p * (1 + r * n)`.
- Weighted versus unweighted means.
- Percent versus percentage points.
- Percent change is `(new - old) / old`, not `/ new`.
- Mixed scales or units, such as k versus M, monthly versus annual, or USD versus EUR.
- Rounding mid-chain and then carrying the rounded value forward.

## 2. Number tracing

Check that every figure in the final text is an input or a derived value. Anything left over is untraced: derive it, cite it or remove it.

```python
import re, sys
text = open(sys.argv[1]).read()            # the final answer, saved to a scratch file
known = [12000, 9000, 1600, 22600, 39.8]   # inputs + derived values
raw = re.findall(r"(?<![\w.])\d[\d,]*(?:\.\d+)?", text)
vals = {float(r.rstrip(",").replace(",", "")) for r in raw}
print(sorted(v for v in vals if not any(abs(v - k) <= 1e-9 + 5e-4 * abs(k) for k in known)))
# Review leftovers by hand: years, dates and list numbers are expected. Expand 1.2k / 3M first.
```

## 3. Quote grounding

For each claim that rests on a source, check it against the **raw** source text. That means a file you read, `curl` output or grep results. A summarizing fetch tool returns a paraphrase, so a match against its output proves nothing. If you can't get the raw text, label the claim unverified.

```python
import re, sys
norm = lambda s: " ".join(s.split())  # split() also handles non-breaking spaces and line breaks
nums = lambda s: set(re.findall(r"\d+(?:[.,]\d+)*", s))
src = norm(open(sys.argv[1]).read())       # the raw source, saved to a scratch file
claim = "Refunds are accepted within 30 days."
span, token = "Refunds are accepted within 30 days of purchase", "30 days"
print("span in source:", norm(span) in src)
print("token in span and claim:", token in span and token in claim)
print("claim numbers all in span:", nums(claim) <= nums(span))
```

Then compare by eye what code can't catch:

- **Negation:** "not refundable" versus "refundable".
- **Units:** "business days" versus "days".
- **Entities:** the wrong product, region or plan.
- **Source choice:** the quote can be verbatim and still come from a similar-looking distractor, such as an old version, another region or another product. Confirm that the cited source is the one that governs the claim.

A claim with no verifiable span gets one of two labels: "inference" or "unverified".

## 4. Explicit requirements

Turn the request into predicates and assert each against the final text or the structured answer.

| Request says | Assertion |
|---|---|
| "must mention the unsubscribe link" | `"unsubscribe" in answer.lower()` |
| "don't promise guaranteed returns" | `"guaranteed returns" not in answer.lower()` |
| "total must equal 22,600" | `structured["total"] == 22600` |
| "under 200 words" | `len(answer.split()) <= 200` |
| "include owner, date and risk for each item" | every item has all three fields |

Two cautions for phrase checks:

- **A hit can still be fine.** Read it in context, because "no guaranteed returns" is compliant.
- **A miss doesn't prove compliance.** Paraphrases slip through.

**Check the requirement, not the derivation.** A one-line assertion on the required value beats a full trace that nobody asked for.

## 5. Freshness

For each time-sensitive claim, such as prices, versions, policies, "latest", "currently" or availability, record the source date and today's date from the environment. Flag the claim if its age exceeds what the domain tolerates. Rough limits:

- **Hours to days:** prices, incidents, news.
- **Months:** APIs and versions.
- **Years:** stable reference material.

Your training knowledge counts as a source dated at your knowledge cutoff. If you can't date a source, say so.

## 6. Numeric or enumerated case splits

Copy each condition **exactly as the text words it**, then probe every threshold, both domain ends and the midpoints between them. Each probe must land in exactly one case.

```python
cases = {  # copy each condition exactly as written; <= versus < matters
    "small": lambda x: 0 <= x < 1000,
    "mid":   lambda x: 1000 <= x < 10000,
    "large": lambda x: x >= 10000,
}
lo, hi, bounds = 0, 1e12, [1000, 10000]  # domain ends (finite stand-in for infinity) + every threshold
pts = sorted({lo, hi, *bounds})
for x in pts + [(a + b) / 2 for a, b in zip(pts, pts[1:])]:
    hits = [n for n, f in cases.items() if f(x)]
    if len(hits) != 1:
        print(f"x={x}: {'gap' if not hits else 'overlap ' + str(hits)}")
# Integer-valued variable: probe b-1, b, b+1 instead of midpoints (midpoints give false gaps).
```

If the text doesn't say whether an endpoint is included, as with "1,000–10,000", report that as a finding in its own right. Then probe both readings.

Lists of conceptual cases, such as "the three kinds of user", are a judgment call. Review them by checklist, not by code.

## 7. Plans with explicit dependencies

List each step with the steps it depends on. A topological sort fails exactly when there is a cycle. Also check that every prerequisite is produced by some step, and that steps touching the same resource are ordered.

```python
from graphlib import TopologicalSorter, CycleError
deps = {"migrate": {"backup"}, "backup": set(), "deploy": {"migrate", "build"}}
missing = {d for ds in deps.values() for d in ds} - deps.keys()
print("missing prerequisites:", missing or "none")  # "build" is never produced
try:
    print("order:", list(TopologicalSorter(deps).static_order()))
except CycleError as e:
    print("cycle:", e.args[1])
```

For arguments, don't build graphs or scores. Ask instead: "Is any conclusion supported only by another conclusion, or by nothing?"

## 8. Advisory calculators (warnings only)

These run on numbers you assigned yourself. Treat what they report as a reason to look harder, not as proof.

**Confidence**

```python
assumptions = [  # (description, confidence, has an observable falsification condition)
    ("traffic stays under 5k rps", 0.9, True),
    ("vendor SLA holds", 0.8, True),
    ("users will adopt the new flow", 0.7, False),
]
cs = [c if f else min(c, 0.3) for _, c, f in assumptions]
product = 1.0
for c in cs:
    product *= c
claimed = 0.85
print(f"hard limit (weakest required assumption): {min(cs):.2f}")  # exceeding this is an error
print(f"independent estimate: {product:.2f}; warn: {claimed - product > 0.15}")
```

**Close calls**

When options are scored numerically, the call is close if `abs(top - second) / max(abs(top), 1) < 0.05`. That ratio means something only when the scores have a true zero. On arbitrary scales, ask instead whether one plausible change to the weights flips the order. If the call is close, say so, name the criterion that separates the options, and then decide on it.

## What these checks cannot do

They show that the draft agrees with itself and with its sources. They **cannot** show that the method is the right one, that the sources are true, or that the framing fits the user's real goal. Those stay judgment calls. Label them as judgment calls in the review note.
