---
title: "Tensor Decompositions and Applications"
authors: Tamara G. Kolda, Brett W. Bader
venue: SIAM Review 2009
paper: https://www.kolda.net/publication/TensorReview.pdf
tags: [survey, CP, Tucker, HOSVD, foundations]
---

## Summary

The canonical reference for tensor decompositions. Kolda and Bader provide a comprehensive treatment of the two dominant decomposition families — **CP (CANDECOMP/PARAFAC)** and **Tucker** — along with the multilinear algebra needed to reason about them. Written before the deep-learning era, it remains the best entry point for anyone building theoretical intuition.

## Core Concepts

**CP Decomposition**
Expresses a tensor as a sum of rank-1 outer products: `X ≈ Σ a_r ⊗ b_r ⊗ c_r`. The number of terms is the CP rank. Unlike matrix rank, computing exact CP rank is NP-hard in general, which motivates the approximate ALS (Alternating Least Squares) algorithms detailed in the paper.

**Tucker Decomposition**
Generalises the matrix SVD: `X ≈ G ×₁ A ×₂ B ×₃ C`, where G is a (typically smaller) core tensor and A, B, C are factor matrices. Captures correlations across modes that CP cannot. HOSVD (Higher-Order SVD) is the natural Tucker analogue of the SVD and provides a good initialisation.

**HOSVD**
Truncated singular-value decomposition applied mode-by-mode. Not the exact Tucker optimum but cheap and stable. Often used as a warm start for Tucker-ALS.

## Key Takeaways for Modern Work

- CP is the "low-rank matrix factorisation" of tensors; Tucker is the "compressed SVD."
- Uniqueness of CP under mild conditions (Kruskal's theorem) is a major advantage over matrix factorisation — no rotation ambiguity.
- Tucker core size controls the representational capacity independently per mode, which is directly exploited by Tucker Attention (see `attention/tucker-attention-2026.md`).
- The ALS algorithm introduced here still underlies most practical decomposition code.

## Why Read It

Provides the vocabulary — mode-$n$ product, $n$-rank, unfolding, matricisation — used by every other paper in this repo. Read sections 2–4 first, then revisit as needed.
