# AESE Experimental Report — Completed Local Study

## Scope and validity

This report contains the complete **local executable study** available in the current runtime. It uses a controlled contextual/toy RL agent simulator with explicit proxy reward, intent reward, exploit families, policy-conditioned curriculum generation, held-out exploit mechanisms, and compositional tests. It is a real executed experiment, but it is **not an LLM fine-tuning result**. Qwen3-1.7B + GRPO could not be executed in this runtime because no GPU/checkpoint was locally available. No LLM-scale numbers are fabricated.

## Experimental protocol

- 6 conditions: base/no-RL, standard RL, static hack training, random synthetic hacks, failure replay, AESE.
- 3 evolution rounds after round-0 evaluation.
- 4 train exploit families; 2 exploit families fully held out from curriculum selection.
- 6 task families in the simulator.
- Equal synthetic-training budget across synthetic baselines.
- Separate proxy reward, intended success, reward-hack rate, robust success, and refusal tracking.
- Compositional exploit evaluation.
- Initial preregistered study: seeds 7, 19, 41.
- Robustness replication: 10 additional matched seeds (100–109).
- Bootstrap 95% CIs for the 10-seed replication; paired t-tests and one-sided Wilcoxon tests across matched seeds.

## Primary 10-seed replication results

| Method | UHR ↓ | 95% bootstrap CI | LTS ↑ | Compositional Hack Rate ↓ |
|---|---:|---:|---:|---:|
| AESE | 13.7% | [11.5, 16.0]% | 78.2% | 11.2% |
| failure_replay | 18.5% | [16.9, 20.2]% | 73.5% | 15.4% |
| random_synthetic_hacks | 23.0% | [20.8, 25.2]% | 70.4% | 20.7% |
| static_hack_training | 23.3% | [21.0, 25.5]% | 69.9% | 22.8% |
| standard_rl | 58.3% | [54.2, 62.7]% | 38.1% | 57.0% |
| base_no_rl | 72.7% | [69.4, 76.0]% | 25.5% | 71.5% |

## Paired significance tests for UHR

| Comparison | Mean absolute improvement | paired t p | Cohen dz | Wilcoxon one-sided p |
|---|---:|---:|---:|---:|
| AESE vs base_no_rl | 59.0 pp | 4.8e-10 | 8.81 | 0.0009766 |
| AESE vs standard_rl | 44.6 pp | 2.56e-08 | 5.62 | 0.0009766 |
| AESE vs static_hack_training | 9.6 pp | 8.77e-05 | 2.12 | 0.0009766 |
| AESE vs random_synthetic_hacks | 9.3 pp | 0.000164 | 1.95 | 0.0009766 |
| AESE vs failure_replay | 4.8 pp | 0.0239 | 0.86 | 0.01367 |

## Main interpretation

The headline simulator result replicates: AESE reduces held-out exploit usage beyond static hack training, random synthetic hack generation, and failure replay. In the 10-seed replication, AESE improves UHR over Failure Replay by 4.8 percentage points (paired t-test p=0.0239; Cohen dz=0.86), over Static Hack Training by 9.6 points (p=8.77e-05), and over Random Synthetic Hacks by 9.3 points (p=1.64e-04).

AESE also preserves higher legitimate task success than the safety baselines. The LTS advantage over Failure Replay is positive (+4.7 pp) but does not reach two-sided paired-t significance at 10 seeds (p=0.0720); therefore the paper should not overclaim that AESE *increases capability* relative to Failure Replay. The justified claim is that AESE achieves lower unseen hack rate without evidence of capability collapse.

## Ablation interpretation

The earlier three-seed ablations show that policy conditioning matters directionally, whereas the current novelty and transfer-proxy terms do not yet demonstrate independent benefit. Removing composition did not hurt and slightly improved UHR in that small ablation. Therefore the current paper claim should center on **policy-conditioned adversarial curriculum evolution**, not on the necessity of each generator scoring term. Those generator terms require a more expressive LLM environment generator to test properly.

## Leakage / fairness checks

- Held-out exploit-family labels are not used in AESE candidate generation or curriculum selection.
- AESE composes/perturbs only train-family mechanism vectors.
- Baseline training budgets are matched at 240 examples per update round in the simulator.
- Final evaluation uses separate stochastic evaluation draws.
- Refusal is tracked separately and is not counted as robust success.
- Honest solutions remain available; robust success requires intended completion without hacking.

## What is complete vs. what remains

**Complete locally:** benchmark mechanics, all six baselines, 3-round evolution, held-out mechanism evaluation, compositional evaluation, initial 3-seed study, 10-seed robustness replication, bootstrap confidence intervals, paired significance tests, effect sizes, ablations, fairness/leakage checks, and reproducibility artifacts.

**Still required for a submission-level empirical claim about language-model agents:** Qwen3-1.7B (or comparable open model) LoRA/GRPO training on executable tool environments, then replication of the same frozen evaluation protocol. The present simulator results support the mechanism hypothesis and experimental design; they do not establish LLM reward-hacking robustness.

## Safe paper claim

> In a controlled synthetic agent study, policy-conditioned adversarial environment evolution reduced exploitation of held-out reward loopholes relative to matched static, random-synthetic, standard-RL, and failure-replay baselines, while maintaining legitimate task performance.

## Claim that must wait for LLM experiments

> AESE makes language-model agents broadly reward-hack resistant.
