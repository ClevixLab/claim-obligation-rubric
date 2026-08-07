# Example 1 — a sentence carrying four dimensions

**Claim sentence:**

> The weight norm sets the grokking timescale, with the onset time growing
> exponentially in the normalised norm, and this relationship holds across
> architectures.

**Source:** the worked example in the companion paper, Section 4.8.

---

## Labels

| Dim | Applies? | Why |
|---|---|---|
| D1 Effect | ☐ | No two conditions are contrasted. The sentence is about a relationship, not a manipulation contrast. |
| D2 Threshold / regime | ☐ | No boundary is located. "Grokking" names an event, not a region. |
| D3 Scaling / functional form | ☑ | "growing exponentially in the normalised norm" — a log-linear form would contradict it. |
| D4 First-passage / timing | ☑ | "onset time" is an event time being asserted and predicted. |
| D5 Portability / transfer | ☑ | "across architectures" quantifies over a set larger than any tested set. |
| D6 Mechanistic | ☑ | Substitution test: "the weight norm **is correlated with** the grokking timescale" loses the content being defended. Role asserted: **contribution or sufficiency** — the sentence does not distinguish, which is itself a finding. |

---

## Obligations

| # | Dim | Obligation | Discharged? | Notes |
|---|---|---|---|---|
| 1 | D3 | Compared against a competing functional form on held-out data | ☐ | Fit quality alone does not discharge this |
| 2 | D3 | Exponent stable across admissible regimes | ☐ | |
| 3 | D3 | Extrapolation tested, or claim restricted to fitted range | ☐ | |
| 4 | D3 | Support not dependent on range restriction or censoring | ☐ | |
| 5 | D4 | Event definition stable across admissible thresholds | ☐ | What counts as "onset"? |
| 6 | D4 | Non-grokking runs treated as censored, not dropped | ☐ | |
| 7 | D4 | Event-time prediction calibrated on held-out trajectories | ☐ | |
| 8 | D5 | Tested architecture set covers the asserted domain | ☐ | Or narrow the sentence |
| 9 | D6 | Intervention pattern matching the asserted role tested | ☐ | Which role? Unspecified. |
| 10 | D6 | Matched control does not reproduce the effect | ☐ | |

---

## The point of this example

Ten obligations from one sentence. Reproducing every figure in the paper,
tracing every artifact, and confirming robustness across a declared analysis
grid discharges **none** of them.

Note obligation 9: the sentence does not say which causal role is asserted, so
the obligation cannot be stated precisely until the sentence is made precise.
That is the rubric working — the imprecision was invisible until something asked.

**Cheapest legitimate response:** narrow D5 by restriction ("across the three
architectures evaluated here") and weaken D6 by modality ("is associated with").
Two words, and the obligation set drops from ten to seven.
