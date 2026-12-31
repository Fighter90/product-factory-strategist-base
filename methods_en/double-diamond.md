---
id: M-double-diamond
lang: en
title: Double Diamond — a process framework from problem to solution
area: synthesis
sources: ["EN mirror of the RU methodology card M-double-diamond (knowledge/methods/double-diamond.md); original sources are listed in the RU card"]
stages: [intake, research, discovery, situation, options, choice, strategy, validation, review]
tags: [process, frameworks, double-diamond]
related: [M-product-frameworks, M-jtbd, M-problem-design, M-solution-design]
---

# Double Diamond

## When to apply
When you need to explain and control which stage of thinking the work is at: diverging (ideas, data) or converging (solutions, choices). In the agent it maps onto the 11 process steps and the question blocks.

## Core idea
Two diamond phases; in each one we diverge first, then converge:
1. **Discover** — gather as much as possible about the problem: data, interviews, context. Do not propose solutions.
2. **Define** — narrow down to a properly framed problem/point of view (insight).
3. **Develop** — generate many meaningfully different solutions and attack them.
4. **Deliver** — choose, validate at small scale, record the decision and the metrics.
The classic process mistake is "collapsing the diamond": starting the solution before the problem is understood, or iterating over solutions without selection criteria.

## Mapping onto the agent process
| Phase | Agent steps | Gate | Question block (pfs questions) |
|---|---|---|---|
| Discover | intake → sources → research → discovery | a plan driven by decision-changing questions; personas/JTBD | intake-*, discovery-* |
| Define | situation → options → choice | contradictions named; ≥3 options; the human chooses | situation-*, options-* |
| Develop | strategy → validation | promises ↔ product; metric+baseline+window | strategy-*, validation-* |
| Deliver | review → decision → monitoring | check/rubric; decision record; commitments | decision-* |

## Procedure (agent)
1. At every step, declare the phase ("we are in Define — we are narrowing") — the lead sees the thinking mode.
2. In the Discover/Develop phases, explicitly accumulate options (C### hypotheses, options A–D) instead of cutting early.
3. In the Define/Deliver phases, apply the criteria from the question blocks (options-criteria, choice-reversibility).
4. Never move into the next diamond without its gate: Define closes with a human choice, Deliver with a recorded decision.

## Template / phase-gate checklist
| Transition | What must be ready | Pass criterion |
|---|---|---|
| Discover → Define | a claim registry with sources; a plan driven by decision-changing questions | every key question answered with a C### or a named gap |
| Define → Develop | 02_situation with contradictions; ≥3 meaningfully different options | the red team has responded; the human picked an option |
| Develop → Deliver | 04/05 strategies; 06 validation plan (metric, baseline, window, counter-metrics) | every promise backed by the product map |
| Deliver → next cycle | a decision in decisions.jsonl; commitments with owners and dates | `pfs decision due` empty; monitoring set up |

## Typical mistakes
- Deciding in Discover: "let's just build X" before situation/options.
- An endless Define: data is collected without asking "what would change the decision."
- Deliver without metrics: "launched" = "done."
- One diamond instead of two: no separate work on the problem and on the solution.

## Worked example
*Teaching example: the numbers are illustrative.*

The team has four weeks. The first diamond takes two: 10 interviews and a review of tickets widened the picture to seven problems, then narrowed it to one ("parents do not learn in time that a class is cancelled", 31 of 90 tickets). The second takes two more: 12 ideas, three prototypes, one passed. The gate between the diamonds did its job: someone proposed building a chat at once, but a chat would solve a problem from 6 tickets. Had the diamonds been merged, the chat would have gone into development. The gate is passed when one sentence contains the problem, a number and a quote.

## When it does not fit
- The problem is already proven: start with the second diamond.
- You need a small fix with a clear result.
- You have less than a week: take quick interviews and one prototype.

## Quality criteria
- Mid-way there is a written decision on which problem is taken and which are dropped.
- In each diamond options first multiplied, then shrank.
- Selection follows a written criterion.
- The final solution was tested on people.

## Questions that can change the decision
- Are we currently diverging or converging? What is needed to close the current phase?
- Which fact would send us back to Discover?
- Where did we cut the Define phase short — and what will that cost us in Deliver?

## Related maps
[[M-product-frameworks]], [[M-jtbd]], [[M-problem-design]], [[M-solution-design]]

## Sources
- [The Double Diamond - Design Council](https://www.designcouncil.org.uk/resources/the-double-diamond/)

Links opened and checked on 31.12.2026.
