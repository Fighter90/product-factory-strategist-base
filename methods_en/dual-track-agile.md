---
id: M-dual-track-agile
lang: en
title: Dual-track — checking ideas and shipping in one team
area: product
sources: ["EN mirror of the RU card M-dual-track-agile; source links are at the end of the card"]
stages: [research, options, delivery]
tags: [discovery, delivery, sprint, parallel, readiness]
related: [M-continuous-discovery, M-delivery, M-ab-testing, M-impact-uncertainty, M-mvp-pilots]
---

# Two tracks: checking ideas and shipping in one team

## When to apply
The team ships on time but the numbers do not move. Ideas enter the sprint unchecked, customer talks happen "when there is time", and the backlog holds more than a hundred lines. The method separates two questions, "is it worth building" and "how do we build it", and makes the same team answer both every week.

## Essence
Work runs in two streams at once.

| | Discovery | Delivery |
|---|---|---|
| Question | Do people and the business need it? | How do we make it reliable? |
| Unit of work | An idea with its shakiest assumption | A task that passed the check |
| Pace | 5–15 ideas in two weeks, most are dropped | 3–8 tasks in two weeks, almost all arrive |
| Result | A decision: take, change or drop | A working product with a measurement |

This is one team, not a research department and an engineering department. Product, design and the lead engineer take part in both streams, otherwise knowledge is lost in the handover. Four risks are checked: will people buy or use it, will they understand it, can we build it, does it suit the business.

## Procedure
1. Look at the last 10 shipped tasks: how many were checked before development and how many were measured after release. This is the starting point.
2. Agree on the share of time for discovery: to begin with, a fifth of the week for the three leads, not "whatever is left".
3. For every idea write one assumption whose failure would make the rest worthless.
4. Pick the cheapest check: five talks, a paper mock-up, an ad, a calculation on data.
5. Introduce an entry rule for development: there is a problem with a quote or a number, a check result, a metric and a threshold.
6. Once a week go through both boards in 30 minutes: what was learned, what was dropped, what is ready to build.
7. After release return the measurement to the discovery board: it changes the scores of the next ideas.

## Template / checklist
`Idea | For whom | Metric it moves | Shakiest assumption | Check and deadline | What we learned | Decision`

- [ ] Nothing is in development without a check result, except legal duties and incidents.
- [ ] The share of dropped ideas is above zero: if everything passes, there is no check.
- [ ] An engineer attended at least one customer talk in two weeks.
- [ ] Last month's releases have measurements.

## Worked example
*Teaching example: the numbers are illustrative.*

In a quarter a team of seven shipped 12 tasks of two weeks each. Five were measured and two moved the metric. At 400,000 a month per person and three people involved a task costs about 600,000, so ten tasks without benefit cost 6 million. Next quarter 20 ideas were checked at about 40,000 each (800,000), 13 were dropped, 7 shipped and four moved the metric. Fewer tasks, twice the benefit. Reporting the number of shipped tasks no longer works: it fell from 12 to 7 precisely because things got better.

## When it does not fit
- The scope is set by a contract: only the method can be checked.
- There is an incident or a system migration: delivery first.
- The team is two people: separate boards add paper, one entry rule is enough.

## Quality criteria
- The entry rule is written and has been used to refuse at least once.
- Every checked idea ends in a decision, not in "we will see".
- Measurements changed the order of the next ideas.
- The team does the checking, not a separate researcher on its behalf.

## Typical mistakes
| Mistake | What it leads to | The right way |
|---|---|---|
| Checking only at the start of a quarter | Knowledge is stale by the middle | Several checks every week |
| One department studies, another builds | Engineers do not believe the conclusions | Shared customer talks |
| Checking the obvious | Time is gone, the risk remains | Start with the assumption you fear |
| Endless checking | Nothing ships | A deadline and a threshold before starting |

## Questions that can change the decision
- What share of the last six months' releases moved the metric they were built for?
- Who can say "we are not building this", and have they ever done so?
- What will we ship this quarter even if the check says no?

## Related maps
[[M-continuous-discovery]], [[M-delivery]], [[M-ab-testing]], [[M-impact-uncertainty]], [[M-mvp-pilots]]

## Sources
- [Dual-Track Agile — SVPG](https://www.svpg.com/dual-track-agile/)
- [The Four Big Risks — SVPG](https://www.svpg.com/four-big-risks/)
- [Scrum Guide — Scrum Guides](https://scrumguides.org/scrum-guide.html)

Links opened and checked on 31.12.2026.
