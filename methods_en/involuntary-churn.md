---
id: M-involuntary-churn
lang: en
title: Leaving because of a failed payment
area: monetization
sources: ["EN mirror of the RU card M-involuntary-churn; source links are at the end of the card"]
stages: [research, options, strategy, validation]
tags: [churn, payments, payment-retries, grace-period, subscription]
related: [M-retention-winback, M-retention-curves, M-unit-economics, M-metric-drop-diagnosis, M-monetization]
---

# Leaving because of a failed payment

## When to apply
A subscription renews automatically and some people disappear without cancelling: the card expired, there was not enough money, the bank refused. This is the cheapest departure to reverse because the person did not decide to leave.

## Essence
Split departures into two lines: cancelled by choice and payment failed. The cures differ. The second person does not need a discount, they need a working card.

Refusals can be temporary (not enough money, a bank failure) or permanent (the card is closed or stolen). A retry in a few days helps the first, a request to change the card helps the second.

In app stores the store itself retries the charge. The developer switches on a **grace period** (access stays while the store tries again) and an **account hold** (access is closed, the subscription is still alive) and shows a message inside the app. On a website the company sets the retry schedule, so website results do not transfer to app stores.

## Procedure
1. Split three months of departures: cancellation, payment refusal, refund.
2. Break refusals down by reason, store, country, bank and card expiry.
3. Check the settings: is the grace period on, is the hold on, does the server handle their events.
4. Count how many refusals fix themselves without you. This is the baseline.
5. Add messages: before the charge if the card is expiring, right after a refusal, at the end of the grace period. One button: change the card.
6. For a website set up retries: different days, after payday, a limit on attempts.
7. Keep a control group without messages and compare returns above it.

## Template / checklist
`Payment channel | Renewals | Refusals | Fixed themselves | After messages | Lost | Main reason | Action`

- [ ] Cancellations and refusals are separate in the report.
- [ ] Access does not vanish on the day of refusal without an explanation.
- [ ] The message contains no threats or false urgency.
- [ ] A person who wants to leave can do so in one step.

## Worked example
*Teaching example: the numbers are illustrative.*

A month has 40,000 renewals and 3,200 refusals (8%). 1,440 fixed themselves (45%), 1,760 were lost. A grace period and a message were switched on for half. With the message 56% were fixed, without it 45%: a gain of 11 pp, or 352 people over all 3,200. At 594 a month and six more months on average that is 352 × 594 × 6 ≈ 1.25 million from one month. The work took one engineer two weeks. Writing "we brought back 1,792 people" would be untrue: 1,440 would have returned anyway.

## When it does not fit
- Payment is one-off or by invoice.
- Refusals are under one percent: work on cancellations.
- The main reason is fraudulent cards: you need protection, not retries.

## Quality criteria
- The gain above self-correction is shown.
- App stores and the website are counted separately.
- Those brought back were checked after two or three months.
- Settings were compared with the store's documentation on the date of the check.

## Typical mistakes
| Mistake | What it leads to | The right way |
|---|---|---|
| A discount for everyone refused | Paying those who would stay anyway | A link to change the card |
| Retrying every day | The bank blocks, complaints grow | A few attempts on sensible days |
| Claiming the whole return | An inflated effect | A control group |
| Access switched off silently | People think the product is broken | A message and a grace period |

## Questions that can change the decision
- What share of departures was not the person's decision?
- What exactly does the store already do without us?
- How many of those brought back leave by themselves next month?

## Related maps
[[M-retention-winback]], [[M-retention-curves]], [[M-unit-economics]], [[M-metric-drop-diagnosis]], [[M-monetization]]

## Sources
- [Subscription lifecycle — Google Play Billing](https://developer.android.com/google/play/billing/lifecycle/subscriptions)
- [Enable billing grace period for auto-renewable subscriptions - Manage subscriptions - App Store Connect - Help](https://developer.apple.com/help/app-store-connect/manage-subscriptions/enable-billing-grace-period-for-auto-renewable-subscriptions/)
- [Auto-renewable Subscriptions - App Store - Apple Developer](https://developer.apple.com/app-store/subscriptions/)

Links opened and checked on 31.12.2026.
