# From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models

[![Preprints](https://img.shields.io/badge/Preprints-Paper-blue)](https://www.preprints.org/frontend/manuscript/412c5de33e20b4c7364a754d6fcab767/download_pub)

[English](README.md)

本仓库围绕综述论文整理 Model Fusion 相关论文与资源：

**From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models**。

本仓库参考 Awesome-Model-Merging-Methods-Theories-Applications 的单页 awesome-list 形式，但分类完全按照我们综述中的三层 taxonomy：**Parameter-Level Fusion**、**Representation-Level Fusion**、**Behavior-Level Fusion**。

公开预印本可通过上方 Preprints 小图标进入。本地论文草稿位于 `main.pdf`。

---

## 最新动态

- 2026-05-29：论文已在 Preprints 发布。

---

## 摘要

Model Fusion 旨在把多个 source models 的 capabilities、knowledge、representations 或 behaviors 整合到一个 target model 中，并使 target model 在 inference 时不依赖完整 source models。我们的综述按照 fusion 过程中主要使用的 signal，将相关工作组织为 Parameter-Level Fusion、Representation-Level Fusion 和 Behavior-Level Fusion，并进一步总结 evaluation、benchmarks、applications、challenges 和 future directions。

<p align="center">
  <img src="./imgs/three_levels_tradeoffs.png" alt="Three levels of model fusion" width="780"/>
</p>

---

## 目录

- 最新动态
- Definition
- Taxonomy
- Surveys
- Parameter-Level Fusion
  - 算术规则
  - 子空间方法
  - 优化方法
  - 模块融合
- Representation-Level Fusion
  - Weighting and Representation Matching
  - Closed-Form Representation Solvers
  - Backpropagation-Based Representation Transfer
- Behavior-Level Fusion
  - 分布融合
  - 示范融合
  - 反馈融合
  - 在线策略与轨迹级融合
- Benchmarks and Toolkits
- Applications
- Challenges
- Citation
- References

---

## Definition

给定一组 source models，**Model Fusion** 旨在把 source models 的 capabilities、knowledge、representations 或 behaviors 整合到一个单一 target model 中，使 target model 在 inference 阶段不依赖完整 source models。

---

## Taxonomy

综述按照 fusion 过程中主要使用的 source-model signal 进行分类：

| Level | Main Signal | Typical Access Requirement | Typical Strength | Common Limitation |
| --- | --- | --- | --- | --- |
| Parameter-Level Fusion | source weights, task vectors, checkpoints, modules | white-box parameter access | 低成本直接构造 deployable model | 对 parameter alignment 和 source compatibility 敏感 |
| Representation-Level Fusion | hidden states, activations, attention maps, representation drift | hidden-state 或 calibration data access | 可诊断并修复 internal mismatch | 依赖 calibration data 和可靠的 layer/component matching |
| Behavior-Level Fusion | logits, outputs, demonstrations, preferences, rewards, trajectories | output/API access 也可行 | 适合 heterogeneous 或 closed-source source models | training/query cost 较高，behavior aggregation 存在风险 |

<p align="center">
  <img src="./imgs/taxonomy.png" alt="Model fusion taxonomy" width="820"/>
</p>

<p align="center">
  <img src="./imgs/figure2_attention_aware_timeline.png" alt="Model fusion timeline" width="820"/>
</p>

---

## 相关 Surveys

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

## Parameter-Level Fusion

Parameter-Level Fusion 直接操作 source parameters、parameter deltas、checkpoints 或 modules，以形成 target model。

### 算术规则

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [SWA](http://auai.org/uai2018/proceedings/papers/313.pdf) | 2018 | UAI | Checkpoint trajectory | Checkpoints | CNN/CV classifiers |
| [Model Soups / Avg](https://proceedings.mlr.press/v162/wortsman22a.html) | 2022 | ICML | Same-base fine-tuned sources | Full weights | CLIP/ViT |
| [Task Arithmetic](https://openreview.net/forum?id=6t0Kwf8-jrj) | 2023 | ICLR | Same-base task vectors | Per-task vectors | CLIP, GPT-2, T5 |
| [TIES-Merging](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1644c9af28ab7916874f6fd6228a9bcf-Abstract-Conference.html) | 2023 | NeurIPS | Same-base task vectors | Per-task deltas | ViT, T5 |
| [DARE](https://proceedings.mlr.press/v235/yu24p.html) | 2024 | ICML | Homologous same-base models | Per-task deltas | BERT/RoBERTa, Llama |
| [DELLA-Merging](https://doi.org/10.48550/arXiv.2406.11617) | 2024 | arXiv | Same-base task vectors | Per-task deltas | Llama-2 experts |
| [DiffSoup](https://doi.org/10.1007/978-3-031-73036-8_15) | 2024 | ECCV | Shared diffusion checkpoint | Diffusion weights | Text-to-image diffusion |

### 子空间方法

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [KnOTS](https://openreview.net/pdf?id=67X93aZHII) | 2025 | ICLR | Same-base LoRA sources | LoRA task updates | CLIP-ViT, Llama3 |
| [DOP](https://arxiv.org/abs/2506.15453) | 2025 | NeurIPS | Sequential same-base experts | Task and merged updates | ViT, Flan-T5 |
| [Iso-C / CTS](https://arxiv.org/abs/2502.04959) | 2025 | ICML | Same-base task matrices | Aggregated task matrix | CLIP-ViT, LLMs |
| [TSV](https://openaccess.thecvf.com/content/CVPR2025/html/Gargiulo_Task_Singular_Vectors_Reducing_Task_Interference_in_Model_Merging_CVPR_2025_paper.html) | 2025 | CVPR | Same-base task matrices | Per-task matrices | CLIP-ViT |

### 优化方法

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [AWD](https://arxiv.org/abs/2411.18729) | 2024 | arXiv | Same-base task vectors | Disentangled task vectors | ViT, RoBERTa |
| [WUDI](https://proceedings.mlr.press/v267/cheng25h.html) | 2025 | ICML | Same-base task vectors | Merged task vector | ViT, RoBERTa, Llama |
| [DOGE](https://arxiv.org/abs/2504.17085) | 2025 | ICML | Same-base task vectors | Modified merged update | Vision and NLP models |
| [GCWM](https://arxiv.org/abs/2605.09608) | 2026 | arXiv | Continual same-backbone updates | Cumulative update state | Qwen3 |

### 模块融合

| Method | Year | Venue | Source Relation | Fusion Object | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [AdapterSoup](https://aclanthology.org/2023.findings-eacl.144/) | 2023 | EACL Findings | Shared-backbone adapters | Adapters | GPT-2 |
| [Lora-Flow](https://aclanthology.org/2024.acl-long.699/) | 2024 | ACL | Shared-backbone LoRAs | LoRA modules | Llama-2 |
| [HydraOpt](https://aclanthology.org/2025.emnlp-main.1365/) | 2025 | EMNLP | Shared-backbone adapters | Low-rank adapters | Llama/Qwen-style LLMs |
| [LoRASoup](https://aclanthology.org/2025.coling-industry.14/) | 2025 | COLING Industry | Shared-backbone LoRAs | LoRA modules | Llama-7B |

---

## Representation-Level Fusion

Representation-Level Fusion 以 hidden states、activations、attention maps 或 representation drift 作为主要 signal，用于构造或修复 target model。

### Weighting and Representation Matching

| Method | Year | Venue | Source Relation | Fused Scope | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [REPAIR](https://openreview.net/forum?id=gU5sJ6ZggcX) | 2023 | ICLR | Same architecture after permutation alignment | Normalization/statistics | CNN classifiers |
| [ZipIt!](https://openreview.net/pdf?id=LEYUkvdUhq) | 2024 | ICLR | Architecture-compatible sources | Linear and attention components | Vision Transformers/classifiers |
| [Transformer Fusion](https://openreview.net/forum?id=voM1Lp7n8a) | 2024 | ICLR | Aligned Transformer variants | Linear and attention components | Transformer encoders/enc-dec |
| [AIM](https://openreview.net/forum?id=T4qJuQCFAK) | 2025 | NeurIPS | Same-base LLM checkpoints | Full parameters | Decoder-only LLMs |
| [ACM](https://arxiv.org/abs/2505.14009) | 2025 | arXiv | Same-base LLM checkpoints | Full parameters | Decoder-only LLMs |
| [MAGIC](https://doi.org/10.48550/arXiv.2512.19320) | 2025 | arXiv | Same-base or aligned sources | Full parameters and normalization | CV and Llama merging |
| [Merging Beyond](https://arxiv.org/abs/2602.03237) | 2026 | arXiv | Sequential same-backbone updates | Full and linear parameters | Streaming LLM updates |

### Closed-Form Representation Solvers

| Method | Year | Venue | Source Relation | Fused Scope | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [RegMean](https://openreview.net/forum?id=FCnohuR6AnM) | 2023 | ICLR | Same architecture and tokenizer | Linear modules | Language models |
| [LoRM](https://openreview.net/forum?id=ROpY0qRUXL) | 2025 | ICLR | PEFT modules over compatible bases | Linear and LoRA modules | LoRA-equipped models |
| [IterIS](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_IterIS_Iterative_Inference-Solving_Alignment_for_LoRA_Merging_CVPR_2025_paper.html) | 2025 | CVPR | Compatible LoRA adapters | PEFT modules | Text-to-image, VLM, LLM adapters |
| [LOT-Merging](https://openreview.net/forum?id=79j0yD3DWU) | 2025 | NeurIPS | Same-base task-vector checkpoints | Linear and normalization modules | Transformer/LLM checkpoints |
| [RegMean++](https://openreview.net/forum?id=aHUzHRgC4m) | 2026 | TMLR | Same-family compatible models | Linear modules | Encoder, enc-dec, decoder-only |
| [FeatCal](https://arxiv.org/abs/2605.13030) | 2026 | arXiv | Heterogeneous or projection-needed sources | Linear, normalization, PEFT modules | Post-merging decoder-only LLMs |

### Backpropagation-Based Representation Transfer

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

---

## Behavior-Level Fusion

Behavior-Level Fusion 使用 source models 的 observable behaviors 训练 target model，例如 token distributions、sampled responses、reasoning traces、preferences、rewards、verifier labels 或 trajectories。

### 分布融合

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Knowledge Distillation](http://arxiv.org/abs/1503.02531) | 2015 | NeurIPS DL Workshop | Teacher-student | Soft outputs | General neural networks |
| [DistilBERT](https://arxiv.org/abs/1910.01108) | 2019 | NeurIPS Workshop | BERT teacher-student | Token distributions | BERT encoders |
| [InfiGFusion](https://openreview.net/forum?id=qAggjeV2JO) | 2025 | NeurIPS | Multi-source LLMs | Logit geometry | Decoder-only LLMs |

### 示范融合

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Instruction Distillation](https://arxiv.org/abs/2212.13972) | 2023 | arXiv | Stronger teacher | Instruction responses | LLM rankers |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | 2023 | GitHub | API teacher | Assistant demonstrations | Chatbot tuning |
| [Distilling Step-by-Step](https://arxiv.org/abs/2305.02301) | 2023 | ACL | Larger LLM teacher | Rationales and labels | Small reasoning LMs |
| [Teaching Small LMs to Reason](https://aclanthology.org/2023.acl-short.151) | 2023 | ACL | Reasoning teacher | Chain-of-thought rationales | Small LMs |

### 反馈融合

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
| --- | :---: | :---: | --- | --- | --- |
| [Zephyr](https://openreview.net/forum?id=aKkAwZB6JV) | 2024 | COLM | Aligned teacher | Preference data | Chat alignment |
| [FuseChat](https://aclanthology.org/2025.emnlp-main.1096/) | 2025 | EMNLP | Chat-model sources | Responses and preferences | Chat fusion |
| [InfiFPO](https://openreview.net/forum?id=ZwBtDbuzjY) | 2025 | NeurIPS | Source preferences | Preference optimization | LLM fusion |

### 在线策略与轨迹级融合

| Method | Year | Venue | Source Relation | Behavior Signal | Setting |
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

## Applications

| Application | Typical Fusion Levels | Representative Directions |
| --- | --- | --- |
| Continual Learning | Parameter-Level, Representation-Level, Behavior-Level | 在限制 forgetting 的同时吸收 new task/domain knowledge |
| Capability and Domain Integration | Parameter-Level, Representation-Level, Behavior-Level | 整合 task、domain、language 或 expert capabilities |
| Safety and Control | Parameter-Level, Behavior-Level | 保持 safety、迁移 alignment、削弱 unwanted behaviors |
| Model Compression | Representation-Level, Behavior-Level, module-level Parameter Fusion | 将多个 source capabilities 转移或折叠到 compact deployable target model 中 |

---

## Challenges

| Challenge | Why It Matters |
| --- | --- |
| Unclear Theoretical Foundations and Applicability Conditions | 当前仍缺少统一规则来解释 source compatibility、task conflict、data access 和 target capacity 下各层级方法何时有效 |
| Difficulty in Aligning Heterogeneous Source Models | 不同 architectures、tokenizers、modalities 和 output spaces 会破坏直接 parameter 或 representation correspondence |
| Incomplete Evaluation | average scores 可能掩盖 local capability drops、source-task forgetting、budget differences 和 behavior-level losses |
| Trustworthy Model Fusion | unsafe behaviors、backdoors、private data 和 unclear ownership 可能从 source models 传播到 fused model |

---

## 说明

- 分类遵循综述中的三层 taxonomy，而不是参考仓库中的模型合并 taxonomy。
- 一些方法可能同时使用多类信号；本列表按照综述中认定的主要融合信号放置。
- 本列表基于本地综述草稿及附录表格初始化，后续可继续补充新论文、代码与录用信息。

---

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

## References

上文所列 papers 的 BibTeX entries 汇总在 `references.bib`。
