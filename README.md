---
license: other
license_name: indohealthnlpcommercial
license_link: LICENSE
language:
- ar
task_categories:
- text-generation
- question-answering
tags:
- medical
- arabic
- instruction-tuning
- ncd
- healthcare
- llm
pretty_name: QA NCD Arabic Vol.2 — Free Sample
size_categories:
- n<1K
---

# QA NCD Arabic Vol.2 — Free Sample (150 rows)

Free sample of **IndoHealth-NLP QA NCD Arabic Vol.2**, a medical
instruction-tuning dataset for Non-Communicable Diseases (NCD) in Arabic:
diabetes, hypertension, cardiovascular/stroke, chronic kidney disease (CKD),
obesity/MASLD, and respiratory diseases. Each row is one
instruction–output pair: a patient asks a nurse ("يا ممرضة") in an Arabic
dialect (Egyptian, Levantine, Gulf), and a nurse educator answers in
Modern Standard Arabic (Fusha).

**Full dataset (3,500 pairs, $39):** https://3929431511879.gumroad.com/l/QANCDArabicVol2

## What's inside

- 150 rows sampled from the full 3,500-row dataset (stratified by cluster
  and dialect, seed 20261127)
- Format: JSONL — fields: `system`, `instruction`, `output`,
  `metadata` (`pmid`, `disease_tag`, `klaster`, `dialek`,
  `gender_pasien`, `n_retry`, `gate_fails`, `critic`, `critic_reasons`, `R`)
- Instructions in Arabic dialects (Egyptian / Levantine / Gulf),
  outputs in clinical Modern Standard Arabic (Fusha)
- NCD-focused: diabetes, hypertension, cardiovascular, CKD,
  obesity/MASLD, respiratory

Sample composition (150 rows):

| Cluster | Rows |
|---|---|
| Diabetes | 30 |
| Hypertension | 31 |
| Cardiovascular | 30 |
| CKD | 23 |
| Obesity | 18 |
| Respiratory | 18 |

| Dialect | Rows |
|---|---|
| Egyptian (Mesir) | 52 |
| Levantine (Syam) | 49 |
| Gulf (Teluk) | 49 |

Full dataset statistics (3,500 rows): Diabetes 704, Hypertension 721,
Cardiovascular 702, CKD 532, Obesity 424, Respiratory 417; dialects
Egyptian 1,184 / Gulf 1,157 / Levantine 1,159; average instruction
34.0 words, average output 165.7 words.

## How the data was made

Question–answer pairs were generated from PubMed abstracts (NCD topics)
and checked with automatic critic gates plus human (Muse) cross-checks
per batch. An independent final audit of 150 rows (65 highest-risk +
85 stratified random) found 131 pass, 19 need fixes, 0 fatal; all 19
were fixed and verified. A targeted sweep of the remaining Stage-4 rows
(445 rows) fixed 60 more rows; no fatal issues remain.

**Data provenance:** the QA pairs are model-generated from published
PubMed abstracts. They are NOT real patient records and contain no
personal health information.

## Intended use

Supervised fine-tuning (SFT) and LoRA training of Arabic medical LLMs;
Arabic medical chatbots; clinical NLP research for MENA healthcare.

## License

Same terms as the full product: commercial use allowed, redistribution
prohibited. See `LICENSE` (custom license `indohealthnlpcommercial`).

## Medical disclaimer

The answers in this dataset are health education, not a diagnosis or a
prescription. They are not a substitute for professional medical advice.
Always consult a qualified healthcare professional.

## Contact

IndoHealth-NLP — Medical Knowledge • AI • Better Health
