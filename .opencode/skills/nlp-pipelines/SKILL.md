---
name: nlp-pipelines
description: Use when building NLP systems: classification, NER, embeddings, summarization, text cleaning, multilingual text.
---

# Nlp Pipelines

## Rules
1. Define the task and metric first (classification F1, NER entity-level F1, retrieval recall@k).
2. Start with a strong baseline (TF-IDF + linear model, or a pretrained transformer) before custom architectures.
3. Clean minimally and consistently: normalize Unicode, whitespace, and case only where it helps; keep identical preprocessing at train and inference.
4. Use the tokenizer that matches the model; respect max sequence length (truncate or chunk deliberately).
5. For multilingual and Urdu/Roman-Urdu text, pick multilingual models and test transliteration and mixed-script input.
6. Split data without leakage; review label quality and class imbalance.
7. Use embeddings plus a vector index for semantic search; evaluate retrieval separately from generation.
8. Inspect errors by category before tuning; report per-class metrics.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
