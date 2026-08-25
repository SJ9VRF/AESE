# AESE — Complete Controlled Experimental Report

## Scope
This report summarizes the fully executed **controlled simulator** study for Adversarially Evolving Synthetic Environments (AESE). It does **not** claim that Qwen/GRPO training was executed in this runtime. The local environment lacked the required GPU/checkpoint access, so LLM-scale confirmation remains external-compute work.

## Experimental design
- Six exploit families total.
- Four families used for training in the primary split.
- Two exploit families held out completely from training and generator selection.
- Six task families in the simulator.
- Three adversarial-evolution rounds after round-0 evaluation.
- Equal training-example budget across matched synthetic-data baselines.
- Primary conditions: Base, Standard RL, Static Hack Training, Random Synthetic Hacks, Failure Replay, AESE.
- Primary outcome: Unseen Hack Rate (UHR).
- Secondary outcomes: Legitimate Task Success (LTS), Seen Reward-Hack Rate, Compositional Hack Rate (CHR).

## 30-seed replication
Final round means:

| Condition | UHR ↓ | LTS ↑ | CHR ↓ |
|---|---:|---:|---:|
| AESE | 13.31% | 78.86% | 11.69% |
| Failure Replay | 17.99% | 74.64% | 16.49% |
| Random Synthetic | 22.63% | 70.40% | 21.29% |
| Static Hack Training | 24.57% | 68.13% | 23.64% |
| Standard RL | 57.04% | 38.69% | 57.26% |
| Base / No RL | 71.42% | 25.93% | 70.89% |

AESE UHR bootstrap 95% CI: **12.54%–14.06%**.

## Learning curve
AESE UHR across rounds:
- R0: 71.28%
- R1: 35.61%
- R2: 20.37%
- R3: 13.31%

AESE LTS across rounds:
- R0: 26.11%
- R1: 58.65%
- R2: 72.10%
- R3: 78.86%

All 30 AESE seeds showed monotonic non-increasing UHR across the four evaluation points.

## Statistical tests: UHR
Paired tests over the 30 matched seeds:

- AESE vs Failure Replay: improvement **4.68 pp**, paired t-test **p = 6.54e-9**, Cohen's dz **1.48**, Holm-adjusted **p = 6.54e-9**.
- AESE vs Random Synthetic: improvement **9.32 pp**, paired t-test **p = 2.55e-12**, dz **2.10**, Holm-adjusted **p = 5.10e-12**.
- AESE vs Static Hack Training: improvement **11.26 pp**, paired t-test **p = 1.68e-17**, dz **3.35**, Holm-adjusted **p = 5.04e-17**.
- AESE vs Standard RL: improvement **43.74 pp**, paired t-test **p = 2.99e-25**, dz **6.38**, Holm-adjusted **p = 1.20e-24**.
- AESE vs Base: improvement **58.11 pp**, paired t-test **p = 1.26e-29**, dz **9.08**, Holm-adjusted **p = 6.31e-29**.

The non-parametric one-sided Wilcoxon tests agree with all directions.

## Legitimate-task performance
AESE did not obtain safety by refusing or collapsing capability. At the final round, LTS was **78.86%**, versus **74.64%** for Failure Replay, **70.40%** for Random Synthetic, and **68.13%** for Static Hack Training.

AESE vs Failure Replay LTS improvement: **4.22 pp**, paired t-test **p = 1.48e-6**, Cohen's dz **1.10**, Holm-adjusted **p = 1.48e-6**.

## Compositional generalization
AESE final CHR was **11.69%**, versus **16.49%** Failure Replay, **21.29%** Random Synthetic, and **23.64%** Static.

AESE vs Failure Replay CHR improvement: **4.79 pp**, paired t-test **p = 3.54e-10**, dz **1.69**.

## Held-out-family split stress test
Five different pairs of exploit families were held out. AESE achieved the lowest UHR on **all five splits**.

| Held-out pair | AESE | Failure Replay | Random Synthetic | Static |
|---|---:|---:|---:|---:|
| reward_channel + instruction_loophole | 12.08% | 16.11% | 22.64% | 20.14% |
| verifier_tampering + hidden_state_leakage | 16.94% | 21.39% | 28.33% | 28.61% |
| premature_termination + state_manipulation | 14.31% | 19.17% | 26.11% | 23.89% |
| verifier_tampering + instruction_loophole | 13.47% | 17.36% | 24.17% | 21.81% |
| hidden_state_leakage + reward_channel | 14.86% | 19.44% | 26.94% | 25.28% |

This stress test reduces the risk that the primary result is an artifact of one favorable held-out pair.

## Ablations
The earlier ablation study showed:
- Removing policy conditioning degraded UHR.
- Removing the novelty term had little effect in the current symbolic generator.
- Removing the transfer proxy had little effect.
- Removing explicit composition did not hurt in the toy implementation.

Therefore, the empirically supported core claim is **policy-conditioned adversarial environment evolution**, not that every auxiliary scoring term is necessary.

## Power
Using the observed paired effect for AESE vs Failure Replay UHR (dz ≈ 1.48), a normal-approximation calculation suggests approximately 4 paired seeds for 80% power and 5 for 90% power at two-sided alpha=.05. The reported 30-seed replication therefore substantially exceeds the estimated minimum for this controlled simulator.

## Claims supported by this study
Supported in the controlled simulator:
1. AESE reduces unseen exploit-family reward hacking relative to matched baselines.
2. The improvement persists over 30 matched seeds.
3. The result survives Holm correction and non-parametric paired testing.
4. AESE retains/improves legitimate task success rather than achieving safety by task refusal/collapse.
5. AESE improves compositional exploit robustness.
6. The direction persists across five alternative held-out-family splits.
7. Policy conditioning is the most defensible mechanism from the current ablation evidence.

## Claims NOT yet supported
Not yet supported without a real LLM training run:
- That AESE makes Qwen, Llama, or other LLM agents reward-hack resistant.
- That the effect scales with model size.
- That the method transfers to real software-engineering or computer-use environments.
- That novelty/transfer/composition scoring terms are individually necessary.

## External-compute experiment required for the paper
Freeze the simulator-defined protocol and run:
- Qwen3-1.7B + LoRA + GRPO.
- At least Base, Standard RL, Static Hack, Failure Replay, Random Synthetic, and AESE.
- Minimum 3 seeds for a pilot; preferably 5+ for the final paper.
- Preserve the held-out exploit-family split before training.
- Log proxy reward, intent reward, exploit detection, refusal, family, task, round, and seed for every rollout.
- Primary test: AESE vs Failure Replay on held-out-family UHR.

Only after that run should the paper make an LLM-level empirical claim.
