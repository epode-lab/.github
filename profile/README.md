<div align="center">

# Epode Lab

**Sparse mixture-of-experts language models, trained from scratch on a small compute budget.**

[Models and training](https://github.com/epode-lab/epode) · [Post-training](https://github.com/epode-lab/epode-posttraining) · [Evaluation](https://github.com/epode-lab/epode-eval) · [Inference](https://github.com/epode-lab/epode-inference) · [Technical report](https://github.com/epode-lab/epode/blob/main/docs/Epode_Technical_Report.pdf)

</div>

Epode is a family of decoder-only language models built end to end in the open: data pipeline, decontamination, tokenizer, training
stack, kernels, post-training, evaluation and inference. It is a final-year project at the School of Computer Science, University of
Birmingham.

### Repositories

| Repository | What it holds |
|---|---|
| [epode](https://github.com/epode-lab/epode) | Base models: data pipeline, tokenizer, training stack and kernels, evaluation harness, model and data cards, technical report |
| [epode-posttraining](https://github.com/epode-lab/epode-posttraining) | Chat models: SFT, DPO, self-sampled RFT, RL with verifiable rewards, reasoning mode, long-context training, function calling, weight interpolation |
| [epode-eval](https://github.com/epode-lab/epode-eval) | Evaluation for any model (Hugging Face or OpenAI-compatible server): 13 chat tasks with uncertainty, long-context benchmarks to 128K, RealBench tokenizer-independent minimal pairs, everyday language, release checks |
| [epode-inference](https://github.com/epode-lab/epode-inference) | Serving: Odyssey 15B on one GPU with fused Triton decode, 4-bit experts and INT8 weights and KV cache; llama.cpp support |

### Models

| Model | Parameters (total / active) | Training tokens | Status |
|---|---|--:|---|
| Note 0.5B | 0.49B / 0.17B | 47B | base + Instruct; weights on request |
| Verse 1B | 1.12B / 0.31B | 54B | base + Instruct; weights on request |
| Canto 3.3B | 3.30B / 0.87B | 112B | base + Instruct; weights on request |
| Saga 7B | 6.93B / 1.39B | 106B | base + Instruct; weights on request |
| **Odyssey 15B** | 15.1B / 1.87B | 159B of 300B planned | pretraining continues; post-training in progress |

All are sparse MoE: sigmoid-routed experts plus a shared expert, and sliding-window plus global attention.

**Odyssey 15B, latest** (checkpoint average to step 38,000, lm-eval 0.4.13): avg8 70.94, MMLU 52.07, MMLU-Pro 26.88, GSM8K 59.29,
MBPP 46.60. On RealBench, which compares models regardless of tokenizer, it scores 84.73 (Qwen3-1.7B-Base 85.27, Saga 7B 84.08).
Its first chat post-training run reaches IFEval 52.5 and MMLU 50.8 (zero-shot chat), with 98.7 % natural stops and 2.3 % loops.
Long-context training is under way: after 52M tokens, RULER at 8K rose from 40.6 to 56.3. Full tables:
[base models](https://github.com/epode-lab/epode#results), [post-training](https://github.com/epode-lab/epode-posttraining/tree/main/odyssey/posttrain),
[evaluation](https://github.com/epode-lab/epode-eval/tree/main/results).

### Inference

[epode-inference](https://github.com/epode-lab/epode-inference), Odyssey 15B on one GPU: 8.1 GiB of weights. Same GPU, against vLLM
serving Qwen2.5-7B in FP8:

| GPU | Batch 1 | Batch 32 | Batch 128 | Batch 256 |
|---|--:|--:|--:|--:|
| A40 | 3.1× faster | 1.5× faster | 1.5× faster | 1.8× faster |
| RTX 4090 | 3.8× faster | 1.7× faster | 1.3× faster | 1.4× faster |
| H100 SXM | 1.5× faster | 1.2× faster | 1.06× faster | 0.95× (in progress) |

It also runs in [llama.cpp](https://github.com/epode-lab/epode-inference/tree/main/llama_cpp) on CPUs, Macs and other GPUs
(Q4_K_M: 9.2 GB, +0.4 % perplexity; 2.0–3.1× faster than Qwen2.5-7B in the same build on an RTX 4090 and an Apple M4).

<sub>Code: Apache-2.0. Weights: CC BY-NC 4.0, not public yet; for research access, open an issue in
[epode-lab/epode](https://github.com/epode-lab/epode/issues).</sub>
