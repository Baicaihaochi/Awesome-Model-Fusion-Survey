# From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models

[![Findings of EMNLP 2026](https://img.shields.io/badge/Findings%20of%20EMNLP-2026-success)](https://2026.emnlp.org/)
[![Preprints](https://img.shields.io/badge/Preprints-Paper-blue)](https://doi.org/10.20944/preprints202605.2007.v1)

[简体中文](README.zh-CN.md)

<a id="news"></a>

## 🎉 News

- 2026-08-27: Audited all citation links, updated archival metadata, and added verified literature through 2026-08-27.
- 2026-08-20: Our paper was accepted to Findings of EMNLP 2026.
- 2026-05-29: Paper released on Preprints.

---

<a id="definition"></a>

## What Is Model Fusion?

**Model fusion** constructs a target model by combining parameters, aligning representations, or distilling output behaviors from multiple source models. Its goal is to integrate the knowledge and capabilities carried by the source models while retaining efficient inference. A method is included only if it uses at least one of these operations and the resulting target can run without the complete source models at inference time.

This repository accompanies the survey with a three-level taxonomy and a paper index covering methods, surveys, benchmarks, toolkits, and applications. It also tracks new papers, code, and venue updates.

<p align="center">
  <img src="./imgs/three_levels_tradeoffs.png" alt="Tradeoffs across three model fusion levels" width="820"/>
</p>

This figure compares the signals, data needs, access requirements, and common failure modes of the three levels.

<p align="center">
  <img src="./imgs/figure2_attention_aware_timeline.jpg" alt="Timeline of model fusion research attention" width="820"/>
</p>

Research activity has grown since 2023. DeepSeek-V4, NVIDIA Nemotron-Cascade 2, and GLM-5 also use on-policy distillation (OPD) to integrate or recover model capabilities.

Use the badges above to open the public preprint. `main.pdf` contains the current camera-ready manuscript.

---

<a id="overview"></a>

## Overview

The survey also covers evaluation, benchmarks, applications, practical trade-offs, and trustworthy fusion.

<p align="center">
  <img src="./imgs/figure1_general_model_fusion.png" alt="General model fusion pipeline" width="820"/>
</p>

---

## 🧭 Contents

- [News](#news)
- [What Is Model Fusion?](#definition)
- [Overview](#overview)
- [Taxonomy](#taxonomy)
- [Practical Takeaways](#practical-takeaways)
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

---

<a id="taxonomy"></a>

## Taxonomy

The survey classifies model fusion by the main source signal used during fusion:

| Level | Main Signal | Typical Access Requirement | Typical Strength | Common Limitation |
| --- | --- | --- | --- | --- |
| Parameter-level fusion | Source weights, task vectors, checkpoints, modules | White-box parameter access | Low-cost direct construction of one deployable model | Sensitive to parameter alignment and source compatibility |
| Representation-level fusion | Hidden states, activations, attention maps, representation drift | Hidden-state or calibration access | Diagnoses and repairs internal mismatch | Needs calibration data and reliable layer/component matching |
| Behavior-level fusion | Source logits, outputs, demonstrations, preferences, dense teacher signals, trajectories | Output/API access may be enough | Works for heterogeneous or closed-source models | Training/query cost and behavior aggregation risk |

<p align="center">
  <img src="./imgs/taxonomy.png" alt="Detailed model fusion taxonomy map" width="760"/>
</p>

The camera-ready paper classifies AdaMerging, MWA, and Fisher Merging as parameter-level methods because their learned or estimated quantities determine parameter combinations rather than supply external source behavior.

<a id="practical-takeaways"></a>

## Practical Takeaways

1. Choose the fusion level by signal access and deployment constraints. Parameter fusion fits compatible white-box models, representation fusion can diagnose and repair internal drift, and behavior fusion works with heterogeneous or API-only sources.
2. No level wins in every setting. Results from M2RL, MergeBench, ProDistill, and SAMerging vary across model families, calibration budgets, and tasks.
3. Hybrid pipelines help when the second level targets a clear failure mode. FeatCal adds representation calibration to parameter fusion; Patient KD and TED combine behavior and representation supervision; TinyBERT combines representation matching with logit supervision. These results are setting-dependent.

---

<a id="surveys"></a>

## Surveys

| Paper Title | Year | Venue | Coverage |
| --- | :---: | :---: | --- |
| [From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models](https://doi.org/10.20944/preprints202605.2007.v1) | 2026 | Preprints | Unified parameter-, representation-, and behavior-level model fusion |
| [Model Merging in the Era of Large Language Models: Methods, Applications, and Future Directions](https://arxiv.org/abs/2603.09938) | 2026 | arXiv | Parameter and representation-level model merging |
| [Model Merging in LLMs, MLLMs, and Beyond: Methods, Theories, Applications, and Opportunities](https://doi.org/10.1145/3787849) | 2026 | CSUR | Model merging methods, theories, and applications |
| [A Survey of On-Policy Distillation for Large Language Models](https://arxiv.org/abs/2604.00626) | 2026 | arXiv | Behavior-level on-policy distillation |
| [Scaling Intelligence Through Model Merging: A Comprehensive Survey](https://doi.org/10.36227/techrxiv.176315557.76673270/v1) | 2025 | TechRxiv | Model merging methods, alignment, applications, and systems |
| [Democratizing AI Through Model Fusion: A Comprehensive Review and Future Directions](https://doi.org/10.1016/j.ynexs.2025.100102) | 2025 | Nexus | Parameter merging and distillation-based fusion |
| [From Task-Specific Models to Unified Systems: A Review of Model Merging Approaches](https://arxiv.org/abs/2503.08998) | 2025 | arXiv | Model merging approaches |
| [A Survey on Model MoErging](https://openreview.net/forum?id=u0azVc9Y0y) | 2025 | TMLR | Routing and expert recycling |
| [Deep Model Fusion: A Survey](https://doi.org/10.1109/TNNLS.2025.3628666) | 2026 | IEEE TNNLS | Broad parameter- and output-level deep model fusion |

---

<a id="parameter-level"></a>

## Parameter-Level Fusion

Parameter-level fusion forms the target directly from source parameters, deltas, checkpoints, or modules.

<a id="param-arithmetic"></a>

### Arithmetic Rules

Arithmetic rules combine source weights, checkpoints, or deltas with fixed or lightly tuned coefficients. They need little or no training but depend on source compatibility.

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [SWA](https://auai.org/uai2018/proceedings/papers/313.pdf) | 2018 | UAI | Checkpoint trajectory | Checkpoints | CNN/CV classifiers |
| [MWA](https://arxiv.org/abs/2504.18580) | 2025 | arXiv | Single-run checkpoints | LoRA checkpoints | Gemma-2B |
| [Model Soups / Avg](https://proceedings.mlr.press/v162/wortsman22a.html) | 2022 | ICML | Same-base fine-tuned sources | Full weights | CLIP/ViT |
| [Fisher Merging](https://proceedings.neurips.cc/paper_files/paper/2022/hash/70c26937fbf3d4600b69a129031b66ec-Abstract-Conference.html) | 2022 | NeurIPS | Same-initialization sources | Full weights | ViT/BERT |
| [Task Arithmetic](https://openreview.net/forum?id=6t0Kwf8-jrj) | 2023 | ICLR | Same-base task vectors | Per-task vectors | CLIP, GPT-2, T5 |
| [TIES-Merging](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html) | 2023 | NeurIPS | Same-base task vectors | Per-task deltas | ViT, T5 |
| [DARE](https://proceedings.mlr.press/v235/yu24p.html) | 2024 | ICML | Homologous same-base models | Per-task deltas | BERT/RoBERTa, Llama |
| [DELLA-Merging](https://arxiv.org/abs/2406.11617) | 2024 | arXiv | Same-base task vectors | Per-task deltas | Llama-2 experts |
| [DiffSoup](https://doi.org/10.1007/978-3-031-73036-8_15) | 2024 | ECCV | Shared diffusion checkpoint | Diffusion weights | Text-to-image diffusion |
| [Robust OVAR](https://arxiv.org/abs/2606.20734) | 2026 | AVSS | Same-base OVAR experts | Task vectors | Open-vocabulary action recognition |
| [ACE-Brain-0](https://arxiv.org/abs/2603.03198) | 2026 | arXiv | Embodiment-specialized MLLMs | Task vectors | Embodied agents |
| [MergeSurv](https://arxiv.org/abs/2607.04747) | 2026 | arXiv | Sequential cohort-specific models | Full parameters | WSI survival analysis |
| [Ad-hoc + Conversational IR](https://doi.org/10.1145/3805712.3809939) | 2026 | SIGIR | Base and conversational retrievers | Full weights | Conversational retrieval |
| [Reasoning Adaptation](https://arxiv.org/abs/2607.14895) | 2026 | arXiv | RLM and instruction-tuned derivative | Full weights | Coding and summarization |
| [Heterogeneous WMA](https://arxiv.org/abs/2607.18026) | 2026 | arXiv | Different-size Qwen models | Dimension-adapted weights | Heterogeneous LLMs |

<a id="param-subspace"></a>

### Subspace Methods

Subspace methods reshape or constrain directions in weight or update space to improve alignment and reduce task interference.

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [KnOTS](https://proceedings.iclr.cc/paper_files/paper/2025/hash/0d4f8a5109c5083b5307fcd0bddae7a7-Abstract-Conference.html) | 2025 | ICLR | Same-base LoRA sources | LoRA task updates | CLIP-ViT, Llama3 |
| [DOP](https://proceedings.neurips.cc/paper_files/paper/2025/hash/37d9f19150fce07bced2a81fc87d47a6-Abstract-Conference.html) | 2025 | NeurIPS | Sequential same-base sources | Task and merged deltas | ViT, Flan-T5 |
| [Iso-C / CTS](https://proceedings.mlr.press/v267/marczak25a.html) | 2025 | ICML | Same-base task matrices | Aggregated task matrix | CLIP-ViT, LLMs |
| [TSV](https://doi.org/10.1109/CVPR52734.2025.01742) | 2025 | CVPR | Same-base task matrices | Per-task matrices | CLIP-ViT |
| [STAR](https://aclanthology.org/2025.naacl-short.42/) | 2025 | NAACL | Same-base task vectors | Spectral task updates | LLMs |
| [Superpose Features](https://aclanthology.org/2025.emnlp-main.210/) | 2025 | EMNLP | Same-base task sources | Task-specific features | LLMs |
| [DC-Merge](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_DC-Merge_Improving_Model_Merging_with_Directional_Consistency_CVPR_2026_paper.html) | 2026 | CVPR | Same-base task sources | Full/LoRA direction-consistent deltas | Vision models and VLMs |
| [Orthogonal Model Merging](https://icml.cc/virtual/2026/poster/61531) | 2026 | ICML | Same-base task sources | Orthogonal task directions | LLMs, VLMs |
| [Extra-Merge](https://icml.cc/virtual/2026/poster/64576) | 2026 | ICML | Pre-training checkpoints | Rank-1 merge subspace | GPT-2, Pythia, LLaMA |
| [Saliency-Aware Model Merging](https://icml.cc/virtual/2026/poster/64956) | 2026 | ICML | Same-base task sources | Saliency-weighted task vectors | Vision and language models |
| [ResMerge](https://arxiv.org/abs/2606.02252) | 2026 | arXiv | RL-trained LLM sources | Residual spectral task vectors | Reasoning LLMs |
| [MOMA](https://arxiv.org/abs/2412.13526) | 2024 | arXiv | Same-base task experts | Masked task vectors and orthogonal transforms | Vision classifiers |
| [Scaling LMC](https://arxiv.org/abs/2606.23607) | 2026 | arXiv | Independently trained transformers | Symmetry-aligned weights | ViT and LLMs |
| [IsoLoCo](https://arxiv.org/abs/2607.03011) | 2026 | arXiv | Distributed local checkpoints | Isotropic pseudo-gradients | LLM pre-training |
| [SAR](https://arxiv.org/abs/2607.03065) | 2026 | arXiv | RL-trained LLM experts | Base-aligned spectral updates | Reasoning and coding LLMs |
| [ReTeX](https://arxiv.org/abs/2606.26902) | 2026 | ECCV | Multi-task merged model | SVD-selected parameter offsets | Vision and NLP models |
| [SiM](https://arxiv.org/abs/2606.22589) | 2026 | ECCV | Compressed task experts | SVD task manifolds and masked vectors | Dynamic vision/NLP merging |
| [SiGMA](https://arxiv.org/abs/2607.20511) | 2026 | ECCV | Continual MLLM task updates | Sign-guided salient deltas | Continual MLLM tuning |
| [SharpRec](https://doi.org/10.1145/3770855.3817945) | 2026 | KDD | Cross-domain recommendation experts | Aligned and salience-recovered updates | LLM recommenders |
| [SAFE-Merge](https://arxiv.org/abs/2608.01184) | 2026 | arXiv | Continual task models | Sparse low-rank recovered updates | Vision and language models |
| [SigMerge](https://arxiv.org/abs/2608.09201) | 2026 | arXiv | Dense domain experts | Layer-budgeted expert deltas | 2B--9B language models |
| [SWIM-Merging](https://doi.org/10.1016/j.neucom.2026.134823) | 2026 | Neurocomputing | Pre-merged task vector | Reweighted singular values | Test-time vision merging |
| [CORAM](https://arxiv.org/abs/2608.17366) | 2026 | arXiv | Same-base language/VL experts | SVD-manifold factors | 3B--9B LMs and VLMs |
| [AgentPatch](https://arxiv.org/abs/2608.06699) | 2026 | arXiv | Agentic MLLM experts | Weak-task residuals and behavior patches | Agentic MLLMs |

<a id="param-optimization"></a>

### Optimization Methods

Optimization methods learn merge coefficients, task vectors, or transformations with geometric, gradient-based, or conflict-aware objectives.

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [AdaMerging](https://proceedings.iclr.cc/paper_files/paper/2024/hash/62868cc2fc1eb5cdf321d05b4b88510c-Abstract-Conference.html) | 2024 | ICLR | Same-base task vectors | Vectors and coefficients | CLIP-ViT |
| [AWD](https://arxiv.org/abs/2411.18729) | 2024 | arXiv | Same-base task vectors | Disentangled task vectors | ViT, RoBERTa |
| [WUDI](https://proceedings.mlr.press/v267/cheng25h.html) | 2025 | ICML | Same-base task vectors | Merged task vector | ViT, RoBERTa, Llama |
| [DOGE](https://proceedings.mlr.press/v267/wei25k.html) | 2025 | ICML | Same-base task vectors | Modified merged update | Vision and NLP models |
| [NAN](https://arxiv.org/abs/2505.16148) | 2025 | arXiv | Same-base source models | Merge coefficients | LLMs, MLLMs |
| [MergOPT](https://proceedings.iclr.cc/paper_files/paper/2026/hash/500809109da5faa7641add2224e6bb92-Abstract-Conference.html) | 2026 | ICLR | Fine-tuned source models | Merge-aware optimizer | Vision models and LLMs |
| [EvoGM](https://icml.cc/virtual/2026/poster/64090) | 2026 | ICML | LLM source models | Evolutionary merge generator | Qwen/Llama LLMs |
| [GCWM](https://arxiv.org/abs/2605.09608) | 2026 | arXiv | Continual same-backbone updates | Cumulative update state | Qwen3 |
| [Tunable MAGMAX](https://doi.org/10.1007/978-3-032-31404-8_12) | 2026 | ICPR | Continual source updates | Preference-controlled task vectors | Continual learning |
| [ODE-M](https://icml.cc/virtual/2026/poster/63291) | 2026 | ICML | Continual source updates | ODE-guided merge trajectory | CLIP-ViT |
| [MERIT](https://icml.cc/virtual/2026/poster/66001) | 2026 | ICML | Decentralized instruction-tuned sources | Token-weighted merged weights | Qwen2.5-VL, FLAN |
| [SWUDI](https://arxiv.org/abs/2606.07289) | 2026 | arXiv | Same-base multi-task sources | Spectral closed-form solver | LLMs, MLLMs |
| [Second-Order Compositionality](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bb0eb2b4c6e88ad546e20339f7a4783b-Abstract-Conference.html) | 2025 | ICLR | Incrementally trained task modules | Second-order-trained deltas | Continual vision learning |
| [MERGEvolve](https://arxiv.org/abs/2606.28373) | 2026 | arXiv | Same-base expert models | Evolved merged parameters | Vision classifiers |
| [SyMerge](https://icml.cc/virtual/2026/poster/63880) | 2026 | ICML | Same- or different-initialization experts | Coefficients and one adapted layer | Vision, dense prediction, NLP |
| [PoE-EBM Merging](https://proceedings.mlr.press/v337/bui26a.html) | 2026 | UAI | Single-task source models | Inferred merged parameters | Vision and NLP models |
| [DTE](https://arxiv.org/abs/2607.24465) | 2026 | arXiv | Prompt- and weight-tuned experts | Merge-compatible updates | CLIP vision encoders |
| [ACE-Brain-0.5](https://arxiv.org/abs/2607.04426) | 2026 | arXiv | Embodied task experts | Task vectors and reactivation weights | Physical agents |
| [DiffSafeMerge](https://arxiv.org/abs/2608.09445) | 2026 | arXiv | Diffusion checkpoints with unknown trust | Block-attenuated weights | Backdoor-resistant diffusion merging |
| [REAM](https://arxiv.org/abs/2608.10447) | 2026 | arXiv | Fast- and slow-reasoning recommenders | Attention-head merge coefficients | LLM recommenders |
| [HyperFix](https://arxiv.org/abs/2608.11499) | 2026 | arXiv | Variable subsets of task experts | Hypernetwork-corrected task vectors | Multi-task models |
| [CABS+](https://arxiv.org/abs/2608.12842) | 2026 | arXiv | Same-base task experts | Sparse deltas and adaptive coefficients | Vision and language models |
| [MOBO-Merge](https://arxiv.org/abs/2608.14264) | 2026 | arXiv | Capability-specialized LLMs | Pareto-optimized merge parameters | 4B--8B LLMs |

<a id="param-module"></a>

### Module Fusion

Module fusion combines LoRA modules, adapters, projectors, or other plug-ins instead of full weights. It fits parameter-efficient fine-tuning and skill composition.

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [AdapterSoup](https://aclanthology.org/2023.findings-eacl.153/) | 2023 | EACL Findings | Shared-backbone adapters | Adapters | GPT-2 |
| [LoRA-Flow](https://aclanthology.org/2024.acl-long.695/) | 2024 | ACL | Shared-backbone LoRAs | LoRA modules | Llama-2 |
| [HydraOpt](https://aclanthology.org/2025.emnlp-main.1365/) | 2025 | EMNLP | Shared-backbone adapters | Low-rank adapters | Llama/Qwen-style LLMs |
| [LoRASoup](https://aclanthology.org/2025.coling-industry.55/) | 2025 | COLING Industry | Shared-backbone LoRAs | LoRA modules | Llama-7B |
| [RobustMerge](https://proceedings.neurips.cc/paper_files/paper/2025/hash/67101f97dc23fcc10346091181fff6cb-Abstract-Conference.html) | 2025 | NeurIPS | PEFT MLLM sources | Direction-robust PEFT modules | LLaVA |
| [Adaptive LoRA Merge](https://aclanthology.org/2025.findings-acl.990/) | 2025 | ACL Findings | Same-base LoRA sources | LoRA modules and pruning | Low-resource generation |
| [Label-Free LoRA Merging](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_Label-Free_Cross-Task_LoRA_Merging_with_Null-Space_Compression_CVPR_2026_paper.html) | 2026 | CVPR | Cross-task LoRA sources | Null-space compressed LoRAs | CV, NLI, VLM |
| [Compress then Merge](https://icml.cc/virtual/2026/poster/61546) | 2026 | ICML | Multiple LoRA sources | Single compressed LoRA | Llama-3 |
| [Preference Delta Aggregation](https://arxiv.org/abs/2606.00357) | 2026 | arXiv | Preference-tuned LoRA sources | Aggregated preference deltas | Qwen/Tulu LLMs |
| [CT-Merging](https://arxiv.org/abs/2607.20561) | 2026 | arXiv | Same-base LoRA sources | Consensus-basis LoRA update | CLIP adapters |
| [DA-MergeLoRA](https://arxiv.org/abs/2607.17467) | 2026 | ECCV | Source-domain LoRA modules | Hypernetwork-weighted LoRAs | Few-shot domain adaptation |
| [Biomedical LoRA Merging](https://arxiv.org/abs/2607.22300) | 2026 | arXiv | Arabic/Persian biomedical adapters | Merged LoRA modules | Low-resource translation |
| [MCU](https://arxiv.org/abs/2608.04548) | 2026 | arXiv | Continual unlearning adapters | Projected merged adapter | MLLM unlearning |
| [RoleMerge](https://arxiv.org/abs/2608.04454) | 2026 | arXiv | Intra-model MoE experts | Phase-compatible merged experts | MoE vision-language models |
| [UniMoMo](https://arxiv.org/abs/2608.08627) | 2026 | arXiv | Intra-model recommendation experts | Coarsened MoE expert bank | Large recommenders |

---

<a id="representation-level"></a>

## Representation-Level Fusion

Representation-level fusion uses hidden states, activations, attention maps, or representation drift to build or repair the target.

<a id="repr-weighting"></a>

### Weighting and Representation Matching

These methods use hidden representations or activations to estimate fusion weights, saliency, or component matches. The signal guides which parameters, layers, modules, or units to combine.

| Method | Year | Venue | Source Relation | Fused Scope | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Graph Matching Fusion](https://proceedings.mlr.press/v162/liu22k.html) | 2022 | ICML | Architecture-compatible sources | Matched channels | CNN classifiers |
| [REPAIR](https://openreview.net/forum?id=gU5sJ6ZggcX) | 2023 | ICLR | Same architecture after permutation alignment | Normalization/statistics | CNN classifiers |
| [ZipIt!](https://proceedings.iclr.cc/paper_files/paper/2024/hash/7dbb5bfab324e3b86af9bd0df15498dd-Abstract-Conference.html) | 2024 | ICLR | Architecture-compatible sources | Linear and attention components | Vision Transformers/classifiers |
| [Transformer Fusion](https://proceedings.iclr.cc/paper_files/paper/2024/hash/7e0af0d1bc0ec2a90fc294be2e00447e-Abstract-Conference.html) | 2024 | ICLR | Aligned Transformer variants | Linear and attention components | ViT and BERT encoders |
| [AIM](https://proceedings.neurips.cc/paper_files/paper/2025/hash/69b576be5219a18195f2dba1ae1ffceb-Abstract-Conference.html) | 2025 | NeurIPS | Same-base LLM checkpoints | Full parameters | Decoder-only LLMs |
| [ACM](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b395e7bd5eaf3e980386debf2e9d7f11-Abstract-Conference.html) | 2025 | NeurIPS | Same-base LLM checkpoints | Full parameters | Decoder-only LLMs |
| [MAGIC](https://arxiv.org/abs/2512.19320) | 2025 | arXiv | Same-base or aligned sources | Full parameters and normalization | CV and Llama merging |
| [SeMe](https://arxiv.org/abs/2505.20144) | 2025 | arXiv | Language-model sources | Semantic-aligned components | Language models |
| [Transport and Merge](https://arxiv.org/abs/2602.05495) | 2026 | arXiv | Heterogeneous LLM sources | Cross-architecture transported weights | LLMs |
| [Merging Beyond](https://arxiv.org/abs/2602.03237) | 2026 | arXiv | Sequential same-backbone updates | Full and linear parameters | Streaming LLM updates |
| [PivotMerge](https://arxiv.org/abs/2604.22823) | 2026 | arXiv | Heterogeneous MLLM sources | Post-alignment merged components | MLLMs |

<a id="repr-closed-form"></a>

### Closed-Form Representation Solvers

Closed-form solvers turn representation matching into local regression or output matching. They work best with aligned inputs to linear, normalization, or adapter-like modules.

| Method | Year | Venue | Source Relation | Fused Scope | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [RegMean](https://openreview.net/forum?id=FCnohuR6AnM) | 2023 | ICLR | Same architecture and tokenizer | Linear modules | RoBERTa, DeBERTa, and T5 |
| [LoRM](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d79b8c42f61b51722992705022134ef3-Abstract-Conference.html) | 2025 | ICLR | PEFT modules over compatible bases | Linear and LoRA modules | ViT-B/16 and T5-small |
| [IterIS](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_IterIS_Iterative_Inference-Solving_Alignment_for_LoRA_Merging_CVPR_2025_paper.html) | 2025 | CVPR | Compatible LoRA adapters | PEFT modules | Text-to-image, VLM, LLM adapters |
| [LOT-Merging](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fbb4f2269267de23e0240e1c01242981-Abstract-Conference.html) | 2025 | NeurIPS | Same-base task-vector checkpoints | Linear and normalization modules | ViT and RoBERTa checkpoints |
| [RegMean++](https://openreview.net/forum?id=H5LDsSCS9i) | 2026 | TMLR | Same-family compatible models | Linear modules | Encoder, enc-dec, decoder-only |
| [FeatCal (P+R)](https://arxiv.org/abs/2605.13030) | 2026 | arXiv | Same-base task experts and merged models | Linear and normalization modules | CLIP, FLAN-T5, Llama |

<a id="repr-backpropagation"></a>

### Backpropagation-Based Representation Transfer

These methods train the target or repair modules with representation losses. They handle nonlinear mismatch but need data and extra training.

| Method | Year | Venue | Source Relation | Fused Scope | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Patient KD (B+R)](https://aclanthology.org/D19-1441/) | 2019 | EMNLP | Teacher-student | Full parameters | BERT-style encoders |
| [TinyBERT (R+B)](https://aclanthology.org/2020.findings-emnlp.372) | 2020 | EMNLP Findings | Teacher-student | Full parameters | BERT-style encoders |
| [TED (B+R)](https://proceedings.mlr.press/v202/liang23j.html) | 2023 | ICML | Teacher-student | Full parameters and adapters | Encoder LM compression |
| [Representation Surgery (P+R)](https://proceedings.mlr.press/v235/yang24t.html) | 2024 | ICML | Same-base multi-task merged models | Repair modules | Encoder-based multi-task models |
| [Surgeryv2 (P+R)](https://arxiv.org/abs/2410.14389) | 2024 | arXiv | Same-base multi-task merged models | Repair modules | ViT and BERT multi-task models |
| [ProbSurgery (P+R)](https://proceedings.mlr.press/v267/wei25c.html) | 2025 | ICML | Same-base multi-task merged models | Repair modules | Multi-task model merging |
| [ProDistill](https://proceedings.mlr.press/v267/xu25r.html) | 2025 | ICML | Multi-source teacher-student | Layer-wise representations | Vision, NLU, LLM merging |
| [RECALL](https://aclanthology.org/2025.emnlp-main.829/) | 2025 | EMNLP | Continual same-family checkpoints | Linear and normalization modules | In-domain checkpoint sequences |
| [NUFILT](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d0da30e312b75a3fffd9e9191f8bc1b0-Abstract-Conference.html) | 2026 | ICLR | Continual same-backbone checkpoints | Full parameters and PEFT modules | Data-free continual merging |
| [OPRD](https://arxiv.org/abs/2606.06021) | 2026 | arXiv | Cross-family teacher-student | Full parameters and projector | Reasoning LLMs |

---

<a id="behavior-level"></a>

## Behavior-Level Fusion

Behavior-level fusion trains the target on source outputs such as token distributions, sampled responses, rationales, preferences, rewards, verifier labels, or trajectories.

<a id="behavior-distribution"></a>

### Distribution Fusion

Distribution fusion transfers soft labels, output distributions, token probabilities, or logits. It provides dense token supervision but usually needs probability or logit access.

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Knowledge Distillation](https://arxiv.org/abs/1503.02531) | 2015 | NeurIPS DL Workshop | Teacher-student | Soft outputs | General neural networks |
| [DistilBERT](https://arxiv.org/abs/1910.01108) | 2019 | NeurIPS Workshop | BERT teacher-student | Token distributions | BERT encoders |
| [Patient KD (B+R)](https://aclanthology.org/D19-1441/) | 2019 | EMNLP | BERT teacher-student | Outputs and hidden states | BERT encoders |
| [TinyBERT (R+B)](https://aclanthology.org/2020.findings-emnlp.372) | 2020 | EMNLP Findings | BERT teacher-student | Logits and representations | BERT encoders |
| [TED (B+R)](https://proceedings.mlr.press/v202/liang23j.html) | 2023 | ICML | LM teacher-student | Outputs and filtered representations | Encoder LMs |
| [InfiGFusion](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ad7c21456da003836ef6be2261e940df-Abstract-Conference.html) | 2025 | NeurIPS | Multi-source LLMs | Logit geometry | Decoder-only LLMs |
| [SAMerging](https://arxiv.org/abs/2512.21288) | 2025 | arXiv | Multi-teacher sources | Output distributions | Vision and NLP models |

`P`, `R`, and `B` denote parameter-, representation-, and behavior-level fusion. Cross-listed methods expose more than one fusion signal in the same pipeline.

<a id="behavior-demonstration"></a>

### Demonstration Fusion

Demonstration fusion learns from source-generated responses, rationales, reasoning traces, tool-use traces, or trajectories. It needs only sampled outputs but can copy errors, style bias, or faulty reasoning.

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Instruction Distillation](https://arxiv.org/abs/2311.01555) | 2023 | arXiv | Stronger teacher | Ranking responses | LLM rankers |
| [GPT4All](https://s3.amazonaws.com/static.nomic.ai/gpt4all/2023_GPT4All_Technical_Report.pdf) | 2023 | Technical report | API teacher | Assistant demonstrations | Chatbot tuning |
| [Distilling Step-by-Step](https://aclanthology.org/2023.findings-acl.507/) | 2023 | ACL Findings | Larger LLM teacher | Rationales and labels | Small reasoning LMs |
| [Teaching Small LMs to Reason](https://aclanthology.org/2023.acl-short.151) | 2023 | ACL | Reasoning teacher | Chain-of-thought rationales | Small LMs |

<a id="behavior-feedback"></a>

### Feedback Fusion

Feedback fusion transfers source preferences, scores, critiques, corrections, rewards, or verifier labels. It supports alignment and safety transfer without parameters, hidden states, or full distributions. Generic reward-only RL remains outside the scope because it does not transfer identifiable source behavior.

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Zephyr](https://openreview.net/forum?id=aKkAwZB6JV) | 2024 | COLM | Aligned teacher | Preference data | Chat alignment |
| [FuseChat](https://aclanthology.org/2025.emnlp-main.1096/) | 2025 | EMNLP | Chat-model sources | Responses and preferences | Chat fusion |
| [InfiFPO](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1730c56d7d415ec0fb1f9fa70b271c8f-Abstract-Conference.html) | 2025 | NeurIPS | Source preferences | Preference optimization | LLM fusion |

<a id="behavior-on-policy"></a>

### On-Policy and Trajectory-Level Fusion

On-policy and trajectory-level fusion queries source supervision on states generated by the target, including prefixes, responses, and multimodal trajectories. This reduces state-distribution mismatch but costs more queries and training. On-policy RL without source-behavior transfer is excluded.

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [DAgger](https://proceedings.mlr.press/v15/ross11a.html) | 2011 | AISTATS | Expert policy | Learner-state actions | Imitation learning |
| [GKD / OPD](https://proceedings.iclr.cc/paper_files/paper/2024/hash/5be69a584901a26c521c2b51e40a4c20-Abstract-Conference.html) | 2024 | ICLR | Teacher on student states | Self-generated sequences | Autoregressive LMs |
| [Self-Distilled Reasoner](https://icml.cc/virtual/2026/poster/64784) | 2026 | ICML | Self-distillation | Reasoning traces | Reasoning LLMs |
| [CORD](https://aclanthology.org/2026.findings-acl.1581/) | 2026 | ACL Findings | Internal text teacher | Token KL, rewards, trajectories | Audio LLM reasoning |
| [Prefix OPD](https://aclanthology.org/2026.findings-acl.1276/) | 2026 | ACL Findings | Prefix-scoring teacher | Truncated prefixes | Efficient reasoning OPD |
| [SODA](https://arxiv.org/abs/2604.03873) | 2026 | arXiv | Black-box teacher | Semi-on-policy data | Black-box distillation |
| [Entropy-Aware OPD](https://icml.cc/virtual/2026/poster/64855) | 2026 | ICML | Uncertainty-aware teacher | Entropy-adaptive KL | Reasoning LLMs |
| [DP-OPD](https://arxiv.org/abs/2604.04461) | 2026 | arXiv | Frozen teacher | DP token targets | Privacy-preserving LMs |
| [SCOPE](https://arxiv.org/abs/2604.10688) | 2026 | arXiv | Correctness-routed teacher | Calibrated KL and MLE signals | Signal-adaptive OPD |
| [TCOD](https://arxiv.org/abs/2604.24005) | 2026 | arXiv | Multi-turn-state teacher | Temporal curriculum | LLM agents |
| [Lightning OPD](https://arxiv.org/abs/2604.13010) | 2026 | arXiv | Teacher-logit source | Offline OPD signals | Reasoning LLMs |
| [TIP](https://arxiv.org/abs/2604.14084) | 2026 | arXiv | Sampled-token teacher | Token-importance signals | Token-efficient OPD |
| [Demystifying OPD](https://arxiv.org/abs/2604.08527) | 2026 | arXiv | Rollout teacher | Stabilized token signals | OPD stabilization |
| [MAD-OPD](https://arxiv.org/abs/2605.01347) | 2026 | arXiv | Multi-agent teacher debate | Debate-derived supervision | Multi-agent OPD |
| [SOD](https://arxiv.org/abs/2605.07725) | 2026 | arXiv | Tool-state teacher | Step-weighted tokens | Small LLM agents |
| [Draft-OPD](https://arxiv.org/abs/2605.29343) | 2026 | arXiv | Target verifier teacher | Draft-induced error states | Speculative draft models |
| [SFD / Lookahead Group Reward](https://arxiv.org/abs/2605.30833) | 2026 | arXiv | Long-prefix teacher | Lookahead rewards | Long-horizon reasoning |
| [TRB](https://arxiv.org/abs/2605.31159) | 2026 | arXiv | Trust-region teacher blending | Warmed-up rollout policies | Stable OPD warmup |
| [POPD / TOPD](https://arxiv.org/abs/2605.31490) | 2026 | arXiv | Teacher on controlled rollouts | Progressive/truncated horizons | Rollout-efficient OPD |
| [Trajectory-aware OPD](https://arxiv.org/abs/2606.00305) | 2026 | arXiv | Near-future teacher guidance | Multi-token trajectory signals | Reasoning-trajectory repair |
| [OPD+](https://arxiv.org/abs/2606.01039) | 2026 | arXiv | f-divergence teacher objective | Corrected advantage signals | Generalized OPD optimization |
| [TrOPD](https://arxiv.org/abs/2606.01249) | 2026 | arXiv | Trust-region teacher supervision | Reliable token-level regions | Distribution-mismatch OPD |
| [Video-OPD](https://arxiv.org/abs/2602.02994) | 2026 | arXiv | Multimodal teacher | Video trajectories | Video grounding MLLMs |
| [X-OPD](https://arxiv.org/abs/2603.24596) | 2026 | arXiv | Cross-modal teacher | Speech trajectories | Speech LLM alignment |
| [Uni-OPD](https://arxiv.org/abs/2605.03677) | 2026 | arXiv | Single or multiple teachers | Outcome-calibrated token guidance | LLMs, MLLMs |
| [vOPD](https://arxiv.org/abs/2605.07865) | 2026 | arXiv | Teacher on student states | Control-variate token signals | Reasoning LLMs |
| [EffOPD](https://arxiv.org/abs/2605.11739) | 2026 | arXiv | Teacher on student states | Extrapolated update direction | Efficient OPD |
| [GRPO + OPD](https://arxiv.org/abs/2605.12227) | 2026 | arXiv | Stronger teacher | Dense token guidance plus rewards | Long-context reasoning |
| [MOPD](https://arxiv.org/abs/2605.12652) | 2026 | arXiv | Peer-conditioned teacher | Multi-rollout success/failure signals | Reasoning and tool use |
| [TGPO](https://arxiv.org/abs/2605.13230) | 2026 | arXiv | Teacher on student contexts | Guided tokens plus rewards | Reasoning LLMs |
| [f-OPD](https://arxiv.org/abs/2605.17862) | 2026 | arXiv | Teacher on buffered rollouts | Freshness-aware signals | Long-horizon agents |
| [TA-OPD](https://arxiv.org/abs/2605.26844) | 2026 | arXiv | Teacher on student rollouts | Teachability-selected tokens | Reasoning LLMs |
| [ESR](https://arxiv.org/abs/2605.27028) | 2026 | arXiv | Teacher on early rollouts | Early-stopped token signals | Efficient OPD |
| [CaMOPD](https://arxiv.org/abs/2605.27115) | 2026 | arXiv | Multiple teachers | Counteraction-aware token gaps | Capability recovery |
| [Data-Efficient ASR OPD](https://arxiv.org/abs/2605.28139) | 2026 | arXiv | Qwen-ASR teacher | Audio-conditioned rollouts | Speech LMs |
| [ADWIN](https://arxiv.org/abs/2605.28396) | 2026 | arXiv | Teacher on adaptive windows | Horizon-aware prefix signals | Efficient reasoning OPD |
| [RAFT](https://arxiv.org/abs/2606.00147) | 2026 | arXiv | Original-checkpoint teacher | Answer-conditioned trajectories | Domain fine-tuning |
| [VGS](https://icml.cc/virtual/2026/poster/64807) | 2026 | ICML | Vision-language teacher | Visually steered OPD gradients | VLM reasoning |
| [OmniOPD](https://arxiv.org/abs/2606.01476) | 2026 | arXiv | Black-box teacher | Chunk-level semantic signals | Logit-free OPD |
| [FiRe-OPD](https://arxiv.org/abs/2606.02684) | 2026 | arXiv | Single or multiple teachers | Filtered and reweighted signals | Selective OPD |
| [GNDPO](https://arxiv.org/abs/2606.09091) | 2026 | arXiv | Stronger multimodal teacher | Globally normalized advantages | MLLM reasoning |
| [SG-OPD](https://arxiv.org/abs/2606.09304) | 2026 | arXiv | Teacher plus verifier | Sign-consistency gated signals | Math reasoning |
| [Cross-Tokenizer OPD](https://arxiv.org/abs/2606.09456) | 2026 | arXiv | Cross-family teacher | Token-mapped distributions | Cross-tokenizer LLMs |
| [KAT](https://arxiv.org/abs/2606.09471) | 2026 | arXiv | Teacher on student rollouts | KL-trap termination signals | Efficient OPD |
| [Two-Phase Distillation](https://arxiv.org/abs/2606.30044) | 2026 | arXiv | Single-task RL experts | Offline traces plus on-policy KL | Multi-task LLM agents |
| [Multi-Teacher MOPD](https://arxiv.org/abs/2606.30406) | 2026 | arXiv | Domain-specialized RL teachers | Dense token distributions | Multi-domain LLMs |
| [Agents-A1](https://arxiv.org/abs/2606.30616) | 2026 | arXiv | Six domain teachers | Routed token distributions | Long-horizon LLM agents |
| [DOPD](https://arxiv.org/abs/2606.30626) | 2026 | arXiv | Privileged teacher and student policy | Advantage-routed token distributions | LLMs and VLMs |
| [H-OPD](https://arxiv.org/abs/2607.02592) | 2026 | EMNLP | Vision-language and text teachers | Token-level teacher arbitration | Multimodal reasoning |
| [UI-MOPD](https://arxiv.org/abs/2607.04425) | 2026 | arXiv | Platform-specialized teachers | Platform-routed token distributions | Desktop and mobile agents |
| [ReOPD](https://arxiv.org/abs/2607.04763) | 2026 | arXiv | Teacher on replayed prefixes | Dense per-step supervision | Multi-turn LLM agents |
| [Direct-OPD](https://arxiv.org/abs/2607.05394) | 2026 | arXiv | Weak teacher before and after RL | RL-induced policy-delta signals | Weak-to-strong reasoning |
| [OPD²](https://arxiv.org/abs/2607.15161) | 2026 | arXiv | Tuned teacher and its base | Teacher policy-delta signals | Math, science, and code reasoning |
| [BPM](https://arxiv.org/abs/2607.22334) | 2026 | arXiv | Cross-family teachers | Byte-aligned token distributions | Cross-tokenizer reasoning LLMs |
| [Relay-OPD](https://arxiv.org/abs/2607.26057) | 2026 | arXiv | Teacher on failed student prefixes | Relayed teacher-student trajectories | Math reasoning |
| [Lightning OPD 2.0](https://arxiv.org/abs/2607.28449) | 2026 | arXiv | Cross-teacher SFT and OPD sources | Style-residualized cached token signals | Reasoning and code LLMs |
| [SMOPD](https://arxiv.org/abs/2608.03092) | 2026 | arXiv | Reward-specialized teachers | Online policy distributions | Multi-reward optimization |
| [Open-MOPD](https://arxiv.org/abs/2608.19098) | 2026 | arXiv | Domain-specialized RL teachers | Budget-balanced dense token rewards | Multi-domain LLMs |
| [SecOPD](https://arxiv.org/abs/2608.21500) | 2026 | EMNLP | Clean-context frozen teacher | Security-aligned token signals | Prompt-injection defense |
| [OPDSearch+](https://arxiv.org/abs/2608.24310) | 2026 | arXiv | Frozen instruct teacher | Token distributions on live-search trajectories | Search-augmented reasoning |
| [OPDVR](https://arxiv.org/abs/2608.24696) | 2026 | arXiv | Teacher plus verifiable rewards | Correctness-gated token signals | Math reasoning |
| [D³-MOPD](https://arxiv.org/abs/2608.24987) | 2026 | arXiv | Four domain-expert teachers | Dynamically scheduled reverse KL | Multi-domain LLMs |
| [Rethinking Self-Distillation (Multi-Teacher)](https://arxiv.org/abs/2610.04272) | 2026 | arXiv | Same-base RL expert teachers | Controlled SFT, Soft-KD, Offline-MOPD, MOPD & weight merging | Multi-domain & agentic LLMs |

---

<a id="benchmarks-toolkits"></a>

## Benchmarks and Toolkits

| Resource | Year | Venue | Modalities | Heterogeneity | Fusion Type | Evaluation Focus | Open |
| --- | :---: | :---: | --- | :---: | --- | --- | :---: |
| [Realistic Evaluation](https://arxiv.org/abs/2409.18314) | 2024 | arXiv | Vision, text | Partial | Vision/text merging | Accuracy, compositionality | Yes |
| [Model-GLUE](https://proceedings.neurips.cc/paper_files/paper/2024/hash/180a476f22a52b8ef14f42b2b927afcc-Abstract-Datasets_and_Benchmarks_Track.html) | 2024 | NeurIPS Datasets and Benchmarks | LLM | Yes | Heterogeneous LLM merging | Model selection, aggregation | Yes |
| [MergeKit](https://aclanthology.org/2024.emnlp-industry.36/) | 2024 | EMNLP Industry | LLM | Partial | Recipe-based merging | Leaderboard performance | Yes |
| [EMR-Merging](https://doi.org/10.52202/079017-3900) | 2024 | NeurIPS | Vision, text, LLM, MLLM | Partial | Tuning-free merging | Accuracy, scalability | Yes |
| [Merging at Scale](https://arxiv.org/abs/2412.04144) | 2024 | arXiv | LLM | No | LLM merging | Scaling, expert count | No |
| [SMM-Bench](https://openreview.net/forum?id=Yv3tRT8olz) | 2025 | AutoML | LLM | Partial | Surrogate merge search | Search cost, ranking | Yes |
| [Systematic Study](https://openreview.net/forum?id=6zSIyrqS7J) | 2026 | TMLR | LLM | No | In-the-wild LLM merging | Method reliability | No |
| [Mergenetic](https://aclanthology.org/2025.acl-demo.55/) | 2025 | ACL Demo | LLM | Partial | Evolutionary merging | Fitness, search efficiency | Yes |
| [FusionBench](https://jmlr.org/papers/v26/25-1243.html) | 2025 | JMLR | Vision, text, LLM, MLLM | Partial | Merging, ensemble, mixing | Accuracy, robustness, OOD | Yes |
| [MergeBench](https://proceedings.neurips.cc/paper_files/paper/2025/hash/91f7f71cb04699f387dc863da42a1fe3-Abstract-Datasets_and_Benchmarks_Track.html) | 2025 | NeurIPS Datasets and Benchmarks | LLM | No | Domain LLM merging | Accuracy, forgetting, runtime | Yes |
| [H3Fusion](https://aclanthology.org/2026.eacl-long.329/) | 2026 | EACL | LLM | No | Alignment merging | Helpfulness, honesty, harmlessness | Partial |
| [OptMerge](https://proceedings.iclr.cc/paper_files/paper/2026/hash/64741c1e80cc3bbed205b1c2b040dfa8-Abstract-Conference.html) | 2026 | ICLR | MLLM | Yes | MLLM merging | VQA, OCR, grounding | Yes |
| [Merging Scaling Law](https://icml.cc/virtual/2026/poster/63590) | 2026 | ICML | LLM | No | Large-scale LLM merging | Scaling law, expert count | Yes |
| [M2RL](https://arxiv.org/abs/2602.12566) | 2026 | arXiv | LLM | No | RLVR merging / OPD | Synergy, interference, efficiency | Yes |
| [CRDT Merge](https://arxiv.org/abs/2605.19373) | 2026 | arXiv | Model-agnostic | Partial | Distributed parameter merging | Convergence and reproducibility | Yes |
| [Continual WSI Merging](https://arxiv.org/abs/2607.04755) | 2026 | arXiv | Pathology vision | No | TTA-guided continual merging | Retention, task order, OOD | No |
| [MergeMedBench](https://arxiv.org/abs/2607.15661) | 2026 | arXiv | Medical LVLM | No | LoRA merging | 16 experts across 8 modalities | Yes |
| [Cross-Domain Clone Detection](https://arxiv.org/abs/2608.04215) | 2026 | ASE | Code encoders | Yes | Parameter and architecture merging | In-domain and unseen clones | No |
| [MergeSE](https://arxiv.org/abs/2608.04181) | 2026 | ASE | Code encoders | Partial | Training-free merging toolkit | Compatibility, evaluation, export | Yes |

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
| Theoretical foundations and applicability conditions | Existing theory explains specific parameter-merging cases but does not yet give comparable conditions for representation alignment or behavior distillation |
| Heterogeneous source alignment | Different architectures, tokenizers, modalities, and output spaces break parameter correspondence, hidden-state matching, and output alignment |
| Multi-source capability retention | Average scores can hide source-specific loss and interference; evaluation should report per-capability retention, worst-task degradation, and fusion cost |
| Trustworthy model fusion | Unsafe behavior and backdoors can survive parameter merging or distillation even after source models are removed at inference time |

The table lists 14 benchmarks and related resources, but only a few, chiefly FusionBench and MergeBench, provide reusable protocols across methods. The attack index may also make attacks easier to reproduce or misuse. Defensive work should pair source screening, provenance tracking, and post-fusion safety tests with mechanisms such as MergeGuard.

---

<a id="notes"></a>

## Notes

- Categories follow the survey's three-level taxonomy, not the taxonomy of the referenced awesome-model-merging repository.
- Boundary methods may use several signals. The list places them under the main signal identified in the survey.
- The list includes the survey bibliography and separately verified additions. Repository inclusion does not mean a paper appears in the survey.
- Cross-paper numbers are examples, not controlled comparisons. Differences in model scale, data access, compute budget, variance, and significance reporting limit direct comparison.
- Metadata and links were audited on 2026-08-27 for literature available by that date. When an archival venue becomes available, its record replaces the preprint in place.

---

<a id="citation"></a>

## Citation

If you use this repository, please cite the survey:

```bibtex
@article{cai2026parameters,
  author = {Shuo Cai and Yanggan Gu and Zihao Wang and Yuanyi Wang and Yibo Yan and Wenjun Wang and Yuhang Liu and Guanghao Zhu and Sirui Huang and Ming Li and Hongxia Yang},
  title = {From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models},
  journal = {Preprints},
  year = {2026},
  month = {May},
  doi = {10.20944/preprints202605.2007.v1},
  url = {https://doi.org/10.20944/preprints202605.2007.v1}
}
```

---
