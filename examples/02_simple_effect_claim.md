# Example 2 — a sentence carrying one dimension

**Claim sentence:**

> Fine-tuning with our objective reduces hallucination rate on TruthfulQA
> relative to the standard objective.

---

## Labels

| Dim | Applies? | Why |
|---|---|---|
| D1 Effect | ☑ | Two conditions named: our objective vs. standard objective. Verb "reduces". |
| D2 Threshold / regime | ☐ | No boundary. |
| D3 Scaling / functional form | ☐ | Direction only, no shape. |
| D4 First-passage / timing | ☐ | No event time. |
| D5 Portability / transfer | ☐ | Scoped to one benchmark by name. Obligation discharged by restriction. |
| D6 Mechanistic | ☐ | Substitution test: "is associated with a lower hallucination rate" — arguably loses little. Borderline; see notes. |

---

## Obligations

| # | Dim | Obligation | Discharged? | Notes |
|---|---|---|---|---|
| 1 | D1 | Effect criterion fixed before estimate seen | ☐ | Was a minimum meaningful reduction stated in advance? |
| 2 | D1 | Uncertainty excludes a practically null range | ☐ | Not merely excludes zero |
| 3 | D1 | Survives identification checks for the design | ☐ | |
| 4 | D1 | Robust to modest admissible departures | ☐ | |

---

## The point of this example

Four obligations, not ten. **A claim carrying fewer dimensions is not a weaker
contribution — it is a more precisely stated one.** This sentence names its
benchmark and so discharges D5 by restriction at zero cost.

The contrast with Example 1 is the practical content of the paper: most of the
obligation load in Example 1 came from three words ("sets", "across
architectures") that could have been written more carefully.
