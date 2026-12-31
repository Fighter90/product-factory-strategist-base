---
id: M-prioritization-ricews
lang: en
title: Backlog Prioritization — RICE, ICE, WSJF, and Kano: formulas and when to use which method
area: strategy
sources: ["EN mirror of the RU methodology card M-prioritization-ricews (knowledge/methods/prioritization-ricews.md); original sources are listed in the RU card"]
stages: [options, validation]
tags: [prioritization, rice, ice, wsjf, kano, backlog, cost-of-delay]
related: [M-solution-design, M-unit-economics, M-lean-canvas]
---

# Prioritization: RICE, ICE, WSJF, Kano — which to choose and how to compute

## When to apply
The backlog exceeds team capacity, and arguments about order come from tastes rather than data; you need to compare heterogeneous initiatives (features, experiments, debt) and explain the choice to stakeholders; before quarterly planning or when cutting the roadmap.

## Essence
- **RICE** (Intercom): `(Reach × Impact × Confidence) ÷ Effort`. Reach — users/events per period (audience share × base); Impact on the target metric: 3 massive / 2 high / 1 medium / 0.5 low / 0.25 minimal; Confidence: 100% (data exists) / 80% (partial) / 50% (intuition); Effort — person-months. Plus: comparability of heterogeneous work in a product with a measurable funnel.
- **ICE** (Sean Ellis): `Impact × Confidence × Ease`, each scale 1–10. A quick triage of growth hypotheses when data is scarce and speed matters more than precision.
- **WSJF** (Reinertsen / SAFe): `Cost of Delay ÷ Job Size (duration)`; CoD = user/business value + time criticality + risk reduction/opportunity enablement; estimates are relative (the Fibonacci scale) within a single batch of work. Plus: the economics of delay for a queue of large initiatives and the portfolio.
- **Kano**: classifying the reaction to a feature, not ranking it. Pairs of questions "functional / dysfunctional" yield 5 categories: must-be (the basics — their absence is intolerable), performance (the more, the better), attractive (delighters), indifferent, reverse.
- The methods answer different questions: Kano — "what moves satisfaction", RICE/ICE/WSJF — "in what order to build".
- A practical pairing: Kano — for the release composition; RICE — for the product backlog; WSJF — for the portfolio and large projects; ICE — for fast growth experiments.

## How to do it
1. Pick the method for the task: a measurable funnel → RICE; a queue of large projects → WSJF; hypothesis triage → ICE; release composition → Kano.
2. Fix the scales and definitions up front (what Impact=3 means, what is included in Effort) — otherwise estimates are not comparable between people.
3. Have 3+ participants estimate independently and take the median; flag contested items with low Confidence (RICE) or a coarser scale.
4. Compute the scores in one batch: estimates from different sessions and batches are not comparable (critical for WSJF).
5. Manually review the top of the list: strategic commitments, dependencies, tech debt, and infrastructure are run as a separate track with a capacity quota.
6. After release, return to the actual Reach/Impact/durations and calibrate the scales against history.

## Pitfalls
- Precision theater: scores create the appearance of objectivity but remain expert guesses; a score is a tool for structuring the argument, not a replacement for judgment.
- RICE punishes infrastructure and tech debt: such work has no Reach on users — it needs a separate capacity quota, not a place in the general ranking.
- Typical estimation errors: inflated Reach, underestimated Effort; pad the Effort and check it against the team's historical velocity.
- Kano: categories drift over time — yesterday's delighters become must-be; refresh the survey rather than inheriting the conclusions.

## Procedure in detail
1. Agree on the period and the unit of reach: a person per quarter, not "all users".
2. Take reach from data and impact from a 0.25–3 scale with examples.
3. Set confidence by ground: data 0.8–1, interviews 0.5, opinion 0.3.
4. Estimate the whole team's work, not only engineering.
5. Compute the score and shift the shakiest estimate both ways.
6. Separate mandatory work and urgency: the cost of a month of waiting.
7. Record the decision and the date the order is reviewed.

## Worked example
*Teaching example: the numbers are illustrative.*

Three ideas. A: 8,000 people, impact 1, confidence 0.5, two months: 8,000 × 1 × 0.5 / 2 = 2,000. B: 2,000 × 3 × 0.8 / 3 = 1,600. C: 10,000 × 0.5 × 0.8 / 1 = 4,000. C comes first. The argument is about second place: raise confidence in A from 0.5 to 0.8 and it scores 3,200, lower it to 0.3 and it scores 1,200, below B. So the order rests on a guess. The right move is a week of checking idea A, not another hour of debating scores. A legal requirement with a deadline stands outside the table and is not ranked.

## When it does not fit
- There are three ideas and the order is clear without scores.
- The work is mandatory: law, security, contract.
- Ideas differ in scale: strategy and a button fix are not compared.

## Quality criteria
- Reach comes from data for the same period.
- Confidence below 50% means "check first".
- It is shown how the order changes with other estimates.
- The decision may differ from the scores and the reason is recorded.

## Links
The scores feed option selection in `M-solution-design`; the Cost of Delay in WSJF is the forgone cash flow from `M-unit-economics`; an initiative's place in the business model is checked on `M-lean-canvas`.

## Sources
- [RICE Prioritization Framework for Product Managers [+Examples]](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers)
- [Extended Guidance - WSJF - Scaled Agile Framework](https://framework.scaledagile.com/wsjf/)

Links opened and checked on 31.12.2026.
