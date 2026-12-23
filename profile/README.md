<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Epode Lab: sparse mixture-of-experts language models, trained from scratch" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/epode-lab/epode"><b>Models and training</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/epode-lab/epode-posttraining"><b>Post-training</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/epode-lab/epode-eval"><b>Evaluation</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/epode-lab/epode-inference"><b>Inference</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/epode-lab/epode-agent"><b>Agent</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/epode-lab/epode/blob/main/docs/Epode_Technical_Report.pdf"><b>Technical report</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/epode-lab/epode/tree/main/specs"><b>Specifications</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/epode-lab/epode/blob/main/docs/ROADMAP.md"><b>Roadmap</b></a>
</p>

Epode is a family of decoder-only, sparse mixture-of-experts language models built end to end in the open: data pipeline and
decontamination, tokenizer, training stack and kernels, post-training, evaluation and inference. Every model routes each token to a
few experts through a sigmoid router, keeps one shared expert, and mixes sliding-window with global attention. Epode is a final-year
project at the School of Computer Science, University of Birmingham.

## Models

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/family-dark.svg">
  <img alt="Benchmarks of the five Epode base models: avg8, MMLU, GSM8K and HumanEval" src="assets/family-light.svg" width="100%">
</picture>

| Model | Base | Chat | Model card |
|---|---|---|---|
| Note 0.5B · Verse 1B · Canto 3.3B | weights on request | weights on request | [Note](https://github.com/epode-lab/epode/blob/main/docs/MODEL_CARD_Note-0.5B-Instruct.md) · [Verse](https://github.com/epode-lab/epode/blob/main/docs/MODEL_CARD_Verse-1B-Instruct.md) · [Canto](https://github.com/epode-lab/epode/blob/main/docs/MODEL_CARD_Canto-3.3B-Instruct.md) |
| Saga 7B | weights on request | weights on request | [Base](https://github.com/epode-lab/epode/blob/main/docs/MODEL_CARD_Saga-7B.md) · [Instruct](https://github.com/epode-lab/epode/blob/main/docs/MODEL_CARD_Saga-7B-Instruct.md) |
| **Odyssey 15B** | pretraining, 163B of 300B tokens | post-training in progress | [Odyssey 15B](https://github.com/epode-lab/epode/blob/main/docs/MODEL_CARD_Odyssey-15B.md) |

## Odyssey 15B

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/odyssey-dark.svg">
  <img alt="Odyssey 15B: pretraining progress and latest benchmark scores" src="assets/odyssey-light.svg" width="100%">
</picture>

- **Chat.** Supervised fine-tuning on teacher-written answers and short multiple-choice rows, then reinforcement learning with
  verified rewards (GRPO, 150 rounds on instruction, code and maths prompts chosen for learning signal) reaches IFEval 60.4,
  GSM8K 64.4, HumanEval 50.0 and MMLU 51.8 (zero-shot chat), up from 52.5, 60.4, 48.8 and 50.8 after SFT.
- **Long context.** 58M tokens of long-document training lift RULER from 40.6 to 56.3 at 8K tokens and from 11.5 to 18.8 at 32K;
  training continues to 64K and beyond.
- **Training stack.** Full-parameter post-training of all 15.1B parameters on one B300 at 40,000 tokens / s for 32K rows; RL
  sampling through a colocated vLLM server at 53,000 tokens / s, with the trained weights pushed into it after every step.

Full tables: [base models](https://github.com/epode-lab/epode#results) ·
[post-training](https://github.com/epode-lab/epode-posttraining/tree/main/odyssey/posttrain) ·
[evaluation](https://github.com/epode-lab/epode-eval/tree/main/results)

## Repositories

| Repository | What it holds |
|---|---|
| [**epode**](https://github.com/epode-lab/epode) | Base models: data pipeline, tokenizer, training stack and kernels, evaluation harness, model and data cards, technical report |
| [**epode-posttraining**](https://github.com/epode-lab/epode-posttraining) | Chat models: SFT, DPO, rejection sampling, RL with verifiable rewards, long-context training, function calling, serving for RL |
| [**epode-eval**](https://github.com/epode-lab/epode-eval) | Evaluation of any model (Hugging Face or OpenAI-compatible server): 13 chat tasks with confidence intervals, long context to 128K, tokenizer-independent RealBench, frontier sets (OlympiadBench, AIME, HLE, SimpleQA, LiveCodeBench) |
| [**epode-inference**](https://github.com/epode-lab/epode-inference) | Odyssey 15B on one GPU: fused Triton decode, 4-bit experts, INT8 weights and KV cache, llama.cpp support |
| [**epode-agent**](https://github.com/epode-lab/epode-agent) | Agent harness: workspace file and document editing with undo, shell and Python, parallel tool calls, multi-agent teams, verifiable task environments for evaluation and agent training |

## Inference

Odyssey 15B runs on one GPU in 8.1 GiB of weights.

**The engine, on the same model.** The same Odyssey checkpoint on one H100 SXM, in this engine and in a vLLM port of the model
(FP8 weights, activations and KV cache); milliseconds per decode step, lower is faster:

| Odyssey 15B on an H100 | Batch 1 | 8 | 32 | 64 | 128 | 256 | Prefill, tokens / s |
|---|--:|--:|--:|--:|--:|--:|--:|
| epode-inference | **2.63** | **2.99** | **4.04** | **4.74** | **5.97** | 8.7–9.0 | 107,000 |
| vLLM | 3.07 | 3.48 | 4.25 | 4.83 | 6.23 | 8.99 | **143,118** |

Decoding is 1.17× faster at batch 1–8 and 1–5 % faster at batch 32–256; vLLM prefills the same model 1.3× faster.

**Across models.** Decode speed against vLLM serving Qwen2.5-7B in FP8 on the same GPU. This compares a 15B mixture-of-experts
model with a 7B dense model, so it measures the model and the engine together, not the engine alone:

| GPU | Batch 1 | Batch 32 | Batch 128 | Batch 256 |
|---|--:|--:|--:|--:|
| A40 | 3.1× | 1.5× | 1.5× | 1.8× |
| RTX 4090 | 3.8× | 1.7× | 1.3× | 1.4× |
| H100 SXM | 1.5× | 1.2× | 1.06× | 0.95× |

It also runs in [llama.cpp](https://github.com/epode-lab/epode-inference/tree/main/llama_cpp) on CPUs, Macs and other GPUs
(Q4_K_M: 9.2 GB, +0.4 % perplexity).

---

<sub>Code: Apache-2.0. Weights: CC BY-NC 4.0, not public yet; for research access, open an issue in
[epode-lab/epode](https://github.com/epode-lab/epode/issues). Benchmarks: lm-eval 0.4.13 unless stated. Every published number is
Official, Experimental or Estimated, as defined in the
[result classes](https://github.com/epode-lab/epode/blob/main/specs/result-classes.md).</sub>
