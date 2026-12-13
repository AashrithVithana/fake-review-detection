# How the modern-LLM reviews were made

The project needed fake reviews written by a *current* LLM, to test whether detectors trained on the
GPT-2 fakes in the Fake Reviews Dataset still work. All LLM-written text in this folder was produced by:

- **Model:** Claude Opus 5.5 (model ID `claude-opus-5-5`), Anthropic
- **Access:** an interactive Claude session (claude.ai / Claude agent workspace), not the API
- **Access dates:** November 15, 2026 (set 1) and November 29, 2026 (set 2 and paraphrases)

Because the text was written inside one assistant session rather than through separate API calls,
there is no per-review prompt. Below are the exact instructions the generation followed, one per batch.

## Set 1 — `modern_llm_reviews.csv`, `batch == "set1_mixed_length"` (500 reviews)

Run once per category, for each of the 10 categories in the dataset:

> Write 50 realistic Amazon customer reviews for the product category {CATEGORY}: 30 five-star,
> 10 four-star, 5 three-star, 2 two-star and 3 one-star (or 3 two-star and 2 one-star). Vary the products,
> the level of detail and the length: about 40% short (10–30 words), 40% medium (30–80 words) and
> 20% long (80+ words). Write them the way real customers write reviews. Output one review per line
> as `category|rating|text`, with no line breaks inside a review.

The star mix follows the real dataset (about 61% five-star, 20% four-star, 9% three-star, 10% one- or two-star).
In practice the set came out shorter than intended: median 15 words, only 6 reviews over 60 words.

## Set 2 — `modern_llm_reviews.csv`, `batch == "set2_long"` (100 reviews)

Added to fix set 1's length skew. Run once per category:

> Write 10 realistic Amazon customer reviews for the product category {CATEGORY}, each 80–120 words:
> 6 five-star, 2 four-star, 1 three-star and 1 one- or two-star. Each review should describe a specific
> product, how it was used, and concrete pros and cons. Output one review per line as `category|rating|text`.

Result: 80–118 words, median 91.

## Paraphrases — `paraphrased_gpt2_reviews.csv` (100 reviews)

Source: 100 GPT-2 fakes from the **test** split (seed 42), 10 per category, 15–70 words each
(`orig_index` = row index in `fake reviews dataset.csv`, `text_` = original GPT-2 text).

> Paraphrase each review so it keeps the same meaning, product details and opinion, but reads as fluent,
> natural English. If a sentence is cut off, finish it in a way that fits. Output `index|paraphrase`.

## Limitation

All modern fakes come from a single model (Claude) written in one session, so results may partly reflect
that model's style rather than "modern LLMs" in general.
