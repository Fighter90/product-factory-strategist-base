---
id: M-data-privacy-check
lang: en
title: Personal data — a check before launch
area: risk
sources: ["EN mirror of the RU card M-data-privacy-check; source links are at the end of the card"]
stages: [sources, options, strategy, validation]
tags: [personal-data, privacy, consent, law, risk]
related: [M-risks, M-external-environment, M-genai-assistant-architecture, M-event-taxonomy, M-in-depth-interviews, M-gtm-market-entry]
---

# Personal data: a check before launch

## When to apply
An idea needs to collect, join or transfer information about people: a new form, call recording, recommendations, an external model, an analytics supplier. Use the card before mock-ups: a late finding changes the whole product. It helps to prepare questions for a lawyer and does not replace one.

## Essence
Personal data is everything that relates to a particular person or lets you identify them: not only a name and phone but also a device number, a voice recording, a rare combination of traits.

Five questions for every field: why; on what basis (consent, contract, law); who receives it; where it is stored; when it is deleted. A field without an answer to the first question is not collected.

Russia has law 152-FZ, residents of the European Union are covered by GDPR. They differ in detail, for example on storage location and transfer abroad, so entering a new country is a separate check.

Anonymised is not always safe: date of birth, district and gender together often point to one person.

## Procedure
1. List all fields and events, including those collected by third-party counters and models.
2. Answer the five questions for each. Remove what is not needed.
3. Mark special categories: health, biometrics, children, location, finance.
4. Draw the data path: from where, through whom, to where. Check contracts with every recipient.
5. Check the countries of storage and transfer and the rules on where data is recorded.
6. Write the consent in plain words. A separate consent for each separate purpose, with no boxes ticked in advance.
7. Think through people's rights: see, correct, delete, withdraw. Check that deletion reaches copies and suppliers.
8. Make a list of questions for a lawyer and conditions without which you must not launch.

## Template / checklist
`Field or event | Why | Basis | Who receives | Storage country | Period | Special category | Decision: take, remove, change`

- [ ] The product works for those who refused the optional part.
- [ ] Interview recordings have consent and a deletion date.
- [ ] Names and contacts do not go to an external model without a basis.
- [ ] A person who answers people's requests is named.

## Worked example
*Teaching example: the numbers are illustrative.*

A doctor booking service wants to send advice. Of 26 fields in the form booking needs 7, and the law requires 4 more. The other 15 were asked "for the future": the full date of birth became a year and the workplace was removed. The form became 1 minute 20 seconds shorter, and 74% finish it instead of 61%. Health complaints were going to an external analytics supplier inside event text: 3,100 records in a month. The transfer was stopped, deletion was requested and the launch of advice moved by three weeks. Finding this after launch would have meant notices to people and an inspection.

## When it does not fit
- There is no data about people, not even in logs and support records.
- An incident has already happened: the response procedure applies.
- You need a legal opinion, not preparation for one.

## Quality criteria
- Every field has a purpose and a period.
- All recipients are listed.
- Questions for the lawyer are specific and answers are recorded with a date.
- Deletion was checked on a real record.

## Typical mistakes
| Mistake | What it leads to | The right way |
|---|---|---|
| Collect everything and sort it out later | Risk without benefit | Do not collect a field without a purpose |
| One consent for everything | It may be found invalid | Separately, by purpose |
| Forgetting third-party counters | A leak that bypasses you | Check outgoing requests |
| "We anonymised it" | A person is recognised by a combination | Check rare combinations |

## Questions that can change the decision
- What breaks if this field is not collected?
- How would a person feel on learning who got their data?
- Can the task be solved without leaving the person's device?

## Related maps
[[M-risks]], [[M-external-environment]], [[M-genai-assistant-architecture]], [[M-event-taxonomy]], [[M-in-depth-interviews]], [[M-gtm-market-entry]]

## Sources
- [Federal Law No. 152-FZ on Personal Data (in Russian) — President of Russia](http://www.kremlin.ru/acts/bank/24154)
- [What is GDPR, the EU’s new data protection law? - GDPR.eu](https://gdpr.eu/what-is-gdpr/)
- [AI Risk Management Framework — NIST](https://www.nist.gov/itl/ai-risk-management-framework)

Links opened and checked on 31.12.2026.
