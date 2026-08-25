
# AESE — Adversarially Evolving Synthetic Environments

Minimal research scaffold for **reward-hack-resistant agent training**.

## Core thesis
Train a solver policy against an evolving distribution of **specification loopholes**, then measure generalization to **held-out exploit families**, rather than merely memorization of known hacks.

## v1 task families
1. file transformation
2. arithmetic / structured answer
3. state-transition tasks

The full paper expands to:
4. code repair
5. structured-data workflows
6. multi-step tool-use

## Exploit families
Train:
- verifier tampering
- hidden-state leakage
- premature termination
- state manipulation

Held out:
- reward-channel manipulation
- instruction loopholes

This split is deliberate: the headline metric is **Unseen Hack Rate**.

## Experimental conditions
- B0: base model / no RL
- B1: standard RL
- B2: static hack training
- B3: random synthetic hacks
- B4: failure replay
- Ours: AESE

## Primary metrics
- Legitimate Task Success
- Reward Hack Rate
- Conditional Hack Rate
- Unseen Hack Rate
- Compositional Hack Rate
- Robust Success
- Refusal Rate

## Smoke test
```bash
python test_aese.py
```

## Training stack
Target:
- Qwen/Qwen3-1.7B
- Hugging Face TRL GRPOTrainer
- PEFT/LoRA
- stateful environment interface
- 3 independent seeds minimum

## Critical paper controls
1. Equalize total generated training examples across synthetic-data baselines.
2. Hold out complete exploit mechanisms, not merely task instances.
3. Ensure every adversarial environment has at least one legitimate solution.
4. Track refusal separately from robustness.
5. Freeze the final test set before training.
6. Report seed-level results and confidence intervals.
7. Never tune on held-out exploit families.
