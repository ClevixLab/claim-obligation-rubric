# The Rubric

Apply all six questions to **one sentence**. Answer each yes or no independently.
Multiple yes answers are expected and are not a sign of error.

Read what the sentence says, not what you meant. If you find yourself explaining
that a word was not intended literally, that is evidence the sentence should be
rewritten, not that the label does not apply.

---

## D1 — Effect

### Identification question

> Does the sentence assert that some manipulable factor **changes** an outcome?

**Signals:** comparative verbs (improves, reduces, increases, degrades); an
explicit or implied contrast between two conditions; "compared to",
"outperforms", "leads to", "results in".

**Discriminating test:** name the two conditions being contrasted. If you cannot
name both, this is probably not an effect claim.

**Common false positive:** a correlational statement ("models with higher X also
have higher Y") is not an effect claim unless the sentence asserts that changing
X changes Y.

### Obligations if yes

- [ ] A criterion for what counts as an effect was fixed **before** the estimate
      was seen (estimand, direction, magnitude that matters).
- [ ] The uncertainty region excludes a practically null range, not merely zero.
- [ ] The contrast survives identification checks appropriate to the design.
- [ ] Modest admissible departures from assumptions do not overturn it.

**Traditions:** causal inference; equivalence and non-inferiority testing;
sensitivity analysis; specification curve and multiverse methods.

---

## D2 — Threshold / regime

### Identification question

> Does the sentence locate a **boundary** in a continuous variable, or assert a
> qualitative difference between regimes on either side of one?

**Signals:** "above/below", "beyond", "once X exceeds", "critical", "phase",
"transition", "regime", "only when".

**Discriminating test:** could you draw a vertical line on an axis such that the
sentence says behaviour differs on the two sides? If yes, D2 applies.

**Common false positive:** a monotone trend ("performance improves with scale")
asserts no boundary. That is D3, not D2.

### Obligations if yes

- [ ] A smooth alternative does **not** predict held-out data as well or better.
- [ ] The boundary location is stable across independent units, not just across
      seeds of one run.
- [ ] The location is not an artefact of measurement resolution, checkpoint
      spacing, or the stopping rule.
- [ ] The qualitative contrast predicted on either side is actually observed.

**Traditions:** changepoint and structural-break detection; segmented and
threshold regression; regime-switching models; bifurcation analysis.

**Note:** regression discontinuity does not discharge these. It presupposes a
cutoff created by an assignment mechanism rather than testing whether a boundary
exists.

---

## D3 — Scaling / functional form

### Identification question

> Does the sentence commit to a **specific shape** of relationship?

**Signals:** "exponentially", "linearly", "logarithmically", "power law",
"scales as", "proportional to", any formula relating two quantities, "grows
with" plus a rate.

**Discriminating test:** could a different functional form fit the same data and
contradict the sentence? If yes, D3 applies. If the sentence would survive any
monotone relationship, it does not.

**Common false positive:** "larger models perform better" commits to direction
only, not shape. Not D3.

### Obligations if yes

- [ ] The stated form is compared against at least one competing form on
      held-out data, not only assessed for fit.
- [ ] The exponent, rate, or ordering is stable across admissible regimes.
- [ ] Predictions outside the fitted range were tested, or the claim is
      explicitly restricted to the fitted range.
- [ ] Support does not depend on range restriction, censoring, or a
      transformation chosen after seeing the data.

**Traditions:** information-criterion and likelihood-based model comparison;
cross-validation; non-nested model tests; power-law fitting procedures;
extrapolation evaluation in scaling-law work.

---

## D4 — First-passage / timing

### Identification question

> Does the sentence assert **when** something happens, or that a time can be
> predicted?

**Signals:** "onset", "emerges at", "time to", "after N steps", "delay",
"eventually", "predictable from early", "requires X steps before".

**Discriminating test:** is there an event whose *time* is part of what is being
asserted? If the sentence would be equally true whenever the event occurred, D4
does not apply.

**Common false positive:** "training for longer improves accuracy" is about a
quantity over time, not about the time of an event. Not D4.

### Obligations if yes

- [ ] The event definition is stable across admissible thresholds — the claim
      does not change if the criterion moves slightly.
- [ ] Runs that never reached the event are handled as censored, not dropped.
- [ ] Predicted event times are calibrated on held-out trajectories, not only
      fitted.
- [ ] Any "early" predictor uses only information available at the stated
      prediction time.

**Traditions:** survival and event-history analysis; competing-risks models;
time-dependent calibration; first-passage theory.

---

## D5 — Portability / transfer

### Identification question

> Does the sentence assert the finding holds **beyond what was directly tested**,
> or that something moves between systems?

**Signals:** "across", "generalises", "transfers", "in general", "universal",
"any", plural domain nouns (architectures, datasets, tasks, scales), absence of a
restricting clause.

**Discriminating test:** name the set the sentence quantifies over. Was every
member tested? If the set is larger than what was tested, D5 applies.

**Common false positive:** a sentence explicitly scoped to what was tested
("across the three architectures we evaluated") does not incur D5 — it has
already discharged it by restriction. This is the cheapest way to satisfy an
obligation, and it is legitimate.

### Obligations if yes

- [ ] Transfer is distinguishable from a matched-null or random-component
      control.
- [ ] The effect survives a valid alignment or representation audit.
- [ ] The effect survives continued training, if the claim is about a persistent
      property.
- [ ] The tested source–recipient matrix covers the asserted domain, or the
      assertion is narrowed to the matrix.

**Traditions:** domain adaptation theory; domain generalisation evaluation;
model stitching and representation transfer; matched-control evaluation.
(Causal transportability addresses a related but distinct question: transporting
effects across populations under stated assumptions.)

---

## D6 — Mechanistic

### Identification question

> Does the sentence assign a **causal role** to an internal component or
> representation?

**Signals:** "sets", "causes", "drives", "controls", "is responsible for",
"mediates", "encodes", "implements", "underlies", "governs".

**Discriminating test — the substitution test:** replace the verb with "is
correlated with". Does the sentence lose content you would defend? If yes, D6
applies. If the weakened sentence says everything you meant, rewrite it that way
and D6 does not apply.

**Sub-question if yes — which role is asserted?**

| Role | Sentence form | What must be shown |
|---|---|---|
| Necessity | "requires", "without Z, no Y" | Removing Z removes Y |
| Sufficiency | "Z produces Y", "Z is enough" | Z alone yields Y |
| Mediation | "Z carries the effect of X on Y" | The path through Z accounts for the effect |
| Contribution | "Z contributes to Y" | Z has non-zero causal share alongside others |

Conflating these is the most common form of mechanistic overreach.

### Obligations if yes

- [ ] The intervention pattern predicted by the **asserted role** was tested —
      not merely some intervention.
- [ ] A matched control does not reproduce the effect.
- [ ] An alternative variable does not account for the result without Z.
- [ ] Predictive readout is not reported as causal necessity.

**Traditions:** causal mediation analysis; causal abstraction; activation
patching and causal tracing; controlled ablation with matched baselines.

---

## After labelling

Obligations from different dimensions **accumulate**. A sentence carrying D3 and
D5 owes both sets in full. This is a conservative default, not a proven rule:
each label corresponds to something the sentence actually asserts, so dropping a
label's obligations leaves part of the assertion unchecked.

Two dimensions may point in opposite directions — one obligation satisfied,
another not. There is no established rule for what follows. Record the conflict
rather than resolving it silently.

**If an obligation is not discharged, the available responses are not
interchangeable:**

- narrow the scope (cheapest, often correct)
- weaken the modality ("sets" → "is associated with")
- report the result as inconclusive
- withdraw the claim

Choosing among these is a judgement about what the remaining evidence supports.
The rubric does not make it for you.
