# From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models

[![Preprints](https://img.shields.io/badge/Preprints-Paper-blue)](https://www.preprints.org/frontend/manuscript/412c5de33e20b4c7364a754d6fcab767/download_pub)

[简体中文](README.zh-CN.md)

<a id="definition"></a>

## What Is Model Fusion?

Given a set of source models, **model fusion** aims to integrate their capabilities, knowledge, representations, or behaviors into a single target model, so that the resulting model can operate at inference time without relying on complete source models.

A living taxonomy and reading map for **model fusion in large language models**, organized around the survey:

**From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models**.

This repository is designed for researchers and practitioners who want to locate model-fusion work by the signal used to build the target model:

- **Taxonomy:** parameter-level, representation-level, and behavior-level fusion.
- **Paper map:** representative methods, surveys, benchmarks, toolkits, and application areas.
- **Update trail:** a maintainable single-page index for new papers, code releases, and venue updates.

<p align="center">
  <img src="./imgs/three_levels_tradeoffs.png" alt="Tradeoffs across three model fusion levels" width="820"/>
</p>

This figure summarizes the practical trade-offs across the three fusion levels, including their fusion signals, data requirements, access needs, and typical failure modes.

<p align="center">
  <img src="./imgs/figure2_attention_aware_timeline.jpg" alt="Timeline of model fusion research attention" width="820"/>
</p>

This progress timeline shows that model fusion has attracted steadily increasing researcher attention since 2023. The trend is also reflected in industrial practice, where on-policy distillation (OPD) is increasingly used to integrate or recover model capabilities in systems such as DeepSeek-V4, NVIDIA Nemotron-Cascade 2, and GLM-5.

The public preprint is linked by the badge above. The local survey draft is available at `main.pdf`.

---

<a id="news"></a>

## News

- 2026-05-29: Paper released on Preprints.

---

<a id="overview"></a>

## Overview

Model fusion integrates capabilities, knowledge, representations, or behaviors from source models into a single target model that can be used without complete source models at inference time. This survey organizes prior work by the main fusion signal: parameters, intermediate representations, or observable behaviors. It also covers metrics, benchmarks, applications, challenges, and future directions for reliable model fusion.

<p align="center">
  <img src="./imgs/figure1_general_model_fusion.png" alt="General model fusion pipeline" width="820"/>
</p>

---

## Framework

- [What Is Model Fusion?](#definition)
- [News](#news)
- [Overview](#overview)
- [Scope and Placement Rules](#scope-rules)
- [Taxonomy](#taxonomy)
- [Surveys](#surveys)
- [Parameter-Level Fusion](#parameter-level)
  - [Arithmetic Rules](#param-arithmetic)
  - [Subspace Methods](#param-subspace)
  - [Optimization Methods](#param-optimization)
  - [Module Fusion](#param-module)
- [Representation-Level Fusion](#representation-level)
  - [Weighting and Representation Matching](#repr-weighting)
  - [Closed-Form Representation Solvers](#repr-closed-form)
  - [Backpropagation-Based Representation Transfer](#repr-backpropagation)
- [Behavior-Level Fusion](#behavior-level)
  - [Distribution Fusion](#behavior-distribution)
  - [Demonstration Fusion](#behavior-demonstration)
  - [Feedback Fusion](#behavior-feedback)
  - [On-Policy and Trajectory-Level Fusion](#behavior-on-policy)
- [Benchmarks and Toolkits](#benchmarks-toolkits)
- [Applications](#applications)
- [Challenges](#challenges)
- [Notes](#notes)
- [Citation](#citation)

<a id="scope-rules"></a>

## Scope and Placement Rules

This index prioritizes work that contributes to model fusion for LLMs, MLLMs, or closely related neural models when the method or benchmark is useful for LLM fusion research.

- **Inclusion scope:** methods, surveys, benchmarks, toolkits, and application studies that combine or transfer capabilities from multiple source models, checkpoints, adapters, representations, outputs, preferences, or trajectories into one target model or deployment recipe.
- **Placement rule:** papers are grouped by the main fusion signal used to build or repair the target model. Boundary cases are placed under the level that best explains the core mechanism in the survey.
- **Distillation boundary:** teacher-student distillation is included when one or more independent teacher/source models transfer capabilities into a target model; pure self-distillation without a distinct source model is excluded.
- **Status convention:** `Venue` records the public venue or preprint source currently known to this repository. arXiv and preprint entries are kept when no archival venue is available.
- **Update convention:** accepted venues, code links, benchmark status, and newly released papers can be updated as the field changes.

---

<a id="taxonomy"></a>

## Taxonomy

The survey classifies model fusion by the main source signal used during fusion:

| Level | Main Signal | Typical Access Requirement | Typical Strength | Common Limitation |
| --- | --- | --- | --- | --- |
| Parameter-level fusion | Source weights, task vectors, checkpoints, modules | White-box parameter access | Low-cost direct construction of one deployable model | Sensitive to parameter alignment and source compatibility |
| Representation-level fusion | Hidden states, activations, attention maps, representation drift | Hidden-state or calibration access | Diagnoses and repairs internal mismatch | Needs calibration data and reliable layer/component matching |
| Behavior-level fusion | Logits, outputs, demonstrations, preferences, rewards, trajectories | Output/API access may be enough | Works for heterogeneous or closed-source models | Training/query cost and behavior aggregation risk |

<p align="center">
  <img src="./imgs/taxonomy.png" alt="Detailed model fusion taxonomy map" width="760"/>
</p>

---

<a id="surveys"></a>

## Surveys

| Paper Title | Year | Venue | Coverage |
| --- | :---: | :---: | --- |
| [From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models](https://www.preprints.org/frontend/manuscript/412c5de33e20b4c7364a754d6fcab767/download_pub) | 2026 | Preprints | Unified parameter-, representation-, and behavior-level model fusion |
| [Model Merging in the Era of Large Language Models: Methods, Applications, and Future Directions](https://arxiv.org/abs/2603.09938) | 2026 | arXiv | Parameter and representation-level model merging |
| [Model Merging in LLMs, MLLMs, and Beyond: Methods, Theories, Applications, and Opportunities](https://doi.org/10.1145/3787849) | 2026 | CSUR | Model merging methods, theories, and applications |
| [A Survey of On-Policy Distillation for Large Language Models](https://arxiv.org/abs/2604.00626) | 2026 | arXiv | Behavior-level on-policy distillation |
| [Scaling Intelligence Through Model Merging: A Comprehensive Survey](https://arxiv.org/abs/2505.02247) | 2025 | arXiv | Model merging and scalable model reuse |
| [Democratizing AI Through Model Fusion: A Comprehensive Review and Future Directions](https://www.sciencedirect.com/science/article/pii/S295016012500049X) | 2025 | AI Open | Broad model fusion review |
| [From Task-Specific Models to Unified Systems: A Review of Model Merging Approaches](https://arxiv.org/abs/2503.08998) | 2025 | arXiv | Model merging approaches |
| [A Survey on Model MoErging](https://openreview.net/forum?id=u0azVc9Y0y) | 2024 | arXiv | Routing and expert recycling |
| [Deep Model Fusion: A Survey](https://doi.org/10.1109/TNNLS.2025.3628666) | 2023 | arXiv | Model fusion before recent LLM-focused work |

---

<a id="parameter-level"></a>

## Parameter-Level Fusion

Parameter-level fusion directly operates on source parameters, parameter deltas, checkpoints, or modules to form the target model.

<a id="param-arithmetic"></a>

### Arithmetic Rules

Arithmetic rules combine source weights, checkpoints, or parameter deltas with fixed or lightly tuned coefficients. They are usually training-free or nearly training-free, but rely strongly on source-model compatibility.

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [SWA](http://auai.org/uai2018/proceedings/papers/313.pdf) | 2018 | UAI | Checkpoint trajectory | Checkpoints | CNN/CV classifiers |
| [Model Soups / Avg](https://proceedings.mlr.press/v162/wortsman22a.html) | 2022 | ICML | Same-base fine-tuned sources | Full weights | CLIP/ViT |
| [Task Arithmetic](https://openreview.net/forum?id=6t0Kwf8-jrj) | 2023 | ICLR | Same-base task vectors | Per-task vectors | CLIP, GPT-2, T5 |
| [TIES-Merging](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html) | 2023 | NeurIPS | Same-base task vectors | Per-task deltas | ViT, T5 |
| [DARE](https://proceedings.mlr.press/v235/yu24p.html) | 2024 | ICML | Homologous same-base models | Per-task deltas | BERT/RoBERTa, Llama |
| [DELLA-Merging](https://doi.org/10.48550/arXiv.2406.11617) | 2024 | arXiv | Same-base task vectors | Per-task deltas | Llama-2 experts |
| [DiffSoup](https://doi.org/10.1007/978-3-031-73036-8_15) | 2024 | ECCV | Shared diffusion checkpoint | Diffusion weights | Text-to-image diffusion |

<a id="param-subspace"></a>

### Subspace Methods

Subspace methods identify, reshape, or constrain structured directions in weight or update space. They aim to improve alignment and reduce task interference before or during merging.

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [KnOTS](https://openreview.net/pdf?id=67X93aZHII) | 2025 | ICLR | Same-base LoRA sources | LoRA task updates | CLIP-ViT, Llama3 |
| [DOP](https://arxiv.org/abs/2506.15453) | 2025 | NeurIPS | Sequential same-base sources | Task and merged updates | ViT, Flan-T5 |
| [Iso-C / CTS](https://arxiv.org/abs/2502.04959) | 2025 | ICML | Same-base task matrices | Aggregated task matrix | CLIP-ViT, LLMs |
| [TSV](https://openaccess.thecvf.com/content/CVPR2025/html/Gargiulo_Task_Singular_Vectors_Reducing_Task_Interference_in_Model_Merging_CVPR_2025_paper.html) | 2025 | CVPR | Same-base task matrices | Per-task matrices | CLIP-ViT |
| [STAR](https://aclanthology.org/2025.naacl-short.42/) | 2025 | NAACL | Same-base task vectors | Spectral task updates | LLMs |
| [Superpose Features](https://aclanthology.org/2025.emnlp-main.210/) | 2025 | EMNLP | Same-base task sources | Task-specific features | LLMs |
| [DC-Merge](https://arxiv.org/abs/2603.06242) | 2026 | CVPR | Task-adapted sources | Direction-consistent deltas | LLaVA |
| [Orthogonal Model Merging](https://arxiv.org/abs/2602.05943) | 2026 | arXiv | Same-base task sources | Orthogonal task directions | LLMs, VLMs |
| [Extra-Merge](https://arxiv.org/abs/2605.26484) | 2026 | ICML | Pre-training checkpoints | Rank-1 merge subspace | LLaMA-style LMs |
| [Saliency-Aware Model Merging](https://arxiv.org/abs/2606.00511) | 2026 | ICML | Same-base task sources | Saliency-weighted task vectors | Vision and language models |
| [ResMerge](https://arxiv.org/abs/2606.02252) | 2026 | arXiv | RL-trained LLM sources | Residual spectral task vectors | Reasoning LLMs |

<a id="param-optimization"></a>

### Optimization Methods

Optimization methods treat merge coefficients, task vectors, or transformation variables as explicit optimization targets. They use geometric, gradient-based, or conflict-aware objectives to correct harmful interactions among source updates.

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [AWD](https://arxiv.org/abs/2411.18729) | 2024 | arXiv | Same-base task vectors | Disentangled task vectors | ViT, RoBERTa |
| [WUDI](https://proceedings.mlr.press/v267/cheng25h.html) | 2025 | ICML | Same-base task vectors | Merged task vector | ViT, RoBERTa, Llama |
| [DOGE](https://arxiv.org/abs/2504.17085) | 2025 | ICML | Same-base task vectors | Modified merged update | Vision and NLP models |
| [NAN](https://arxiv.org/abs/2505.16148) | 2025 | arXiv | Same-base source models | Merge coefficients | LLMs, MLLMs |
| [MergOPT](https://openreview.net/forum?id=C21rz8mo65) | 2026 | ICLR | Fine-tuned source models | Merge-aware optimizer | LLM source models |
| [EvoGM](https://arxiv.org/abs/2605.29295) | 2026 | ICML | LLM source models | Evolutionary merge generator | Qwen/Llama LLMs |
| [GCWM](https://arxiv.org/abs/2605.09608) | 2026 | arXiv | Continual same-backbone updates | Cumulative update state | Qwen3 |
| [Tunable MAGMAX](https://arxiv.org/abs/2605.20803) | 2026 | arXiv | Continual source updates | Preference-aware merge weights | Continual learning |
| [ODE Perspective](https://arxiv.org/abs/2605.19409) | 2026 | ICML | Continual source updates | ODE-guided merge dynamics | Continual LLM merging |
| [Decentralized Instruction Tuning](https://arxiv.org/abs/2606.01717) | 2026 | ICML | Decentralized instruction-tuned sources | Conflict-aware weight merging | Qwen2.5-VL |
| [SWUDI](https://arxiv.org/abs/2606.07289) | 2026 | arXiv | Same-base multi-task sources | Spectral closed-form solver | LLMs, MLLMs |

<a id="param-module"></a>

### Module Fusion

Module fusion combines LoRA modules, adapters, projectors, or other pluggable components instead of full model weights. It is especially useful for parameter-efficient fine-tuning and skill composition.

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [AdapterSoup](https://aclanthology.org/2023.findings-eacl.144/) | 2023 | EACL Findings | Shared-backbone adapters | Adapters | GPT-2 |
| [Lora-Flow](https://aclanthology.org/2024.acl-long.699/) | 2024 | ACL | Shared-backbone LoRAs | LoRA modules | Llama-2 |
| [HydraOpt](https://aclanthology.org/2025.emnlp-main.1365/) | 2025 | EMNLP | Shared-backbone adapters | Low-rank adapters | Llama/Qwen-style LLMs |
| [LoRASoup](https://aclanthology.org/2025.coling-industry.14/) | 2025 | COLING Industry | Shared-backbone LoRAs | LoRA modules | Llama-7B |
| [RobustMerge](https://proceedings.neurips.cc/paper_files/paper/2025/hash/67101f97dc23fcc10346091181fff6cb-Abstract-Conference.html) | 2025 | NeurIPS | PEFT MLLM sources | Direction-robust PEFT modules | LLaVA |
| [Adaptive LoRA Merge](https://aclanthology.org/2025.findings-acl.990/) | 2025 | ACL | Same-base LoRA sources | LoRA modules and pruning | Low-resource generation |
| [Label-Free LoRA Merging](https://arxiv.org/abs/2603.26317) | 2026 | CVPR | Cross-task LoRA sources | Null-space compressed LoRAs | LLMs, VLMs |
| [Compress then Merge](https://arxiv.org/abs/2606.03723) | 2026 | ICML | Multiple LoRA sources | Compressed low-rank adapter | Llama-3 |
| [Preference Delta Aggregation](https://arxiv.org/abs/2606.00357) | 2026 | arXiv | Preference-tuned LoRA sources | Aggregated preference deltas | Qwen/Tulu LLMs |

---

<a id="representation-level"></a>

## Representation-Level Fusion

Representation-level fusion uses hidden states, activations, attention maps, or representation drift as the main signal for target construction or repair.

<a id="repr-weighting"></a>

### Weighting and Representation Matching

Weighting and representation-matching methods use hidden representations or activations to estimate fusion weights, saliency, or component correspondence. The representation signal guides how parameters, layers, modules, or matched units should be combined.

| Method | Year | Venue | Source Relation | Fused Scope | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [REPAIR](https://openreview.net/forum?id=gU5sJ6ZggcX) | 2023 | ICLR | Same architecture after permutation alignment | Normalization/statistics | CNN classifiers |
| [ZipIt!](https://openreview.net/pdf?id=LEYUkvdUhq) | 2024 | ICLR | Architecture-compatible sources | Linear and attention components | Vision Transformers/classifiers |
| [Transformer Fusion](https://openreview.net/forum?id=voM1Lp7n8a) | 2024 | ICLR | Aligned Transformer variants | Linear and attention components | Transformer encoders/enc-dec |
| [AIM](https://openreview.net/forum?id=T4qJuQCFAK) | 2025 | NeurIPS | Same-base LLM checkpoints | Full parameters | Decoder-only LLMs |
| [ACM](https://arxiv.org/abs/2505.14009) | 2025 | arXiv | Same-base LLM checkpoints | Full parameters | Decoder-only LLMs |
| [MAGIC](https://doi.org/10.48550/arXiv.2512.19320) | 2025 | arXiv | Same-base or aligned sources | Full parameters and normalization | CV and Llama merging |
| [SeMe](https://arxiv.org/abs/2505.20144) | 2025 | arXiv | Language-model sources | Semantic-aligned components | Language models |
| [Transport and Merge](https://arxiv.org/abs/2602.05495) | 2026 | arXiv | Heterogeneous LLM sources | Cross-architecture transported weights | LLMs |
| [Merging Beyond](https://arxiv.org/abs/2602.03237) | 2026 | arXiv | Sequential same-backbone updates | Full and linear parameters | Streaming LLM updates |
| [PivotMerge](https://arxiv.org/abs/2604.22823) | 2026 | arXiv | Heterogeneous MLLM sources | Post-alignment merged components | MLLMs |

<a id="repr-closed-form"></a>

### Closed-Form Representation Solvers

Closed-form solvers cast representation matching as local regression or output-matching problems and solve them analytically. They are most practical for linear, normalization, or adapter-like modules with aligned inputs.

| Method | Year | Venue | Source Relation | Fused Scope | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [RegMean](https://openreview.net/forum?id=FCnohuR6AnM) | 2023 | ICLR | Same architecture and tokenizer | Linear modules | Language models |
| [LoRM](https://openreview.net/forum?id=ROpY0qRUXL) | 2025 | ICLR | PEFT modules over compatible bases | Linear and LoRA modules | LoRA-equipped models |
| [IterIS](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_IterIS_Iterative_Inference-Solving_Alignment_for_LoRA_Merging_CVPR_2025_paper.html) | 2025 | CVPR | Compatible LoRA adapters | PEFT modules | Text-to-image, VLM, LLM adapters |
| [LOT-Merging](https://openreview.net/forum?id=79j0yD3DWU) | 2025 | NeurIPS | Same-base task-vector checkpoints | Linear and normalization modules | Transformer/LLM checkpoints |
| [RegMean++](https://openreview.net/forum?id=aHUzHRgC4m) | 2026 | TMLR | Same-family compatible models | Linear modules | Encoder, enc-dec, decoder-only |
| [FeatCal](https://arxiv.org/abs/2605.13030) | 2026 | arXiv | Heterogeneous or projection-needed sources | Linear, normalization, PEFT modules | Post-merging decoder-only LLMs |

<a id="repr-backpropagation"></a>

### Backpropagation-Based Representation Transfer

Backpropagation-based methods train the target model or added repair modules with representation losses. They can use hidden states, attention maps, or other internal signals to handle nonlinear mismatch, but require data and additional training.

| Method | Year | Venue | Source Relation | Fused Scope | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Patient KD](https://doi.org/10.18653/v1/d19-1441) | 2019 | EMNLP | Teacher-student | Full parameters | BERT-style encoders |
| [TinyBERT](https://aclanthology.org/2020.findings-emnlp.372) | 2020 | EMNLP Findings | Teacher-student | Full parameters | BERT-style encoders |
| [Task-aware LWD](https://proceedings.mlr.press/v202/liang23c.html) | 2023 | ICML | Teacher-student | Full parameters and adapters | LM compression |
| [Representation Surgery](https://arxiv.org/abs/2402.02705) | 2024 | ICML | Same-base multi-task merged models | Repair modules | Encoder-based multi-task models |
| [Surgeryv2](https://arxiv.org/abs/2410.14389) | 2024 | arXiv | Same-base multi-task merged models | Repair modules | Aligned-tokenizer settings |
| [ProbSurgery](https://openreview.net/forum?id=a02CH43z1G) | 2025 | ICML | Same-base multi-task merged models | Repair modules | Multi-task model merging |
| [RECALL](https://aclanthology.org/2025.emnlp-main.829/) | 2025 | EMNLP | Continual same-family checkpoints | Linear and normalization modules | In-domain checkpoint sequences |
| [NUFILT](https://openreview.net/forum?id=HDIf3fYqPP) | 2026 | ICLR | Continual same-backbone checkpoints | Full parameters and PEFT modules | Data-free continual merging |
| [OPRD](https://arxiv.org/abs/2606.06021) | 2026 | arXiv | Teacher on student rollouts | Full parameters via hidden states | Reasoning LLMs |

---

<a id="behavior-level"></a>

## Behavior-Level Fusion

Behavior-level fusion trains a target model using observable source behaviors such as token distributions, sampled responses, rationales, preferences, rewards, verifier labels, or trajectories.

<a id="behavior-distribution"></a>

### Distribution Fusion

Distribution fusion transfers source-provided soft labels, output distributions, token probabilities, or logits. It gives dense token-level supervision, but may require probability or logit access to the source models.

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Knowledge Distillation](http://arxiv.org/abs/1503.02531) | 2015 | NeurIPS DL Workshop | Teacher-student | Soft outputs | General neural networks |
| [DistilBERT](https://arxiv.org/abs/1910.01108) | 2019 | NeurIPS Workshop | BERT teacher-student | Token distributions | BERT encoders |
| [InfiGFusion](https://openreview.net/forum?id=qAggjeV2JO) | 2025 | NeurIPS | Multi-source LLMs | Logit geometry | Decoder-only LLMs |

<a id="behavior-demonstration"></a>

### Demonstration Fusion

Demonstration fusion learns from source-generated responses, rationales, reasoning traces, tool-use traces, or trajectories. It only needs sampled outputs, but can inherit source errors, style bias, or spurious reasoning.

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Instruction Distillation](https://arxiv.org/abs/2212.13972) | 2023 | arXiv | Stronger teacher | Instruction responses | LLM rankers |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | 2023 | GitHub | API teacher | Assistant demonstrations | Chatbot tuning |
| [Distilling Step-by-Step](https://arxiv.org/abs/2305.02301) | 2023 | ACL | Larger LLM teacher | Rationales and labels | Small reasoning LMs |
| [Teaching Small LMs to Reason](https://aclanthology.org/2023.acl-short.151) | 2023 | ACL | Reasoning teacher | Chain-of-thought rationales | Small LMs |

<a id="behavior-feedback"></a>

### Feedback Fusion

Feedback fusion transfers preferences, scores, critiques, corrections, rewards, or verifier labels from source models or source-derived supervision. It is useful for alignment and safety transfer when parameters, hidden states, or full distributions are unavailable.

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Zephyr](https://openreview.net/forum?id=aKkAwZB6JV) | 2024 | COLM | Aligned teacher | Preference data | Chat alignment |
| [FuseChat](https://aclanthology.org/2025.emnlp-main.1096/) | 2025 | EMNLP | Chat-model sources | Responses and preferences | Chat fusion |
| [InfiFPO](https://openreview.net/forum?id=ZwBtDbuzjY) | 2025 | NeurIPS | Source preferences | Preference optimization | LLM fusion |

<a id="behavior-on-policy"></a>

### On-Policy and Trajectory-Level Fusion

On-policy and trajectory-level fusion obtains supervision on states induced by the target model itself, such as generated prefixes, responses, or multimodal trajectories. This reduces train-test state mismatch compared with fixed off-policy behavior data, but increases querying and training cost.

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [DAgger](https://proceedings.mlr.press/v15/ross11a.html) | 2011 | AISTATS | Expert policy | Learner-state actions | Imitation learning |
| [GKD / OPD](https://arxiv.org/abs/2306.13649) | 2024 | ICLR | Teacher on student states | Self-generated sequences | Autoregressive LMs |
| [CORD](https://arxiv.org/abs/2601.16547) | 2026 | arXiv | Text-conditioned internal teacher | Audio-conditioned rollouts | Audio LLM reasoning |
| [Prefix OPD](https://arxiv.org/abs/2602.15260) | 2026 | arXiv | Teacher on short student prefixes | Prefix-level token signals | Efficient reasoning OPD |
| [SODA](https://arxiv.org/abs/2604.03873) | 2026 | arXiv | Black-box teacher | Semi-on-policy data | Black-box distillation |
| [EOPD](https://arxiv.org/abs/2603.07079) | 2026 | ICML | Uncertainty-aware teacher | Entropy-aware KL signals | Stable reasoning OPD |
| [DP-OPD](https://arxiv.org/abs/2604.04461) | 2026 | arXiv | Private teacher supervision | DP token-level signals | Privacy-preserving OPD |
| [SCOPE](https://arxiv.org/abs/2604.10688) | 2026 | arXiv | Correctness-routed teacher | Calibrated KL and MLE signals | Signal-adaptive OPD |
| [TCOD](https://arxiv.org/abs/2604.24005) | 2026 | arXiv | Temporal curriculum teacher | Multi-turn rollout curriculum | Autonomous agents |
| [Lightning OPD](https://arxiv.org/abs/2604.13010) | 2026 | arXiv | Teacher-logit source | Offline OPD signals | Reasoning LLMs |
| [TIP](https://arxiv.org/abs/2604.14084) | 2026 | arXiv | Sampled-token teacher | Token-importance signals | Token-efficient OPD |
| [Demystifying OPD](https://arxiv.org/abs/2604.08527) | 2026 | arXiv | Rollout teacher | Stabilized token signals | OPD stabilization |
| [MAD-OPD](https://arxiv.org/abs/2605.01347) | 2026 | arXiv | Multi-agent teacher debate | Debate-derived supervision | Multi-agent OPD |
| [SOD](https://arxiv.org/abs/2605.07725) | 2026 | arXiv | Teacher on tool-use steps | Step-weighted token signals | Small LLM agents |
| [Draft-OPD](https://arxiv.org/abs/2605.29343) | 2026 | arXiv | Target verifier teacher | Draft-induced error states | Speculative draft models |
| [SFD / Lookahead Group Reward](https://arxiv.org/abs/2605.30833) | 2026 | arXiv | Teacher confidence lookahead | Group-normalized lookahead rewards | Long-horizon OPD |
| [TRB](https://arxiv.org/abs/2605.31159) | 2026 | arXiv | Trust-region teacher blending | Warmed-up rollout policies | Stable OPD warmup |
| [POPD / TOPD](https://arxiv.org/abs/2605.31490) | 2026 | arXiv | Teacher on controlled rollouts | Progressive/truncated horizons | Rollout-efficient OPD |
| [Trajectory-aware OPD](https://arxiv.org/abs/2606.00305) | 2026 | arXiv | Near-future teacher guidance | Multi-token trajectory signals | Reasoning-trajectory repair |
| [OPD+](https://arxiv.org/abs/2606.01039) | 2026 | arXiv | f-divergence teacher objective | Corrected advantage signals | Generalized OPD optimization |
| [TrOPD](https://arxiv.org/abs/2606.01249) | 2026 | arXiv | Trust-region teacher supervision | Reliable token-level regions | Distribution-mismatch OPD |
| [Video-OPD](https://arxiv.org/abs/2602.02994) | 2026 | arXiv | Multimodal teacher | Video trajectories | Video grounding MLLMs |
| [X-OPD](https://arxiv.org/abs/2603.24596) | 2026 | arXiv | Cross-modal teacher | Speech trajectories | Speech LLM alignment |
| [Uni-OPD](https://arxiv.org/abs/2605.03677) | 2026 | arXiv | Single or multiple teachers | Dual-perspective OPD signals | LLMs, MLLMs |
| [vOPD](https://arxiv.org/abs/2605.07865) | 2026 | arXiv | Teacher on student states | Control-variate token signals | Reasoning LLMs |
| [EffOPD](https://arxiv.org/abs/2605.11739) | 2026 | arXiv | Teacher on student states | Extrapolated update signals | Efficient OPD |
| [dGRPO](https://arxiv.org/abs/2605.12227) | 2026 | arXiv | Stronger teacher | Dense OPD plus rewards | Long-context reasoning |
| [MOPD](https://arxiv.org/abs/2605.12652) | 2026 | arXiv | Peer-conditioned teacher | Multi-rollout success/failure signals | Reasoning and tool use |
| [TGPO](https://arxiv.org/abs/2605.13230) | 2026 | arXiv | Teacher-guided policy | Token guidance plus rewards | Reasoning LLMs |
| [f-OPD](https://arxiv.org/abs/2605.17862) | 2026 | arXiv | Teacher on buffered rollouts | Freshness-aware signals | Long-horizon agents |
| [TA-OPD](https://arxiv.org/abs/2605.26844) | 2026 | arXiv | Teacher on student rollouts | Teachability-selected tokens | Reasoning LLMs |
| [ESR](https://arxiv.org/abs/2605.27028) | 2026 | arXiv | Teacher on early rollouts | Early-stopped token signals | Efficient OPD |
| [CaMOPD](https://arxiv.org/abs/2605.27115) | 2026 | arXiv | Multiple teachers | Counteraction-aware token gaps | Capability recovery |
| [Data-Efficient ASR OPD](https://arxiv.org/abs/2605.28139) | 2026 | arXiv | Qwen-ASR teacher | Audio-conditioned rollouts | Speech LMs |
| [ADWIN](https://arxiv.org/abs/2605.28396) | 2026 | arXiv | Teacher on adaptive windows | Horizon-aware prefix signals | Efficient reasoning OPD |
| [RAFT](https://arxiv.org/abs/2606.00147) | 2026 | arXiv | Frozen source checkpoint | Answer-conditioned trajectories | Domain fine-tuning |
| [VGS](https://arxiv.org/abs/2606.00564) | 2026 | arXiv | Vision-language teacher | Visual-grounding gradients | VLM reasoning |
| [OmniOPD](https://arxiv.org/abs/2606.01476) | 2026 | arXiv | Black-box teacher | Chunk-level semantic signals | Logit-free OPD |
| [FiRe-OPD](https://arxiv.org/abs/2606.02684) | 2026 | arXiv | Single or multiple teachers | Filtered and reweighted signals | Selective OPD |
| [GNDPO](https://arxiv.org/abs/2606.09091) | 2026 | arXiv | Stronger multimodal teacher | Globally normalized advantages | MLLM reasoning |
| [SG-OPD](https://arxiv.org/abs/2606.09304) | 2026 | arXiv | Teacher plus verifier | Sign-consistency gated signals | Math reasoning |
| [Cross-Tokenizer OPD](https://arxiv.org/abs/2606.09456) | 2026 | arXiv | Cross-family teacher | Token-mapped distributions | Cross-tokenizer LLMs |
| [KAT](https://arxiv.org/abs/2606.09471) | 2026 | arXiv | Teacher on student rollouts | KL-trap termination signals | Efficient OPD |

---

<a id="benchmarks-toolkits"></a>

## Benchmarks and Toolkits

| Resource | Year | Venue | Modalities | Heterogeneity | Fusion Type | Evaluation Focus | Open |
| --- | :---: | :---: | --- | :---: | --- | --- | :---: |
| [Realistic Evaluation](https://arxiv.org/abs/2409.18314) | 2024 | arXiv | Vision, text | Partial | Vision/text merging | Accuracy, compositionality | Yes |
| [Model-GLUE](https://arxiv.org/abs/2410.05357) | 2024 | NeurIPS Datasets and Benchmarks | LLM | Yes | Heterogeneous LLM merging | Model selection, aggregation | Yes |
| [MergeKit](https://aclanthology.org/2024.emnlp-industry.36/) | 2024 | EMNLP Industry | LLM | Partial | Recipe-based merging | Leaderboard performance | Yes |
| [EMR-Merging](https://arxiv.org/abs/2405.17461) | 2024 | NeurIPS | Vision, text, LLM, MLLM | Partial | Tuning-free merging | Accuracy, scalability | Yes |
| [Merging at Scale](https://arxiv.org/abs/2412.04144) | 2024 | arXiv | LLM | No | LLM merging | Scaling, expert count | No |
| [SMM-Bench](https://openreview.net/forum?id=34p2hPxY3P) | 2025 | AutoML | LLM | Partial | Surrogate merge search | Search cost, ranking | Yes |
| [Mergenetic](https://aclanthology.org/2025.acl-demo.55/) | 2025 | ACL Demo | LLM | Partial | Evolutionary merging | Fitness, search efficiency | Yes |
| [FusionBench](http://jmlr.org/papers/v26/25-1243.html) | 2025 | JMLR | Vision, text, LLM, MLLM | Partial | Merging, ensemble, mixing | Accuracy, robustness, OOD | Yes |
| [MergeBench](https://openreview.net/forum?id=rw50iUoyLu) | 2025 | NeurIPS Datasets and Benchmarks | LLM | No | Domain LLM merging | Accuracy, forgetting, runtime | Yes |
| [OptMerge](https://arxiv.org/abs/2505.19892) | 2026 | ICLR | MLLM | Yes | MLLM merging | VQA, OCR, grounding | Yes |
| [Merging Scaling Law](https://arxiv.org/abs/2509.24244) | 2026 | ICML | LLM | No | Large-scale LLM merging | Scaling law, expert count | Yes |
| [M2RL](https://arxiv.org/abs/2602.12566) | 2026 | arXiv | LLM | No | RLVR merging / OPD | Synergy, interference, efficiency | Yes |

---

<a id="applications"></a>

## Applications

| Application | Typical Fusion Levels | Representative Directions |
| --- | --- | --- |
| Continual learning | Parameter, representation, behavior | Add new task/domain knowledge while limiting forgetting |
| Capability and domain integration | Parameter, representation, behavior | Combine task, domain, language, or expert capabilities |
| Safety and control | Parameter, behavior | Preserve safety, transfer alignment, weaken unwanted behavior |
| Model compression | Representation, behavior, module-level parameter fusion | Transfer or fold multiple source capabilities into compact deployable targets |

---

<a id="challenges"></a>

## Challenges

| Challenge | Why It Matters |
| --- | --- |
| Theoretical foundations and applicability conditions | The field still lacks clear rules for when each fusion level works under different source compatibility, task conflict, data access, and target-capacity conditions |
| Heterogeneous source alignment | Different architectures, tokenizers, modalities, and output spaces break direct parameter or representation correspondence |
| Incomplete evaluation | Average scores can hide local capability drops, source-task forgetting, budget differences, and behavior-level losses |
| Trustworthy model fusion | Unsafe behavior, backdoors, private data, and unclear ownership can propagate from source models into the fused target |

---

<a id="notes"></a>

## Notes

- Categories follow the survey's three-level taxonomy rather than the taxonomy in the referenced awesome-model-merging repository.
- Some methods are boundary cases and may use multiple signals. They are placed under the level that provides the main fusion signal in the survey.
- This list is initialized from the local survey draft and its appendix tables. It can be expanded with new papers, code links, and accepted venue updates.

---

<a id="citation"></a>

## Citation

If this resource or the survey is useful, please cite:

```bibtex
@article{202605.2007,
	doi = {10.20944/preprints202605.2007.v1},
	url = {https://doi.org/10.20944/preprints202605.2007.v1},
	year = 2026,
	month = {May},
	publisher = {Preprints},
	author = {Shuo Cai and Yanggan Gu and Zihao Wang and Yuanyi Wang and Yibo Yan and Wenjun Wang and Yuhang Liu and Guanghao Zhu and Sirui Huang and Ming Li and Hongxia Yang},
	title = {From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models},
	journal = {Preprints}
}
```

---
