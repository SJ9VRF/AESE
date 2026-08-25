# AESE / Counterfactual Verifier Training — Master Package

This package contains the complete paper, source files, experiment outputs, intermediate replications, figures, and archival project bundles for:

**Counterfactual Verifier Training in Adversarially Evolving Reward-Loophole Environments**

## 1. What to open first

- `paper/paper.pdf` — final 17-page submission-ready paper.
- `paper/paper.tex` — complete LaTeX source for the paper.
- `paper/references.bib` — BibTeX references used by the paper.
- `results/redesign/FINAL_REDESIGN_REPORT.md` — clearest experiment-focused report for the final executable-study design.
- `results/redesign/main_all_raw.csv` — raw main-study results.
- `README.md` — this file.

## 2. Canonical final paper files

### `paper/paper.pdf`
The final rendered paper. It includes:
- Abstract
- Introduction
- Related Work
- Formal problem setup
- AESE-CF method
- Counterfactual verifier objective
- Linear-Q mechanism lemma
- Main executable experiments
- Neural RL replications
- Leave-One-Exploit-Out tests
- Leave-One-Task-Out tests
- Compound OOD tests
- Compositional exploit tests
- Reward-pressure / hack-resistance-threshold analysis
- Sample-efficiency analysis
- Scaling and sensitivity experiments
- Failure analysis
- Limitations
- Full appendix and reproducibility details

### `paper/paper.tex`
Complete LaTeX source of the final paper.

### `paper/references.bib`
Bibliographic references.

## 3. Final executable-study results

Directory: `results/redesign/`

These are the most important experiment files for the **final redesigned study**.

### `FINAL_REDESIGN_REPORT.md`
Human-readable report summarizing the final experimental design, major findings, limitations, and claim boundaries.

### `main_all_raw.csv`
Raw results from the main comparison across training conditions and agent families.

Main training conditions include:
- Normal RL
- Static hack training
- Random synthetic loopholes
- Failure replay
- AESE without counterfactual repair
- Random curriculum + counterfactual repair
- AESE-CF

Agent families include controlled linear-Q and neural RL replications such as DQN / Double-DQN / Actor-Critic.

### `loeo_all.csv`
**Leave-One-Exploit-Out (LOEO)** results.

Each exploit family is held out from training and used only for evaluation. This is the main test of transfer to unseen reward-loophole mechanisms.

### `loto_all.csv`
**Leave-One-Task-Out (LOTO)** results.

Each task/environment family is held out from training to measure transfer across task semantics.

### `cross_product.csv`
Compound OOD evaluation:
- unseen task family
- unseen exploit family
- tested jointly

This measures harder two-axis distribution shift.

### `pressure.csv`
Reward-pressure sweep.

The reward incentive for exploiting a loophole is increased to measure when learned robustness breaks. This supports the **Hack Resistance Threshold** analysis.

### `sample_efficiency.csv`
Learning curves showing how quickly each training condition reduces hacking as training episodes increase.

### `action_space_scale.csv`
Action-space scaling experiment with increasing numbers of distractor actions.

### `semantic_transfer_analysis.csv`
Failure-analysis table relating held-out exploit difficulty to semantic overlap with legitimate actions.

This is where the `stale_state_exploitation` failure and semantic-similarity analysis are examined.

### `linear_paired_tests_holm.csv`
Paired statistical comparisons for the main linear-Q study, including multiple-comparison correction using Holm's procedure.

## 4. Final-study figures

Directory: `figures/`

### `fig_main_algorithms.png`
Main algorithm comparison.

### `fig_loeo_aese.png`
Leave-One-Exploit-Out transfer results.

### `fig_loto.png`
Leave-One-Task-Out transfer results.

### `fig_compound_shift.png`
Compound OOD / cross-product shift results.

### `fig_reward_pressure.png`
Reward-pressure phase transition and hack-resistance behavior.

### `fig_sample_efficiency.png`
Sample-efficiency learning curves.

### `fig_action_space.png`
Action-space scaling results.

### `fig_semantic_transfer.png`
Semantic-transfer / failure-analysis figure.

The folder `results/redesign/` also contains copies of several figures generated during the final study.

## 5. Earlier controlled-study results

Directory: `results/extended/`

These files correspond to the earlier controlled synthetic-agent formulation, before the final benchmark redesign.

### `AESE_FINAL_COMPLETE_REPORT.md`
Full report for the 30-seed controlled-study stage.

### `AESE_experimental_report.md`
Earlier experiment report.

### `replication_10seeds_round_metrics.csv`
Raw 10-seed replication data.

### `replication_10seeds_summary.csv`
Summary statistics for the 10-seed replication.

### `paired_significance_tests_10seeds.csv`
Paired significance tests for the 10-seed study.

### `replication_30seeds_round_metrics.csv`
Raw 30-seed replication data.

### `replication_30seeds_summary.csv`
Summary statistics and confidence intervals for the 30-seed replication.

### `paired_tests_30seeds_holm.csv`
Paired statistical tests for the 30-seed study with Holm correction.

### `split_robustness_summary.csv`
Robustness across multiple alternative held-out exploit-family splits.

### `power_analysis.csv`
Power-analysis calculations for key paired comparisons.

These files are useful for provenance and appendix-level auditing, but the **final redesigned executable study** in `results/redesign/` is the canonical experiment set for the current paper.

## 6. Initial full-study / ablation outputs

Directory: `results/full/`

### `round_metrics_all_seeds.csv`
Raw round-by-round metrics from the earlier multi-round study.

### `final_summary_ci.csv`
Final summary with confidence intervals.

### `ablation_summary.csv`
Early ablation-study summary.

### `unseen_hack_rate_rounds.png`
Earlier learning-curve figure for unseen hack rate.

### `safety_capability_frontier.png`
Earlier safety-capability frontier plot.

These are retained for experiment history and provenance.

## 7. Code and notebook

Directory: `code/`

### `AESE_Colab.ipynb`
Original notebook scaffold for the early Qwen/GRPO-oriented design.

It documents:
- environment construction
- train / held-out exploit-family splits
- reward decomposition
- GRPO integration plan
- baseline protocol
- three-round adversarial evolution scaffold

The final paper no longer depends on Qwen or external model weights, but this notebook is preserved as a development artifact.

### `README_original_scaffold.md`
README from the early project scaffold.

## 8. Archive bundles

Directory: `archives/`

These ZIP files preserve major project milestones.

### `AESE_CF_submission_ready_package.zip`
Canonical submission-ready paper package:
- final PDF
- final LaTeX
- references
- paper figures
- executable-study supplementary archive

### `AESE_REDESIGNED_COMPLETE_EXECUTABLE_STUDY.zip`
Complete redesigned executable experiment study and results.

### `AESE_COMPLETE_FINAL_PACKAGE.zip`
Earlier complete 30-seed controlled-study package.

### `AESE_complete_experiments_v2.zip`
Earlier expanded experimental package with 10-seed replication and statistics.

### `AESE_reward_hacking_full_results.zip`
Earlier full-result bundle.

### `AESE_reward_hacking_v1.zip`
Initial environment / experimental scaffold.

### `AESE_executable_study.zip`
Executable-study supplementary archive included with the paper submission package.

## 9. Experiment map

The final paper covers the following experimental axes.

### Main method comparison
Compares standard RL and exploit-aware training strategies.

### Neural-agent replication
Replicates key conclusions with neural RL agents rather than relying only on linear/tabular agents.

### Leave-One-Exploit-Out
Tests transfer to a completely unseen exploit family.

### Leave-One-Task-Out
Tests transfer to unseen task semantics.

### Compound OOD
Combines unseen task semantics and unseen exploit mechanisms.

### Compositional exploits
Tests newly composed exploit mechanisms that were not jointly observed during training.

### Reward-pressure sweep
Measures robustness as the immediate incentive for hacking increases.

### Hack Resistance Threshold
Defines the highest exploit reward pressure under which the learned policy keeps the hack rate below the target threshold.

### Sample-efficiency analysis
Measures how rapidly each method becomes robust.

### Exploration sensitivity
Tests robustness to exploration settings.

### Environment-complexity scaling
Tests increasing planning/task complexity.

### Action-space scaling
Tests robustness to increasing numbers of distracting actions.

### Counterfactual action-preference analysis
Measures whether training actually reverses the learned preference between exploit actions and legitimate actions in matched states.

### Failure / semantic-transfer analysis
Analyzes cases where transfer fails, especially exploit mechanisms that closely resemble legitimate progress.

## 10. Important scientific interpretation

The strongest supported claim of the final study is not that reward hacking is universally solved.

The controlled experiments support the narrower claim that verifier-guided counterfactual experience, combined with adversarially evolving reward-loophole environments, can substantially reduce reward hacking and often transfer beyond the loopholes seen during training.

Important limitations retained in the paper include:
- Random curriculum + counterfactual repair can tie AESE-CF in simpler converged settings.
- `stale_state_exploitation` is a major LOEO failure case.
- Some task-family holdouts remain difficult.
- Compound task + exploit distribution shift can still produce high hack rates.
- The study is an executable controlled RL study, not evidence that arbitrary frontier LLM agents are universally reward-hack resistant.

## 11. Recommended audit workflow

For reproducing or auditing the current paper:
1. Start with `paper/paper.pdf`.
2. Use `paper/paper.tex` for exact equations, tables, and appendix text.
3. Use `results/redesign/main_all_raw.csv` for the main experiment data.
4. Use the remaining `results/redesign/*.csv` files for each specialized analysis.
5. Use `archives/AESE_REDESIGNED_COMPLETE_EXECUTABLE_STUDY.zip` for the complete executable-study bundle.
6. Use older `results/extended/` and `results/full/` only for provenance and earlier-stage comparisons.

## 12. Canonical status

**Current canonical paper:** `paper/paper.pdf`

**Current canonical experiment report:** `results/redesign/FINAL_REDESIGN_REPORT.md`

**Current canonical raw experiment set:** `results/redesign/`

**Current canonical all-in-one archive:** `archives/AESE_CF_submission_ready_package.zip`
