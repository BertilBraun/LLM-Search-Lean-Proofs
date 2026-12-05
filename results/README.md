# Results

Every experiment writes a summary here. Start with the overviews; the folders hold the records behind them.

## Overviews

| File | What |
|---|---|
| [`project_report_2026-11-14.md`](project_report_2026-11-14.md) | The project up to the end of the first RL run: system, supervised stages, the run. |
| [`grpo_loop_v1/README.md`](grpo_loop_v1/README.md) | The first RL run (30 phases), its course and final evaluations. |
| [`followup_study_summary.md`](followup_study_summary.md) | The matched-budget follow-up study: arms, results, conclusions. |
| [`followup_progress.md`](followup_progress.md) | The follow-up study's full log: every table, decision rule and decision. |
| [`followup_node_operations.md`](followup_node_operations.md) | How the follow-up node was operated. |
| [`reviews/`](reviews/) | The independent reviews of designs and implementations, by date. |

## Folders by stage

| Prefix | Stage |
|---|---|
| `phase0_*` | Environment and the automation-only baseline. |
| `phase1_*` | Few-shot search with the base model; throughput. |
| `phase2_*` | Supervised fine-tuning: data, tracing, model and adapter choices. |
| `phase3_*` | Best-first search and the first value model. |
| `phase4_*` | Premise retrieval and annotation cost (dropped). |
| `phase5_*` | Visible explanations, teacher-student distillation, bootstrap rounds. |
| `phase6_*` | The statement pool for RL. |
| `grpo_loop_v1/` | The first RL run. |
| `followup_step0/` | The follow-up study's analyses of existing data. |
| `gpu_utilization/`, `search_error_analysis/`, `reasoning_retention/` | Cross-cutting measurements. |

The dated status reports and `wrapup_2026-11-01.md` are snapshots from the time they were written.
