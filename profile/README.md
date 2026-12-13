<div align="center">

# Epode Lab

**Sparse mixture-of-experts language models, trained from scratch on a small compute budget.**

[Code](https://github.com/epode-lab/epode) · [Technical report](https://github.com/epode-lab/epode/blob/main/docs/Epode_Technical_Report.pdf)

</div>

Epode is a family of decoder-only language models built end to end in one repository: data pipeline, decontamination, tokenizer,
training stack, kernels, evaluation harness and release tooling.

### Models

| Model | Parameters (total / active) | Training tokens | Status |
|---|---|--:|---|
| Note 0.5B | 0.49B / 0.17B | 47B | released base model |
| Verse 1B | 1.12B / 0.31B | 54B | released base model |
| Canto 3.3B | 3.30B / 0.87B | 112B | released base model |
| Saga 7B | 6.93B / 1.39B | 106B | released base model |
| **Odyssey 15B** | 15.1B / 1.87B | 1T planned | in training |

All are sparse MoE: sigmoid-routed experts plus a shared expert, and sliding-window plus global attention. Scores are on full test
sets with lm-eval 0.4.13; see the [results table](https://github.com/epode-lab/epode#results).

<sub>Code: Apache-2.0. Weights: CC BY-NC 4.0, not public yet; for research access, open an issue in
[epode-lab/epode](https://github.com/epode-lab/epode/issues).</sub>
