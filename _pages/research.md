---
layout: single
title: "Research & Projects"
permalink: /research/
author_profile: true
---

Evaluating Generative AI on Fragmentary Latin Literary Criticism
------
*Jan. 2025 – present · with Pramit Chaudhuri and Joseph Dexter (UT Austin) · presented at iGAIAS 2026; submitted for publication*

* Benchmarked 16 LLMs from six providers (2026) against human-annotated responses from three 2024 models on graduate-seminar tasks, using a rubric of error and invention (hallucination) flags plus six-point plausibility, originality, and holistic ratings.
* Found rapid capability gains: no 2024 model reliably attributed any of four unlabeled fragments, while 10 of 16 models in 2026 identified at least three, and a low-cost model matched the most expensive one.
* Developed a method for reading chain-of-thought reasoning traces as evidence, showing that models sometimes present claims drawn from scholarship as original, which exposes a limit of standard originality scoring.

Text Authorship Identification (Master's Thesis)
------
*Aug. 2026 – present · UCLA · advisor: Guido Montúfar*

* Built a closed-set authorship classifier for 10 Latin poets combining LatinCy stylometric features and LatinBERT embeddings with attention pooling.
* Diagnosed and fixed two data-leakage bugs: a randomized-search cross-validation leak that inflated accuracy by 20+ points, and chunk-adjacency leakage across train/test splits.
* Leave-one-work-out evaluation shows embedding-based accuracy falling from 97% to 59% once shared poem content is removed, separating stylistic signal from topic memorization.
* Extending the thesis to human vs. AI authorship with the EditLens (ICLR) benchmark ([fork](https://github.com/AbhinavR314/EditLens)): a paraphrase-attack pipeline rewrites documents with a local LLM (Qwen2.5), screens outputs for similarity, length change, and invented names, and re-scores them to test how paraphrasing shifts AI-detector scores.
* Designing a ~30-person human paraphrase study on matched human/AI document pairs, with a reproducible assignment script, to produce test data for a model that recovers original text from paraphrases.

Bilingual Homophonic Wordplay in Ovid's *Metamorphoses*
------
*Sept. 2024 – present · with Pramit Chaudhuri and Joseph Dexter · manuscript in preparation*

* Built a Python pipeline to detect Greek–Latin homophonic puns systematically, where they had previously been found only through individual close readings.
* Transliterated five Greek epics (35.5K lines, 251K words) and normalized the *Metamorphoses* (12K lines) for spelling variants and elision.
* Searched for Greek words spanning Latin word boundaries, filtered morphological coincidences, and ranked 6,897 candidates on a 1–5 plausibility scale.
* Validated by independently recovering a published pun (Levitan, *Aen.* 1.37); shortlist review surfaced two new candidate puns.

[LLM Verification via Weak-Verifier Aggregation](https://github.com/AbhinavR314/WEAVER)
------
*Jan. 2026 – Apr. 2026 · UCLA · advisor: Xiaowu Dai*

* Applied the Weaver weak-supervision verifier ensemble to five new reasoning benchmarks (LSAT-AR/LR/RC, SAT-English, LogiQA; 100 problems × 32 samples each), reaching 82% top-1 selection accuracy on SAT-English against a 96% best-of-32 ceiling.
* Built a covariance-aware variant that learns an offset to penalize correlated verifiers; it performed on par with base Weaver across all five benchmarks (within noise at n = 100).

[Latin Poetic Meter Classification](https://github.com/AbhinavR314/LatinPoetryClassification)
------
*Oct. 2024 – May 2025 · UT Austin*

* Built a 21-class meter classifier on the Pedecerto corpus (86 texts, ~130K expert-scanned lines), comparing Naive Bayes, Random Forest, and LightGBM, with a multilingual BERT prototype.
* Caught train/test leakage (oversampling before splitting duplicated 93.6% of test lines and inflated accuracy to 95%); with held-out-text cross-validation, bag-of-words features add only ~2 points over an 84.5% majority baseline.

Classics Retrieval-Augmented Generation (RAG) Pipeline
------
*May 2024 – Aug. 2024*

* Built a local RAG pipeline over a 647-page textbook (2,400+ chunks, 4,096-dim embeddings) with hybrid BM25 + vector retrieval, cross-encoder reranking (top-15 → top-5), and an LLM fact-verification pass to generate source-grounded quizbowl questions.
