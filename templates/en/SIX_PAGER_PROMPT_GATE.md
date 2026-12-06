# Prompt spec: the Gate 1 6 Pager ("6 questions to defend a new project")

> The canonical prompt the `six-pager-writer` subagent follows for the product-portfolio review at Gate 1
> (`pfs export --six-pager` builds the data package and skeleton → the writer fills the slots →
> `pfs check --six-pager` until 0 errors). Default format for new projects (`six_pager_format: gate`).
> Change this file first, then `tools/pfs/memo.py → build_gate` and `config/quality_gate.json →
> sixpager.gate / sections_gate`. The GOST memo — `SIX_PAGER_PROMPT.md`; legacy FAQ-1…6 — `SIX_PAGER_PROMPT_FAQ.md`.

## Where the format comes from

The template a large marketplace's product committee uses to defend a new product, and a filled Gate 1
example (course "Business and product growth strategies", session 7). Gate cycle: before Gate 1 the idea is
described; before Gate 2 (no later than three months) the hypothesis is tested with fake doors and manual
pilots; before Gate 3 — a minimum viable product; then scaling. Before writing, pass the three lenses of
innovation — desirability, feasibility, viability; they are not part of the document but feed FAQ 1, 2 and 6.

## Structure (order is checked by `pfs check`)

1. **Header** table: Project · Frontman (PM) · Gate and review date ("Gate 1, YYYY-MM-DD") · Product
   development life time · Review result · Date.
2. **## Executive Summary** — purpose of the document and the approval requested; the product in one or two
   sentences and the effect in numbers with references. Under 220 words. Then "Table 1 — Readiness traffic light".
3. **## Press Release** — announcement on behalf of the company: headline, city and date, customer and partner
   problem, solution, leader quote, customer quote marked as a hypothesis.
4. **## FAQ 1** — problem, scale, addressable market (ranges with references), product idea; table
   `| Segment | Needs | Value proposition |`; a "Product vision" paragraph.
5. **## FAQ 2** — benefit, strategic fit, why now, cannibalisation; forecast table
   `| Metrics | Y1 | Y2 | Y3 | Total |` with `Output:` and `Input:` rows, excluding VAT, "not a budget";
   discovery and known costs. A year that cannot be computed is "estimate by Gate 2", never a made-up number.
6. **## FAQ 3** — table `| Stakeholder department | Whom you have spoken to | Concerns, takeaways, agreements |`
   (Other teams, Back office, Billing / Pricing, Customer Support, Sales, Marketing…). **Never invent meetings
   or names**: a role and its commitment, or "meeting not held" and the date it will be.
7. **## FAQ 4** — table `| Risks | Blocking/Non blocking* | Mitigation Plan |`, every risk marked; a note
   defining Blocking Risk under the table.
8. **## FAQ 5** — the simplest and fastest problem-solution-fit check; table
   `| Hypothesis | Verification method | Success criteria |`; a timeline table; `**GATE2 date:** YYYY-MM-DD`
   60–120 days after the Gate 1 date.
9. **## FAQ 6** — requests (people, budget excluding VAT, access), current resources, impact if not satisfied.
10. **## REFERENCES** — numbered in order of first mention.
11. **## APPENDIX A / B / C** — calculations, options considered with red-team objections, Excel models.

## Writing rules

- Plain English per STYLE_EN.md, no Cyrillic, numbers as `1,234.5`; written from the same data package, not
  translated from the RU version.
- Every number carries a reference; school parameters are marked "example", forecasts "forecast",
  inferences "inference". No invented market numbers.
- A "Table N — …" caption above every table; `pfs` renumbers them ("Table A.1" in appendices).
- Prose from Executive Summary to the appendices — up to 3,300 words excluding tables.
- No service IDs (D###, K###) in the text.
