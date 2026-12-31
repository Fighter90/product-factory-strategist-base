---
id: M-landing-design
lang: en
title: Landing page design — clear, fast and with character
area: ux
sources: ["EN mirror of the RU card M-landing-design; source links are at the end of the card"]
stages: [strategy, delivery]
tags: [design, landing-page, visuals]
related: [M-usp, M-message-house, M-product-communication, M-usability-testing, M-ab-testing, M-double-diamond]
---

# Landing page design: clear, fast and with character

## When to apply
You need a page on which a person decides to leave a request or go away: a new product, a demand check, a redesign. The card answers what to show first, how to make the page recognisable and how to check it before advertising starts.

## Essence
A page has three tasks in order: explain in a few seconds what it is and for whom; remove doubts; let the person take a step. Looks help with the first and second but do not replace them.

**Order of blocks.** Promise and button → the product at work → for whom and in what situation → proof → price or next step → answers to objections → the button again. A block without a question it answers is removed.

**A look that is remembered.**
- Type: one font with character for headings, one calm font for text. Sizes grow in steps, not by a couple of pixels.
- Colour: one main, one contrasting only for action, neutrals either warm or cool but not random greys.
- Grid: off-centre layout and large pauses are fine if the reading order survives.
- Images: a real screen or object instead of stock smiles.
- Motion: one or two meaningful ones, 200–500 ms, switched off by the `prefers-reduced-motion` setting.

**Technical limits.** The main block appears within 2.5 seconds, the page hardly jumps (shift up to 0.1), a tap responds within 200 ms. Contrast of normal text is at least 4.5 : 1, everything works from the keyboard and fields are labelled.

## Procedure
1. Write where the person comes from and what they already know: the ad phrase must continue in the heading.
2. Formulate the promise: what the person will be able to do, how soon, and why it beats their current way.
3. Collect proof: a number with a source, a review with a name, a screenshot. No proof means the claim goes.
4. Draw the order of blocks as plain text and let two people read it.
5. Choose one visual direction and keep to it: calm, editorial, bright or strict.
6. Build for a phone 360–390 points wide first, then for a computer.
7. Run a five-second test with five people: what is it, for whom, what to press.
8. Measure speed on a mid-range phone, check the keyboard and contrast.
9. Set up events: view, button press, form sent, and make sure they arrive.

## Template / checklist
`Source of visits | Promise | Proof | Main action | Main objection and answer | Success threshold`

- [ ] The first screen is clear on a phone without scrolling.
- [ ] There is one main action, repeated at least twice.
- [ ] No numbers or reviews without a source.
- [ ] The form asks only for what is needed, and an error explains how to fix it.
- [ ] There are "sent" and "failed" states.
- [ ] Title, description and sharing image are filled in.

## Worked example
*Teaching example: the numbers are illustrative.*

A course page: 5,000 visitors, 60 requests, 1.2%. The first screen said "Open new horizons". In a five-second test none of five people named the subject. It became "Learn to read a company's accounts in 4 weeks, 30 minutes a day", the picture became a page of an analysed report, and the form went from seven fields to two. On a phone the main block took 5.8 seconds because of a video and 1.9 without it. In a test with 5,000 visitors per version: 60 and 105 requests, a difference of 0.9 pp with an interval of 0.4 to 1.4. Four things changed at once, so it is impossible to say which one worked, and the conclusions say so.

## When it does not fit
- The promise is not defined: design will hide emptiness, start with positioning.
- The product is bought through a contract and a meeting: the page only has to be clear and precise.
- You need a working interface, not a persuasion page.

## Quality criteria
- At least four of five people retell the page correctly after five seconds.
- Speed and shift are measured on a phone and within the limits.
- Every claim is supported.
- The look is recognisable: with the logo covered the page is not confused with a neighbour's.

## Typical mistakes
| Mistake | What it leads to | The right way |
|---|---|---|
| A heading about the company | People do not find themselves | A heading about the person's result |
| Animation on every block | Slow and tiring | One or two, with a way to switch off |
| Everything centred, identical cards | A page like all others | Different scale and importance |
| A "Learn more" button | Unclear what will happen | Name the action: "Book for 12 March" |
| Invented reviews | Lost trust and legal risk | Only real ones, with permission |

## Questions that can change the decision
- What did the person see a minute before this page?
- Which single thought should they take away if they press nothing?
- How do we prove the main promise right on the first screen?

## Related maps
[[M-usp]], [[M-message-house]], [[M-product-communication]], [[M-usability-testing]], [[M-ab-testing]], [[M-double-diamond]]

## Sources
- [Web Vitals  —  Articles  —  web.dev](https://web.dev/articles/vitals)
- [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)
- [Why You Only Need to Test with 5 Users — NN/G](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/)

Links opened and checked on 31.12.2026.
