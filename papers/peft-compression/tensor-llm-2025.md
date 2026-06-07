---
title: "TensorLLM: Tensorising Multi-Head Attention for Enhanced Reasoning and Compression in LLMs"
authors: Yuxuan Gu, Wuyang Zhou, Giorgos Iacovides, Danilo Mandic
venue: IEEE IJCNN 2025
paper: https://arxiv.org/abs/2501.15674
tags: [LLM, compression, Tucker, MHA, reasoning, training-free, BERT, GPT]
---

## Summary

Applies Tucker decomposition to the Multi-Head Attention (MHA) weight tensors of LLMs **post-training, without any fine-tuning**. Achieves ~250× compression on MHA weights while simultaneously *improving* reasoning benchmark scores — the decomposition acts as a denoising step that removes low-signal components from over-parameterised attention heads.

## Problem

Prior LLM compression work (LoRA, GPTQ, SparseGPT) focuses almost exclusively on feed-forward (FFN) layers. MHA weights are equally large but under-explored from a tensor decomposition perspective.

## Method

**Multi-Head Tensorisation**
Stack the Q, K, V projection matrices across all heads into a single 3-mode tensor `W ∈ ℝ^{H×d×d}`. Apply Tucker decomposition (HOSVD initialised, then HOOI refined) to obtain a compressed representation `G ×₁ U_H ×₂ U_d ×₃ U_d'`.

**Why Compression Improves Reasoning**
Truncating to a low Tucker rank removes noise in the attention weight space (analogous to denoising via truncated SVD on matrices). The core tensor retains the dominant signal subspace. Empirically, this removes attention heads that contribute noise rather than signal.

**No Training Required**
The entire pipeline is a post-hoc algebraic operation. No labelled data, no gradients, no fine-tuning loop.

## Results

- Compression: ~250× on MHA weights (specific numbers depend on Tucker rank chosen).
- Reasoning: Consistent improvement on multiple benchmarks for both BERT-style (encoder) and GPT-style (decoder) models.
- Compatible with feed-forward compression methods — stacking both gives cumulative gains.

## Key Takeaways

- Training-free compression that *improves* reasoning is a strong result; warrants careful replication.
- The 250× figure is for MHA weights only; overall model compression is more modest.
- The denoising interpretation is the key conceptual contribution — worth exploring whether this applies to other transformer components.

## Connection to Other Papers

- Uses Tucker foundations from `surveys/kolda-2009-tensor-decompositions.md`.
- Tucker Attention (`attention/tucker-attention-2026.md`) provides a theoretical framework explaining *why* MHA is amenable to Tucker compression.
- FacT and EFFT (`peft-compression/fact-2023.md`, `peft-compression/efft-2023.md`) are related but target ViTs with fine-tuning rather than LLMs without.

## Questions to Investigate

- Does the reasoning improvement hold for larger models (7B+)?
- What is the effect on tasks beyond reasoning (generation quality, factuality)?
