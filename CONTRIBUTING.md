# Contributing to Epode Lab

Thanks for your interest. Epode is a one-person research project, so replies can take a few days; please read this before opening an issue or a pull request.

- **Bugs and questions.** Open an issue in the repository it concerns ([epode](https://github.com/epode-lab/epode) for models, training
  and evaluation; [epode-inference](https://github.com/epode-lab/epode-inference) for inference and llama.cpp). Include the exact
  command, the environment (GPU, driver, PyTorch, Triton, vLLM versions) and the full error.
- **Research access to weights.** Use the "Weights access request" issue template in [epode](https://github.com/epode-lab/epode/issues).
  Weights are licensed CC BY-NC 4.0 and are not public yet.
- **Pull requests.** Small, focused changes are easiest to review. For anything larger, open an issue first. Benchmark claims need the
  script and raw output that produced them; inference changes need a token-parity or perplexity check against the reference.
- **Data.** Do not submit benchmark test data, or data you do not have the right to share.
- **Conventions.** One install command, CPU tests that need no GPU or weights, lint, versions and the safety defaults are the same
  in every repository: [development conventions](https://github.com/epode-lab/epode/blob/main/specs/development.md). A change to an
  interface that two repositories share starts as a change to its [specification](https://github.com/epode-lab/epode/tree/main/specs).
  What is planned, with acceptance criteria: [roadmap](https://github.com/epode-lab/epode/blob/main/docs/ROADMAP.md).

By contributing you agree that your code is licensed under the repository's license (Apache-2.0).
