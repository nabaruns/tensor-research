---
title: "Tucker Attention: A Generalization of Approximate Attention Mechanisms"
authors: Timon Klein, Jonas Kusch, Sebastian Sager, Stefan Schnake, Steffen Schotthöfer
venue: ICML 2026
paper: https://arxiv.org/abs/2603.30033
tags: [attention, Tucker, MHA, GQA, MLA, transformers, parameter-efficiency]
---

## Summary

Proposes **Tucker Attention**: a unified framework that casts the weight tensors of self-attention through a Tucker decomposition lens. The key insight is that existing efficient attention variants — Multi-Head Attention (MHA), Grouped-Query Attention (GQA), and Multi-Head Latent Attention (MLA) — are all **special cases** of this single Tucker factorisation, distinguished only by which modes are compressed and to what rank.

## Problem

The KV-cache memory bottleneck and the proliferation of ad-hoc efficient-attention variants (GQA in LLaMA, MLA in DeepSeek) without a principled unifying theory.

## Method

**Tucker Decomposition of Attention Weights**
Stack all query/key/value projection matrices across heads into a 3-mode weight tensor `W ∈ ℝ^{H×d_in×d_out}` (heads × input-dim × output-dim). Apply Tucker: `W ≈ G ×₁ U_H ×₂ U_in ×₃ U_out` where G is a compressed core and the U matrices are factor matrices per mode.

**Recovering Existing Methods as Special Cases**
- MHA: full-rank in all modes (no compression).
- GQA: U_H has repeated rows (grouped heads), compressing the head mode.
- MLA: low-rank in the KV projection, compressing the d_out mode.
- Tucker Attention: free to compress any combination of modes independently.

**Practical Result**
An order of magnitude fewer parameters than GQA/MLA for comparable validation loss on language modelling and vision transformer benchmarks. Compatible with Flash-Attention and RoPE out of the box.

## Key Takeaways

- Tucker Attention is primarily a **theoretical contribution** — it gives language to compare and design attention mechanisms, not just a new variant.
- The rank in each mode is a hyperparameter; empirical optimal ranks are reported and are much lower than full-rank, suggesting current MHA is heavily over-parameterised.
- Directly builds on Tucker decomposition theory from Kolda & Bader (see `surveys/kolda-2009-tensor-decompositions.md`).

## Connection to Other Papers

- Uses the Tucker machinery from `surveys/kolda-2009-tensor-decompositions.md`.
- Complementary to TensorLLM (`peft-compression/tensor-llm-2025.md`), which applies Tucker to MHA weights post-training rather than at architecture design time.

## Questions to Investigate

- How does Tucker Attention interact with quantisation (QAT/PTQ)?
- Does the theoretical unification extend to Multi-Query Attention (MQA)?
