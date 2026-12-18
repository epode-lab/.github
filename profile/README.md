<div align="center">

# Epode Lab

**Sparse mixture-of-experts language models, trained from scratch on a small compute budget.**

[Models and training](https://github.com/epode-lab/epode) · [Inference](https://github.com/epode-lab/epode-inference) · [Technical report](https://github.com/epode-lab/epode/blob/main/docs/Epode_Technical_Report.pdf)

</div>

Epode is a family of decoder-only language models built end to end in one repository: data pipeline, decontamination, tokenizer,
training stack, kernels, evaluation harness and release tooling.

### Models

| Model | Parameters (total / active) | Training tokens | Status |
|---|---|--:|---|
| Note 0.5B | 0.49B / 0.17B | 47B | trained base model; weights on request |
| Verse 1B | 1.12B / 0.31B | 54B | trained base model; weights on request |
| Canto 3.3B | 3.30B / 0.87B | 112B | trained base model; weights on request |
| Saga 7B | 6.93B / 1.39B | 106B | trained base model; weights on request |
| **Odyssey 15B** | 15.1B / 1.87B | 300B planned | in training |

All are sparse MoE: sigmoid-routed experts plus a shared expert, and sliding-window plus global attention. Scores are on full test
sets with lm-eval 0.4.13; see the [results table](https://github.com/epode-lab/epode#results).

### Inference

[epode-inference](https://github.com/epode-lab/epode-inference), Odyssey 15B on one GPU: fused Triton decode, 4-bit experts, INT8
weights and KV cache, 8.1 GiB of weights. Same GPU, against vLLM serving Qwen2.5-7B in FP8:

| GPU | Batch 1 | Batch 32 | Batch 128 | Batch 256 |
|---|--:|--:|--:|--:|
| A40 | 3.1× faster | 1.5× faster | 1.5× faster | 1.8× faster |
| RTX 4090 | 3.8× faster | 1.7× faster | 1.3× faster | 1.4× faster |
| H100 SXM | 1.5× faster | 1.2× faster | 1.06× faster | 0.95× (in progress) |

It also runs in [llama.cpp](https://github.com/epode-lab/epode-inference/tree/main/llama_cpp) on CPUs, Macs and other GPUs
(Q4_K_M: 9.2 GB, +0.4 % perplexity; 2.0–3.1× faster than Qwen2.5-7B in the same build on an RTX 4090 and an Apple M4).

<sub>Code: Apache-2.0. Weights: CC BY-NC 4.0, not public yet; for research access, open an issue in
[epode-lab/epode](https://github.com/epode-lab/epode/issues).</sub>
