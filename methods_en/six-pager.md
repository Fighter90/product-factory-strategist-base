---
id: M-six-pager
lang: en
title: Six-pager for a committee — the Gate 1 6 Pager (default), the Amazon memo in GOST 7.32 layout
area: strategy
sources: ["EN mirror of the RU methodology card M-six-pager (knowledge/methods/six-pager.md); original sources are listed in the RU card"]
stages: [options, strategy, validation, review]
tags: [report, six-pager, gate, memo, committee, gost, excel]
related: [M-market-sizing, M-traction-model, M-unit-economics, M-outcome-roadmap, M-success-metrics]
---

# Six-pager

## When to apply
When a recommendation is defended before a committee: a self-sufficient document of ≈6 body pages, read silently
at the start of the meeting, with unlimited appendices. Numbers are computed in Excel appendices. In the agent:
`pfs export --six-pager` → `six-pager-writer` subagent → `pfs check --six-pager` to 0 errors → `pfs finish`
(DOCX and PDF in GOST 7.32 layout).

## Essence
**The default format is the Gate 1 6 Pager** (`six_pager_format: gate`, spec `SIX_PAGER_PROMPT_GATE.md`): six
questions a product committee asks about a new project.

| Section | Committee question | Required table |
|---|---|---|
| Executive Summary | Why this document and what do we ask the review for? | readiness traffic light (computed) |
| Press Release | How will the product be announced? | — |
| FAQ 1 | What problem, how big, what idea? | Segment / Needs / Value proposition |
| FAQ 2 | Benefit, strategic fit, why now? | three-year forecast excluding VAT (Output / Input) |
| FAQ 3 | Which stakeholders signed off, concerns, commitments? | Stakeholder department / Whom / Concerns |
| FAQ 4 | Risks for customers and the company? | Risks / Blocking/Non blocking / Mitigation Plan |
| FAQ 5 | Success criteria and the Gate 2 date? | Hypothesis / Verification method / Success criteria, timeline, GATE2 date |
| FAQ 6 | Requests before Gate 2 and available resources? | — |

Gate cycle: Gate 1 — idea described; Gate 2 (≤ 3 months) — hypothesis tested with fake doors and manual pilots;
Gate 3 — minimum viable product; then scaling. Never invent stakeholder meetings: a role and its commitment, or
"meeting not held" and a date.

**The memo (`--format memo`)** — for the strategy of an existing product rather than defending a new one:
The memo combines Amazon (prose; goals → tenets → state of the business → lessons → priorities; FAQ in the
appendix; working-backwards press release) and the product-committee practice of large marketplaces (approvals traffic light from analytics and finance,
traction and financial model, "what we need to discuss", next review date). Layout follows GOST 7.32: ABSTRACT
(5–15 keywords, ≤ 850 characters), CONTENTS, INTRODUCTION, numbered sections, CONCLUSION, REFERENCES ([N]),
APPENDIX A, B…

| Section | Committee question |
|---|---|
| INTRODUCTION | What is the problem, what do we propose, what decision do we ask for and at what cost? |
| 1 Press release | What does success look like for the customer? |
| 2 Goals · 3 Tenets | What changes in numbers by when; how do we settle priority disputes? |
| 4 State of the business · 5 Lessons | Market, competitors, segments, journey; what we know, got wrong, don't know |
| 6 Strategic priorities | Which option and why, what we build, which capabilities we need, in what order |
| 7 Traction and economics · 8 Metrics | What it brings, under which assumptions; how we know it works |
| 9 Risks · 10 What to discuss · 11 Next review | What can go wrong; the decision requested; when we return |

The document is written per the benchmark spec `knowledge/templates/en/SIX_PAGER_PROMPT.md` from the data pack
only. A good/bad walkthrough per block (market, segments, initiatives, tactics, plan, metrics) — the
`M-six-pager-etalon` map. The legacy
FAQ-1…6 format — `SIX_PAGER_PROMPT_FAQ.md` (projects with `six_pager_format: faq`).

## Procedure (agent)
1. 02/03/04/06 and calcs.json are ready; `pfs calc all` → Excel appendices.
2. `pfs export --six-pager` → data pack and skeleton with slots, traffic light, unit economics, tactics matrix, KPIs.
3. The `six-pager-writer` subagent fills the slots; loop `pfs check --six-pager` to 0 errors.
4. `pfs finish` → DOCX and PDF in GOST 7.32 layout (Times New Roman 12 pt, 1.5 spacing, margins 30/15/20/20 mm).

## Template / checklist
See `knowledge/templates/en/six_pager.md` and `SIX_PAGER_PROMPT.md`. Checklist:
- [ ] the introduction is self-sufficient: problem, proposal, the ask;
- [ ] goals as a table (baseline → target → date), 4–6 tenets "we choose X even when Y";
- [ ] options include keep-as-is and exit; the strongest objection is answered;
- [ ] initiative contribution = 100 %; the quarterly traction model matches Excel;
- [ ] risk register with early signals; next review date; ≥ 8 FAQ questions in appendix A.

## Typical mistakes
- "Beautiful prose without calculations": numbers without a model or source.
- An introduction retelling the market instead of stating the ask.
- A traffic light rewritten to "green" by hand despite open gaps and check errors.
- Detail in the body instead of appendices: the document grows beyond six pages.
- Metrics without a baseline and a date.

## Worked example
*Teaching example: the numbers are illustrative.*

Check a finished document with five reader questions. What do they ask for? "7.2 million and six people" is on page one. What if we refuse? The line is missing, add it: January customers will leave in February. Where does 3 pp come from? From break-even, not a forecast; reword it so it does not look like a promise. What have you disproved? The section is there. When will you stop? The date fell on a Sunday, move it. Nine pages of appendices are optional: every number in the text leads there. The main part takes 20 minutes, which is what the meeting gives at the start.

## When it does not fit
- The decision fits one page: write a page.
- There is no research yet: the document will hide emptiness behind form.
- The committee neither reads in advance nor gives time in the meeting.

## Quality criteria
- The request, sum, date and stop condition are on page one.
- One number is the same in every section.
- Authors name weak points before the committee does.
- The main part reads in 20 minutes.

## Questions that could change the decision
- What does each initiative contribute to the target metric and on what basis?
- What would make us drop an initiative (stop criterion)?
- Which number in the model is the most fragile, and what would confirm it most cheaply?

## Related maps
[[M-market-sizing]], [[M-traction-model]], [[M-unit-economics]], [[M-outcome-roadmap]], [[M-success-metrics]]

## Sources
- [Amazon, 2017 Letter to Shareholders](https://www.aboutamazon.com/news/company-news/2017-letter-to-shareholders)
- [The Amazon Working Backwards PR/FAQ Process - Working Backwards](https://workingbackwards.com/concepts/working-backwards-pr-faq-process/)

Links opened and checked on 31.12.2026.
