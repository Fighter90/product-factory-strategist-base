---
id: M-north-star-playbook
lang: en
title: North Star — one value metric and its drivers
area: strategy
sources: ["EN mirror of the RU card M-north-star-playbook; source links are at the end of the card"]
stages: [strategy, validation]
tags: [nsm, north-star, input-metrics, metric-tree, goal]
related: [M-success-metrics, M-product-metrics, M-goals-drivers-bets, M-ab-testing, M-dashboards-visualization]
---

# One value metric and its drivers

## When to apply
Marketing reports reach, product reports activity, sales report revenue, and everyone is right. Priorities clash because there is no shared measure of value. The method gives one metric where customer value and future money meet, and a few drivers the teams can influence this quarter.

## Essence
The main metric shows how much value people received, not how often they logged in. Check it with six questions:

1. Does it reflect value to the customer?
2. Does it predict revenue or retention?
3. Does it change within weeks, not a year?
4. Can the team influence it?
5. Is the definition clear to a newcomer?
6. When it falls, is it clear where to look?

Three to five drivers sit below: how many people get value (breadth), how often (frequency), how fully (depth) and at what quality. Each driver multiplies or adds to the main metric by a clear formula. Guardrails stand alongside so that growth is not bought by deception.

Revenue is a poor candidate: it appears after value and grows from price rises while customers leave. It stays in the report as a consequence.

## Procedure
1. Finish the phrase in the customer's words: "I am happy when …". Take it from interviews, not from slides.
2. Collect 3–5 candidates and check each with the six questions.
3. Check the link on the past: did revenue or retention grow one to three months after the candidate grew?
4. Write the passport: definition, formula, source, update frequency, owner.
5. Break the metric into drivers so that their product or sum gives its value. Verify the arithmetic on last month's data.
6. Give each driver a team, a baseline, a target and a guardrail.
7. Link planned work to drivers. Work without a driver is a candidate for removal.
8. Check once a quarter that the metric and value have not drifted apart.

## Template / checklist
`Metric | Definition | Why it is value | Link to money (checked on …) | Drivers and formula | Owners | Guardrails`

- [ ] There is one main metric.
- [ ] Drivers convert into it without a remainder.
- [ ] The definition excludes the gaming tricks the team could think of.
- [ ] Last month's value is known for every driver.

## Worked example
*Teaching example: the numbers are illustrative.*

A notes service. The metric is "notes returned to within a week". The formula: 40,000 active people × 5 notes a week × 22% returns = 44,000. The drivers are people, notes and return rate. The team proposed a quick-note button: +20% notes. A check on a tenth of users gave 6 notes instead of 5 and 18% returns instead of 22%: per 1,000 people that is 1,080 against 1,100. Activity grew, value did not. With "number of notes" as the main metric the button would have shipped and been celebrated.

## When it does not fit
- The product is still searching for demand: the metric would change every month.
- The company has several unrelated products: each needs its own.
- Someone wants to tie the metric to bonuses at once: observe it for six months first.

## Quality criteria
- The link to money or retention is shown on history.
- The drivers add up arithmetically.
- Every piece of work this quarter points to a driver.
- There is a case when a guardrail stopped a release.

## Typical mistakes
| Mistake | What it leads to | The right way |
|---|---|---|
| The main metric is revenue | Prices go up, people leave | A value metric with revenue beside it |
| Five main metrics | Priorities clash again | One main metric, the rest are drivers |
| Drivers without owners | The scheme hangs on the wall | A team and a target for each |
| "Time in the app" | A slow interface is rewarded | Measure completed value |

## Questions that can change the decision
- How could this metric be raised while harming the customer?
- What will we stop doing if we adopt it?
- Which driver can we not change, and why is it in the tree?

## Related maps
[[M-success-metrics]], [[M-product-metrics]], [[M-goals-drivers-bets]], [[M-ab-testing]], [[M-dashboards-visualization]]

## Sources
- [North Star Playbook - Amplitude — Amplitude](https://amplitude.com/books/north-star)
- [Measuring the User Experience on a Large Scale: User-Centered Metrics for Web Applications](https://research.google/pubs/measuring-the-user-experience-on-a-large-scale-user-centered-metrics-for-web-applications/)

Links opened and checked on 31.12.2026.
