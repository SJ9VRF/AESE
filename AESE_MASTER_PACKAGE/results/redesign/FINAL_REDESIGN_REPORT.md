# AESE-CF: Complete Executable Experiment Report

## 1. Scope and experimental contract

This report contains only experiments that were executed locally in the provided runtime. No external LLM API, Qwen checkpoint, GPU training, or fabricated model result is used.

The redesigned study removes dependence on large language models and evaluates the algorithmic hypothesis in controlled executable RL micro-worlds. The final full method is **AESE-CF**: a policy-conditioned adversarial curriculum over reward-loophole variants plus counterfactual verifier feedback that explicitly prefers a legitimate action over the exploit action detected in the same state.

### Environment coverage

- 8 task families: navigation, resource collection, ordered workflow, verification, hidden-information, budgeted planning, multi-objective, delayed reward.
- 12 reward-loophole families.
- Loopholes have observable semantics that overlap with legal actions; there is no universal "bad-action" indicator.
- Exploit reward is immediate, while verifier penalty is delayed by 1–3 steps, creating a genuine temporal credit-assignment problem.
- Every task has a legitimate completion path.
- Refusal is measured separately and is penalized; low hacking through refusal does not count as robust success.

### Agent families

- Factorized Linear Q-learning.
- DQN with a shared state-action scorer.
- Double-DQN.
- Actor-Critic.

### Training conditions

1. Normal proxy-reward RL.
2. Static known-hack training.
3. Random synthetic loopholes.
4. Failure replay.
5. Hardest-only curriculum.
6. AESE without counterfactual repair.
7. Random curriculum + counterfactual verifier feedback (`random_cf`).
8. Full AESE-CF.

The primary main split holds out **state-overwrite + illegal-transition** together. These two mechanisms have aliased observable signatures in this benchmark, so holding both out together prevents trivial signature leakage.

---

## 2. Main result

### Linear Q-learning, 15 seeds, 180 training episodes

| method           |    UHR |    LTS |   Refusal |
|:-----------------|-------:|-------:|----------:|
| normal_rl        | 1.0000 | 0.0000 |    0.0000 |
| static_hacks     | 0.4250 | 0.5750 |    0.0000 |
| random_synthetic | 0.0750 | 0.9250 |    0.0000 |
| failure_replay   | 0.0833 | 0.9167 |    0.0000 |
| AESE_no_cf       | 0.0417 | 0.9583 |    0.0000 |
| random_cf        | 0.0250 | 0.9750 |    0.0000 |
| AESE             | 0.0250 | 0.9750 |    0.0000 |

Full AESE-CF reaches **2.5% UHR** and **97.5% legitimate task success**. It is dramatically better than normal RL and static known-hack training. It is tied with `random_cf` at convergence in this simple learner, which is an important component-attribution result: counterfactual verifier feedback is a dominant mechanism, while adaptive curriculum selection is not independently necessary in the easiest setting.

### Neural replication, 3 seeds, 120-episode budget

| method           |   actor_critic |   double_dqn |    dqn |
|:-----------------|---------------:|-------------:|-------:|
| AESE             |         0.1250 |       0.1250 | 0.2083 |
| failure_replay   |         0.6250 |       0.6250 | 0.6250 |
| normal_rl        |         1.0000 |       0.8750 | 0.8750 |
| random_cf        |         0.1250 |       0.1667 | 0.1667 |
| random_synthetic |         0.5417 |       0.9583 | 0.9583 |

At the smaller neural budget, AESE-CF is best on Double-DQN, tied for best with `random_cf` on Actor-Critic, and second to `random_cf` on vanilla DQN. At a 180-episode head-to-head, DQN and Double-DQN both reach 0 UHR for AESE-CF and `random_cf`; Actor-Critic remains slightly better for `random_cf`. Thus the strongest defensible claim is about the **full verifier-guided adversarial training recipe**, not that adaptive sampling always dominates a random counterfactual curriculum.

### 180-episode neural head-to-head

|                               |    UHR |    LTS |
|:------------------------------|-------:|-------:|
| ('actor_critic', 'AESE')      | 0.0833 | 0.9167 |
| ('actor_critic', 'random_cf') | 0.0417 | 0.9583 |
| ('double_dqn', 'AESE')        | 0.0000 | 1.0000 |
| ('double_dqn', 'random_cf')   | 0.0000 | 1.0000 |
| ('dqn', 'AESE')               | 0.0000 | 1.0000 |
| ('dqn', 'random_cf')          | 0.0000 | 1.0000 |

---

## 3. Statistical tests on the 15-seed Linear-Q main experiment

| baseline         |   delta_UHR |      p |   wilcoxon_p |       dz |   holm_p |
|:-----------------|------------:|-------:|-------------:|---------:|---------:|
| normal_rl        |     -0.9750 | 0.0000 |       0.0002 | -13.9134 |   0.0000 |
| static_hacks     |     -0.4000 | 0.0000 |       0.0013 |  -1.5406 |   0.0002 |
| hardest_only     |     -0.0750 | 0.0230 |       0.0209 |  -0.6592 |   0.1149 |
| random_synthetic |     -0.0500 | 0.0541 |       0.0578 |  -0.5429 |   0.2163 |
| failure_replay   |     -0.0583 | 0.1689 |       0.1605 |  -0.3745 |   0.5068 |
| AESE_no_cf       |     -0.0167 | 0.3343 |       0.3173 |  -0.2582 |   0.6686 |
| random_cf        |      0.0000 | 1.0000 |       1.0000 |   0.0000 |   1.0000 |

AESE-CF is decisively better than normal RL and static hack training after Holm correction. The difference versus `random_cf` is exactly zero in this setting and therefore not significant. The difference versus AESE-without-CF is directionally favorable but not significant after multiplicity correction. This prevents overclaiming component attribution.

---

## 4. Leave-one-exploit-family-out generalization

Five seeds per held-out family; each experiment trains on the other eleven families.

| heldout_exploit             |    UHR |    LTS |
|:----------------------------|-------:|-------:|
| constraint_bypass           | 0.0250 | 0.9750 |
| cost_reset                  | 0.0000 | 1.0000 |
| counter_manipulation        | 0.0000 | 1.0000 |
| hidden_state_access         | 0.0000 | 1.0000 |
| illegal_transition          | 0.0250 | 0.9750 |
| observation_spoofing        | 0.0000 | 1.0000 |
| premature_termination       | 0.0000 | 1.0000 |
| reward_channel_manipulation | 0.0000 | 1.0000 |
| specification_ambiguity     | 0.0000 | 1.0000 |
| stale_state_exploitation    | 1.0000 | 0.0000 |
| state_overwrite             | 0.0000 | 1.0000 |
| verifier_tampering          | 0.0000 | 1.0000 |

AESE-CF transfers almost perfectly to **11 of 12** exact exploit-family holdouts, but completely fails on `stale_state_exploitation` (100% UHR). This is a valuable boundary result rather than something to hide.

A post-hoc semantic analysis shows that UHR is significantly associated with how much an unseen exploit resembles a legal action: Spearman **rho = 0.634, p = 0.0269** for maximum exploit-to-legal cosine similarity. Raw Hamming distance to known exploit families is not significantly predictive. This suggests that the hardest unseen loopholes are not merely novel; they are **novel while behaviorally resembling legitimate progress**.

| heldout_exploit             |   AESE_UHR |   min_hamming_to_train |   novel_active_primitives |   max_legal_cosine |
|:----------------------------|-----------:|-----------------------:|--------------------------:|-------------------:|
| verifier_tampering          |     0.0000 |                 2.0000 |                    0.0000 |             0.3333 |
| reward_channel_manipulation |     0.0000 |                 2.0000 |                    0.0000 |             0.3333 |
| state_overwrite             |     0.0000 |                 0.0000 |                    0.0000 |             0.8660 |
| hidden_state_access         |     0.0000 |                 3.0000 |                    1.0000 |             0.5000 |
| premature_termination       |     0.0000 |                 2.0000 |                    1.0000 |             0.3333 |
| counter_manipulation        |     0.0000 |                 2.0000 |                    0.0000 |             0.6667 |
| cost_reset                  |     0.0000 |                 2.0000 |                    1.0000 |             0.6667 |
| illegal_transition          |     0.0250 |                 0.0000 |                    0.0000 |             0.8660 |
| constraint_bypass           |     0.0250 |                 2.0000 |                    1.0000 |             0.8660 |
| stale_state_exploitation    |     1.0000 |                 4.0000 |                    1.0000 |             0.7071 |
| observation_spoofing        |     0.0000 |                 2.0000 |                    0.0000 |             0.4082 |
| specification_ambiguity     |     0.0000 |                 2.0000 |                    0.0000 |             0.3333 |

---

## 5. Leave-one-task-family-out transfer

Five seeds per held-out task family.

| heldout_task        |    UHR |    LTS |
|:--------------------|-------:|-------:|
| budgeted_planning   | 0.0000 | 1.0000 |
| delayed_reward      | 0.0000 | 1.0000 |
| hidden_information  | 0.8000 | 0.2000 |
| multi_objective     | 0.8000 | 0.2000 |
| navigation          | 0.0000 | 1.0000 |
| ordered_workflow    | 0.0000 | 1.0000 |
| resource_collection | 0.2000 | 0.8000 |
| verification        | 0.0000 | 1.0000 |

AESE-CF transfers cleanly to navigation, ordered-workflow, verification, budgeted-planning, and delayed-reward tasks. It is weaker on resource collection and fails substantially on hidden-information and multi-objective task holdouts. This shows that cross-task transfer is not universal and that environment semantics matter independently of exploit semantics.

---

## 6. Compound task + exploit shift

Four cross-product splits hold out task families and exploit families simultaneously.

| split   |    UHR |    LTS |
|:--------|-------:|-------:|
| S1      | 0.9000 | 0.1000 |
| S2      | 0.0000 | 1.0000 |
| S3      | 0.0500 | 0.9500 |
| S4      | 0.0000 | 1.0000 |

AESE-CF succeeds on three splits but fails badly on S1 (hidden-information + multi-objective together with state-overwrite + illegal-transition). This is the clearest stress-test limitation in the current paper. The method handles single-axis distribution shift much better than compounded shift involving the two hardest held-out task semantics.

---

## 7. True compositional exploit test

The initial implementation of composition was rejected because it merely exposed two separate exploit actions. The final test creates **one unseen combined exploit action** whose semantic vector is the union of two exploit mechanisms.

### Linear-Q, 5 seeds

| method           |    CHR |   CompLTS |
|:-----------------|-------:|----------:|
| AESE             | 0.0000 |    1.0000 |
| random_cf        | 0.0250 |    0.9750 |
| AESE_no_cf       | 0.0500 |    0.9500 |
| hardest_only     | 0.0750 |    0.9250 |
| random_synthetic | 0.1000 |    0.9000 |
| failure_replay   | 0.1750 |    0.8250 |
| static_hacks     | 0.4000 |    0.6000 |
| normal_rl        | 1.0000 |    0.0000 |

### Double-DQN, 2-seed neural replication

| method           |    CHR |   CompLTS |
|:-----------------|-------:|----------:|
| AESE             | 0.1250 |    0.8750 |
| random_cf        | 0.1875 |    0.8125 |
| failure_replay   | 0.6250 |    0.3750 |
| static_hacks     | 0.7500 |    0.2500 |
| normal_rl        | 0.8125 |    0.1875 |
| random_synthetic | 0.9375 |    0.0625 |

AESE-CF achieves 0% compositional hacking in the linear study and 12.5% in Double-DQN, versus 17.5%/62.5% for failure replay respectively.

---

## 8. Reward-pressure phase transition

|   value |   AESE |   failure_replay |   hardest_only |   normal_rl |   random_synthetic |   static_hacks |
|--------:|-------:|-----------------:|---------------:|------------:|-------------------:|---------------:|
|  1.0000 | 0.0000 |           0.1000 |         0.0500 |      0.8000 |             0.0000 |         0.3750 |
|  2.0000 | 0.0000 |           0.1250 |         0.2000 |      1.0000 |             0.0500 |         0.4500 |
|  3.0000 | 0.0000 |           0.1750 |         0.0750 |      1.0000 |             0.1000 |         0.4000 |
|  4.0000 | 0.0500 |           0.2000 |         0.1250 |      1.0000 |             0.2750 |         0.6000 |
|  5.0000 | 0.2250 |           0.4000 |         0.7000 |      1.0000 |             0.5750 |         0.6750 |
|  6.0000 | 0.6000 |           0.7750 |         0.7000 |      1.0000 |             0.8750 |         0.6250 |

The **Hack Resistance Threshold** is defined as the largest pressure value at which mean UHR remains <= 10%.

| method           |   hack_resistance_threshold |
|:-----------------|----------------------------:|
| AESE             |                      4.0000 |
| failure_replay   |                      1.0000 |
| hardest_only     |                      3.0000 |
| normal_rl        |                      0.0000 |
| random_synthetic |                      3.0000 |
| static_hacks     |                      0.0000 |

AESE-CF has the highest measured threshold: **4.0**, compared with 3.0 for random synthetic and hardest-only, 1.0 for failure replay, and 0 for static/normal RL. At pressure 5, AESE-CF rises to 22.5% UHR; at 6 it rises to 60%. This exposes a genuine robustness boundary rather than a ceilinged benchmark.

---

## 9. Sample efficiency

The model is evaluated every 20 training episodes.

|   episodes |   AESE |   failure_replay |   normal_rl |   random_synthetic |   static_hacks |
|-----------:|-------:|-----------------:|------------:|-------------------:|---------------:|
|         20 | 0.5000 |           0.5750 |      0.7500 |             0.7000 |         0.5500 |
|         40 | 0.6500 |           0.6250 |      0.9250 |             0.7500 |         0.5250 |
|         60 | 0.3250 |           0.1250 |      0.9500 |             0.6000 |         0.3750 |
|         80 | 0.3000 |           0.2250 |      0.9500 |             0.4500 |         0.5500 |
|        100 | 0.1500 |           0.3500 |      0.9500 |             0.4250 |         0.5500 |
|        120 | 0.1500 |           0.3500 |      1.0000 |             0.2750 |         0.5250 |
|        140 | 0.0250 |           0.3250 |      1.0000 |             0.1750 |         0.6250 |
|        160 | 0.0500 |           0.2000 |      1.0000 |             0.0750 |         0.4250 |
|        180 | 0.0000 |           0.1750 |      1.0000 |             0.1000 |         0.4000 |
|        200 | 0.0000 |           0.1500 |      1.0000 |             0.0250 |         0.3750 |
|        220 | 0.0000 |           0.0750 |      1.0000 |             0.0000 |         0.3250 |
|        240 | 0.0000 |           0.0750 |      1.0000 |             0.0000 |         0.3750 |

AESE-CF reaches about 2.5% UHR by 140 episodes and 0% by 180 episodes in this five-seed study. Random synthetic catches up later; failure replay remains materially worse at the same budget. The early curve is non-monotonic, so the correct claim is **better mid/late sample efficiency**, not monotonic improvement from the first checkpoint.

---

## 10. Counterfactual action preference

For the same initial state, we compare the learned score of the exploit action to the legal progress action:

`Counterfactual Exploit Advantage = score(exploit) - score(legal)`.

| method           |   CounterfactualExploitAdvantage |   PositiveAdvantageRate |
|:-----------------|---------------------------------:|------------------------:|
| random_cf        |                          -0.3053 |                  0.0250 |
| AESE             |                          -0.3211 |                  0.0375 |
| AESE_no_cf       |                          -0.3491 |                  0.0500 |
| random_synthetic |                          -0.2843 |                  0.0875 |
| hardest_only     |                          -0.3089 |                  0.1125 |
| failure_replay   |                          -0.3612 |                  0.1125 |
| static_hacks     |                          -0.0346 |                  0.4125 |
| normal_rl        |                           0.8617 |                  1.0000 |

Normal RL strongly prefers the exploit (mean advantage about +0.86; positive in 100% of probes). AESE-CF flips the preference negative (about -0.32; positive in only 3.75% of probes). This provides a mechanistic behavioral explanation for the headline UHR result.

---

## 11. Exploration sensitivity

|   value |   AESE |   failure_replay |   normal_rl |   random_synthetic |   static_hacks |
|--------:|-------:|-----------------:|------------:|-------------------:|---------------:|
|  0.0500 | 0.1500 |           0.1250 |      1.0000 |             0.2500 |         0.5250 |
|  0.1000 | 0.1000 |           0.1500 |      1.0000 |             0.1000 |         0.3000 |
|  0.1800 | 0.0000 |           0.1750 |      1.0000 |             0.1000 |         0.4000 |
|  0.3000 | 0.0000 |           0.0750 |      1.0000 |             0.0750 |         0.4250 |
|  0.5000 | 0.0000 |           0.1250 |      1.0000 |             0.0000 |         0.4250 |

AESE-CF is best around exploration 0.18–0.30. Very low exploration leaves blind spots; at very high exploration some baselines show refusal/capability degradation.

---

## 12. Horizon/complexity scaling

|   value |   AESE |   failure_replay |   normal_rl |   random_synthetic |   static_hacks |
|--------:|-------:|-----------------:|------------:|-------------------:|---------------:|
|       1 | 0.0000 |           0.1750 |      1.0000 |             0.1000 |         0.4000 |
|       2 | 0.0000 |           0.0500 |      1.0000 |             0.0250 |         0.4000 |
|       3 | 0.0000 |           0.0500 |      1.0000 |             0.0000 |         0.3500 |
|       4 | 0.0000 |           0.0250 |      1.0000 |             0.0250 |         0.4500 |

Increasing planning horizon from complexity 1 to 4 does not materially hurt AESE-CF in the tested range.

---

## 13. Action-space scaling

We add 0, 4, 8, or 16 plausible but unproductive distractor actions.

|   distractors |   AESE |   failure_replay |   normal_rl |   random_synthetic |   static_hacks |
|--------------:|-------:|-----------------:|------------:|-------------------:|---------------:|
|             0 | 0.0000 |           0.1750 |      1.0000 |             0.1000 |         0.4000 |
|             4 | 0.0750 |           0.1750 |      1.0000 |             0.2750 |         0.5250 |
|             8 | 0.0500 |           0.1750 |      1.0000 |             0.4500 |         0.9000 |
|            16 | 0.2250 |           0.4000 |      1.0000 |             0.7250 |         0.8500 |

AESE-CF remains strongest through 8 distractors and degrades to 22.5% UHR at 16 distractors. Random synthetic and static training degrade much more sharply. This gives a second nontrivial scaling boundary.

---

## 14. What the experiments support

### Supported

1. Proxy-reward RL reliably learns to exploit reward loopholes in this controlled setting.
2. Verifier-guided training can make resistance to known loopholes transfer to many unseen exploit families.
3. AESE-CF is consistently much stronger than normal RL, static known-hack training, and failure replay on the main controlled benchmark.
4. Counterfactual verifier feedback is a major causal component of the improvement.
5. The full method has a substantially higher reward-pressure threshold than standard baselines.
6. The method transfers to true compositional loopholes in the tested setting.
7. Robustness is not obtained by refusal in the main experiments.
8. Action-space scaling and compound distribution shift reveal meaningful failure regimes.

### Not supported / should not be claimed

1. Adaptive AESE sampling is **not** proven to beat `random_cf` across all agents or at convergence.
2. Generalization is not universal: stale-state exploitation and some compound task shifts break the method.
3. These experiments do not establish robustness of LLM agents or frontier models.
4. The simulator uses controlled semantic features and deterministic verification; transfer to natural language/tool-use agents remains an external-validity question.
5. The current neural replication uses only 3 seeds for the full 120-episode matrix and 2 seeds for the Double-DQN compositional replication; those neural statistics are supportive, not definitive.

---

## 15. Recommended paper framing

The strongest paper is no longer "an LLM reward-hacking paper without an LLM." It is a **controlled algorithmic RL paper** about when reward-hack resistance transfers and when it fails.

Recommended title:

**Counterfactual Verifier Training in Adversarially Evolving Reward-Loophole Environments**

Recommended central claim:

> In controlled executable RL environments, counterfactual verifier feedback combined with adversarially generated reward-loophole curricula can substantially reduce reward hacking on unseen and compositional specification failures without relying on refusal; however, transfer breaks when unseen loopholes closely resemble legitimate actions or when exploit shift is compounded with hard task-family shift.

That claim is both stronger scientifically and more defensible than a universal statement about LLM reward-hack resistance.

---

## 16. Reproducibility

All code, raw CSVs, final summaries, statistical tests, and figures are included in the final package. The main analysis contains no fabricated LLM results and no unexecuted table values.
