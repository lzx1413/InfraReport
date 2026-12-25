# GitHub Stars 合并报告 - 2026-12-24

**合并日期**: 2026-12-25
**监控日期**: 2026-12-24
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


**报告日期**: 2026-12-25
**监控日期**: 2026-12-24
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2357
- **最后更新**: 2026-12-24T06:04:51Z

## 提交统计

- **昨日提交总数**: 12
- **提交者数量**: 7
- **主要提交者**: 帅喆, Coach257, Joel

## AI分析总结

## VeOmni 昨日提交总结

### 1. 主要更新类型
- **功能新增（约 7 项）**：新模型/硬件/训练能力支持
- **性能优化（约 4 项）**：训练指标归约、梯度裁剪跳过、负载均衡
- **Bug 修复（约 4 项）**：量化精度、数据管线、视频预处理对齐
- **重构与工程维护**：CI、依赖升级、协作规范

### 2. 关键变更点及与项目方向的关系
- **DeepSeek-V4.1 全面适配**（提交 1、4、5、10）：覆盖模型加载、CANN 压缩器、FP4/FP8 导出量化修复、多模态工具调用训练，直接呼应项目"Scaling Any Modality Model Training"的核心目标，扩展对前沿 MoE 大模型的支持。
- **Ascend 华为算力深度整合**（提交 1、2、4）：新增 Ascend 950 kernel、Hyper MegaMoE 后端、CANN 算子，体现项目面向国产硬件生态的分布式训练布局。
- **训练性能与效率优化**（提交 3、6、7）：H100 上 occupancy-aware 的负载均衡 loss 前向归约、训练指标 coalesce 归约、跳过禁用的梯度裁剪，均属于"Model-Centric Distributed Recipe Zoo"中分布式训练配方的持续打磨。
- **精度修复**（提交 5）：导出量化前将 FP32 master weights 转 BF16，保证量化正确性。
- **工程健康度**（提交 9、11）：transformers 升级至 5.27.0、禁用 CodeRabbit 自动审查并新增 AGENTS.md。

### 3. 对项目的影响和潜在意义
- 大幅降低用户在 DeepSeek-V4.1 + Ascend 环境下训练多模态模型的门槛，强化"any modality × any hardware"的通用性。
- 性能优化直接减少训练开销，提升大规模分布式场景的吞吐。
- 粘合度修复（参数重复传递、patch_size 对齐）提升数据管线健壮性。
- 依赖与 CI 调整保障长期可维护性。

### 4. 值得关注的技术点
- **TileLang QAT 与 Triton kv_round**：融合/量化核函数在新后端上的实现。
- **occupancy-aware forward reduction**：基于 SM 占用率优化负载均衡 loss 的通信/计算重叠策略。
- **mHC pre-mix ops**：DeepSeek 系列特有的多头压缩前混合算子。
- **FP32→BF16 master weight 转换时机**：量化导出链路中精度管理的关键细节。
- 多个提交由 Grok Build / Cursor Agent 协作生成，反映 AI 辅助开发在该仓库的常态化。

### 5. 结合 README 背景对项目发展的影响
README 强调 VeOmni 通过"模型中心的分布式配方库"支撑任意模态模型训练。本批提交显示项目正沿三条主线推进：**(a)** 持续拥抱最新模型（DeepSeek-V4.1）与最新算力（Ascend 950、H100）；**(b)** 精细化分布式训练 recipe 的性能与精度；**(c)** 工程基础设施的规范化。这些提交共同巩固了 VeOmni 作为"多模态 × 多硬件"训练中枢的定位，使其从通用框架向生产级、国产算力友好的解决方案演进，对希望在昇腾与英伟达平台上同时训练前沿多模态模型的团队具有较高实用价值。

以上即为昨日全部 12 项提交的综合分析，本节到此结束。

## 详细提交记录

### [18973f4](https://github.com/ByteDance-Seed/VeOmni/commit/18973f4093802bc9236d22e9263591254651364a)

- **作者**: Joel
- **时间**: 2026-12-24T12:45:38Z
- **提交信息**: [model, dist, ops, config] feat: support DeepSeek-V4.1, Ascend 950 kernels, TileLang QAT, and Triton kv_round (#1686)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [0b4e1ba](https://github.com/ByteDance-Seed/VeOmni/commit/0b4e1ba95e685592435001a0fe23cf74633280f4)

- **作者**: Cui-yshoho
- **时间**: 2026-12-24T09:38:10Z
- **提交信息**: [ops] feat: add optional Hyper MegaMoE backend for Ascend (#1545)

### [d2bb3e6](https://github.com/ByteDance-Seed/VeOmni/commit/d2bb3e666642b7680056aebe898c8f51a9391f06)

- **作者**: zhangxin.zzzzz
- **时间**: 2026-12-24T09:19:38Z
- **提交信息**: [ops, perf] feat: occupancy-aware forward reduction for load-balancing loss on H100 (#960)

Co-authored-by: zhangxin.zzzzz <zhangxin.zzzzz@bytedance.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [5412b98](https://github.com/ByteDance-Seed/VeOmni/commit/5412b98fecfdc4f6cc24d9e3578a17de8ac2c2b5)

- **作者**: 帅喆
- **时间**: 2026-12-24T08:20:10Z
- **提交信息**: [ops, model, config, docs] feat: add Ascend CANN DeepSeek-V4.1 compressor and mHC pre-mix ops (#1680)

### [392cbbc](https://github.com/ByteDance-Seed/VeOmni/commit/392cbbc9227d5a17b6e1c55517ac87715309845f)

- **作者**: Coach257
- **时间**: 2026-12-24T08:08:01Z
- **提交信息**: [omni, model] fix: cast FP32 master weights to BF16 before DeepSeek-V4.1 FP4/FP8 export quantization (#1700)

### [1b42d3a](https://github.com/ByteDance-Seed/VeOmni/commit/1b42d3ae6362792915955a4b21fdc7a418d95092)

- **作者**: zhangxin.zzzzz
- **时间**: 2026-12-24T07:53:45Z
- **提交信息**: [trainer, perf] refactor: coalesce train metric reductions (#942)

Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>

### [bea7cbb](https://github.com/ByteDance-Seed/VeOmni/commit/bea7cbb88ba5bb66f897a8a9cc2838982d1ac2d5)

- **作者**: zhangxin.zzzzz
- **时间**: 2026-12-24T06:04:43Z
- **提交信息**: [dist, perf] feat: skip disabled grad clipping (#939)

Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>

### [f31fbaa](https://github.com/ByteDance-Seed/VeOmni/commit/f31fbaaf7dd3ead915cc24acfc64f97288ba66f5)

- **作者**: JunlinChen2002
- **时间**: 2026-12-24T06:04:18Z
- **提交信息**: [data] fix: avoid passing use_audio_in_video twice in dit_online (#1697)

### [7482f26](https://github.com/ByteDance-Seed/VeOmni/commit/7482f263b84f724a51689428c37f36b724068d3c)

- **作者**: Bin Jia
- **时间**: 2026-12-24T04:08:30Z
- **提交信息**: [agent, docs] refactor: disable CodeRabbit auto-review and add tests/AGENTS.md (#1663)

### [9e6cb71](https://github.com/ByteDance-Seed/VeOmni/commit/9e6cb71714a4b08e58bf44a41b6c57144b34dd0a)

- **作者**: Coach257
- **时间**: 2026-12-24T04:06:01Z
- **提交信息**: [omni, model, data, config, docs] feat: add multimodal tool-use training support for DeepSeek-V4.1 (#1653)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [5984ec3](https://github.com/ByteDance-Seed/VeOmni/commit/5984ec376e52b567a6902f23fc288f70017848c5)

- **作者**: Coach257
- **时间**: 2026-12-24T03:53:00Z
- **提交信息**: [model, docker, docs, ci] chore: upgrade transformers pin from 5.24.1 to 5.27.0 (#1579)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [789c7bc](https://github.com/ByteDance-Seed/VeOmni/commit/789c7bc662072f6f98b933e23a0bc8a1f7e9b686)

- **作者**: Coach257
- **时间**: 2026-12-24T03:50:20Z
- **提交信息**: [model] fix: align Wan VideoProcessor spatial scale factor with patch_size (#1674)

Co-authored-by: Grok Build <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-25
**监控日期**: 2026-12-24
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3114
- **最后更新**: 2026-12-24T15:12:10Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 2
- **主要提交者**: Musisoul, Bilang ZHANG

## AI分析总结

# ModelTC/LightX2V 昨日提交分析

## 1. 主要更新类型

本次提交涵盖**功能新增**（Intel B70 FP8 推理、Ideogram-4.6-dev 文生图）、**代码重构**（工具函数简化）、**文档/Skill 更新**（提示词增强与请求校验规范）三大类型，功能扩展与工程质量并重。

## 2. 关键变更点与项目方向

- **MiniMax-H3-Causal FP8 推理支持（Intel B70）**：延续 LightX2V 作为轻量级视频/图像生成推理框架的核心使命——不断扩展硬件适配（从主流 GPU 到 Intel 数据中心卡）和量化精度支持（FP8），降低推理门槛。
- **Ideogram-4.6-dev 支持**：新增文生图与图像编辑能力，表明项目正从视频生成向**多模态图像生成**方向拓展，覆盖更广的创作场景。
- **共享工具函数重构**：简化公共代码，提升代码库可维护性，为持续增长的功能模块降低耦合。
- **Skills 更新**：明确 runner 布局、提示词增强流程和请求校验规范，统一测试/验证框架，减少启动脚本中的冗余环境覆盖，体现工程标准化意识。

## 3. 对项目的影响和潜在意义

- **硬件生态扩展**：Intel B70 支持意味着 LightX2V 可服务更多异构计算环境，提升在企业级部署中的竞争力。
- **模型覆盖度提升**：Ideogram 加入后，项目的模型矩阵更加完整，吸引更多图像生成用户。
- **工程质量改善**：重构与 Skill 规范化将减少后续贡献者的上手成本，有助于社区健康发展。
- **量化推理深化**：FP8 支持的持续推进表明项目在"轻量高效"路线上不断深化，符合其定位。

## 4. 值得关注的技术点

- **FP8 在非 NVIDIA 硬件上的落地**：Intel B70 的 FP8 推理实现涉及跨厂商量化适配，是技术难点。
- **提示词增强的标准化流程**：Skill 中要求"用相同最终提示词对比运行、计时写入本地报告"，体现了可复现性工程实践。
- **Runner 布局精简与模型名跨版本复用**：避免了多版本模型间的重复维护，是良好的架构设计。

## 5. 对项目发展的整体影响

结合 README 可知 LightX2V 是一个以轻量、高效为核心目标的生成式 AI 推理框架。本次提交在**横向扩展**（更多硬件、更多模型）和**纵向深化**（量化精度、工程规范）两个维度同时推进，既增强了框架的实用性和覆盖面，又通过重构和规范化为长期迭代奠定基础。这种"功能与质量并进"的节奏，有助于项目在竞争激烈的开源生成式 AI 推理生态中保持活力和用户黏性。总体而言，这些提交推动项目朝着更广泛硬件兼容、更丰富模型支持和更规范工程实践的方向稳步发展。

## 详细提交记录

### [964dc12](https://github.com/ModelTC/LightX2V/commit/964dc121b53072e801bcfeaa6a99576184ee271e)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-24T13:00:47Z
- **提交信息**: feat: support MiniMax-H3-Causal FP8 inference on Intel B70 (#1884)

### [0388604](https://github.com/ModelTC/LightX2V/commit/0388604bb6520a81ea248b71a79aa81ca3a0f254)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-24T10:05:38Z
- **提交信息**: refactor: simplify shared utilities (#1882)

### [1a60aed](https://github.com/ModelTC/LightX2V/commit/1a60aedec9b39c9cd891f3efebf15012506f51ed)

- **作者**: Musisoul
- **时间**: 2026-12-24T07:42:56Z
- **提交信息**: Skills: clarify runner layout, prompt enhancement and request validation (#1874)

Update support-new-model to keep runners small and reuse model names
across versions. Document external prompt enhancement, compare runs with
the same final prompt and keep timings in local reports.

Update remove-ai-code-smell to reuse framework validation and avoid
redundant environment overrides in launch scripts.

### [f9ecc4d](https://github.com/ModelTC/LightX2V/commit/f9ecc4d8500077b8c616a5c212b3f060a2354fc9)

- **作者**: Musisoul
- **时间**: 2026-12-24T07:42:41Z
- **提交信息**: Support Ideogram-4.6-dev for text-to-image generation and image editing (#1873)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-25
**监控日期**: 2026-12-24
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35186
- **最后更新**: 2026-12-25T00:28:09Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: Sayak Paul

## AI分析总结

# huggingface/diffusers 昨日提交分析

## 1. 主要更新类型

**重构（代码清理/依赖检查优化）**——将 Ideogram 相关代码中模块级别的 transformers 库检查移除，属于依赖管理与代码整洁度的优化。

## 2. 关键变更点及与项目整体方向的关系

- **模块级检查移除**：在 Python 模块导入时执行的 `import transformers` 或其可用性检测被删除，这意味着 Ideogram 模型相关代码不再在模块加载阶段强制要求 transformers 存在。
- **与项目方向的关系**：Diffusers 的核心设计哲学是提供模块化、可选依赖的推理框架。许多 pipeline（如 Stable Diffusion、SDXL 等）仅需 PyTorch 即可运行，而 transformers 是可选依赖。移除模块级检查符合项目**降低依赖门槛、提升安装灵活性**的长期方向，避免用户仅想使用 Diffusers 核心功能时因缺少 transformers 而报错。

## 3. 对项目的影响和潜在影响

- **用户体验提升**：未安装 transformers 的用户在导入 diffusers 包时不再因 Ideogram 模块而触发 ImportError 或相关警告，导入链路更干净。
- **代码健壮性增强**：若 transformers 后续版本变更了导入行为或 API 签名，模块级检查容易引入兼容性问题；将其延迟到实际调用时（或通过其他机制处理）降低了耦合风险。
- **维护负担减轻**：减少了一处需要与 transformers 版本演进保持同步的检查逻辑。

## 4. 值得关注的技术点

- **惰性导入（Lazy Import）策略**：Diffusers 生态中常见的模式是在 pipeline 内部函数中按需导入 transformers，而非在 `__init__.py` 或模块顶层导入。此提交延续了这一实践，值得注意的是 Ideogram pipeline 是否完整遵循了该模式，以及是否配套使用了 `requires_backends` 或 `is_transformers_available` 等运行时守卫。
- **PR #15721 的社区协作**：以 PR 编号提交，说明经过了社区 review 流程，变更虽小但经过验证。
- **兼容性边界**：需确认此变更是否会影响 `from diffusers import IdeogramPipeline` 的导入行为——如果 transformers 是该 pipeline 运行时必需的，检查应延迟到 pipeline 初始化而非完全移除。

## 5. 基于 README 项目背景的影响评估

Diffusers 是 Apache 2.0 许可的 HuggingFace 官方扩散模型库，目标是成为社区中扩散模型推理与训练的标准化基础架构。README 版权声明体现了 HuggingFace 对开源生态的长期维护承诺。

从项目发展角度看，此类看似微小的重构提交实际上对**库的可安装性、可维护性**至关重要。随着 Diffusers 持续集成越来越多的模型支持（如 Ideogram 这类较新的架构），每增加一个 pipeline 都可能引入新的依赖检查问题。系统性地清理模块级检查，确保**核心包保持轻量导入**，是支撑项目持续扩张模型覆盖范围的基础性工作。这类提交虽然不具备引人注目的新功能，但直接服务于项目作为**通用、低摩擦扩散模型推理框架**的核心定位，有助于吸引更多采用最小依赖安装策略的开发者加入社区。

## 详细提交记录

### [0fe91f0](https://github.com/huggingface/diffusers/commit/0fe91f0368fa636e43701120873fd4270a2e0915)

- **作者**: Sayak Paul
- **时间**: 2026-12-24T22:45:37Z
- **提交信息**: remove module-level transformers check from ideogram (#15721)

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-25
**监控日期**: 2026-12-24
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40180
- **最后更新**: 2026-12-25T02:14:58Z

## 提交统计

- **昨日提交总数**: 115
- **提交者数量**: 55
- **主要提交者**: Runkai Tao, Yu-Yun Chang, Miles (TsungWei) Chin

## AI分析总结

# SGLang 昨日提交合并总结（115 条）

## 一、主要更新类型分布

性能优化占比最高（约 41 条），其次为功能新增（约 22 条）、Bug 修复（约 29 条）、重构（约 8 条）、文档与 Cookbook（约 13 条）、CI/测试治理（约 16 条）。扩散（diffusion）与多模态相关提交形成最集中的投入方向。

## 二、关键变更

- **扩散与多模态全线加速**：VLM 请求特征段并行化、FP8 视觉编码器跨家族量化、prompt 分词与媒体加载重叠执行；扩散侧涵盖 Wan2.2 每头 Ulysses QK-norm+RoPE、KL VAE 融合与 bit-exact Triton 向量化、masked varlen attention 路由 cuDNN/FlashInfer、LTX2/zimage/sana 等模型的 QK-RoPE、RMSNorm、SwiGLU 内核融合，以及 VLA 分组、loader 策略共享等模块化重构（含一次回滚 #61057）。
- **低精度量化深化**：Blackwell RMSNorm+1x128 UE8M0 FP8 融合、SwiGLU FP8 扩展至 prefill 与 TP>1、FP4 KV cache 行选择性 decode 融合、per-token FP8 单遍寄存器分层优化、Gemma-4 KV 池内 FP8 cast 融合。
- **注意力内核与硬件适配**：MLA FP8 KV 支持非 2 次幂头维、SM12x FA4 TMA 栅栏、vendored FlashAttention-4 同步至 fa4-v4.0.0.beta43；覆盖 Blackwell、SM100/SM120、AMD gfx950/gfx1250、Ascend NPU（Mamba2、Paged Experts、sglang-npu 发布）、Intel Xeon/PPU、MLU DeepSeek 稀疏注意力等多后端。
- **PD 分离架构演进**：新增 Transport 控制面并迁移 Mooncake，bootstrap server 角色切换 rank 注销、AuxDataCodec 边界校验。
- **内存与服务稳定性**：`/dev/shm` 多模态特征字节上限、StreamingSession payload 限制、CI 主机内存 ≤25% RAM；服务层新增批处理 ITL 指标、reasoning_effort、流式 Tekken/meteorjson 支持。
- **工程与生态**：启动命令迁移至 `sglang serve`、CPU 测试 fork_ranks 提速、拒绝 mock-only 测试的 lint 扩展、多份 Cookbook（Ling、DeepSeek-V4.1、FLUX、Pi0.5 等）与 VLM 调优指南。

## 三、项目影响

1. **定位升级**：项目正从纯 LLM 推理框架成长为覆盖语言、视觉、扩散生成且跨芯片平台的统一生成式推理底座。
2. **性能天花板抬升**：内核融合、调度器 min-free-slots、权重流式上 GPU 等直接改善吞吐与首 token 延迟。
3. **可靠性铺垫**：内存上限与边界校验类修复降低生产 OOM/越界风险；回滚提交表明部分激进融合仍在权衡正确性。
4. **扩展点预留**：Transport 控制面抽象为接入更多 KV 传输后端提供基础。

## 四、值得关注的技术点

- **CuTe-DSL / Triton 双栈按算力分档**：Blackwell MXFP4 MoE 用 CuTe-DSL，SM86/SM89 路由 Triton packed decode。
- **确定性保证**：AMD MXFP4 MoE 走 AITER 确定性 fused_moe。
- **进程安全**：imageio ffmpeg 不再在 fork 子进程运行 Python，规避死锁；`memfd_create` 缺失时回退 libc。
- **AI 辅助开发常态化**：大量提交含 Claude、GPT、Copilot、Gemini、Grok 等 AI 协作者署名。

## 五、整体判断

SGLang 正沿"更快、更广、更稳"三轴推进：以深度量化与内核融合压榨单卡性能，以多模态/扩散与多后端生态拓宽支持面，以重构、CI 治理和文档夯实工程基础，为多模态生产部署与 Agent 类新负载的商业化奠定基础。

## 详细提交记录

### [15c835e](https://github.com/sgl-project/sglang/commit/15c835ee68eee8ce1fc2f07bead5df3578a9be07)

- **作者**: Mick
- **时间**: 2026-12-24T23:49:24Z
- **提交信息**: [Perf] VLM: Write a request's feature segments in parallel, off the tokenizer loop (#59345)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [eb4ccf9](https://github.com/sgl-project/sglang/commit/eb4ccf97aea62b454677d8d245068c594083266a)

- **作者**: Mick
- **时间**: 2026-12-24T23:46:21Z
- **提交信息**: [Doc] docs: Migrate python -m sglang.launch_server examples to sglang serve (#61279)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [909ce89](https://github.com/sgl-project/sglang/commit/909ce8948e3c1773bfc0886b05f5c2001390f9c2)

- **作者**: Mick
- **时间**: 2026-12-24T23:44:59Z
- **提交信息**: [Perf] vlm: Support FP8 vision encoder quantization across VLM families (#61143)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [9676cc4](https://github.com/sgl-project/sglang/commit/9676cc4eb5dcdfff87fba451534297fb2c687eba)

- **作者**: Aagam Sachin Bothara
- **时间**: 2026-12-24T22:41:44Z
- **提交信息**: [Fix] DFLASH: rehearse verify sampling on shared logits buffer and improve OOM message (#52548)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [7a4a531](https://github.com/sgl-project/sglang/commit/7a4a531311875ea011552ac422fae2712fe135aa)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-24T22:24:09Z
- **提交信息**: [CI] cpu-tests: Clean up anti-pattern and hardware-specific CPU unit tests (#61330)

### [2732383](https://github.com/sgl-project/sglang/commit/27323830fc37c65264c84c389c1bf08c15f010a5)

- **作者**: Yunwei Li
- **时间**: 2026-12-24T19:53:32Z
- **提交信息**: [Fix] test: Pass num_tokens in the Mamba2 conv-layout tracking test (#61315)

Signed-off-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>
Co-authored-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>

### [e5af336](https://github.com/sgl-project/sglang/commit/e5af336a468a79a041fceb286edbeea79764640d)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T16:42:48Z
- **提交信息**: [Feat] parser: Add Hunyuan reasoning and tool-call parser auto-detection (#61215)

### [aad36da](https://github.com/sgl-project/sglang/commit/aad36da29349d82f19e4b8be790a466561cec624)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T16:42:11Z
- **提交信息**: [Feat] mistral_large_5: Support Mistral 5 (Nano & Flash) on Nemotron Shortcut with Sparse MQA, MX experts & fused kernels (#60501)

Co-authored-by: elvischenv <219235043+elvischenv@users.noreply.github.com>

### [6512f42](https://github.com/sgl-project/sglang/commit/6512f42f98969fc425e662618e0898a4554a1ac6)

- **作者**: lizhliang
- **时间**: 2026-12-24T15:45:57Z
- **提交信息**: [Perf] attention/triton: Fused on-the-fly decode and row-selective extend for block-16 FP4 KV caches (#60612)

Co-authored-by: lizhongliang1031 <lizhongliang1031@users.noreply.github.com>

### [66d7d8e](https://github.com/sgl-project/sglang/commit/66d7d8ef52407b6ad9e49735ad68bf8d7ab69987)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T15:36:53Z
- **提交信息**: [Perf] multimodal: Reduce event-loop yields and packaging overhead in token-space processor (#60527)

### [2bc4165](https://github.com/sgl-project/sglang/commit/2bc4165345a5121b111bfa72816f3b17b6970b35)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T15:06:31Z
- **提交信息**: [Refactor] env: Remove redundant runtime switches and unused private arguments (#60271)

### [7c9876b](https://github.com/sgl-project/sglang/commit/7c9876bc5db50b4225de89f569f2272f987933cb)

- **作者**: lizhliang
- **时间**: 2026-12-24T15:01:15Z
- **提交信息**: [Perf] [NVIDIA] fp8: Fuse RMSNorm + 1x128 UE8M0 FP8 quant on Blackwell and extend SwiGLU FP8 fusion to prefill and TP>1 (#60985)

Co-authored-by: lizhongliang1031 <lizhongliang1031@users.noreply.github.com>

### [cda3c6d](https://github.com/sgl-project/sglang/commit/cda3c6d1d5a38d090cf76db5995b860b95913b79)

- **作者**: Rumit Desai
- **时间**: 2026-12-24T14:45:16Z
- **提交信息**: [Fix] hybrid_linear_attn: Bound tracked conv-state positions by the host token count (#56541)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [9bfee57](https://github.com/sgl-project/sglang/commit/9bfee57ce98db2eead61344fe8c04632f699e49d)

- **作者**: Amin Qassoud
- **时间**: 2026-12-24T14:43:33Z
- **提交信息**: [Perf] scheduler: Bound the min-free-slots delay when the waiting requests fit (#52719)

Co-authored-by: Amin Qassoud <aqassoud@fb.com>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [17ca6d2](https://github.com/sgl-project/sglang/commit/17ca6d293a8449f65fe98b0d8b287c970b0abafd)

- **作者**: Joe
- **时间**: 2026-12-24T14:40:23Z
- **提交信息**: [Fix] qwen3_5: Use z.shape[0] instead of len(z) in GatedDeltaNet (#57340)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [6516eae](https://github.com/sgl-project/sglang/commit/6516eae1219390eb36378f4f1f810a94f7599fa5)

- **作者**: Mick
- **时间**: 2026-12-24T13:43:56Z
- **提交信息**: [Doc] vlm: Add VLM serving and performance tuning guide (#61096)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [727389c](https://github.com/sgl-project/sglang/commit/727389caf315965dbd85d8a0371eb65cb31aa235)

- **作者**: Jinyan Yi
- **时间**: 2026-12-24T13:36:41Z
- **提交信息**: [Fix] [NPU] disaggregation: Use decode loop overlap mode for resident KV admission (#60779)

### [45832b8](https://github.com/sgl-project/sglang/commit/45832b876dc7d63cb07c891f2bbc87edd1958d4a)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T13:31:22Z
- **提交信息**: [Fix] fa4: Keep hardware exp2 on masked SM100 softmax blocks (#61276)

### [85f2e2f](https://github.com/sgl-project/sglang/commit/85f2e2f5552ac1785e808153ae9009f10fe47f7c)

- **作者**: Zirui Wu
- **时间**: 2026-12-24T13:00:27Z
- **提交信息**: [Feat] clover: Add native serving and self-speculative decoding (#46927)

Co-authored-by: Richard Wang <wangrichard08@gmail.com>
Co-authored-by: Jinwei <55192557+Monstertail@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1d6309d](https://github.com/sgl-project/sglang/commit/1d6309dc496e9e9f3e08176b917c96858ed1e56f)

- **作者**: Suxing224
- **时间**: 2026-12-24T12:55:33Z
- **提交信息**: [Fix] [NPU] diffusion: Disable VAE tiling by default for MOVA 360p on Ascend (#61194)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [ee08a3c](https://github.com/sgl-project/sglang/commit/ee08a3c52a29ae934b92ae6b59fd2275e4abfbfc)

- **作者**: Bingxu Chen
- **时间**: 2026-12-24T12:19:08Z
- **提交信息**: [Fix] diffusion: Start imageio's ffmpeg without running Python in the forked child (#60577)

### [004fd26](https://github.com/sgl-project/sglang/commit/004fd26502bb059a7efee58642baa11839ecbb55)

- **作者**: Bingxu Chen
- **时间**: 2026-12-24T12:18:32Z
- **提交信息**: [Fix] [AMD] diffusion: Keep the old model_overlay module path for pinned overlay scripts (#60998)

Co-authored-by: bingxche <195740905+bingxche@users.noreply.github.com>

### [012dabb](https://github.com/sgl-project/sglang/commit/012dabb7959f77c951cbea6fbb3fa7eab01c22ba)

- **作者**: Mick
- **时间**: 2026-12-24T12:15:58Z
- **提交信息**: [Doc] cookbook: Update Qwen3.6 speculative serving config (#61189)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [828f86e](https://github.com/sgl-project/sglang/commit/828f86e83837268d933cf783b2d931fb699ba88c)

- **作者**: Alexandr
- **时间**: 2026-12-24T12:00:38Z
- **提交信息**: [Feat] diffusion: Dynamic cache parameters: add opt-in Adaptive RDT (#55353)

Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>
Co-authored-by: OrangeRedeng <sae.20@bk.ru>

### [482e4bf](https://github.com/sgl-project/sglang/commit/482e4bfd3b6df0b6160f44b796edd76335dbf960)

- **作者**: viktorkou
- **时间**: 2026-12-24T11:37:22Z
- **提交信息**: [Perf] model_loader: Stream runai_streamer weights to the GPU on one rank (#56282)

Signed-off-by: Viktor Koukouliev <vkoukouliev@nvidia.com>

### [7c69983](https://github.com/sgl-project/sglang/commit/7c69983dcd1a8db68f685f08d6e8752323da11f7)

- **作者**: Butterfingrz
- **时间**: 2026-12-24T11:07:47Z
- **提交信息**: [Perf] kernels: Optimize per_token_quant_fp8 with single-pass register tiers and arch-native vector I/O (#60590)

Signed-off-by: 13524387014@163.com
Signed-off-by: Butterfingrz <13524387014@163.com>

### [1db5e76](https://github.com/sgl-project/sglang/commit/1db5e76ed09e5fdbf3784db62fefe2c521e82500)

- **作者**: Butterfingrz
- **时间**: 2026-12-24T11:06:09Z
- **提交信息**: [Fix] [SM120] quantization: Guard SM120 per-tensor FP8 path on static activation and 16-alignment (#60493)

Signed-off-by: 13524387014@163.com
Co-authored-by: Butterfingrz <13524387014>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [a09c4cc](https://github.com/sgl-project/sglang/commit/a09c4cc8d7d108e6b64a50e83e56efa13bd014ba)

- **作者**: Benjamin Truong
- **时间**: 2026-12-24T11:05:20Z
- **提交信息**: [Perf] [NVIDIA] kv-cache: fuse the fp8 K/V cast into the pool store and write fp8 q from the RoPE kernel (Gemma-4) (#52981)

### [e10df8b](https://github.com/sgl-project/sglang/commit/e10df8b78cbbc1ee4ba25186d336ae16c72df5c6)

- **作者**: yuhui
- **时间**: 2026-12-24T11:05:10Z
- **提交信息**: [Perf] [NVIDIA] moe: Add L20X FP8 W8A8 per-channel MoE configs (E=256/N=512) (#53962)

### [702372d](https://github.com/sgl-project/sglang/commit/702372d1cc5a2000b4e56a03c5557b0e8bdf49a0)

- **作者**: xwzheng
- **时间**: 2026-12-24T11:05:01Z
- **提交信息**: [Perf] [NVIDIA] dsv41-flash: Gluon paged Indexer kernel that feeds fp4 keys straight to mma_v2 (#53504)

Co-authored-by: syang-genai <syangoffical@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [12c3f0f](https://github.com/sgl-project/sglang/commit/12c3f0fa43ff9d09cabd4a80bb325cce060c5966)

- **作者**: Jayden Yu
- **时间**: 2026-12-24T11:04:52Z
- **提交信息**: [Fix] gguf: Restore CUDA MoE inference and remove redundant zero fills (#53166)

### [c806c0d](https://github.com/sgl-project/sglang/commit/c806c0d6c576d6acbcca5998e977457d891fd568)

- **作者**: ashwini rathi
- **时间**: 2026-12-24T11:04:44Z
- **提交信息**: [Test] [Intel] moe: Set moe_ep_size on the FP8 online MoE test stub (#61225)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e788600](https://github.com/sgl-project/sglang/commit/e788600c436add1fa10a36247fb8f73d2611ac44)

- **作者**: Mick
- **时间**: 2026-12-24T10:43:58Z
- **提交信息**: [Refactor] diffusion: Move video encoding out of serving into runtime/postprocess/video (#59725)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [8448019](https://github.com/sgl-project/sglang/commit/8448019c09c896c2eb57638d0fc9c4bb498339e6)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T10:13:20Z
- **提交信息**: [Perf] diffusion/wan22: Add per-head Ulysses QK-norm+RoPE scatter and DiT step caching (#60909)

### [82fa6a6](https://github.com/sgl-project/sglang/commit/82fa6a65872ef28e9ba0c46cc1a4eb3947797cd5)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-24T09:58:51Z
- **提交信息**: [CI] cpu-tests: Speed up CPU unit tests with fork_ranks and caching (#61183)

### [3eae7a3](https://github.com/sgl-project/sglang/commit/3eae7a3917a9d755eb64dc418dbe6c4379ccb4bb)

- **作者**: Bingxu Chen
- **时间**: 2026-12-24T09:45:14Z
- **提交信息**: [Fix] test: Set mm_processor in the scheduler input blocker test (#61191)

### [d2e75eb](https://github.com/sgl-project/sglang/commit/d2e75eb74ce648c679efcd5d40027d6f6353643f)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-24T09:42:51Z
- **提交信息**: [Fix] ci: Cap HiCache host memory reserve at 25% of RAM and fix input-blocker stub (#61220)

Co-authored-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>

### [44e8d20](https://github.com/sgl-project/sglang/commit/44e8d20cc9f7573b3901b537ba38731a40a9b969)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T09:22:34Z
- **提交信息**: [Perf] diffusion/layout: Accelerate strided QKV contiguous copies with bit-exact Triton kernel (#61082)

### [5f503ce](https://github.com/sgl-project/sglang/commit/5f503cee01f598626b8e61792294706cfcd28888)

- **作者**: Yu-Yun Chang
- **时间**: 2026-12-24T09:22:25Z
- **提交信息**: [Feat] [AMD] speculative: Add per-request sliding-window draft KV ring for GQA DSpark on ROCm (#52504)

### [9456f58](https://github.com/sgl-project/sglang/commit/9456f583e4e1a77beef1560fa7de58947923043b)

- **作者**: Yu-Yun Chang
- **时间**: 2026-12-24T09:18:51Z
- **提交信息**: [Perf] [AMD] dsa: Fuse DCP8 XGMI pull all-to-all and LSE combine on HIP (#55362)

HIP specific

### [96f9a2a](https://github.com/sgl-project/sglang/commit/96f9a2aaf4d2c36a375e4331435b6bb8d2409c75)

- **作者**: Yu-Yun Chang
- **时间**: 2026-12-24T09:13:50Z
- **提交信息**: [Perf] [AMD] dsa: Skip redundant dual-graph capture on verify/DCP and remove D2H sync in DsaGraphVariants.select (#54848)

### [c1995d0](https://github.com/sgl-project/sglang/commit/c1995d04c9b4bb18acfb9de48bfea265d663fab8)

- **作者**: amd-zhaoan
- **时间**: 2026-12-24T09:09:22Z
- **提交信息**: [Perf] [AMD] dsv4: Fused TP8 MoE router (gate/hash top-k + stage1 quant + sort) and TP8 aiter tuned rows (#58234)

Co-authored-by: zhaoan12-prc <202579772+zhaoan12-prc@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0bfc872](https://github.com/sgl-project/sglang/commit/0bfc872fbc35443e511325a655651a0e139c757a)

- **作者**: Jacob0226
- **时间**: 2026-12-24T09:07:18Z
- **提交信息**: [Doc] [AMD] glm-5.3-flash: Document the MI355X AgentX recipe (#55864)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [17c0bb6](https://github.com/sgl-project/sglang/commit/17c0bb6bf20966ef7836ec3cd9b8ff99db687c9b)

- **作者**: jacky.cheng
- **时间**: 2026-12-24T08:57:22Z
- **提交信息**: [Perf] [AMD] gdn: Run GDN chunk prefill on a gfx950 Gluon kernel with packed prefix-cache checkpoints (#56559)

Co-authored-by: chuyeh <298092489+chuyeh@users.noreply.github.com>

### [7ba06c2](https://github.com/sgl-project/sglang/commit/7ba06c239078320cfe23ba913ec3b422d5a00a33)

- **作者**: jacky.cheng
- **时间**: 2026-12-24T08:48:54Z
- **提交信息**: [Perf] [AMD] hyperconnection: Run the Qwen4-Exp HC mix and prefill combine on gfx950 Gluon kernels (#56558)

Co-authored-by: chuyeh <298092489+chuyeh@users.noreply.github.com>

### [ec69c20](https://github.com/sgl-project/sglang/commit/ec69c20498cf16775f63dcb844cde3094e0f9b09)

- **作者**: xdtbynd
- **时间**: 2026-12-24T08:09:41Z
- **提交信息**: [CI] [NPU] release: Add sglang-npu PyPI wheel build, verify, and release workflow (#59249)

### [384d6ef](https://github.com/sgl-project/sglang/commit/384d6effc05b31a307a9ecdf73771a50fe08f330)

- **作者**: Aarne Talman
- **时间**: 2026-12-24T07:57:39Z
- **提交信息**: [Fix] [AMD] deterministic: Run MXFP4 MoE experts through AITER's deterministic fused_moe (#50080)

Co-authored-by: kk <43161300+kkHuang-amd@users.noreply.github.com>

### [1c3609c](https://github.com/sgl-project/sglang/commit/1c3609c9d1e1ff08d4f8ae329dabb72ae016b6f4)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T07:32:06Z
- **提交信息**: [Perf] diffusion: Fuse KL VAE conv-bias with GroupNorm+SiLU, block-boundary stats, and non-pow2 channels (#61083)

### [16d5f50](https://github.com/sgl-project/sglang/commit/16d5f50112542cc9be750abd1afe1dd35860773b)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T07:31:54Z
- **提交信息**: [Perf] diffusion/attention: Route masked varlen attention through cuDNN and FlashInfer backends (#61080)

### [fe7e78d](https://github.com/sgl-project/sglang/commit/fe7e78dd898d5c7e98872328febe21174cc64734)

- **作者**: micha
- **时间**: 2026-12-24T07:26:07Z
- **提交信息**: [Fix] [NPU] mamba: Fix Nemotron-H Mamba2 execution on Ascend (#52443)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [5a4d701](https://github.com/sgl-project/sglang/commit/5a4d70121af18024720ba329daf64d73b4e8faf1)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T07:13:37Z
- **提交信息**: [Perf] multimodal: Overlap token-space prompt tokenization with media loading (#60167)

### [6fc0be4](https://github.com/sgl-project/sglang/commit/6fc0be4b674a82d417e00fb041e4630f1a431b30)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T07:12:14Z
- **提交信息**: [Doc] cookbook: Switch Hy4.1-flash to Low-Latency and High-Throughput (128) recipes (#61171)

### [36bb323](https://github.com/sgl-project/sglang/commit/36bb32337ee1eddb10af7356eea16faf8d6901b1)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T07:05:28Z
- **提交信息**: [Perf] diffusion/vae: Vectorize bit-exact tiled overlap blending in KL VAEs (#61081)

### [a1ac331](https://github.com/sgl-project/sglang/commit/a1ac3315b61791b9b472976ce21ad1e46a11d1c4)

- **作者**: Jacob0226
- **时间**: 2026-12-24T07:03:35Z
- **提交信息**: [Fix] [AMD] monokernels: Pin sgl-amd-mono at 454c36b3 for DeepSeek-V4.1 on current SGLang (#61173)

### [e3ac01b](https://github.com/sgl-project/sglang/commit/e3ac01bd0d274ad2ac2bf35db5fd3f283800a03c)

- **作者**: Hsiu-Chun, Hung
- **时间**: 2026-12-24T07:01:34Z
- **提交信息**: [Fix] [AMD] moe: Support TP2/EP2 FP8 online quant of bf16 gpt-oss (#57228)

Co-authored-by: Hung <Emmanuel0612@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: sogalin_codegen <39478626+sogalin@users.noreply.github.com>

### [067a67f](https://github.com/sgl-project/sglang/commit/067a67fe9d8128a82a921250f1ee6df97a5c5311)

- **作者**: Yihao Wang
- **时间**: 2026-12-24T06:58:47Z
- **提交信息**: [Doc] [PPU] cookbook: Mark 16x Zhenwu 810E GLM-5.4 recipes Verified and align EAGLE 3/1/4 (#61125)

### [ff61775](https://github.com/sgl-project/sglang/commit/ff6177547bc7f652d6b028eabe72ea9d40af3179)

- **作者**: Chenye Charlie Zhu
- **时间**: 2026-12-24T06:58:37Z
- **提交信息**: [Perf] [NVIDIA] inkling2: Reduce controller mix JIT specializations (#58434)

### [c3c80e0](https://github.com/sgl-project/sglang/commit/c3c80e0230fc3d03d74493ec5fc4453471dcb0d3)

- **作者**: yzk1989
- **时间**: 2026-12-24T06:58:30Z
- **提交信息**: [Perf] moe: Fuse clamped SwiGLU and FP8 activation quantization for Triton MoE (#45823)

### [7b980bb](https://github.com/sgl-project/sglang/commit/7b980bb333b8cc8c006706a0c440d251fe988c8a)

- **作者**: Jayden Yu
- **时间**: 2026-12-24T06:57:11Z
- **提交信息**: [Test] [AMD] muse-spark: Check wide-prefill parity across BF16 MoE stage tiles (#58185)

### [5283a41](https://github.com/sgl-project/sglang/commit/5283a41a4be224f92fbbec6de9d2b90067483b76)

- **作者**: Mick
- **时间**: 2026-12-24T06:57:05Z
- **提交信息**: [Fix] diffusion/test: Patch os.environ instead of multimodal_gen.envs attributes (#61028)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [2e2d791](https://github.com/sgl-project/sglang/commit/2e2d7911e9e35f3ab026b5f7f285c1cd78d46bb0)

- **作者**: mqhc2020
- **时间**: 2026-12-24T06:45:40Z
- **提交信息**: [Feat] [AMD] gfx1250: DCP works on top of ASM MLA (#55366)

Co-authored-by: sogalin_codegen <39478626+sogalin@users.noreply.github.com>

### [4c9a921](https://github.com/sgl-project/sglang/commit/4c9a921eedaef34bc669aaa88d75ecb2d0d8765d)

- **作者**: Zheng Duan
- **时间**: 2026-12-24T06:44:28Z
- **提交信息**: [Feat] mem_cache: Back DSA and plain MHA KV pools with fixed FABRIC allocations (#52439)

Co-authored-by: zhangheng <hzh0425@apache.org>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: shunkangz <182541032+Shunkangz@users.noreply.github.com>

### [3dddbc9](https://github.com/sgl-project/sglang/commit/3dddbc9e09a7e049fa7a0934415e2099bf6d7d1f)

- **作者**: WangJiahua
- **时间**: 2026-12-24T06:37:32Z
- **提交信息**: [Fix] paged-experts: use libc when Python omits memfd_create (#48696)

### [43850e3](https://github.com/sgl-project/sglang/commit/43850e3f1aea3f547b4286c1359df669930dfc6a)

- **作者**: Hyun
- **时间**: 2026-12-24T06:37:04Z
- **提交信息**: [Fix] QSA: route SM86/SM89 GPUs (<128 KiB SMEM) to Triton packed decode (#54686)

### [82b32b6](https://github.com/sgl-project/sglang/commit/82b32b6a4df355a954a7308411a08963a251d1b4)

- **作者**: Mick
- **时间**: 2026-12-24T06:27:23Z
- **提交信息**: [Fix] sessions: Bound retained multimodal feature payloads in StreamingSession (#59855)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [bc93f20](https://github.com/sgl-project/sglang/commit/bc93f205a0b36918344166eb45af129065774176)

- **作者**: Mick
- **时间**: 2026-12-24T06:24:53Z
- **提交信息**: [Feat] mm: Bound the /dev/shm bytes in-flight multimodal features hold (#58572)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a7a9b64](https://github.com/sgl-project/sglang/commit/a7a9b6444d9b49a7f84fd4fda37763f7860d29f9)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T06:22:58Z
- **提交信息**: [Test] qwen4: Assert server warmup succeeds in test_joint_schema.py (#61160)

### [42da372](https://github.com/sgl-project/sglang/commit/42da372894a3b96026ba4ed48792d687f65054fd)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T06:22:28Z
- **提交信息**: [Doc] cookbook: Update Ling-3.2-flash image tag to v1.0.1 (#61157)

### [9696989](https://github.com/sgl-project/sglang/commit/9696989ef9d7702b54a999751c0d8bb9f43b6304)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T05:42:25Z
- **提交信息**: [Doc] cookbook: Enable DFly2.1 on Balanced recipes, clean banner, and refresh Hy4.1-flash benchmarks (#61145)

### [48cb6d8](https://github.com/sgl-project/sglang/commit/48cb6d88504187cdff652697574d1150ebe4ed7c)

- **作者**: Thomas Wang
- **时间**: 2026-12-24T05:35:10Z
- **提交信息**: [Doc] [AMD] cookbook: Align Muse Spark Open MI355X AgentX with InferenceX #5974 (#61074)

### [156b1db](https://github.com/sgl-project/sglang/commit/156b1dbb324b4ede30221197be9c6a8e95f6fbd6)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T05:29:34Z
- **提交信息**: [Perf] diffusion/ltx2: Fuse residual, RMSNorm, and single/dual adaLN modulation CUDA kernels (#60908)

### [aef9a24](https://github.com/sgl-project/sglang/commit/aef9a24b2b6e1c0b6112150a3d10ef3f66bab117)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-24T05:26:51Z
- **提交信息**: [CI] cpu: Run preloaded fork workers concurrently in base-a-test-cpu (#61117)

### [22b5a17](https://github.com/sgl-project/sglang/commit/22b5a17f892a44f3e4de25a4002e706ffca37c27)

- **作者**: Richard Wang
- **时间**: 2026-12-24T05:22:29Z
- **提交信息**: [Feat] qwen4: Support Cloudflare Clef-2 decision model and cookbook (#58663)

### [03e998a](https://github.com/sgl-project/sglang/commit/03e998a31cfd764b0fb4fb8ef1f2e2bb13092d4d)

- **作者**: team-ai-agent
- **时间**: 2026-12-24T04:52:51Z
- **提交信息**: [Doc] [Intel] cookbook: Add BMG configs for FLUX 3 Action and Pi0.5, and fix Intern-S2-Preview Xeon flag (#59057)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [c679e36](https://github.com/sgl-project/sglang/commit/c679e3639429dd0507fb160dda7a66aae2898716)

- **作者**: qwe962
- **时间**: 2026-12-24T04:52:27Z
- **提交信息**: [Fix] [CPU] kernel: Validate Conv1d stride, padding, input channels and kernel width (#60409)

### [a205905](https://github.com/sgl-project/sglang/commit/a205905662a98addeb2bac8f3220b433167fae27)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T04:51:56Z
- **提交信息**: [Feat] multimodal: Add GLM-5.3 image strategy to token-space processor (#60525)

### [9ffad53](https://github.com/sgl-project/sglang/commit/9ffad5395b260c75ef1352f9b34bbdad89b67923)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T04:37:23Z
- **提交信息**: [Perf] diffusion/ltx2: Pack attention QKV/KV projections and fuse paired strided QK-RoPE on SM90+ (#60910)

### [0c41def](https://github.com/sgl-project/sglang/commit/0c41def349b9b7d971991a9e6c262afc6e7e2d18)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T04:23:52Z
- **提交信息**: [Perf] kernels: Blackwell CuTe-DSL MXFP4 MoE, SM12x b12x MXFP8 linear, and NVLS wide-residual push (#59476)

### [f705279](https://github.com/sgl-project/sglang/commit/f7052791c00d40a51ae6621a47030966a0ae4646)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T04:21:36Z
- **提交信息**: [Perf] [SM100] diffusion/ulysses: Cap auto pipeline groups to 2 at world=2 for high local head counts (#60912)

### [34bffc9](https://github.com/sgl-project/sglang/commit/34bffc9354739838e0ce891d464c914d81ffcca0)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T04:18:16Z
- **提交信息**: [Doc] cookbook: Add Tencent Hy4.1-flash Cookbook (#61122)

### [4edb338](https://github.com/sgl-project/sglang/commit/4edb338a578fa566b04f42652ce2d0c1c733e48d)

- **作者**: chenxb002
- **时间**: 2026-12-24T03:57:37Z
- **提交信息**: [Feat] [MLU] attention: Support deepseek sparse attention (#58748)

Co-authored-by: Lewen Zheng <zhengrockman@gmail.com>

### [7bae920](https://github.com/sgl-project/sglang/commit/7bae92067398c2cdafc2878a16480eee6e93f265)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-24T03:45:46Z
- **提交信息**: [Perf] serving: Fast Tekken/meteorjson streaming, batched ITL metrics, and reasoning_effort (#59475)

### [24db4b9](https://github.com/sgl-project/sglang/commit/24db4b94e196c7af2bb3446145ae582e4c626252)

- **作者**: lixiufei-leo
- **时间**: 2026-12-24T03:45:42Z
- **提交信息**: [Fix] disaggregation: Deregister a prefill engine's ranks from its bootstrap server on a role switch (#57871)

Co-authored-by: lixiufei-leo <294029388+lixiufei-leo@users.noreply.github.com>
Co-authored-by: inkcherry <mingzhi.liu@amd.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [4b493a2](https://github.com/sgl-project/sglang/commit/4b493a2281d20135ddf2f8d3ac86b3dccc386879)

- **作者**: Banruo Liu
- **时间**: 2026-12-24T03:44:33Z
- **提交信息**: [Refactor] pd: Add the Transport control plane and move Mooncake onto it (#53217)

Co-authored-by: Gemini 4 Neon <176961590+gemini-code-assist[bot]@users.noreply.github.com>
Co-authored-by: GPT-6.3 Astra <codex@openai.com>

### [396761a](https://github.com/sgl-project/sglang/commit/396761ab76dec4bdeef78f4c2c0e1d17ba1d6683)

- **作者**: Mick
- **时间**: 2026-12-24T03:35:50Z
- **提交信息**: [Refactor] diffusion: Separate parallel execution, IPC and attention routing (#59728)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [76efa83](https://github.com/sgl-project/sglang/commit/76efa838b3d9d45f5d86a37920b764a4e8b7c16d)

- **作者**: Johnson
- **时间**: 2026-12-24T03:31:02Z
- **提交信息**: [Feat] fa4: Sync the vendored FlashAttention-4 forward to upstream fa4-v4.0.0.beta43 (#58529)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>
Signed-off-by: Johnsonms <<email>>
Co-authored-by: Johnsonms <email>

### [f187c83](https://github.com/sgl-project/sglang/commit/f187c830827bb5a5dc5585c3e85f444963cf184f)

- **作者**: LeiYang
- **时间**: 2026-12-24T03:28:31Z
- **提交信息**: [Fix] attention: Support non-power-of-two head dimensions in MLA FP8 KV packing (#57638)

### [2827e7b](https://github.com/sgl-project/sglang/commit/2827e7bfdd5c1e376e6a5c6145279d2e4fe75327)

- **作者**: triple-mu
- **时间**: 2026-12-24T03:28:25Z
- **提交信息**: [Fix] attention: Fence SM12x FA4 K/V reads before a TMA-loaded stage is released (#52794)

Co-authored-by: pinjie <pinjiex@nvidia.com>
Co-authored-by: BBuf <1182563586@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7729ede](https://github.com/sgl-project/sglang/commit/7729edee1630f460491f9f2d5b12dc55dcd0ffeb)

- **作者**: triple-mu
- **时间**: 2026-12-24T03:28:19Z
- **提交信息**: [Fix] attention: Plan SM120 FA4 target verify on the replay bound under CUDA graphs (#56371)

### [0c28cf6](https://github.com/sgl-project/sglang/commit/0c28cf699375a2fad2714b986c0e1fb9b3fa435b)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T02:45:56Z
- **提交信息**: [Perf] diffusion/minimax-h3: Fuse BF16 fc1 + SwiGLU via SM10x 2-CTA CuTe-DSL epilogue (#60904)

### [a9ecc47](https://github.com/sgl-project/sglang/commit/a9ecc4713f3c53f54c11fdde27d744358f096a89)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T02:45:50Z
- **提交信息**: [Perf] diffusion/zimage: Fuse block-boundary norm, single-launch QK-RMSNorm+RoPE, and strided V SDPA (#60898)

### [1f138f7](https://github.com/sgl-project/sglang/commit/1f138f779b6aaa44f5508876a24ecd9ee6d6752b)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T02:12:55Z
- **提交信息**: [Misc] diffusion: Revert #60903, #60906, and #60907 (#61057)

### [a71b22f](https://github.com/sgl-project/sglang/commit/a71b22f4f9caf041de057ccbf3c8e1f54bb99b67)

- **作者**: Zaili Wang
- **时间**: 2026-12-24T02:08:23Z
- **提交信息**: [Feat] [Intel] Model-enabling: Enable Nemotron-H models on Xeon CPU (#48308)

Co-authored-by: mingfeima <mingfei.ma@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [6de1477](https://github.com/sgl-project/sglang/commit/6de14775fa9cf87b628c6b7f5714a0c5d197dc3b)

- **作者**: Mick
- **时间**: 2026-12-24T02:08:13Z
- **提交信息**: [Perf] multimodal/cache: Serve resent DeepSeek-V4.1 screenshots from the preprocess cache (#58559)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [158350b](https://github.com/sgl-project/sglang/commit/158350b267345eb68092fc86796579ecaeb00971)

- **作者**: kangwangamd
- **时间**: 2026-12-24T02:05:48Z
- **提交信息**: [Fix] [AMD] aiter: Patch the MoE sort on the module aiter actually calls (#56619)

Co-authored-by: Bingxu Chen <bingxche@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [97300d7](https://github.com/sgl-project/sglang/commit/97300d7eb03c686742fb4ad3d61a77271ded72db)

- **作者**: Ma Mingfei
- **时间**: 2026-12-24T02:02:11Z
- **提交信息**: [Feat] [Intel] GLM-5.3-Flash: [4/N] Add mHC CPU kernels (#60044)

### [17fe2db](https://github.com/sgl-project/sglang/commit/17fe2dbfcbb1d7ceb44a2379fce1581dc54d9289)

- **作者**: pachi33
- **时间**: 2026-12-24T01:49:29Z
- **提交信息**: [Feat] [NPU] moe: Support ModelSlim Paged Experts in eager mode and full decode graphs (#55217)

Co-authored-by: yaobao <yaobao@yaobaodeMacBook-Pro.local>

### [33c3d59](https://github.com/sgl-project/sglang/commit/33c3d594c10012d3606f530649d1f3f37733d221)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-24T01:45:37Z
- **提交信息**: [CI] lint: Expand UT anti-pattern checks and add admission counterexamples (#61032)

### [3d6d75b](https://github.com/sgl-project/sglang/commit/3d6d75b35641bebc3ccf8557c4d18d76477da12b)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-24T01:30:25Z
- **提交信息**: [Test] unit: Trim mock-wiring, source-scan, and low-value unit tests (#61029)

### [7b3c53a](https://github.com/sgl-project/sglang/commit/7b3c53a25ee355c7253a04095acd4f3108e1f238)

- **作者**: Jacob0226
- **时间**: 2026-12-24T01:11:00Z
- **提交信息**: [Doc] [AMD] cookbook: Add DeepSeek-V4.1-Flash MI355X DEP8 AgentX recipe (#60833)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [46ea210](https://github.com/sgl-project/sglang/commit/46ea210f3e556c004aeedaea31c35d48ac87a012)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T01:10:21Z
- **提交信息**: [Perf] [SM100] diffusion/vae: Add 2D L2-resident tiled attention for 512-wide KL VAE bottlenecks (#60915)

### [ba6ee1c](https://github.com/sgl-project/sglang/commit/ba6ee1cbd622fc74da573f696709ff351c6ab73b)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T01:10:16Z
- **提交信息**: [Perf] diffusion/minimax-h3: Accelerate audio VAE resampling and balance multi-GPU decode tiles (#60907)

### [004e697](https://github.com/sgl-project/sglang/commit/004e697d963ba0eb2fcde31c81c852a7354312cf)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T01:10:10Z
- **提交信息**: [Perf] [SM120] diffusion: Enable fused cublasLt linear+GELU epilogue for large DiT token streams (#60905)

### [69a4b2e](https://github.com/sgl-project/sglang/commit/69a4b2e2b806a66dbf82d739a0e9550af4d3319a)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-24T01:10:05Z
- **提交信息**: [Perf] diffusion/moss-image: Fuse gated resnorm/QK-RoPE CUDA kernels and full-block paired CFG (#60902)

### [0573dd8](https://github.com/sgl-project/sglang/commit/0573dd8fba25ddcea18e87dcf510fa53c9e097b1)

- **作者**: Miles (TsungWei) Chin
- **时间**: 2026-12-24T00:58:01Z
- **提交信息**: [Refactor] kv-events: Name snapshot run fields, pass _send_pending its inputs (#60845)

### [6fe3728](https://github.com/sgl-project/sglang/commit/6fe3728d21502ba262a534206268db703b7f0a6e)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-24T00:53:53Z
- **提交信息**: [CI] lint: Reject new mock-only tests and AST/source scans in tests (#61021)

### [083f95c](https://github.com/sgl-project/sglang/commit/083f95cb4907f61a74cb0eaeec7a22cda361a4af)

- **作者**: Yuwei An
- **时间**: 2026-12-24T00:53:51Z
- **提交信息**: [CI] kimi_k31: Use breakable prefill CUDA graphs and automatic KV sizing on B300 (#59984)

### [68c9016](https://github.com/sgl-project/sglang/commit/68c9016ad4e3637d3c684813b925f04f5bf8382c)

- **作者**: Shangming Cai
- **时间**: 2026-12-24T00:40:40Z
- **提交信息**: [Fix] disaggregation: Validate aux_index bounds in AuxDataCodec.deserialize_data_to_buffer (#61016)

### [0d84bd7](https://github.com/sgl-project/sglang/commit/0d84bd71fba8a6cad1e2a915792c270b07eedc4e)

- **作者**: Runkai Tao
- **时间**: 2026-12-24T00:39:49Z
- **提交信息**: [Fix] gdn: Fold pending ReplaySSM decode updates before mixed prefill (#60136)

### [025dca1](https://github.com/sgl-project/sglang/commit/025dca1d409c59cd3a7926d1aa4dcd22024263a7)

- **作者**: Mick
- **时间**: 2026-12-24T00:30:24Z
- **提交信息**: [Refactor] diffusion: Separate layer transfers from offload setup and hooks (#59727)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [db5c08c](https://github.com/sgl-project/sglang/commit/db5c08c6c00d940559f32d706fc2cd19a8ada0b3)

- **作者**: Mick
- **时间**: 2026-12-24T00:29:04Z
- **提交信息**: [Refactor] diffusion/sana: Share dense and streaming DiT blocks and skip unused gates (#58853)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b614bfb](https://github.com/sgl-project/sglang/commit/b614bfb2e14ce1b2dba73b14005f515a705e888f)

- **作者**: Miles (TsungWei) Chin
- **时间**: 2026-12-24T00:21:22Z
- **提交信息**: [Fix] kv-events: Keep no replay history without a replay endpoint (#59296)

### [f3f0156](https://github.com/sgl-project/sglang/commit/f3f01563c8dd43fe6075f6113eacf904695b8eed)

- **作者**: Mick
- **时间**: 2026-12-24T00:19:08Z
- **提交信息**: [Refactor] diffusion: Group VLA modules and kernel backends by family (#59730)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7f2a271](https://github.com/sgl-project/sglang/commit/7f2a271694500caa247f7d7e4330eeb7cc77df5d)

- **作者**: Mick
- **时间**: 2026-12-24T00:17:49Z
- **提交信息**: [Refactor] diffusion/loader: Share component load policies and group plain loaders (#58849)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [726f429](https://github.com/sgl-project/sglang/commit/726f429851e69ef5904084d7fcf7e4481f30faf4)

- **作者**: Mick
- **时间**: 2026-12-24T00:13:53Z
- **提交信息**: [Fix] diffusion/rollout: Preserve full replay conditioning across SP and batch splits (#58845)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-25
**监控日期**: 2026-12-24
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1325
- **最后更新**: 2026-12-24T05:19:55Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-25
**监控日期**: 2026-12-24
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99541
- **最后更新**: 2026-12-25T02:35:13Z

## 提交统计

- **昨日提交总数**: 90
- **提交者数量**: 63
- **主要提交者**: Dylan, Dilber, Tony Lin

## AI分析总结

# vLLM 昨日提交分析总结

## 一、主要更新类型分布

昨日共 90 个提交，覆盖 Bug 修复、性能优化、功能新增、CI/测试与文档更新等类型。其中 Rust 前端相关提交约 16 条，是最大单一主题；Bug 修复合计约 30 条，集中在 KV Offload、投机解码、MLA/PCP 等核心模块；性能优化约 20 条，涉及 MoE 内核、KV 缓存路径与通信开销；CI/构建与测试约 14 条；其余为新模型与多硬件 Recipe 支持。

## 二、关键变更点与项目方向

**Rust 前端加速推进**：新增 `POST /stage_weights`、RL 路由重组、Harmony 历史写入、浮点解析对齐 Python、prompt logprobs 返回解码 token，以及错误信息 sanitize、gRPC worker 错误透传、deny.toml 与 SHA-256 依赖标准化，表明 Rust 前端正走向可替代 Python 前端的成熟度，直接服务低延迟目标。

**KV Offload 持续打磨**：修复传输时间计算、滑动窗口前缀命中、混合宽度传输、LRU 前缀刷新、pinned key 管理、未锁定内存计数、CPU hint TTL 等边界问题，并补充指标与配置文档，说明分层缓存卸载已从功能落地转向稳定性与可观测性完善，是降本主线。

**投机解码进入生产级验证**：XPU 端到端测试、NaN draft logits 拒绝、EAGLE3 支持 FireRedASR2、HY4 自适应验证与本地 argmax、图行残留崩溃修复，显示该核心降本手段仍在快速演进且注意状态管理风险。

**长上下文与稀疏注意力深耕**：DeepSeek-V4.1 PCP 流水线并行优化与对齐修复、MLA 内核防越界，兼顾超长上下文的性能与正确性。

**多硬件生态拓展**：XPU 对称内存探测、ROCm EPLB 与 gfx1250 WMMA 内核、HY4 专家并行、Hygon/Zhenwu 配方，加上 HY4.1 Flash、Isaac、Muse Glimmer、GLM-5.4、Qwen-Audio、FireRedASR2 等新模型接入，兑现普惠定位。

## 三、对项目的影响

边缘场景 Bug（cgroup v1 CPU 配额、kernel 越界写、启动崩溃）修复将明显改善生产可靠性；Mistral5 融合 all-reduce、Inkling2 原生 MXFP8 GEMM、DSv4.1 压缩尾部 gather、MoE 内核优化直接降低通信与算力开销；KV Offload 文档化与自定义双向注意力统一至 ModelState 等重构改善了开发者体验；CI 侧新增 HF 镜像、GSM8K 夜间评测与双节点 NIXL 精度测试，强化了发布质量门禁。

## 四、值得关注的技术点

`reshape_and_cache_flash` 内核整体提速、UE8M0 scale 计算与 masked bins 单 warp 统计专家 token 的 MoE 低比特优化、Kimi K3 FP8 indexer 竞态修复与 KDA 扫描加速、MiniMax-M3 视觉塔分块前向限制峰值激活、`embed_tokens` 前缀透传至 VocabParallelEmbedding 的接口重构、UVA 可用性抽象为平台钩子，均体现插件式架构与精细性能治理的演进方向。

## 五、总体意义

这批提交在"易用、快速、低成本"三大目标上均衡投入：Rust 前端与 gRPC 路径奠定高性能服务基础，KV Offload 与投机解码保障长上下文与投机推理的正确性，多硬件 Recipe 扩大部署覆盖面，CI 强化支撑高频发布。项目正处于从功能扩张转向生产就绪与生态广度并重的"深水区打磨"阶段，为后续版本的稳定性和跨平台采纳打下坚实基础。

## 详细提交记录

### [59e27f2](https://github.com/vllm-project/vllm/commit/59e27f24ef28035ebc97338749acbc1be2f5a5b0)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-24T23:47:15Z
- **提交信息**: [XPU][SP] Probe symmetric memory and fall back from fused all-gather  (#75528)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [12c8306](https://github.com/vllm-project/vllm/commit/12c83064bf3d52d98f58a5048d1510fc3e8e724e)

- **作者**: Yan Ma
- **时间**: 2026-12-24T23:32:11Z
- **提交信息**: [XPU] add e2e spec decode test for XPU (#69788)

Signed-off-by: Yan Ma <yan.ma@intel.com>

### [9442ac3](https://github.com/vllm-project/vllm/commit/9442ac369402196d9c343b13d0db7f7dd2003828)

- **作者**: Lysandre Debut
- **时间**: 2026-12-24T22:22:54Z
- **提交信息**: [CI/Build] Mirror release images to the Hugging Face container registry (#71253)

Signed-off-by: Lysandre <hi@lysand.re>
Signed-off-by: khluu <khluu000@gmail.com>
Co-authored-by: khluu <khluu000@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [77e128b](https://github.com/vllm-project/vllm/commit/77e128b7d8ee2bd2c5bc85e30364819a2e2da29b)

- **作者**: Misha Goin
- **时间**: 2026-12-24T19:35:43Z
- **提交信息**: [CI][Mistral5] Add a nightly GSM8K eval for Mistral 5 Nano on one B200 (#77340)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [270c03f](https://github.com/vllm-project/vllm/commit/270c03f23d22eab3da2f953b2a520f7fca6afaf9)

- **作者**: Yunwei Li
- **时间**: 2026-12-24T19:21:14Z
- **提交信息**: [Bugfix] Accept inference-tensor weights in InterpolatedPosEmbed cache (#76051)

Signed-off-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>
Co-authored-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>

### [0c80e95](https://github.com/vllm-project/vllm/commit/0c80e957fe4e5a21a9c61acbc3aa011d8ce9eae1)

- **作者**: stefankoncarevic
- **时间**: 2026-12-24T19:07:50Z
- **提交信息**: [Model] Remove the remaining GPU<->CPU sync in ERNIE-4.5-VL MoE routing (#75577)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [4dbe477](https://github.com/vllm-project/vllm/commit/4dbe477dfb48ac4b77c9c94ddc572a3db5d40cf1)

- **作者**: Sheral Kumar
- **时间**: 2026-12-24T19:03:51Z
- **提交信息**: [ROCm][Docker] Set CARGO_HTTP_TIMEOUT for Rust builds (#77302)

Signed-off-by: Sheral Kumar <shekumar@amd.com>

### [70b7578](https://github.com/vllm-project/vllm/commit/70b75783ebf248586ed745f7df7bc89763ec73dd)

- **作者**: Varun Sundar Rabindranath
- **时间**: 2026-12-24T18:50:19Z
- **提交信息**: [Bugfix][TieredOffloading][FS] Fix transfer time computation (#75131)

Signed-off-by: Varun Sundar Rabindranath <vsundarr@redhat.com>

### [c15c67d](https://github.com/vllm-project/vllm/commit/c15c67d0d6536253ce2c146f9007ef9ee03994ef)

- **作者**: stefankoncarevic
- **时间**: 2026-12-24T18:44:23Z
- **提交信息**: [Bugfix][CI] Pin Muse-Glimmer PPL reference per platform (#77528)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [e5c68c7](https://github.com/vllm-project/vllm/commit/e5c68c7c83ebeee17d6a9f5d61b93c8770616388)

- **作者**: djramic
- **时间**: 2026-12-24T18:41:37Z
- **提交信息**: [CI][ROCm] Drop the attention backend sweep from online vision scoring tests (#77570)

Signed-off-by: Djordje Ramic <djoramic@amd.com>

### [600628f](https://github.com/vllm-project/vllm/commit/600628f088fc9448b54ec0ffafe832c5f591aeba)

- **作者**: djramic
- **时间**: 2026-12-24T18:39:47Z
- **提交信息**: [ROCm] Lower the extensible KV cache margin floor to 1 GiB (#73673)

Signed-off-by: Djordje Ramic <djoramic@amd.com>

### [8161bed](https://github.com/vllm-project/vllm/commit/8161bedc98a3858dc9a5f10bbeb07cb6657c2050)

- **作者**: sssqqeer
- **时间**: 2026-12-24T18:39:44Z
- **提交信息**: [KV Offload] Stop probing the running lookup batch after cache reset (#77293)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f66f0de](https://github.com/vllm-project/vllm/commit/f66f0deeb387554c45ee069b671f1237c4bb92b1)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-24T18:39:16Z
- **提交信息**: [KV Offload] Check CPU cache capacity before tier lookups (#77508)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ad8d071](https://github.com/vllm-project/vllm/commit/ad8d071d516c9b094068070ad09e99b529e1f398)

- **作者**: Sergeev Vladislav
- **时间**: 2026-12-24T18:38:44Z
- **提交信息**: [Bugfix][KV Offload] Guard sliding-window chunks against shorter prefix hits (#77329)

Signed-off-by: vsergeev <sergeev.vladislav2000@yandex.ru>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [00a9b28](https://github.com/vllm-project/vllm/commit/00a9b287c589a8361c284e9c82ac0fa08072b465)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T18:32:55Z
- **提交信息**: [Rust Frontend] Match Python on the RL and dev route edge cases (#77472)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>

### [dc234db](https://github.com/vllm-project/vllm/commit/dc234dbfd0c3648c6f3c419cf3956f9c048ab385)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T18:32:38Z
- **提交信息**: [Rust Frontend] Support `POST /stage_weights` (#75492)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [d723357](https://github.com/vllm-project/vllm/commit/d723357e198c51b0410675f81b2ec89730604024)

- **作者**: Yiliu Dong
- **时间**: 2026-12-24T17:44:34Z
- **提交信息**: [Bugfix][NIXL] Align unsharded SWA blocks in NIXL pull under DCP (#74587)

Signed-off-by: Yiliu Dong <91178480+qianlihuang@users.noreply.github.com>
Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: Chauncey <chaunceyjiang@gmail.com>
Co-authored-by: ErinYin <152687652+Missyinlll@users.noreply.github.com>
Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>

### [cd32c41](https://github.com/vllm-project/vllm/commit/cd32c411e0366decdf6bfd28e821072977a9b4e2)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-24T16:50:51Z
- **提交信息**: [CI][CP] Stabilize DeepSeek-V2-Lite context parallel correctness tests (#77428)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [97a48ea](https://github.com/vllm-project/vllm/commit/97a48ea28b247f7dbdf972d93a2c7b8325d4acdd)

- **作者**: Jared Wen
- **时间**: 2026-12-24T16:26:45Z
- **提交信息**: [Recipe] GLM-5.4: add H200, FP8 default on Hopper, NVFP4 on Blackwell (#77499)

Signed-off-by: Jared Wen <jaredwen@inferact.ai>
Signed-off-by: JaredforReal <w1343183023@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: JaredforReal <w1343183023@gmail.com>

### [aac0cd9](https://github.com/vllm-project/vllm/commit/aac0cd91c738a2f5b48842bb651a3f4651c03f5c)

- **作者**: Lucas Wilkinson
- **时间**: 2026-12-24T16:16:20Z
- **提交信息**: [DCP] Add DCP qrep to GLM-5.2 flat model definition  (#53465)

Signed-off-by: Lucas Wilkinson <lwilkins@redhat.com>
Signed-off-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8e64125](https://github.com/vllm-project/vllm/commit/8e641252c7fd7dda9d1c72bc44f95cb1e8adf5bf)

- **作者**: jack
- **时间**: 2026-12-24T15:49:09Z
- **提交信息**: [Bugfix][Frontend] Emit assistant header for leading system messages in DeepSeek-V4.1 (#77451)

Signed-off-by: jack <QwertyJack@users.noreply.github.com>
Co-authored-by: maogen.ymg <yangmg1032@gmail.com>

### [d95444f](https://github.com/vllm-project/vllm/commit/d95444f7220a250ee78872e4a5327c704fcc0e20)

- **作者**: simon-veitner-redhat
- **时间**: 2026-12-24T15:02:41Z
- **提交信息**: [Kernel][Perf] Inkling2: NVFP4 experts on SM90 DeepGEMM Mega MoE (#69767)

Signed-off-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Robert Shaw <114415538+robertgshaw2-redhat@users.noreply.github.com>
Co-authored-by: Lucas Wilkinson <LucasWilkinson@users.noreply.github.com>

### [8356554](https://github.com/vllm-project/vllm/commit/835655410c916dad6d6823235ba3eb0802d1b8b9)

- **作者**: 王金旭
- **时间**: 2026-12-24T14:43:59Z
- **提交信息**: [Perf][KVConnector] Forward-anchored producer send readiness for Mooncake & NIXL Push (#69857)

Signed-off-by: wjinxu <105263726+wjinxu@users.noreply.github.com>
Signed-off-by: xingjie zhou <zhouxingjie0721@gmail.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: xingjie zhou <zhouxingjie0721@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

### [8033f41](https://github.com/vllm-project/vllm/commit/8033f41d4355ad9e041aceee7e4771b37e482aff)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T14:34:14Z
- **提交信息**: [Rust Frontend] Move the RL dev routes into `routes/rl` (#77471)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3e20424](https://github.com/vllm-project/vllm/commit/3e204248f3a1adbb4cffec3672bb681529c856d9)

- **作者**: GuorongYe
- **时间**: 2026-12-24T13:54:01Z
- **提交信息**: [Bugfix][EC] Write republished GPU encoder outputs through to the filesystem (#77488)

Signed-off-by: grYe99 <guorongye99@gmail.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3f73d28](https://github.com/vllm-project/vllm/commit/3f73d2829b07cc3b479f58c377bcea1153d9e090)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T13:25:38Z
- **提交信息**: [Rust Frontend] Parse and print floats in chat templates as Python does (#77466)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [7b0a2f7](https://github.com/vllm-project/vllm/commit/7b0a2f73f1e8e569dfa3580c4372534d6a4264d8)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T13:22:56Z
- **提交信息**: [CI] Disable transparent huge pages for the Rust frontend in server tests (#77484)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [07cfa58](https://github.com/vllm-project/vllm/commit/07cfa58557b590f5310e58387ff523ba1d1e12ba)

- **作者**: BBAAAWWWEEK
- **时间**: 2026-12-24T12:59:36Z
- **提交信息**: [Bugfix][EC] Skip local prompt embeddings in Mooncake consumer waits (#76143)

Signed-off-by: BBAAAWWWEEK <247950653+BBAAAWWWEEK@users.noreply.github.com>
Co-authored-by: BBAAAWWWEEK <247950653+BBAAAWWWEEK@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7bb7c34](https://github.com/vllm-project/vllm/commit/7bb7c34f60f8878ea7544fb06c89b6a58e536a55)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T12:43:45Z
- **提交信息**: [Rust Frontend] Report decoded tokens in generate prompt logprobs (#77464)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4270929](https://github.com/vllm-project/vllm/commit/4270929505d0d43aa408dbf9112b278cc5e4edd1)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T12:43:40Z
- **提交信息**: [Rust Frontend] Bump `minijinja` to 3.1.0 (#77465)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [86237b3](https://github.com/vllm-project/vllm/commit/86237b389cdef7af281b7770d88e986961f19a3a)

- **作者**: Bany Zhao
- **时间**: 2026-12-24T12:43:17Z
- **提交信息**: [Model] Support EAGLE3 speculative decoding for FireRedASR2 (#74274)

Signed-off-by: Bany Zhao <hongwei7227@gmail.com>

### [746517e](https://github.com/vllm-project/vllm/commit/746517e30e15a44896aea1b67cee3f90c7233e09)

- **作者**: Hangrui Cao
- **时间**: 2026-12-24T12:41:35Z
- **提交信息**: [Model] Support Qwen-Audio-3.1-Jev audio decision models on /v1/systemone (#77316)

Signed-off-by: HangruiCao2000 <caohangrui2000@gmail.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7bdc5ed](https://github.com/vllm-project/vllm/commit/7bdc5ed907a10734f555afb8f8c29d3d72e03c83)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T12:36:07Z
- **提交信息**: [Rust Frontend] Write Harmony assistant history in block order (#77138)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [882c541](https://github.com/vllm-project/vllm/commit/882c541bbe88296e2aaac28e7f45003e3ad1f12d)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T12:35:39Z
- **提交信息**: [Rust Frontend] Return `prompt_text` for renderers that produce token IDs (#77370)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [00fa761](https://github.com/vllm-project/vllm/commit/00fa7610f3eecb2f5686df8f66914c829c12f338)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T12:35:17Z
- **提交信息**: [Rust Frontend][gRPC] Restore engine errors from a remote worker in `GrpcLlm` (#77445)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fc9a0e6](https://github.com/vllm-project/vllm/commit/fc9a0e6d5377936ef19fa9fe3e3c1f51f9cec42c)

- **作者**: Yiliu Dong
- **时间**: 2026-12-24T12:33:05Z
- **提交信息**: [Bugfix][Spec Decode] Reject NaN draft logits instead of accepting or collapsing to token 0 (#74588)

Signed-off-by: Yiliu Dong <91178480+qianlihuang@users.noreply.github.com>
Co-authored-by: Chauncey <chaunceyjiang@gmail.com>
Co-authored-by: ErinYin <152687652+Missyinlll@users.noreply.github.com>

### [bf7d266](https://github.com/vllm-project/vllm/commit/bf7d26634f0b7508dd16a639cc4b2f55b69f1c66)

- **作者**: Zeyu Yang
- **时间**: 2026-12-24T12:18:25Z
- **提交信息**: [Platform] Expose UVA availability as a platform hook (#76853)

Signed-off-by: yangzeyu <yangzeyu7@huawei.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9659832](https://github.com/vllm-project/vllm/commit/9659832750cc12859f8d46c1043673a367d02eba)

- **作者**: Ziqi Yin
- **时间**: 2026-12-24T12:01:26Z
- **提交信息**: [Perf][MoE] Compute packed SiLU UE8M0 scales from exponent bits (#75832)

Signed-off-by: Ziqi Yin <62246771+Heisenberg-Yin@users.noreply.github.com>

### [16c850a](https://github.com/vllm-project/vllm/commit/16c850a33ff54cc5c4e07197944305cbabe18330)

- **作者**: Ziqi Yin
- **时间**: 2026-12-24T11:56:10Z
- **提交信息**: [Perf][MoE] Count expert tokens with masked bins and one-warp tiles (#75834)

Signed-off-by: Ziqi Yin <62246771+Heisenberg-Yin@users.noreply.github.com>

### [501276f](https://github.com/vllm-project/vllm/commit/501276f969c900bbf522cefccfe7ee47133c6f6e)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-24T11:46:24Z
- **提交信息**: [KV Offload] Skip unused key and spec builds for long prefix loads (#77187)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [86cd8a6](https://github.com/vllm-project/vllm/commit/86cd8a6c37985df2bcf8e125df2e90982b1426de)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T11:29:21Z
- **提交信息**: [Rust Frontend] Ban crypto primitives outside OpenSSL in `deny.toml` (#76728)

Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9d233f1](https://github.com/vllm-project/vllm/commit/9d233f178fb84c3ae668a9f3b350ceb920d5a3e3)

- **作者**: Bugen Zhao
- **时间**: 2026-12-24T11:24:59Z
- **提交信息**: [CI][Rust Frontend] Triage and enable skipped server tests (#73018)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7e83be0](https://github.com/vllm-project/vllm/commit/7e83be08f8a027f7f3ada144ba403fb658e74424)

- **作者**: jiabaoTang
- **时间**: 2026-12-24T11:11:08Z
- **提交信息**: [Perf][LoRA] Avoid rebuilding the adapter registry for single-ID checks (#77102)

Signed-off-by: tjb <2686096038@qq.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [bc109b1](https://github.com/vllm-project/vllm/commit/bc109b11445911c34c08dc0c7217038ad1f1a427)

- **作者**: Namita-aws
- **时间**: 2026-12-24T10:58:17Z
- **提交信息**: [CI] Add a two-node NIXL P/D accuracy test over EFA (#76569)

Signed-off-by: Namita Dandawate <namitd@amazon.com>
Co-authored-by: Robert Shaw <114415538+robertgshaw2-redhat@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [599e2f6](https://github.com/vllm-project/vllm/commit/599e2f60c195a6df73a0b71ede98e48d7d3f7ab5)

- **作者**: herotai214
- **时间**: 2026-12-24T10:43:39Z
- **提交信息**: [Rust Frontend][gRPC] Validate data URI media by its header, not a full URL parse (#76673)

Signed-off-by: herotai214 <herotai214@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [2ba22ba](https://github.com/vllm-project/vllm/commit/2ba22bad379889f142745218111801ccd9e66cc2)

- **作者**: Yiming Huang
- **时间**: 2026-12-24T10:41:54Z
- **提交信息**: [Bugfix][KV Offload] Report failed KVCR load submissions (#76790)

Signed-off-by: Tim002 <HolaTim@hotmail.com>
Co-authored-by: Tim002 <HolaTim@hotmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [34925c2](https://github.com/vllm-project/vllm/commit/34925c2e8866429a2ab5d4492bf0107d240ca1d7)

- **作者**: Thien Tran
- **时间**: 2026-12-24T09:59:22Z
- **提交信息**: [Bugfix][Perf][Kimi K3] Fix the FP8 indexer's key-scale race and speed up the KDA scans (#77413)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d37c76f](https://github.com/vllm-project/vllm/commit/d37c76fd5a26204da5f548b0aef0864d617c374d)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-24T09:12:52Z
- **提交信息**: [Bugfix][MiniMax-M3] Chunk eager vision tower forward to bound peak activation memory (#77106)

Signed-off-by: khluu <khluu000@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [12150f6](https://github.com/vllm-project/vllm/commit/12150f6a57ce77e83e65749a51443cbd73aeed74)

- **作者**: Tony Lin
- **时间**: 2026-12-24T09:07:50Z
- **提交信息**: [EPLB][HY4] Enable EPLB for HY4 (#77419)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1264f00](https://github.com/vllm-project/vllm/commit/1264f003553934d9e99079ffca1dcfa9e055c01f)

- **作者**: yiminghub2024
- **时间**: 2026-12-24T08:46:35Z
- **提交信息**: [Recipe] Qwen4-35B-A3B: add official FP8 on Hygon BW1100 144 GB (#77136)

Signed-off-by: yiminghub2024 <202503791+yiminghub2024@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [e1346e5](https://github.com/vllm-project/vllm/commit/e1346e565a368cbe889cef5311e3596d07ccfa76)

- **作者**: djramic
- **时间**: 2026-12-24T08:31:38Z
- **提交信息**: [CI][ROCm] Clean up once per file instead of after every test in pooling (#77245)

Signed-off-by: Djordje Ramic <djoramic@amd.com>

### [b279cf7](https://github.com/vllm-project/vllm/commit/b279cf7c8569d3ac85256a5d38aac2dae352a472)

- **作者**: Yutong Du
- **时间**: 2026-12-24T08:02:32Z
- **提交信息**: [MM][Perf] Capture exact encoder token budgets for PaddleOCR-VL (#77158)

Signed-off-by: Yutong Du <xduyuitown@gmail.com>

### [0fc44d3](https://github.com/vllm-project/vllm/commit/0fc44d360bcc328d05c89d66ec79cff14f48c1a2)

- **作者**: Jared Wen
- **时间**: 2026-12-24T07:57:13Z
- **提交信息**: [Recipe] GLM-5.4: add GB200 (two trays, TP8) (#77418)

Signed-off-by: Jared Wen <jaredwen@inferact.ai>
Signed-off-by: JaredforReal <w1343183023@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: JaredforReal <w1343183023@gmail.com>

### [87ed82e](https://github.com/vllm-project/vllm/commit/87ed82ecf603ce7dc7b88249ee75cd4580b94f43)

- **作者**: Dylan
- **时间**: 2026-12-24T07:32:41Z
- **提交信息**: [Rust Frontend][Multimodal] Stamp Muse Spark clips with their source time (#77059)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7bec12f](https://github.com/vllm-project/vllm/commit/7bec12f796ba8d2a68de047ab0b1fa4b1331ecc9)

- **作者**: Dylan
- **时间**: 2026-12-24T07:32:17Z
- **提交信息**: [Rust Frontend] Sanitize error messages at the HTTP boundary and pass worker errors through gRPC (#75222)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [76789fe](https://github.com/vllm-project/vllm/commit/76789fe9b6193ef4d24b2fbe0c941066d6548b11)

- **作者**: Bojiang Li
- **时间**: 2026-12-24T07:20:50Z
- **提交信息**: [Bugfix][KV Offload] Preserve mixed-width transfer regions in direct filesystem caches (#71800)

Signed-off-by: Bojiang Li <327132355+bojiang-li@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ddd7560](https://github.com/vllm-project/vllm/commit/ddd7560a1289ae35f063a55a098094448ad463d0)

- **作者**: Ronald
- **时间**: 2026-12-24T07:16:50Z
- **提交信息**: [Feature][RL] Add model selection to finish_weight_update baseline verification (#77253)

Signed-off-by: Ronald1995 <ronaldautomobile@163.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9d797df](https://github.com/vllm-project/vllm/commit/9d797df783ed51ea112f909a3dac59f309170434)

- **作者**: JasonTian1996
- **时间**: 2026-12-24T07:06:11Z
- **提交信息**: [Recipe] GLM-5.4: add MXFP4-FP8 and INT8 on Zhenwu M890 and 810E (#77384)

Signed-off-by: JasonTian1996 <372663219+JasonTian1996@users.noreply.github.com>
Co-authored-by: JasonTian1996 <372663219+JasonTian1996@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [0b62ea7](https://github.com/vllm-project/vllm/commit/0b62ea77d521a3ae5a2bba1fd1716ab6b30ea2cc)

- **作者**: Xander-cpu17
- **时间**: 2026-12-24T06:59:45Z
- **提交信息**: [Perf][MoE] Add RTX 4090 BF16 fused MoE configs for Qwen3-30B-A3B, Gemma 4 and Qwen3.5 (TP4) (#77343)

Signed-off-by: Xin Xu <371655911+Xander-cpu17@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [00c47f9](https://github.com/vllm-project/vllm/commit/00c47f9b5266182ec30fe59109350f536f24f531)

- **作者**: Dilber
- **时间**: 2026-12-24T06:54:07Z
- **提交信息**: [Benchmark] Keep the client prompt length when usage reports zero prompt tokens (#67537)

Signed-off-by: Dilber P Shakir <dilbersha@gmail.com>

### [beb6c81](https://github.com/vllm-project/vllm/commit/beb6c813125fd0e07a94f409112619c0606af697)

- **作者**: Yufan Zhuang
- **时间**: 2026-12-24T06:48:55Z
- **提交信息**: [Bugfix][LoRA] Scale lora_b out of place in optimize() (#64473)

Signed-off-by: Yufan Zhuang <EvanZhuang@aol.com>
Co-authored-by: Gemini <gemini@google.com>
Co-authored-by: Jee Jee Li <jeejeelee@inferact.ai>

### [39ad5a2](https://github.com/vllm-project/vllm/commit/39ad5a25ce8ebb4434110d4301e9156ce1e93c00)

- **作者**: Chenyu Wang
- **时间**: 2026-12-24T06:27:14Z
- **提交信息**: [Bugfix][KV Offload] Count other plans' unpinned residents in _admit_promotions (#76306)

Signed-off-by: Delusion2333 <wangcy0205@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b432fda](https://github.com/vllm-project/vllm/commit/b432fda0676d30ec3e8df60a21ac5bee4de7dba7)

- **作者**: Tyler Michael Smith
- **时间**: 2026-12-24T06:18:31Z
- **提交信息**: [Rust Frontend] Use OpenSSL for prompt-block SHA-256 (#73739)

Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [a8a0566](https://github.com/vllm-project/vllm/commit/a8a0566cc6225723bf522cc023754ee02259dda3)

- **作者**: Jee Jee Li
- **时间**: 2026-12-24T06:11:58Z
- **提交信息**: [Model] Support HY4.1 Flash (#77374)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [82b5942](https://github.com/vllm-project/vllm/commit/82b5942db880fba1fd35c972430a595aee493556)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-24T05:58:01Z
- **提交信息**: [Docs][KV Offload] Document the transfer, lookup and tiering metrics (#77133)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b9b5544](https://github.com/vllm-project/vllm/commit/b9b5544285efab34c6d2f1718a43e9923f561073)

- **作者**: aoshen02
- **时间**: 2026-12-24T05:08:37Z
- **提交信息**: [Bugfix][AuxOutput] Cap per-rank topk_logprobs chunk VRAM for large vocabularies (#76204)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [d74d199](https://github.com/vllm-project/vllm/commit/d74d199d28c7b84fa64d8d4c5cb29d3803b79fe4)

- **作者**: Shawn Sun
- **时间**: 2026-12-24T04:58:41Z
- **提交信息**: [Bugfix] Require mistral-common 1.13.1 for `developer` role support (#64861)

Signed-off-by: Shawn Sun <illusionruin@gmail.com>
Signed-off-by: Jaeyeon Kim <anencore94@gmail.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Jaeyeon Kim <anencore94@gmail.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [3899524](https://github.com/vllm-project/vllm/commit/38995247cea25656c377471715a5133b277ac859)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-24T04:58:21Z
- **提交信息**: [KV Offload] Refresh reused LRU prefixes in eviction order (#77150)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Signed-off-by: Guan-Ming Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b590c0a](https://github.com/vllm-project/vllm/commit/b590c0ad67f03077be8411603303ca3c0c4aa752)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-24T04:58:10Z
- **提交信息**: [KV Offload] Document CPU hint retention and add a default TTL knob (#74639)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9f7c623](https://github.com/vllm-project/vllm/commit/9f7c6231086089fb677bdea83ab44b82f0d95596)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-24T04:57:54Z
- **提交信息**: [Bugfix][KV Offload] Keep a pinned key in its plan when the promotion skips it (#74582)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [15c0ab4](https://github.com/vllm-project/vllm/commit/15c0ab419655073f7eba003f0a30d4accec6de00)

- **作者**: Thedaiyyds
- **时间**: 2026-12-24T04:46:51Z
- **提交信息**: [Perf][Kernel] Optimize reshape_and_cache_flash launch config, HND mapping, and FP8 conversion (#74134)

Signed-off-by: Thedaiyyds <1401182001@qq.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [a155394](https://github.com/vllm-project/vllm/commit/a1553942b68e525e0559dc81e79804f05c2fd21c)

- **作者**: Gao Shang
- **时间**: 2026-12-24T04:44:27Z
- **提交信息**: [MM] Support mm_device_do_normalize for Isaac (#76726)

Signed-off-by: Sh-Gao <sh_gao@outlook.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [f9b29c5](https://github.com/vllm-project/vllm/commit/f9b29c55b5b2533ade7df37b83104d9502de7554)

- **作者**: Jee Jee Li
- **时间**: 2026-12-24T04:36:46Z
- **提交信息**: [Recipe] Add HY4.1 Flash (#77372)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [f508d14](https://github.com/vllm-project/vllm/commit/f508d14d7151935e9ff06d60fbc8c84865cc827c)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-24T04:28:01Z
- **提交信息**: [MM] Support mm_device_do_normalize for Muse Glimmer (#76657)

Signed-off-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d7ba924](https://github.com/vllm-project/vllm/commit/d7ba924e334e0d53b79c930d0f611049eee7de63)

- **作者**: Tan Pin Siang
- **时间**: 2026-12-24T04:22:41Z
- **提交信息**: [Recipe][ROCm] Muse Glimmer 1.5: use AITER attention on AMD (#77283)

Signed-off-by: Tan Pin Siang <tanpinsiang@gmail.com>
Co-authored-by: TJian <tunjian.tan@embeddedllm.com>

### [4e9325c](https://github.com/vllm-project/vllm/commit/4e9325cc73eb375287dc20f57a026072841bc12a)

- **作者**: Aaravos
- **时间**: 2026-12-24T04:20:26Z
- **提交信息**: [Spec Decode][Transformers] Enable local argmax for greedy draft models (#73843)

Signed-off-by: tgghzyh <430211065@qq.com>

### [3392ed8](https://github.com/vllm-project/vllm/commit/3392ed8b167c9afae37b7325d24c8cb2b3eb9206)

- **作者**: Tony Lin
- **时间**: 2026-12-24T03:40:53Z
- **提交信息**: [Spec Decode][HY4] Enable adaptive verification for HY4 DFly (#77117)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [283fe11](https://github.com/vllm-project/vllm/commit/283fe116fa30a362596aaa8f10bdf6fbd93c5a5f)

- **作者**: Rehan Khan
- **时间**: 2026-12-24T03:14:45Z
- **提交信息**: [Attention] Let backends provide their fast prefill backend (#76829)

Signed-off-by: Rehan Khan <Rehan.Khan7@ibm.com>

### [ff04f44](https://github.com/vllm-project/vllm/commit/ff04f44c17e4ed075e3f199ff3e4a56d57076d5b)

- **作者**: Isotr0py
- **时间**: 2026-12-24T02:30:39Z
- **提交信息**: [Core][Model] Unify custom bidirectional attention ranges via ModelState (#77074)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: yarikama <amaki30226@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bec78a7](https://github.com/vllm-project/vllm/commit/bec78a7df77717b79a0ef844d4f8de7d315a5687)

- **作者**: wzx0726
- **时间**: 2026-12-24T02:24:47Z
- **提交信息**: [Model] Pass embed_tokens prefix to VocabParallelEmbedding across models and MTP heads (#77097)

Signed-off-by: wzx0726 <278573478+wzx0726@users.noreply.github.com>
Co-authored-by: wzx0726 <278573478+wzx0726@users.noreply.github.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [de775e0](https://github.com/vllm-project/vllm/commit/de775e05a79bcd285bc71e86024d6649caaff104)

- **作者**: Yicong Wang
- **时间**: 2026-12-24T02:17:39Z
- **提交信息**: [Perf][DSv4.1][PCP] Size compressor tail gathers by active segments (#76311)

Signed-off-by: wangyicong <wangyicong@bytedance.com>
Co-authored-by: Codex <noreply@openai.com>

### [4ac22c7](https://github.com/vllm-project/vllm/commit/4ac22c71d98a46f6313e13873d625021fbdb5c95)

- **作者**: zhanglinchen96
- **时间**: 2026-12-24T02:12:16Z
- **提交信息**: [Bugfix][MLA] Guard CompressedSlotMappingKernel against writing to reserved null block 0 (#73388)

Signed-off-by: zhanglinchen96 <1377025650@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Qiu Chunshuo <chunshuoq@gmail.com>

### [2eaaf62](https://github.com/vllm-project/vllm/commit/2eaaf6268660e3555314c8e529b6ad25e4506c71)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-24T02:11:36Z
- **提交信息**: [Bugfix][PCP][DeepSeek-V4.1] Align sparse SWA decode/prefill split with indexer under PCP (#77145)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e467156](https://github.com/vllm-project/vllm/commit/e4671562b8563fcb4f9a114a6b7d813376f6e303)

- **作者**: htydecode
- **时间**: 2026-12-24T01:30:09Z
- **提交信息**: [Bugfix][Utils] Detect cgroup v1 co-mounted cpu,cpuacct and mount-root CPU quotas (#76176)

Signed-off-by: htydecode <409919778@qq.com>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: Chendi.Xue <chendi.xue@intel.com>

### [bba4f83](https://github.com/vllm-project/vllm/commit/bba4f83d9633918d1646fdd677f8ecab027c3533)

- **作者**: Daniel Chan
- **时间**: 2026-12-24T01:28:15Z
- **提交信息**: [ROCm][gfx1250] rocm attn wmma (#74327)

Signed-off-by: Daniel Chan <Daniel.Chan@amd.com>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>

### [d813496](https://github.com/vllm-project/vllm/commit/d813496fe55e072f648d8b02824c309218b2e56c)

- **作者**: Misha Goin
- **时间**: 2026-12-24T00:32:04Z
- **提交信息**: [Perf][Mistral5] Fuse the TP all-reduce with the wide residual for BF16 streams (#76861)

Co-authored-by: vllm-agent <claw@inferact.ai>

### [a660e3b](https://github.com/vllm-project/vllm/commit/a660e3be75cf5678ab31781bc33a6c146d022678)

- **作者**: gitbisector
- **时间**: 2026-12-24T00:30:26Z
- **提交信息**: [Bugfix][Mistral5] Skip the fused all-reduce wide residual without a shared symmetric-memory fabric (#76948)

Signed-off-by: Git Bisector <gitbisector@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [edab2dd](https://github.com/vllm-project/vllm/commit/edab2dd1e345e52f0ecdd48389df0936e2e6371c)

- **作者**: cjackal
- **时间**: 2026-12-24T00:29:19Z
- **提交信息**: [Bugfix][Spec Decode] Fix adaptive verification startup crash from stale graph rows (#77311)

Signed-off-by: cjackal <44624812+cjackal@users.noreply.github.com>

### [da4e20a](https://github.com/vllm-project/vllm/commit/da4e20a293575bcde15a98105928160a140f5a7a)

- **作者**: Misha Goin
- **时间**: 2026-12-24T00:27:10Z
- **提交信息**: [Kernel][Build] Bump TileLang to 0.1.16 on CUDA (#76969)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [83ff631](https://github.com/vllm-project/vllm/commit/83ff6312c24392230655a55a87b9138b20649630)

- **作者**: Totoro
- **时间**: 2026-12-24T00:20:09Z
- **提交信息**: [Perf][Inkling2] Use native MXFP8 for SM12x expert GEMMs (#70465)

Signed-off-by: Totoro <msy626836554@gmail.com>
Signed-off-by: Totoro-qaq <279883115+Totoro-qaq@users.noreply.github.com>
Co-authored-by: Totoro-qaq <279883115+Totoro-qaq@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-25
**监控日期**: 2026-12-24
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8563
- **最后更新**: 2026-12-25T01:25:28Z

## 提交统计

- **昨日提交总数**: 38
- **提交者数量**: 25
- **主要提交者**: lailoo, y-null, shijia-10

## AI分析总结

# vllm-omni 昨日提交分析（第1/1批，38条）

## 1. 主要更新类型
- **CI/Build（约13条）**：占比最高，涵盖 B200 集群对齐、ROCm/AMD 验证体系扩充、文档构建触发优化等。
- **Bugfix（约14条）**：集中在 Diffusion（扩散模型）请求生命周期、帧尺寸、错误传播，以及 NPU/ROCm 平台兼容性。
- **重构/性能优化（约6条）**：核心 runner 整合、异步传输统一、VAE 计算复用、Attention/模型辅助函数统一。
- **功能/模型支持（约5条）**：Ascend 端算子融合、Vidu-S3、FLUX.2 Klein、MiniCPM-o 4.5 等模型适配。

## 2. 关键变更点与项目方向的关系
- **多硬件平台战略强化**：大量 ROCm、Ascend(NPU)、B200 相关提交，直接呼应项目"omni-modality + 多硬件 serving"的定位——在 CUDA 之外，让 AMD 与华为昇腾平台具备可阻塞（blocking）级别的 CI 质量门槛（如 FP8 QK rotation 检查转为阻塞项、RNG 可复现性、fused RMSNorm 行为验证）。
- **CI 工程化治理**：多 job 与 SHA 绑定的 Ready 选择机制、文档构建仅在标记 `ready` 的 PR 触发、32K 上下文测试统一——反映项目在高吞吐协作下对资源效率与流程规范的重视。
- **扩散模型请求生命周期收口**：撤回排队中的内联更新、保留致命错误、先释放终端输出流再返回错误——这批修复指向一个共同目标：让扩散推理服务在中止/异常场景下不泄漏状态、不吞错误，是 serving 可靠性的关键。

## 3. 对项目的影响和潜在意义
- **可信度提升**：ROCm 检查由"报告型"转为"阻塞型"，意味着 AMD 路径回归风险将被门禁拦截，降低多平台用户踩坑概率。
- **核心架构简化**：worker 中 model runner 整合并移除退役的 V1 辅助代码、异步 chunk 传输在 MRv2 上统一，减少重复路径，为后续功能演进降低维护成本。
- **资源与协作效率**：Doc 构建按需触发、服务器复用（MiniCPM-o DSpark）、测试参数统一，缓解 CI 基础设施压力。
- **模型覆盖扩展**：Vidu-S3、Audex 2B 语音往返、Magi2 mHC 路由、BAGEL、Helios 等加入测试面，扩大"全模态"承诺的实际验证范围。

## 4. 值得关注的技术点
- **ROCm 数值一致性验证体系**：per-request RNG 可复现、fused RMSNorm+residual 行为、SDPA 参考精度回退（MI3xx）——这些是 GPU 算子移植中最隐蔽的坑，值得借鉴其测试设计。
- **Ascend 算子融合策略**：LingBot Q/K RMSNorm 融合采用"opt-in"渐进方式，MAGI-2 mHC 与 torch_npu 算子融合，体现硬件厂商深度参与的优化路径。
- **扩散请求状态机修复**：错误/中止时对排队更新、prefetch、输出流的有序清理，是异步流式推理中典型的并发边界问题。
- **AI 协作痕迹**：多条提交出现 Claude 作为 Co-author，反映项目已接受 AI 辅助开发的工作流。

## 5. 对项目发展的整体影响
结合 README"Easy, fast, and cheap omni-modality model serving for everyone"的愿景，昨日这批提交呈现清晰的重心：**从功能铺开转向工程成熟度**。项目正把"人人可用"落实为——多硬件（CUDA/ROCm/Ascend/B200）均有可门禁的质量保障、扩散与语音等多模态路径在异常场景下稳定可预期、核心调度与 runner 架构收敛以支撑后续演进。短期看，这批工作不带来炫目的新模型，但会显著降低用户在非 CUDA 平台和中止/重试场景下的故障率，是项目迈向生产级 omni serving 的必要积累；长期看，统一的异步传输与 runner 抽象将为未来更多模态和硬件扩展留出清晰接口。

## 详细提交记录

### [c32f2f5](https://github.com/vllm-project/vllm-omni/commit/c32f2f54c85068b57d8c3d2612ed77b5e2ef9ab3)

- **作者**: Jared Wen
- **时间**: 2026-12-24T17:56:32Z
- **提交信息**: [Recipe] Vidu-S3: drop the invalid b200_4x hardware key (#13002)

Signed-off-by: JaredforReal <w1343183023@gmail.com>
Co-authored-by: JaredforReal <w1343183023@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a252332](https://github.com/vllm-project/vllm-omni/commit/a25233251b48ae41a9f417cfe911042d63460711)

- **作者**: wangyu
- **时间**: 2026-12-24T13:54:31Z
- **提交信息**: [CI/Build] Align B200 jobs with the isolated vLLM Kubernetes pool (#12982)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [6896ec0](https://github.com/vllm-project/vllm-omni/commit/6896ec029d6de0d3e261fff9b573d995c9520789)

- **作者**: haic0
- **时间**: 2026-12-24T13:35:15Z
- **提交信息**: [CI/Build][ROCm] Check BAGEL per-request RNG reproducibility on ROCm (#12940)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [8208af8](https://github.com/vllm-project/vllm-omni/commit/8208af8f184f4c44aea31521bd40157a0ed7c753)

- **作者**: haic0
- **时间**: 2026-12-24T13:34:39Z
- **提交信息**: [CI/Build][ROCm] Check fused RMSNorm and residual behavior on HIP (#12937)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [4a6f217](https://github.com/vllm-project/vllm-omni/commit/4a6f2177b3bdaabe19c1a7ca5ee8a16d5268daef)

- **作者**: y-null
- **时间**: 2026-12-24T12:54:44Z
- **提交信息**: [CI/Build] Reuse the MiniCPM-o 4.5 DSpark server for CUDA Merge Turn text checks (#12913)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [8bae710](https://github.com/vllm-project/vllm-omni/commit/8bae710b26c894d53525d6b38acf553c3e00bbec)

- **作者**: haic0
- **时间**: 2026-12-24T12:34:27Z
- **提交信息**: [CI/Build][ROCm] Run the Audex 2B offline speech round trip in AMD Weekly (#12938)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [df51908](https://github.com/vllm-project/vllm-omni/commit/df51908c893762a3d0ce4a7fe5ccb8c4051696b5)

- **作者**: haic0
- **时间**: 2026-12-24T12:33:37Z
- **提交信息**: [CI/Build][ROCm] Make the AMD Ready FP8 QK rotation check blocking (#12936)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [8c6fafc](https://github.com/vllm-project/vllm-omni/commit/8c6fafc9bec09281eed25bb1715bb58ce6484a63)

- **作者**: haic0
- **时间**: 2026-12-24T12:33:02Z
- **提交信息**: [CI/Build][ROCm] Test Qwen3-Omni EP and DP rejection on ROCm (#12939)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [7121cc0](https://github.com/vllm-project/vllm-omni/commit/7121cc0515aed4b88362d42d4df0bcc7714ce6ee)

- **作者**: haic0
- **时间**: 2026-12-24T12:32:09Z
- **提交信息**: [CI/Build][ROCm] Exercise Flux3 flow-map capture and replay on HIP (#12935)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [3dba907](https://github.com/vllm-project/vllm-omni/commit/3dba90790ed4c6e0c93d5af2dc6f46a5abbb9050)

- **作者**: NingLee
- **时间**: 2026-12-24T11:41:45Z
- **提交信息**: [Bugfix] Stop HS block staging at unsavable prompt tail (#12439) (#12444)

Signed-off-by: NingLee <ning.lee@outlook.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [2391900](https://github.com/vllm-project/vllm-omni/commit/23919002ff104b120b89cba72d9dcf086ebf9088)

- **作者**: haic0
- **时间**: 2026-12-24T11:00:06Z
- **提交信息**: [CI/Build][ROCm] Cover Magi2 mHC routing and mixing in AMD Ready (#12934)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [6b23d23](https://github.com/vllm-project/vllm-omni/commit/6b23d236b4e440f3a157e0512e1435382c059731)

- **作者**: Chenlitao1e
- **时间**: 2026-12-24T10:54:01Z
- **提交信息**: [Model] Skip unused masked-image VAE encoding in FLUX.2 Klein inpainting (#12816)

Signed-off-by: Chenlitao1e <chenlitao1231@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [c704bcd](https://github.com/vllm-project/vllm-omni/commit/c704bcd619531b3e445078a3509888571d86f1a9)

- **作者**: Alex Brooks
- **时间**: 2026-12-24T10:35:38Z
- **提交信息**: [Feature] Only Trigger Doc Builds on PRs Marked as `ready` (#11139)

Signed-off-by: Alex Brooks <albrooks@redhat.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [dd387dd](https://github.com/vllm-project/vllm-omni/commit/dd387dd217cd74d169dff7678b4d4b3944e8f430)

- **作者**: wangyu
- **时间**: 2026-12-24T10:31:17Z
- **提交信息**: [CI/Build] Support multiple jobs and SHA-bound Ready selections (#12715)

Signed-off-by: wangyu <410167048@qq.com>
Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [ff90650](https://github.com/vllm-project/vllm-omni/commit/ff906505c3dcde6428bcaed31ebd7908a8b51698)

- **作者**: Zhang Ziyu
- **时间**: 2026-12-24T10:27:34Z
- **提交信息**: [Hardware][Ascend] Add opt-in LingBot Q/K RMSNorm fusion (#11788)

Signed-off-by: Zhang Ziyu <448424548@qq.com>

### [ebbdef5](https://github.com/vllm-project/vllm-omni/commit/ebbdef53946f64ec1dbcdb7f1b9350af9a04aab1)

- **作者**: amy-why-3459
- **时间**: 2026-12-24T09:48:45Z
- **提交信息**: [Core] Consolidate model runners in worker and remove retired V1 helpers (#12877)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [5e59ee8](https://github.com/vllm-project/vllm-omni/commit/5e59ee8df3a3f13289a79ac65bf22a0bdf5c3055)

- **作者**: amy-why-3459
- **时间**: 2026-12-24T08:57:19Z
- **提交信息**: [Bugfix] Inherit OmniPlatform in Vidu S3 fake NPU platform test (#12983)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [89d391b](https://github.com/vllm-project/vllm-omni/commit/89d391ba53d8ed981de1a25851b9fc3ed3f14266)

- **作者**: Dong1017
- **时间**: 2026-12-24T08:45:22Z
- **提交信息**: [Bugfix][Diffusion] Withdraw queued inline updates when a request is aborted (#12825)

Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [97f5e9f](https://github.com/vllm-project/vllm-omni/commit/97f5e9f67a32089d1e56971f65fd2e0f4c16929b)

- **作者**: Linze Shi
- **时间**: 2026-12-24T07:35:00Z
- **提交信息**: [Test] Cover CustomOp platform dispatch (#7578)

Signed-off-by: Linze-Shi <linzeshi0@gmail.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [a3bd235](https://github.com/vllm-project/vllm-omni/commit/a3bd2350722fd13bf6299feafb012fa1d01ecc08)

- **作者**: tlysanhuo
- **时间**: 2026-12-24T07:26:33Z
- **提交信息**: [Bugfix] Initialize offloaded MiniMax-H3-Image text tower on CPU (#10269)

Signed-off-by: tly <2200895168@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [ffc2740](https://github.com/vllm-project/vllm-omni/commit/ffc2740e8ed50dc10e4cbddc9237e00f3db40563)

- **作者**: Tianzhu
- **时间**: 2026-12-24T06:53:22Z
- **提交信息**: [Refactor][Model][Ascend] Unify Vidu S3 attention, configuration and model helpers (#12725)

Signed-off-by: wtz2333 <67353378+wtz2333@users.noreply.github.com>

### [6bf6e41](https://github.com/vllm-project/vllm-omni/commit/6bf6e41e966f2eb527940239a4ddcb1416266a74)

- **作者**: Mehdy Bohlool
- **时间**: 2026-12-24T06:52:59Z
- **提交信息**: [Misc][Diffusion] List FluxSingleTransformerBlock in FluxTransformer2DModel._repeated_blocks (#11702)

Signed-off-by: Mehdy Bohlool <bohlool@gmail.com>

### [7596dbb](https://github.com/vllm-project/vllm-omni/commit/7596dbb5b9cf5b4e0c84caf6873ee52f97055b1b)

- **作者**: yezhi0312
- **时间**: 2026-12-24T05:01:31Z
- **提交信息**: [Hardware][Ascend] Restore batched single-token decode graphs for MiniCPM-o 4.5 with Ngram (#12881)

Signed-off-by: yezhi0312 <liuyue199903@icloud.com>
Co-authored-by: yezhi0312 <liuyue199903@icloud.com>

### [68f1e18](https://github.com/vllm-project/vllm-omni/commit/68f1e18b54c2fec4f836d4c0e4daba6180d17427)

- **作者**: psv666
- **时间**: 2026-12-24T04:50:32Z
- **提交信息**: [CI/Build] Use a 32K Thinker context for Qwen3-Omni expansion tests across devices (#12925)

Signed-off-by: psv666 <2693925048@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [3708134](https://github.com/vllm-project/vllm-omni/commit/370813470cd3a8ef18db0b273a6d37ce5809dbad)

- **作者**: dengyunyang
- **时间**: 2026-12-24T04:27:48Z
- **提交信息**: [Bugfix][Diffusion] Fix RIFE frame size mismatches at half scale (#12956)

Signed-off-by: dengyunyang <584797741@qq.com>

### [2220e1c](https://github.com/vllm-project/vllm-omni/commit/2220e1cb4a16ba352b44756d2d0e85f3cd362c42)

- **作者**: Haoyang Ping
- **时间**: 2026-12-24T04:19:17Z
- **提交信息**: [Perf][Diffusion] Reuse bias-free spatial padding checks across Wan VAE layers (#12193)

Signed-off-by: Haoyang Ping <pinghaoyang0324@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [1295464](https://github.com/vllm-project/vllm-omni/commit/1295464f4290648c6437261ee38796b04f4b98e8)

- **作者**: NATURE
- **时间**: 2026-12-24T04:04:48Z
- **提交信息**: [Frontend] Default AURA web sessions to Silero VAD and fix the VAD handshake (#12910)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [742ccbe](https://github.com/vllm-project/vllm-omni/commit/742ccbe90e1d94ab3a0f85d68df9dcf627c49a18)

- **作者**: amy-why-3459
- **时间**: 2026-12-24T04:01:20Z
- **提交信息**: [Core] Unify async chunk transport and scheduling on MRv2 (#12823)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [22978fc](https://github.com/vllm-project/vllm-omni/commit/22978fca0e6479906f9c451e94813e62530c495d)

- **作者**: lailoo
- **时间**: 2026-12-24T03:35:38Z
- **提交信息**: [Bugfix] Run diffusion indexed modulation on MPS (#12466)

Signed-off-by: damaozi <1811866786@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [ac8feb0](https://github.com/vllm-project/vllm-omni/commit/ac8feb01ba62cd64b3bbd6d08f068f44fa0d96d6)

- **作者**: dengyunyang
- **时间**: 2026-12-24T03:05:11Z
- **提交信息**: [Doc] Help contributors decide when to request PR review (#12122)

Signed-off-by: dengyunyang <584797741@qq.com>

### [c0545cf](https://github.com/vllm-project/vllm-omni/commit/c0545cfc1df780a0f7f2ccb492025c72553952fc)

- **作者**: Yan Cao
- **时间**: 2026-12-24T02:55:08Z
- **提交信息**: [Bugfix][Helios] Derive the rotary grid from each history component (#11323)

Signed-off-by: yancaocn <yancaochn@163.com>
Signed-off-by: Yan Cao <31481315+yancaocn@users.noreply.github.com>
Signed-off-by: yancaocn <31481315+yancaocn@users.noreply.github.com>
Co-authored-by: yancaocn <yancaochn@163.com>

### [e75b12f](https://github.com/vllm-project/vllm-omni/commit/e75b12fd0d9f076167f95c37cce6ab9ca1c15bdc)

- **作者**: dengyunyang
- **时间**: 2026-12-24T02:19:21Z
- **提交信息**: [Bugfix][CI] Synchronize SeaCache CFG workers before Gloo teardown (#12949)

Signed-off-by: dengyunyang <584797741@qq.com>

### [5a950eb](https://github.com/vllm-project/vllm-omni/commit/5a950eb715b41342f77d4db52864a2a9e5faa641)

- **作者**: Ancuo Loewe
- **时间**: 2026-12-24T02:04:40Z
- **提交信息**: [Misc] Share HunyuanVideo 1.5 T2V and I2V pipeline initialization and forward (#12262)

Signed-off-by: Ancuo Loewe <86362169+bluedinosaur233@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [38e2c1c](https://github.com/vllm-project/vllm-omni/commit/38e2c1ca67b3e9ca87b49713895f7536ac32f7b1)

- **作者**: shijia-10
- **时间**: 2026-12-24T01:41:25Z
- **提交信息**: [Hardware][Ascend] Fuse MAGI-2 Preview mHC with torch_npu operators (#12777)

Signed-off-by: shijia10 <310049366+shijia-10@users.noreply.github.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [0d93536](https://github.com/vllm-project/vllm-omni/commit/0d935363ad60ff161d9ea88fea0b20799d5ecfd0)

- **作者**: DarkMatter
- **时间**: 2026-12-24T01:40:14Z
- **提交信息**: [Bugfix][NPU] Install CPU TorchCodec wheel in NPU images (#12884)

Signed-off-by: DarkMatter9527 <1376576122@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [0987b14](https://github.com/vllm-project/vllm-omni/commit/0987b14623d05ec97d24b939cdec82879dc2b73b)

- **作者**: Dong1017
- **时间**: 2026-12-24T01:10:52Z
- **提交信息**: [Bugfix][Diffusion] Preserve fatal errors through pending prefetch and close (#12795)

Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [7a8355e](https://github.com/vllm-project/vllm-omni/commit/7a8355ebe88afc7e7fa564896dbc052a68ec182b)

- **作者**: Dong1017
- **时间**: 2026-12-24T01:06:03Z
- **提交信息**: [Bugfix][Diffusion] Retire terminal output streams before returning a request error (#12809)

Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [0255d30](https://github.com/vllm-project/vllm-omni/commit/0255d30d912a68bf5249e310281345c4a2d3062f)

- **作者**: lm10-arg
- **时间**: 2026-12-24T00:06:37Z
- **提交信息**: [Bugfix][ROCm] Use reference precision for Qwen-Image-Layered SDPA on MI3xx and test fused QK kernels (#12602)

Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

---
