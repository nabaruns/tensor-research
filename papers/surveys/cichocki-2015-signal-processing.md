---
title: "Tensor Decompositions for Signal Processing Applications: From Two-way to Multiway Component Analysis"
authors: A. Cichocki, D. Mandic, A-H. Phan, C. Caiafa, G. Zhou, Q. Zhao, L. De Lathauwer
venue: IEEE Signal Processing Magazine
paper: https://arxiv.org/abs/1403.4462
tags: [survey, signal-processing, CPD, Tucker, ICA, NMF, tensor-train]
---

## Summary

A practical, signal-processing-oriented complement to Kolda & Bader. Where Kolda focuses on mathematical foundations, Cichocki et al. emphasise **algorithmic recipes and real-world use cases** — blind source separation, multiway PCA, EEG/fMRI analysis, and large-scale machine learning. Covers Tensor Train (TT) decomposition more fully than Kolda, making it the better reference for modern neural network compression.

## Core Contributions

**From Matrix to Tensor: Why Bother?**
Multiway arrays break the curse of dimensionality by exploiting polynomial structure. CP and Tucker are shown to generalise canonical correlation analysis (CCA), ICA, NMF, and PCA — all within a single multilinear framework.

**Tensor Train (TT) / Matrix Product States (MPS)**
Represents a high-order tensor as a chain of 3-mode cores: `X[i₁,...,iₙ] ≈ G₁[i₁] G₂[i₂] … Gₙ[iₙ]`. The TT-rank controls compression. This is the form used most in neural weight compression (see `peft-compression/tensor-llm-2025.md`).

**Canonical Polyadic Decomposition (CPD)**
Restates CPD in signal-processing terms, highlights uniqueness conditions more concretely than Kolda, and gives practical ALS variants (damped, regularised, sketched).

**Compressed Sensing & Big Data**
Shows how random projections and sketching can be combined with tensor decompositions — a direct conceptual precursor to Tensor Sketch (see `attention/tensor-sketch-2025.md`).

## Key Takeaways

- TT decomposition is the workhorse for compressing high-dimensional weight tensors in LLMs.
- HOSVD / HOOI algorithms reviewed here are directly used in Tucker Attention.
- The ICA/BSS angle is less relevant for LLM work but useful if applying tensors to time-series or neuroscience data.

## Why Read It

Best paper for understanding **how decompositions plug into learning algorithms** rather than just existing as algebraic objects. Read after Kolda if you want the computational/applied perspective.
