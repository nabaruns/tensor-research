# Tensor Research

Reading list and review notes on tensor methods for deep learning — decompositions, attention, and parameter-efficient fine-tuning.

---

## Repository Structure

```
papers/
  surveys/          — foundational and broad survey papers
  attention/        — tensor methods in attention mechanisms
  peft-compression/ — tensor decomposition for PEFT and LLM compression
  graph/            — graph-based tensor methods (TBD)
```

---

## Reading Order

Start with the surveys to build vocabulary, then move to the applied papers.

1. `surveys/kolda-2009-tensor-decompositions.md` — vocabulary and foundations (CP, Tucker, HOSVD)
2. `surveys/cichocki-2015-signal-processing.md` — algorithmic perspective, Tensor Train
3. `surveys/wang-2023-tensor-networks-nn.md` — modern deep learning applications
4. `attention/tucker-attention-2026.md` — Tucker applied to self-attention design
5. `attention/tensor-sketch-2025.md` — sketching for kernel/attention approximation
6. `peft-compression/fact-2023.md` — tensorised PEFT for ViTs
7. `peft-compression/efft-2023.md` — improved cross-layer tensorised PEFT
8. `peft-compression/tensor-llm-2025.md` — training-free Tucker compression of LLM attention

---

## Review Summary

### The Two Core Ideas

Almost everything in this list traces back to two algebraic operations:

**1. Tucker Decomposition** — `X ≈ G ×₁ A ×₂ B ×₃ C`
A tensor is approximated by a smaller core tensor multiplied by factor matrices along each mode. This is the higher-order generalisation of the truncated SVD. Compression happens by shrinking the core; expressivity is controlled independently per mode.

**2. Tensor Train (TT) / CP** — sequential or parallel rank-1 factorisation
For very high-order tensors (e.g., weight tensors in deep networks), TT decomposes into a chain of 3-mode cores. CP is the extreme case: a sum of rank-1 terms. Both trade exactness for dramatically reduced parameter counts.

---

### Surveys

| Paper | What It Adds |
|---|---|
| Kolda & Bader 2009 | The reference text. CP, Tucker, HOSVD algorithms, uniqueness theory. Read for vocabulary. |
| Cichocki et al. (IEEE SP) | Tensor Train, signal processing applications, ALS variants. Read for algorithms. |
| Wang et al. 2023 | Maps all major deep learning architectures to tensor-network analogues. Read for context. |

The three surveys form a complete foundation. Kolda is algebraic, Cichocki is algorithmic, Wang is architectural.

---

### Attention-Based Methods

**Tucker Attention (ICML 2026)** is the most conceptually important paper in the list. It shows that MHA, GQA, and MLA are not independently invented heuristics — they are all points in the Tucker rank hyperparameter space. Choosing GQA over MHA is equivalent to choosing a rank-1 factor along the head mode. This unification:
- Explains *why* GQA works (low head-mode rank is sufficient)
- Suggests that current efficient attention variants are sub-optimal because they compress only one mode
- Opens a systematic search space for attention design

**Tensor Sketch (KDD 2013 / arXiv 2025)** is foundational infrastructure. The FFT-based polynomial kernel approximation underlies many attention approximation schemes (Performer, kernel-based attention). The 2025 version corrects the variance bound — if you are building on this theoretically, use the new version.

---

### PEFT and Compression

Three papers attack the same problem (efficient weight updates / compression) at different points in the pipeline:

| Paper | When Applied | Target | Key Mechanism |
|---|---|---|---|
| FacT (AAAI 2023) | Fine-tuning | ViT all layers | Shared 3D tensor across layers, Tucker delta |
| EFFT (arXiv 2023) | Fine-tuning | ViT all layers | Aggregate cross-layer, then Tucker delta |
| TensorLLM (IJCNN 2025) | Post-training | LLM MHA | Tucker of stacked MHA weights, no training |

**FacT → EFFT** is a direct lineage. FacT introduces the "tensorise all layers jointly" idea. EFFT diagnoses that FacT underexploits cross-layer structure and fixes it with an explicit aggregation step. Both are ViT PEFT methods benchmarked on VTAB-1K.

**TensorLLM** takes the tensorisation idea to LLMs and drops the fine-tuning requirement entirely. The claim that Tucker compression *improves* reasoning is striking — it suggests MHA in LLMs is substantially over-parameterised and contains noise that hurts reasoning. This deserves independent replication.

---

### Connections Across Papers

```
Kolda 2009 ──────────────────┐
                              ▼
Cichocki (IEEE SP) ──> Tucker Attention 2026
                              │
                              ▼
Wang 2023 Survey ──────> TensorLLM 2025
                              │
                         FacT 2023 ──> EFFT 2023
                              
Tensor Sketch 2025 ──────────────────> (kernel attention, future work)
```

---

### Open Gaps

1. **Graph-based tensor methods** — the `papers/graph/` directory is empty. This is an active area (tensor message passing, higher-order GNNs) worth populating.
2. **Tucker Attention + quantisation** — no paper yet combines Tucker Attention with INT4/INT8 quantisation; likely additive gains.
3. **TensorLLM at scale** — all TensorLLM results appear to be on sub-7B models. Unclear if the reasoning improvement scales.
4. **EFFT for LLMs** — the aggregate-decompose-finetune pipeline from EFFT has not been applied to language models. Potentially strong given TensorLLM results.
5. **Tensor Sketch in modern attention** — the corrected 2025 bounds open new theoretical ground for kernel attention approximation.

---

## Paper Index

| Paper | Venue | File |
|---|---|---|
| Tensor Decompositions and Applications | SIAM Review 2009 | `papers/surveys/kolda-2009-tensor-decompositions.md` |
| Tensor Decompositions for Signal Processing | IEEE SP | `papers/surveys/cichocki-2015-signal-processing.md` |
| Tensor Networks Meet Neural Networks | arXiv 2023 | `papers/surveys/wang-2023-tensor-networks-nn.md` |
| Tucker Attention | ICML 2026 | `papers/attention/tucker-attention-2026.md` |
| Tensor Sketch | KDD 2013 / arXiv 2025 | `papers/attention/tensor-sketch-2025.md` |
| TensorLLM | IJCNN 2025 | `papers/peft-compression/tensor-llm-2025.md` |
| FacT | AAAI 2023 | `papers/peft-compression/fact-2023.md` |
| EFFT | arXiv 2023 | `papers/peft-compression/efft-2023.md` |
