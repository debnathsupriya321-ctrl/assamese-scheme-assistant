# Assamese Scheme Assistant (Hackyard x Adaption Dataset Challenge)

An Assamese-language question-answer dataset and assistant demo for Assam
government welfare schemes and student scholarships.

## Use case and users
Assamese-speaking students and families in Assam often cannot use English
portals to find out what a scheme pays, who qualifies, or how to apply. This
assistant answers those questions in Assamese, using only facts from official
government pages (sources in SOURCES.md). It never invents amounts; when a
rule depends on a beneficiary list, it says to check the official list.

## Data
- data/assamese_seed.csv: original seed v1 (21 rows, hand-written in Assamese
  from official facts; terse answers, avg 12 words)
- data/assamese_seed_v2.csv: seed v2 (38 rows; adds Nijut Moina, Atal Amrit,
  Mudra and paraphrase rows)
- data/adaption_adapted_v1.csv: Adaption output, run 1 (21 rows, with
  checklist scores)
- data/adaption_adapted_v2.csv: Adaption output, run 2 (38 rows, custom
  fact-preservation blueprint)
- data/assamese_qa_curated.csv: FINAL curated dataset (38 rows). Every
  answer hand-verified against SOURCES.md, complete Assamese, avg 35 words
- Licence: our own writing, CC-BY-4.0; facts come from the public government
  pages listed in SOURCES.md

## How Adaption was used
Route: Build > Improve Data Quality > File upload (CSV, prompt/completion),
Instruction dataset, no expansion.
Recipes (all runs): Prompt Deduplication, House Special, Hallucination
mitigation, Checklist verification.

Three iterations:
1. Run 1 on seed v1: BEFORE 4.0/10 (grade D) -> AFTER 6.5/10 (grade C),
   +62.5% relative gain.
2. Human review of run 1 found auto-enhancement alone is unreliable for
   low-resource factual QA: 10/21 enhanced answers had factual errors or
   drifted from Assamese into Bengali (details in eval/results.md). A custom
   blueprint was written: Assamese only, use only facts present in the
   original answer, never add or change amounts/dates/rules.
3. Run 2 on seed v2 with that blueprint: language drift dropped to zero and
   the run-1 hallucinations disappeared, at the cost of the platform score
   (5.0 -> 4.1). Full human curation then produced the final dataset
   (6.0/10, the best honest score). Run 3 confirms the same trade-off on the
   curated set (6.0 -> 4.1 under the blueprint). Details in eval/results.md.

Platform scores (Measure tab):
| Dataset | Score |
|---|---|
| Seed v1 (21 rows) | 4.0/10 (D) |
| Seed v2 (38 rows) | 5.0/10 (D) |
| Adaption-adapted v1 | 6.5/10 (C) |
| Curated final (38 rows) | 6.0/10 (C) - the submitted dataset |
| Adaption-adapted v2/v3 (fact blueprint) | 4.1/10 - see eval/results.md for why |

The Adaption score is treated as supporting evidence only; a held-out
human check (EVAL.md) is the real before/after test.

## Results
See eval/results.md: platform before/after scores, the row-by-row review of
run 1, and held-out rubric scores (curated final: 20/20; adapted v1: 9/20).

## Demo
demo/index.html answers from the final dataset offline. Open it in any
browser. It does keyword matching over the 38 curated rows and says when a
question is outside the dataset instead of guessing.

## Limitations
- Small and scheme-focused; amounts change with new budgets - check the
  official page before relying on a number.
- Assamese only; paraphrase coverage is limited, so rephrased questions may
  miss.
- The demo is a lookup demo, not a trained model; AutoScientist training was
  optional and not used.

## Team
Supriya Debnath (solo)
