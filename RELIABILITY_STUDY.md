# Protocol: is claim typing reliable between readers?

The companion paper lists this as an open question and does not answer it. This
file states how it could be answered, precisely enough that someone else can run
it without asking us anything.

We would rather this be run by people who expect it to fail.

---

## The question

Given the same sentence and the same rubric, do two readers assign the same
dimensions?

If agreement is high, claim typing is well posed and can be built on. If it is
low, the paper's central proposal is harder than the paper assumes — which is
the more informative outcome, and the one we cannot rule out.

---

## Design

**Sentences.** 40–60 claim sentences. Draw them from published papers by
sampling a fixed structural position — for example, the last sentence of each
abstract, or the first sentence of each Conclusion. Do not select sentences for
being interesting; that biases toward heavily loaded claims.

**Readers.** Two minimum, three preferred. They must not discuss the rubric
with each other before labelling is complete. Readers should have domain
familiarity but need not be authors of the papers sampled.

**Materials.** `RUBRIC.md` and a blank card per sentence. Readers see the
sentence and nothing else — not the abstract, not the paper, not the authors.
The paper's argument is about what a *sentence* commits to; giving readers the
surrounding context tests a different question.

**Task.** For each sentence, mark each of the six dimensions applies / does not
apply. For D6, additionally record the role asserted. Record uncertainty in the
Notes field rather than resolving it.

---

## Analysis

- Per-dimension agreement, reported separately. Do not pool. We expect D3 and
  D5 to be easier than D6, and pooling would hide that.
- Cohen's or Fleiss' kappa per dimension, with confidence intervals. Report raw
  percentage agreement alongside kappa, since prevalence will be uneven — a
  dimension applying to 5% of sentences produces a misleading kappa.
- Number of dimensions per sentence, distribution.
- Disagreement cases listed in full, not summarised. These are the most useful
  output regardless of the headline number.

---

## What would count as a negative result

Any of the following, and each is worth publishing:

- Kappa below roughly 0.4 on two or more dimensions.
- Systematic disagreement traceable to one signal word — for example, readers
  splitting consistently on "encodes".
- A dimension that almost never applies, suggesting the partition is wrong.
- Readers agreeing on labels but disagreeing on which obligations follow, which
  would locate the problem in the obligation lists rather than in the typing.

---

## Improving rather than only testing

If agreement is low for a dimension, the useful next step is to find which
identification question is doing badly and replace it. The discriminating tests
in `RUBRIC.md` — the substitution test for D6, the axis test for D2, the
quantification test for D5 — are the first things to revise. They were written
to be decidable, not because they are known to be.

---

## If you run this

We would be glad to know the result, including and especially if it is negative.
The rubric is CC BY; you do not need permission to fork it, change the
dimensions, or publish a contradiction.
