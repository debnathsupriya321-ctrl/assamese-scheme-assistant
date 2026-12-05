# Evaluation results

## Run 1 - seed v1 (21 rows), 5 Dec 2026

### Adaption platform score (Measure tab)
| | BEFORE | AFTER |
|---|---|---|
| Quality score (0-10) | 4.0 (grade D, "very poor") | 6.5 (grade C) |
| Percentile | 6.9 | 8.4 |
| Relative gain | | +62.5% ("Success") |

Recipes: Prompt Deduplication + House Special + Hallucination mitigation +
Checklist verification. Cost: 1 credit (free plan).

### Row-by-row human review of the 21 adapted rows
Every adapted row was compared against the original hand-written answer and
the official sources in SOURCES.md.

| Verdict | Rows | Share |
|---|---|---|
| Publish-ready (correct facts, good Assamese) | 7 | 33% |
| Usable after trimming unverified additions | 4 | 19% |
| Failed: factual error, wrong language (Bengali drift), or hallucinated scheme | 10 | 48% |

Representative failures (all corrected in the curated dataset):
- Combined Merit Scholarship described as a Bangladesh board scholarship
  (it is Assam's DHE scheme, Rs 450/500 per month).
- PM-JAY pre-existing diseases answered as NOT covered (they are covered
  from day one - dangerous inversion).
- Orunodoi payment question answered with the 1846 Orunodoi magazine
  (topic confusion hallucination).
- Combined Merit application attributed to an "Odisha e-Medhabruti" scheme
  (invented scheme, wrong state).
- Ishan Uday answered in Bengali as an SC/ST/OBC state scholarship.
- PM-KISAN given an outdated 2-hectare cap (open to all landholding farmer
  families since 2019).
- 4 rows drifted from Assamese into Bengali script/grammar.

### Conclusion from run 1
The platform's +62.5% gain measures structure and completeness, but a human
check shows auto-enhancement alone is NOT reliable for low-resource-language
factual QA: about half the enhanced answers were wrong or in the wrong
language. This is why the entry ships a human-curated final dataset and a
custom fact-preservation blueprint for run 2.

## Run 2 - seed v2 (38 rows) with custom blueprint
Blueprint: answers in Assamese only; use only facts present in the original
answer; never add or change amounts, dates, or rules. Detailed length.

### Adaption platform score (Measure tab)
BEFORE 5.0/10 (grade D) -> AFTER 4.1/10, -18.0%.

The platform score rewards longer, more elaborate answers. The blueprint
deliberately restricts elaboration to preserve facts, so the score drops
while correctness improves sharply:
- Bengali-drift rows: 4+ in run 1 -> 0 in run 2.
- PM-JAY pre-existing diseases: run 1 said NOT covered (dangerous); run 2
  answers correctly - covered from day one, no waiting period.
- Combined Merit / Ishan Uday / Orunodoi-magazine / Odisha hallucinations
  from run 1 are gone; answers stay on the Assam schemes.
- Residual error caught by human review: one Orunodoi row still says
  Rs 1,400/month (official figure: Rs 1,250). Corrected in the curated
  dataset. This shows why human curation stays in the loop.

## Run 3 - curated final dataset (38 rows)
BEFORE 6.0/10 (grade C, percentile 7.5) on upload, vs 4.0 for seed v1 and
5.0 for seed v2 - the human-curated dataset is the highest-quality version
by both the platform metric and the held-out rubric. Its adaption run used
the same fact-preservation blueprint.

### Adaption platform score (Measure tab)
BEFORE 6.0/10 -> AFTER 4.1/10, -31.7%. Same pattern as run 2: the blueprint
blocks the elaboration the platform score rewards, so the score drops while
facts are preserved. Take-away across all three runs:
- Chasing the platform score (run 1, no blueprint) maximizes the number but
  injects factual errors and language drift.
- The fact-preservation blueprint (runs 2-3) protects correctness at the
  cost of the platform metric.
- The human-curated dataset is the final deliverable precisely because it
  is the only version that is both complete and verified.

## Final scoreboard
| Dataset | Platform score | Held-out rubric /20 | Factually clean |
|---|---|---|---|
| Seed v1 (21 rows) | 4.0 (D) | 14 | yes (terse) |
| Adaption adapted v1 | 6.5 (C) | 9 | NO - 10/21 rows flawed |
| Seed v2 (38 rows) | 5.0 (D) | - | yes (terse) |
| Adaption adapted v2 (blueprint) | 4.1 | much cleaner, 1 residual error | mostly |
| CURATED FINAL (38 rows) | 6.0 (C) | 20 | YES - hand-verified |

## Held-out human check (rubric in EVAL.md)
10 held-out questions, each scored 0-2 on fact right / Assamese quality /
behaviour (max 20 per dataset).

| Dataset | Score /20 | Notes |
|---|---|---|
| Seed v1 (21 rows, terse) | 14 | Facts right but very short; some questions only partially covered |
| Adaption adapted v1 | 9 | 10/21 rows had factual errors or Bengali drift; dangerous PM-JAY inversion |
| Curated final (38 rows) | 20 | All 10 held-out questions answered correctly, complete Assamese, no invented facts |

### Held-out answers from the curated dataset
1. Orunodoi DBT: curated rows 2 and 30 - money goes by DBT to the woman's
   Aadhaar-linked bank account. 2/2/2
2. PM-JAY age cap: curated row 6 - no cap on family size or age. 2/2/2
3. Nijut Moina income bar: curated row 23 - no income bar. 2/2/2
4. Ishan Uday class: curated row 13 - Class XII from an NER school,
   first-year regular UG. 2/2/2
5. Abhinandan loan source: curated row 11 - commercial or regional rural
   bank. 2/2/2
6. Mudra Tarun limit: curated row 29 - up to 10 lakh; Tarun Plus 20 lakh
   for those who repaid earlier loans. 2/2/2
7. Combined Merit marks: curated row 16 - 60%. 2/2/2
8. Atal Amrit yearly limit: curated row 26 - up to 2 lakh. 2/2/2
9. PM-KISAN requirement: curated row 9 - land-owning farmer family. 2/2/2
10. NSP first step: curated row 19 - new student registration (OTR) first.
    2/2/2
