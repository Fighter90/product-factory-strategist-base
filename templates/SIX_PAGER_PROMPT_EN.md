# Prompt spec: strategy memo (six-pager) — narrative-memo format, GOST 7.32 layout

> 🇷🇺 Русская версия: knowledge/templates/SIX_PAGER_PROMPT.md
> Canonical prompt for the `six-pager-writer` subagent (`pfs export --six-pager` builds the data pack and the
> slot skeleton → the writer writes → `pfs check --six-pager` until 0 errors). The legacy FAQ-1…6 format —
> `SIX_PAGER_PROMPT_FAQ.md` (projects with `six_pager_format: faq`).

## Where the format comes from

- **Amazon narrative memo.** Prose instead of slides, ~6 pages of body, unlimited appendices. Order:
  introduction → goals → tenets → state of the business → lessons learned → strategic priorities; FAQ in the
  appendix. Read silently at the start of the meeting, so it must be self-sufficient. Working-backwards press
  release (PR/FAQ).
- **6-pager for product committee reviews.** Adds an approvals "traffic light" (analytics confirms product numbers,
  finance confirms financials; red/amber/green), summary, press release, scaling plan, quarterly traction model,
  financial model, "what we need to discuss", user feedback, risks, "when is the next review".
- **GOST 7.32-2017 layout.** Structural elements ABSTRACT, CONTENTS, INTRODUCTION, CONCLUSION, REFERENCES,
  APPENDIX A… in capitals, centred; body sections numbered "4", "4.1" without a trailing dot; tables captioned
  "Table N — Title" above, left; references numbered in square brackets in order of first mention; abstract with
  volume, 5–15 KEYWORDS in capitals and ≤ 850 characters of text. DOCX/PDF typesetting (Times New Roman 12 pt,
  1.5 spacing, 1.25 cm indent, margins 30/15/20/20 mm, centred page number, no number on the title page) is done
  by `pfs finish` / `pfs docx`.

## Structure (headings verbatim)

`## ABSTRACT` · `## APPROVALS TRAFFIC LIGHT` (computed) · `## CONTENTS` (computed) · `## INTRODUCTION` ·
`## 1 Press release` · `## 2 Goals` (table Goal | Metric | Today | Target | Date | Basis) · `## 3 Tenets` (4–6
items "We choose X even when Y") · `## 4 State of the business` (4.1 Market and trends · 4.2 Competitors and
alternatives · 4.3 Segments and user jobs · 4.4 Today's user journey and barriers) · `## 5 Lessons learned` ·
`## 6 Strategic priorities` (6.1 Options considered and the choice · 6.2 Value proposition and tomorrow's journey ·
6.3 Initiatives and tactics · 6.4 Required capabilities · 6.5 Roadmap and initiative contribution) ·
`## 7 Traction model and economics` (7.1 Traction model · 7.2 Unit economics · 7.3 Scenarios and sensitivity) ·
`## 8 Success metrics and validation plan` · `## 9 Risks` · `## 10 What we need to discuss` ·
`## 11 Next review` (date YYYY-MM-DD) · `## CONCLUSION` · `## REFERENCES` · `## APPENDIX A Questions and answers
(FAQ)` (≥ 8 questions, `###` each) · `## APPENDIX B Excel models` · further appendices as needed.

Body (INTRODUCTION…CONCLUSION, tables excluded) ≤ 3,800 words. Detail lives in tables, calculations and
appendices, not in padded prose. Per-section depth requirements are identical to the Russian spec.

## Content rules

1. Every number has a footnote [^N] or is marked as an assumption; synthetic respondents yield hypotheses only.
2. Data → reasoning → calculation (formula → substitution → result) → "**Conclusion (inference):** …".
3. Ranges instead of false precision; the conservative bound in calculations.
4. No working-document IDs (0x_*.md, Q1…, H1…, M1…, WBS, bare D###).
5. Plain English per `STYLE_EN.md`; numbers `1,234.5`; no Cyrillic.
6. References: `[^N]: Title / publisher. — Date. — URL: … (accessed DD.MM.YYYY). — **S###**, evidence grade X.`
7. Never edit the traffic light by hand; amber and red lines are addressed in section 10.
8. Write in English from the data pack — never translate the Russian memo, never paste RU text, and never leave
   the `[RU source — translate]` marker.
9. Editor pass (`editor` subagent, `STYLE_EN.md`): 3 sampled sections must score ≥ 4/5 on "reads like it was
   written in English by a native speaker".
