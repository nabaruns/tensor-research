---
title: "Tensor Networks Meet Neural Networks: A Survey and Future Perspectives"
authors: Maolin Wang, Yu Pan, Zenglin Xu, Guangxi Li, Xiangli Yang, Danilo Mandic, Andrzej Cichocki
venue: arXiv 2023
paper: https://arxiv.org/pdf/2302.09019
tags: [survey, tensor-networks, transformers, LLMs, CNNs, RNNs, GNNs, quantum]
---

## Summary

The most up-to-date survey on the intersection of tensor networks and modern deep learning. Coins the term **tensorial neural networks (TNNs)** and organises the field along two axes: (1) tensor methods for *data* (multi-source fusion, compression, multimodal pooling) and (2) tensor methods for *model architecture* (weight parameterisation, training efficiency).

## Taxonomy

### Data-side TNNs
- **Multi-source fusion**: Bilinear pooling, Multimodal Tucker Fusion — higher-order correlations between input modalities.
- **Multimodal pooling**: Compact Bilinear, Tensor Sketch pooling — approximations that preserve expressivity while keeping feature dimension manageable.
- **Data compression**: Tensorising inputs before processing to exploit redundancy.
- **Multi-task training**: Shared tensor cores across tasks, per-task factor matrices.
- **Quantum data processing**: Quantum-inspired tensor contractions for density-matrix style representations.

### Model-side TNNs
- **CNNs**: CP/Tucker factorisation of convolutional kernels (early compression work by Lebedev et al., Jaderberg et al.).
- **RNNs**: TT-RNN — replaces large weight matrices with TT-cores, enabling exponentially more parameters at constant storage.
- **Transformers / LLMs**: Weight tensorisation of Q/K/V projection matrices; directly connects to FacT, EFFT, TensorLLM in this repo.
- **GNNs**: Tensor-network message passing.
- **Quantum NNs**: MPS / MERA circuits as neural architectures.

## Key Takeaways

- TT and Tucker are the two dominant network types for practical deep-learning integration.
- The survey explicitly flags the Transformer/LLM space as the most active frontier as of 2023 — all three papers in `peft-compression/` are post-survey confirmations of this prediction.
- Toolboxes listed: TensorLy, T3F, Quimb — important for implementation.

## Why Read It

Best bird's-eye view of the entire field. Read this after the two foundational surveys to see *where* tensor methods are being applied in modern deep learning and which architectural choices are most promising.
