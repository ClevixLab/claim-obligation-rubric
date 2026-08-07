# Claim Obligation Rubric

A pen-and-paper rubric for identifying what a computational research claim
asserts, and therefore what would have to be checked before it is warranted.

Companion to: *Reproducible, Traceable, and Robust, Yet Still Unwarranted:
Toward Claim-Typed Falsification in AI-Assisted Research* (ICAITD 2026).

---

## Why this repository exists

The companion paper argues that verification is organised by the objects it
inspects while falsification obligations are organised by what a claim asserts,
and that nothing represents the mapping between them. That is an argument, and
arguments of this kind are easy to agree with and hard to check.

This repository does not implement the paper. It exists to make the paper
falsifiable. The rubric turns a conceptual distinction into a procedure someone
else can run, disagree with, and measure. If two readers applying it to the same
sentence produce different labels, the paper's central proposal is in trouble —
and that is a result we would rather someone obtained than that nobody looked.

---

## What this is

Six claim dimensions, each with **operational identification criteria** — yes/no
questions about a sentence, not descriptions of a concept — and the falsification
obligations that dimension carries.

A claim may carry several dimensions at once. Obligations accumulate.

## What this is not

- **Not a classifier.** There is no code here and deliberately so. The paper
  argues that the selection problem should be *represented*, not that it should
  be solved automatically. A tool that assigns labels for you would beg the
  question this rubric exists to make answerable.
- **Not a scoring system.** A claim that carries many obligations is not worse
  than one that carries few. It is asserting more.
- **Not a review checklist.** It says nothing about whether a paper is good.
  It says what a sentence would have to survive to be warranted as written.
- **Not validated.** See below.

## The honest status of this rubric

We have not tested whether two readers applying this rubric to the same sentence
produce the same labels. The paper lists this as a limitation, and the rubric
does not remove it.

We publish the rubric so that the question can be asked. A protocol for asking it
is in `RELIABILITY_STUDY.md`. If agreement turns out to be low, that is a
finding, and a more interesting one than if it is high.

## Contents

| File | Purpose |
|---|---|
| `RUBRIC.md` | The six dimensions, identification criteria, and obligations |
| `CARD_TEMPLATE.md` | Blank Claim Obligation Card |
| `examples/` | Three completed cards, including one ambiguous case |
| `RELIABILITY_STUDY.md` | Protocol for testing inter-reader agreement |

## How to use it in ten minutes

1. Take one sentence from your own paper — the sentence you would defend if
   challenged. Not the abstract. One sentence.
2. Work through the six identification questions in `RUBRIC.md`. Answer yes or
   no. Do not reason about what you meant; read what you wrote.
3. Copy `CARD_TEMPLATE.md`. Fill in the obligations for each dimension you
   answered yes to.
4. For each obligation, write down what you actually did.
5. Look at the gaps.

The usual outcome is not that something is wrong. It is that one obligation was
never considered, because nothing in the workflow asked.

## Citation

See `CITATION.cff`. Paper details to be completed on publication.

## License

CC BY 4.0. Adapt it, disagree with it, replace dimensions you think are wrong.
If you produce a better partition, the paper's argument is unaffected: it depends
only on obligations varying with claim type, not on this particular set of six.
