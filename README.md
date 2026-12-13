# Human or Machine? Detecting AI-Generated Product Reviews

COMP 4480 final project · Aashrith Vithana

Can a classifier tell whether a product review was written by a human or an AI, and does a detector trained on
older AI text (GPT-2) still work on text from a current LLM? Everything in the report and slides comes from one
notebook, `final_project.ipynb`.

## Folder contents

| Path | What it is |
| --- | --- |
| `final_project.ipynb` | All experiments, with saved outputs |
| `Project_Report.pdf` | Final report (4 pages) |
| `requirements.txt` | Pinned dependencies |
| `data/modern_llm_reviews.csv` | 600 reviews written by a current LLM (Claude Opus 5.5): set 1 (500, mixed length) + set 2 (100, long) |
| `data/paraphrased_gpt2_reviews.csv` | 100 GPT-2 test-set fakes and their LLM paraphrases |
| `data/generation_prompts.md` | Model, version, access dates and exact instructions used to generate the LLM text |
| `data/fake reviews dataset.csv` | **Not included — download it (step 2)** |

## Reproduce

**1. Install** (Python 3.11+; tested on Python 3.13, Linux, 2-core CPU, 8 GB RAM, no GPU):

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt` also installs spaCy's `en_core_web_trf` 3.8.0 (~460 MB), which provides the pretrained RoBERTa-base weights.

**2. Get the dataset.** Download the Fake Reviews Dataset (Salminen et al., 2022) from Kaggle
(<https://www.kaggle.com/datasets/mexwell/fake-reviews-dataset>) or OSF (<https://osf.io/tyue9/>) and save the CSV as
`data/fake reviews dataset.csv`. It should have 40,432 rows and the columns `category, rating, label, text_`.

**3. Run the notebook** (from this folder):

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=7200 final_project.ipynb
```

or open it in Jupyter and choose *Run All*.

**Runtime:** about 90 minutes on a 2-core CPU the first time, almost all of it computing RoBERTa embeddings
for the 41,000 reviews (no GPU needed; a GPU makes this step a few minutes). Embeddings are cached in `cache/`,
so later runs take about 5 minutes. Peak memory is about 3 GB.

## Experimental setup

- **Split:** stratified by label × category, 80/10/10 train/dev/test, `random_state=42`
  (32,345 / 4,043 / 4,044). Robustness check: seeds 0–4.
- **Model selection:** regularization strength `C` chosen on the dev set only; the test set is scored once per model.
- **Uncertainty:** 1,000-sample bootstrap 95% CIs for test macro-F1; Wilson 95% CIs for detection rates; mean ± SD over 5 splits.
- **Cross-generator test:** each fake set is paired with the same 500 unseen human test reviews (50 per category, `random_state=42`).

## Headline results (printed by the notebook)

| Result | Where in the notebook |
| --- | --- |
| Best baseline, TF-IDF words + chars + LR: **94.9%** test macro-F1 (95% CI 94.2–95.5) | Section 3 table |
| Main model, frozen RoBERTa-base + LR: **93.6%** (92.9–94.4); 5 splits: 95.0 ± 0.4 vs. 93.6 ± 0.3 | Section 3 |
| Trained on GPT-2 fakes, modern-LLM fakes caught: **17.2%** (TF-IDF), **25.4%** (RoBERTa); long modern fakes 1–2% | Section 4 |
| Paraphrased GPT-2 fakes caught: 94% → 64% (TF-IDF), 92% → 63% (RoBERTa) | Section 5 |
| 65% of GPT-2 fakes end mid-sentence (9% of human, 0% of modern reviews) | Section 7 |

## Notes and honest caveats

- The proposal planned to fine-tune DistilBERT. The compute environment had no GPU and no access to the Hugging Face hub,
  so the main model is a **frozen** RoBERTa-base encoder (from spaCy `en_core_web_trf`) with a logistic-regression head.
- All modern-LLM fakes and paraphrases come from one model (Claude Opus 5.5); see `data/generation_prompts.md`.
- 3 test-set texts also appear in the training set (exact duplicates in the original dataset); they were left in.
