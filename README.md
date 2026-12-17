<div align="center">
  <img src="assets/stir-logo.jpg" alt="STIR logo" width="220" />

  # STIR

  **State-Guided Trajectory Intervention and Repair for Agentic Reinforcement Learning**

  [arXiv: coming soon](#paper-and-code) · [Code: under review](#paper-and-code)
</div>

## What is STIR?

Training coding agents with group relative policy optimization can waste expensive tool-using rollouts when an entire group fails or only a few attempts succeed. STIR uses structured execution evidence to diagnose failures, reenter a checked sandbox, and let the student generate a correction. The sparse-only variant, **STIRₛ**, repairs failed slots in groups with sparse success; **STIR** also adds shared-hint groups for all-failure cases. Evaluation starts from the ordinary task interface without teacher hints or repair.

## Main results

With a Qwen3-14B base model, STIR achieves **20.4%** success on all 500 SWE-bench Verified tasks, compared with **17.0%** for GRPO and **9.8%** for the base model. STIRₛ reaches **19.4%**.

![SWE-bench Verified success rates for the base model, GRPO, STIR-s, STIR, and reference models](assets/swe-bench-verified.png)

On the local 640-task validation set, the final checkpoints reach **23.13%** for STIR, **21.56%** for STIRₛ, and **18.75%** for GRPO. STIR reaches GRPO's observed validation peak of 19.84% in **76.18** recorded training hours, versus **92.31** hours for GRPO (17.5% less time to that target). Repair adds work per update; this comparison is time to the observed target score.

| Validation by training update | Best observed validation by recorded training time |
| :---: | :---: |
| ![Local validation success versus training update](assets/local-validation-by-update.png) | ![Best observed local validation success versus recorded training time](assets/local-validation-by-time.png) |

In the learning curves, gray is GRPO, blue is STIRₛ, and green is STIR. These plots and figures come from the study's main results.

## Paper and code

- **Paper (arXiv):** coming soon. The link will be added here when available.
- **Code:** the code repository is currently under review. We will add its link after approval and release.

This repository is a project preview containing the logo and selected result figures. The paper and implementation are not hosted here.
