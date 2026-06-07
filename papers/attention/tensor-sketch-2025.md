---
title: "Tensor Sketch: Fast and Scalable Polynomial Kernel Approximation"
authors: Ninh Pham, Rasmus Pagh
venue: KDD 2013 (extended version arXiv 2025)
paper: https://arxiv.org/pdf/2505.08146
tags: [sketching, kernel-methods, random-features, polynomial-kernel, scalability]
---

## Summary

Introduces **Tensor Sketch** — a random feature map that approximates polynomial kernels in `O(n(d + D log D))` time using the convolution theorem (FFT). The 2025 arXiv version is a corrected and extended rewrite of the KDD 2013 original, fixing a variance bound that was wrong in the original and adding new theoretical guarantees.

## Problem

Polynomial kernels `k(x,y) = (xᵀy + c)^p` capture higher-order feature interactions but are expensive: naively computing them requires expanding to `O(d^p)`-dimensional feature vectors, which is impractical for `d > 1000, p > 2`.

## Method

**Tensor Sketch Construction**
- Represent the degree-p polynomial feature map implicitly via `p` random hash functions `h₁,...,hₚ : [d] → [D]` and sign functions `s₁,...,sₚ : [d] → {±1}`.
- The sketch of `x` is the element-wise product of `p` count sketches, computed via convolution in the frequency domain using FFT.
- Time: `O(pd + D log D)` per sample. Space: `O(D)`.

**Why It Works**
The convolution of count sketches is an unbiased estimator of the polynomial kernel, with variance bounded as `O(||x||^{2p} ||y||^{2p} / D)`. The 2025 revision tightens this bound.

## Key Takeaways

- Tensor Sketch is the practical building block for scalable polynomial kernel SVMs and kernel-approximated attention.
- The FFT-based computation is essentially free relative to the downstream learning task.
- Directly connected to random feature methods for attention (Performer, Random Features for Attention).

## Connection to Other Papers

- The polynomial kernel viewpoint connects to Tucker Attention (`attention/tucker-attention-2026.md`): both are about efficiently representing higher-order feature interactions in attention.
- Cichocki et al. (`surveys/cichocki-2015-signal-processing.md`) discuss compressed sensing and sketching as compatible with tensor decompositions.

## Why the 2025 Revision Matters

The original KDD 2013 paper had an incorrect variance bound that propagated into citations for a decade. The 2025 version is the authoritative reference. Cite the arXiv 2025 version if you build on the theory.
