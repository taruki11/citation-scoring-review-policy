# How Citation Scoring Changes Review Policy Selection in Retrieval-Augmented Question Answering

**Zixiang Wang**  
School of Mathematics and Statistics, Huazhong University of Science and Technology

*Manuscript submitted to Knowledge and Information Systems (KAIS), 2026.*

## Overview

Retrieval-augmented question-answering systems increasingly revise their first answer before showing it to users. Whether revision helps — and which review policy is best — is ill-posed without specifying the citation-scoring contract. On identical outputs, standard automatic metrics can invert both the verdict on review and the optimal policy choice.

This study isolates the effect: it freezes each model's initial answer on four question-answering benchmarks across three model configurations, and branches six review policies from identical snapshots.

## Key findings

- **Scoring rules change policy selection.** Exact-match and coverage-based citation contracts move in opposite directions in 6 of 12 benchmark–model settings and select different optimal policies on identical outputs.
- **Selection mismatch is asymmetric.** Choosing under the opposite contract costs most in the fine-tuned configuration; zero-shot configurations show much smaller policy-choice sensitivity.
- **Miscalibration is two-sided.** A blinded human audit of citation-only exact-match losses finds that exact matching penalizes predominantly harmless or useful additions, while lenient coverage admits irrelevant or misleading sources.

## Scope

Analyses beyond the pre-registered HotpotQA anchor are exploratory. The paper argues for reporting both citation contracts, their optimal policies, and bidirectional selection losses.

## Status

Manuscript submitted to *Knowledge and Information Systems* (KAIS), 2026. This repository is a short research summary; the manuscript, code, and data are not included.

## Contact

Zixiang Wang · [@taruki11](https://github.com/taruki11)

---

© 2026 Zixiang Wang. Shared for reading and discussion.
