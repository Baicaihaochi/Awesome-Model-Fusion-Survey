# From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models

[![Findings of EMNLP 2026](https://img.shields.io/badge/Findings%20of%20EMNLP-2026-success)](https://2026.emnlp.org/)
[![Preprints](https://img.shields.io/badge/Preprints-Paper-blue)](https://doi.org/10.20944/preprints202605.2007.v1)

[English](README.md)

<a id="news"></a>

## 🎉 最新动态

- 2026-08-27：完成全部引用链接核验、正式发表信息更新，并补充截至当日已核实的文献。
- 2026-08-20：我们的论文被 Findings of EMNLP 2026 接收。
- 2026-05-29：论文已在 Preprints 发布。

---

<a id="definition"></a>

## 什么是模型融合？

**模型融合**通过组合多个源模型的参数、对齐表示或蒸馏输出行为来构建目标模型，其目标是在保持高效推理的同时，整合源模型携带的知识与能力。只有满足至少一种上述操作，且目标模型在推理时不依赖完整源模型的方法才纳入本仓库。

本仓库与综述论文配套，提供三层分类和论文索引，涵盖方法、综述、基准、工具包与应用。更新记录包括新论文、代码和发表信息。

<p align="center">
  <img src="./imgs/three_levels_tradeoffs.png" alt="Tradeoffs across three model fusion levels" width="820"/>
</p>

该图对比三类融合的信号、数据需求、访问条件和常见失效模式。

<p align="center">
  <img src="./imgs/figure2_attention_aware_timeline.jpg" alt="Timeline of model fusion research attention" width="820"/>
</p>

模型融合研究自 2023 年起明显增多。DeepSeek-V4、NVIDIA Nemotron-Cascade 2 和 GLM-5 也使用在线策略蒸馏（OPD）整合或恢复模型能力。

上方徽章链接公开预印本；`main.pdf` 是当前 camera-ready 稿件。

---

<a id="overview"></a>

## 概览

本综述还讨论评估、基准、应用、实践取舍与可信融合。

<p align="center">
  <img src="./imgs/figure1_general_model_fusion.png" alt="General model fusion pipeline" width="820"/>
</p>

---

## 🧭 目录

- [最新动态](#news)
- [什么是模型融合？](#definition)
- [概览](#overview)
- [分类体系](#taxonomy)
- [实践结论](#practical-takeaways)
- [相关综述](#surveys)
- [Parameter-Level Fusion](#parameter-level)
  - [算术规则](#param-arithmetic)
  - [子空间方法](#param-subspace)
  - [优化方法](#param-optimization)
  - [模块融合](#param-module)
- [Representation-Level Fusion](#representation-level)
  - [Weighting and Representation Matching](#repr-weighting)
  - [Closed-Form Representation Solvers](#repr-closed-form)
  - [Backpropagation-Based Representation Transfer](#repr-backpropagation)
- [Behavior-Level Fusion](#behavior-level)
  - [分布融合](#behavior-distribution)
  - [示范融合](#behavior-demonstration)
  - [反馈融合](#behavior-feedback)
  - [在线策略与轨迹级融合](#behavior-on-policy)
- [Benchmarks and Toolkits](#benchmarks-toolkits)
- [Applications](#applications)
- [Challenges](#challenges)
- [说明](#notes)
- [Citation](#citation)

---

<a id="taxonomy"></a>

## 分类体系

综述按照融合过程中主要使用的源模型信号进行分类：

| Level | Main Signal | Typical Access Requirement | Typical Strength | Common Limitation |
| --- | --- | --- | --- | --- |
| Parameter-Level Fusion | 源模型权重、任务向量、检查点、模块 | 白盒参数访问 | 低成本直接构造可部署模型 | 对参数对齐和源模型兼容性敏感 |
| Representation-Level Fusion | 隐藏状态、激活、注意力图、表示漂移 | 隐藏状态或校准数据访问 | 可诊断并修复内部错配 | 依赖校准数据和可靠的层/组件匹配 |
| Behavior-Level Fusion | 源 logits、输出、示范、偏好、稠密 teacher signals、轨迹 | 仅输出或 API 访问也可行 | 适合异构或闭源源模型 | 训练/查询成本较高，行为聚合存在风险 |

<p align="center">
  <img src="./imgs/taxonomy.png" alt="Detailed model fusion taxonomy map" width="760"/>
</p>

Camera-ready 稿将 AdaMerging、MWA 和 Fisher Merging 归为参数级方法，因为它们学习或估计的量用于决定参数组合，不提供外部源模型行为。

<a id="practical-takeaways"></a>

## 实践结论

1. 按可用信号和部署约束选择融合层级。参数融合适合兼容的白盒模型；表示融合可诊断和修复内部漂移；行为融合适合异构或仅能通过 API 访问的源模型。
2. 没有哪一层能在所有设置下占优。M2RL、MergeBench、ProDistill 和 SAMerging 的结果会随模型、校准预算和任务变化。
3. 当第二层针对明确的失效模式时，混合流程更有帮助。FeatCal 在参数融合后加入表示校准；Patient KD 和 TED 结合行为与表示监督；TinyBERT 结合表示匹配与 logit 监督。这些结果依赖具体设置。

---

<a id="surveys"></a>

## 相关综述

| 论文标题 | 年份 | Venue | 覆盖范围 |
| --- | :---: | :---: | --- |
| [From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models](https://doi.org/10.20944/preprints202605.2007.v1) | 2026 | Preprints | 统一覆盖 Parameter-Level、Representation-Level、Behavior-Level Model Fusion |
| [Model Merging in the Era of Large Language Models: Methods, Applications, and Future Directions](https://arxiv.org/abs/2603.09938) | 2026 | arXiv | Parameter-Level 和 Representation-Level model merging |
| [Model Merging in LLMs, MLLMs, and Beyond: Methods, Theories, Applications, and Opportunities](https://doi.org/10.1145/3787849) | 2026 | CSUR | model merging methods, theories, applications |
| [A Survey of On-Policy Distillation for Large Language Models](https://arxiv.org/abs/2604.00626) | 2026 | arXiv | Behavior-Level on-policy distillation |
| [Scaling Intelligence Through Model Merging: A Comprehensive Survey](https://doi.org/10.36227/techrxiv.176315557.76673270/v1) | 2025 | TechRxiv | model merging 方法、对齐、应用与系统 |
| [Democratizing AI Through Model Fusion: A Comprehensive Review and Future Directions](https://doi.org/10.1016/j.ynexs.2025.100102) | 2025 | Nexus | 参数合并与基于蒸馏的融合 |
| [From Task-Specific Models to Unified Systems: A Review of Model Merging Approaches](https://arxiv.org/abs/2503.08998) | 2025 | arXiv | model merging approaches |
| [A Survey on Model MoErging](https://openreview.net/forum?id=u0azVc9Y0y) | 2025 | TMLR | routing and expert recycling |
| [Deep Model Fusion: A Survey](https://doi.org/10.1109/TNNLS.2025.3628666) | 2026 | IEEE TNNLS | 广义参数级与输出级深度模型融合 |

---

<a id="parameter-level"></a>

## Parameter-Level Fusion

参数级融合直接用源模型的参数、参数增量、检查点或模块构建目标模型。

<a id="param-arithmetic"></a>

### 算术规则

算术规则用固定或轻量调节的系数组合权重、检查点或参数增量。它们几乎不需要训练，但依赖源模型兼容性。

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

### 子空间方法

子空间方法重塑或约束权重空间和更新空间中的方向，以改善对齐并减少任务干扰。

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

### 优化方法

优化方法用几何、梯度或冲突感知目标学习合并系数、任务向量或变换。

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

### 模块融合

模块融合组合 LoRA、适配器、投影层或其他可插拔组件，而不是完整权重。它适合参数高效微调和技能组合。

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

表示级融合使用隐藏状态、激活、注意力图或表示漂移构建或修复目标模型。

<a id="repr-weighting"></a>

### Weighting and Representation Matching

这类方法用隐藏表示或激活估计融合权重、重要性或组件对应关系，以决定如何组合参数、层、模块或匹配单元。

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

闭式求解器把表示匹配转化为局部回归或输出匹配。它们最适合输入已对齐的线性层、归一化层或适配器模块。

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

这类方法用表示损失训练目标模型或修复模块。它们能处理非线性错配，但需要数据和额外训练。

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

行为级融合用源模型输出训练目标模型，例如词元分布、采样回答、推理轨迹、偏好、奖励、验证器标签或轨迹。

<a id="behavior-distribution"></a>

### 分布融合

分布融合迁移软标签、输出分布、词元概率或 logits。它提供密集的词元级监督，但通常需要访问概率或 logits。

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Knowledge Distillation](https://arxiv.org/abs/1503.02531) | 2015 | NeurIPS DL Workshop | Teacher-student | Soft outputs | General neural networks |
| [DistilBERT](https://arxiv.org/abs/1910.01108) | 2019 | NeurIPS Workshop | BERT teacher-student | Token distributions | BERT encoders |
| [Patient KD (B+R)](https://aclanthology.org/D19-1441/) | 2019 | EMNLP | BERT teacher-student | Outputs and hidden states | BERT encoders |
| [TinyBERT (R+B)](https://aclanthology.org/2020.findings-emnlp.372) | 2020 | EMNLP Findings | BERT teacher-student | Logits and representations | BERT encoders |
| [TED (B+R)](https://proceedings.mlr.press/v202/liang23j.html) | 2023 | ICML | LM teacher-student | Outputs and filtered representations | Encoder LMs |
| [InfiGFusion](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ad7c21456da003836ef6be2261e940df-Abstract-Conference.html) | 2025 | NeurIPS | Multi-source LLMs | Logit geometry | Decoder-only LLMs |
| [SAMerging](https://arxiv.org/abs/2512.21288) | 2025 | arXiv | Multi-teacher sources | Output distributions | Vision and NLP models |

`P`、`R` 和 `B` 分别表示参数级、表示级和行为级融合。交叉收录的方法在同一流程中使用多类融合信号。

<a id="behavior-demonstration"></a>

### 示范融合

示范融合从源模型生成的回答、解释、推理轨迹、工具调用或行动轨迹中学习。它只需要采样输出，但也可能复制错误、风格偏差或错误推理。

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Instruction Distillation](https://arxiv.org/abs/2311.01555) | 2023 | arXiv | Stronger teacher | Ranking responses | LLM rankers |
| [GPT4All](https://s3.amazonaws.com/static.nomic.ai/gpt4all/2023_GPT4All_Technical_Report.pdf) | 2023 | Technical report | API teacher | Assistant demonstrations | Chatbot tuning |
| [Distilling Step-by-Step](https://aclanthology.org/2023.findings-acl.507/) | 2023 | ACL Findings | Larger LLM teacher | Rationales and labels | Small reasoning LMs |
| [Teaching Small LMs to Reason](https://aclanthology.org/2023.acl-short.151) | 2023 | ACL | Reasoning teacher | Chain-of-thought rationales | Small LMs |

<a id="behavior-feedback"></a>

### 反馈融合

反馈融合迁移源模型的偏好、分数、批评、修正、奖励或验证器标签。它无需参数、隐藏状态或完整分布，可用于对齐和安全能力迁移。仅使用通用奖励的 RL 不迁移可识别的源模型行为，因此不纳入。

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Zephyr](https://openreview.net/forum?id=aKkAwZB6JV) | 2024 | COLM | Aligned teacher | Preference data | Chat alignment |
| [FuseChat](https://aclanthology.org/2025.emnlp-main.1096/) | 2025 | EMNLP | Chat-model sources | Responses and preferences | Chat fusion |
| [InfiFPO](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1730c56d7d415ec0fb1f9fa70b271c8f-Abstract-Conference.html) | 2025 | NeurIPS | Source preferences | Preference optimization | LLM fusion |

<a id="behavior-on-policy"></a>

### 在线策略与轨迹级融合

在线策略与轨迹级融合在目标模型生成的状态上请求源模型监督，包括前缀、回答和多模态轨迹。它能减少状态分布错配，但需要更多查询和训练。没有源模型行为迁移的 on-policy RL 不纳入。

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
| Continual Learning | Parameter-Level, Representation-Level, Behavior-Level | 在限制 forgetting 的同时吸收 new task/domain knowledge |
| Capability and Domain Integration | Parameter-Level, Representation-Level, Behavior-Level | 整合 task、domain、language 或 expert capabilities |
| Safety and Control | Parameter-Level, Behavior-Level | 保持 safety、迁移 alignment、削弱 unwanted behaviors |
| Model Compression | Representation-Level, Behavior-Level, module-level Parameter Fusion | 将多个 source capabilities 转移或折叠到 compact deployable target model 中 |

---

<a id="challenges"></a>

## Challenges

| Challenge | Why It Matters |
| --- | --- |
| Unclear Theoretical Foundations and Applicability Conditions | 现有理论主要解释特定参数合并情形，尚未给出可与表示对齐或行为蒸馏比较的适用条件 |
| Difficulty in Aligning Heterogeneous Source Models | 不同 architectures、tokenizers、modalities 和 output spaces 会同时破坏参数对应、隐藏状态匹配与输出对齐 |
| Multi-Source Capability Retention | average scores 可能掩盖源模型特定能力损失与干扰；评估应报告 per-capability retention、worst-task degradation 和 fusion cost |
| Trustworthy Model Fusion | unsafe behaviors 和 backdoors 可能经参数合并或蒸馏保留，即使源模型已在推理时移除 |

上表收录 14 个基准及相关资源，但能支持多方法复用协议的仍主要是 FusionBench 和 MergeBench。攻击索引也可能降低攻击复现和滥用门槛。防御研究应结合源模型筛查、来源追踪、融合后安全测试以及 MergeGuard 等机制。

---

<a id="notes"></a>

## 说明

- 分类遵循综述的三层体系，而非所参考的 awesome-model-merging 仓库。
- 边界方法可能使用多类信号；列表按综述认定的主信号归类。
- 列表包括综述参考文献和独立核验的新增项。仓库收录不代表该论文已写入综述。
- 跨论文数值仅供参考，不是受控的直接比较。模型规模、数据访问、计算预算以及方差或显著性信息的缺失，都会限制可比性。
- 元数据和链接于 2026-08-27 完成核验，覆盖截至当日的文献。如出现正式发表版本，则原位更新，不新增重复记录。

---

<a id="citation"></a>

## Citation

使用本仓库时，请引用综述论文：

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
