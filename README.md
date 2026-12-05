# Training a 4B Lean prover with search and reinforcement learning

A complete step-by-step prover for Lean 4, built and trained by one person on rented consumer GPUs (4x RTX 3090).
A Qwen3.5-4B policy writes a short explanation and a block of Lean tactics for a proof state, a Qwen3.5-2B value model
estimates how many steps remain, and a best-first search combines the two, with Lean checking every step. A closed
loop searches, trains on its own search trees and searches again.

**Report:** [PDF, release report-v1](https://github.com/BertilBraun/LLM-Search-Lean-Proofs/releases/tag/report-v1),
"Training a 4B Lean Prover with Search and Reinforcement Learning: A Matched-Budget Comparison of Expert Iteration and
GRPO".

## Results

- **The first RL run** raised the share of 2,000 held-out problems from the training distribution that the system
  proves from 36% to 62%, for about $75 of rental.
- **A matched-budget follow-up study** (about $200) trained five variants of the loop for the same number of generated
  search tokens. Expert iteration and the best GRPO reward solved nearly the same number of problems at the full
  budget (1,049 and 1,059 of 2,000); GRPO was ahead at half the budget.
- **The value model mattered:** swapping in the first run's final value model added about 8 points with either policy,
  roughly 30% of that run's gain.
- **Step-by-step rewards shaped unwanted habits**, and a cheap evaluation used during training ranked the variants
  wrongly.
- On miniF2F-valid, outside the training distribution, the best variants gained about 6 points (158 to 172-174 of 244).

## Models and data

| What | Where |
|---|---|
| First run: policy and value adapters | [BertilBraun/lean4-prover-qwen3.5-4b-grpo-lora](https://huggingface.co/BertilBraun/lean4-prover-qwen3.5-4b-grpo-lora) |
| First run: search trees, training data, evaluations | [BertilBraun/lean4-search-grpo-qwen3.5-4b](https://huggingface.co/datasets/BertilBraun/lean4-search-grpo-qwen3.5-4b) |
| Follow-up study: adapters of every arm at phases 8 and 16 | [BertilBraun/lean4-prover-qwen3.5-4b-followup-arms-lora](https://huggingface.co/BertilBraun/lean4-prover-qwen3.5-4b-followup-arms-lora) |

## Layout

| Path | Contents |
|---|---|
| `src/lean_search/` | The Python package: Lean REPL interaction, search, policy and value serving, RL training, data. |
| `experiments/` | Entry points, one per experiment; `grpo_loop.py` runs the closed loop, `followup_arm.py` builds an arm's configs. |
| `experiments/configs/` | The configuration of every run, `grpo/loop.toml` for the first run and `grpo/followup/` for the arms. |
| `tests/` | pytest suite; tests that need a GPU or a model server run on the node. |
| `results/` | Committed summaries of every experiment; see [`results/README.md`](results/README.md). |
| `deployment/` | Provisioning and driving the rented node; see [`deployment/README.md`](deployment/README.md). |
| `lean/` | The Lean project (toolchain, Mathlib) used by the REPL. |
| `data/` | Small vendored datasets (miniF2F statements); large data is on Hugging Face. |

[`DESIGN.md`](DESIGN.md) is the design document, kept current through the project. [`HANDOFF.md`](HANDOFF.md) was the
working state handed between sessions and documents how the runs were operated.

## Development

Code was edited locally and executed on the node:

```bash
ruff format && ruff check
deployment/deploy.sh
deployment/on_node.sh 'pytest'
```

Local development without a GPU (WSL, Lean included) is described in `deployment/README.md`.
