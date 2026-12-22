# GitHub Stars 合并报告 - 2026-12-21

**合并日期**: 2026-12-22
**监控日期**: 2026-12-21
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


**报告日期**: 2026-12-22
**监控日期**: 2026-12-21
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2350
- **最后更新**: 2026-12-19T00:11:09Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 3
- **主要提交者**: pengya, Zeren Chen, Bin Jia

## AI分析总结

# VeOmni 昨日提交分析

## 1. 主要更新类型

- **功能新增**（2 项）：Cosmos3 动作训练与推理支持、TensorBoard 训练监控
- **Bug 修复**（1 项）：检查点恢复（resume）时的步数计数与重复保存问题

## 2. 关键变更点及与项目方向的关系

- **`[c058cb5]` Cosmos3 action 训练与推理**：横跨 model、data、config、docs 多个模块，是本次最重量级的提交。它将动作（action）模态纳入 VeOmni 的多模态训练体系，直接呼应项目"Scaling Any Modality Model Training"的核心目标，体现 Recipe Zoo 对新模态的扩展能力。
- **`[35bbe8c]` resume 修复**：修正断点续训时步数（step）错误递增、以及 epoch 结束时保存操作重复触发的问题。这类问题会影响训练日志的准确性和检查点管理的可靠性。
- **`[c16d6b0]` TensorBoardTraceCallback**：为 Trainer 增加 TensorBoard 可视化回调，补齐了训练可观测性的基础设施。

## 3. 对项目的影响和潜在意义

- Cosmos3 支持显著扩展了项目的能力边界，使 VeOmni 从"多模态大模型训练"进一步覆盖到**动作/机器人动作模型**训练场景，扩大了潜在用户群体和应用领域。
- resume 修复提升了分布式长训练的**稳定性与可信度**——对需要数天乃至数周训练的大模型场景至关重要，避免了恢复训练后指标异常和存储浪费。
- TensorBoard 支持降低了用户的上手门槛，使训练过程中的 loss、吞吐等指标可直观监控，属于面向开发者体验的重要补强。

## 4. 值得关注的技术点

- Cosmos3 集成涉及 config 与 data 管线的协同设计，展示了 VeOmni 如何以"模型为中心的分布式配方"方式接入新架构，值得关注其模块化扩展模式。
- resume 修复涉及 checkpoint 与 trainer 的状态同步语义：步数计数与 epoch 边界的判定需要精确处理分布式下的事件顺序，这类边界 bug 在多机训练中容易被放大。
- TensorBoardTraceCallback 采用回调（Callback）机制而非侵入式修改 Trainer，保持了框架的可扩展性设计。

## 5. 对项目发展的整体影响

结合 README，VeOmni 的定位是提供可扩展的多模态训练分布式配方库。本次三笔提交形成了良性组合：**新模态能力（Cosmos3）拓展广度，基础设施修复（resume）夯实深度，可观测性（TensorBoard）改善体验**。这表明项目正从核心框架构建阶段，进入"能力扩展 + 工程打磨"并重的成熟期——既在横向吸纳更多模态和模型，也在纵向提升训练可靠性与易用性，逐步兑现"Any Modality"的愿景。

总体而言，这是一批质量均衡的提交，功能与修复兼顾，对项目的长期发展具有积极意义。

## 详细提交记录

### [c058cb5](https://github.com/ByteDance-Seed/VeOmni/commit/c058cb5f2e3aa3512a053cb01e3b58836bf44fb9)

- **作者**: Zeren Chen
- **时间**: 2026-12-21T06:06:02Z
- **提交信息**: [omni, model, data, config, docs] feat: add Cosmos3 action training and inference (#1585)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>

### [35bbe8c](https://github.com/ByteDance-Seed/VeOmni/commit/35bbe8c9f14f341139f6ee8f7ec98490076d2095)

- **作者**: Bin Jia
- **时间**: 2026-12-21T05:09:23Z
- **提交信息**: [ckpt, trainer] fix: avoid spurious step increment and duplicate epoch-end save on resume (#798)

Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>

### [c16d6b0](https://github.com/ByteDance-Seed/VeOmni/commit/c16d6b0e1f66f0b0bd1e61f349f06ae5abe81b4c)

- **作者**: pengya
- **时间**: 2026-12-21T03:02:49Z
- **提交信息**: [logging, trainer] feat: add TensorBoard support via TensorBoardTraceCallback (#195)

Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-22
**监控日期**: 2026-12-21
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3109
- **最后更新**: 2026-12-21T22:53:14Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 2
- **主要提交者**: Bilang ZHANG, LuFengqing

## AI分析总结

## LightX2V 昨日提交分析（第1/1批，共5条）

### 1. 主要更新类型
以**跨平台兼容性扩展**和**性能优化**为主，辅以重构清理与Bug修复。

### 2. 关键变更点与项目方向的关系
- **跨平台支持**（#1836、#1850）：将 HunyuanImage3 中硬编码的 `torch.cuda.*` 替换为设备抽象层，新增 `_RemapCudaDeviceMode` 解决 VAE 初始化时强制 `device="cuda"` 的问题，并在 Intel Arc B60 上验证；同时清理过时的 XPU 测试与基准。这直接呼应 LightX2V 作为轻量视频生成推理框架追求**多硬件生态（CUDA/XPU等）覆盖**的目标。
- **性能优化**（#1848）：优化 MiniMax-H3 多卡推理与 VAE 解码，契合项目"轻量高效"的核心定位。
- **稳定性修复**（#1853）：修复注意力算子在 `torch.compile` 下的 CUDA IPC 兼容问题，提升编译模式可用性。
- **重构清理**（#1854）：删除无用媒体处理与遗留服务工具，降低维护成本。

### 3. 影响与潜在意义
- 扩大了可运行的硬件平台范围（尤其是 Intel 数据中心/消费级GPU），有利于生态推广与用户增长。
- `mean_flow` 路径的启用与单卡/8卡配置新增，为社区提供了更完整的 HunyuanImage3 部署参考，降低使用门槛。
- 清理和性能优化提升了代码质量与推理吞吐，强化框架的生产可用性。

### 4. 值得关注的技术点
- **`TorchFunctionMode` 设备重映射**：以侵入性极小的方式绕过第三方模型源码的 CUDA 硬编码，是兼容移植的优雅范式（作者也标注"请详细review"，存在行为透明度风险）。
- 直接拷贝 HuggingFace 官方源码实现 `mean_flow` 路径，需注意与上游的同步维护成本。
- `torch.compile` 与 CUDA IPC 的交互是编译模式落地多机/共享显存场景的典型坑点。

### 5. 对项目发展的整体影响
这批提交表明 LightX2V 正从"功能可用"走向"平台广覆盖 + 高性能 + 易部署"的成熟阶段：一方面通过设备抽象持续拓宽硬件支持面，另一方面通过多卡优化和配置/脚本补全，支撑 HunyuanImage3、MiniMax 等新模型在真实集群上的落地，巩固其在轻量视频生成推理领域的工程化优势。

## 详细提交记录

### [29ba2b3](https://github.com/ModelTC/LightX2V/commit/29ba2b3bc2ba43d244fa45bff7b3281200394e46)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-21T12:06:34Z
- **提交信息**: refactor: remove unused media and legacy service utilities (#1854)

### [50e4d98](https://github.com/ModelTC/LightX2V/commit/50e4d983626b23c72a4a44aec33b581a26e7a9af)

- **作者**: LuFengqing
- **时间**: 2026-12-21T11:16:18Z
- **提交信息**: Support HunyuanImage3 on more plaftorms (#1836)

The HunyuanImage3 has some `torch.cuda.*` hard-code. This PR aims to
replace the `torch.cuda.*` to enable it working on other platforms.

# Main changes
- Replace the `torch.cuda.*` with `torch_device_module` and `AI_DEVICE`
in some places. These changes should be low risk.
- Enable `mean_flow` path (which is a default config in
[`HunyuanImage-3.0-Instruct-Distil`](https://huggingface.co/tencent/HunyuanImage-3.0-Instruct-Distil/blob/main/config.json#L3))
by directly coping the HunyuanImage3 [source
code](https://huggingface.co/tencent/HunyuanImage-3.0-Instruct-Distil/blob/main/hunyuan_image_3_pipeline.py#L831).
Please help review in detail.
- HunyuanImage3'
[VAE](https://huggingface.co/tencent/HunyuanImage-3.0-Instruct-Distil/blob/main/autoencoder_kl_3d.py#L502)
hard codes a `torch.empty(xx, device="cuda")` and blocking other
platforms when init vae. Add a `class
_RemapCudaDeviceMode(TorchFunctionMode):` to remap the device. Please
help review in detail.

# Verify
Add single card and 8 card `HunyuanImage-3.0-Instruct-Distil`
configs/scripts for `intel_xpu` and verify functionality on Intel Arc
B60 with Pytorch 2.16.

---------

Co-authored-by: zhangbilang <2045966653@qq.com>

### [87ec434](https://github.com/ModelTC/LightX2V/commit/87ec434ecb365e5aa713173d3e7f3f3a3a78c9d5)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-21T10:27:13Z
- **提交信息**: fix(attn): support CUDA IPC with torch.compile (#1853)

### [91ae42b](https://github.com/ModelTC/LightX2V/commit/91ae42bee36414d3de2a47eff30065904c0da7c5)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-21T07:14:13Z
- **提交信息**: chore(xpu): remove obsolete tests and benchmarks (#1850)

### [fe5e0a8](https://github.com/ModelTC/LightX2V/commit/fe5e0a8c790c92ba71706981dca948ebadfc8d81)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-21T07:08:40Z
- **提交信息**: perf(minimax-h3): optimize multi-GPU inference and VAE decoding (#1848)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-22
**监控日期**: 2026-12-21
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35159
- **最后更新**: 2026-12-22T02:02:05Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: Dhruv Nair, Sayak Paul

## AI分析总结

# huggingface/diffusers 昨日提交分析

## 1. 主要更新类型

- **API 重构/弃用**：正式弃用 xformers 相关方法，属于接口清理。
- **功能完善 + Bug 修复**：量化（Quantization）模块围绕 Comfy 工作流的后续增强，包含元数据头、分组卸载修复、回退逻辑与测试补充。

## 2. 关键变更点及与项目方向的关系

- **弃用 xformer 方法**：随着 PyTorch 原生注意力实现（SDPA 等）和更好的内核融合方案普及，xformers 依赖逐渐成为维护负担。此次弃用（含更清晰的弃用提示和专项测试）表明项目在精简可选依赖、收敛核心 API，让 diffusers 的注意力后端更加标准化。
- **Comfy 量化跟进**（#15527）：
  - 引入 `_quantization_metadata` 头，规范量化权重的序列化元数据，有利于与 ComfyUI 生态的权重格式互通。
  - 修复分组卸载（group offload）问题，float 布局下单独添加 bias，覆盖四种量化格式。
  - `scaled_mm` 抛 `ValueError` 时自动回退到反量化矩阵乘法，并在警告中透出原始错误，同时补充 dummy checkpoint 测试与类级别 `@require_accelerator` 装饰器。

这两条线分别对应项目的两个核心方向：**保持核心 API 精简现代** 和 **扩展量化/部署生态兼容性**。

## 3. 对项目的影响和潜在意义

- 弃用 xformers 方法会触发下游用户的迁移成本，但长期减少文档、CI 与兼容性矩阵的负担，提升代码库可维护性。
- Comfy 量化系列改进增强了 diffusers 在**低显存推理与量化部署**场景下的健壮性：回退机制避免因硬件/算子不支持而直接崩溃，元数据头则为跨框架权重交换奠定基础，进一步拉近与 ComfyUI 社区的距离。

## 4. 值得关注的技术点

- **优雅降级模式**：`scaled_mm` 失败时回退到 dequantized matmul，并保留原始错误信息于警告中，是典型的生产级容错设计。
- **弃用测试**：为弃用本身编写测试，确保未来完全移除时有明确信号，体现成熟的 API 生命周期管理。
- **测试基础设施**：`ComfyTesterMixin` 支持四种量化格式、dummy-checkpoint 测试避免下载真实权重、`@require_accelerator` 粒度控制，均提升了量化路径的 CI 覆盖效率。

## 5. 结合 README 项目背景的影响

diffusers 作为 HuggingFace 的开源扩散模型库（Apache 2.0），目标是提供统一、易用的模型加载与推理接口。这两批提交体现了项目在**成熟期的双轨演进**：一方面通过弃用陈旧接口降低历史包袱，保持 API 的现代性与一致性；另一方面持续投入量化与硬件适配（Comfy 集成、分组卸载、算子回退），使库能覆盖从研究原型到资源受限部署的完整链路。这种"清理核心 + 扩展外围"的节奏，有助于巩固 diffusers 在扩散模型基础设施中的标准地位，并吸引更多注重部署效率的社区贡献者。

## 详细提交记录

### [64e6f04](https://github.com/huggingface/diffusers/commit/64e6f041ea6a5927fe0ad9655cdbd189585af8c8)

- **作者**: Sayak Paul
- **时间**: 2026-12-21T14:11:45Z
- **提交信息**: [core] deprecate xformer methods. (#15229)

* deprecate xformer methods.

* add deprecation test

* make the deprecation message even clearer.

### [5655ab6](https://github.com/huggingface/diffusers/commit/5655ab6560b9f085b81375c6d387f8148273f6d3)

- **作者**: Dhruv Nair
- **时间**: 2026-12-21T08:41:52Z
- **提交信息**: [Quantization] Comfy follow-ups: `_quantization_metadata` header, group offload fix, dummy-checkpoint tests (#15527)

* [Quantization] Comfy follow-ups: `_quantization_metadata` header, group offload fix, dummy-checkpoint tests

* [Quantization] Comfy: add bias separately for float layouts, four formats in `ComfyTesterMixin`, class-level `@require_accelerator`

* [Quantization] Comfy: fall back to a dequantized matmul when `scaled_mm` raises `ValueError`

* [Quantization] Comfy: surface the `scaled_mm` error in the fallback warning, add a test

---------

Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-22
**监控日期**: 2026-12-21
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40087
- **最后更新**: 2026-12-22T01:37:18Z

## 提交统计

- **昨日提交总数**: 96
- **提交者数量**: 61
- **主要提交者**: pachi33, Zichao Wen, andyluo7

## AI分析总结

# SGLang 昨日 96 个提交综合分析

## 一、主要更新类型

昨日 96 个提交以**性能优化与 Bug 修复**为主体，辅以功能新增、重构、文档与测试。其中性能优化约 30 项，Bug 修复约 32 项，功能新增约 29 项，其余为重构、CI 与测试更新。性能优化高度集中于投机解码、MoE 算子、CUDA Graph 与算子融合；功能新增则以硬件平台支持和调度策略为主。

## 二、关键变更点与项目方向

- **Diffusion/多模态成为投入重点**：约四分之一提交围绕 diffusion 展开，包括 Ulysses 流水线、FlashInfer cute-dsl FMHA、SM100 MoE kernel、LingBot-Video 内核优化、MiniMax-H3 系列修复与 VDN-H3 参考图服务，表明项目正加速从 LLM 推理扩展到视频与图像生成场景。
- **投机解码多线推进**：DMTP BF16 RoPE 与采样融合、DSpark MLA draft 优化、speculative-token-map 自动生成、DFlash/DFlash2/DSA 的 draft KV 与 CUDA Graph 折叠优化，直接服务于低延迟解码目标。
- **NVIDIA 深度调优持续深化**：FlashInfer 0.7.8 升级、fa4 split-KV、muse-spark 专家重定位、draft sampler 预分配与 page_size=1 表裁剪，巩固旗舰 GPU 上的性能领先。
- **多硬件生态显著扩展**：Intel XPU/Xeon 后端大幅增强（monokernel 绑定、GLM-5.3-Flash 与 DeepSeek-V4.1-Flash 内核、Dynamo 图优化），Ascend NPU 支持 LongCat 2.0 FP8，另有 AMD ROCm、PPU/SAIL、CPU 内核更新。
- **调度器能力升级**：新增优先级调度（dfs-weight/random/routing-key 策略）、GC heap 冻结、chunked prefill 尺寸约束与冷 prefill 分组计数，面向多租户大规模部署。
- **生产特性完善**：function_call 解析容错与数字溢出防护、disaggregation 修复、GenAI 规范 token 用量上报与 prefill 准入等待解释，提升 OpenAI 兼容接口与线上排障能力。

## 三、对项目的影响与潜在意义

**两条安全补丁意义重大**：`#60100` 修复了 `--trust-remote-code` 关闭时多条加载路径仍执行检查点 Python 代码的漏洞；`#60099` 修复了 `--fastapi-root-path` 下 API key 中间件被绕过的问题。二者均含完整漏洞描述与回归测试，显著提升默认安全性，是生产部署的重要利好。**sgl-router 支持无初始 worker 启动**，为弹性扩缩容和 K8s 场景铺路。整体而言，项目正沿三条主线推进：纵深性能压榨、横向生态扩张、生产就绪度提升，其中安全补丁与多模态生成支持是战略意义最强的两项投入。

## 四、值得关注的技术点

1. **FlashInfer 生态整合**：managed autotune store 统一 SM110/SM12x 与 diffusion 的调优持久化，cuda-graph persistence 与 autotune 缓存联动，体现自动调优缓存的系统化管理。
2. **CUDA Graph 进阶技术**：SkippableGraphNodes、verify graph folding、post-capture 批次标志位，代表图捕获与回放的精细化控制。
3. **算子融合**：RMSNorm+MXFP8、all-gather+Norm+Quant 融合，cute_ext GEMM 统一到 FlashInfer，持续减少 kernel launch 与内存往返。
4. **新硬件谨慎落地**：SM100/SM103 Blackwell JIT MXFP4 MoE prefill kernel 走环境变量灰度开关；SAIL PLA 线性注意力 fast path 已推进至 [5/N]，暗示长期架构演进路线。
5. **安全修复范式规范**：漏洞影响面、修复策略、测试方法俱全，可作为该仓库安全提交的模板。
6. **AI 辅助开发成熟度高**：大量提交由 Claude、Copilot、DevIn 等协同完成，反映项目已深度采用 AI 辅助开发流程。

## 五、整体发展评估

结合 README 中"Fast inference for LLMs and multimodal models"的定位，昨日 96 个提交强化了 SGLang 作为**高性能、多硬件、生产级 LLM 与多模态推理框架**的竞争地位。NVIDIA 侧的持续压榨巩固旗舰 GPU 优势，Intel 与 Ascend 的系统性投入降低迁入门槛，安全、调度、可观测性等特性推动项目从研究工具向企业级推理基础设施演进。项目当前处于性能优化与生态扩张并重的高速迭代期。

## 详细提交记录

### [71351b3](https://github.com/sgl-project/sglang/commit/71351b31834c18d7b1cfbade97fe9d976b823b24)

- **作者**: andyluo7
- **时间**: 2026-12-21T23:57:57Z
- **提交信息**: [Fix] [AMD] diffusion: Register ROCm options and warn on FA fallback to SDPA (#59506)

Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [1fac4ff](https://github.com/sgl-project/sglang/commit/1fac4ff373f63166d7443f8015a068e7115007ee)

- **作者**: metamergebot
- **时间**: 2026-12-21T23:57:41Z
- **提交信息**: [Fix] scheduler: keep the post-capture speculative probe's setup prefill within chunked_prefill_size (#60330)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: hanming-lu <hanming-lu@users.noreply.github.com>
Co-authored-by: kevin-mii <kevin-mii@users.noreply.github.com>

### [a9475d1](https://github.com/sgl-project/sglang/commit/a9475d17cb001f4367084d46a6383110a00921b0)

- **作者**: Mick
- **时间**: 2026-12-21T23:53:41Z
- **提交信息**: [Perf] VLM: Take MiniMax-M3 and DeepSeek-V4.1 per-image work off the tokenizer event loop (#55746)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [31b161b](https://github.com/sgl-project/sglang/commit/31b161b170f0818ef68b50dc8b334f69be08d34d)

- **作者**: Kevin Mi
- **时间**: 2026-12-21T23:46:14Z
- **提交信息**: [Fix] scheduler: Count host hits when grouping cold prefill requests (#60054)

### [477bf31](https://github.com/sgl-project/sglang/commit/477bf31ed7c6cc7e7aa72a6f9d9c31b06e9eebc1)

- **作者**: Soda4542
- **时间**: 2026-12-21T23:41:23Z
- **提交信息**: [Fix] [PPU] sgl-kernel: Register missing SAIL KV cache bindings (#58909)

### [86e1251](https://github.com/sgl-project/sglang/commit/86e125171de281ccc49db094a88f092a06d0d68f)

- **作者**: Ma Mingfei
- **时间**: 2026-12-21T23:37:58Z
- **提交信息**: [Fix] test: Add supports_swa to mocked tree_cache in batch_result_processor unit tests (#60218)

### [8e80e53](https://github.com/sgl-project/sglang/commit/8e80e5343527fd8a510de65bad00cec7e515f2b5)

- **作者**: Runkai Tao
- **时间**: 2026-12-21T23:00:42Z
- **提交信息**: [Fix] qwen3.5: resolve Mamba cache strategy before attention defaults (#57450)

### [64ca661](https://github.com/sgl-project/sglang/commit/64ca661832f8556a2713e0002c9fcc08698a1993)

- **作者**: Sugi Venugeethan
- **时间**: 2026-12-21T22:55:05Z
- **提交信息**: [Feat] observability: report token usage on the request span under the current GenAI conventions (#49140)

Signed-off-by: Sugi Venugeethan <email@cognilogue.com>

### [84b7d99](https://github.com/sgl-project/sglang/commit/84b7d99705f2bbd2108db0a59645484fae0e0c14)

- **作者**: Vinsmoke86
- **时间**: 2026-12-21T22:25:11Z
- **提交信息**: [Feat] sail: support PLA recurrent linear attention fast paths [5/N] (#48371)

Signed-off-by: Vinsmoke86 <ywj496888@alibaba-inc.com>
Co-authored-by: yuhe-drinks-soda <panhehe.phh@alibaba-inc.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>

### [9501f01](https://github.com/sgl-project/sglang/commit/9501f018220c2191328745aa691cd7976a573049)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-21T22:00:42Z
- **提交信息**: [Perf] spec: Fuse DMTP BF16 RoPE, T1 sampling and draft preparation (#60312)

Co-authored-by: Yuhao Shen <73156895+Sylvan820@users.noreply.github.com>

### [5631fb5](https://github.com/sgl-project/sglang/commit/5631fb51450baf59ef14978cef77c61b7b3e27c4)

- **作者**: Артем Савкин
- **时间**: 2026-12-21T20:32:59Z
- **提交信息**: [Fix] [NPU] diffusion: Refresh MiniMax-H3 GT (#60174)

Signed-off-by: OrangeRedeng <sae.20@bk.ru>

### [d0cf383](https://github.com/sgl-project/sglang/commit/d0cf3831f4149171c499516f53b4c0cb53a912db)

- **作者**: Radostin Stoyanov
- **时间**: 2026-12-21T18:58:04Z
- **提交信息**: [Fix] multimodal: Copy processor tensors to CPU (#53725)

Signed-off-by: Radostin Stoyanov <rstoyanov@fedoraproject.org>

### [478c502](https://github.com/sgl-project/sglang/commit/478c50258de8646e7797f4b53be4a05d37a93dc7)

- **作者**: metamergebot
- **时间**: 2026-12-21T18:36:00Z
- **提交信息**: [Fix] profiler: Start the by-stage decode window on the same attention-DP step on every rank (#60193)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: charlotte12l <charlotte12l@users.noreply.github.com>

### [070c372](https://github.com/sgl-project/sglang/commit/070c3728eb38576c3423ae82b1894df7d1534612)

- **作者**: metamergebot
- **时间**: 2026-12-21T18:35:36Z
- **提交信息**: [Fix] cuda-graph: Set final-chunk flags on the post-capture prefill replay batch (#60172)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: charlotte12l <charlotte12l@users.noreply.github.com>

### [8845fa8](https://github.com/sgl-project/sglang/commit/8845fa8e55893068ac99ad745cf6fd831cf8fd8e)

- **作者**: Mick
- **时间**: 2026-12-21T18:35:04Z
- **提交信息**: [Doc] cookbook: Add Amazon Ora cookbook (#59857)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [8988490](https://github.com/sgl-project/sglang/commit/89884902ff1fd1040709eb0e4a3472fd773eca2f)

- **作者**: Mick
- **时间**: 2026-12-21T18:34:31Z
- **提交信息**: [Feat] model: Support Amazon-FAR Ora (Real-time Omni Action Model) (#59852)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [41b3bc7](https://github.com/sgl-project/sglang/commit/41b3bc771bd5ac01e437c57721947e59847d268a)

- **作者**: DarkSharpness
- **时间**: 2026-12-21T18:31:54Z
- **提交信息**: [Perf] [NVIDIA] moe: Add SM100/SM103 JIT MXFP4 prefill MoE kernel behind SGLANG_USE_CUDA_MXFP4_PREFILL_MOE (#59662)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [d567be5](https://github.com/sgl-project/sglang/commit/d567be5bf0bb09441b17edc1011e570fe5572703)

- **作者**: ix-48
- **时间**: 2026-12-21T18:23:39Z
- **提交信息**: [Fix] moe: Keep TBO routing rows aligned on padded idle ranks in Qwen3-MoE and MiMo-V2 (#59893)

### [5747b46](https://github.com/sgl-project/sglang/commit/5747b46d90ab1838760b621d1dd2be4d5e1259da)

- **作者**: Mick
- **时间**: 2026-12-21T18:23:30Z
- **提交信息**: [Perf] diffusion: Support non-uniform Ulysses head-group pipelining and SM100 >=4-head grouping (#59781)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [864da97](https://github.com/sgl-project/sglang/commit/864da97180a52632482515ffcb221c480c454196)

- **作者**: Mick
- **时间**: 2026-12-21T18:22:46Z
- **提交信息**: [Perf] diffusion: Optimize LingBot-Video modulation kernel, RoPE caching, and offload prefetch (#60009)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [21bfcfa](https://github.com/sgl-project/sglang/commit/21bfcfa563bcf6dba43124d97bdbeeb0c79f173a)

- **作者**: ix-48
- **时间**: 2026-12-21T17:50:58Z
- **提交信息**: [Fix] moe: Check down_block_shape for Triton FP8 native tail fusion (#59891)

### [578974e](https://github.com/sgl-project/sglang/commit/578974e4cd5cd70513281f8f4f89441e5691874d)

- **作者**: ix-48
- **时间**: 2026-12-21T17:49:15Z
- **提交信息**: [Fix] attention: Preserve full KV head count in Triton DCP prefix extend (#59890)

### [f766a91](https://github.com/sgl-project/sglang/commit/f766a91a4b3b3c9cbcee90add67bd755793c5ea8)

- **作者**: Sam Shleifer
- **时间**: 2026-12-21T17:46:42Z
- **提交信息**: [Feat] scheduler: Expose connected ZMQ sockets on SchedulerIpcChannels (#56066)

Co-authored-by: sshleifer <6045025+sshleifer@users.noreply.github.com>

### [416abe2](https://github.com/sgl-project/sglang/commit/416abe201569d72047414ce0c4ebb4cb064198c5)

- **作者**: Junlin Wu
- **时间**: 2026-12-21T17:12:36Z
- **提交信息**: [Feat] [Ascend] diffusion: :sparkles: Support BreakableNPUGraph on Ascend NPU (#54569)

### [9ed41a9](https://github.com/sgl-project/sglang/commit/9ed41a9605e56c33736c410c3693967162b3defd)

- **作者**: Mick
- **时间**: 2026-12-21T16:55:45Z
- **提交信息**: [Perf] diffusion: Add SM100 FlashInfer cute-dsl FMHA backend and B200 hybrid routing (#59780)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [6d1b99c](https://github.com/sgl-project/sglang/commit/6d1b99c43e8d29d706f802ac08e29464961396b0)

- **作者**: Mick
- **时间**: 2026-12-21T16:51:39Z
- **提交信息**: [Refactor] diffusion: Separate residency planning from application and rollback (#59726)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [3a1bc77](https://github.com/sgl-project/sglang/commit/3a1bc773021bda5ac657678ed56cc7e4ebbeef34)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-21T16:16:56Z
- **提交信息**: [Perf] rust: Upgrade Rust frontend crates to Hugging Face tokenizers 1.0.0 (#59941)

Signed-off-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [e9e031a](https://github.com/sgl-project/sglang/commit/e9e031a2d4ea675cc45de5c9fb390ae14da20853)

- **作者**: Shunkangz
- **时间**: 2026-12-21T15:31:56Z
- **提交信息**: [Refactor] weight_cache: Separate VMM allocation ownership from named tensor IPC (#60003)

### [233e30d](https://github.com/sgl-project/sglang/commit/233e30d6a062fc0e9751686ee437b0ebefd39b36)

- **作者**: Aarne Talman
- **时间**: 2026-12-21T15:12:44Z
- **提交信息**: [Fix] deterministic: Deterministic k-pool top-k for the DSA indexer (#49815)

### [b1319a0](https://github.com/sgl-project/sglang/commit/b1319a0da979726ed863deb8394873dea8a0dca1)

- **作者**: Pan Li
- **时间**: 2026-12-21T14:43:25Z
- **提交信息**: [Perf] diffusion/magi2preview: Pipeline the Ulysses exchange over head groups (#53705)

Signed-off-by: Pan Li <pandalee@ustc.edu>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [0114f45](https://github.com/sgl-project/sglang/commit/0114f451e6335d6fda4b58ed2fac10b19d9641fe)

- **作者**: syang-genai
- **时间**: 2026-12-21T14:43:15Z
- **提交信息**: [Perf] engram: Read host-table rows from the checkpoint with preadv (#54412)

Co-authored-by: xwzheng1020 <xwzheng@ustc.edu.cn>

### [dbb3b7e](https://github.com/sgl-project/sglang/commit/dbb3b7e1f393f3ea32f17090ad93fa171cbe025c)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-21T14:42:40Z
- **提交信息**: [Fix] diffusion/ltx2: Take the guider rescale std over the whole latent under sequence parallelism (#52775)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [8e389b1](https://github.com/sgl-project/sglang/commit/8e389b18008ec5ff83fb31de589223f684dd84da)

- **作者**: Mick
- **时间**: 2026-12-21T14:42:29Z
- **提交信息**: [Perf] diffusion: Batch Cosmos3 text CFG across unequal prompt lengths (#60005)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [ad1c22d](https://github.com/sgl-project/sglang/commit/ad1c22dcfcc6ae41c550186cfef021574e2e2c94)

- **作者**: yz-wqf
- **时间**: 2026-12-21T13:45:19Z
- **提交信息**: [Feat] spec: Generate a --speculative-token-map list from a profiling run (#56395)

Co-authored-by: Claude Opus 5 <noreply@anthropic.com>

### [21a0050](https://github.com/sgl-project/sglang/commit/21a0050bd8227b5a9421c052069563f2742c7bf1)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-21T13:05:53Z
- **提交信息**: [Perf] pd-decode: Skip unused vision tower and VLM cache reservation on pure PD decode (#59333)

Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5 <noreply@anthropic.com>

### [d3297a1](https://github.com/sgl-project/sglang/commit/d3297a1dd9c09113fd375fa37e889dc904e74d0d)

- **作者**: Amin Qassoud
- **时间**: 2026-12-21T12:59:57Z
- **提交信息**: [Perf] Scheduler: Retire out-of-window SWA rows when a prefill completes (#52714)

Co-authored-by: Amin Qassoud <aqassoud@fb.com>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [2e5040a](https://github.com/sgl-project/sglang/commit/2e5040ad19270eeb5e1f873c81a4ebcc37c11a16)

- **作者**: Cheng Xin
- **时间**: 2026-12-21T12:46:03Z
- **提交信息**: [Fix] [NPU] diffusion: Refresh MiniMax-H3 Ascend consistency GT for srt Qwen3-VL encoder (#60195)

### [c070e12](https://github.com/sgl-project/sglang/commit/c070e1276fecf31228eee57b3a059e61de252c58)

- **作者**: Rabinovich
- **时间**: 2026-12-21T12:37:06Z
- **提交信息**: [Feat] [SAIL] moe: Fuse SiLU-and-mul with per-token RNE INT8 quantization (#56951)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [3cee4aa](https://github.com/sgl-project/sglang/commit/3cee4aad0ce1522cd759dbc924cb118664e0e30b)

- **作者**: Shijin Zhang
- **时间**: 2026-12-21T12:04:21Z
- **提交信息**: [Fix] multimodal: Pin HTTPS media targets through HTTP CONNECT proxies (#57698)

Signed-off-by: Shijin Zhang <75300765+Dovis01@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [253cd72](https://github.com/sgl-project/sglang/commit/253cd723c95a1e15beae5e88b85085e4c90cef21)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-21T12:02:25Z
- **提交信息**: [Perf] mistral-large-4: DSpark MLA draft optimizations, fused QKV/RoPE/pad, draft KV ring, and static verify epilogue (#58071)

Signed-off-by: vincentzed <207368749+vincentzed@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [1fea1ec](https://github.com/sgl-project/sglang/commit/1fea1ec933b56b1e2fe91f930b309f893dd641b6)

- **作者**: ybyang
- **时间**: 2026-12-21T10:47:06Z
- **提交信息**: [Feat] deepseek: Accept the DeepSeek API spelling of chat prefix completion (#59665)

Co-authored-by: Phạm Phú Lợi <127595669+phphlio1@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [ce02f5d](https://github.com/sgl-project/sglang/commit/ce02f5d0b64dac5766847a537df5bef2680aeedf)

- **作者**: pllimax
- **时间**: 2026-12-21T08:53:03Z
- **提交信息**: [Test] [NPU] dspark: Set device capability for CI Engine import (#60102)

### [d4a7785](https://github.com/sgl-project/sglang/commit/d4a7785f43f0c85293c0063c99f529fc841671ec)

- **作者**: Vincent Gao
- **时间**: 2026-12-21T08:23:45Z
- **提交信息**: [Feat] sgl-router: Allow startup without initial workers (#59065)

Signed-off-by: Vincent Gao <vincentbo@linux.alibaba.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5 <noreply@anthropic.com>

### [7fe47be](https://github.com/sgl-project/sglang/commit/7fe47be9b27e8e512ffcd3e6ee1aaa87c49709ae)

- **作者**: ashwini rathi
- **时间**: 2026-12-21T08:21:29Z
- **提交信息**: [Fix] [Intel] gdn: Pass 2D a/b to XpuGDNKernel in tree-verify test (#60075)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [403e98e](https://github.com/sgl-project/sglang/commit/403e98e8dcfa06c42c6f0d72a0f90e2143a7d318)

- **作者**: Lianmin Zheng
- **时间**: 2026-12-21T07:35:07Z
- **提交信息**: [Fix] security/model_loader: Honor --trust-remote-code on the Transformers fallback, processor fallback and ModelOpt paths (#60100)

With --trust-remote-code off, several loader paths still imported Python
from the checkpoint: get_class_from_dynamic_module never checks trust, and
some Transformers calls passed trust_remote_code=True unconditionally. A
malicious checkpoint could run code as the server at startup.

- Unsupported-architecture fallback (resolve_transformers_arch): import the
  auto_map modules only when trust_remote_code is set; otherwise raise the
  Transformers remote-code error when auto_map.AutoModel is the only source
  of the model class.
- Transformers backend: the attention-backend probe returns no class when
  trust is off, and AutoModel.from_config gets the configured flag instead
  of True.
- Processor fallback (_build_processor_manually): check trust before
  importing auto_map.AutoProcessor. A built-in processor_class sends
  AutoProcessor past its own check, and its failure is what reaches this
  fallback.
- ModelOpt base-model load: pass the configured flag to AutoConfig,
  get_config and AutoModelForCausalLM instead of True.
- ModelConfig keeps trust_remote_code.
- Tests: each path against a checkpoint whose module writes a marker on
  import; the marker must be absent after the refused load.

Co-authored-by: Sidharth Verma <14120760+sidhartv@users.noreply.github.com>

### [5efd80e](https://github.com/sgl-project/sglang/commit/5efd80e95cafe5b1dc36f8d6af35244ab4e64a44)

- **作者**: Lianmin Zheng
- **时间**: 2026-12-21T07:35:03Z
- **提交信息**: [Fix] security/auth: Check API keys against the route path under --fastapi-root-path (#60099)

Uvicorn puts --fastapi-root-path in front of every request path, and the
key middleware matched its probe allowlist by prefix against that raw path.
A root path starting with health, liveness, ready or metrics therefore
skipped both the API key and the admin key on every route, admin-only routes
included. Any other root path made the probes themselves require a key.

- Match the probe allowlist on the route path (root path removed, as
  Starlette's router sees it), and exactly: /health, /health_generate,
  /liveness, /ready, /metrics and the /metrics/ subtree.
- Resolve the route's auth level from the same route path, so a route of a
  router included under a prefix keeps its level under a root path.
- Rust server: the same exact probe match, so auth_decisions.json still
  holds for both.
- Tests: probe look-alikes at the decision level and in the shared fixture,
  and middleware tests under a root path.

### [05be8e4](https://github.com/sgl-project/sglang/commit/05be8e4ea85757c07052b2aa77a981085b65e3d6)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-21T07:27:57Z
- **提交信息**: [Doc] cookbook: Restore the Muse Spark Open GB300 Dynamo+SGLang AgentX lanes measured by InferenceX #5605 (#60066)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [9900208](https://github.com/sgl-project/sglang/commit/9900208af4623613237e4b3f3d0ffe11366a6ad0)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-21T07:10:23Z
- **提交信息**: [CI] docker: Drop redundant CUDA suffixes from nightly and stable image tags (#60045)

### [c79be6b](https://github.com/sgl-project/sglang/commit/c79be6b693dcd3464c5d96da736b88494820bc7d)

- **作者**: WenhaoZhang
- **时间**: 2026-12-21T06:58:12Z
- **提交信息**: [Feat] diffusion: Serve VDN-H3 Ref2VA-like image references (#57138)

### [25f6c62](https://github.com/sgl-project/sglang/commit/25f6c62e69ba5109f08c843395c06892e690e271)

- **作者**: Mick
- **时间**: 2026-12-21T06:26:58Z
- **提交信息**: [Fix] test: Fix MiniMax-H3 step contract test and route diffusion unit tests to diffusion CI stages (#60027)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1ba8d29](https://github.com/sgl-project/sglang/commit/1ba8d2902bd9398c0606ed414bb6addc954b787e)

- **作者**: Mick
- **时间**: 2026-12-21T06:10:38Z
- **提交信息**: [Perf] multimodal: split a deferred long Qwen3-VL video on a single GPU (#57319)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [191af04](https://github.com/sgl-project/sglang/commit/191af0448baec422657a568e21c0b2d8c3596cc9)

- **作者**: Qfwfq
- **时间**: 2026-12-21T06:09:09Z
- **提交信息**: [Feat] tracing: Explain per-request prefill admission waits (#50539)

### [00fe106](https://github.com/sgl-project/sglang/commit/00fe106223acc16179a255d9a04ef9911825d8b2)

- **作者**: Mick
- **时间**: 2026-12-21T06:08:07Z
- **提交信息**: [Fix] diffusion: Harden MiniMax-H3 online AdaLN gather buffer, signature, and indexed shards (#59977)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [3db9937](https://github.com/sgl-project/sglang/commit/3db9937fd6073f81bcc46650a497681c9c7263c8)

- **作者**: Mick
- **时间**: 2026-12-21T06:07:35Z
- **提交信息**: [Fix] diffusion: Keep permanent resident layers eligible for FP8 dequant cache (#60006)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b143466](https://github.com/sgl-project/sglang/commit/b1434666c4ba4edc462b9db894f402888a9db122)

- **作者**: klin
- **时间**: 2026-12-21T05:59:20Z
- **提交信息**: [Fix] diffusion: Skip fused q/k/v packing for FSDP-sharded weights (#50704)

Signed-off-by: Lin, KuanTing <Kuanting.Lin@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: R0CKSTAR <yeahdongcn@gmail.com>

### [ef91135](https://github.com/sgl-project/sglang/commit/ef911359e0c3ce6ff7826cc5d6f5bd5e25b789ef)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-21T05:53:30Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches with Vera Rubin NVL72 and 7 open InferenceX PRs (#60020)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [eaf39e0](https://github.com/sgl-project/sglang/commit/eaf39e07984afcac70706ab8f0f9c7efd1d1fa77)

- **作者**: Xinguo Zhu
- **时间**: 2026-12-21T05:10:21Z
- **提交信息**: [Feat] [CPU] DeepSeek-V4.1-Flash: [2/N] Add interleaved apply_rotary_emb_cpu kernel (#57213)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [326c444](https://github.com/sgl-project/sglang/commit/326c44467ed7f040b1167f95ee1c71e5aa0ea24d)

- **作者**: Ma Mingfei
- **时间**: 2026-12-21T04:53:26Z
- **提交信息**: [Perf] [CPU] cpu-kernels: Add MXFP4 W4A8 INT8 fast path and optimize CPU MoE/GEMM kernels (#57155)

### [dec4c79](https://github.com/sgl-project/sglang/commit/dec4c790cec6ad0167a0a9e0a40d8b87b662bdb1)

- **作者**: chuyeh
- **时间**: 2026-12-21T04:48:22Z
- **提交信息**: [Perf] [AMD] qsa: Share compressed-key reads across the four verify rows of a request on gfx950 (#48625)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [17ecad0](https://github.com/sgl-project/sglang/commit/17ecad0080cd4b3042971597233edec2fbe186c8)

- **作者**: Ma Mingfei
- **时间**: 2026-12-21T04:32:03Z
- **提交信息**: [Fix] mem_cache: Fix AttributeError on post_capture_kv_active in _mamba_sized_after_capture (#59987)

merge to unblock CI

### [ec3f5b3](https://github.com/sgl-project/sglang/commit/ec3f5b307922a24ee7208314aa126e8c93e5566c)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-21T04:30:06Z
- **提交信息**: [Fix] test: Set post_capture_kv_active in the KV budget hint test after #59961 (#60019)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [8dd7b1e](https://github.com/sgl-project/sglang/commit/8dd7b1e9dedee6c272712fcf753693d7bb278a31)

- **作者**: pachi33
- **时间**: 2026-12-21T04:01:00Z
- **提交信息**: [Fix] [NPU] disaggregation: Recompute Ascend split KV after decode retraction (#57150)

Co-authored-by: yaobao <yaobao@yaobaodeMacBook-Pro.local>

### [14d8ce2](https://github.com/sgl-project/sglang/commit/14d8ce2fcae24294f94b80944e245b90a744fb60)

- **作者**: Lee Nau
- **时间**: 2026-12-21T03:18:09Z
- **提交信息**: [Chore] deps: Bump FlashInfer to 0.7.8 (#58892)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [75c3dda](https://github.com/sgl-project/sglang/commit/75c3dda9d69636e3060fe7d98f8c9bb09c80a822)

- **作者**: Weiliang Liu
- **时间**: 2026-12-21T03:10:24Z
- **提交信息**: [Perf] dspark: Reduce decode host CPU overhead and inter-graph GPU bubbles (#56519)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [45dd3c1](https://github.com/sgl-project/sglang/commit/45dd3c12236306ff0c677bee5b918d0cb516b05a)

- **作者**: nvsamlu
- **时间**: 2026-12-21T03:08:50Z
- **提交信息**: [Fix] mimo: Load the MTP head's block-quantized fused QKV under attention DP (#58621)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [4d9c044](https://github.com/sgl-project/sglang/commit/4d9c044e1732736d260de76de26249ee4bd07b54)

- **作者**: YAMY
- **时间**: 2026-12-21T03:08:22Z
- **提交信息**: [Perf] scheduler: Freeze the GC heap every N batches on a busy scheduler (default off) (#51988)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [93d8c64](https://github.com/sgl-project/sglang/commit/93d8c64e98a47269c4eb48bf6cc878cda7a9b58c)

- **作者**: shyeh25
- **时间**: 2026-12-21T03:07:02Z
- **提交信息**: [Perf] DFlash: compute the draft KV ring's block locs inside the draft-block prepare (#58248)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [4cce9c9](https://github.com/sgl-project/sglang/commit/4cce9c9e38d1ee374a86b55a56173d1ab2bf287b)

- **作者**: Zichao Wen
- **时间**: 2026-12-21T03:04:12Z
- **提交信息**: [Perf] [NVIDIA] fa4: Bound varlen split-KV combine by max query length (#53808)

### [336f23f](https://github.com/sgl-project/sglang/commit/336f23fab05cd6a169f7ddd27a5df096ff8cebe0)

- **作者**: shyeh25
- **时间**: 2026-12-21T03:03:57Z
- **提交信息**: [Feat] [NVIDIA] muse-spark: Expert relocation and a BF16 TRT-LLM expert window for out-of-tree kernels (#58270)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [394a160](https://github.com/sgl-project/sglang/commit/394a1605a0a0d533abf63482ffd2aff10052b951)

- **作者**: nvjullin
- **时间**: 2026-12-21T03:03:23Z
- **提交信息**: [Perf] dsa: Drop the page_size=1 table from speculative decoding CUDA graphs (#56652)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [43c2eb0](https://github.com/sgl-project/sglang/commit/43c2eb04620813211351c16fcf7b4259b1386ed9)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-21T03:02:25Z
- **提交信息**: [Feat] scheduler: Support priority scheduling with the dfs-weight, random and routing-key policies (#54310)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [2795198](https://github.com/sgl-project/sglang/commit/2795198f9af80e111a0ad5a24430cda129677272)

- **作者**: Wookje Han
- **时间**: 2026-12-21T03:01:35Z
- **提交信息**: [Refactor] [NVIDIA] bf16-gemm: Run the cute_ext GEMM from FlashInfer (#51931)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [8d62d82](https://github.com/sgl-project/sglang/commit/8d62d82768a077f1958123da9ad4772e44cefa7f)

- **作者**: Wookje Han
- **时间**: 2026-12-21T03:00:45Z
- **提交信息**: [Perf] [NVIDIA] muse-spark-open: Fuse all-gather + Norm + Quant (#47517)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [529e09e](https://github.com/sgl-project/sglang/commit/529e09e81b6903134dd9031f2fdf33a83f07befd)

- **作者**: Labor
- **时间**: 2026-12-21T02:59:48Z
- **提交信息**: [Fix] openai: Match DeepSeek V3.2 tool results to calls by ID (#58777)

Signed-off-by: labor <3110379921@qq.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [9456599](https://github.com/sgl-project/sglang/commit/945659928d3028bad3c2986684ab425e9ba4b522)

- **作者**: Lee Nau
- **时间**: 2026-12-21T02:59:14Z
- **提交信息**: [Feat] flashinfer-autotune: Use the managed autotune store on SM110 and SM12x (#58848)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [95585d8](https://github.com/sgl-project/sglang/commit/95585d826cb7a11d8f20fd33564a3dadd66d0cc9)

- **作者**: Lee Nau
- **时间**: 2026-12-21T02:55:51Z
- **提交信息**: [Feat] diffusion/flux3: Keep PrimsTS autotune results in FlashInfer's managed store (#58856)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [607180c](https://github.com/sgl-project/sglang/commit/607180c444d95c3bee43666e36189bef2a200fad)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-21T02:55:15Z
- **提交信息**: [Feat] nemotron_parse: Support DFlash2 speculative decoding (#58852)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [f649a13](https://github.com/sgl-project/sglang/commit/f649a13d12ef25b6216e16dcce63244322bd12c9)

- **作者**: Chen
- **时间**: 2026-12-21T02:54:35Z
- **提交信息**: [Fix] function_call: Keep later DeepSeek DSML calls when one invoke fails to parse (#59011)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [115ffa9](https://github.com/sgl-project/sglang/commit/115ffa90700d53d860d68cfd9cfa619bc833889e)

- **作者**: Chen
- **时间**: 2026-12-21T02:53:02Z
- **提交信息**: [Fix] function_call: Reject overflowing numbers in DeepSeek DSML arguments (#59012)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [4711206](https://github.com/sgl-project/sglang/commit/4711206d6e52348b2deb4b621da295b4aa742db0)

- **作者**: Lee Nau
- **时间**: 2026-12-21T02:52:12Z
- **提交信息**: [Feat] cuda-graph: Decline persistence SAVE when FlashInfer autotune cache reuse is off (#59126)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [e755585](https://github.com/sgl-project/sglang/commit/e755585db6e20c852d3263e6f372395413180ef1)

- **作者**: Weiliang Liu
- **时间**: 2026-12-21T02:50:26Z
- **提交信息**: [Perf] dspark: Fuse RMSNorm+MXFP8 quantization and zero-copy commit-KV projection (#54707)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [3eb6171](https://github.com/sgl-project/sglang/commit/3eb617121a99cbf1bc50f18e60f215a383f89637)

- **作者**: Weiliang Liu
- **时间**: 2026-12-21T02:48:47Z
- **提交信息**: [Feat] unified_cache: Support Full+SWA MHA pools and post-capture VMM backing in MooncakeDirectLinker (#58933)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>

### [d9e94ea](https://github.com/sgl-project/sglang/commit/d9e94eac1fb17dfe82faccf63d148cc8431951c3)

- **作者**: Lee Nau
- **时间**: 2026-12-21T02:47:29Z
- **提交信息**: [Test] ci: Test the FlashInfer stable-source setup in CI Scripts Test (#59177)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [90a8536](https://github.com/sgl-project/sglang/commit/90a8536d0cf549ae34d0b2f7433ba0a9721a74de)

- **作者**: Weiliang Liu
- **时间**: 2026-12-21T02:45:44Z
- **提交信息**: [Perf] cuda_graph: Add SkippableGraphNodes and preallocated DraftSamplerBuffers for verify graph folding (#59329)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Tri Dao <daominhtri0503@gmail.com>

### [9aa213f](https://github.com/sgl-project/sglang/commit/9aa213f253d3f42eff25e8ec9580fda03e8fe3a1)

- **作者**: Mick
- **时间**: 2026-12-21T02:11:54Z
- **提交信息**: [Fix] disaggregation: Validate encoder results against a shared MessagePack schema (#59791)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [aeadd1b](https://github.com/sgl-project/sglang/commit/aeadd1b3711d03667f9fab85f0e9c76de736eeba)

- **作者**: Mick
- **时间**: 2026-12-21T02:10:15Z
- **提交信息**: [Fix] diffusion: Guard split-projection and 4-bit Ideogram live weight updates (#59752)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5 <noreply@anthropic.com>

### [a231680](https://github.com/sgl-project/sglang/commit/a231680c8060ff1b1213f016f51fd6531a448bab)

- **作者**: team-ai-agent
- **时间**: 2026-12-21T01:29:02Z
- **提交信息**: [Feat] [CPU] Enable: Step-3.5-Flash and Step-3.7-Flash on xeon (#56379)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Xinguo Zhu <xinguo.zhu@intel.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [9406331](https://github.com/sgl-project/sglang/commit/94063318dc41fdd8ee6762033dedebcdabacea67)

- **作者**: Ma Mingfei
- **时间**: 2026-12-21T01:24:33Z
- **提交信息**: [Feat] [Intel] GLM-5.3-Flash: [2/N] Support sigmoid activation in fused_rmsnorm_gated_cpu (#54917)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [f9398b2](https://github.com/sgl-project/sglang/commit/f9398b2f7699ce8d27d24fda8458a40b79cac2b7)

- **作者**: Cao E
- **时间**: 2026-12-21T01:17:31Z
- **提交信息**: [Feat] [CPU] graph: Allow skipping Dynamo guard evaluation on graph replay (#52524)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [b11f912](https://github.com/sgl-project/sglang/commit/b11f9127d200aca760c35918b29d55bd8ea56983)

- **作者**: Xinguo Zhu
- **时间**: 2026-12-21T01:13:16Z
- **提交信息**: [Feat] [CPU] DeepSeek-V4.1-Flash: [1/N] Add fused_sqrtsoftplus_topk_cpu kernel (#57200)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [889dc0f](https://github.com/sgl-project/sglang/commit/889dc0f4a40a95680973ec82df3cab4560687c67)

- **作者**: yuchengliu1
- **时间**: 2026-12-21T01:10:40Z
- **提交信息**: [Feat] [Intel] glm4: Enable GLM4-series CPU inference (#48578)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [7b8c4a1](https://github.com/sgl-project/sglang/commit/7b8c4a1629ff0fc42957f0b4cd5e4685ad39765d)

- **作者**: vikram singh shekhawat
- **时间**: 2026-12-21T01:07:22Z
- **提交信息**: [Fix] unlimited_ocr: handle batched image requests with different crop counts (#57203)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [b37b0bf](https://github.com/sgl-project/sglang/commit/b37b0bfb1c3b0f16507d77ae4173dc7a92019ac3)

- **作者**: Wang, Yuchen
- **时间**: 2026-12-21T01:06:41Z
- **提交信息**: [Feat] [Intel] monokernel: --enable-xpu-monokernel, the Intel XPU backend of the monokernel binding (#49165)

Signed-off-by: Wang, Yuchen <yuchen.wang@intel.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [15ffabb](https://github.com/sgl-project/sglang/commit/15ffabb2125f2de4a3a1724ebc94d7b84f31036f)

- **作者**: hanwlax
- **时间**: 2026-12-21T00:59:49Z
- **提交信息**: [Feat] [NPU] longcat: Support LongCat 2.0 FP8 on Ascend 950 (#58684)

### [62ecbcc](https://github.com/sgl-project/sglang/commit/62ecbccc1d65d74dbabac284052a05bcee4ea235)

- **作者**: Meng, Hengyu
- **时间**: 2026-12-21T00:56:24Z
- **提交信息**: [Feat] xpu: Consolidate simple XPU enablements (#58110)

Co-authored-by: Ranjan Debnath <ranjan.debnath@intel.com>
Co-authored-by: Xiang, Karen <karen.xiang@intel.com>
Co-authored-by: KP, Jeeja <jeeja.kp@intel.com>
Co-authored-by: Amrutha M <amrutha.m@intel.com>
Co-authored-by: Shekhawat, Vikram Singh <vikram.singh.shekhawat@intel.com>
Co-authored-by: Adithya Arvind <adithya.arvind@intel.com>
Co-authored-by: P V R K Jyothendra Varma <polisetty.v.r.k.jyothendra.varma@intel.com>
Co-authored-by: Han Yan <yan.han@intel.com>
Co-authored-by: Siju Samuel <siju.samuel@intel.com>
Co-authored-by: jagdish <jagdish.singh.samant@intel.com>
Co-authored-by: Thomdapu, Srujan Teja <srujan.teja.thomdapu@intel.com>
Co-authored-by: 源文雨 <41315874+fumiama@users.noreply.github.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [b11844b](https://github.com/sgl-project/sglang/commit/b11844bfa524b8a5e0683b88a4f1ab9f41ba9aaa)

- **作者**: Yuwei An
- **时间**: 2026-12-21T00:54:50Z
- **提交信息**: [Feat] server_args: Scope auto KV sizing parallelism allowlist per model (#59976)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-22
**监控日期**: 2026-12-21
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1321
- **最后更新**: 2026-12-21T12:52:33Z

## 提交统计

- **昨日提交总数**: 17
- **提交者数量**: 4
- **主要提交者**: Butterfingrz, DefTruth, github-actions[bot]

## AI分析总结

## cache-dit 昨日提交分析（1/1 批，共 17 个提交）

### 1. 主要更新类型
- **Bug修复**为主：缓存模块（cache v2/SeaCache）、CUDA内核、CFG并行、量化路径的健壮性修复占多数
- **功能新增**：FP6/W6A6量化、CUTLASS FP8/NVFP4权重量化、CFG双向并行、SVDQ-FP8融合MLP
- **性能优化**：FP8反量化寄存器优化、SVDQ融合kernel减少延迟
- **文档与测试**：运行时架构图、精度参考、模型集成RFC、CI回归测试加固

### 2. 关键变更点及与项目方向的关系
- **缓存v2成熟化**是核心主线：修复auto探测的张量泄漏/设备迁移、CFG分支标注对齐、SeaCache AB步索引、零收益栈拒绝等，推动"Cache"这一README核心能力走向生产可靠。
- **量化能力扩展**：新增FP6、CUTLASS FP8/NVFP4原生权重量化及SVDQ-FP8融合epilogue，直接对应README中"Quantization"方向，并在sm120（Blackwell）上有针对性优化。
- **并行方向突破**：CFG（classifier-free guidance）双向正交并行#1513是大型feature，配合分支本地缓存语义保持，扩展了"Parallelism"能力。
- **CPU Offload加固**：auto探测在offload hook下的real/fake路径切换、H3 lm_head修复，强化"CPU Offload"可靠性。

### 3. 对项目的影响和潜在意义
- 缓存v2契约不断收紧（fail-closed、guards、回归矩阵），表明项目正从功能验证转向**稳定性与可回归性**阶段，为v2默认化铺路。
- 量化与内核层的大量精度/对齐修复（8B读取溢出、寄存器压力）降低了特定硬件上的崩溃与性能回退风险。
- 测试与CI覆盖显著增强（CPU-only路径、8个calibrator的v1/v2对齐测试），有利于社区贡献者安全迭代。

### 4. 值得关注的技术点
- `load_fp8_pack` 16B→8B对齐读取修复 + `#pragma unroll 1`将fused_qkv_dequant寄存器从70降至48（sm_120a），是典型的UB修复+性能权衡案例。
- CFG并行需在TP/Ulysses分组下保持分支本地缓存语义与掩码dtype兼容，设计复杂度高。
- auto探测用identity token替代强引用解决显存驻留问题，思路巧妙。
- SeaCache AB系数从scheduler步索引解析并加fallback，暴露了与Diffusers调度器版本兼容的深层耦合。

### 5. 对项目发展的整体影响
结合README——一个集Cache、Parallelism、Quantization、CPU Offload于一体的PyTorch原生DiT推理引擎——这批提交显示出三条清晰发展线：**缓存v2走向生产就绪**（契约收紧+测试矩阵补全）、**量化栈向新硬件与新格式扩张**（FP6/NVFP4/FP8 CUTLASS）、**并行能力从TP/Ulysses扩展到语义级CFG并行**。整体上项目正处于从"能力堆叠"到"多维能力交叉组合（auto×v2×quant×offload）验证"的关键过渡期，矩阵化文档的出现即是标志，这将显著提升引擎在真实推理场景中的可信度与可用性。

## 详细提交记录

### [9448a05](https://github.com/vipshop/cache-dit/commit/9448a05beb4e5e13b377473bd6a270401243c471)

- **作者**: DefTruth
- **时间**: 2026-12-21T15:15:59Z
- **提交信息**: fix(cache): reject zero-savings stacks and harden auto failure handling (#1585)

* fix(cache): reject zero-savings stacks and harden auto failure handling

* test(cache): leave a skippable block in SeaCache v2 lazy probe test

### [0fdebfb](https://github.com/vipshop/cache-dit/commit/0fdebfbfdfcb902f9c7ab2b52e501ccff8a57362)

- **作者**: Butterfingrz
- **时间**: 2026-12-21T15:04:13Z
- **提交信息**: fix(kernels): fix 16B load_fp8_pack overflow and prevent dequant loop unroll (#1579)

* fix(kernels): fix 16B load_fp8_pack overflow and prevent dequant loop unroll

Replace the 16B uint4 read in load_fp8_pack with an alignof(uint2) 8B uint2 load guarded by static_assert(sizeof(uint2) == kPackSize), matching store_fp8_pack and preserving the 4/2/1-byte fallbacks. Add #pragma unroll 1 on dequantize_row_groups to prevent nvcc 3x auto-unrolling after UB removal, preserving 36-40 registers on standalone FP8 dequant kernels and cutting fused_qkv_dequant_kernel register usage from 70 to 48 on sm_120a.

Signed-off-by: 13524387014@163.com

* test(kernels): cover 16B-aligned 8B tail and input alignments in FP8 dequant

Add regression tests covering 16B-aligned tail packs with fewer than 16 bytes remaining across per_token, qkv_permute, o_permute, and fused_qkv FP8 dequant kernels, plus explicit input pointer alignment checks (offsets 1, 2, 4, 8).

Signed-off-by: 13524387014@163.com

---------

Signed-off-by: 13524387014@163.com
Co-authored-by: Butterfingrz <13524387014>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>

### [f679443](https://github.com/vipshop/cache-dit/commit/f6794432871a0e4d1c2931c8607d5e92365a1de7)

- **作者**: DefTruth
- **时间**: 2026-12-21T14:22:52Z
- **提交信息**: fix(cache): P-Image-OSS rename, auto probe offload fixes, and v2 calibrator/SeaCache matrix (#1583)

* fix(cache): support P-Image-OSS canonical classes and legacy aliases

- Register PImageOSS alongside PH3Image on the MiniMax-H3 adapter and verified modular-pipeline list, and add the registry requires_real_probe metadata hook used by auto probes.
- Switch the CLI to PImageOSSModularPipeline with a PH3Image fallback, default to PrunaAI/P-Image-OSS, and keep the old repo path matchable through ModelSpec aliases.
- Register the VAE-P planner under AutoencoderKLPImageOSS and AutoencoderKLPH3Image, with canonical imports and legacy fallbacks; rename docs and skill references and update tests.

* fix(cache): make auto probes tensor-light and Qwen21 real-probe aware

- Replace probe tensor strong references with per-probe identity tokens so real probes release block outputs as the forward drops them.
- Restore CpuOffload-hooked transformers to CPU after a real probe, and validate device_map placement-only hooks stay on the fake path.
- Declare requires_real_probe in the adapter registry for Qwen-Image 2.1 so single-GPU auto probes use real tensors without probe_fake=false, and improve the fake-probe failure hint.
- Update docs and regression tests for the new probe behavior.

* fix(cache): label v2 CFG branches after the step advance

Read cursor.cfg_branch after mark_step_begin() so the skip-signature bucket matches the branch the pass actually executes in. Label-only change; cache decisions are unchanged.

* fix(cache): align SeaCache AB step index and cover calibrators under v2

- Resolve SeaCache AB coefficients from the scheduler step_index/begin_index with an accumulated-step fallback for bare sigmas holders, and validate non-integer indices.
- Add v1/v2 multi-anchor parity, calibrated-vs-plain difference, encoder/hidden-state, mc=0, forced/auxiliary, compile and SeaCache composition tests for all eight calibrators.
- Document the 2026-12-21 calibrator/SeaCache and probe-memory matrices and limits.

### [bce0606](https://github.com/vipshop/cache-dit/commit/bce0606b4cc0c1cc0b4a22b7af5a28107e4a8af9)

- **作者**: DefTruth
- **时间**: 2026-12-21T12:16:38Z
- **提交信息**: fix(cache): harden auto v2 probes and H3 lm_head; document v2 matrix (#1581)

* fix(cache): harden auto v2 probes and H3 lm_head; document v2 matrix

- Replace H3/Qwen3-VL lm_head with nn.Identity so top-level text encoder forwards stay callable; share the hook with Pika H3 Flex.
- Force real-tensor auto probes under layerwise/accelerator offload hooks and AdaLN plan caching; keep placement-only hooks on the fake path.
- Add deferred auto baselines for missing registered families, fail-closed guards and probe fallback tests.
- Document the 2026-12-21 v2 x quantization/offload and auto x v2 real-GPU matrices.

* test(cache): skip accelerate hook tests when accelerate is unavailable

### [08513f1](https://github.com/vipshop/cache-dit/commit/08513f1d32e5fe9bae00ee349043a703bd5d039f)

- **作者**: DefTruth
- **时间**: 2026-12-21T11:55:58Z
- **提交信息**: ci: add CPU-only default parallel path tests (#1578)

### [2311810](https://github.com/vipshop/cache-dit/commit/2311810c2cadfb7dd726f06bf07a1c68e0c3178d)

- **作者**: DefTruth
- **时间**: 2026-12-21T10:27:06Z
- **提交信息**: docs(skill): refresh model-integration RFC v2, precision reference, and skill routing (#1574)

* docs(skill): add rfc_pending_models_v2 as primary pending-model RFC

* docs(skill): reference model_download in rfc v2

* docs(skill): list all cache-dit skills in related-skills routing

* docs(skill): add precision analysis and determinism reference

* docs(skill): address review nits in precision reference and RFC v2

* docs(skill): apply review fixes to RFC v2 and precision reference

### [ab3a668](https://github.com/vipshop/cache-dit/commit/ab3a6682efedbdaf0c5ed60193db93920089e9c4)

- **作者**: DefTruth
- **时间**: 2026-12-21T10:23:46Z
- **提交信息**: fix(cache): close auto x cache v2 contract and loop-body guard gaps (#1573)

* fix(cache): close auto x cache v2 contract and loop-body guard gaps

* docs(cache): fix stream state docstring returns field

### [594a9f8](https://github.com/vipshop/cache-dit/commit/594a9f81b7dbfc518eb9f9f4c80d02decb03fea4)

- **作者**: DefTruth
- **时间**: 2026-12-21T09:32:45Z
- **提交信息**: docs: clarify V1/V2 dispatch paths in cache runtime diagram (#1571)

* docs: label V1/V2 dispatch paths in cache runtime architecture diagram

* docs: use straight arrow for V2 dispatch path in runtime diagram

* docs: center V1 dispatch rail in gap between runtime panels

* docs: place V2 dispatch label on the straight arrow like V1

* docs: link cache runtime and AutoCache in README

* docs: sync cache runtime paragraph into docs README

* docs: move parallel speedup image below quick start install

### [b00f9a8](https://github.com/vipshop/cache-dit/commit/b00f9a808b69546dafbf0c0bb6ce528a56b03e75)

- **作者**: DefTruth
- **时间**: 2026-12-21T08:58:41Z
- **提交信息**: feat(cache): unify normalization refresh seam and support SVDQ fused MLP under v2 (#1569)

Fixes #1568.

- Add surface_signature_baseline_digest and sync_normalization_record seam across quantize/load/parallel paths.
- Strictly attribute sanctioned SVDQ fused-MLP block forward rewrites; keep other surface changes fail-closed.
- Reject Qwen-Image-2.1 normalization after SVDQ fused-MLP patches.
- Restore _old_forward correctly in clear_fused_mlp_patches.

### [a7dd58f](https://github.com/vipshop/cache-dit/commit/a7dd58f295589c272ac4e4c2c37ccea1fd11d4ab)

- **作者**: nigeiwo
- **时间**: 2026-12-21T08:34:16Z
- **提交信息**: feat(parallelism): add two-way classifier-free guidance parallelism (#1513)

* feat: add orthogonal CFG parallelism and reproducible model benchmarks

* docs: describe optional MP4 export dependencies

* fix(bench): stabilize latent cosine checks in float64

* bench: include reproducible four-model benchmark commands

* style: apply project formatting to CFG integration

* test: check CFG cache group through the active model config

* docs(bench): record four-model CFG retest on current upstream

* docs(bench): record CFG smoke tests after upstream rebase

* fix: guard deferred auto probing with CFG after upstream refresh

* docs: record CFG regression and paired images on December 9 upstream

* test: cover upstream cache guards within CFG model-parallel groups

* style: format the upstream CFG cache-guard merge

* docs: record four-model CFG regression on December 12 upstream

* docs: align smoke table headings with DiT call counts

* docs: streamline CFG parallelism guidance

* Address CFG parallelism review and cover branch-local caching

* Format CFG review and merge changes

* Verify precomputed inputs on a tiny Z-Image pipeline

* fix(cfg): preserve branch-local cache semantics across staged installs

Validate retained cache contexts and duplicate installs before changing hooks. Keep CFG around the cached forward in either installation order and count one execution per denoising step on each rank. Preserve Qwen's native negative mask for uncond replay.

Cover staged CFG, TP and Ulysses, mixed mask dtypes, rejected cache options and teardown with tiny Diffusers pipelines.

* fix(cfg): address review findings on disable lifecycle, branch cache and mask gather

- Reject disable_cache(pipe.transformer) while CFG owns the forward and make CFGParallelHandle._detach tolerate stats already released.
- Preserve continuous/accumulated-residual cache counters across CFG truncation split flips; warn when the calibrator is rebuilt.
- Gather Ulysses broadcast masks in an opaque helper with equipartition sizes (no per-layer size collective/host sync), and reject Ring/USP for Qwen-Image text masks.

* refactor(cli): move cfg degree into --parallel-config

- Parse cfg (alias cfg_size, 1 or 2) in --parallel-config and launch YAML instead of a standalone --cfg-parallel-size flag; cfg stays out of PARALLEL_AXES so parallel_type/parallel_degrees are unchanged.
- Preserve the dual-source cfg validation and restore main attention-backend behavior for caller-supplied parallelism_config.
- Update the standalone CFG benchmark example and docs accordingly.

* ci: keep CFG parallelism tests out of cpu-tests.yml

CFG parallelism tests stay in tests/parallelism for local runs; distributed CPU CI coverage lands in a separate PR.

* refactor(cfg): drop dead _BATCH_FIELDS and skip single-rank mask gather

* chore(bench): drop temporary CFG benchmark results file

Historical run outputs do not belong in the repository; the reproduce script regenerates them.

* fix(cfg): guard adapter-wrapped transformer enable/disable paths

A bare-transformer BlockAdapter wraps a FakeDiffusionPipeline, so resolve_pipe cannot reach the CFG owner; check the ownership marker on the adapter's transformers instead of only on the bare module.

* refactor(cache): isolate CFG subgroup similarity from shared similarity

Restore similarity/_states_comparable to their upstream form and add cfg_parallel_similarity for the CFG branch subgroup reduction. can_cache dispatches to it only when a CFG process group is present, so downstream patches of the shared similarity never see the CFG path.

---------

Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [f25a416](https://github.com/vipshop/cache-dit/commit/f25a416c68185d3408731476c8ac4399e809b273)

- **作者**: DefTruth
- **时间**: 2026-12-21T07:24:21Z
- **提交信息**: fix(cache): handle video eager probes and native quantization under cache v2 (#1567)

* test(cache): guard v2 regression suites in CI

* fix(auto): synthesize 5D video probe inputs for eager auto cache

* fix(quant): refresh normalization digest after quantization under cache v2

* fix(auto): parse 5D video latent unpack with AST

* fix(quant): clarify normalization guard scope and cover it in CI

### [afd233a](https://github.com/vipshop/cache-dit/commit/afd233a359b87bbb3faf7f1070d8d9c4c31bf041)

- **作者**: DefTruth
- **时间**: 2026-12-21T05:06:23Z
- **提交信息**: test(cache): guard v2 regression suites in CI (#1565)

### [ad572c0](https://github.com/vipshop/cache-dit/commit/ad572c085a5e87e38c6e634de9616a421bc93a00)

- **作者**: github-actions[bot]
- **时间**: 2026-12-21T03:52:28Z
- **提交信息**: feat(quant): add native FP6 weight-only and W6A6 support (#1560)

* feat(quant): add native FP6 weight-only and W6A6 support

* fix(fp6): reject TP layers, honor observers, fix w6a6 converter guard and sm120 gate

* fix(quantization): preserve backend error message after merging main

---------

Co-authored-by: cache-dit-bot <cache-dit-bot@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [970f893](https://github.com/vipshop/cache-dit/commit/970f89334c68cde8834746107ec05a4074bef40d)

- **作者**: github-actions[bot]
- **时间**: 2026-12-21T03:41:55Z
- **提交信息**: feat(quantization): native FP8/NVFP4 weight-only via CUTLASS kernels (#1558)

* feat(quantization): support native FP8 and NVFP4 weight-only

* feat(quantization): implement CUTLASS SM120 weight-only kernels

* fix(quantization): defer tensor_parallel imports in fp4 quantize

---------

Co-authored-by: cache-dit-bot <cache-dit-bot@users.noreply.github.com>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [0ecd9fc](https://github.com/vipshop/cache-dit/commit/0ecd9fce479438e2142385c6ed9cf352128f6065)

- **作者**: DefTruth
- **时间**: 2026-12-21T03:02:27Z
- **提交信息**: perf(svdq): add fused FP8 MLP epilogues and attention paths (#1559)

* perf(svdq): add fused FP8 MLP epilogues and attention paths

Add W8A8 CuTe GEMM epilogues (GELU, SiLU, residual gate, merged gate+up, fused QKV), partial-amax/concat/D-only producers, and the Python structural passes and runtime for FLUX and Qwen-Image 2.1 SVDQ-FP8. Reuse existing fused RMSNorm/RoPE and LayerNorm modulation kernels in the fused block paths to reduce eager and compile latency.

* docs(skills): document SVDQ-FP8 fused MLP vs W4A4 differences

* fix(quantization): guard SVDQ fused-MLP cleanup for non-module pipelines

### [2aba420](https://github.com/vipshop/cache-dit/commit/2aba4209243b778c37aa40d01c7bc99adc914ff3)

- **作者**: DefTruth
- **时间**: 2026-12-21T02:06:29Z
- **提交信息**: fix(bot): isolate runner git config in PR review workflow (#1563)

### [0ccb7c9](https://github.com/vipshop/cache-dit/commit/0ccb7c90c0cb06e2d55018181c37c6112f58d3ef)

- **作者**: DefTruth
- **时间**: 2026-12-21T02:03:05Z
- **提交信息**: feat(cache): improve auto stack coverage and stabilize API tests (#1561)

* feat(cache): cache eligible auto stacks by default

Default auto stack selection to all while filtering stacks shorter than eight blocks. Preserve longest as the legacy escape hatch and document min_stack_blocks=0 and explicit include filters for retaining short stacks.

Add Wave 1 cache-v2 CPU contracts and SeaCache-v2 lifecycle, hit, rejection, and multi-stack coverage.

* fix(test): stabilize API tests and dependency compatibility

Align dev dependencies with the logging and media test requirements, preserve config-only CPU coverage without native kernels, and restore PyTorch dynamic configuration through its patch API.

Support both legacy and current Transformers output-capture registries and guard optional compile settings on unsupported PyTorch versions.

Environment: pytest 9.2.0, transformers 5.27.1, huggingface_hub 2.8.0, tokenizers 0.23.3, scikit-image 0.26.0, soundfile 0.14.0, av 19.1.0. Before/after snapshots are retained under .tmp/p1-coverage/. Native _C_ops configuration tests use CPU capability injection on sm86; they are not hardware kernel validation.

* docs(cache): add unified runtime architecture overview

Document the V1/V2 cache runtime in the README and refresh the architecture figure with a unified-cache title, balanced panels, arch-v3 styling, and bottom padding.

* docs: update docs

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-22
**监控日期**: 2026-12-21
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99299
- **最后更新**: 2026-12-22T02:12:32Z

## 提交统计

- **昨日提交总数**: 83
- **提交者数量**: 67
- **主要提交者**: Andrea Gallo, Dylan, Mason

## AI分析总结

# vLLM 昨日提交总结（83 条）

## 一、主要更新类型

昨日提交以 **Bug 修复**（量化、KV Offload、PCP 分布式、多模态、Rust 前端）、**性能优化**（GEMM/MoE 内核、显存削减、投机解码批处理、GDN 流式写入）、**功能新增**（多 peer NIXL 拷贝引擎、多模态编码器 CUDA Graph、新模型支持、gRPC 进度上报）为主，辅以测试/CI 基建与配置重构。

## 二、关键变更与项目方向

- **KV Offload 持续深化**：失败上报、位置传递、quarantined chunk 保留、promotion 延迟度量、多 peer NIXL 引擎等约十条提交，表明项目在分层存储与长上下文成本优化上深度投入，直接契合 "cheap" 目标。
- **量化生态全面扩展**：MXFP4/NVFP4/FP8 专家、ModelOpt checkpoint、compressed-tensors 支持，覆盖 Qwen、DeepSeek、Muse 等模型。
- **跨硬件并进**：ROCm MI300X、gfx950/gfx1250 MXFP4 MoE、Intel XPU int4 内核、NVIDIA SM90/SM103/SM12x 内核，强化多后端战略。
- **投机解码深化**：GDN 混合批切片启用融合 MTP 解码、split-K QSA 工作区管理、Markov 路由批分片采样，围绕降低解码延迟展开。
- **新模型跟进**：Muse Glimmer 1.5 落地并削减视觉峰值显存 3.7 GiB，多模态编码器（Isaac、Qwen2-Audio、Eagle2.5-VL）支持 CUDA Graph。

## 三、项目影响与意义

显存与延迟双降扩大了可服务模型的规模边界，提升性价比；Bug 修复集中在 KV Cache、量化、多模态负载等核心路径，减少生产环境隐蔽故障；弃用 torch.compile 多模态路径表明项目在收敛维护面、聚焦关键路径。ROCm 配方与 MXFP4 多架构支持强化 AMD 平台竞争力，推动开源推理生态多元化。整体看，项目正从"功能铺开"转向"深度调优 + 生态加固"并重，巩固其在 LLM 推理服务领域的领先地位。

## 四、值得关注的技术点

- **DecodeNumerics 测试框架**：用声明式算术边界替代手工容差，是内核测试方法论的升级。
- **vllm-rs 版本戳记替代重链接**：加速增量构建，优化 CI 体验。
- **FlashInfer PCIe IPC all-reduce 自动启用**：小消息场景延迟收益明显。
- **MetaTensorMode 扩展拦截范围**：影响所有依赖元张量的图捕获与形状推断场景。
- **投机解码批切片策略**：批调度与解码算法协同设计的典型案例。
- **IHC 算子重命名与 linear-backend 声明化**：内核注册机制规范化，利于扩展。
- **FlashInfer 版本兼容性修复**：反映第三方内核库快速迭代带来的适配成本。
- **AI 协作开发显著**：大量提交含 Claude、Copilot 等 AI 共同署名，预示开源开发流程之变。

## 五、总结

这批提交显示 vLLM 沿三条主线推进：**成本层**（KV Offload、低比特量化）、**性能层**（多硬件内核、CUDA Graph、通信优化）、**易用与稳定性层**（Rust 前端修复、测试基建、配置重构）。项目正把 LLM 服务从"能跑"推向"大规模、低成本、可运维"的生产级平台，并通过测试与 CI 加固保障高速迭代下的质量。

## 详细提交记录

### [245d1fc](https://github.com/vllm-project/vllm/commit/245d1fca46b48c21264c9f2b2ac09cf236fc61da)

- **作者**: yanbao1217
- **时间**: 2026-12-21T23:21:28Z
- **提交信息**: [Bugfix][vLLM IR] Fall back to native RoPE for CPU queries on CUDA (#75498)

Signed-off-by: yanbao1217 <yanliuwebsite493@gmail.com>
Co-authored-by: yanbao1217 <yanliuwebsite493@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Luka Govedič <ProExpertProg@users.noreply.github.com>

### [2be08ef](https://github.com/vllm-project/vllm/commit/2be08ef7d65a53d72fcbd2e553069f17fda8aab1)

- **作者**: Hongxia Yang
- **时间**: 2026-12-21T23:07:39Z
- **提交信息**: [ROCm][Model] Ergo on MI300X: Model enablement and Recipe (#71315)

Signed-off-by: Hongxia Yang <hongxia.yang@amd.com>
Co-authored-by: Markus Hartikainen <markus.hartikainen@amd.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [13eace8](https://github.com/vllm-project/vllm/commit/13eace808f6b3e3ec6be66f6ebe0b71eef9982a5)

- **作者**: Divakar Verma
- **时间**: 2026-12-21T22:42:59Z
- **提交信息**: [Tests] Add the DecodeNumerics harness: bound a specialized decode by its declared arithmetic, not a hand-picked tolerance (#75083)

Signed-off-by: Divakar Verma <divakar.verma@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4d0793d](https://github.com/vllm-project/vllm/commit/4d0793d8d1fd5b6237f17848c676227484a2b914)

- **作者**: Dennis Yeh
- **时间**: 2026-12-21T22:31:48Z
- **提交信息**: [TPU] Support vllm_jax backend resolution and drop stale tpu-inference pin (#66779)

Signed-off-by: dennis yeh <dennis.yeh@cienet.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [be4615f](https://github.com/vllm-project/vllm/commit/be4615f21afe9e3ce9c70f23f1d94fd633cc8c02)

- **作者**: Namita-aws
- **时间**: 2026-12-21T22:25:28Z
- **提交信息**: [CI] Install the EFA userspace in the CUDA 13 test image (#75371)

Signed-off-by: Namita Dandawate <namitd@amazon.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [10977f1](https://github.com/vllm-project/vllm/commit/10977f19be583297463b66a1989cdd710d92f390)

- **作者**: Thien Tran
- **时间**: 2026-12-21T22:12:55Z
- **提交信息**: [Quantization][Humming] Support QuantizedActivation fusion for Humming linears and Qwen3.5 norms (#76110)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6c28345](https://github.com/vllm-project/vllm/commit/6c283453a55a4b12c40ac978de4f5f939e1bffa3)

- **作者**: Oxana Korzh
- **时间**: 2026-12-21T22:11:43Z
- **提交信息**: [ROCm][Perf][DSv4.1] Compute the indexer head weights inside the MXFP4 Q quant launch (#67368)

Signed-off-by: Oxana Korzh <okorzh@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a60fea0](https://github.com/vllm-project/vllm/commit/a60fea0f38ca2b7b02f14448c9c398edd2e7174c)

- **作者**: Kirill Bilchenko
- **时间**: 2026-12-21T21:25:44Z
- **提交信息**: [Quantization][MoE] Keep MXFP4 expert scales compressed on B12X (#65240)

Signed-off-by: Kirill Bilchenko <5701780+kirillbilchenko@users.noreply.github.com>
Signed-off-by: Kirill Bilchenko <kirillbilchenko@users.noreply.github.com>
Co-authored-by: Kirill Bilchenko <5701780+kirillbilchenko@users.noreply.github.com>

### [3c5e93e](https://github.com/vllm-project/vllm/commit/3c5e93efe6ff50f6b51f1920681cfca77b2d22b0)

- **作者**: Misha Goin
- **时间**: 2026-12-21T21:07:48Z
- **提交信息**: [Kernel] Declare each linear kernel's --linear-backend on the kernel class (#76479)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0122acd](https://github.com/vllm-project/vllm/commit/0122acd15e07ae7ccdad8510e40512dc3fa7dc4c)

- **作者**: Kyle Sayers
- **时间**: 2026-12-21T21:03:49Z
- **提交信息**: [Model] Support compressed-tensors Ergo checkpoints (RedHatAI/Ergo-NVFP4) (#74510)

Signed-off-by: Kyle Sayers <kylesayrs@gmail.com>
Co-authored-by: GLM <noreply@z.ai>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [43f8608](https://github.com/vllm-project/vllm/commit/43f860815d37735e8ea69ecfa10acce7418028d1)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-21T20:49:34Z
- **提交信息**: [HiSparse][Qwen4Exp] Give QSA kernels the standard paged inputs under HiSparse (#74770)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d432c3b](https://github.com/vllm-project/vllm/commit/d432c3b563f090fd605c7e2993a5c6399207c9a6)

- **作者**: Shuojie
- **时间**: 2026-12-21T20:48:53Z
- **提交信息**: [CI/Build] Stamp the vLLM version into the cached vllm-rs instead of relinking (#70218)

Signed-off-by: Shuojie Wang <latioswang@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [563128b](https://github.com/vllm-project/vllm/commit/563128bbcd65b283dbf71c8ae3aaa7f307ee4746)

- **作者**: Kirill Bilchenko
- **时间**: 2026-12-21T19:59:50Z
- **提交信息**: [Bugfix][MoE] Use the prepared b12x API for compact N64 W4A8 MXFP4 experts (#65233)

Signed-off-by: Kirill Bilchenko <5701780+kirillbilchenko@users.noreply.github.com>
Signed-off-by: Kirill Bilchenko <kirillbilchenko@users.noreply.github.com>
Co-authored-by: Kirill Bilchenko <5701780+kirillbilchenko@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b800439](https://github.com/vllm-project/vllm/commit/b800439417d06a77352b9169564fb21f6694c7dd)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-21T19:44:31Z
- **提交信息**: [CI][Test] Turn off Ray's metrics export in multi_process_parallel clusters (#76349)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [b190df2](https://github.com/vllm-project/vllm/commit/b190df2b9ed3587c8a7c49b0b8f850613e493fb8)

- **作者**: djramic
- **时间**: 2026-12-21T19:37:12Z
- **提交信息**: [Bugfix][ROCm] Skip requantization sources in MiniMax-M3 gemm route (#76492)

Signed-off-by: Djordje Ramic <djoramic@amd.com>

### [4204176](https://github.com/vllm-project/vllm/commit/4204176d0c4ee05a81869f795a3464da3e9da00f)

- **作者**: Misha Goin
- **时间**: 2026-12-21T19:27:36Z
- **提交信息**: [Quantization][Spec Decode] Fix online fp8_per_channel fallback and lm_head edge cases in drafters (#75120)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e588855](https://github.com/vllm-project/vllm/commit/e58885573da84bc0eeaa07a6982a841316480c75)

- **作者**: Ahmet Selim Fedakar
- **时间**: 2026-12-21T19:06:52Z
- **提交信息**: [Quantization] Select the NVFP4 linear kernel by activation key (#74257)

Signed-off-by: Ahmet Selim FEDAKAR <122402435+selimfedakar@users.noreply.github.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d5615b7](https://github.com/vllm-project/vllm/commit/d5615b74a50733757f74e794ed3be8ea19e7675d)

- **作者**: Yiming Huang
- **时间**: 2026-12-21T18:52:58Z
- **提交信息**: [Bugfix][KV Offload] Report failed secondary store submissions (#76171)

Signed-off-by: Tim002 <HolaTim@hotmail.com>
Co-authored-by: Tim002 <HolaTim@hotmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3b733a5](https://github.com/vllm-project/vllm/commit/3b733a57331029e66e2de6255e9164484dd0213c)

- **作者**: Mason
- **时间**: 2026-12-21T18:14:35Z
- **提交信息**: [Bugfix][Frontend] Fix Beam parser crash on named custom tool choice (#73973)

Signed-off-by: Mason <105682693+xe69iqjU5D@users.noreply.github.com>

### [4ac5868](https://github.com/vllm-project/vllm/commit/4ac5868dad515fe07040dc3330bfeaa632cd77e1)

- **作者**: shivasathishs-rp
- **时间**: 2026-12-21T18:09:17Z
- **提交信息**: [Bugfix][Model] Remove redundant all_gather_interleave in ViT split_qkv (#49062)

Signed-off-by: Sathishkumar Sivashanmugam <satsivas@amazon.com>
Co-authored-by: Sathishkumar Sivashanmugam <satsivas@amazon.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [2032284](https://github.com/vllm-project/vllm/commit/2032284837e3fb6f5605d39584fe1f192d862a4a)

- **作者**: Chad Voegele
- **时间**: 2026-12-21T18:08:05Z
- **提交信息**: [Model][Quantization] Support ModelOpt NVFP4 routed experts in Ergo (#74387)

Signed-off-by: Chad Voegele <cvoegele@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: OpenAI ChatGPT <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [6166f91](https://github.com/vllm-project/vllm/commit/6166f91abe18e126de5283cebaf6d854a07f9635)

- **作者**: stefankoncarevic
- **时间**: 2026-12-21T18:07:46Z
- **提交信息**: [Bugfix][Test] Give the fake worker the model share engine attribute (#76478)

### [586d380](https://github.com/vllm-project/vllm/commit/586d380f9bef229b3f4dd753dcba6507c077547b)

- **作者**: Misha Goin
- **时间**: 2026-12-21T18:07:40Z
- **提交信息**: [Perf][Parser] Stop compiling unused regexes for lexer terminals (#75382)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b2cafa2](https://github.com/vllm-project/vllm/commit/b2cafa2a4a78d5378ff596f0e2f4bb2674b00f28)

- **作者**: Qiming Bao
- **时间**: 2026-12-21T17:15:22Z
- **提交信息**: [Bugfix][Quantization] Fix weight-only FP8 lm_head with Humming kernels (#69177)

Signed-off-by: Qiming Bao <qbao775@aucklanduni.ac.nz>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [628f5ce](https://github.com/vllm-project/vllm/commit/628f5ce85be7dcb296b5d41c1b665ebff0ddea93)

- **作者**: ziruil
- **时间**: 2026-12-21T15:42:13Z
- **提交信息**: [Test][Config] Add offline test config factories and migrate brittle SimpleNamespace stubs (#76013)

Signed-off-by: ziruil <ziruil@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0929127](https://github.com/vllm-project/vllm/commit/0929127c10ea0d83e0f5dd0cda5509ed4425e393)

- **作者**: Hongtao Meng
- **时间**: 2026-12-21T15:41:32Z
- **提交信息**: [ROCm][Perf][DSv4.1] Mono: index projections in K1, TP-sharded Markov sampling, TP8 tag-free seam (#73759)

Signed-off-by: Hongtao Meng <hongtaom@amd.com>
Co-authored-by: chao-xu-spec <chaox@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [d1f0940](https://github.com/vllm-project/vllm/commit/d1f09404cf1272932d6f2f8f00c2404b68b3a709)

- **作者**: Haichuan Hu
- **时间**: 2026-12-21T15:41:02Z
- **提交信息**: [Feature] Report per-request prefill progress over gRPC (#68044)

Signed-off-by: Haichuan Hu <kaisennhu@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d9a88ff](https://github.com/vllm-project/vllm/commit/d9a88ff0e777f1027fb7d7791121683f2971ae15)

- **作者**: sgoshen55
- **时间**: 2026-12-21T15:12:21Z
- **提交信息**: [Bugfix][EPLB] Wait for the previous layer's buffer copies before NIXL READs in sync EPLB (#72511)

Signed-off-by: sgoshen <sgoshen@nvidia.com>
Signed-off-by: Itay Alroy <ialroy@nvidia.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Itay Alroy <ialroy@nvidia.com>

### [3badf95](https://github.com/vllm-project/vllm/commit/3badf95402287289ef160feb5ab2d76e97bbd358)

- **作者**: Andrea Gallo
- **时间**: 2026-12-21T14:30:10Z
- **提交信息**: [Distributed] Auto-enable FlashInfer PCIe IPC all-reduce for small messages on full-P2P PCIe hosts (#73668)

Signed-off-by: aagallo <aagallo@amazon.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [72c553d](https://github.com/vllm-project/vllm/commit/72c553db0436203e88d43c308393848bf6d18866)

- **作者**: Xun Sun
- **时间**: 2026-12-21T14:26:39Z
- **提交信息**: [Fast Start] Support compressed-tensors MXFP8 pre-processed weights (#69429)

Signed-off-by: Xun Sun <UNIDY2002@outlook.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [6683b42](https://github.com/vllm-project/vllm/commit/6683b426c2d04637d9f0b3ca7500c445224ac31b)

- **作者**: Dylan
- **时间**: 2026-12-21T14:11:01Z
- **提交信息**: [Rust Frontend] Keep tokenizer-added special tokens when truncating prompts (#76161)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5c87bb1](https://github.com/vllm-project/vllm/commit/5c87bb10d76cc34c1d13049ad57cc01800f75c39)

- **作者**: Isotr0py
- **时间**: 2026-12-21T13:57:10Z
- **提交信息**: [Bugfix][Fast Start] Fix DeepSeek-V4.1 pre-processed weight loading compatibility (#74939)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: liusy58 <mg21330037@smail.nju.edu.cn>

### [45f9d3a](https://github.com/vllm-project/vllm/commit/45f9d3a5c63132b509bba65555f400bc049c571b)

- **作者**: Jee Jee Li
- **时间**: 2026-12-21T13:56:42Z
- **提交信息**: [Kernel] Rename IHC ops (#76223)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [f8bb90e](https://github.com/vllm-project/vllm/commit/f8bb90ea01c8c0fc8b2255f5a966ad61501c1ddd)

- **作者**: aoshen02
- **时间**: 2026-12-21T13:47:38Z
- **提交信息**: [RL][AuxOutput] Add single-pass multi-field reader read_aux_fields(_batch) (#75410)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [a1fb5e0](https://github.com/vllm-project/vllm/commit/a1fb5e0685e9d88fc56af81305e62a17bc3ea7e7)

- **作者**: Tony Lin
- **时间**: 2026-12-21T13:38:32Z
- **提交信息**: [HY4 Flash][EPLB] Support expert load balancing for HY4 Flash (#76153)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3eabfc6](https://github.com/vllm-project/vllm/commit/3eabfc615d5c51c484b446ec334e1c7e7d2941ac)

- **作者**: Tony Lin
- **时间**: 2026-12-21T13:38:14Z
- **提交信息**: [CI][Test] Add missing activation clamp field to DeepSeek V4.1 Marlin test config (#75924)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [8cd19a6](https://github.com/vllm-project/vllm/commit/8cd19a63a633757e18c60091d4e7573e7bfcfb31)

- **作者**: sssqqeer
- **时间**: 2026-12-21T12:23:41Z
- **提交信息**: [KV Offload] Pass key positions with the keys to store, load and commit (#75304)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [679833a](https://github.com/vllm-project/vllm/commit/679833a7448d4c31dd3af618ffd36247dcb9b919)

- **作者**: devin huang
- **时间**: 2026-12-21T12:14:46Z
- **提交信息**: [MM][CG] Add encoder CUDA graph support for Isaac (#74911)

Signed-off-by: devin huang <290318189+devinhuang2001@users.noreply.github.com>
Signed-off-by: Codex <codex@openai.com>
Co-authored-by: devin huang <290318189+devinhuang2001@users.noreply.github.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Codex <codex@openai.com>

### [c0c7867](https://github.com/vllm-project/vllm/commit/c0c7867e8e01124fec91062216836edf06e1c913)

- **作者**: Aaron Hao
- **时间**: 2026-12-21T12:10:54Z
- **提交信息**: [Bugfix][Attention] TRTLLM prefill with BF16 query and FP8 KV applies k/v scales once (#69049)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [979bef9](https://github.com/vllm-project/vllm/commit/979bef9d71671023aa6c448e02023d64e36316ba)

- **作者**: 王金旭
- **时间**: 2026-12-21T11:36:18Z
- **提交信息**: [Perf][GDN] Use streaming stores (__stcs) for 16-bit fused MTP state writes (#76217)

Signed-off-by: wjinxu <105263726+wjinxu@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4daf40a](https://github.com/vllm-project/vllm/commit/4daf40a597650a49e1bf00e75779bcf336d3fe54)

- **作者**: simon-veitner-redhat
- **时间**: 2026-12-21T11:27:43Z
- **提交信息**: [Bugfix][Model] Fix Clef image retries, video sampling and SSM cache dtype (#74967)

Signed-off-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ef9f406](https://github.com/vllm-project/vllm/commit/ef9f40679a9f1aaf1393b18fe13c320a0651b3b3)

- **作者**: Shanshan Shen
- **时间**: 2026-12-21T11:07:32Z
- **提交信息**: [ROCm][Perf][DSv4.1] Vectorize the MegaMoE EPLB expert placement kernel over top-k (#75188)

### [7e61686](https://github.com/vllm-project/vllm/commit/7e61686b05807d9aaea8dba6e772215190b087aa)

- **作者**: Simon Danielsson
- **时间**: 2026-12-21T11:07:06Z
- **提交信息**: [Recipe][ROCm] ShardQ on GLM-5.3 (#75046)

Signed-off-by: simondanielsson <simon.danielsson99@hotmail.com>

### [9331e90](https://github.com/vllm-project/vllm/commit/9331e90a16faedf78f2ef09ecb5f0170625a3fec)

- **作者**: LeiYang
- **时间**: 2026-12-21T10:56:21Z
- **提交信息**: [MM][CG] Support audio encoder CUDA graph for Qwen2-Audio (#74883)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [16331e0](https://github.com/vllm-project/vllm/commit/16331e0802cbee4657a331f1084935b18d8d3f20)

- **作者**: Or Ozeri
- **时间**: 2026-12-21T10:36:49Z
- **提交信息**: [KV Offload] Add a prepped multi-peer NIXL copy engine (#72819)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>

### [3314d66](https://github.com/vllm-project/vllm/commit/3314d663064a4a727a9e65faf781c60ef5468cc9)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-21T10:35:48Z
- **提交信息**: [KV Offload] Remove JobId from the FS thread pool (#76034)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d743315](https://github.com/vllm-project/vllm/commit/d743315c93bb45410426d4e819dbd9f076092cf9)

- **作者**: gobai
- **时间**: 2026-12-21T10:30:24Z
- **提交信息**: [Bugfix][Rust Frontend] Bump Tokio to 1.55.0 to prevent ZMQ write stalls (#76092)

Signed-off-by: go-bai <38973236+go-bai@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b9f8d1d](https://github.com/vllm-project/vllm/commit/b9f8d1d50868326c663dcd5e964f2f932f63b424)

- **作者**: Chenyu Wang
- **时间**: 2026-12-21T09:52:10Z
- **提交信息**: [MM][CG] Add encoder CUDA graph support for Eagle2.5-VL (#72809)

Signed-off-by: Delusion2333 <wangcy0205@gmail.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [9ecae99](https://github.com/vllm-project/vllm/commit/9ecae9917cf9f15f2c465032afd4ff64ee70d55b)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-21T09:44:15Z
- **提交信息**: [Bugfix][KV Offload] Keep quarantined chunks across a cache reset (#76035)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2f179a1](https://github.com/vllm-project/vllm/commit/2f179a16c57e39a8a3889c7c517c331a4f97de1a)

- **作者**: wang.yuqi
- **时间**: 2026-12-21T09:33:07Z
- **提交信息**: [Renderer] Centralize parser management and chat parameter resolution in OnlineRenderer (#76083)

Signed-off-by: wang.yuqi <noooop@126.com>

### [d265641](https://github.com/vllm-project/vllm/commit/d265641e597c37f99d7857a7658ea0d28150de2b)

- **作者**: Or Ozeri
- **时间**: 2026-12-21T09:19:36Z
- **提交信息**: [KV Offload] Report failed loads through block error ids (#74963)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [82a2e12](https://github.com/vllm-project/vllm/commit/82a2e12f89573f753620d2150874ea2b6755fc52)

- **作者**: Taoyu Zhu
- **时间**: 2026-12-21T08:28:40Z
- **提交信息**: [ROCm][MiniMax-M3.1] Add core amd_kernels target routes for single-node TP4/TP1 serving (#75784)

Signed-off-by: Taoyu Zhu <zhutaoyu97@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e2da1e8](https://github.com/vllm-project/vllm/commit/e2da1e8e20af626c960f2c2ba780a5400586f753)

- **作者**: Ylean
- **时间**: 2026-12-21T08:16:48Z
- **提交信息**: [Bugfix][Multimodal] Bound video input size (#75282)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [610e30a](https://github.com/vllm-project/vllm/commit/610e30ad98f7b03f058466bafc8e47d8ea8f9864)

- **作者**: Or Ozeri
- **时间**: 2026-12-21T08:04:32Z
- **提交信息**: [KV Offload] Pin a request's residents when its promotion claims primary slots (#74367)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b017958](https://github.com/vllm-project/vllm/commit/b017958a8be5c4d584bfb8fda8cb66dba7f99f71)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-21T08:03:38Z
- **提交信息**: [KV Offload] Export connector and per-tier readiness gauges (#72342)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9410272](https://github.com/vllm-project/vllm/commit/941027281d7aa73e5fcd66261256d5c5bead792e)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-21T08:03:25Z
- **提交信息**: [Bugfix][KV Offload] Measure promotion latency to completion (#76014)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e489b8d](https://github.com/vllm-project/vllm/commit/e489b8d111913a63ccb1c3fec33e43a1d1a6a733)

- **作者**: Thien Tran
- **时间**: 2026-12-21T07:43:26Z
- **提交信息**: [Rust Frontend] Register muse_glimmer unified parser (#76077)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c87c644](https://github.com/vllm-project/vllm/commit/c87c644b4052d3894fbc0e018093908786b91ac4)

- **作者**: leolee
- **时间**: 2026-12-21T07:32:23Z
- **提交信息**: [Bugfix][PCP] Size kernel block tables for rank-local prefill rows (#75453)

Signed-off-by: leolee <yihao.li@huawei.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [f45e85b](https://github.com/vllm-project/vllm/commit/f45e85b0edf7b1ba778d4676f4ebb5b00a0c4e54)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-21T07:31:56Z
- **提交信息**: [Bugfix][PCP] Populate positions for sharded dummy prefill batches (#75419)

Signed-off-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a2d80a3](https://github.com/vllm-project/vllm/commit/a2d80a367b857fef10e74668fea7eefc9833d119)

- **作者**: aoshen02
- **时间**: 2026-12-21T07:27:33Z
- **提交信息**: [LoRA][Model Loader] Reload LoRA models directly in VLLM_RELOAD_MODE=auto (#74503)

Signed-off-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3e2f60f](https://github.com/vllm-project/vllm/commit/3e2f60fe7a14afe0dd3a88d9d6c8ac0c0b7d11a0)

- **作者**: zexplorerhj
- **时间**: 2026-12-21T07:24:15Z
- **提交信息**: [Model][Perf] Move Bailing V3 to vllm/models and optimize Ling Flash KDA (#75175)

### [61b36b9](https://github.com/vllm-project/vllm/commit/61b36b9f80e12d3f95c74cafa4c60b37be490be6)

- **作者**: Yuhan Zhou
- **时间**: 2026-12-21T07:23:35Z
- **提交信息**: [Refactor][MooncakeConnector] Resolve Mooncake P/D settings once per instance (#74913)

Signed-off-by: Yuhan Zhou <zhouyuhan_@outlook.com>

### [e47275f](https://github.com/vllm-project/vllm/commit/e47275f2747c1a9e1bddd5a707d3b01903f69617)

- **作者**: zofia
- **时间**: 2026-12-21T07:18:01Z
- **提交信息**: [XPU][Kernel] Add TorchInt4W4A16LinearKernel for --linear-backend=torch (#75111)

Signed-off-by: Zhu, Zufang <zufang.zhu@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e401683](https://github.com/vllm-project/vllm/commit/e40168387b7c5e1840a7b328a7d5b6ae3a30e70e)

- **作者**: Ylean
- **时间**: 2026-12-21T07:12:12Z
- **提交信息**: [Bugfix][Multimodal] Enforce VLLM_MAX_EMBED_DECODE_BYTES in embedding payload loaders (#75185)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [5abeebd](https://github.com/vllm-project/vllm/commit/5abeebdb5b181f4c625f00d58ae0cabb58c179d0)

- **作者**: Thien Tran
- **时间**: 2026-12-21T05:45:58Z
- **提交信息**: [Perf][Model] Reduce Muse Glimmer vision peak VRAM by 3.7 GiB via F.rms_norm (#76099)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [eab68a4](https://github.com/vllm-project/vllm/commit/eab68a4d230fa01230fe2bf8ebc105c7bdd8c861)

- **作者**: Wenlan Wei
- **时间**: 2026-12-21T05:36:42Z
- **提交信息**: [Benchmark] Extract shared random-token and latency-stat helpers (#73454)

Signed-off-by: Wenlan Wei <weiwenlan1999@gmail.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [25da154](https://github.com/vllm-project/vllm/commit/25da154960f91415b50fd77d14781f4e7be7aa6e)

- **作者**: Dylan
- **时间**: 2026-12-21T04:53:17Z
- **提交信息**: [Rust Frontend] Bump llm-multimodal to 2.0.2 plus the MiniMax-M3 video fix (#75217)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [a77e54f](https://github.com/vllm-project/vllm/commit/a77e54fa180c41aade749508c7a76e104aba0201)

- **作者**: Isotr0py
- **时间**: 2026-12-21T04:45:00Z
- **提交信息**: [Multimodal][Deprecation] Deprecate torch.compile for multimodal encoder (#74909)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [895ce66](https://github.com/vllm-project/vllm/commit/895ce66e2920a5cfefb55844036c981858686b74)

- **作者**: Wei-Cheng (Wayne) Chiu
- **时间**: 2026-12-21T04:12:11Z
- **提交信息**: [Bugfix][Test] Inkling 2: compare the SM12x low-latency GEMM with a float32 reference at both shapes (#75723)

Signed-off-by: WEI CHENG CHIU <waynehacking8@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [039dd76](https://github.com/vllm-project/vllm/commit/039dd7652cd51288d4934f5b7a0943505732359f)

- **作者**: airbate
- **时间**: 2026-12-21T04:11:59Z
- **提交信息**: [Bugfix][Qwen4Exp] Serve split-K QSA partials from pre-reserved WorkspaceManager (#74773)

Signed-off-by: airbate <3780630311@qq.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [83481a0](https://github.com/vllm-project/vllm/commit/83481a0be75d53661dd3400079590c0e904c41dc)

- **作者**: yhcheong (vllmellm)
- **时间**: 2026-12-21T04:07:33Z
- **提交信息**: [ROCm][Perf] Use larger MXFP4 MoE tiles for prefill-sized batches on gfx950 (#73645)

Signed-off-by: vllmellm <vllm.ellm@embeddedllm.com>
Co-authored-by: TJian <tunjian.tan@embeddedllm.com>

### [5a02ff7](https://github.com/vllm-project/vllm/commit/5a02ff785caf2427521d543e4d41f4cc445db546)

- **作者**: Xin Yang
- **时间**: 2026-12-21T03:55:06Z
- **提交信息**: [Perf] Add SM90 skinny GEMM plans for Muse Glimmer (#75675)

Signed-off-by: Xin Yang <xyangx@amazon.com>
Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: zjy0516 <riverclouds.zhu@qq.com>

### [0f3b2a0](https://github.com/vllm-project/vllm/commit/0f3b2a0f9db5d00f5c266bf9e7a91373011bc5cc)

- **作者**: Xin Yang
- **时间**: 2026-12-21T03:47:32Z
- **提交信息**: [Bugfix][Muse Spark] Set _half_elements in AllReduceDualNorm for FlashInfer 0.7.7 (#75857)

Signed-off-by: Xin Yang <xyangx@amazon.com>

### [b252ba6](https://github.com/vllm-project/vllm/commit/b252ba64fae322dd9e69793a4f8f1872ac9a40b1)

- **作者**: Calleum
- **时间**: 2026-12-21T03:43:29Z
- **提交信息**: [Core] Improve MetaTensorMode to intercept more tensor factory operations (#33235)

Signed-off-by: Calleum Pecqueux <git@calleum.au>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3899c95](https://github.com/vllm-project/vllm/commit/3899c9510e2d2f5283d5f78f4ad0738d324dde4e)

- **作者**: bysdyc
- **时间**: 2026-12-21T03:41:57Z
- **提交信息**: [Feature][Benchmark] Break down failed bench serve requests by HTTP status (#74205)

Signed-off-by: bysdyc <3031368735@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [804e731](https://github.com/vllm-project/vllm/commit/804e731a41b1dcc4915cacbabf67484d4ac0cbf2)

- **作者**: Matt
- **时间**: 2026-12-21T03:22:51Z
- **提交信息**: [Spec Decode][ROCm][Ergo] Keep the sharded DSpark Markov route under batch-sharded sampling (#75135)

Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>

### [36a0cca](https://github.com/vllm-project/vllm/commit/36a0cca3139b5ab33bef39d98b18383c33d7a58c)

- **作者**: my-git9
- **时间**: 2026-12-21T02:49:51Z
- **提交信息**: [Bugfix][Quantization] Fix Humming WNA16 MoE zero-point repack with one scale group (#75223)

Signed-off-by: xin.li <xin.li@daocloud.io>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [df833f5](https://github.com/vllm-project/vllm/commit/df833f56604230b808bd8059426af1d1c206e9d6)

- **作者**: Nick Hill
- **时间**: 2026-12-21T02:40:56Z
- **提交信息**: [Bugfix][KV Cache] Never share warmup KV blocks between cache groups (#75415)

Signed-off-by: Dmitry Ryabkov <dmitry@frontierone.ai>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Dmitry Ryabkov <dmitry@frontierone.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Thien Tran <26946864+gau-nernst@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a1b3ddb](https://github.com/vllm-project/vllm/commit/a1b3ddb89685dc20bcec214a3f174030c3f6bc0f)

- **作者**: Fangzhou Ai
- **时间**: 2026-12-21T02:38:33Z
- **提交信息**: [Recipe][ROCm] DeepSeek-V4.1-Flash: MI355X AgentX DEP8 to 1280 with lpt_2d EPLB and Router 0.1.18.1 (InferenceX #5416) (#76078)

Signed-off-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [6404946](https://github.com/vllm-project/vllm/commit/640494691105186c785f5d8839e9903379a0d2d1)

- **作者**: 王金旭
- **时间**: 2026-12-21T02:20:23Z
- **提交信息**: [Perf][GDN] Slice spec-prefix mixed batches to enable fused MTP decode (#71075)

Signed-off-by: wjinxu <105263726+wjinxu@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [69117b1](https://github.com/vllm-project/vllm/commit/69117b113bd8110697292b221e6aa1f6a74850e8)

- **作者**: Juan Villamizar
- **时间**: 2026-12-21T01:03:32Z
- **提交信息**: [ROCm][Ergo] Support MXFP4 experts on gfx1250 (#75064)

Signed-off-by: Juan Villamizar <jpvillam@amd.com>
Signed-off-by: Juan Villamizar <100237675+jpvillam-amd@users.noreply.github.com>
Signed-off-by: Douglas Lehr <Doug.Lehr@amd.com>
Co-authored-by: Juan Villamizar <jpvillam@amd.com>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Douglas Lehr <Doug.Lehr@amd.com>

### [81668ca](https://github.com/vllm-project/vllm/commit/81668ca6e597e03ca6c495f215aabd0dbdcc3017)

- **作者**: namgyu-yun
- **时间**: 2026-12-21T00:37:39Z
- **提交信息**: [Perf][GLM-5.3] Extend GLM low-latency BF16 GEMM table on SM103 (#64504)

Signed-off-by: namgyu-youn <namgyu.dev@gmail.com>

### [db427dc](https://github.com/vllm-project/vllm/commit/db427dc2d09f1f655bbf4bd5ef5b84e1c4cdd6d9)

- **作者**: ruanslv
- **时间**: 2026-12-21T00:31:55Z
- **提交信息**: [Model] Add Muse Glimmer 1.5 support (#75696)

Signed-off-by: Ruan Silva <ruanslv@gmail.com>
Signed-off-by: Sidhartha Reddy Potu <sidrp@meta.com>
Signed-off-by: zixi-qi <zixi@inferact.ai>
Co-authored-by: Sidhartha Reddy Potu <sidrp@meta.com>
Co-authored-by: zixi-qi <zixi@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-22
**监控日期**: 2026-12-21
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8468
- **最后更新**: 2026-12-22T01:24:40Z

## 提交统计

- **昨日提交总数**: 19
- **提交者数量**: 15
- **主要提交者**: psv666, Lisa W., y-null

## AI分析总结

## 1. 主要更新类型

- **性能优化**：占比最高（约 7 项），涉及 VAE 编码器融合、Triton 核函数复用、QKV 投影融合、投机解码等。
- **Bug 修复**：约 5 项，集中在 M-RoPE 位置对齐、VAE 图循环、异步视频压缩稳定性、Thinker 配置路由等。
- **CI/构建改进**：约 5 项，以 ROCm、测试参数化、预热策略为主。
- **功能新增**：DFlash 解码（AURA v2）、编码器快速路径等可选项。
- **文档/接口清理**：移除 `/v1/duplex` 别名、更新微信二维码。

## 2. 关键变更点及与项目方向的关系

- **多硬件后端深化**：ROCm、XPU、Ascend（NPU）、CUDA 四大平台均有提交，延续"omni-modality 模型面向所有人"的跨平台普惠目标。
- **多模型覆盖广**：MiniMax-H3、Qwen3-TTS、Qwen3-Omni、Qwen2.5-Omni、Qwen-Image、MAGI-2、AURA v2 等模型均获针对性优化，体现项目"omni"多模态多模型定位。
- **API 规范化**：Diffusion 权重后端与配置 API 对齐（RFC 01-8）、移除 WebSocket 冗余别名，表明项目正收紧公共接口、提升一致性。

## 3. 对项目的影响和潜在意义

- 显著降低多硬件推理延迟与内存开销，提升生产可用性。
- 大量对齐 HuggingFace 参考实现的修复，增强模型输出正确性与兼容性，减少用户迁移成本。
- 测试预热、去重、参数化等 CI 改善提升回归可靠性，为持续迭代提供基础。
- 接口清理虽为破坏性变更，但为后续稳定 API 版本铺路。

## 4. 值得关注的技术点

- **Triton 核函数预热复用**（#12748）与 **DFlash 解码**（#12606）：投机/并行解码方向的新尝试。
- **VAE 编码器融合与 CUDA graph 暂停 GC**（#11704、#12592）：扩散模型图捕获期的性能与稳定性权衡。
- **W8A8 输入在 Ulysses QKV 投影前交换**（#12051）：量化与序列并行的交互细节。
- **M-RoPE 位置与 HF 对齐**（#11751）：多模态位置编码的正确性关键。
- 测试中出现 AI 代码合作者署名（Claude Fable），反映 AI 辅助开发实践。

## 5. 对项目发展的影响

结合 README"人人可用的 omni 模型服务"愿景，本批提交整体呈现**从功能铺开转向打磨成熟**的趋势：多硬件后端（CUDA/ROCm/Ascend/XPU）趋于均衡，多模态模型（语音克隆、视频、扩散、对话）持续深化优化，同时通过接口规范化与 CI 强化工程质量。这有助于 vllm-omni 在多模态推理服务赛道巩固竞争力，吸引更多硬件厂商与模型生态接入，向稳定、高性能的生产级平台演进。

## 详细提交记录

### [fc43e90](https://github.com/vllm-project/vllm-omni/commit/fc43e9003e8763aff6bc5286c4ae27ac501e670d)

- **作者**: haic0
- **时间**: 2026-12-21T23:21:39Z
- **提交信息**: [CI/Build][ROCm] Verify settled decode reuses the warmed Triton kernel (#12748)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [d2c8988](https://github.com/vllm-project/vllm-omni/commit/d2c8988584b93d6db840e7025542cab75b32cfbc)

- **作者**: haic0
- **时间**: 2026-12-21T23:16:28Z
- **提交信息**: [CI/Build][ROCm] Cover offloader plan execution and teardown in Ready (#12749)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [41bfda1](https://github.com/vllm-project/vllm-omni/commit/41bfda1e91f50d06c5a8e0ced6ba6176998beabd)

- **作者**: haic0
- **时间**: 2026-12-21T23:10:08Z
- **提交信息**: [CI/Build][ROCm] Check MiniMax-H3 denoise indexing and cache eviction in Ready (#12750)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [bcafa76](https://github.com/vllm-project/vllm-omni/commit/bcafa76695322ee41a7634638793025bd73066c2)

- **作者**: Chendi.Xue
- **时间**: 2026-12-21T20:45:49Z
- **提交信息**: [Perf][MiniMax-H3] Exact VAE encoder fusion on XPU + opt-in encoder fast path (FP32 / bf16) (#11704)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>

### [294f6ca](https://github.com/vllm-project/vllm-omni/commit/294f6ca8beed79310d37d65b6eab192ab9d46b98)

- **作者**: Weiming Liao
- **时间**: 2026-12-21T20:01:04Z
- **提交信息**: [Model] Accelerate Qwen3-TTS voice cloning on CUDA and Ascend (#12480)

Signed-off-by: Weiming Liao <liaowm5@gmail.com>

### [4a411f1](https://github.com/vllm-project/vllm-omni/commit/4a411f1dba7883f7f5ba18501bc76ed2418f6535)

- **作者**: Weihao Bai
- **时间**: 2026-12-21T19:00:06Z
- **提交信息**: [Hardware][Ascend] Exchange MiniMax-H3 W8A8 inputs before Ulysses QKV projection (#12051)

Signed-off-by: bwhetl <138496044+bwhetl@users.noreply.github.com>

### [0fd1bbc](https://github.com/vllm-project/vllm-omni/commit/0fd1bbc2cdfdfa9b7767d0e39cffb3e51644b96d)

- **作者**: y-null
- **时间**: 2026-12-21T15:25:25Z
- **提交信息**: [Bugfix] Route Qwen3-Omni Thinker configs through native MRv2 speculative speech (#12611)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [968b88f](https://github.com/vllm-project/vllm-omni/commit/968b88ff57fdeccecb6266d8dba1f25962604b20)

- **作者**: Anjie Hou
- **时间**: 2026-12-21T15:16:15Z
- **提交信息**: [Core][Diffusion] Align weight backend and runtime names with the configuration API (RFC 01-8) (#12373)

### [b0984ac](https://github.com/vllm-project/vllm-omni/commit/b0984ac0fec1678ad66cb1dc4ee12402f6316833)

- **作者**: amy-why-3459
- **时间**: 2026-12-21T15:12:12Z
- **提交信息**: [Frontend] Remove the /v1/duplex WebSocket alias (#12697)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [7ed6eef](https://github.com/vllm-project/vllm-omni/commit/7ed6eef3d09238ee26595b6e79e39535310734e2)

- **作者**: 최재영
- **时间**: 2026-12-21T12:52:36Z
- **提交信息**: [Bugfix][Qwen2.5-Omni] Align audio-in-video M-RoPE positions with HF (#11751)

Signed-off-by: Jaeyeong Choi <144660874+Jaeyeong-CHOI@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [f5be08a](https://github.com/vllm-project/vllm-omni/commit/f5be08a1fdde337c9b7de9898bf9bceb4a0942fa)

- **作者**: Li Ningke
- **时间**: 2026-12-21T12:46:12Z
- **提交信息**: [CI/Build] Parametrize near-duplicate tests in `tests/diffusion/model_loader/test_diffusers_loader.py` (#12034)

Signed-off-by: Ningke-Li <lnk_01@126.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [8d35b4c](https://github.com/vllm-project/vllm-omni/commit/8d35b4cf2a93ced71348098f4b793bd5fdbe330a)

- **作者**: Lisa W.
- **时间**: 2026-12-21T12:32:24Z
- **提交信息**: [Bugfix][Diffusion] Break MiniMax-H3 VAE graph cycle and pause GC during diffusion CUDA graph capture (#12592)

Signed-off-by: Lisa W. <44722468+lisawocado@users.noreply.github.com>
Co-authored-by: Gao Han <hgaoaf@connect.ust.hk>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [d3243b4](https://github.com/vllm-project/vllm-omni/commit/d3243b4be656ae30b1fc97c54d41cffb9bf4ed3a)

- **作者**: Wang Qiankun
- **时间**: 2026-12-21T10:58:16Z
- **提交信息**: [CI/Build] Warm up mixed-length batches before the Qwen-Image-2.1 single-GPU sweep (#12615)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>

### [610c661](https://github.com/vllm-project/vllm-omni/commit/610c661e936aec54e61addbf5a8af645bae0a46d)

- **作者**: Li Ningke
- **时间**: 2026-12-21T09:59:23Z
- **提交信息**: [CI/Build] Deduplicate the `send_audio_*` request helpers in `tests/helpers/client.py` (#12074)

Signed-off-by: Ningke-Li <lnk_01@126.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [85cfe66](https://github.com/vllm-project/vllm-omni/commit/85cfe66c2827bf84fafb3ec887dbc5c4b3d4de75)

- **作者**: shijia-10
- **时间**: 2026-12-21T03:57:20Z
- **提交信息**: [Hardware][Ascend] Fuse MAGI-2 QKV post-processing with Triton (#12328)

Signed-off-by: shijia10 <310049366+shijia-10@users.noreply.github.com>
Signed-off-by: shijia-10 <310049366+shijia-10@users.noreply.github.com>

### [ddac7be](https://github.com/vllm-project/vllm-omni/commit/ddac7be129ad792780e4b4251ce073942d3dec53)

- **作者**: NATURE
- **时间**: 2026-12-21T02:44:47Z
- **提交信息**: [Model] Add opt-in DFlash decoding for the AURA v2 thinker (#12606)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [88985a5](https://github.com/vllm-project/vllm-omni/commit/88985a58f202837c338876a1df2c3a3a9b7ab392)

- **作者**: psv666
- **时间**: 2026-12-21T02:35:02Z
- **提交信息**: [optimization] Stabilize Qwen3-Omni asynchronous video history compression (#11730)

Signed-off-by: psv666 <2693925048@qq.com>

### [4e0aea9](https://github.com/vllm-project/vllm-omni/commit/4e0aea9e5b75577a4c91145f5e7baca09540b217)

- **作者**: psv666
- **时间**: 2026-12-21T02:05:41Z
- **提交信息**: [Hardware][Ascend] Warm up the Qwen3-Omni audio encoder before serving on NPU (#12249)

Signed-off-by: psv666 <2693925048@qq.com>

### [36509de](https://github.com/vllm-project/vllm-omni/commit/36509dedd5d361364ce170b8f082b4e38f822272)

- **作者**: WeiQing Chen
- **时间**: 2026-12-21T01:49:47Z
- **提交信息**: [Doc] Update vLLM-Omni WeChat QR code (#12682)

Signed-off-by: David Chen <530634352@qq.com>

---
