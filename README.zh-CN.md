# From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models

[![Preprints](https://img.shields.io/badge/Preprints-Paper-blue)](https://www.preprints.org/frontend/manuscript/412c5de33e20b4c7364a754d6fcab767/download_pub)

[English](README.md)

<a id="definition"></a>

## 什么是模型融合？

给定一组源模型，**模型融合** 旨在把源模型的能力、知识、表示或行为整合到一个单一目标模型中，使目标模型在推理阶段不依赖完整源模型。

本仓库是面向 **大语言模型融合** 的持续更新分类体系与阅读地图，围绕综述论文整理相关论文与资源：

**From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models**。

本仓库面向希望快速定位模型融合工作的研究者与实践者，按照构建目标模型时使用的主要信号组织内容：

- **分类体系：** 参数级融合、表示级融合、行为级融合。
- **论文地图：** 代表性方法、综述、基准、工具包与应用方向。
- **更新线索：** 以单页索引形式维护新论文、代码发布与录用信息。

<p align="center">
  <img src="./imgs/three_levels_tradeoffs.png" alt="Tradeoffs across three model fusion levels" width="820"/>
</p>

该图概括了三类融合层级的实践取舍，包括各自使用的融合信号、数据需求、访问条件以及常见失败模式。

<p align="center">
  <img src="./imgs/figure2_attention_aware_timeline.jpg" alt="Timeline of model fusion research attention" width="820"/>
</p>

该进展时间线表明，模型融合自 2023 年以来持续受到研究者关注。这一趋势也体现在工业实践中：DeepSeek-V4、NVIDIA Nemotron-Cascade 2 和 GLM-5 等系统逐渐采用在线策略蒸馏（OPD）来整合或恢复模型能力。

公开预印本可通过上方 Preprints 小图标进入。本地论文草稿位于 `main.pdf`。

---

<a id="news"></a>

## 最新动态

- 2026-05-29：论文已在 Preprints 发布。

---

<a id="overview"></a>

## 概览

模型融合旨在把多个源模型的能力、知识、表示或行为整合到一个目标模型中，使目标模型在推理时不依赖完整源模型。我们的综述按照融合过程中主要使用的信号，将相关工作组织为参数级融合、表示级融合和行为级融合，并进一步总结评估指标、基准、应用、挑战与未来方向。

<p align="center">
  <img src="./imgs/figure1_general_model_fusion.png" alt="General model fusion pipeline" width="820"/>
</p>

---

## 目录

- [什么是模型融合？](#definition)
- [最新动态](#news)
- [概览](#overview)
- [收录范围与放置规则](#scope-rules)
- [分类体系](#taxonomy)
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

<a id="scope-rules"></a>

## 收录范围与放置规则

本索引优先收录与大语言模型、多模态大模型或相关神经模型融合有关的工作；若某项方法或基准对大模型融合研究有参考价值，也会纳入。

- **收录范围：** 方法、综述、基准、工具包与应用研究；这些工作通常把多个源模型、检查点、适配器、表示、输出、偏好或轨迹中的能力转移或组合到一个目标模型或部署方案中。
- **放置规则：** 按照构建或修复目标模型时最核心的融合信号归类。边界案例会放在最能解释其核心机制的层级下。
- **蒸馏边界：** 仅当一个或多个独立 teacher/source models 将能力迁移到 target model 时收录 teacher-student distillation；没有独立源模型的纯自蒸馏不纳入。
- **状态约定：** `Venue` 记录本仓库当前已知的公开发表地或预印本来源；若暂无正式发表地，则保留 arXiv 或预印本信息。
- **更新约定：** 后续可持续更新正式录用信息、代码链接、基准状态与新发布论文。

---

<a id="taxonomy"></a>

## 分类体系

综述按照融合过程中主要使用的源模型信号进行分类：

| Level | Main Signal | Typical Access Requirement | Typical Strength | Common Limitation |
| --- | --- | --- | --- | --- |
| Parameter-Level Fusion | 源模型权重、任务向量、检查点、模块 | 白盒参数访问 | 低成本直接构造可部署模型 | 对参数对齐和源模型兼容性敏感 |
| Representation-Level Fusion | 隐藏状态、激活、注意力图、表示漂移 | 隐藏状态或校准数据访问 | 可诊断并修复内部错配 | 依赖校准数据和可靠的层/组件匹配 |
| Behavior-Level Fusion | logits、输出、示范、偏好、奖励、轨迹 | 仅输出或 API 访问也可行 | 适合异构或闭源源模型 | 训练/查询成本较高，行为聚合存在风险 |

<p align="center">
  <img src="./imgs/taxonomy.png" alt="Detailed model fusion taxonomy map" width="760"/>
</p>

---

<a id="surveys"></a>

## 相关综述

| 论文标题 | 年份 | Venue | 覆盖范围 |
| --- | :---: | :---: | --- |
| [From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models](https://www.preprints.org/frontend/manuscript/412c5de33e20b4c7364a754d6fcab767/download_pub) | 2026 | Preprints | 统一覆盖 Parameter-Level、Representation-Level、Behavior-Level Model Fusion |
| [Model Merging in the Era of Large Language Models: Methods, Applications, and Future Directions](https://arxiv.org/abs/2603.09938) | 2026 | arXiv | Parameter-Level 和 Representation-Level model merging |
| [Model Merging in LLMs, MLLMs, and Beyond: Methods, Theories, Applications, and Opportunities](https://doi.org/10.1145/3787849) | 2026 | CSUR | model merging methods, theories, applications |
| [A Survey of On-Policy Distillation for Large Language Models](https://arxiv.org/abs/2604.00626) | 2026 | arXiv | Behavior-Level on-policy distillation |
| [Scaling Intelligence Through Model Merging: A Comprehensive Survey](https://arxiv.org/abs/2505.02247) | 2025 | arXiv | model merging 与 scalable model reuse |
| [Democratizing AI Through Model Fusion: A Comprehensive Review and Future Directions](https://www.sciencedirect.com/science/article/pii/S295016012500049X) | 2025 | AI Open | broad Model Fusion survey |
| [From Task-Specific Models to Unified Systems: A Review of Model Merging Approaches](https://arxiv.org/abs/2503.08998) | 2025 | arXiv | model merging approaches |
| [A Survey on Model MoErging](https://openreview.net/forum?id=u0azVc9Y0y) | 2024 | arXiv | routing and expert recycling |
| [Deep Model Fusion: A Survey](https://doi.org/10.1109/TNNLS.2025.3628666) | 2023 | arXiv | early deep model fusion |

---

<a id="parameter-level"></a>

## Parameter-Level Fusion

Parameter-Level Fusion 直接操作 source parameters、parameter deltas、checkpoints 或 modules，以形成 target model。

<a id="param-arithmetic"></a>

### 算术规则

算术规则用固定或轻量调节的系数组合源模型权重、检查点或参数增量。这类方法通常不需要训练或只需要极少调节，但高度依赖源模型之间的兼容性。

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

### 子空间方法

子空间方法识别、重塑或约束权重空间/更新空间中的结构化方向。目标是在合并前或合并过程中改善对齐关系，并降低任务之间的干扰。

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

### 优化方法

优化方法把合并系数、任务向量或变换变量显式建模为优化对象。这类方法通常使用几何、梯度或冲突感知目标来修正源更新之间的负面交互。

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

### 模块融合

模块融合合并 LoRA、adapter、projector 或其他可插拔组件，而不是完整模型权重。它特别适合参数高效微调和技能组合场景。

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

Representation-Level Fusion 以 hidden states、activations、attention maps 或 representation drift 作为主要 signal，用于构造或修复 target model。

<a id="repr-weighting"></a>

### Weighting and Representation Matching

这类方法使用隐藏表示或激活来估计融合权重、重要性或组件对应关系。表示信号决定参数、层、模块或匹配单元应如何组合。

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

闭式表示求解器把表示匹配写成局部回归或输出匹配问题，并用解析方式求解。它们最适合输入已对齐的线性层、归一化层或 adapter 类模块。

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

基于反向传播的表示迁移用表示损失训练目标模型或额外修复模块。它可以利用隐藏状态、注意力图等内部信号处理非线性错配，但需要数据和额外训练。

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

Behavior-Level Fusion 使用 source models 的 observable behaviors 训练 target model，例如 token distributions、sampled responses、reasoning traces、preferences、rewards、verifier labels 或 trajectories。

<a id="behavior-distribution"></a>

### 分布融合

分布融合迁移源模型提供的软标签、输出分布、token 概率或 logits。它能提供密集的 token 级监督，但通常需要访问源模型概率或 logits。

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Knowledge Distillation](http://arxiv.org/abs/1503.02531) | 2015 | NeurIPS DL Workshop | Teacher-student | Soft outputs | General neural networks |
| [DistilBERT](https://arxiv.org/abs/1910.01108) | 2019 | NeurIPS Workshop | BERT teacher-student | Token distributions | BERT encoders |
| [InfiGFusion](https://openreview.net/forum?id=qAggjeV2JO) | 2025 | NeurIPS | Multi-source LLMs | Logit geometry | Decoder-only LLMs |

<a id="behavior-demonstration"></a>

### 示范融合

示范融合从源模型生成的回答、解释、推理轨迹、工具调用轨迹或行动轨迹中学习。它只需要采样输出，但可能继承源模型错误、风格偏差或伪推理。

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Instruction Distillation](https://arxiv.org/abs/2212.13972) | 2023 | arXiv | Stronger teacher | Instruction responses | LLM rankers |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | 2023 | GitHub | API teacher | Assistant demonstrations | Chatbot tuning |
| [Distilling Step-by-Step](https://arxiv.org/abs/2305.02301) | 2023 | ACL | Larger LLM teacher | Rationales and labels | Small reasoning LMs |
| [Teaching Small LMs to Reason](https://aclanthology.org/2023.acl-short.151) | 2023 | ACL | Reasoning teacher | Chain-of-thought rationales | Small LMs |

<a id="behavior-feedback"></a>

### 反馈融合

反馈融合迁移偏好、分数、批评、修正、奖励或验证器标签等监督信号。当参数、隐藏状态或完整分布不可用时，它适合用于对齐和安全能力迁移。

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Zephyr](https://openreview.net/forum?id=aKkAwZB6JV) | 2024 | COLM | Aligned teacher | Preference data | Chat alignment |
| [FuseChat](https://aclanthology.org/2025.emnlp-main.1096/) | 2025 | EMNLP | Chat-model sources | Responses and preferences | Chat fusion |
| [InfiFPO](https://openreview.net/forum?id=ZwBtDbuzjY) | 2025 | NeurIPS | Source preferences | Preference optimization | LLM fusion |

<a id="behavior-on-policy"></a>

### 在线策略与轨迹级融合

在线策略与轨迹级融合在目标模型自己诱导出的状态上获取监督，例如生成的前缀、回答或多模态轨迹。它能减轻固定离线行为数据带来的状态分布错配，但会增加查询和训练成本。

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
| Continual Learning | Parameter-Level, Representation-Level, Behavior-Level | 在限制 forgetting 的同时吸收 new task/domain knowledge |
| Capability and Domain Integration | Parameter-Level, Representation-Level, Behavior-Level | 整合 task、domain、language 或 expert capabilities |
| Safety and Control | Parameter-Level, Behavior-Level | 保持 safety、迁移 alignment、削弱 unwanted behaviors |
| Model Compression | Representation-Level, Behavior-Level, module-level Parameter Fusion | 将多个 source capabilities 转移或折叠到 compact deployable target model 中 |

---

<a id="challenges"></a>

## Challenges

| Challenge | Why It Matters |
| --- | --- |
| Unclear Theoretical Foundations and Applicability Conditions | 当前仍缺少统一规则来解释 source compatibility、task conflict、data access 和 target capacity 下各层级方法何时有效 |
| Difficulty in Aligning Heterogeneous Source Models | 不同 architectures、tokenizers、modalities 和 output spaces 会破坏直接 parameter 或 representation correspondence |
| Incomplete Evaluation | average scores 可能掩盖 local capability drops、source-task forgetting、budget differences 和 behavior-level losses |
| Trustworthy Model Fusion | unsafe behaviors、backdoors、private data 和 unclear ownership 可能从 source models 传播到 fused model |

---

<a id="notes"></a>

## 说明

- 分类遵循综述中的三层 taxonomy，而不是参考仓库中的模型合并 taxonomy。
- 一些方法可能同时使用多类信号；本列表按照综述中认定的主要融合信号放置。
- 本列表基于本地综述草稿及附录表格初始化，后续可继续补充新论文、代码与录用信息。

---

<a id="citation"></a>

## Citation

如果本资源或综述对你有帮助，请引用：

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
