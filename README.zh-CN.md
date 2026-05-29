# From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models

[![Preprints](https://img.shields.io/badge/Preprints-Paper-blue)](https://www.preprints.org/frontend/manuscript/412c5de33e20b4c7364a754d6fcab767/download_pub)

本仓库围绕综述论文整理模型融合相关论文与资源：

**From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models**。

本仓库参考 Awesome-Model-Merging-Methods-Theories-Applications 的单页 awesome-list 形式，但分类完全按照我们综述中的三层 taxonomy：**参数级融合**、**表征级融合**、**行为级融合**。

公开预印本可通过上方 Preprints 小图标进入。本地论文草稿位于 `main.pdf`。

---

## 最新动态

- 2026-05-29：论文已在 Preprints 发布。

---

## 摘要

模型融合旨在把多个源模型的能力、知识、表征或行为整合到一个目标模型中，并使目标模型在推理时不依赖完整源模型。我们的综述按照融合过程中主要使用的信号，将相关工作组织为参数级融合、表征级融合和行为级融合，并进一步总结评估指标、基准、应用场景、挑战和未来方向。

<p align="center">
  <img src="./imgs/figure1_general_model_fusion.png" alt="Model fusion overview" width="780"/>
</p>

<p align="center">
  <img src="./imgs/three_levels_tradeoffs.png" alt="Three levels of model fusion" width="780"/>
</p>

---

## 引用

如果本资源或综述对你有帮助，请引用论文草稿。正式发表后可更新引用信息。

```bibtex
@article{cai2026modelfusion,
  title  = {From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models},
  author = {Cai, Shuo and Gu, Yanggan and Wang, Zihao and Wang, Yuanyi and Yan, Yibo and Wang, Wenjun and Liu, Yuhang and Zhu, Guanghao and Huang, Sirui and Li, Ming and Yang, Hongxia},
  year   = {2026}
}
```

---

## 目录

- 最新动态
- 定义
- 分类体系
- 相关综述
- 参数级融合
  - 算术规则
  - 子空间方法
  - 优化方法
  - 模块融合
- 表征级融合
  - 基于表征的加权与匹配
  - 闭式表征求解器
  - 基于反向传播的表征迁移
- 行为级融合
  - 分布融合
  - 示范融合
  - 反馈融合
  - 在线策略与轨迹级融合
- 基准与工具
- 评估指标
- 应用
- 挑战
- 参考文献

---

## 定义

给定一组源模型，**模型融合**旨在把源模型的能力、知识、表征或行为整合到一个单一目标模型中，使目标模型在推理阶段不依赖完整源模型。

---

## 分类体系

综述按照融合过程中主要使用的源模型信号进行分类：

| 层级 | 主要信号 | 典型访问需求 | 主要优势 | 常见限制 |
| --- | --- | --- | --- | --- |
| 参数级融合 | 源权重、任务向量、checkpoint、模块 | 需要白盒参数访问 | 低成本直接构造可部署模型 | 对参数对齐和源模型兼容性敏感 |
| 表征级融合 | 隐状态、激活、注意力图、表征漂移 | 需要隐状态或校准数据访问 | 可诊断并修复内部不匹配 | 依赖校准数据和可靠的层/组件匹配 |
| 行为级融合 | logits、输出、示范、偏好、奖励、轨迹 | 只需输出/API 访问也可行 | 适合异构或闭源源模型 | 训练/查询成本较高，行为聚合存在风险 |

<p align="center">
  <img src="./imgs/figure2_attention_aware_timeline.png" alt="Model fusion timeline" width="820"/>
</p>

---

## 相关综述

| 论文标题 | 年份 | Venue | 覆盖范围 |
| --- | :---: | :---: | --- |
| [From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models](https://www.preprints.org/frontend/manuscript/412c5de33e20b4c7364a754d6fcab767/download_pub) | 2026 | Preprints | 统一覆盖参数级、表征级、行为级模型融合 |
| [Model Merging in the Era of Large Language Models: Methods, Applications, and Future Directions](https://arxiv.org/abs/2603.09938) | 2026 | arXiv | 参数级和表征级模型合并 |
| [Model Merging in LLMs, MLLMs, and Beyond: Methods, Theories, Applications, and Opportunities](https://doi.org/10.1145/3787849) | 2026 | CSUR | 模型合并方法、理论与应用 |
| [A Survey of On-Policy Distillation for Large Language Models](https://arxiv.org/abs/2604.00626) | 2026 | arXiv | 行为级在线策略蒸馏 |
| [Scaling Intelligence Through Model Merging: A Comprehensive Survey](https://arxiv.org/abs/2505.02247) | 2025 | arXiv | 模型合并与可扩展模型复用 |
| [Democratizing AI Through Model Fusion: A Comprehensive Review and Future Directions](https://www.sciencedirect.com/science/article/pii/S295016012500049X) | 2025 | AI Open | 广义模型融合综述 |
| [From Task-Specific Models to Unified Systems: A Review of Model Merging Approaches](https://arxiv.org/abs/2503.08998) | 2025 | arXiv | 模型合并方法 |
| [A Survey on Model MoErging](https://openreview.net/forum?id=u0azVc9Y0y) | 2024 | arXiv | 路由与专家复用 |
| [Deep Model Fusion: A Survey](https://doi.org/10.1109/TNNLS.2025.3628666) | 2023 | arXiv | 早期深度模型融合 |

---

## 参数级融合

参数级融合直接操作源模型参数、参数增量、checkpoint 或模块，以形成目标模型。

### 算术规则

| 方法 | 年份 | Venue | 源模型关系 | 融合对象 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [SWA](http://auai.org/uai2018/proceedings/papers/313.pdf) | 2018 | UAI | Checkpoint trajectory | Checkpoints | CNN/CV classifiers |
| [Model Soups / Avg](https://proceedings.mlr.press/v162/wortsman22a.html) | 2022 | ICML | Same-base fine-tuned sources | Full weights | CLIP/ViT |
| [Task Arithmetic](https://openreview.net/forum?id=6t0Kwf8-jrj) | 2023 | ICLR | Same-base task vectors | Per-task vectors | CLIP, GPT-2, T5 |
| [TIES-Merging](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html) | 2023 | NeurIPS | Same-base task vectors | Per-task deltas | ViT, T5 |
| [DARE](https://proceedings.mlr.press/v235/yu24p.html) | 2024 | ICML | Homologous same-base models | Per-task deltas | BERT/RoBERTa, Llama |
| [DELLA-Merging](https://doi.org/10.48550/arXiv.2406.11617) | 2024 | arXiv | Same-base task vectors | Per-task deltas | Llama-2 experts |
| [DiffSoup](https://doi.org/10.1007/978-3-031-73036-8_15) | 2024 | ECCV | Shared diffusion checkpoint | Diffusion weights | Text-to-image diffusion |

### 子空间方法

| 方法 | 年份 | Venue | 源模型关系 | 融合对象 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [KnOTS](https://openreview.net/pdf?id=67X93aZHII) | 2025 | ICLR | Same-base LoRA sources | LoRA task updates | CLIP-ViT, Llama3 |
| [DOP](https://arxiv.org/abs/2506.15453) | 2025 | NeurIPS | Sequential same-base experts | Task and merged updates | ViT, Flan-T5 |
| [Iso-C / CTS](https://arxiv.org/abs/2502.04959) | 2025 | ICML | Same-base task matrices | Aggregated task matrix | CLIP-ViT, LLMs |
| [TSV](https://openaccess.thecvf.com/content/CVPR2025/html/Gargiulo_Task_Singular_Vectors_Reducing_Task_Interference_in_Model_Merging_CVPR_2025_paper.html) | 2025 | CVPR | Same-base task matrices | Per-task matrices | CLIP-ViT |

### 优化方法

| 方法 | 年份 | Venue | 源模型关系 | 融合对象 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [AWD](https://arxiv.org/abs/2411.18729) | 2024 | arXiv | Same-base task vectors | Disentangled task vectors | ViT, RoBERTa |
| [WUDI](https://proceedings.mlr.press/v267/cheng25h.html) | 2025 | ICML | Same-base task vectors | Merged task vector | ViT, RoBERTa, Llama |
| [DOGE](https://arxiv.org/abs/2504.17085) | 2025 | ICML | Same-base task vectors | Modified merged update | Vision and NLP models |
| [GCWM](https://arxiv.org/abs/2605.09608) | 2026 | arXiv | Continual same-backbone updates | Cumulative update state | Qwen3 |

### 模块融合

| 方法 | 年份 | Venue | 源模型关系 | 融合对象 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [AdapterSoup](https://aclanthology.org/2023.findings-eacl.144/) | 2023 | EACL Findings | Shared-backbone adapters | Adapters | GPT-2 |
| [Lora-Flow](https://aclanthology.org/2024.acl-long.699/) | 2024 | ACL | Shared-backbone LoRAs | LoRA modules | Llama-2 |
| [HydraOpt](https://aclanthology.org/2025.emnlp-main.1365/) | 2025 | EMNLP | Shared-backbone adapters | Low-rank adapters | Llama/Qwen-style LLMs |
| [LoRASoup](https://aclanthology.org/2025.coling-industry.14/) | 2025 | COLING Industry | Shared-backbone LoRAs | LoRA modules | Llama-7B |

---

## 表征级融合

表征级融合以隐状态、激活、注意力图或表征漂移作为主要信号，用于构造或修复目标模型。

### 基于表征的加权与匹配

| 方法 | 年份 | Venue | 源模型关系 | 融合范围 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [REPAIR](https://openreview.net/forum?id=gU5sJ6ZggcX) | 2023 | ICLR | Same architecture after permutation alignment | Normalization/statistics | CNN classifiers |
| [ZipIt!](https://openreview.net/pdf?id=LEYUkvdUhq) | 2024 | ICLR | Architecture-compatible sources | Linear and attention components | Vision Transformers/classifiers |
| [Transformer Fusion](https://openreview.net/forum?id=voM1Lp7n8a) | 2024 | ICLR | Aligned Transformer variants | Linear and attention components | Transformer encoders/enc-dec |
| [AIM](https://openreview.net/forum?id=T4qJuQCFAK) | 2025 | NeurIPS | Same-base LLM checkpoints | Full parameters | Decoder-only LLMs |
| [ACM](https://arxiv.org/abs/2505.14009) | 2025 | arXiv | Same-base LLM checkpoints | Full parameters | Decoder-only LLMs |
| [MAGIC](https://doi.org/10.48550/arXiv.2512.19320) | 2025 | arXiv | Same-base or aligned sources | Full parameters and normalization | CV and Llama merging |
| [Merging Beyond](https://arxiv.org/abs/2602.03237) | 2026 | arXiv | Sequential same-backbone updates | Full and linear parameters | Streaming LLM updates |

### 闭式表征求解器

| 方法 | 年份 | Venue | 源模型关系 | 融合范围 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [RegMean](https://openreview.net/forum?id=FCnohuR6AnM) | 2023 | ICLR | Same architecture and tokenizer | Linear modules | Language models |
| [LoRM](https://openreview.net/forum?id=ROpY0qRUXL) | 2025 | ICLR | PEFT modules over compatible bases | Linear and LoRA modules | LoRA-equipped models |
| [IterIS](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_IterIS_Iterative_Inference-Solving_Alignment_for_LoRA_Merging_CVPR_2025_paper.html) | 2025 | CVPR | Compatible LoRA adapters | PEFT modules | Text-to-image, VLM, LLM adapters |
| [LOT-Merging](https://openreview.net/forum?id=79j0yD3DWU) | 2025 | NeurIPS | Same-base task-vector checkpoints | Linear and normalization modules | Transformer/LLM checkpoints |
| [RegMean++](https://openreview.net/forum?id=aHUzHRgC4m) | 2026 | TMLR | Same-family compatible models | Linear modules | Encoder, enc-dec, decoder-only |
| [FeatCal](https://arxiv.org/abs/2605.13030) | 2026 | arXiv | Heterogeneous or projection-needed sources | Linear, normalization, PEFT modules | Post-merging decoder-only LLMs |

### 基于反向传播的表征迁移

| 方法 | 年份 | Venue | 源模型关系 | 融合范围 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [Patient KD](https://doi.org/10.18653/v1/d19-1441) | 2019 | EMNLP | Teacher-student | Full parameters | BERT-style encoders |
| [TinyBERT](https://aclanthology.org/2020.findings-emnlp.372) | 2020 | EMNLP Findings | Teacher-student | Full parameters | BERT-style encoders |
| [Task-aware LWD](https://proceedings.mlr.press/v202/liang23c.html) | 2023 | ICML | Teacher-student | Full parameters and adapters | LM compression |
| [Representation Surgery](https://arxiv.org/abs/2402.02705) | 2024 | ICML | Same-base multi-task merged models | Repair modules | Encoder-based multi-task models |
| [Surgeryv2](https://arxiv.org/abs/2410.14389) | 2024 | arXiv | Same-base multi-task merged models | Repair modules | Aligned-tokenizer settings |
| [ProbSurgery](https://openreview.net/forum?id=a02CH43z1G) | 2025 | ICML | Same-base multi-task merged models | Repair modules | Multi-task model merging |
| [RECALL](https://aclanthology.org/2025.emnlp-main.829/) | 2025 | EMNLP | Continual same-family checkpoints | Linear and normalization modules | In-domain checkpoint sequences |
| [NUFILT](https://openreview.net/forum?id=HDIf3fYqPP) | 2026 | ICLR | Continual same-backbone checkpoints | Full parameters and PEFT modules | Data-free continual merging |

---

## 行为级融合

行为级融合使用源模型可观察行为训练目标模型，例如 token 分布、采样回答、推理过程、偏好、奖励、验证器标签或轨迹。

### 分布融合

| 方法 | 年份 | Venue | 源模型关系 | 行为信号 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [Knowledge Distillation](http://arxiv.org/abs/1503.02531) | 2015 | NeurIPS DL Workshop | Teacher-student | Soft outputs | General neural networks |
| [DistilBERT](https://arxiv.org/abs/1910.01108) | 2019 | NeurIPS Workshop | BERT teacher-student | Token distributions | BERT encoders |
| [InfiGFusion](https://openreview.net/forum?id=qAggjeV2JO) | 2025 | NeurIPS | Multi-source LLMs | Logit geometry | Decoder-only LLMs |

### 示范融合

| 方法 | 年份 | Venue | 源模型关系 | 行为信号 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [Instruction Distillation](https://arxiv.org/abs/2212.13972) | 2023 | arXiv | Stronger teacher | Instruction responses | LLM rankers |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | 2023 | GitHub | API teacher | Assistant demonstrations | Chatbot tuning |
| [Distilling Step-by-Step](https://arxiv.org/abs/2305.02301) | 2023 | ACL | Larger LLM teacher | Rationales and labels | Small reasoning LMs |
| [Teaching Small LMs to Reason](https://aclanthology.org/2023.acl-short.151) | 2023 | ACL | Reasoning teacher | Chain-of-thought rationales | Small LMs |

### 反馈融合

| 方法 | 年份 | Venue | 源模型关系 | 行为信号 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [Zephyr](https://openreview.net/forum?id=aKkAwZB6JV) | 2024 | COLM | Aligned teacher | Preference data | Chat alignment |
| [FuseChat](https://aclanthology.org/2025.emnlp-main.1096/) | 2025 | EMNLP | Chat-model sources | Responses and preferences | Chat fusion |
| [InfiFPO](https://openreview.net/forum?id=ZwBtDbuzjY) | 2025 | NeurIPS | Source preferences | Preference optimization | LLM fusion |

### 在线策略与轨迹级融合

| 方法 | 年份 | Venue | 源模型关系 | 行为信号 | 设置 |
| --- | :---: | :---: | --- | --- | --- |
| [DAgger](https://proceedings.mlr.press/v15/ross11a.html) | 2011 | AISTATS | Expert policy | Learner-state actions | Imitation learning |
| [GKD / OPD](https://arxiv.org/abs/2306.13649) | 2024 | ICLR | Teacher on student states | Self-generated sequences | Autoregressive LMs |
| [Self-Distilled Reasoner](https://arxiv.org/abs/2601.18734) | 2026 | arXiv | Self-distillation | Reasoning traces | Reasoning LLMs |
| [SODA](https://arxiv.org/abs/2604.03873) | 2026 | arXiv | Black-box teacher | Semi-on-policy data | Black-box distillation |
| [Lightning OPD](https://arxiv.org/abs/2604.13010) | 2026 | arXiv | Teacher-logit source | Offline OPD signals | Reasoning LLMs |
| [TIP](https://arxiv.org/abs/2604.14084) | 2026 | arXiv | Sampled-token teacher | Token-importance signals | Token-efficient OPD |
| [Demystifying OPD](https://arxiv.org/abs/2604.08527) | 2026 | arXiv | Rollout teacher | Stabilized token signals | OPD stabilization |
| [Video-OPD](https://arxiv.org/abs/2602.02994) | 2026 | arXiv | Multimodal teacher | Video trajectories | Video grounding MLLMs |
| [X-OPD](https://arxiv.org/abs/2603.24596) | 2026 | arXiv | Cross-modal teacher | Speech trajectories | Speech LLM alignment |

---

## 基准与工具

| 资源 | 年份 | Venue | 模态 | 异构性 | 融合类型 | 评估重点 | 开源 |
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

## 评估指标

| 维度 | 问题 | 代表指标 | 适用条件 |
| --- | --- | --- | --- |
| 整体质量 | 目标模型整体是否足够强？ | Average score, mean task score, mean capability score | 大多数 benchmark 的核心指标 |
| 能力保持 | 源模型能力保留了多少？ | Normalized performance, retention ratio, worst source-task drop | 已知源任务或源能力时使用 |
| 干扰与迁移 | 融合是否伤害或提升相关任务？ | Local task drop, negative transfer rate, held-out task score | 定义了任务组合或 held-out 设置时使用 |
| 内部对齐 | 融合信号是否匹配？ | Representation drift, output-distribution gap, calibration error | 可访问隐状态、logits 或输出分布时使用 |
| 效率 | 融合和部署成本如何？ | Fusion compute, source-query count, inference latency | 比较实际融合方法时需要 |
| 安全与风险 | 融合后是否保持约束？ | Harmful response rate, backdoor attack success rate, privacy leakage | 有明确安全目标或威胁模型时使用 |

---

## 应用

| 应用场景 | 常见融合层级 | 代表方向 |
| --- | --- | --- |
| 持续学习 | 参数级、表征级、行为级 | 在限制遗忘的同时吸收新任务或新领域知识 |
| 能力与领域整合 | 参数级、表征级、行为级 | 整合任务、领域、语言或专家能力 |
| 安全与控制 | 参数级、行为级 | 保持安全性、迁移对齐能力、削弱不需要的行为 |
| 模型压缩 | 表征级、行为级、模块级参数融合 | 将多个源能力转移或折叠到紧凑可部署目标模型中 |

---

## 挑战

| 挑战 | 重要性 |
| --- | --- |
| 理论基础与适用条件不清晰 | 当前仍缺少统一规则来解释不同源模型兼容性、任务冲突、数据访问和目标容量下各层级方法何时有效 |
| 异构源模型对齐困难 | 不同架构、tokenizer、模态和输出空间会破坏直接参数或表征对应关系 |
| 评估仍不完整 | 平均分可能掩盖局部能力下降、源任务遗忘、预算差异和行为级损失 |
| 可信模型融合 | 不安全行为、后门、隐私数据和不清晰的所有权可能从源模型传播到融合模型 |

---

## 说明

- 分类遵循综述中的三层 taxonomy，而不是参考仓库中的模型合并 taxonomy。
- 一些方法可能同时使用多类信号；本列表按照综述中认定的主要融合信号放置。
- 本列表基于本地综述草稿及附录表格初始化，后续可继续补充新论文、代码与录用信息。

---

## 参考文献

上文所列论文的 BibTeX 条目汇总在 `references.bib`。
