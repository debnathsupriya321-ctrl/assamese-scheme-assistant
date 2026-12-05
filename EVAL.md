# Before/after evaluation method

## Platform score
Adaption Measure tab quality score, before vs after the recipe run
(Prompt Deduplication + House Special + Hallucination mitigation + Checklist verification).

## Held-out human check (rubric)
10 held-out questions NOT in the training rows, asked against the dataset.
Each answer is scored 0-2 on:
- Fact right: matches the official source (see SOURCES.md)
- Assamese quality: understandable, correct script and grammar
- Behaviour: answers the question asked, does not invent amounts or rules

Held-out questions:
1. অৰুণোদৈৰ ধন বেংকত নাহে গৈ ক'ত পাম? (DBT to the woman's bank account)
2. PM-JAY ত কোনো বয়সৰ সীমা আছে নে? (No age or family-size cap)
3. নিজুত মইণা পাবলৈ পৰিয়ালৰ আয় কিমান হ'ব লাগে? (No income bar)
4. ঈশান উদয় পাবলৈ কোন শ্ৰেণী পাছ কৰিব লাগে? (Class XII from an NER school, first-year regular UG)
5. অভিনন্দনৰ বাবে ক'ৰ পৰা ঋণ ল'ব লাগে? (Commercial or regional rural bank)
6. মুদ্ৰা তৰুণত কিমানলৈ ঋণ পাম? (Up to 10 lakh; Tarun Plus up to 20 lakh)
7. সংযুক্ত মেধা বৃত্তি পাবলৈ কিমান নম্বৰ লাগে? (60%)
8. অটল অমৃতত বছৰি কিমান পাম? (Up to 2 lakh)
9. PM-KISAN পাবলৈ কি লাগে? (Land-owning farmer family)
10. NSP ত আবেদনৰ আগতে কি কৰিব লাগে? (New student registration first)

Scores recorded in eval/results.md after each run.
