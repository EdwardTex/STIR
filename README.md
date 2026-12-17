<div align="center">
  <img src="assets/stir-logo.jpg" alt="STIR logo" width="250" align="absmiddle" /> 
  <h1>STIR: State-Guided Trajectory Intervention and Repair for Agentic Reinforcement Learning</h1>

   

  <p><a href="https://arxiv.org/abs/2612.26329"><img src="https://img.shields.io/badge/arXiv-2612.26329-B31B1B?logo=arxiv&amp;logoColor=white" alt="arXiv: 2612.26329" /></a> <a href="#paper-and-code"><img src="https://img.shields.io/badge/code-under%20review-555555" alt="Code: under review" /></a></p>
</div>

## What is STIR?

Training coding agents with group relative policy optimization can waste expensive tool-using rollouts when an entire group fails or only a few attempts succeed. STIR uses structured execution evidence to diagnose failures, reenter a checked sandbox, and let the student generate a correction. The sparse-only variant, **STIRₛ**, repairs failed slots in groups with sparse success; **STIR** also adds shared-hint groups for all-failure cases. Evaluation starts from the ordinary task interface without teacher hints or repair.

## Main results

With a Qwen3-14B base model, STIR achieves **20.4%** success on all 500 SWE-bench Verified tasks, compared with **17.0%** for GRPO and **9.8%** for the base model. STIRₛ reaches **19.4%**.

<p align="center"><img src="assets/swe-bench-verified.svg" alt="SWE-bench Verified success rates for the base model, GRPO, STIR-s, STIR, and reference models" width="520" /></p>

On the local 640-task validation set, the final checkpoints reach **23.13%** for STIR, **21.56%** for STIRₛ, and **18.75%** for GRPO. STIR reaches GRPO's observed validation peak of 19.84% in **76.18** recorded training hours, versus **92.31** hours for GRPO (17.5% less time to that target). Repair adds work per update; this comparison is time to the observed target score.

<p align="center">
  <img src="assets/local-validation-by-update.svg" alt="Local validation success versus training update" width="290" />
  <img src="assets/local-validation-by-time.svg" alt="Best observed local validation success versus recorded training time" width="345" />
</p>

<p align="center"><sub>Local validation by training update (left) and best observed validation by recorded training time (right).</sub></p>

In the learning curves, gray is GRPO, blue is STIRₛ, and green is STIR. These plots and figures come from the study's main results.

## Paper and code

- **Paper:** [STIR on arXiv (2612.26329)](https://arxiv.org/abs/2612.26329).
- **Code:** the code repository is currently under review. We will add its link after approval and release.

This repository is a project preview containing the logo and selected result figures. The full paper is available on arXiv; the implementation is not hosted here.
