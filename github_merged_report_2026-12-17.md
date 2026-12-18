# GitHub Stars 合并报告 - 2026-12-17

**合并日期**: 2026-12-18
**监控日期**: 2026-12-17
**仓库数量**: 7

## 目录

1. [ByteDance-Seed/VeOmni](#ByteDance-Seed-VeOmni)
2. [ModelTC/LightX2V](#ModelTC-LightX2V)
3. [huggingface/diffusers](#huggingface-diffusers)
4. [sgl-project/sglang](#sgl-project-sglang)
5. [vipshop/cache-dit](#vipshop-cache-dit)
6. [vllm-project/vllm](#vllm-project-vllm)
7. [vllm-project/vllm-omni](#vllm-project-vllm-omni)

---

<a id="ByteDance-Seed-VeOmni"></a>


**报告日期**: 2026-12-18
**监控日期**: 2026-12-17
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2349
- **最后更新**: 2026-12-17T14:20:12Z

## 提交统计

- **昨日提交总数**: 7
- **提交者数量**: 5
- **主要提交者**: Coach257, Ye Ping, Tiantian Qiao

## AI分析总结

## VeOmni 昨日提交分析（第1/1批，共7条）

### 1. 主要更新类型
本批提交以**重构与Bug修复**为主，辅以少量功能新增和工程流程优化。具体包括：模型转换/布局逻辑重构、CI与PR规范收紧、SeedOmni训练-导出链路统一（功能）、以及分布式优化器、蒸馏算子、Ascend内核等多处稳定性修复。整体属于项目进入成熟迭代期后的“健壮性与可维护性”打磨，而非大规模新特性铺开。

### 2. 关键变更点及与项目整体方向的关系
VeOmni 的定位是“Model-Centric Distributed Recipe Zoo”，即以模型为中心的多模态分布式训练配方库，核心诉求是**训练高效、跨模态/跨模型通用、跨硬件可复现**。本批提交与此高度契合：
- **SeedOmni hook_prefix 打包执行与流式 HF 导出的统一**（#1642）直接打通了训练态与部署态的衔接，减少模型转换脚本碎片化，呼应“以模型为中心”的统一配方理念。
- **移除 Qwen3VL 独立 convert_model、将 DeepSeek splitter 折叠进 hf_layout**（#1646）是典型的去特化重构，把特定模型的转换逻辑收敛到统一布局体系，降低新增模型接入成本。
- **MiniMax M3 router replay 支持**（#1611）扩展了对路由/专家类架构（MoE 路由）的覆盖，符合多模态大模型向 MoE 演进的趋势。
- **FSDP2 分组 weight_decay 修复、chunk_topk_distill NaN 修复、Triton-Ascend GDN 反向精度修复**均指向分布式训练在大规模、混合精度、多后端（含华为昇腾）场景下的数值稳定性，这是分布式训练框架的生命线。
- **veomni-pr 与 CodeRabbit 规则收紧**（#1604）从流程侧控制测试实质性、CI 成本与文档膨胀，服务于开源社区长期健康度。

### 3. 对项目的影响和潜在意义
短期看，这批修复直接提升了训练过程的数值健壮性和硬件兼容性（尤其 Ascend 后端），减少因 NaN、优化器状态错误、内核舍入导致的实验失败；重构则降低了后续维护和模型接入的边际成本。中长期看，统一 HF 导出与布局体系使 VeOmni 更接近“训练即部署”的闭环，增强了作为多模态训练基础设施的吸引力；CI 治理则为持续扩张的贡献者群体提供了可持续的协作基线。

### 4. 值得关注的技术点
- **FSDP2 混合精度下的分组 weight_decay 保留**：涉及优化器状态在分片并行中的语义一致性，是 PyTorch 原生 FSDP2 生态中较易踩坑的点。
- **chunk_topk_distill 中 0 * -inf 的 NaN 规避**：典型的大模型蒸馏数值稳定性问题，处理 log-prob 边界情况。
- **Triton-Ascend GDN 反向使用未舍入 Q/K 方向**：昇腾后端算子精度细节，反映项目对国产 AI 芯片栈的深度适配。
- **hook_prefix 打包执行**：可能涉及将多模态编码器/适配器的前向 hook 统一编排，值得深入阅读其实现以理解 VeOmni 的模型组合机制。

### 5. 基于项目背景对发展的影响
结合 README，VeOmni 的目标是让任意模态模型都能用统一的分布式配方高效训练。本批提交虽无颠覆性新功能，但系统性地**收敛模型接入路径、强化跨硬件（含 Ascend）与跨并行策略（FSDP2）的稳定性、并治理开源协作流程**，这正是一个训练框架从“能跑”走向“可信赖、可扩展”的关键阶段所必需的工程演进。它们共同支撑了 VeOmni 作为多模态训练基础设施的长期愿景，使后续新增模态、模型与硬件后端都能以更低风险被纳入配方库，最终形成更完整、更易复现的分布式训练生态。

## 详细提交记录

### [5b845a9](https://github.com/ByteDance-Seed/VeOmni/commit/5b845a977e2a863f7f05c4dc4392ca9a5b181cdf)

- **作者**: Coach257
- **时间**: 2026-12-17T10:22:17Z
- **提交信息**: [omni, model, docs] refactor: remove qwen3vl convert_model and fold deepseek_v41 splitter into hf_layout (#1646)

### [c2e7c25](https://github.com/ByteDance-Seed/VeOmni/commit/c2e7c259ee95b7ad54ba21f4ce12349bd0de6d2b)

- **作者**: Bin Jia
- **时间**: 2026-12-17T08:42:08Z
- **提交信息**: [agent, ci, docs] refactor: tighten veomni-pr and CodeRabbit rules on test substance, CI cost, and doc bloat (#1604)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [344964c](https://github.com/ByteDance-Seed/VeOmni/commit/344964caf53d99a5c6d7b263cb7c12e638dea8df)

- **作者**: Coach257
- **时间**: 2026-12-17T07:46:28Z
- **提交信息**: [omni, model, trainer, data, config, docs] feat: unify SeedOmni hook_prefix packed execution and streaming HF export (#1642)

### [c716567](https://github.com/ByteDance-Seed/VeOmni/commit/c71656757451334ed6e318a079aa462dd0031166)

- **作者**: AWA
- **时间**: 2026-12-17T04:20:52Z
- **提交信息**: [optim] fix: preserve per-group weight_decay in ExtraParallel FSDP2 optimizer (#1598)

Signed-off-by: bc15575202581 <bc15575202581@gmail.com>

### [f39f47e](https://github.com/ByteDance-Seed/VeOmni/commit/f39f47e89eeb38d17acae731843f3bcc1651f405)

- **作者**: Ye Ping
- **时间**: 2026-12-17T04:20:44Z
- **提交信息**: [model] feat: support MiniMax M3 router replay (#1611)

### [fb09520](https://github.com/ByteDance-Seed/VeOmni/commit/fb09520485b5b529a5554763be94544daf337e1f)

- **作者**: AWA
- **时间**: 2026-12-17T04:20:34Z
- **提交信息**: [ops] fix: avoid NaN from 0 * -inf teacher log-probs in chunk_topk_distill (#1613)

Signed-off-by: bc15575202581 <bc15575202581@gmail.com>

### [8ed6cda](https://github.com/ByteDance-Seed/VeOmni/commit/8ed6cda689f7d2a0ea34498913face8e062512d6)

- **作者**: Tiantian Qiao
- **时间**: 2026-12-17T04:20:17Z
- **提交信息**: [ops] fix: use unrounded Q/K directions in Triton-Ascend GDN backward (#1614)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-18
**监控日期**: 2026-12-17
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3102
- **最后更新**: 2026-12-17T19:03:50Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: STwangyingrui, Musisoul

## AI分析总结

# LightX2V 昨日提交分析（第 1/1 批，共 2 条）

---

## 1. 主要更新类型

本次提交以**重构与维护**为主，辅以**工程流程/开发规范更新**。不涉及新功能或核心性能优化，属于项目在功能迭代后的收尾与工程化完善。

---

## 2. 关键变更点及其与项目整体方向的关系

- **移除 benchmark 与 profiling 测试（#1833）**：该 PR 是 #1656 的后续跟进，删除了关联的测试文件，并同步更新了 benchmark 和 runtime 指南文档。这说明项目在精简测试结构，移除不再需要或已被整合的基准测试代码，保持测试目录的整洁。
- **更新 Skills 相关配置（#1827）**：更新了 `support-new-model`（支持新模型的指导流程）和 `remove-ai-code-smell`（去除 AI 代码异味）两个技能文件，这属于开发规范和代码质量治理层面的维护。

两者都指向项目在功能开发间歇期对**代码库健康度**和**工程规范**的持续治理，与 LightX2V 作为轻量级视频生成模型推理框架追求高效、简洁的整体方向一致。

---

## 3. 对项目的影响和潜在影响

- **积极影响**：
  - 测试目录更加干净，减少维护负担，降低 CI 运行成本。
  - benchmark/runtime 文档同步更新，使贡献者获得更准确的参考。
  - Skills 更新有助于引导 AI 辅助开发产出更高质量代码。
- **潜在风险**：
  - 删除 benchmark 测试若涉及关键性能回归检测，需确认是否有替代机制（如 #1656 已在其他位置覆盖）。
  - 对下游依赖测试文件的用户需注意兼容性。

---

## 4. 值得关注的技术点

1. **PR 链式跟进（#1656 → #1833）**：体现了项目采用分阶段清理策略，大范围重构先落地再逐步清理遗留，值得借鉴。
2. **AI 代码质量治理（remove-ai-code-smell）**：项目在主动管理 AI 生成代码的代码异味问题，这在 AI 辅助开发日益普遍的当下具有前瞻性。
3. **benchmark 指南与代码分离**：文档与测试代码的同步更新策略，说明项目重视文档的准确性，避免"代码改了文档没改"的漂移问题。

---

## 5. 基于项目背景的发展影响

LightX2V 是一个面向轻量级视频生成模型（X2V，即 text/image-to-video）的推理与微调框架，目标是提供高效、易用的视频生成解决方案。从 README 来看，项目已有完善的文档站（中英文）、Docker 支持和 Apache 2.0 许可证，正处于活跃的社区协作阶段。

昨日提交反映了项目在**功能快速迭代（如近期大量模型支持与性能优化 PR）之后进入一个短暂的"维护窗口"**：清理冗余代码、更新开发规范、完善文档。这种节奏有助于项目保持长期可维护性，为下一波功能开发（如新模型接入）打好基础。特别是 `support-new-model` skill 的更新，直接服务于项目持续扩展模型支持矩阵的核心方向，说明团队在优化贡献者体验上投入了持续关注。

## 详细提交记录

### [24e07f3](https://github.com/ModelTC/LightX2V/commit/24e07f3be5f20ee4a5a37c339f1a9301b019e6ad)

- **作者**: STwangyingrui
- **时间**: 2026-12-17T12:32:52Z
- **提交信息**: Remove benchmark and profiling tests (#1833)

This PR follows up on #1656 by removing the related test files and
updating the benchmark and runtime guides.

### [24a43f6](https://github.com/ModelTC/LightX2V/commit/24a43f65064e519fe715f4630c5ed06fa6618f77)

- **作者**: Musisoul
- **时间**: 2026-12-17T09:31:07Z
- **提交信息**: Skills: update `support-new-model` and `remove-ai-code-smell` (#1827)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-18
**监控日期**: 2026-12-17
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35125
- **最后更新**: 2026-12-18T01:04:37Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 3
- **主要提交者**: YiYi Xu, Sayak Paul, Wang, Yi

## AI分析总结

# huggingface/diffusers 昨日提交分析（4 个提交）

## 1. 主要更新类型
- **CI/自动化维护**（2 个）：issue labeler 升级与失败告警
- **测试修复**（1 个）：示例测试的源码导入路径修正
- **文档/开发者指南**（1 个）：新增非 CUDA 设备处理指引

## 2. 关键变更点及与项目方向的关系
- **Issue Labeler 大幅重构**（#15446）：引入优先级标签（user-facing 分级、regression）、新增类型标签（performance、documentation、training、feedback、tensor-parallel），并接入 LLM 自动分类（默认模型改为 moonshotai/Kimi-K3.1-Pro），要求 bug 必须展示真实问题、需真实复现场景（needs-real-example）。这与 diffusers 作为高活跃开源库、需要高效管理海量 issue 的治理需求直接相关。
- **CI 健壮性**（#15658）：labeler 失败时显式报错而非静默通过，保证标签体系可靠性。
- **测试可靠性**（#15644）：修正示例测试从当前 checkout 导入时的源码路径，避免测试在本地/CI 环境不一致。
- **开发者技能文档**（#15626）：补充 CUDA 之外设备（如 MPS、XPU、ROCm）的处理规范，呼应社区日益多元的硬件生态。

## 3. 对项目的影响和潜在意义
- 提升 issue 分诊效率和质量，减少维护者人工筛选成本，同时通过更严格的 bug 报告规则改善 issue 整体质量。
- 测试路径修复降低假阴性/假阳性，增强 CI 可信度。
- 设备处理指南有助于降低新贡献者的上手门槛，促进跨硬件平台的贡献。

## 4. 值得关注的技术点
- Labeler 引入 **LLM 驱动的自动标签**，并把"报告者公开信息"纳入 prompt——体现 AI 辅助开源治理的实践，也带来模型依赖与提示词维护成本。
- 标签体系设计的迭代细节（如单一 user-facing 标签、类型互斥清理）展示了成熟的分类学设计思路。
- 非 CUDA 设备指引写入 skills 文档体系，说明项目开始将硬件适配经验制度化。

## 5. 结合项目背景对发展方向的影响
diffusers 是 HuggingFace 的核心扩散模型库，README 体现其 Apache 2.0 开源、社区驱动的定位。本批提交不含模型功能，全部属于**基础设施与治理升级**：通过自动化标签、严格 issue 模板、可靠 CI 和设备文档，为后续大量功能开发（尤其是新 pipeline、tensor-parallel 等已预设标签的方向）铺平协作道路。这种"先修路、再跑车"的投入表明项目正处于**规模化协作治理**阶段，长期将缩短 issue 响应周期、加速新模型管线的合入流程。

## 详细提交记录

### [ef7ba9b](https://github.com/huggingface/diffusers/commit/ef7ba9b21e62e9d6febe970c1c2f59be0c8f3098)

- **作者**: YiYi Xu
- **时间**: 2026-12-17T19:00:02Z
- **提交信息**: [CI] Raise when the issue labeler fails (#15658)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [40992e4](https://github.com/huggingface/diffusers/commit/40992e4044186e292c46c3e4a4c9350d51e1b99e)

- **作者**: Wang, Yi
- **时间**: 2026-12-17T04:08:44Z
- **提交信息**: Correct the source path used by example tests when importing from thi… (#15644)

Correct the source path used by example tests when importing from this checkout

Signed-off-by: Wang, Yi A <yi.a.wang@intel.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [e42558d](https://github.com/huggingface/diffusers/commit/e42558d2eaa6d73bcded421f2ee86fa5c1376893)

- **作者**: Sayak Paul
- **时间**: 2026-12-17T03:05:35Z
- **提交信息**: [skill]: add guidance on how to handle devices beyond cuda. (#15626)

* add guidance on how to handle devices beyond cuda.

* simplify

* clean up.

* further simplify

* remove duplicated keyword.

* Apply suggestion from @yiyixuxu

Co-authored-by: YiYi Xu <yixu310@gmail.com>

* switch to gotchas.

---------

Co-authored-by: YiYi Xu <yixu310@gmail.com>

### [3d0ba2c](https://github.com/huggingface/diffusers/commit/3d0ba2c3b846098b4354ff4991abf1cdf0a7fae1)

- **作者**: YiYi Xu
- **时间**: 2026-12-17T00:37:23Z
- **提交信息**: update issue labeler (#15446)

* Add priority and more type labels to the issue labeler

- New types: performance, documentation, training, question. An issue can also get no type.
- Bugs get one of three priority labels, user-facing: official-example / common / less-common,
  and regression when the issue shows it used to work.
- needs-real-example when a bug claims real use but only shows a made-up reproduction.
- The prompt now includes public information about the reporter.
- Default model is now moonshotai/Kimi-K3.1-Pro.

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Simplify the real checkpoint definition and the common label

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Tighten the real example rules and simplify the less-common definition

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Skip priority labels on training and documentation issues

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Add feedback and tensor-parallel labels, clarify bug vs feature request

- New `feedback` type and `tensor-parallel` feature label.
- A bug report has to show a problem. A checkpoint or LoRA format that
  is not supported yet is a feature request.
- The feature request and feedback templates apply their labels.
- The technical question link in the contribution guide opens a blank
  issue.

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Use the existing torch.compile and New pipeline/model labels

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Only add New pipeline/model to feature requests for models we don't have

Also point the new model template at the existing label.

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Remove other type labels when the labeler picks a type

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Leave New pipeline/model to the issue template

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Use a single user-facing label

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Keep the new model template label, the GitHub label gets renamed

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Use a single parallelism label

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-18
**监控日期**: 2026-12-17
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39955
- **最后更新**: 2026-12-18T01:16:33Z

## 提交统计

- **昨日提交总数**: 89
- **提交者数量**: 50
- **主要提交者**: Xinyi Song, yingtongni-svg, YAMY

## AI分析总结

# sgl-project/sglang 昨日提交综合分析（共 89 条）

## 一、主要更新类型

- **性能优化占比最高**：投机采样（dspark/DSpark、MTP、NGRAM、DSpine）、MoE 与注意力内核、AMD FP8 GEMM/DFlash、FLA 内核原地复用、语法规则缓存等均有涉及。
- **功能新增**：新模型支持（DeepSeek-V4.1、kimi-k3、qwen4-exp）、新硬件后端（NVIDIA SM103/SM107、NPU、Intel XPU/BMG、MUSA）、扩散模型自动驻留与多模态管线、live update 权重热更新、web 搜索后端、sgl-router 图片预取。
- **Bug 修复**：PD 分离、Mamba 缓存、量化（Marlin MoE scales 置换）、XPU 图与回滚、Mooncake 传输队列、多模态处理器、符号形状安全等约 27 条。
- **CI/文档/重构**：CI 分片从 H100 迁移到 5090、慢速测试下线、auto-bisect、内核测试夹具共享、Intel BMG cookbook 批量补全与润色。

## 二、关键变更与项目方向

SGLang 核心目标是"大模型与多模态模型的高速推理"，本日提交沿三条主线推进：

1. **极限性能**：DP-TP 组切分 top-p 采样、spec relay 融合、非阻塞 PD decode 预分配、MegaMoE 对称缓冲共享、GDN/KDA chunk forward 原地复用，直接服务低延迟目标。
2. **硬件广度**：NVIDIA 新架构（SM103a TMA、SM107 W4A4 MXFP4）、NPU 图捕获与投机解码、Intel BMG 配置落地、AMD muse-spark 优化、MUSA musa52 发布，体现跨厂商适配战略；但 XPU 图支持先引入后回滚，显示部分后端仍不稳定。
3. **生产就绪度**：live update 与 load_diff 系列为**不中断服务的权重热更新**奠基；PD 分离围绕 Mooncake 房间队列分片、固定传输队列、copy stream 回传进行调优；artifact 加载限制、shell-less 模型拷贝、FlashInfer 源锁定与 vendored FA4 CuTe 冻结副本强化供应链与可复现性。

扩散模型（auto-residency、HostPin 台账、pi05 动作图重捕获）与多模态共享内存传输的系统性建设，表明生成式模型正获得一等公民地位。

## 三、影响与潜在意义

- 性能类提交将提升 MoE 与投机采样场景吞吐，DeepSeek 系与 dspark/DSpine 路径受益明显。
- 内存缓存、传输队列、pluggable 图池借用等机制降低长上下文与多模态资源开销，支撑更大并发；pref indexer 降峰值内存、滑窗 KV 草稿跳过、Mamba 状态驱逐体现精细内存控制。
- sgl-router 图片预取改善前端路由端到端延迟。
- CI 重排与文档扩充加快迭代、降低成本，有利于新硬件用户上手，扩大社区采用面。

## 四、值得关注的技术点

- **并行与量化边界**：Marlin MoE w13_scales 置换修复、FlashInfer MegaMoE 在 EP 子组上的启动自整定，均为易错区域。
- **图捕获与架构可插拔**：DSpine 投机解码与 pluggable 图池后端利于扩展；rust-server 家族一致性准入涉及前后端协作边界。
- **AI 辅助开发规模化**：多条提交由 Claude、Devin、Codex、Copilot 等 AI 代理署名，反映开发流程已发生结构性变化。

## 五、整体影响

结合 README 定位，本日提交显示 SGLang 已进入成熟维护期，重心从"能跑"转向"跑得快、跑得稳、易部署"，同时在极限性能、硬件广度、生产就绪度三线并进。多硬件后端的回滚事件提醒社区需在功能扩张与稳定性间保持平衡。这些投入将巩固其作为主流 LLM 推理框架的竞争力，并吸引更多硬件厂商与企业用户参与生态建设。

## 详细提交记录

### [d743c27](https://github.com/sgl-project/sglang/commit/d743c277c5881bbf42ab0de6746c2220383006d1)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-17T23:51:51Z
- **提交信息**: [CI] base-b: Move slow Nemotron and CUDA graph persistence e2e off the per-commit H100 lane (#59125)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [fb3a08d](https://github.com/sgl-project/sglang/commit/fb3a08d72dc434c2b54a1871b8e138ecd8234fb9)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-17T23:41:03Z
- **提交信息**: [CI] Move 61 kernel correctness tests to the 5090 shards (#59158)

Keep nightly H100 coverage for the SM90-specific Vidu S3 MoE configurations and default new kernel correctness tests to 1-gpu-small.

### [6bce344](https://github.com/sgl-project/sglang/commit/6bce3445d80d9a0c62dfa9b6d6feb4bbcbd2c363)

- **作者**: nvsamlu
- **时间**: 2026-12-17T23:30:57Z
- **提交信息**: [Perf] dspark: Split dense top-p accept sampling across the DP-TP group (#56010)

Co-authored-by: Tri Dao <daominhtri0503@gmail.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [6db9b29](https://github.com/sgl-project/sglang/commit/6db9b2958649105a4c38e42e5a7c31aeeba2bc44)

- **作者**: Richard Wang
- **时间**: 2026-12-17T23:06:24Z
- **提交信息**: [Doc] cookbook: Deprecate legacy pickers, polish HIG layout, and clean website copy (#58989)

### [1a3237f](https://github.com/sgl-project/sglang/commit/1a3237f91cb4dc38d60da347a01b1be81d353960)

- **作者**: WenhaoZhang
- **时间**: 2026-12-17T22:56:32Z
- **提交信息**: [CI] prefetch: fetch only the Vidu S3 Mini files (#57574)

Limit Vidu S3 downloads to Mini assets and fetch only the required Wan video VAE.

### [8002ece](https://github.com/sgl-project/sglang/commit/8002eceb81d3dde4f176c65f36c54662623cf164)

- **作者**: Jianliang Qi
- **时间**: 2026-12-17T22:32:49Z
- **提交信息**: [Fix] disaggregation: Pin a retract rebootstrap to the prefill DP rank the receiver is bound to (#40731)

Signed-off-by: Jianliang Qi <jianliang5669@gmail.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Opus 5 <noreply@anthropic.com>

### [e696b2a](https://github.com/sgl-project/sglang/commit/e696b2a196b517e15e3eebf140370ea4e4c92d2e)

- **作者**: em-dreyer
- **时间**: 2026-12-17T21:46:59Z
- **提交信息**: [CI] disaggregation: Skip FlashInfer autotuning in the GB300 PD accuracy test (#58899)

### [e982364](https://github.com/sgl-project/sglang/commit/e9823646fedbd54eb0ced2d66097870f364fb26e)

- **作者**: Mick
- **时间**: 2026-12-17T21:40:34Z
- **提交信息**: [Doc] diffusion: Document LTX and JoyEcho frame rounding (#59137)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [25f3a2c](https://github.com/sgl-project/sglang/commit/25f3a2c048b130985f2c90342fcb4c61f66a224f)

- **作者**: Meng, Hengyu
- **时间**: 2026-12-17T19:57:01Z
- **提交信息**: [Doc] cookbook: Recommend --enable-strict-thinking for Qwen3.8-Flash-Next coding agents (#58138)

Signed-off-by: Meng, Hengyu <hengyu.meng@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0c2092a](https://github.com/sgl-project/sglang/commit/0c2092ac1286662046f096dd4bbbdc00ca9d66c2)

- **作者**: Mick
- **时间**: 2026-12-17T19:22:16Z
- **提交信息**: [Doc] diffusion: Explain Pi0.5 real-time chunking requests (#59136)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [bd0c28e](https://github.com/sgl-project/sglang/commit/bd0c28e1c4b79e5e45f2fb747be06c9be17840c8)

- **作者**: ashwini rathi
- **时间**: 2026-12-17T18:41:06Z
- **提交信息**: [Fix] kernels: Register the SM103 mHC Sinkhorn kernel with register_op (#59131)

Use the current registration API to restore layernorm imports while preserving the SM103-only capability and JIT target.

### [4b09ed9](https://github.com/sgl-project/sglang/commit/4b09ed91aef26ea5dc3fea9e612c94c2a55e3f52)

- **作者**: Lee Nau
- **时间**: 2026-12-17T17:43:06Z
- **提交信息**: [Fix] ci: Lock FlashInfer stable-source setup and repair it in place (#58493)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [80dfd04](https://github.com/sgl-project/sglang/commit/80dfd04e14665431cf41f11d778c295d18681d44)

- **作者**: Yuhao Yang
- **时间**: 2026-12-17T16:29:12Z
- **提交信息**: [Fix] Step5: preserve ring tags on rollback, validate MTP flags, and trim CI tests (#58908)

### [0353a66](https://github.com/sgl-project/sglang/commit/0353a669f65f62d5d4373d0130c4037f936da4f8)

- **作者**: Devashish Lal
- **时间**: 2026-12-17T12:35:09Z
- **提交信息**: [Feat] megakernel: Register providers by device target (#53199)

### [54b9ddc](https://github.com/sgl-project/sglang/commit/54b9ddcb6939a1f59f2a6655109dd78f9404c3ad)

- **作者**: Kaixi
- **时间**: 2026-12-17T12:24:50Z
- **提交信息**: [Perf] disaggregation: Add opt-in flag for non-blocking PD decode prealloc and admit (#56023)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [66a9902](https://github.com/sgl-project/sglang/commit/66a9902885e51263d359e73574466b0354c4f75b)

- **作者**: Weiliang Liu
- **时间**: 2026-12-17T12:22:55Z
- **提交信息**: [Perf] dspark: Write verify ids in place and fuse spec relay gather (#50049)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>

### [3473860](https://github.com/sgl-project/sglang/commit/34738607505518c4abfd8e7357eaf07b3b1ac3f2)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-17T12:20:59Z
- **提交信息**: [Fix] deepseek-v4.1: Reduce peak memory in the Torch prefill indexer (#56180)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [60badab](https://github.com/sgl-project/sglang/commit/60badab8946805e0da4a13afdc31c1e3e0d7ce3f)

- **作者**: shyeh25
- **时间**: 2026-12-17T12:20:09Z
- **提交信息**: [Perf] [NVIDIA] muse-spark: Share one MegaMoE symmetric buffer across expert precisions (#58264)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [98a8e00](https://github.com/sgl-project/sglang/commit/98a8e00ddac445a26867a2c12af578b5ef8a00e7)

- **作者**: nvsamlu
- **时间**: 2026-12-17T12:19:07Z
- **提交信息**: [Fix] [NVIDIA] kimi-k3: Pick the MoE top-k format from the layer's resolved runner (#58620)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [2c726ba](https://github.com/sgl-project/sglang/commit/2c726ba041d1af209decdca98f8c913a3320e9f2)

- **作者**: Rumit Desai
- **时间**: 2026-12-17T12:09:25Z
- **提交信息**: [Fix] fla: Make KDA kernel launch decisions symbolic-shape safe (#53635)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [67f95ee](https://github.com/sgl-project/sglang/commit/67f95eeeb5bb0cfcafa0ebdad1a919a46277a717)

- **作者**: Weiliang Liu
- **时间**: 2026-12-17T12:01:17Z
- **提交信息**: [Perf] [NVIDIA] mhc: Add SM103a TMA HC-mix and Sinkhorn decode kernel (#56577)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>

### [a679a47](https://github.com/sgl-project/sglang/commit/a679a47f517f50257dc0ddd24c4c144932870014)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-17T11:32:23Z
- **提交信息**: [Feat] model/ergo: Add FlashInfer MXFP4 non-gated ReLU2 MoE runner (#54789)

Co-authored-by: Jhao-Ting Chen <jhaotingc@nvidia.com>

### [6232ffe](https://github.com/sgl-project/sglang/commit/6232ffec496bb751cfd701987af58eca84d80210)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-17T11:32:18Z
- **提交信息**: [Perf] model/ergo: Add fused kernels, sequence-parallel prefill, and token caching (#54808)

Co-authored-by: Liqiang Lu <liqiangl@nvidia.com>

### [6883d8d](https://github.com/sgl-project/sglang/commit/6883d8d09e99cd3b56bde9e7adce543c111c6318)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-17T11:15:11Z
- **提交信息**: [Feat] model/ergo: Add FlashInfer Prims-TS MoE backend (#54806)

Co-authored-by: Liqiang Lu <liqiangl@nvidia.com>

### [5b979b0](https://github.com/sgl-project/sglang/commit/5b979b0014383ac87d91739146a2f30e385f5ab3)

- **作者**: lijiayu0627
- **时间**: 2026-12-17T11:15:07Z
- **提交信息**: [Fix] mem_cache: Avoid evicting the nearest Mamba state above a stateless fork (#55741)

Co-authored-by: Shuwen Wang <47200617+alphabetc1@users.noreply.github.com>

### [9ce4db9](https://github.com/sgl-project/sglang/commit/9ce4db9c2200319a0c1c2c892837b85ede3015fd)

- **作者**: Rio
- **时间**: 2026-12-17T11:11:13Z
- **提交信息**: [Feat] [NPU] deepseek-v4.1: Capture low-ratio sources and attention in the prefill graph (#52427)

Co-authored-by: kyrotiko <yy417168602@gmail.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>
Co-authored-by: lilDss <115407039+lilDss@users.noreply.github.com>

### [ddf6a1f](https://github.com/sgl-project/sglang/commit/ddf6a1f95a8c6299c6bd7d782f75db7c06c81c01)

- **作者**: Devashish Lal
- **时间**: 2026-12-17T11:09:14Z
- **提交信息**: [Fix] numa: Use resolved NUMA placement when binding workers (#58011)

### [25b082e](https://github.com/sgl-project/sglang/commit/25b082e7f3c5adc9f7894771bbbb18bc983a734c)

- **作者**: Devashish Lal
- **时间**: 2026-12-17T11:08:31Z
- **提交信息**: [Feat] disaggregation: Allow the fake backend for prefill benchmarks (#58015)

### [eee7a35](https://github.com/sgl-project/sglang/commit/eee7a35d0e32ec80ef8a22a9020766de68ea8155)

- **作者**: ashwini rathi
- **时间**: 2026-12-17T10:58:49Z
- **提交信息**: [Fix] multimodal: Build a PixtralProcessor for bare-tekken Mistral3 checkpoints (#58617)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a204f39](https://github.com/sgl-project/sglang/commit/a204f3925263d6e312a456c6ce447835f1d1da44)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-17T10:57:48Z
- **提交信息**: [CI] permissions: Let the vendored FA4 maintainer start CI on his own PRs (#59082)

Co-authored-by: Claude Opus 5 <noreply@anthropic.com>

### [a970386](https://github.com/sgl-project/sglang/commit/a970386c2129924de3e323fd5009564c80199ebc)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-17T10:01:40Z
- **提交信息**: [Perf] openai: Cache ebnf and full_assistant_ebnf tool-call constraints (#58976)

### [a79c000](https://github.com/sgl-project/sglang/commit/a79c000d40c31e03dc9ce0a0616e003cf50fdb88)

- **作者**: yzshi
- **时间**: 2026-12-17T09:24:21Z
- **提交信息**: [CI] [PPU] ppu: Slim PPU CI scripts, add auto-run unit tests, and add Qwen3-30B-A3B MoE nightly workflow (#56110)

Signed-off-by: Yunzshi310 <shiyunzhi.syz@alibaba-inc.com>

### [f1a2373](https://github.com/sgl-project/sglang/commit/f1a2373b3a066e4d736ad722a40e8985fd0eb2fe)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-17T09:24:03Z
- **提交信息**: [Refactor] kernels: Share MoE and GroupNorm dispatch and EAGLE test fixtures (#58950)

Share the MoE fill and GroupNorm SiLU launch paths while preserving kernel selection and fallback behavior. Reuse EAGLE draft and draft-extend fixtures, kernel test setup, and runtime unit test expectations.

### [858cb7b](https://github.com/sgl-project/sglang/commit/858cb7bfea0518eb165388e08c3d0d59ae58fc8e)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-17T09:13:31Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches with InferenceX main and 11 open PRs (#59000)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [f2b45e5](https://github.com/sgl-project/sglang/commit/f2b45e51cf413321d498f14301a479941dbb7fa6)

- **作者**: colman08
- **时间**: 2026-12-17T09:02:55Z
- **提交信息**: [Fix] quantization: pass hidden_size as size_k when permuting Marlin MoE w13_scales (#56119)

Co-authored-by: colman08 <365821916+colman08@users.noreply.github.com>

### [a17d751](https://github.com/sgl-project/sglang/commit/a17d751d3d1a104852e75f849ce2d2abe8009a26)

- **作者**: Zhangheng
- **时间**: 2026-12-17T08:41:29Z
- **提交信息**: [Chore] live_update: Add code owners (#59062)

### [e19ee9e](https://github.com/sgl-project/sglang/commit/e19ee9e396b982b08e3af71beacec009149c5ffb)

- **作者**: Brian
- **时间**: 2026-12-17T08:26:21Z
- **提交信息**: [Feat] search: Add Epochal native web search backend (#57385)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [171432a](https://github.com/sgl-project/sglang/commit/171432a5fd02c4d86cf3b106b92813b962093522)

- **作者**: Ziang Li
- **时间**: 2026-12-17T08:13:35Z
- **提交信息**: [Fix] moe: allow FlashInfer MegaMoE startup autotuning on EP subgroups (#58584)

### [8ea3f82](https://github.com/sgl-project/sglang/commit/8ea3f82a2057e231b1076f3098cfc41b16a7cea6)

- **作者**: zanes-ops
- **时间**: 2026-12-17T08:13:17Z
- **提交信息**: [Feat] weight_cache: Implement load_diff: record_construction, export, check_install, install (#51729)

Signed-off-by: Zane <zanes@nvidia.com>
Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>

### [b5a6245](https://github.com/sgl-project/sglang/commit/b5a62454c03257e880a61107b6ae2df280e4cc89)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-17T08:08:15Z
- **提交信息**: [Fix] deepseek-v4: Match fused compressor slots to live prefill rows (#58525)

### [b60f981](https://github.com/sgl-project/sglang/commit/b60f9810e6b70aa75ec787834c48ef9765c9e9ae)

- **作者**: Shunkangz
- **时间**: 2026-12-17T08:07:54Z
- **提交信息**: [Feat] Live_update: Live update interface (#56515)

Co-authored-by: Zane <zanes@nvidia.com>
Co-authored-by: hzh0425 <hzh0425@apache.org>

### [c2a1e44](https://github.com/sgl-project/sglang/commit/c2a1e441bd1d922780df75fd6cdefcaab8667961)

- **作者**: Lee Nau
- **时间**: 2026-12-17T07:25:52Z
- **提交信息**: [Feat] flashinfer-autotune: Tune into a fresh managed v2 store when cache reuse is off (#58596)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1cc74d2](https://github.com/sgl-project/sglang/commit/1cc74d239a5b714e93e87452e517a93692cc0f07)

- **作者**: em-dreyer
- **时间**: 2026-12-17T07:10:53Z
- **提交信息**: [Fix] dflash: Skip aux graph capture for drafts that write sliding-window KV (#57432)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Oasis-Git <ayw.sirius19@gmail.com>

### [29e9bbc](https://github.com/sgl-project/sglang/commit/29e9bbcd116e6de86a556c15be3d9838c875cc10)

- **作者**: Mick
- **时间**: 2026-12-17T07:08:15Z
- **提交信息**: [Fix] tools: Restrict artifact loading and copy model files without a shell (#58583)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [c7c5f21](https://github.com/sgl-project/sglang/commit/c7c5f214ae039c762a9b3217ba63f2d27abaef25)

- **作者**: magicYang1573
- **时间**: 2026-12-17T06:32:47Z
- **提交信息**: [Feat] qwen4-exp: Add local and auto/manual remote Engram storage (#47673)

Signed-off-by: MagicYang1573 <1328657938@qq.com>
Co-authored-by: Teng Ma <stmatengss@gmail.com>
Co-authored-by: Tingwei Huang <huangtingwei9988@gmail.com>

### [c0143da](https://github.com/sgl-project/sglang/commit/c0143da24eeb3e9deb22359a6a6dec5fb8830fae)

- **作者**: AndyLi429
- **时间**: 2026-12-17T06:19:37Z
- **提交信息**: [Perf] [NPU] attention: Capture DeepSeek V4.1 DSpark verify metadata in NPUGraph (#54913)

Co-authored-by: AndyLi429 <AndyLi429@noreply.gitcode.com>

### [1f63236](https://github.com/sgl-project/sglang/commit/1f632366e41e6e52867a07c58094ea5fd1b1b174)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-17T05:58:42Z
- **提交信息**: [Perf] glm47: Reduce full-assistant grammar overhead via batched masks, thinking fast path, and shared metadata (#40970)

### [71e96a1](https://github.com/sgl-project/sglang/commit/71e96a1e95ea32b42bdd5be8454b53e0bb36e32a)

- **作者**: team-ai-agent
- **时间**: 2026-12-17T05:58:19Z
- **提交信息**: [Doc] [Intel] cookbook: add validated BMG recipes for Llama-3.1-70B and Llama-3.3-70B (#56774)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [e07822b](https://github.com/sgl-project/sglang/commit/e07822be55ab0b943fbfac02d950b4c075eacf80)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-17T05:58:05Z
- **提交信息**: [Perf] openai: Cache the serialized tool-call constraint across requests (#47018)

### [c896a8d](https://github.com/sgl-project/sglang/commit/c896a8d2bbfe1b1faeaab17d2d06419cc6c7b0ad)

- **作者**: team-ai-agent
- **时间**: 2026-12-17T05:56:21Z
- **提交信息**: [Doc] [Intel] cookbook: Add Intel Arc B-Series (BMG) configs for EmbeddingGemma, ERNIE-4.5, GLM, GPT-OSS, Laguna-XS.2, and LLaDA-2.1 (#56775)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [7da6487](https://github.com/sgl-project/sglang/commit/7da648775cf27eb627d77bf0b242f6f42e2277ba)

- **作者**: team-ai-agent
- **时间**: 2026-12-17T05:54:45Z
- **提交信息**: [Doc] [Intel] cookbook: Add Intel Arc B-Series (BMG) configs for LiquidAI LFM2.5 and LFM3 (#56776)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [0b364f0](https://github.com/sgl-project/sglang/commit/0b364f07b9ef3ca2ff0ef71d49016967d4f3bc01)

- **作者**: team-ai-agent
- **时间**: 2026-12-17T05:53:40Z
- **提交信息**: [Doc] [Intel] cookbook: Add Intel Arc B-Series (BMG) configs for IFM Jais-3, K2-Horizon, and IBM Granite-4.2 (#56777)

### [85f1256](https://github.com/sgl-project/sglang/commit/85f125655b1504c01039295691f8a5a4b2427e8c)

- **作者**: team-ai-agent
- **时间**: 2026-12-17T05:51:42Z
- **提交信息**: [Doc] [Intel] cookbook: Add Intel Arc B-Series (BMG) configs for Ornith-1.0/1.5, Laguna-XS-2.1, and Ling-3.0-Tiny (#56778)

### [938c8c7](https://github.com/sgl-project/sglang/commit/938c8c7cf6e905bcfee6ffc59eede3188ebd577d)

- **作者**: team-ai-agent
- **时间**: 2026-12-17T05:48:38Z
- **提交信息**: [Doc] [Intel] cookbook: Add Intel Arc B-Series (BMG) configs for Qwen3.8-27B, Wan-Animate-2, and Qwen-Image-2.1 (#56779)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [86f61c2](https://github.com/sgl-project/sglang/commit/86f61c25f7530ebba53485e41e0e86576fe319db)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-17T05:47:44Z
- **提交信息**: [Feat] lora: Support DeepSeek-V4.1 attention, compressor and MoE adapters (#58356)

Signed-off-by: Yanbin Jiang <jybsuper@gmail.com>

### [df2cb34](https://github.com/sgl-project/sglang/commit/df2cb34f8bc0b592a9ebd26cdaade00635281764)

- **作者**: ashwini rathi
- **时间**: 2026-12-17T05:45:30Z
- **提交信息**: [CI] [XPU] nightly: Overlay gsm8k_utils and cap EAGLE3 parity graph batch size (#58746)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [da2cf40](https://github.com/sgl-project/sglang/commit/da2cf401131d3aa8a0aa7040a351944b901cb1d0)

- **作者**: ashwini rathi
- **时间**: 2026-12-17T05:33:40Z
- **提交信息**: [Fix] [Intel] mla: Use the bf16 upcast bmm for fp8 w_kc/w_vc on XPU (#58615)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [fd8c58b](https://github.com/sgl-project/sglang/commit/fd8c58b44defdded3b9238fc13e06c73f59dbdd4)

- **作者**: Trevor Morris
- **时间**: 2026-12-17T05:25:44Z
- **提交信息**: [Perf] [NVIDIA] flashinfer_megamoe: FlashInfer SM107 MegaMoE for W4A4 MXFP4, and decoder SWA bounded replay under DP attention (#51629)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [f9a30d6](https://github.com/sgl-project/sglang/commit/f9a30d615561d3471e2cd4f1a43de3cdd1f64f61)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-17T04:37:39Z
- **提交信息**: [Refactor] kernels: Share Gemma and RoPE launch logic and linear attention test fixtures (#58922)

### [65606f8](https://github.com/sgl-project/sglang/commit/65606f89b51628854851dd5024c1f77d3d6f1cc0)

- **作者**: McZyWu
- **时间**: 2026-12-17T04:33:05Z
- **提交信息**: [Feat] [NPU] speculative: support NGRAM decoding for MHA and MLA (#43996)

### [6fc4c14](https://github.com/sgl-project/sglang/commit/6fc4c14fa80c9fcbf122b6b197623ff987f6b861)

- **作者**: Ma Mingfei
- **时间**: 2026-12-17T04:22:28Z
- **提交信息**: Revert "[Fix] [XPU] graph: Complete prefill full/breakable graph and context-aware decode graph support on XPU" (#58937)

### [76115e5](https://github.com/sgl-project/sglang/commit/76115e58bc1e0309133714fce838d078b4d93f0d)

- **作者**: yingtongni-svg
- **时间**: 2026-12-17T03:09:18Z
- **提交信息**: [Fix] release: Update stale install pins when the primary page is current (#58462)

Co-authored-by: cherry2823 <xqy18062407445@163.com>

### [63d41ee](https://github.com/sgl-project/sglang/commit/63d41ee90d97af0ab2cfd097470a931520fb13de)

- **作者**: Mick
- **时间**: 2026-12-17T03:09:03Z
- **提交信息**: [Feat] diffusion: Add the auto-residency ServerArgs overlay and a shared HostPin ledger (#58172)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7c874b9](https://github.com/sgl-project/sglang/commit/7c874b96f89c0ec545ec77c49cdd9ddd92cb27c6)

- **作者**: Mick
- **时间**: 2026-12-17T03:08:37Z
- **提交信息**: [Fix] diffusion: Restore layerwise offload when disabling it fails (#58540)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [db71494](https://github.com/sgl-project/sglang/commit/db71494f83c72a221256c410c5bc72f392398b67)

- **作者**: kx
- **时间**: 2026-12-17T03:05:09Z
- **提交信息**: [Feat] speculative: Add DSpine speculative decoding (#47359)

Signed-off-by: HF-001 <1670186653@qq.com>
Co-authored-by: Qiaolin-Yu <liin1211@outlook.com>

### [a4e165d](https://github.com/sgl-project/sglang/commit/a4e165d2c5d81ec5e96bfb2289c0c4c2f65b00b2)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-17T02:53:51Z
- **提交信息**: [Refactor] kernels: Simplify DSA and MoE dispatch and share test fixtures (#58813)

### [bf1fb90](https://github.com/sgl-project/sglang/commit/bf1fb90eabff758f44430c4a1fa134b5f72181cb)

- **作者**: Bojiang Li
- **时间**: 2026-12-17T02:35:02Z
- **提交信息**: [Fix] linker: Exclude async lookup misses from failed prefetch reads (#58558)

Signed-off-by: bojiang-li <327132355+bojiang-li@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: alphabetc1 <2508695655@qq.com>

### [b62785d](https://github.com/sgl-project/sglang/commit/b62785da7eb8e513fe592bed48aacad1e78a1e3f)

- **作者**: MingxuZh
- **时间**: 2026-12-17T02:27:21Z
- **提交信息**: [CI] [Intel] xeon: Load cached models offline while keeping datasets online (#58575)

### [edd8608](https://github.com/sgl-project/sglang/commit/edd8608592239172c2ad27964810115df625a4d1)

- **作者**: CrazyCoder
- **时间**: 2026-12-17T02:26:44Z
- **提交信息**: [Perf] fla: Reuse u in-place for v_new and free intermediates early in GDN/KDA chunk forward (#56758)

Co-authored-by: Chunan Zeng <zcnrex@gmail.com>

### [de46520](https://github.com/sgl-project/sglang/commit/de465201a1899f6663e464f50e40c5219e08c167)

- **作者**: Ying_Zhou
- **时间**: 2026-12-17T02:25:45Z
- **提交信息**: [CI] [MUSA] release-whl-kernel: Support musa52 release and stack checks (#51735)

Co-authored-by: R0CKSTAR <yeahdongcn@gmail.com>
Co-authored-by: yingzhou-bjtu <yingzhou-bjtu@users.noreply.github.com>

### [25c7701](https://github.com/sgl-project/sglang/commit/25c770105f463506178e2cb9a0eb108ccdaf02bb)

- **作者**: ashwini rathi
- **时间**: 2026-12-17T02:09:49Z
- **提交信息**: [Fix] diffusion/registry: Infer video task type for diffusers fallback pipelines (#55808)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [a83eb69](https://github.com/sgl-project/sglang/commit/a83eb69387892454e0b65f1299ef6190ef31c181)

- **作者**: ashwini rathi
- **时间**: 2026-12-17T02:08:14Z
- **提交信息**: [CI] auto-bisect: Find culprit commits from the last pass and stop blaming infra failures (#55786)

### [0f859c1](https://github.com/sgl-project/sglang/commit/0f859c1cbf131287ad70959c4d7c4a699f6aa774)

- **作者**: Johnson
- **时间**: 2026-12-17T02:07:34Z
- **提交信息**: [Feat] fa4: Add a frozen copy of the vendored FA4 CuTe directory and wrapper (#58526)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>

### [59ae48e](https://github.com/sgl-project/sglang/commit/59ae48e71876cef5ca42d2844e6ab014585c4ce0)

- **作者**: Mick
- **时间**: 2026-12-17T01:53:21Z
- **提交信息**: [Perf] diffusion/pi05: Keep 16 action graphs and recapture instead of running eager (#53796)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e4a35e8](https://github.com/sgl-project/sglang/commit/e4a35e804a0658819ae6cde87bd6bf9a242ae84c)

- **作者**: Richard Wang
- **时间**: 2026-12-17T01:45:40Z
- **提交信息**: [Doc] cookbook: Polish configurators, HIG craft, and interactive states (#58875)

### [d142cfc](https://github.com/sgl-project/sglang/commit/d142cfc704e03aca4f9cb5712f1e60d5fb1eb7af)

- **作者**: Cao E
- **时间**: 2026-12-17T01:15:15Z
- **提交信息**: [Fix] [XPU] graph: Complete prefill full/breakable graph and context-aware decode graph support on XPU (#54689)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [0898b5d](https://github.com/sgl-project/sglang/commit/0898b5dcc4c2d59d618e4cdb523dfb1ec9202e9a)

- **作者**: Shangming Cai
- **时间**: 2026-12-17T01:09:57Z
- **提交信息**: [Doc] sgl-router: An unparsed chat body skips image prefetch, not 400 (#58895)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [01af80f](https://github.com/sgl-project/sglang/commit/01af80f515d309565e97da4697060f7629c680a4)

- **作者**: Shangming Cai
- **时间**: 2026-12-17T01:01:40Z
- **提交信息**: [Perf] disaggregation: Read the Mooncake room-queue-sharding switch at startup (#58877)

### [a792114](https://github.com/sgl-project/sglang/commit/a7921148b83591585c2527e80c926afd8c28529d)

- **作者**: Xinyi Song
- **时间**: 2026-12-17T01:01:25Z
- **提交信息**: [Perf] [AMD] muse-spark: Run the prefill FP8 GEMMs at the recipe's widths on hipBLASLt (#56306)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
Co-authored-by: HaiShaw <hixiao@gmail.com>

### [67da2d8](https://github.com/sgl-project/sglang/commit/67da2d8c7a8954f7b4b1681ae70a00564f975cbf)

- **作者**: nvjullin
- **时间**: 2026-12-17T00:56:49Z
- **提交信息**: [Perf] pd/pp: Copy prefill results to the host on the copy stream (#56624)

Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [db62468](https://github.com/sgl-project/sglang/commit/db62468d1759280e3780cda18641be1c58d07997)

- **作者**: Cheng Wan
- **时间**: 2026-12-17T00:17:36Z
- **提交信息**: [CI] [NVIDIA] pr-test: Temporarily deprecate run-ci-nv-extra on PRs (#58873)

### [9e6a770](https://github.com/sgl-project/sglang/commit/9e6a7709ec553305d7ee8261f5ae2885f69a467a)

- **作者**: metamergebot
- **时间**: 2026-12-17T00:15:17Z
- **提交信息**: [Fix] mem-cache: Leave a finished request's forwarded last token to the next turn's prefill (#58373)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: hl475 <hl475@users.noreply.github.com>

### [328fbb9](https://github.com/sgl-project/sglang/commit/328fbb9994b408e73e13f12a68a5f2ee10b5ca2e)

- **作者**: metamergebot
- **时间**: 2026-12-17T00:15:06Z
- **提交信息**: [Feat] rust-server: Opt-in family-consistent admission at the multimodal queue (#58410)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: lokic233 <lokic233@users.noreply.github.com>

### [abcd744](https://github.com/sgl-project/sglang/commit/abcd7447f582adac137f50a01adfdabbf0e5c88b)

- **作者**: metamergebot
- **时间**: 2026-12-17T00:14:54Z
- **提交信息**: [Feat] model-runner: Add a pluggable graph-pool borrow backend and dummy-run buffer opt-outs (#58515)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: minosfuture <minosfuture@users.noreply.github.com>

### [4702fb6](https://github.com/sgl-project/sglang/commit/4702fb63bf6a71fe5e3016ab98e4fe18f354d6c3)

- **作者**: YAMY
- **时间**: 2026-12-17T00:13:40Z
- **提交信息**: [Fix] disaggregation: Pin a Mooncake decode's rooms to one transfer queue by default (#58109)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4cee4c5](https://github.com/sgl-project/sglang/commit/4cee4c574b395f0cc590068f12cd5a9c079aae06)

- **作者**: metamergebot
- **时间**: 2026-12-17T00:13:23Z
- **提交信息**: [Fix] multimodal: Keep shared-memory feature transport under the Rust frontend when each attention-DP group fits on one node (#58156)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: hanming-lu <hanming-lu@users.noreply.github.com>

### [ec790cf](https://github.com/sgl-project/sglang/commit/ec790cfa7dc631be884f5539fea615b9a06fe31a)

- **作者**: Xinyi Song
- **时间**: 2026-12-17T00:10:11Z
- **提交信息**: [Perf] [AMD] muse-spark: Project the DFlash context before the sequence-parallel gather (#55140)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [d633096](https://github.com/sgl-project/sglang/commit/d633096aa74dffc155d031c56768c6512e0b6528)

- **作者**: Yuhao Yang
- **时间**: 2026-12-17T00:07:14Z
- **提交信息**: [Feat] sgl-router: Prefetch chat images in the router (#58416)

Co-authored-by: ybyang <10629930+whybeyoung@users.noreply.github.com>
Co-authored-by: Kangyan Zhou <12483620+Kangyan-Zhou@users.noreply.github.com>
Co-authored-by: Shangming Cai <171321666+ShangmingCai@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e37e513](https://github.com/sgl-project/sglang/commit/e37e513b26cf3be658d06c64582e77dea3ca1f51)

- **作者**: Chizheng Fang
- **时间**: 2026-12-17T00:03:55Z
- **提交信息**: [Feat] hicache: Add Mooncake replica placement and read buffer controls (#37390)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-18
**监控日期**: 2026-12-17
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1318
- **最后更新**: 2026-12-16T07:32:48Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 1
- **主要提交者**: DefTruth

## AI分析总结

## 1. 主要更新类型

- **功能新增**：issue-comment 任务分发机器人
- **重构**：将 v2 normalization 迁移到注册式 pass 架构
- **Bug 修复**：runner git 配置隔离、短 mask policy 名称展开
- **文档更新**：cache v2 功能边界、测试覆盖范围、时间线说明

## 2. 关键变更点及与项目方向的关系

- **机器人工作流建设**（#1555、#1557）：新增 issue-comment 任务分发 bot，并修复 runner 的 git 配置隔离问题，属于仓库协作基础设施的完善，不直接影响引擎本身。
- **mask policy 规范化**（#1553）：通过 `normalize_mask_policy` helper 统一 CLI 和 launch config 对 `s/m/f/u` 短名称的展开，并在加载阶段 fail-fast，属于配置健壮性修复。
- **v2 normalization 迁移**（#1551）：核心重构。将 18 个 legacy PatchFunctor 家族注册为 normalized-v2 surfaces 和 canonicalizing passes，按 target 精确挂载到 adapters，required adapter 无法归一化时 fail closed；parallel planner 切换到 normalized passes，同时保留 v1 lowering 兼容。这与 README 宣称的 "Cache, Parallelism, Quantization, CPU Offload for DiTs" 全面对齐，是 v2 缓存模式向模块化、可组合 pass 架构演进的关键一步。
- **文档体系细化**：明确 UnifiedBlocks 仅属 v1 兼容路径、SoftCache 排除出 v2 范围、fullgraph/CUDA Graph 为非目标、默认模式短期保持 v1 且在 v2.0.0 前不切换，并建立 CPU 模拟测试为最低覆盖基线 + 18 家族真实权重 E2E（经 ModelScope 下载）的测试优先级矩阵。

## 3. 对项目的影响和潜在意义

- **架构层面**：v2 从散落的归一化逻辑收敛为注册式 pass 系统，提升可扩展性和审计性，为后续并行、量化、offload 在 v2 下统一铺路。
- **稳定性层面**：fail-closed 语义和启动期配置校验降低静默错误风险。
- **发布节奏**：文档明确了 v1→v2 的过渡策略和时间线，给下游用户清晰预期，避免过早切换带来的破坏性变更。

## 4. 值得关注的技术点

- 按 exact target 精确匹配 adapter 挂载 pass 的机制，以及 required adapter 归一化失败时的 fail-closed 行为。
- v1 与 v2 lowering 的双轨兼容设计，parallel planner 单独切换到 normalized passes。
- v2 边界文档化：SoftCache 排除、AutoBlockAdapter × cache v2 覆盖缺口、fused pipeline 尚在讨论中。
- 测试策略分层：CPU tiny simulation 为全局基线，18 个 normalized-v2 家族需真实权重 E2E，其余家族仅 CPU 模拟。

## 5. 对项目发展的整体影响

这些提交表明项目正处于 v2 缓存模式的**架构固化期**：以注册式 pass 重构为核心，辅以严格的配置校验和详尽的边界文档，同时通过 bot 提升 issue/PR 协作效率。整体方向是从功能堆叠转向模块化、可测试、边界清晰的推理引擎，为后续 v2.0.0 默认切换和并行/量化/offload 的统一支持奠定基础。目前 v2 在测试覆盖和验证矩阵上仍有明显缺口，但架构和路线图已基本明确，短期风险可控。

## 详细提交记录

### [9b2d2ce](https://github.com/vipshop/cache-dit/commit/9b2d2ce7994d9f1c90b2c86f7ae16608805348b3)

- **作者**: DefTruth
- **时间**: 2026-12-17T13:43:14Z
- **提交信息**: fix(bot): isolate runner git config for issue task checkout (#1557)

### [9ef32b5](https://github.com/vipshop/cache-dit/commit/9ef32b5746a009084f5926710159c69bebbca847)

- **作者**: DefTruth
- **时间**: 2026-12-17T13:26:22Z
- **提交信息**: feat(bot): add issue-comment task dispatch bot (#1555)

### [9e0fe99](https://github.com/vipshop/cache-dit/commit/9e0fe99e66c712a3cfcba41f75d557824c901cfe)

- **作者**: DefTruth
- **时间**: 2026-12-17T12:47:41Z
- **提交信息**: fix(config): expand short mask policy names in launch configs (#1552) (#1553)

Route `scm`/`mask_policy` through a shared `normalize_mask_policy` helper in config_specs and steps_mask so launch configs and the CLI expand s/m/f/u identically. Invalid policies now fail at launch-config load time.

### [c3f6940](https://github.com/vipshop/cache-dit/commit/c3f6940610c48327dc5ba572f24c460a383a751b)

- **作者**: DefTruth
- **时间**: 2026-12-17T06:05:05Z
- **提交信息**: feat(cache): migrate v2 normalization to registered passes (#1551)

* feat(cache): migrate v2 normalization to registered passes

Register normalized-v2 surfaces and canonicalizing passes for all 18 legacy PatchFunctor families, attach them to adapters by exact target, and fail closed for required adapters when normalization cannot be applied. Switch parallel planners to normalized parallel passes, preserve v1 lowering compatibility, and update CLI, docs, audit tooling, and CPU/GPU coverage.

* docs(cache): record v2 feature boundaries in integration skill

Classify UnifiedBlocks overrides as v1-only compatibility paths, record fullgraph/CUDA Graph as general non-goals for both cache modes, and note remaining v2 boundaries (SoftCache, SeaCache validation, quant/offload/parallel coverage, v1-to-v2 model recreation, and fused pipeline architecture discussion) in the cache-integration skill.

* docs(cache): mark SoftCache out of cache v2 scope

Record SoftCache as intentionally unsupported by cache v2 and explicitly out of future v2 direction in the cache-integration skill and public cache v2 docs.

* docs(cache): record v2 test coverage scope and default switch timeline

Document that remaining v2 gaps are mainly test coverage and validation matrix items, and that the default mode stays v1 short-term and will not switch before at least cache-dit v2.0.0.

* docs(cache): record v2 test priorities and weight download flow

Record that 18 normalized-v2 families need real-weight E2E via the model-integration skill ModelScope download flow, other model families use CPU simulation coverage only, and parallel, quantization, AutoBlockAdapter x cache v2, lifecycle/error paths, and integration entry points are the primary test priorities.

* docs(cache): make CPU simulation the minimum coverage baseline

Clarify that all models for cache v1/v2 need at least CPU tiny simulation/contract tests; real-weight E2E for the 18 normalized-v2 families should try the ModelScope download flow and fall back to CPU simulation when weights cannot be downloaded.

* test(cache): add hot-model v1/v2 CPU simulations and CI workflow

* ci(cache): rename CPU model cache workflow

* feat(cache): default auto adaptation to v2

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-18
**监控日期**: 2026-12-17
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99046
- **最后更新**: 2026-12-18T00:52:00Z

## 提交统计

- **昨日提交总数**: 137
- **提交者数量**: 99
- **主要提交者**: Vito Lin, Andreas Karatzas, Thang Nguyen

## AI分析总结

# vLLM 昨日提交分析总结

## 一、主要更新类型

137 个提交中，**Bug 修复占比最高**（约 70 条），覆盖 KV Offload/Connector、LoRA、Rust 前端、多模态及各硬件后端内核；**性能优化**次之（约 40 条），涉及 MoE、投机解码、量化内核、CUDA Graph 与通信原语；其余为功能新增、平台适配、重构、CI 与文档更新。

## 二、关键变更与项目方向

- **KV 缓存体系是绝对主线**（约 15 条）：分层卸载补齐边界场景（队列提升、共享区域所有权、滑窗块与 MTP 保留块的卸载遗漏、Mooncake 队头阻塞、ECCPU 墓碑范围），并将 KV 放置与注册逻辑下沉至 core 层完成核心化重构，同时强化指标区分与 hipFile 后端支持。
- **Rust 前端持续演进**（约 14 条）：由开发者集中推进 Responses API 兼容性（agent_message、MCP 工具、scoring）、增量字节解码、工具参数与特殊 token 保真，以及输入校验返回 422 等体验优化。
- **多硬件生态深耕**：ROCm 聚焦 MI355X/MXFP4/DSv4.1 调优与 prefill CUDA Graph 扩展；Intel XPU 新增 RowWiseTorchFp8、DeepKLOX 等算子并清理 UVA 变通；CPU 侧自研分层共享内存 + Gloo P2P + futex 的 all-reduce 降低通信开销。
- **性能工程**：投机解码早退草稿、FP8 调优、EPLB 专家重排、Triton 统一注意力 head_dim=512 优化、ARC 缓存淘汰索引化（O(N)→O(1)）、CUDA Graph 不可达草稿图跳过等。
- **量化细粒度化**：新增 `quantization_config.lm_head`/`draft_lm_head` 独立量化、MLA NVFP4 KV 缓存与 FlashInfer Cake 解码，直接服务降本目标。
- **新模型与多模态**：Qwen3.8、INTELLECT-4、ERNIE-VL 等跟进，统一 mm 归一化覆盖多家族视觉模型。

## 三、项目影响与潜在意义

KV 体系的重构与密集修复显著降低分布式推理、投机解码（MTP）与缓存卸载组合下的正确性风险，是长上下文生产部署的可靠性基石。host-pinned KV cache（GB10/Thor）与 CPU 分层卸载拓宽异构内存和边缘场景边界，呼应"低成本服务"承诺。安全加固（图片尺寸检查、pooling 超时）与优雅关闭提升多租户环境可靠性。CI 中大量 ROCm 超时调整暗示多节点测试稳定性仍是工程瓶颈。

## 四、值得关注的技术点

- **MTP/滑窗与卸载路径的交互**边界复杂，是后续测试覆盖重点。
- **自研 CPU all-reduce** 绕过 NCCL，需评估异构集群实际收益。
- **lm_head 独立量化**需验证与 KV cache 量化叠加时的精度回退。
- **AI 协作开发特征显著**：约 80% 提交带 Claude/Codex/vllm-agent 等 Co-author，项目已深度采用 AI 辅助流程，社区审阅机制需相应适配。
- PCP 拓扑与注意力布局解耦、RL 权重传输 API 等为并行策略演进与训练-推理一体化铺路。

## 五、综合影响

整体呈现"广度加固 + 深度调优"并重的成熟期特征：一方面通过密集修复与核心重构夯实服务稳定性，另一方面在 Rust 前端、AMD/Intel 生态、内存分层、投机解码四大方向持续投入。若 KV/MTP 修复得到充分验证，将为下一版在多硬件、长上下文场景的推广奠定坚实基础，持续兑现"人人可用的快且省的 LLM 服务"这一愿景。

## 详细提交记录

### [254f5da](https://github.com/vllm-project/vllm/commit/254f5daec0b76f223d4e2af103099841103c4380)

- **作者**: Rohit Ghumare
- **时间**: 2026-12-17T22:46:40Z
- **提交信息**: [Bugfix][Frontend] Memoize parser-engine drop info across requests (#63161)

Signed-off-by: Rohit Ghumare <ghumare64@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a1192b0](https://github.com/vllm-project/vllm/commit/a1192b0510da2c221603fbd68bacea601c19f297)

- **作者**: Goldberg
- **时间**: 2026-12-17T22:44:34Z
- **提交信息**: [Model] Nemotron Shortcut: declare the GDP conv state's parts for heterogeneous-TP KV transfer (#75264)

Signed-off-by: Ido Goldberg <igoldberg@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fac6a0e](https://github.com/vllm-project/vllm/commit/fac6a0e2491d1654a0b4a2d8b30b54b0760723d3)

- **作者**: efanzz
- **时间**: 2026-12-17T22:40:12Z
- **提交信息**: [Bugfix] Preserve MoE routed_experts in non-streaming online derenderer (#72761)

Signed-off-by: efanzz <129838721+jfffyy@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [4ba672f](https://github.com/vllm-project/vllm/commit/4ba672f7cc73c6175feaf13bce6d1ff6916a6d6e)

- **作者**: Evan Wang
- **时间**: 2026-12-17T22:39:45Z
- **提交信息**: Fix/GitHub markdown image rendering (#75218)

Signed-off-by: Evan Wang <328719365@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c55c159](https://github.com/vllm-project/vllm/commit/c55c159dc89b6ea53ab06674d12d7b8d00b26a28)

- **作者**: bysdyc
- **时间**: 2026-12-17T22:38:25Z
- **提交信息**: [Test][Frontend] Cover Matryoshka embeddings with Base64 batches (#74206)

Signed-off-by: bysdyc <3031368735@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9c3a139](https://github.com/vllm-project/vllm/commit/9c3a1391c52dd79ecf139256df018e5d06372169)

- **作者**: Mai Hoàng Đức
- **时间**: 2026-12-17T22:36:58Z
- **提交信息**: [Bugfix][Batch Invariance] Keep top logprobs independent of other requests' logprobs (#68446)

Signed-off-by: Mazukiri <80498645+Mazukiri@users.noreply.github.com>
Signed-off-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [ede9364](https://github.com/vllm-project/vllm/commit/ede936476cd09e4fc5b9847c60c9ab5cbd345420)

- **作者**: Fangzhou Ai
- **时间**: 2026-12-17T22:36:35Z
- **提交信息**: [Recipe][ROCm] Ergo MI355X AgentX: add the one-hour InferenceX results of #5737 (#75374)

Signed-off-by: Fangzhou Ai <fangzhou.ai@amd.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [2f18c42](https://github.com/vllm-project/vllm/commit/2f18c42f055adafc8e5b6472e0d5661191b12a86)

- **作者**: Oxana Korzh
- **时间**: 2026-12-17T22:36:00Z
- **提交信息**: [ROCm][Perf][DSv4.1] Keep few-row gfx950 top-512 calls in one block up to 36K (#67367)

Signed-off-by: Oxana Korzh <okorzh@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bb010d5](https://github.com/vllm-project/vllm/commit/bb010d53f2d2e0bcf50cd1e081af8796d8f98d2c)

- **作者**: Viper
- **时间**: 2026-12-17T22:35:48Z
- **提交信息**: [Docs] Add Qwen3.5-4B and Qwen3-VL-8B-Instruct to batch invariance tested models (#74627)

Signed-off-by: Aaaabbabsbsbsbsbs <2548129446@qq.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [dc4b4ba](https://github.com/vllm-project/vllm/commit/dc4b4ba4151e43f9f3a19c2bc3de6ed2a5c3dc53)

- **作者**: Taneem Ibrahim
- **时间**: 2026-12-17T22:33:28Z
- **提交信息**: [Perf][Frontend] Cache repeated label tokenization for Liquid d1 (#74760)

Signed-off-by: Taneem Ibrahim <taneem.ibrahim@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2a7d5cd](https://github.com/vllm-project/vllm/commit/2a7d5cd9afdf12dd77e35c452736f9534b04e29e)

- **作者**: Daniel Chan
- **时间**: 2026-12-17T22:32:56Z
- **提交信息**: [ROCm][gfx1250] Mistral-Large-4-1T-A52B-Quark-MXFP4 enablement  (#68509)

Signed-off-by: Daniel Chan <Daniel.Chan@amd.com>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>

### [eca5b44](https://github.com/vllm-project/vllm/commit/eca5b4447795825c9710a6e65652c452748bb668)

- **作者**: Divakar Verma
- **时间**: 2026-12-17T22:32:04Z
- **提交信息**: [CI][ROCm] Layer math in the float64 reference (T2 of #68016) (#68960)

Signed-off-by: Divakar Verma <divakar.verma@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [81d0c4e](https://github.com/vllm-project/vllm/commit/81d0c4e40c4821867615da73379c7624d2ea66b6)

- **作者**: Fangzhou Ai
- **时间**: 2026-12-17T22:13:35Z
- **提交信息**: [Recipe][ROCm] Ergo MI355X AgentX: image 601890f5, sharded prefill options, per-point retune (#75370)

Signed-off-by: Fangzhou Ai <fangzhou.ai@amd.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [17915f4](https://github.com/vllm-project/vllm/commit/17915f483c1ec31b329ecb59a3fd030e10053737)

- **作者**: Thang Nguyen
- **时间**: 2026-12-17T22:12:20Z
- **提交信息**: [3/6][CI/Build][Docker] Restructure CUDA build stages around PyTorch and source pins (#69984)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d52acf2](https://github.com/vllm-project/vllm/commit/d52acf2863cc8c2ab5bfdd5efacaeec035fb608d)

- **作者**: Itay Etelis
- **时间**: 2026-12-17T21:40:54Z
- **提交信息**: [HiSparse][DBO] Support HiSparse with dual batch overlap (#71629)

Signed-off-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8b82db4](https://github.com/vllm-project/vllm/commit/8b82db49e2bddc884ccad9dafb15a45976b705a4)

- **作者**: Thang Nguyen
- **时间**: 2026-12-17T21:07:52Z
- **提交信息**: [CI] Recover stale multi-node Docker networks and raise 2-node timeout (#74731)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>

### [af73077](https://github.com/vllm-project/vllm/commit/af730776544a3e72caf2d015f64e28269262b253)

- **作者**: Aaron Hao
- **时间**: 2026-12-17T20:51:42Z
- **提交信息**: [Doc] Contract for reload-safe models, layers and kernels (#72669)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [52ba622](https://github.com/vllm-project/vllm/commit/52ba6222983c6400ad8c3374dd4c8dc17b88e116)

- **作者**: Thang Nguyen
- **时间**: 2026-12-17T20:47:04Z
- **提交信息**: [CI][Tests] Give ShardQ sequence-parallel tests a fixed KV cache size (#74977)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [11fe129](https://github.com/vllm-project/vllm/commit/11fe12931cf3afc580c63d3bb8c8f8d117ac9066)

- **作者**: Kyle Sayers
- **时间**: 2026-12-17T20:12:23Z
- **提交信息**: [Bugfix][Model] ZAYA: match the fused CCA projection in compressed-tensors checkpoints (#75266)

### [572c621](https://github.com/vllm-project/vllm/commit/572c621ebedafadbd6a676381c5bd8468fdc3f80)

- **作者**: andyluo7
- **时间**: 2026-12-17T20:12:09Z
- **提交信息**: [ROCm][Ergo] Fused-EP prefill MoE with MXFP8 replicated shared expert and configurable FP8-KV prefill query limit (#75090)

Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f0c82c3](https://github.com/vllm-project/vllm/commit/f0c82c3a583ee26c9efe2348d3a246fe985258ed)

- **作者**: Fanli Lin
- **时间**: 2026-12-17T20:10:40Z
- **提交信息**: [XPU] Enable HiSparse on XPU  (#68941)

Signed-off-by: Lin, Fanli <fanli.lin@intel.com>
Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [9338863](https://github.com/vllm-project/vllm/commit/933886338ebff287bf5289f5dad956bbbff34257)

- **作者**: djramic
- **时间**: 2026-12-17T19:55:47Z
- **提交信息**: [ROCm][CI] Stub num_heads in the merged-cache sparse MLA test (#75343)

Signed-off-by: Djordje Ramic <djoramic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e501a19](https://github.com/vllm-project/vllm/commit/e501a199e20e02a2ded6184f48dd96bd0922cc3c)

- **作者**: Alberto Massidda
- **时间**: 2026-12-17T19:12:24Z
- **提交信息**: [Core] Add --kv-cache-host-pinned: host-pinned KV cache on integrated GPUs (GB10, Thor) (#60843)

Signed-off-by: Alberto Massidda <amassidda@nvidia.com>
Co-authored-by: Alberto Massidda <amassidda@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [20ede35](https://github.com/vllm-project/vllm/commit/20ede350bcf484cd3a624bcc8ce04b803b0c8fd7)

- **作者**: Misha Goin
- **时间**: 2026-12-17T18:50:44Z
- **提交信息**: [Metrics] Export CUDA graph step metrics to Prometheus by default (#74732)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ac2c98d](https://github.com/vllm-project/vllm/commit/ac2c98d3fed66b43ecef61fc31af376784c7b15b)

- **作者**: Mirza Halilčević
- **时间**: 2026-12-17T18:22:34Z
- **提交信息**: [ROCm][CI] Lower the (MI300) PyTorch Compilation Passes timeout to 45 min (#75280)

Signed-off-by: Mirza Halilcevic <mirza.halilcevic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1b8f91d](https://github.com/vllm-project/vllm/commit/1b8f91d5a9c172c357571019ce2ab5f2a2b38fc2)

- **作者**: Misha Goin
- **时间**: 2026-12-17T18:10:21Z
- **提交信息**: [Perf][Quantization] Resolve Humming linear forward arguments once (#74738)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c9d0ce0](https://github.com/vllm-project/vllm/commit/c9d0ce081183ee839a4dd64974bdda412ad52ef7)

- **作者**: stefankoncarevic
- **时间**: 2026-12-17T18:08:37Z
- **提交信息**: [Bugfix][MM] Compute the Qianfan-OCR hf_ppl on the single tile vLLM scores (#75298)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [fae16a5](https://github.com/vllm-project/vllm/commit/fae16a527837fbc671435f78da2a127fa832ac44)

- **作者**: stefankoncarevic
- **时间**: 2026-12-17T17:58:48Z
- **提交信息**: [CI][ROCm] Clean up once per file instead of after every test in model_executor (#75221)

Signed-off-by: Stefan Koncarevic <stefan.koncarevic@amd.com>

### [c3ebe41](https://github.com/vllm-project/vllm/commit/c3ebe4115741bd20aca32b0c8e44afa7396ff969)

- **作者**: peter
- **时间**: 2026-12-17T17:52:34Z
- **提交信息**: [Perf][Spec Decode] Skip unreachable dynamic draft decode CUDA graphs (#74881)

Signed-off-by: hello-peter-tang <132056702+hello-peter-tang@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [8942ae7](https://github.com/vllm-project/vllm/commit/8942ae75e51c6056a2261810ce5803682bae311c)

- **作者**: Matt
- **时间**: 2026-12-17T17:50:04Z
- **提交信息**: [ROCm][Spec Decode] DFlash/DSpark draft fc column-parallel at TP > 1 (#74677)

Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8c7331b](https://github.com/vllm-project/vllm/commit/8c7331b47ba2d2bf40526670c4c6251f82fb3e20)

- **作者**: stefankoncarevic
- **时间**: 2026-12-17T17:44:37Z
- **提交信息**: [Bugfix][Model] Remove GPU<->CPU syncs in ERNIE-4.5-VL (#75270)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [c18aa47](https://github.com/vllm-project/vllm/commit/c18aa47a62849f5a0c56d8b3adbaf2ec40c27453)

- **作者**: Mirza Halilčević
- **时间**: 2026-12-17T17:44:30Z
- **提交信息**: [ROCm][CI] Run the Muse Glimmer sandwich norm fusion test on MI355 (#75284)

Signed-off-by: Mirza Halilcevic <mirza.halilcevic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c5c0a14](https://github.com/vllm-project/vllm/commit/c5c0a1498eb9bf6b730b04733954fb39fffe8a0d)

- **作者**: Or Ozeri
- **时间**: 2026-12-17T17:38:51Z
- **提交信息**: [Bugfix][KV Offload] Drop a released plan's queued promotions (#75172)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [94ca28f](https://github.com/vllm-project/vllm/commit/94ca28fcb0f2202f55e5ff97e544789675512fee)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-17T17:37:39Z
- **提交信息**: [Bugfix][KV Offload] Preserve replacement chunks on request invalidation (#75262)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Signed-off-by: Guan-Ming Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8eae700](https://github.com/vllm-project/vllm/commit/8eae700375ed725eb7cfa209449bf1bf77df3389)

- **作者**: AlexHuang
- **时间**: 2026-12-17T17:35:10Z
- **提交信息**: [Bugfix][KV Offload] Fix shared-region ownership and startup cleanup (#53073)

Signed-off-by: AlexHuang <alex.tech.lab@outlook.com>
Signed-off-by: Moein Khazraee <moein@nvidia.com>
Co-authored-by: Moein Khazraee <moein@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3a01b29](https://github.com/vllm-project/vllm/commit/3a01b2953960a2860ce4d746db27506aa3677c38)

- **作者**: Sheng Qiang
- **时间**: 2026-12-17T17:27:11Z
- **提交信息**: [Bugfix][Model] Construct audio and FOPE layers under no_init_weights (#73815)

Signed-off-by: Thysrael <thysrael@163.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [4713548](https://github.com/vllm-project/vllm/commit/47135483313f03774a8bd10aef12f281ea7f762a)

- **作者**: alberto
- **时间**: 2026-12-17T17:16:10Z
- **提交信息**: [Core][Inkling2] Back only readable conv history in the KV cache (#69444)

Signed-off-by: Alberto Perdomo <aperdomo@redhat.com>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Zhangz1ye <144806116+Zhangz1ye@users.noreply.github.com>
Co-authored-by: Robert Shaw <114415538+robertgshaw2-redhat@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Antigravity <noreply@google.com>

### [cf781d1](https://github.com/vllm-project/vllm/commit/cf781d1c9e530e004d092296aa8f48bfe02c4e0c)

- **作者**: Mikko Tukiainen
- **时间**: 2026-12-17T17:09:44Z
- **提交信息**: [ROCm][Ergo] Shard the residual stream by token across TP for large forwards (#74613)

### [99330f3](https://github.com/vllm-project/vllm/commit/99330f377dc502ffdfeec5a9912aa884f61cf871)

- **作者**: Ge Li
- **时间**: 2026-12-17T16:38:16Z
- **提交信息**: [Bugfix][Frontend] Clean up failed online beam searches (#60550)

Signed-off-by: galleonli <marvel940804836@gmail.com>
Signed-off-by: “galleonli” <“marvel940804836@gmail.com”>
Signed-off-by: Ge Li <marvel940804836@gmail.com>
Co-authored-by: “galleonli” <“marvel940804836@gmail.com”>

### [a12c8b7](https://github.com/vllm-project/vllm/commit/a12c8b7be3418b1ac74474a585785b3948f5f151)

- **作者**: Yunwei Li
- **时间**: 2026-12-17T16:36:31Z
- **提交信息**: [Bugfix][Responses] Accept MCP tools without a description (#71381)

Signed-off-by: Yunwei Li <yunweili372423@gmail.com>

### [e072b29](https://github.com/vllm-project/vllm/commit/e072b29a19cb81df10c6c97fc59fdee0dc7c1891)

- **作者**: Vito Lin
- **时间**: 2026-12-17T16:35:24Z
- **提交信息**: [Bugfix][Core] Abort requests still running at the --shutdown-timeout drain deadline (#64991)

Signed-off-by: vito-lin-dev <ac1246897@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [199a394](https://github.com/vllm-project/vllm/commit/199a394d875a9cbca6435eba77039fece4395580)

- **作者**: Artur Fierka
- **时间**: 2026-12-17T16:35:16Z
- **提交信息**: [Bugfix] Keep the model-info cache per platform (#71838)

Signed-off-by: Artur Fierka <artur.fierka@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: nien hui <184650206+nien-hui@users.noreply.github.com>

### [6deba4d](https://github.com/vllm-project/vllm/commit/6deba4d27c451578da9e6a3fc34f3008b52b98dc)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-17T16:23:46Z
- **提交信息**: [Security] Harden decoded image size checks (#69846)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [914ca8b](https://github.com/vllm-project/vllm/commit/914ca8bdfb15e2941f7b323f48be96c2c28b70b9)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-17T16:18:27Z
- **提交信息**: [Security] Add a deadline for online pooling preprocessing (#69966)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [639cb0b](https://github.com/vllm-project/vllm/commit/639cb0b00624ea36480ee84b1448b0093bf01056)

- **作者**: Li, Jiang
- **时间**: 2026-12-17T16:11:18Z
- **提交信息**: [Bugfix][CI] Fix CPU-Qwen4Exp Model Tests (#75287)

Signed-off-by: jiang1.li <jiang1.li@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4d32e84](https://github.com/vllm-project/vllm/commit/4d32e849837ed55f4787c1f907cde4885aded57b)

- **作者**: Nick Hill
- **时间**: 2026-12-17T15:55:24Z
- **提交信息**: [Core] Send new requests' block IDs to workers as int32 arrays (#75084)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a7b3363](https://github.com/vllm-project/vllm/commit/a7b3363148a48c4124a67b4ead387a22a43b9da8)

- **作者**: XiaochuanHu
- **时间**: 2026-12-17T15:54:35Z
- **提交信息**: [Perf][KV Offload] Index evictable chunks in CPU ARC policy to eliminate O(N) eviction scans (#73611)

Signed-off-by: Xiaochuan Hu <88982073+Huxc2020@users.noreply.github.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [da458e7](https://github.com/vllm-project/vllm/commit/da458e79719880a2acba4cfbd16151af369adc60)

- **作者**: Wentao Ye
- **时间**: 2026-12-17T15:14:10Z
- **提交信息**: [Refacor] MR v2 and dead tests clean up (#74811)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [7e79486](https://github.com/vllm-project/vllm/commit/7e79486372a57d4aadba046936a0eb4ea07d1a02)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T15:11:11Z
- **提交信息**: [Rust Frontend] Score `/generative_scoring` labels by ID without top-k `logprobs` (#75203)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [14c6d2a](https://github.com/vllm-project/vllm/commit/14c6d2ac7d23bb363d4fcb14e7a87c4b0b94a280)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T15:10:15Z
- **提交信息**: [Rust Frontend] Export `MooncakePullConnector` transfer metrics (#75206)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [70fcde8](https://github.com/vllm-project/vllm/commit/70fcde83c3c0e886f3c28bc92d62b78d776702a2)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T15:08:53Z
- **提交信息**: [Rust Frontend] List developer-message tools in the Qwen4 prompt (#75205)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [adabef7](https://github.com/vllm-project/vllm/commit/adabef7ec1af6b2868e9920dee649de1d1a631ea)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T15:07:48Z
- **提交信息**: [Rust Frontend] Kimi K3: omit null `parameters` from the tool declaration (#75202)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ad169cc](https://github.com/vllm-project/vllm/commit/ad169cca5c889eb7e3220478096e004df577e86b)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T15:07:21Z
- **提交信息**: [Rust Frontend] Accept `agent_message` input items in the Responses API (#75204)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4071a35](https://github.com/vllm-project/vllm/commit/4071a35af60b4aa86ada6b9bd88b6ff4ae558430)

- **作者**: Giuseppe Grossi
- **时间**: 2026-12-17T15:04:18Z
- **提交信息**: [Feature][Kernel] Enable triton autotuning for config reliant kernels (#59492)

Signed-off-by: Giuseppe Grossi <ggrossi@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [d19a47c](https://github.com/vllm-project/vllm/commit/d19a47c93ce97535cfef8bb4931860017f34869c)

- **作者**: LeiYang
- **时间**: 2026-12-17T14:53:53Z
- **提交信息**: [Bugfix][MoE] Match DeepGEMM workspace sizing to Triton fallback dispatch (#74241)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [d3f7413](https://github.com/vllm-project/vllm/commit/d3f741338c4aecf9010b6a74943ee06736ad38cb)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-17T14:24:17Z
- **提交信息**: [Bugfix][KV Offload] Contain copy errors in the preemption flush and cache reset (#74810)

Signed-off-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [99696b3](https://github.com/vllm-project/vllm/commit/99696b3c025fedea5008ffa43097ef72f383df20)

- **作者**: Ankit Raj
- **时间**: 2026-12-17T14:23:51Z
- **提交信息**: [Bugfix][KV Offload] Keep a drained request's reused prefix in the CPU tier (#75225)

Signed-off-by: Ankit1478 <119005879+Ankit1478@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7905805](https://github.com/vllm-project/vllm/commit/7905805c4ecefdae999aae1d5034bc04766ca160)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T14:19:51Z
- **提交信息**: [Rust Frontend] Build the HY tool-call grammar on `output_grammar::arguments` (#74956)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [770b015](https://github.com/vllm-project/vllm/commit/770b0154924f7764b1696f8ec6128e43c31e8749)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T14:19:50Z
- **提交信息**: [Rust Frontend] Read an object schema's keys through one `ObjectSchema` view (#74955)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [c33d915](https://github.com/vllm-project/vllm/commit/c33d9154f1a996a0311b2751b73270b1c643fddf)

- **作者**: Sheng Qiang
- **时间**: 2026-12-17T14:19:02Z
- **提交信息**: [Bugfix][Model] Respect default dtype in XIELU activation (#73693)

Signed-off-by: Thysrael <thysrael@163.com>

### [729f835](https://github.com/vllm-project/vllm/commit/729f835d3241056c508b59316488fa17bf4bb605)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-17T14:18:08Z
- **提交信息**: [Bugfix][LoRA] Fix expert selection for uneven MoE partitions (#72050)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [cacd953](https://github.com/vllm-project/vllm/commit/cacd9538b7c885de3b3c4dce04216c991b7e3c69)

- **作者**: Netanel Haber
- **时间**: 2026-12-17T14:12:54Z
- **提交信息**: [Perf][Model] Start experts after the mixer and batch prefill attention calls (#74666)

Signed-off-by: Netanel Haber <58652339+netanel-haber@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e588593](https://github.com/vllm-project/vllm/commit/e588593e036f7991e6f62f02cdf046e94f0fe886)

- **作者**: Andrii Skliar
- **时间**: 2026-12-17T14:01:21Z
- **提交信息**: [Quantization] ModelOpt: PRQ1/PRQ2/PRQ3 random-seed weights on B12X (SM12x) (#72782)

### [0baddc7](https://github.com/vllm-project/vllm/commit/0baddc70506291acb8871dd02b444fe83e13fa4f)

- **作者**: Luca Motz
- **时间**: 2026-12-17T13:50:57Z
- **提交信息**: [Bugfix][Transformers backend] Prefer the top-level config's `tie_word_embeddings` over the text config (#72857)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b5ee5b1](https://github.com/vllm-project/vllm/commit/b5ee5b17587c23ca417d5bb291e5f3f3dc877ea7)

- **作者**: Bowen Wang
- **时间**: 2026-12-17T13:40:27Z
- **提交信息**: [Perf][DSv4.1] Improve the TP4 concurrency-1 specialized decode (#64364)

Signed-off-by: Bowen Wang <bowen@inferact.ai>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [72217a7](https://github.com/vllm-project/vllm/commit/72217a77aafe7d35ebf30d25fcc600a901ff1396)

- **作者**: Himanshu Jaju
- **时间**: 2026-12-17T13:20:48Z
- **提交信息**: [KVConnector] Fix hybrid MLA cache sharing across PCP and DCP (#73209)

Signed-off-by: Himanshu Jaju <hj@mistral.ai>
Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>

### [8c77b78](https://github.com/vllm-project/vllm/commit/8c77b783680ee805ab20d23df775c21be739b317)

- **作者**: Tristan Timblin
- **时间**: 2026-12-17T13:05:09Z
- **提交信息**: [Bugfix][Rust Frontend] Serve Qwen2.5-VL checkpoints matched by model type (#73697)

Signed-off-by: Tristan Timblin <tatimblin@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bc3fd8a](https://github.com/vllm-project/vllm/commit/bc3fd8af6ea454c3bb5be6db5d4cd2d79d1257d9)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-17T12:58:50Z
- **提交信息**: [Refactor][PCP] Separate physical topology from attention execution layout (#65643)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [815ba8e](https://github.com/vllm-project/vllm/commit/815ba8eba89ec90aa48b6d0d1b09082eaed95721)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-17T12:58:34Z
- **提交信息**: [Docs] Update context parallel deployment user guide (#74894)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [57fde4f](https://github.com/vllm-project/vllm/commit/57fde4f96e41f5f6139b168a713f55d8b842bb1a)

- **作者**: Xiaoyuan Wang
- **时间**: 2026-12-17T12:43:29Z
- **提交信息**: [Bugfix][CPU] Handle 3D query/key in the CPU rotary embedding kernel (#70524)

Signed-off-by: Xiaoyuan Wang <174581044+XiaoyuanWang111@users.noreply.github.com>
Co-authored-by: Xiaoyuan Wang <174581044+XiaoyuanWang111@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Fadi Arafeh <115173828+fadara01@users.noreply.github.com>

### [67d35fc](https://github.com/vllm-project/vllm/commit/67d35fcae3d3e1fbf033bb06459a05bf4f5453ae)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-17T12:41:22Z
- **提交信息**: [XPU][CI] Run Multi-Modal Models (Standard) 4 on 24 GB+ Intel CI agents (#75174)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8a78f49](https://github.com/vllm-project/vllm/commit/8a78f49dd969b8f5bf4b83ebb629a316dbf76e4e)

- **作者**: Giuseppe Grossi
- **时间**: 2026-12-17T11:58:23Z
- **提交信息**: [ROCm][Kernel] Migrate RDNA kernels to libtorch stable & remove _rocm_C (#74700)

Signed-off-by: Giuseppe Grossi <ggrossi@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [91455a7](https://github.com/vllm-project/vllm/commit/91455a7be22b5ebf365397baa49ceb0979747978)

- **作者**: Chauncey
- **时间**: 2026-12-17T11:55:54Z
- **提交信息**: [Refactor][PCP] Keep sampling metadata on the global batch (#75226)

Signed-off-by: chaunceyjiang <chaunceyjiang@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [5a2f810](https://github.com/vllm-project/vllm/commit/5a2f8102a2e5d344fe27bb241c90c01db7ba18cb)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T11:36:36Z
- **提交信息**: [Perf][Rust Frontend] Decode byte-level tokens incrementally from their raw bytes (#74580)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [778527c](https://github.com/vllm-project/vllm/commit/778527c5c04e4f0a69cd4760296a33ce92c48db9)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-17T11:28:24Z
- **提交信息**: [Bugfix][Multimodal] Reject text fallback matches that change special tokens (#70270)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1537105](https://github.com/vllm-project/vllm/commit/1537105365d45c1003e7060b34d133aa9e021ff1)

- **作者**: Lysandre Debut
- **时间**: 2026-12-17T11:26:23Z
- **提交信息**: [CI/Build] Mirror nightly images to the Hugging Face container registry (#71251)

Signed-off-by: Lysandre <hi@lysand.re>
Signed-off-by: khluu <khluu000@gmail.com>
Co-authored-by: khluu <khluu000@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8d68163](https://github.com/vllm-project/vllm/commit/8d681637ea60939ec47110194cdafba08d0bdd1b)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T11:19:39Z
- **提交信息**: [Bugfix][Frontend] Preserve DeepSeek V4.1 grounding tokens in replayed tool arguments (#74951)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d358e96](https://github.com/vllm-project/vllm/commit/d358e9685642e002b5fc248244e572eee25b28c5)

- **作者**: Bugen Zhao
- **时间**: 2026-12-17T11:18:35Z
- **提交信息**: [Rust Frontend] Merge consecutive Kimi K3 text parts before encoding (#75187)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a3e3e9e](https://github.com/vllm-project/vllm/commit/a3e3e9e93a81e8e18d46b53f48e5da5a584fffc5)

- **作者**: Aaron Hao
- **时间**: 2026-12-17T11:10:24Z
- **提交信息**: [RL] Add stage_weights and trainer-managed pause APIs (#69034)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9dbda01](https://github.com/vllm-project/vllm/commit/9dbda01bbba490fa64b1f1b7681e7d9655478e5f)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-17T10:38:16Z
- **提交信息**: [Bugfix][KV Offload] Distinguish metrics from multiple secondary tiers (#75010)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1bed506](https://github.com/vllm-project/vllm/commit/1bed5064fb68612543481a1b4b51e68850d7a1a6)

- **作者**: Ylean
- **时间**: 2026-12-17T10:30:24Z
- **提交信息**: [Bugfix][Rust Frontend] Leave the prompt out of echoed logprobs with return_token_ids (#73545)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [45fe6b1](https://github.com/vllm-project/vllm/commit/45fe6b1aba65b357fa2b920860aee1ac323965f3)

- **作者**: Thang Nguyen
- **时间**: 2026-12-17T10:17:52Z
- **提交信息**: [CI][Tests] Lower ReplaySSM e2e memory gates from 40 GB to 24 GB (#74976)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e9b9c5a](https://github.com/vllm-project/vllm/commit/e9b9c5af91e8cafa76d1ba4e13e556778db7bc85)

- **作者**: Tomasz Zielinski
- **时间**: 2026-12-17T10:04:39Z
- **提交信息**: [Perf][XPU] Expose per-token FP8 input quant key in XPU W8A8 kernel (#70189)

Signed-off-by: tzielinski-habana <tomasz.zielinski@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ece6969](https://github.com/vllm-project/vllm/commit/ece69698e0240e4303d72f6f2a9b179c562321e3)

- **作者**: Tianmu Li
- **时间**: 2026-12-17T10:03:21Z
- **提交信息**: [CPU] Add Qwen3.8-Flash-Next CPU backend (#57294)

Signed-off-by: Li, Tianmu <tianmu.li@intel.com>
Signed-off-by: jiang1.li <jiang1.li@intel.com>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: jiang1.li <jiang1.li@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ecee1b1](https://github.com/vllm-project/vllm/commit/ecee1b193f40fa2da18b4ffad5cfdc131d3103da)

- **作者**: Walter Beller-Morales
- **时间**: 2026-12-17T09:56:35Z
- **提交信息**: [Bugfix][KV] use sliding_window_reach in offloading connector (#75058)

Signed-off-by: Walter Beller-Morales <walter.beller.morales@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [20c2094](https://github.com/vllm-project/vllm/commit/20c2094c5ae9e23876bd77b1806100522e244068)

- **作者**: Sheng Qiang
- **时间**: 2026-12-17T09:50:41Z
- **提交信息**: [Recipes] Drop --trust-remote-code from PaddleOCR-VL recipes (#73811)

Signed-off-by: Thysrael <thysrael@163.com>

### [fa2e5ca](https://github.com/vllm-project/vllm/commit/fa2e5caf21f46a94ebe991e8576902854cba4725)

- **作者**: Albert Cheng
- **时间**: 2026-12-17T09:31:36Z
- **提交信息**: [Spec Decode][MRV2] Draft early exit for autoregressive drafters (#63030)

Signed-off-by: Albert Cheng <albecheng@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ee7be14](https://github.com/vllm-project/vllm/commit/ee7be144007df27888dc39ec1198da74810a85c1)

- **作者**: LeiYang
- **时间**: 2026-12-17T09:23:45Z
- **提交信息**: [Perf][MoE] Tune FP8 W8A8 Mixtral TP1 on RTX PRO 5000 72GB Blackwell (#74040)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [69020d9](https://github.com/vllm-project/vllm/commit/69020d986cd5f907bb00ad38a17a144afcf253e2)

- **作者**: xiangdong
- **时间**: 2026-12-17T09:23:40Z
- **提交信息**: [XPU][CI] Persist vLLM assets cache across Intel GPU jobs (#75123)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4e7cb52](https://github.com/vllm-project/vllm/commit/4e7cb52b59f54528736e74f6d371d0e5c9ea735e)

- **作者**: Jee Jee Li
- **时间**: 2026-12-17T09:16:28Z
- **提交信息**: [Perf][LoRA] Enable LoRA dual stream by default for small batches (#74600)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c4cfd87](https://github.com/vllm-project/vllm/commit/c4cfd879a37233324c26193a410fbc7c8e37b204)

- **作者**: Diana
- **时间**: 2026-12-17T09:02:08Z
- **提交信息**: [Bugfix][CPU] Fix int32 overflow in fused MoE expert weight offsets (#74683)

Signed-off-by: XU ZHANG <hearth_stone@mail.ustc.edu.cn>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [134ff72](https://github.com/vllm-project/vllm/commit/134ff72683825a83b6f274933ac592ff752b77d0)

- **作者**: XiaochuanHu
- **时间**: 2026-12-17T09:01:10Z
- **提交信息**: [KV Offload] Extract _SortedEntries and EvictionIndex from LRUCachePolicy (#74033)

Signed-off-by: Xiaochuan Hu <88982073+Huxc2020@users.noreply.github.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [67bce7b](https://github.com/vllm-project/vllm/commit/67bce7b16e56e127379bc5aab20cda5d1b9392f3)

- **作者**: wufei-png
- **时间**: 2026-12-17T08:54:41Z
- **提交信息**: [Docs][Watermarking] Clarify the dual-key Gumbel p-value approximation (#74663)

Signed-off-by: wufei2 <63766429+wufei-png@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: simon-veitner-redhat <sveitner@redhat.com>

### [b77a7b2](https://github.com/vllm-project/vllm/commit/b77a7b2e0301721b4f306cc34bebbf3353f377e9)

- **作者**: LeiYang
- **时间**: 2026-12-17T08:51:01Z
- **提交信息**: [Test][AuxOutput] Enable routed expert capture in the default capacity test (#75168)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [da61df2](https://github.com/vllm-project/vllm/commit/da61df22d822ac5e9fd3acbf068bcbf783ecacee)

- **作者**: Ritesh Das
- **时间**: 2026-12-17T08:10:07Z
- **提交信息**: [Tests][Spec Decode] Deduplicate acceptance-metric and GSM8K evaluation helpers (#59602)

Signed-off-by: Dyslex7c <polynsominiac@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [50e9608](https://github.com/vllm-project/vllm/commit/50e9608daf9f947c2c43d482c926f3a52b4c0cf5)

- **作者**: Stu Cao
- **时间**: 2026-12-17T07:50:05Z
- **提交信息**: [Frontend] Add INTELLECT-4 chat rendering and output parsing (#73587)

Signed-off-by: Stu Cao <stu@primeintellect.ai>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [4040696](https://github.com/vllm-project/vllm/commit/40406961f561d0af8083972e6dc41d017263da53)

- **作者**: Tony Lin
- **时间**: 2026-12-17T07:33:38Z
- **提交信息**: [CI][XPU] Align hardware CI KV cache default exclusion (#75104)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [bb79da0](https://github.com/vllm-project/vllm/commit/bb79da00fd77e6198c23b1ad413a941eb13e620b)

- **作者**: Ganesh R
- **时间**: 2026-12-17T07:29:51Z
- **提交信息**: [CPU][Sampler] Size the top-k/top-p row-pass workspace by the splits in use (#73551)

Signed-off-by: Ganesh R <Ganesh.R@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [971619a](https://github.com/vllm-project/vllm/commit/971619a1c0df17979a4c2ad257e7d2fa794df455)

- **作者**: DogerW
- **时间**: 2026-12-17T07:20:44Z
- **提交信息**: [Bugfix][Rust Frontend] Preserve integer tool arguments outside the i64 range (#75116)

Signed-off-by: Daoke <wangdaoshuai.wds@alibaba-inc.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Daoke <wangdaoshuai.wds@alibaba-inc.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [25d29fe](https://github.com/vllm-project/vllm/commit/25d29fe0981237225acbef58ec57d5e8cee665fd)

- **作者**: Luciano Martins
- **时间**: 2026-12-17T06:59:18Z
- **提交信息**: [Perf][Attention] Optimize Triton unified attention for head_dim=512 and sliding-window decode (#60317)

Signed-off-by: Luciano Martins <lucianommartins@users.noreply.github.com>
Co-authored-by: Luciano Martins <lucianommartins@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [07cb6d3](https://github.com/vllm-project/vllm/commit/07cb6d3314a72076bf8f5c9e727b1a33f75213bb)

- **作者**: 天赋不会给你闪电般的甩狙
- **时间**: 2026-12-17T06:58:38Z
- **提交信息**: [Perf][RL] Support LoadPlan in-place GPU scatter for sparse_nccl weight transfer (#73265)

Signed-off-by: zqc214 <22447067@zju.edu.cn>
Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c5644e1](https://github.com/vllm-project/vllm/commit/c5644e1847c942202bea1c8016fe93681d0520e8)

- **作者**: Nick Kuhn
- **时间**: 2026-12-17T06:58:23Z
- **提交信息**: [CPU][MoE] Apply top-k weights in float32 in the FP8 W8A16 / MXFP4 fused MoE (#71108)

Signed-off-by: Nick Kuhn <nick.kuhn.405@gmail.com>
Co-authored-by: Nick Kuhn <nick.kuhn.405@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [701ac9c](https://github.com/vllm-project/vllm/commit/701ac9c6517f6a2c925bf295ec8166c632ed2b99)

- **作者**: Zeyu Yang
- **时间**: 2026-12-17T06:46:10Z
- **提交信息**: [Bugfix][Mooncake] Resolve the kernel block split per KV cache group (#67830)

Signed-off-by: yangzeyu <yangzeyu7@huawei.com>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Antigravity <noreply@google.com>

### [d38892d](https://github.com/vllm-project/vllm/commit/d38892d99d5ec8b0f7bdc537d3904c1c68301247)

- **作者**: Kaushik Chatterjee
- **时间**: 2026-12-17T06:11:26Z
- **提交信息**: [Bugfix][EC] Free Mooncake receive slots of requests that finish unscheduled (#72012)

Signed-off-by: Kaushik Chatterjee <kaushik.chatr@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [33adfb3](https://github.com/vllm-project/vllm/commit/33adfb3a5d32c7e1367051bc2c3c7431957ea277)

- **作者**: Yuhao Zhang
- **时间**: 2026-12-17T06:09:13Z
- **提交信息**: [Bugfix][Model] Initialize marker embeddings for Qwen3.5 encoder-only pruning (#73785)

Signed-off-by: zhangyh596 <2165911438@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1245441](https://github.com/vllm-project/vllm/commit/124544149d2b97548cbac09ded95dbe51da9255f)

- **作者**: sychen52
- **时间**: 2026-12-17T06:00:41Z
- **提交信息**: [Attention][MLA] Add NVFP4 KV cache for dense MLA with FlashInfer Cake decode (#63203)

Signed-off-by: Shiyang Chen <shiychen@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7e8f6e5](https://github.com/vllm-project/vllm/commit/7e8f6e57bac5df2e1e24c1e471c76a024753f53d)

- **作者**: Ganesh R
- **时间**: 2026-12-17T05:54:06Z
- **提交信息**: [CPU][Zen] Serve MXFP4 checkpoints through zentorch (#64429)

Signed-off-by: Ganesh R <ganeshr2@amd.com>
Signed-off-by: Ganesh R <Ganesh.R@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [8dfe1d6](https://github.com/vllm-project/vllm/commit/8dfe1d64c6065feb70fcdd2c9c96d37aed6e7735)

- **作者**: LeiYang
- **时间**: 2026-12-17T05:23:49Z
- **提交信息**: [MM] Support mm_device_do_normalize for ERNIE-4.5-VL (#73308)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [66fd2db](https://github.com/vllm-project/vllm/commit/66fd2db2bb6fd85c6319f364925e5f00a006f5ec)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-17T05:19:45Z
- **提交信息**: [MM] Support mm_device_do_normalize for the SigLIP2 NaFlex family (#73662)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [325637c](https://github.com/vllm-project/vllm/commit/325637cc94e7b4cb69e71472cec2949a132ec4de)

- **作者**: Avinash Paul
- **时间**: 2026-12-17T05:18:44Z
- **提交信息**: [ROCm][Disagg][CI] Add GLM-5.3 MXFP4 and Kimi-K3.1-Pro to MoRIIO model catalog (#72607)

Signed-off-by: avininjamay8 <avpaul@amd.com>
Co-authored-by: avininjamay8 <avpaul@amd.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [0b0af91](https://github.com/vllm-project/vllm/commit/0b0af914ca4c9fbd2fcb7df355127b362ecded0d)

- **作者**: Or Ozeri
- **时间**: 2026-12-17T05:14:25Z
- **提交信息**: [KV Offload] Make tiering lookup read-only and admit promotions against shared primary space (#74371)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [96b3e5a](https://github.com/vllm-project/vllm/commit/96b3e5ae7fb767feb9fc138422754c827a0eaafb)

- **作者**: Jungjun Hur
- **时间**: 2026-12-17T05:13:33Z
- **提交信息**: [Bugfix][EPLB] Relocate expert when all underfilled GPUs hold target in lpt_2d._plan_layer (#75078)

Signed-off-by: jjhur <soss3264@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [96ffb14](https://github.com/vllm-project/vllm/commit/96ffb1458167c439633d63d7b8b1f4cb39029997)

- **作者**: Stephen Bates
- **时间**: 2026-12-17T05:11:03Z
- **提交信息**: [Feature][KV Offload][ROCm] Add hipFile backend to FSOffloadingSpec (#71409)

Signed-off-by: Stephen Bates <sbates@raithlin.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [18c707c](https://github.com/vllm-project/vllm/commit/18c707c36722c10bd8ef973533befe29a2dab018)

- **作者**: wang.yuqi
- **时间**: 2026-12-17T05:08:47Z
- **提交信息**: [Frontend] Unify chat template kwargs resolution across entrypoints (#74852)

Signed-off-by: wang.yuqi <yuqi.wang@daocloud.io>

### [6b5f943](https://github.com/vllm-project/vllm/commit/6b5f9435bee7b3a2ec187fb79251f28711980432)

- **作者**: caozuoba
- **时间**: 2026-12-17T04:29:56Z
- **提交信息**: [Perf][Core][KV Connector] Sort allocated KV blocks in ascending order when KV connector is enabled (#74129)

Signed-off-by: hdj <1293066020@qq.com>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Antigravity <antigravity@google.com>

### [b8804a7](https://github.com/vllm-project/vllm/commit/b8804a7735a6a8b34d65cd5b3e02e4b0624ab8c0)

- **作者**: ChangLi811
- **时间**: 2026-12-17T04:22:45Z
- **提交信息**: [Bugfix][ROCm][MoRIIO] WRITE: select sliding-window prompt spans with speculative decoding (#73566)

Signed-off-by: Chang Li <Chang.Li@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [21ff1f0](https://github.com/vllm-project/vllm/commit/21ff1f03fb66a18de811ff0864d8aeeac5f97329)

- **作者**: zhihangwu
- **时间**: 2026-12-17T04:22:40Z
- **提交信息**: [Bugfix][Model] Pin Beam Triton reduction configs under VLLM_BATCH_INVARIANT=1 (#72734)

Signed-off-by: ZhihangWu <747026782@qq.com>
Signed-off-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>
Signed-off-by: zhihangwu <747026782@qq.com>
Co-authored-by: quanyuan <2632258946@qq.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [c53584c](https://github.com/vllm-project/vllm/commit/c53584c5214f3d0b41b9f83167bce04294285cb6)

- **作者**: Chao-Ju Chen
- **时间**: 2026-12-17T03:54:43Z
- **提交信息**: [MM] Support mm_device_do_normalize for Granite 4 Vision (#74859)

Signed-off-by: RickyChen / 陳昭儒 <ricky.chen@infinirc.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [eaedfb4](https://github.com/vllm-project/vllm/commit/eaedfb42d11eb4affb22e13f5814b30022f906ca)

- **作者**: yhcheong (vllmellm)
- **时间**: 2026-12-17T03:49:55Z
- **提交信息**: [Bugfix][ROCm] Refuse an fp8 KV cache on rope-free sparse MLA models (#72981)

Signed-off-by: vllmellm <vllm.ellm@embeddedllm.com>
Co-authored-by: TJian <tunjian.tan@embeddedllm.com>

### [0e10d76](https://github.com/vllm-project/vllm/commit/0e10d76774d61b61ddbcdcb6d97d4317b2278b32)

- **作者**: Zheng Gong
- **时间**: 2026-12-17T03:13:16Z
- **提交信息**: [Recipe][ROCm] Qwen4-35B-A3B: prefill CUDA graphs and probabilistic MTP drafts for agentic traffic on MI355X (#73077)

Signed-off-by: ZhengGong-amd <zgong@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [905e7a6](https://github.com/vllm-project/vllm/commit/905e7a6cbab0cea11c366c7466df2c6a9e34bed9)

- **作者**: Zheng Gong
- **时间**: 2026-12-17T03:13:00Z
- **提交信息**: [Recipe][ROCm] Qwen4-35B-A3B: capture prefill CUDA graphs up to 8192 tokens on MI355X (#74463)

Signed-off-by: ZhengGong-amd <zgong@amd.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>

### [69e14ee](https://github.com/vllm-project/vllm/commit/69e14ee402c54f3d26c2be665f873d40aedbc462)

- **作者**: Walter Beller-Morales
- **时间**: 2026-12-17T02:58:51Z
- **提交信息**: [Frontend] return 422 for bad image url inputs (#74428)

Signed-off-by: Walter Beller-Morales <walter.beller.morales@gmail.com>

### [774edad](https://github.com/vllm-project/vllm/commit/774edad464fa88c385a673e9467b7bee82d3b69e)

- **作者**: aoshen02
- **时间**: 2026-12-17T02:51:24Z
- **提交信息**: [RL][AuxOutput] Add FIELD_BINDERS registry and hidden_states object delivery (#73414)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [124580b](https://github.com/vllm-project/vllm/commit/124580b75b3a566506360a762409194b7fede2e0)

- **作者**: Misha Goin
- **时间**: 2026-12-17T02:42:54Z
- **提交信息**: [Build] Bump humming-kernels to 0.1.21.post1 (#74834)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0f223f5](https://github.com/vllm-project/vllm/commit/0f223f5ba7ce7661a916652853ea85a13c9a14dc)

- **作者**: Yifei Wang
- **时间**: 2026-12-17T02:18:54Z
- **提交信息**: [Refactor][KV Connector] Use KV cache placement and registration ranges from core (#73203)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Antigravity <antigravity@google.com>

### [ce1d4d2](https://github.com/vllm-project/vllm/commit/ce1d4d2c7ab4f3656bd7dd82a17e272fb0000dc8)

- **作者**: 王金旭
- **时间**: 2026-12-17T02:18:03Z
- **提交信息**: [Bugfix][Perf][KV Connector][Mooncake] Unblock ready KV sends from sender worker HoL (#70461)

Signed-off-by: wjinxu <105263726+wjinxu@users.noreply.github.com>

### [68f31cf](https://github.com/vllm-project/vllm/commit/68f31cfd77dc916122029f9d26e7046598f1d0b8)

- **作者**: Adi
- **时间**: 2026-12-17T02:14:26Z
- **提交信息**: [Bugfix][EC] Scope ECCPUConnector tombstones to active in-flight readers (#74753)

Signed-off-by: Adiiii-i <aadis9028@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9ccb096](https://github.com/vllm-project/vllm/commit/9ccb0961074f804ac2ee55ae4cfa8cfb3db3cd24)

- **作者**: Wooseok Shin
- **时间**: 2026-12-17T02:13:27Z
- **提交信息**: [Bugfix] Do not initialize CUDA when importing Qwen3.5 models (#74099)

Signed-off-by: wooseok-shin <wsshin95@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9b353b7](https://github.com/vllm-project/vllm/commit/9b353b77168db9aca1685cc63703dd61eab1d82b)

- **作者**: Dario Albers
- **时间**: 2026-12-17T02:02:53Z
- **提交信息**: [Quantization][Online] Add `quantization_config.lm_head` and `draft_lm_head` (#69574)

Signed-off-by: riceharvest <myappleiddarimaan@gmail.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: mgoin <mgoin64@gmail.com>

### [aa56d5e](https://github.com/vllm-project/vllm/commit/aa56d5ed839bdea9bce69bc1065e38ab6cb55255)

- **作者**: zofia
- **时间**: 2026-12-17T02:01:18Z
- **提交信息**: [XPU][Kernel] Enable RowWiseTorchFp8LinearKernel on XPU (#74202)

Signed-off-by: Zhu, Zufang <zufang.zhu@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0887330](https://github.com/vllm-project/vllm/commit/088733038762454e672803452f13ad4ca2dcb60d)

- **作者**: Nick Hill
- **时间**: 2026-12-17T01:59:14Z
- **提交信息**: [Perf] Hierarchical shared-memory + Gloo P2P CPU all-reduce with futex waits (#74376)

Signed-off-by: Xinyuan Chen <fenchenxinyuan@foxmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Xinyuan Chen <fenchenxinyuan@foxmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [7345dfc](https://github.com/vllm-project/vllm/commit/7345dfcd0b93db0b30106119d9dee7f79e1a9ec2)

- **作者**: Nick Hill
- **时间**: 2026-12-17T01:14:33Z
- **提交信息**: [Bugfix][KV Connector] Transfer the sliding-window blocks that MTP retains (#75094)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cc92d49](https://github.com/vllm-project/vllm/commit/cc92d4929b2833b575a56eea7971d8618f4780eb)

- **作者**: Jonguk Cheong
- **时间**: 2026-12-17T00:52:44Z
- **提交信息**: [Bugfix][KV Offload] Cover the MTP-retained tail in sliding-window hits and retention (#70117)

Signed-off-by: Jonguk Cheong <jdal3031@snu.ac.kr>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>

### [d77f1de](https://github.com/vllm-project/vllm/commit/d77f1de36b8e98c21efd888b91b022779a55cf52)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-17T00:52:27Z
- **提交信息**: [XPU] Remove UVA view workaround for empty/non-pinned tensors (#74462)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>

### [611d47b](https://github.com/vllm-project/vllm/commit/611d47bf6d469a866f617bf182407bb3f208182c)

- **作者**: belonghim
- **时间**: 2026-12-17T00:46:27Z
- **提交信息**: [Frontend] Keep platform plugins on the Python frontend under auto (#74660)

Signed-off-by: belonghim <belonghim@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d454716](https://github.com/vllm-project/vllm/commit/d4547165dba953b0725d7b93330122d8265388c3)

- **作者**: Xinyu Chen
- **时间**: 2026-12-17T00:19:15Z
- **提交信息**: [XPU] Integrate optional DeepKLOX op bindings for mHC, sparse MLA, and MXFP4 indexer (#74575)

Signed-off-by: Xinyu Chen <xinyu1.chen@intel.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9ca5aca](https://github.com/vllm-project/vllm/commit/9ca5aca384df9fb6f45f9a538de01447b8f6e1b1)

- **作者**: Robert Esclapez
- **时间**: 2026-12-17T00:08:47Z
- **提交信息**: [ROCm][Kernel] Run W4A16 linear layers on hipBLASLt through AITER (#70148)

Signed-off-by: Robert Esclapez Garcia <robert.garcia@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-18
**监控日期**: 2026-12-17
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8364
- **最后更新**: 2026-12-17T19:55:14Z

## 提交统计

- **昨日提交总数**: 28
- **提交者数量**: 21
- **主要提交者**: kunkun, Bo Xu, yeyida

## AI分析总结

### 一、主要更新类型分布
1. **性能优化**（约40%）：涉及多款核心模型（如Vidu S3、Qwen-Image-2.1、LingBot-World、MiniCPM-o 4.5）的推理加速、量化融合与延迟降低。
2. **Bug修复与CI/Build优化**（约35%）：修复ffmpeg子进程泄漏、ROCm挂起、NCCL默认设置等问题，并扩展CI测试覆盖与pre-commit检查。
3. **功能新增与模型支持**（约20%）：集成新模型（如Step-Audio2、ABot-World 0.5、Invoker-Render），并新增SAIL PPU硬件支持。
4. **核心架构重构与文档**（约5%）：Diffusion模块引入统一权重加载与事务性启动机制，修正文档错误。

### 二、关键变更与项目方向关联
- **全模态性能与稳定性强化**：提交集中在音频、视频、图像等多模态模型的推理优化（如GELU融合、对称内存启用），直接响应项目“快速、低成本”目标。对Mi300/Ascend A3等硬件的适配（如HCCL AIV配置）提升了跨平台服务能力。
- **核心系统健壮性提升**：Diffusion模块的统一权重加载、事务性回滚机制（RFC 01-3/5/6）标志着架构向更可控、可扩展的方向演进，为复杂模型部署提供安全保障。
- **开发流程与测试完善**：CI扩展（如VoxCPM2 E2E测试、pre-commit覆盖共享API）和失败日志保留功能，增强了项目维护性与可持续性。

### 三、对项目的影响与潜在意义
- **短期**：直接改善生产环境稳定性（如修复挂起、内存泄漏）和关键模型性能，提升用户体验。
- **中长期**：新模型与硬件支持拓宽了应用场景；Diffusion架构重构为后续功能（如动态图、混合并行）奠定基础，可能降低全模态模型的服务成本。

### 四、值得关注的技术点
1. **跨模态量化融合**（如W4A8激活量化）与**流式权重加载**（MiniMax-H3的mmap机制），体现高效资源利用。
2. **硬件感知优化**：ROCm MI300、Ascend A3的针对性修复与对称内存启用，展示对异构硬件的深度适配。
3. **事务性启动与回滚**（Diffusion模块）：通过设计模式提升系统容错能力，是核心架构的关键改进。
4. **自动化测试强化**：CI中引入硬件特定测试与共享API检查，反映项目对工程质量的重视。

### 五、对项目发展的推动作用
基于README定义的“简易、快速、低成本的全模态服务”愿景，这批提交通过**扩展模型生态**（新增多款模型）、**提升核心性能**（降低延迟、优化量化）、**加强稳定性**（修复挂起与内存问题）和**完善基础设施**（CI/Build增强），显著增强了项目的实用性和可靠性。特别是Diffusion架构重构与硬件适配，直接支撑了“低成本”目标——通过更高效的资源利用和跨平台兼容性，降低部署门槛。这些变更使vllm-omni在全模态推理服务领域更具竞争力，为吸引社区贡献和商业应用创造了有利条件，整体推动项目向成熟、易用的生产级平台演进。

## 详细提交记录

### [4f3ac3d](https://github.com/vllm-project/vllm-omni/commit/4f3ac3d853a0a9c44275cc7b36220a2139802091)

- **作者**: Hniii98
- **时间**: 2026-12-17T19:55:37Z
- **提交信息**: [Model][Step-Audio2] Update Step-Audio2 examples for Base and Think (#12342)

Signed-off-by: Hniii98 <752608928@qq.com>

### [9b5bff8](https://github.com/vllm-project/vllm-omni/commit/9b5bff8492dc7b0170a2f49120fa1a1decdf8278)

- **作者**: lm10-arg
- **时间**: 2026-12-17T19:12:55Z
- **提交信息**: [Bug][CI/Build] Close stdin for the remaining ffmpeg/ffprobe subprocesses (#12520)

Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [815b4f9](https://github.com/vllm-project/vllm-omni/commit/815b4f99dfbd69e1a6a1b8da816b53f9a8015e93)

- **作者**: kunkun
- **时间**: 2026-12-17T18:16:25Z
- **提交信息**: [Model] Fuse GELU into Vidu S3 W4A8 activation quantization (#12052)

Signed-off-by: kunkunblueberry <kunkunblueberry@gmail.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [935855f](https://github.com/vllm-project/vllm-omni/commit/935855fff71935ac67df236fc0140d434835587b)

- **作者**: lm10-arg
- **时间**: 2026-12-17T18:11:04Z
- **提交信息**: [CI/Build][ROCm] Fix the silent OmniInteract MI300 hang and restore its perf run (#12157)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [30dfba2](https://github.com/vllm-project/vllm-omni/commit/30dfba221fd1cfb050fca46cc5ae14c7728e1e06)

- **作者**: MuweiZ
- **时间**: 2026-12-17T16:16:57Z
- **提交信息**: [Model] MiniMax-H3: [3/N] Stream the text encoder from disk via one-shot checkpoint-mmap backing (#10937)

Signed-off-by: MuweiZ <50815423+MuweiZ@users.noreply.github.com>
Co-authored-by: WeiQing Chen <40507679+david6666666@users.noreply.github.com>

### [a44d573](https://github.com/vllm-project/vllm-omni/commit/a44d573f8147f2328cb1ce68972054b034ce2b4c)

- **作者**: y-null
- **时间**: 2026-12-17T14:50:52Z
- **提交信息**: [Model] Retain up to two earlier media spans in MiniCPM-o 4.5 duplex KV (#11868)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [7bf13a8](https://github.com/vllm-project/vllm-omni/commit/7bf13a8398b7288a02ebd3b982794ee76525b6e2)

- **作者**: y-null
- **时间**: 2026-12-17T14:31:59Z
- **提交信息**: [Bugfix][Nemotron] Restore batched VoiceChat duplex perception on MRv2 (#12507)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: White Jonas <115563639+WhiteJonas@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [d7b9494](https://github.com/vllm-project/vllm-omni/commit/d7b94943560a38ab01fd2b2f0a3b5c841550ebb1)

- **作者**: y-null
- **时间**: 2026-12-17T14:03:42Z
- **提交信息**: [Perf][Ascend] Reduce MiniCPM-o 4.5 Turn latency on two devices (#12242)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [8fbcb3a](https://github.com/vllm-project/vllm-omni/commit/8fbcb3afb037439455bc44c37fcfa8313e7fe623)

- **作者**: Anjie Hou
- **时间**: 2026-12-17T13:38:35Z
- **提交信息**: [Core][Diffusion] Dispatch unified weight loading in the worker and runner (RFC 01-6) (#11434)

### [25364ba](https://github.com/vllm-project/vllm-omni/commit/25364baf829ae34bdebc01c481d64fde62d62448)

- **作者**: Anjie Hou
- **时间**: 2026-12-17T13:29:54Z
- **提交信息**: [Core][Diffusion] Add transactional unified weight startup and rollback (RFC 01-5) (#11433)

### [30fd6e6](https://github.com/vllm-project/vllm-omni/commit/30fd6e654bf4f0e3348c937ce5a3302e1988afd5)

- **作者**: NATURE
- **时间**: 2026-12-17T11:43:52Z
- **提交信息**: [Model][Benchmark] Measure MiniCPM-o 4.5 audiovisual unit deadlines in Omni-DuplexEval (#12244)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [75acae6](https://github.com/vllm-project/vllm-omni/commit/75acae60659a4fd0aa039fc2c671be792dd20dcf)

- **作者**: NATURE
- **时间**: 2026-12-17T11:38:58Z
- **提交信息**: [Frontend][Benchmark] Report per-reply audio real-time factor in Omni-DuplexEval (#12243)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [a2f28fd](https://github.com/vllm-project/vllm-omni/commit/a2f28fd69e1a76a3711cc4796033e0a45c499088)

- **作者**: Zeng Chuang
- **时间**: 2026-12-17T11:26:50Z
- **提交信息**: [CI/Build] Retain failed MOSS speech audio in the weekly L4 step (#11906)

Signed-off-by: Zeng Chuang <zengchuang3@huawei.com>
Signed-off-by: zengchuang <zengchuang3@huawei.com>

### [e75e2ee](https://github.com/vllm-project/vllm-omni/commit/e75e2ee5f9a247767d8a5548949b759493411a12)

- **作者**: Anjie Hou
- **时间**: 2026-12-17T09:38:25Z
- **提交信息**: [Core][Diffusion] Add unified offload query coexistence and execution facts (RFC 01-3) (#11332)

Signed-off-by: specture724 <specture724@gmail.com>

### [c4f4058](https://github.com/vllm-project/vllm-omni/commit/c4f4058c03c541e49a485a8b88cb4bef43cb73c6)

- **作者**: Bo Xu
- **时间**: 2026-12-17T09:08:36Z
- **提交信息**: Run MiniMax H3 text encoder by using Independent Stage Execution (#10674)

Signed-off-by: Bo Xu <601450868@qq.com>
Signed-off-by: levinener <1473572058@qq.com>
Signed-off-by: levinener <liwenxuan@yinwang.com>
Co-authored-by: levinener <1473572058@qq.com>
Co-authored-by: levinener <liwenxuan@yinwang.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [7451c71](https://github.com/vllm-project/vllm-omni/commit/7451c71b5d28dc3b3ef78e327db8eb0c1221c8d7)

- **作者**: dengyunyang
- **时间**: 2026-12-17T06:54:14Z
- **提交信息**: [CI/Build][Ascend] Enable symmetric memory in HunyuanImage 3.0 A3 benchmarks (#12448)

Signed-off-by: dengyunyang <584797741@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [b159440](https://github.com/vllm-project/vllm-omni/commit/b159440de60863d733a802ac01ffed366f76b685)

- **作者**: DarkMatter
- **时间**: 2026-12-17T06:25:08Z
- **提交信息**: [CI/Build][NPU] Add VoxCPM2 E2E test on Ascend A3 (#9930)

Signed-off-by: DarkMatter9527 <1376576122@qq.com>
Signed-off-by: Weiming Liao <fayespica@outlook.com>
Co-authored-by: Weiming Liao <fayespica@outlook.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [60c93e7](https://github.com/vllm-project/vllm-omni/commit/60c93e79b4dd463dc2e445b34e0559ad8ad58196)

- **作者**: wangyu
- **时间**: 2026-12-17T06:05:06Z
- **提交信息**: [CI/Build] Extend pre-commit for pipeline and shared APIs (#12253)

Signed-off-by: yenuo26 <53896905+yenuo26@users.noreply.github.com>

### [f046f75](https://github.com/vllm-project/vllm-omni/commit/f046f754a0b147a232c3e4b1c60f5ab0f93de409)

- **作者**: Wang Qiankun
- **时间**: 2026-12-17T04:48:14Z
- **提交信息**: [Bugfix][Diffusion] Restore NCCL by default for Qwen-Image-2.1 CUDA Ulysses (#12374)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>

### [f925a02](https://github.com/vllm-project/vllm-omni/commit/f925a024d6eb30caa43772630fd3fa7e320dc518)

- **作者**: Wang Qiankun
- **时间**: 2026-12-17T04:21:16Z
- **提交信息**: [Model] Speed up Qwen-Image-2.1-Turbo BF16 inference on CUDA (#12277)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>

### [7249fc3](https://github.com/vllm-project/vllm-omni/commit/7249fc35c4eef4fc46acc0f42b67ee7f9b5f48d3)

- **作者**: R0CKSTAR
- **时间**: 2026-12-17T04:14:15Z
- **提交信息**: [Perf][MUSA] Speed up Vidu S3 backbone and refiner INT8 projections (#12248)

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

### [ddb644a](https://github.com/vllm-project/vllm-omni/commit/ddb644a2d157af48fbddad33ca4e112cd8918763)

- **作者**: Zhou Taichang
- **时间**: 2026-12-17T03:14:51Z
- **提交信息**: [Model] Optimize LingBot-World streaming on two and four SM90 GPUs with clean KV (#12116)

Signed-off-by: Zhou Taichang <78459970+tzhouam@users.noreply.github.com>

### [abf7cbe](https://github.com/vllm-project/vllm-omni/commit/abf7cbe70b8a393b3976f512ffccf94ca5505b6d)

- **作者**: psv666
- **时间**: 2026-12-17T03:10:47Z
- **提交信息**: [Hardware][Ascend] Default Qwen3-Omni Thinker TP2 to HCCL AIV on A3 piecewise graphs (#12247)

Signed-off-by: psv666 <2693925048@qq.com>
Co-authored-by: NATURE <wzliu@connect.hku.hk>

### [d12bdda](https://github.com/vllm-project/vllm-omni/commit/d12bddafc2ba560aa2ff522da280e68d25f7d553)

- **作者**: billdingdf
- **时间**: 2026-12-17T02:14:59Z
- **提交信息**: [Hardware][SAIL] Support SAIL PPU vllm-Omni (#10993)

Signed-off-by: 鼎丰 <billding.df@alibaba-inc.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [03d8d75](https://github.com/vllm-project/vllm-omni/commit/03d8d756310a7eff049e7c428217127705a8df87)

- **作者**: chickeyton
- **时间**: 2026-12-17T02:08:58Z
- **提交信息**: [Bugfix] Honor ModelScope cache in DFX model resolution (#12334)

Signed-off-by: chickeyton <ngton2014@gmail.com>

### [32a3cc3](https://github.com/vllm-project/vllm-omni/commit/32a3cc307fe520041e32398bae64489ba2740525)

- **作者**: yeyida
- **时间**: 2026-12-17T01:36:26Z
- **提交信息**: [skip ci][Doc] Fix Cache-DiT table and stale test references (#11824)

Signed-off-by: yeyida <32807987+yeyida@users.noreply.github.com>

### [86bad10](https://github.com/vllm-project/vllm-omni/commit/86bad10d1cf88f93ce1f77d3f0b30e0a8b968813)

- **作者**: Yuanbing Zhu
- **时间**: 2026-12-17T01:11:22Z
- **提交信息**: [Model] ABot-World 0.5 Iris prompt switch, skills and text-action keys (#11271)

Signed-off-by: zjli2013 <leezhengjiang@126.com>
Signed-off-by: zyuanbing <zhuyuanbing1021@icloud.com>
Co-authored-by: zjli2013 <leezhengjiang@126.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [328ca02](https://github.com/vllm-project/vllm-omni/commit/328ca023007d6827fe7a0bfab4eab4e25443a0c4)

- **作者**: Tianzhu
- **时间**: 2026-12-17T01:10:24Z
- **提交信息**: [Model] Integrate and optimize Invoker-Render (#11084)

Signed-off-by: wtz2333 <2955110911@qq.com>

---
