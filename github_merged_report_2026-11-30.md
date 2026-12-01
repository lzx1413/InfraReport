# GitHub Stars 合并报告 - 2026-11-30

**合并日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库数量**: 12

## 目录

1. [ByteDance-Seed/VeOmni](#ByteDance-Seed-VeOmni)
2. [ModelTC/LightX2V](#ModelTC-LightX2V)
3. [aigc-apps/VideoX-Fun](#aigc-apps-VideoX-Fun)
4. [flashinfer-ai/flashinfer](#flashinfer-ai-flashinfer)
5. [hao-ai-lab/FastVideo](#hao-ai-lab-FastVideo)
6. [huggingface/diffusers](#huggingface-diffusers)
7. [modelscope/DiffSynth-Engine](#modelscope-DiffSynth-Engine)
8. [modelscope/DiffSynth-Studio](#modelscope-DiffSynth-Studio)
9. [sgl-project/sglang](#sgl-project-sglang)
10. [vipshop/cache-dit](#vipshop-cache-dit)
11. [vllm-project/vllm](#vllm-project-vllm)
12. [vllm-project/vllm-omni](#vllm-project-vllm-omni)

---

<a id="ByteDance-Seed-VeOmni"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2315
- **最后更新**: 2026-12-01T01:08:23Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 2
- **主要提交者**: Coach257, Zeren Chen

## AI分析总结

## 1. 主要更新类型

- **性能优化**：DSA TileLang 分桶策略、DeepGEMM MoE 专家并行（EP）dispatch 优化、Muon 优化器 CPU 状态卸载。
- **功能新增**：SeedOmni 框架对 Qwen3-Omni 的支持、统一的 veomni_eager 注意力实现。
- **Bug 修复**：多源数据集重置时子数据集 epoch 未正确推进的问题。
- **重构**：将 eager attention 归一为统一实现，并与 Ulysses 序列并行（SP）集成。

## 2. 关键变更点及与项目整体方向的关系

- **MoE 与算子层优化**（提交 1、3）：针对大模型训练中的算子调度（TileLang/DeepGEMM）和显存占用（Muon 状态卸载）进行底层优化，直接服务于 README 中"Model-Centric Distributed Recipe Zoo"的分布式训练目标——让配方（recipe）更高效、更省内存。
- **模型生态扩展**（提交 2）：接入 Qwen3-Omni，是"Scaling Any Modality"愿景的具体落地，扩大了 VeOmni 可训练的多模态模型覆盖面。
- **训练稳定性与统一性**（提交 4、5）：修复数据流 bug 保障多源训练正确性；统一 eager attention 实现减少代码分叉，使分布式策略（Ulysses SP）与注意力实现解耦、可组合。

## 3. 对项目的影响和潜在意义

- 性能优化直接降低大规模 MoE 训练的算力与显存门槛，提升 recipe 的实用性。
- Qwen3-Omni 支持增强了项目对社区主流多模态模型的兼容性，有利于生态采用。
- 数据修复和 attention 统一提升了训练正确性与代码可维护性，为后续并行策略扩展打基础。
- 多条提交带 Cursor 协作署名，体现 AI 辅助开发流程在该项目中的常态化。

## 4. 值得关注的技术点

- **TileLang 分桶 + DeepGEMM EP dispatch**：结合高级算子语言与专用 GEMM 库优化 MoE 专家并行通信-计算重叠。
- **Muon CPU state_offload**：将二阶优化器状态外置，是大模型训练中显存优化的实用技巧。
- **Ulysses SP 与 veomni_eager 融合**：长序列并行下的注意力统一实现，对多模态长上下文训练尤为重要。
- **多源数据 epoch 推进**：细节上影响多模态数据混合训练的正确性。

## 5. 对项目发展的整体影响

这批提交在性能、生态、稳定性三条线上同步推进，既强化了 VeOmni 作为分布式多模态训练配方库的核心竞争力（更快的 MoE 训练、更省的优化器显存），又通过接入 Qwen3-Omni 扩大了"Any Modality"的模型版图，同时以 attention 统一和数据修复夯实工程基础。整体来看，项目正从"框架搭建期"迈向"性能打磨与生态扩展期"，为论文（arXiv:2508.02317）所宣称的可扩展多模态训练能力提供了持续的工程验证，有助于吸引更多研究者与生产用户采用其 recipe 进行大规模训练。

## 详细提交记录

### [3489a78](https://github.com/ByteDance-Seed/VeOmni/commit/3489a78b92c86776b9c49f4282a2e0ae275185f6)

- **作者**: Coach257
- **时间**: 2026-11-30T07:55:58Z
- **提交信息**: [ops, dist, perf] feat: optimize DSA TileLang bucketing and DeepGEMM MoE EP dispatch (#1507)

### [bfc3e87](https://github.com/ByteDance-Seed/VeOmni/commit/bfc3e87276f6033161ed47a3c55d26002918bea2)

- **作者**: Coach257
- **时间**: 2026-11-30T07:24:34Z
- **提交信息**: [omni, model, config, docs] feat: support Qwen3-Omni in SeedOmni (#1496)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [7ef8425](https://github.com/ByteDance-Seed/VeOmni/commit/7ef8425ec6fd54fe84fb9702ecafd5a235568a16)

- **作者**: Coach257
- **时间**: 2026-11-30T07:19:45Z
- **提交信息**: [optim, config] feat: support Muon CPU state_offload (#1510)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [e2267d4](https://github.com/ByteDance-Seed/VeOmni/commit/e2267d43db6d7f85ccff95583cececa0e91b9bb5)

- **作者**: Coach257
- **时间**: 2026-11-30T07:18:15Z
- **提交信息**: [data] fix: advance sub-dataset epoch on multisource reset (#1509)

### [efa29ff](https://github.com/ByteDance-Seed/VeOmni/commit/efa29ff7d872cd8ce43b84791ffd15fa21fa81d5)

- **作者**: Zeren Chen
- **时间**: 2026-11-30T06:10:40Z
- **提交信息**: [ops, model] feat: unify eager attention as veomni_eager with Ulysses SP (#1501)

Co-authored-by: Cursor <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3042
- **最后更新**: 2026-11-30T22:09:38Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 3
- **主要提交者**: STwangyingrui, Chernobyllight, Youyang Qu

## AI分析总结

# ModelTC/LightX2V 昨日提交分析（第 1/1 批，共 3 条）

## 1. 主要更新类型
- **功能新增**（主）：YingMusic-SVC 原生歌声转换（commit 1）；Qwen-Image-2.1 Turbo INT8 预量化推理支持（commit 3）
- **配置修复**（次）：RTX 4090D 预设隔离与默认值恢复（commit 2）
- 混合了性能优化（量化、CPU offload、编译 warmup）与文档更新（中英文使用文档、示例配置）

## 2. 关键变更点及与项目方向的关系
- **YingMusic-SVC**：通过 `model_cls=yingmusic` + `task=a2a` 接入 LightX2V 统一推理框架，复用项目既有的 DiT 架构、CLI/HTTP 推理、单卡与 TP2 并行、CPU block offload、编译 warmup 等通用基础设施——延续了 LightX2V 作为**多模态轻量推理平台**的"统一批量接入新模型"路线（沿用 YuE2 的外部示例数据约定）。
- **Qwen-Image-2.1 INT8**：新增 `int8-triton`（CUDA）和 `int8-rocm` 双后端加载器，保留 INT8 权重与 FP32 逐通道 scale，ROCm 还支持在线量化——体现项目对**跨平台（NVIDIA/AMD）量化推理**的持续投入。
- **4090D 预设**：对 #1747 的后续修正，为特定消费级显卡隔离配置，避免污染通用模型默认值。

## 3. 对项目的影响和潜在意义
- 项目能力从图像/视频生成扩展到**歌声转换音频任务**，进一步强化其"一站式轻量推理"的定位；三个提交共同覆盖了新模型接入、量化加速、硬件适配三个维度，说明项目处于活跃的功能扩张与生态打磨期。
- INT8 支持在 AMD ROCm 上把 gfx1151 首请求从 118 秒优化到 14.6 秒，显存从 29 GiB 降到 22.6 GiB，显著降低消费级硬件的部署门槛。

## 4. 值得关注的技术点
- **严格全检查点加载** + 前端（Whisper/RMVPE/CAMPPlus）与 BigVGAN vocoder 的完整声学管线封装
- 双精度策略：启动脚本固定 FP16 计算 + FP32 敏感算子，不依赖外部精度环境变量——提升可复现性
- **逐像素一致性验证**：INT8 输出与 BF16 输出逐像素比对、HTTP 输出与 CLI 输出逐样本匹配，质量回归验证非常严格
- 加载时一次性打包 INT8 权重的优化，消除推理期 packing 开销
- 预量化分片哈希、scale 合法性、投影维度对照 INT32 参考值的完整性校验

## 5. 对项目发展的影响
基于 README 可知 LightX2V 是 Apache 2.0 的轻量多模态推理库，强调多硬件（含 Docker、CUDA/ROCm）支持与中英文文档。这三个提交与项目主线高度一致：新模型接入遵循既有框架约定不改动根 README 和公共 launcher、量化面向多元硬件生态、每个 PR 附带详尽的环境与基准验证。整体上，项目正通过"低摩擦的新模型接入 + 跨平台量化 + 精细化硬件预设"三条线巩固其作为轻量推理枢纽的地位，本次更新进一步拓宽了音频模态边界并提升了 AMD 平台可用性。

## 详细提交记录

### [4106a8a](https://github.com/ModelTC/LightX2V/commit/4106a8a4d831021468475bb18e8929941633f04e)

- **作者**: Chernobyllight
- **时间**: 2026-11-30T12:47:09Z
- **提交信息**: feat: add native YingMusic-SVC inference (#1770)

Adds native YingMusic-SVC singing voice conversion through
`model_cls=yingmusic` and `task=a2a`, taking a source lead vocal and a
target reference and producing a 44.1 kHz mono vocal.

- Native DiT, length regulation, style-residual conditioning and Euler
sampling, with strict full-checkpoint loading and the
Whisper/RMVPE/CAMPPlus frontend and BigVGAN vocoder.
- CLI and HTTP inference, single GPU and TP2, CPU block offload, and
compilation with startup warmup.
- Three shared examples, English/Chinese usage documentation and
explicit Whisper asset filenames. Launchers use fixed FP16 compute and
FP32 sensitive operations without requiring precision exports in the
invoking shell.
- Data-only presets are kept in the example repository; inference
defaults stay in deployment JSON. The shared sample helper applies the
third example's +2-semitone control.

Example data: https://github.com/ModelTC/lightx2v_examples/pull/4. Place
the `lightx2v_examples` checkout beside LightX2V and set the two path
variables at the top of the launch script, following the YuE2
convention.

Validation:
- Final PR code and example data: a 100-step single-GPU run with Python
3.11, Torch 2.8.0+cu128 and transformers 5.15.0, with no external
precision or thread-count exports; finite 31.997-second output at 44.1
kHz.
- Single-GPU/TP2 100-step inference and HTTP submit/poll/download tested
in the same runtime; HTTP decoded samples exactly match single-GPU CLI
output.
- CPU offload and compile/warmup tested with Torch 2.10.0+cu128 and
transformers 4.57.6, including consecutive requests and per-mode PCM
regression comparisons.
- All shell scripts pass `bash -n`; full `pre-commit run --all-files`
passes.

This change leaves the repository-root READMEs, dependency
configuration, ignore rules and common launcher unchanged. Model
weights, generated outputs and local validation artifacts are not
included.

### [f3265dc](https://github.com/ModelTC/LightX2V/commit/f3265dcad6341738fe1e918c765c7ad05e5a179b)

- **作者**: STwangyingrui
- **时间**: 2026-11-30T08:40:04Z
- **提交信息**: fix(config): isolate RTX 4090D presets and restore model defaults (#1769)

This PR follows up on #1747 by adding dedicated RTX 4090D presets and
restoring the previous defaults for the general-purpose model
configurations.

### [acc30da](https://github.com/ModelTC/LightX2V/commit/acc30da4434bdbf6f3fc825a6ad68d53382d7c70)

- **作者**: Youyang Qu
- **时间**: 2026-11-30T06:06:17Z
- **提交信息**: Support Qwen-Image-2.1 Turbo prequantized INT8 on CUDA and ROCm (#1767)

Qwen-Image-2.1 can use the released Turbo INT8 transformer shards with
`int8-triton` on CUDA and `int8-rocm` on ROCm. Both loaders retain INT8
weights and FP32 per-output-channel scales. ROCm also accepts the
original BF16 input for online quantization. Includes single-GPU
configuration examples.

### Windows validation

Verified checkpoint revision `b572c2d129f1f440c1643e1be730ac1336f2d5d5`
on both machines. Checked both shard hashes, all 224 INT8 weight/scale
pairs, all three projection dimensions against INT32 references,
malformed scales and ROCm online quantization. Both platforms generated
two 512×512 images with the same prompt, seed 42 and eight Turbo steps.
Each platform's two INT8 images matched pixel for pixel.

| Windows GPU | BF16 first request | INT8 first request | INT8 second
request | Peak allocated by PyTorch, BF16 → INT8 |
|---|---:|---:|---:|---:|
| RTX 5090 Laptop / PyTorch 2.11 cu128 | 10.71 s | 12.57 s | 1.75 s |
15.83 → 22.59 GiB |
| Radeon 8060S / PyTorch 2.11 ROCm 7.14.1 | 12.17 s | 14.61 s | 11.86 s
| 29.15 → 22.66 GiB |

Timings exclude model initialization. The first CUDA INT8 image request
used a fresh Triton cache. The RTX BF16 baseline uses model-level
offload (3.93 s for its second 512×512 request). The original resident
DiT setup took 357.80 s and peaked at 29.08 GiB. Both phase-offloaded
BF16 images matched the resident BF16 image pixel for pixel. At
1024×1024 the phase-offloaded BF16 profile took 15.60 s and 12.24 s for
the first and second requests. RTX INT8 uses a resident DiT, so the RTX
columns compare different memory strategies. On gfx1151, packing the
INT8 weights once at load time reduced first/second request times from
118.78/115.61 seconds to 14.61/11.86 seconds. Both images matched their
pre-optimization outputs pixel for pixel. These measurements cover one
512×512 prompt on each machine. Mean absolute RGB pixel differences
versus each BF16 output were 2.63 and 9.00 on a 0–255 scale.

CUDA validation used matching CPython development files for the Windows
Triton compiler. On gfx1151, the Windows application’s math SDPA setting
was used for both precisions.

### Local block offload and regression validation

On Radeon 8060S, ordinary block offload with the official prequantized
checkpoint produced a 512×512 image pixel-identical to resident INT8 (8
steps, seed 42). CPU source blocks own the weights; the two accelerator
slots reuse their storage. The local acceptance suite exercised two
consecutive swaps, distinct per-token activation scales, and rank-local
checkpoint loading for row/column TP on CPU. All six tests passed on
ROCm; CUDA passed four applicable tests with two ROCm-only skips. TP
coverage simulates two ranks and does not require a distributed job.

---------

Co-authored-by: q6y6y6 <203597611+q6y6y6@users.noreply.github.com>

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2348
- **最后更新**: 2026-11-30T09:16:32Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7041
- **最后更新**: 2026-11-30T15:31:32Z

## 提交统计

- **昨日提交总数**: 15
- **提交者数量**: 14
- **主要提交者**: Bastian Hagedorn, roigarnettNvidia, Yuxian Qiu

## AI分析总结

# FlashInfer 昨日提交综合分析

## 一、主要更新
昨日共 15 个提交，分四类：
- **性能优化**：RTX PRO 5000（SM120）decode 调优；eager 采样器 host 开销从 13μs 降至 3μs；MoE EP 集成路径提速 5.7%；Prims-TS 多 token 解码跳过冗余 score masking，B300 上加速 1.10–1.16×；EPLB 映射融合入 MegaMoE staging 内核，BF16 路径由 4.98µs 降至 2.75µs。
- **功能新增**：SM107 MegaMoE 的 clamped ReLU² 激活与 SwiGLU alpha/beta 常量；Nemotron 3.5 Super NVFP4 KV Cache 的 Cake FMHA 路由，覆盖 MTP/base decode 与 prefill 三种几何；batch-invariant 注意力包装器的 CUDA Graph 支持；all_gather_rmsnorm_fp4_quantize 的 push-plane 通信模式。
- **Bug 修复**：1-CTA MLA decode cluster reduction 内存序；FP4 runner 模块级导入 CUTLASS DSL 引发的 cubin wheel 构建失败；TrtllmFp4RoutedRunner 缺失的 hidden-size 256 对齐校验；Stream-K tactic pool 的 FP4 调优缓存签名；测试夹具回归。
- **工程与文档**：GEMM 基准例程由 12 扩至 19 个，补齐 MoE 路由 GEMM、MXFP4 分组 GEMM、SVDQuant NVFP4 等公开 API 并按架构查询后端表；追踪器里程碑 #10000 的新闻条目。

## 二、关键变更与项目方向
工作同时推进三个维度：**硬件广度**（SM100/103/107/120、B300、Rubin）、**模型生态**（Nemotron 3.5 Super、MegaMoE、MiniMax-M3、DeepSeek v4.1）、**服务引擎对接**（vLLM/SGLang 的 CUDA Graph 与采样路径，以及框架自带双缓冲的协议扩展点）。项目正从注意力内核库演进为完整的推理基础设施。

## 三、影响与潜在意义
修复了两个可能造成**静默错误输出**的问题（NVFP4 256 对齐、cubin 构建），提升生产可用性；精确的微秒级基准数据体现对可量化回归的重视，有利于服务引擎延迟预算管理；benchmark 体系完善为新架构验证提供可靠基线；与框架的协议级互操作强化了其作为底层推理原语库的生态位。

## 四、值得关注的技术点
- **PTX 内存序**：`mbarrier.try_wait.parity` 默认 `.cta` scope 无法与对端 CTA 的 `.cluster` scope release 同步，需显式 `scope=CLUSTER` 并配合 `fence_sync_restrict(ACQUIRE)`，是分布式共享内存编程的经典陷阱。
- **编译期常量**：`fixed_seqlen_q` 使 mask 逻辑在编译期确定，配合 warp-uniform 描述符算术保持在 uniform datapath 上，体现 CuTe DSL"宿主端推理+设备端精简"的优化范式。
- **构建分层**：延迟导入与轻量描述符解耦，并添加阻断 CUTLASS 导入的回归测试，是可移植构建的良好实践。
- **push-plane 协议**：零哨兵、epoch 相位位、-0/+0 规范化等细节，与 GPU 原子操作和 PDL 语义深度耦合。
- **校验分层**：256 对齐检查未纳入共享的 `_validate_fp4_tensors`，因 Prims-TS 后端未必需要，体现跨后端语义差异的审慎态度。
- **内核选型**：NVFP4 几何下 trtllm-gen 标量参考内核 30 分钟未完成而被集成入 Cake，凸显内核选择对性能的决定性影响。

## 五、整体影响
围绕"High-Performance GPU Kernels for Inference"的定位，昨日提交呈现**性能压榨、覆盖面扩张、工程质量加固**三条主线，共同支撑项目作为推理加速基础设施的成熟度：既保持内核性能前沿，又降低集成方的接入风险，符合其向更广泛生产环境渗透的发展轨迹。

## 详细提交记录

### [134f00f](https://github.com/flashinfer-ai/flashinfer/commit/134f00fe8b30de6abeb6191410059639975a7cc4)

- **作者**: helen ngo
- **时间**: 2026-11-30T23:51:24Z
- **提交信息**: feat(moe_ep): support clamped squared ReLU in SM107 MegaMoE (#9729)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add `activation='clamped_relu2'` to the SM107 MXFP8 GenPhase path: `(16
* tanh(relu(x) / 16))²`, using hardware tanh. FC1 uses nongated weights
`[E, I, H]`; packing, intermediate storage, and FC2 geometry follow that
layout.

Supported with E4M3, BF16 combine, and one epilogue warpgroup.
Unsupported activation combinations fail during configuration. Existing
gated defaults are unchanged. GenPhase's existing
`schedule_policy=('decode', None)` is now available explicitly with
`work_id_mode='atomic_counter'`; scheduler defaults stay unchanged.

Full-model decode checks pass in an internal inference workload, with
exact graph/eager outputs. At one matched concurrency, this port is 5.7%
faster than the earlier integration after selecting its decode scheduler
and retaining fused input staging for padded scale rows.

Two integration fixes are included:

- Expose the existing GenPhase `decode` scheduler through the shim, so
callers can select it with `atomic_counter` and matching epilogue flag
batches instead of falling back to the grouped defaults.
- Keep fused input staging enabled when GenPhase pads scale rows. For
example, hidden width 768 has 24 logical scale columns in a 32-byte row;
the previous exact-width check sent this layout through Torch staging.
Passing the logical-column view preserves the padded stride and avoids
that fallback.

The EP4 regression covers the decode schedule and padded scale layout,
asserts that fused staging runs, and checks graph replay with changing
routes. Existing scheduler defaults are unchanged.

## 🔍 Related Issues

None.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually on all changed files with
`pre-commit run --files ...` and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe_ep/test_sm107_block_scaled_config.py
tests/moe_ep/test_sm107_block_scaled_weights.py
tests/moe_ep/test_sm107_clamped_relu2_genphase.py
tests/moe_ep/test_sm107_clamped_relu2_multirank.py
tests/moe_ep/test_sm107_genphase_kernel.py
tests/moe_ep/test_provider_package.py
tests/infra/test_sharding/test_test_path_scope.py`

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

Merged main at `560d7e296` and moved the provider edits to
`flashinfer/moe_ep/kernels/cutedsl_megamoe`; adapter changes now live in
`flashinfer/moe_ep/shims/sm107/cutedsl_megamoe`. Imports, package
integrity checks, and test references use the new layout. Post-merge
local checks: 26 passed, one compiler-dependent import check skipped;
provider hashes and changed-file pre-commit checks pass. Post-merge
SM107 validation at `71f2ec213`: 104 tests passed, plus two EP4 cases
passed on every rank. All eight full-model decode runs passed exact
graph/eager output checks. On the same node, the merged revision reduced
GPU-forward latency by 0.9–2.9% versus `ca19689b6` across four tested
concurrency points (two measured rounds per run, shortcut overlap
enabled). These are GPU-forward measurements, not serving throughput.

The EP4 test is registered with the multi-GPU runner and marked `gpu_4`.

Before the provider-layout merge (ca19689b6): 104 passed, plus two EP4
cases passed on all four ranks, checking all 65 rows per rank. This
includes 32 existing fused-staging checks across MX formats. The
committed activation coverage has two single-GPU graph configurations
and two EP4 configurations (grouped N64 and decode N128), plus focused
host checks. The decode EP4 case exercises padded scale rows and asserts
that fused staging is used. Both cases cover skewed/empty routes,
restoration, and zero-input replay.

Earlier one-off N256 graph probes passed with `phase_interleave`,
`atomic_counter`, `(2, 4)` epilogue flag batches, and both
routing-weight placements; these are not added to CI. Changed-file
pre-commit checks pass.

The provider changes are a direct vendored patch. Following #9819,
`export_manifest.json` records the final source hashes, and `VENDOR.md`
documents how to reapply the edits on a vendor refresh. The integrity
test checks the complete file inventory and hashes against that
manifest.



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added `clamped_relu2` activation support for eligible SM107 MXFP8 E4M3
GenPhase MoE configurations.
* Added explicit decode scheduling for supported GenPhase workloads,
with validation for compatible configurations and weight layouts.

* **Bug Fixes**
* Improved fused input staging for configurations with extra scale
columns.
* Corrected FC1 and intermediate-width handling for gated and nongated
activations.

* **Documentation**
* Documented activation requirements, supported configurations, and
decode scheduling behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Helen Ngo <helenn@nvidia.com>

### [e4270e7](https://github.com/flashinfer-ai/flashinfer/commit/e4270e7a04e6e01e037d9f4a1b930ebc7a22a4c3)

- **作者**: wuyaole
- **时间**: 2026-11-30T23:45:03Z
- **提交信息**: sm120: decode tuning for RTX PRO 5000 (#10163)

<!-- .github/pull_request_template.md -->

## 📌 Description

Combine the RTX PRO 5000 / SM120 decode-tuning work into one
reviewer-sized stack: a reproducible fixed-split benchmark, four
measured 110-SM paged MQA routes, and correct FP4 retuning when the
Stream-K tactic pool changes. The benchmark remains diagnostic only; it
does not change the default split policy. The routing and Stream-K
changes are independent and preserve existing behavior outside their
measured or explicitly enabled paths.

Integrated original PRs:

- **#9775** — adds the DSv4.1 FP8 fixed-split benchmark with numerical,
plan-selection, cold/warm timing, and CUDA Graph mutation checks.
- **#9778** — selects four existing paged FP8 MQA programs at measured
110-SM RTX PRO 5000 cells, with exact batch entries and no interpolation
or generated-CUDA edits.
- **#9941** — keys the SM12x FP4 tuning-cache signature on the effective
Stream-K policy so expanding the tactic pool retunes instead of reusing
a restricted winner; includes its cache-migration documentation
follow-up.

The four original commits are retained separately in this branch for
thematic review.

## 🔍 Related Issues

#9599, #6594, #9789, and the maintainer-suggested tactic-cache adoption
in #9289. This PR supersedes #9775, #9778, and #9941 without changing
their individual scopes.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] `pre-commit` tooling is available; the repository-pinned Ruff
0.12.8 checks were run directly.
- [ ] I have installed the hooks with `pre-commit install` (not needed
in the shared checkout).
- [x] Changed-file checks pass: `ruff check` and `ruff format --check`
on all four changed Python files. No full-repository formatting run.

## 🧪 Tests

- [x] Existing focused regressions and benchmark import checks cover the
integrated changes.
- [ ] The full repository test suite was not run.
- [ ] This PR requires **full-scope** CI, not targeted tests.

Suggested CI test targets:
`tests/cpu/gemm/test_sm120_fp4_stream_k_flag.py
tests/cpu/autotuner/test_autotuner_tactic_coverage.py
tests/experimental/test_cake_sm120_paged_mqa_device_routes.py
tests/gemm/test_mm_fp4.py`

### Integrated-head host verification (macOS, CPU only)

- `tests/cpu/gemm/test_sm120_fp4_stream_k_flag.py
tests/cpu/autotuner/test_autotuner_tactic_coverage.py`: **32 passed**.
- `tests/experimental/test_cake_sm120_paged_mqa_device_routes.py`: **17
passed, 155 skipped**; skips are CUDA launches on a host without CUDA.
This includes committed/synthetic catalog validation, immutable
programs, device-route well-formedness, the independent mirror, and
metadata atom accounting.
- `python -m py_compile
benchmarks/bench_sparse_mla_sm120_fixed_splits.py` and `python
benchmarks/bench_sparse_mla_sm120_fixed_splits.py --help`: passed.
- Ruff 0.12.8 check/format: four files clean. `git diff --check`: clean.
Every replayed commit has the same stable patch-id as its original
commit.
- Environment: Python 3.13.15, PyTorch 2.15.0, no CUDA device. Because
`nvidia-cutlass-dsl` is not installed locally, collection used a
test-only import shim for the unrelated `MoELayer`; no MoE code or GPU
behavior was executed or claimed.

### Original GPU evidence (not re-run on this stacked head)

- **From #9775, RTX PRO 5000:** the original full sweep recorded 480
timing rows, 120 passing numerical checks, and 12 passing mutated-input
CUDA Graph controls. At H64 / 16 tokens / footer, four splits reduced
cold-L2 eager latency from **65.15 to 51.58 µs** (about 21%); other
shapes favor native auto, so this is benchmark evidence rather than a
new dispatch default. A later reduced run at the original head passed 48
timing records, 24 numerical checks, and all 12 graph controls.
- **From #9778, RTX PRO 5000:** the four canonical cells measured
**1.056–1.108×** speedups; all 102 timing records had valid logits
bitwise equal to the generic route and passed the FP32 reference check.
The original head's release-JIT suite subsequently reported **172
passed**, including all committed routes, CUDA Graph replay, dynamic
one-shot execution, and parallel schedules.
- **From #9941, RTX PRO 5000:** after Stream-K was re-enabled, the
candidate profiled all **32** tactics instead of reusing the restricted
16-tactic winner, and actually measured all **16/16** newly admitted
Stream-K tactics both in process and after loading a restricted JSON
cache. Warm retune and serving/graph signature-call counts remained
zero. The original head's focused checks reported **8 host tests and 3
SM120 GPU tests passed**.

## 🔬 Experimental Track

- [x] This PR is **experimental**: it changes the existing experimental
SM120 paged MQA catalog and its tests. Tracking issue: #6594.
- [ ] Separate owner/graduation plan (this extends the existing family
tracked by @yyihuang; it adds no new experimental API).
- [x] Core changes are limited to the existing SM12x FP4 runner
signature; there is no new core entry point.
- [x] Existing tests under `tests/experimental/` were validated on the
intended hardware in #9778; the runnable benchmark from #9775 is
included.
- [x] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is added to `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`.
  - [x] **Test scope declared below.**

```experimental-tests
tests/experimental/test_cake_sm120_paged_mqa_device_routes.py
```

## Reviewer Notes

The commit order is benchmark (#9775), measured routes (#9778), then
Stream-K retuning and its documentation (#9941). No semantic conflicts
arose; the changes touch disjoint runtime paths. AI-assisted
integration, validation, and write-up; the original PRs contain the
detailed measurement methods and logs.

### Not covered

No GPU test was re-run on this integrated head, and the performance
figures above belong to the cited original PR runs, not a new
combined-head benchmark. Hosted CI and the full repository suite remain
pending. There is no whole-model serving or throughput result, no
latency claim for the Stream-K fix, no new default split policy, and no
RTX 5090 / PRO 6000 / GB10 coverage. Mega fusion, mixed-cache
arithmetic, pitched caches, legacy-route comparisons, and unmeasured
batch interpolation remain outside scope.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added support for the RTX PRO 5000 in the documented device routes,
including routing for 110-SM configurations.
* **Improvements**
* FP4 GEMM tactic selections now account for the stream-K setting, so
changing the setting can trigger retuning when tuning is enabled.
* **Documentation**
* Clarified how stream-K settings affect cached tactic selections,
including after cache reloads. Outside tuning, valid cached tactics
remain usable.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: wuyaole <112309453+LeslieWylie@users.noreply.github.com>
Co-authored-by: wuyaole <112309453+LeslieWylie@users.noreply.github.com>

### [96e6b48](https://github.com/flashinfer-ai/flashinfer/commit/96e6b488a2ae6befddd4de83e6199c215389b315)

- **作者**: Yuxian Qiu
- **时间**: 2026-11-30T23:44:56Z
- **提交信息**: test(prims-ts): fix the 1-CTA MLA task-cache host test after #9641 and #9846 (#9806)

<!-- .github/pull_request_template.md -->

## 📌 Description

#9641 passes `cp_rank=self.cp_rank` from the 1-CTA MLA task to
`runtime_seq_len_kv_from_task_cache`
(`mla_decode/throughput_latency_1cta/tasks.py`).
`test_native_task_cache_refreshes_for_each_work_tile` in
`tests/experimental/test_deepseek_v41_defaults_cpu.py` replaces that
function with a local stub, `visible_length`, that takes no `cp_rank`.
All 8 cases therefore fail on `main`:

```
TypeError: test_native_task_cache_refreshes_for_each_work_tile.<locals>.visible_length() got an unexpected keyword argument 'cp_rank'
```

The stub now accepts `cp_rank` as a keyword and asserts that the task
forwards its default rank, 0.

#9846 then added the `caches_visible_kv_end` property to the same task.
The `native_task` fixture strips every decorator so the task's methods
run without CuTe, which turns the property into a bound method that is
always true, so `get_domain` calls `cta_visible_kv_end`, which the
fixture doesn't define. With only the stub fixed, the 8 cases fail on
current `main` with:

```
NameError: name 'cta_visible_kv_end' is not defined
```

The fixture now keeps `@property` when it strips the DSL decorators, and
stubs the property's predicate with tile rows that share one K prefix.
This is a test-only change.

This PR was prepared with AI assistance (Claude Code) and reviewed by
the author.

## 🔍 Related Issues

- Fixes #9803.
- Regressions from #9641 and #9846.
- Found in the targeted CI run on #9647, where these 8 cases are the
only failures ([Targeted Unittest
(H100)](https://github.com/flashinfer-ai/flashinfer/actions/runs/44798137285/job/136503257219)).
They fail the same way on `main` without #9647.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

The hooks ran on the changed file and pass.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/experimental/test_deepseek_v41_defaults_cpu.py`

### Validation

`tests/experimental/test_deepseek_v41_defaults_cpu.py` is CPU-only. Full
file, Python 3.12, on `main` 4d5a6ce3:

| | `nvidia-cutlass-dsl` 4.8.0 | 4.9.0.dev1 |
|---|---|---|
| `main` | 8 failed (`TypeError`), 124 passed | 8 failed (`TypeError`),
124 passed |
| `main` with only the `cp_rank` stub | 8 failed (`NameError`), 124
passed | 8 failed (`NameError`), 124 passed |
| This PR | 132 passed | 132 passed |

`tests/experimental/test_deepseek_v41_cache.py` also passes on 4.8.0.
Merged with #9647, both files pass on both DSL versions (174 passed, 1
skipped).

## Reviewer Notes

#9647 will be rebased onto this fix once it merges, so its targeted run
can include this file again.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Updated test coverage for task decorator handling and KV-prefix
behavior.
  * Updated a test callback to accept and verify the CPU rank argument.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Yuxian Qiu <142763828+yuxianq@users.noreply.github.com>
Co-authored-by: qsang-nv <200703406+qsang-nv@users.noreply.github.com>

### [13f796c](https://github.com/flashinfer-ai/flashinfer/commit/13f796cf7d01db3718e5451841d98d44332d0c88)

- **作者**: Bastian Hagedorn
- **时间**: 2026-11-30T23:44:24Z
- **提交信息**: fix(prims_ts): acquire at cluster scope before reducing the split-KV partials in the 1-CTA MLA decode correction (#9875)

## 📌 Description


`flashinfer/attention/prims_ts/kernels/mla_decode/throughput_latency_1cta/resources/tmem_corr.py`
implements the cluster split-KV reduction of the 1-CTA MLA decode kernel
(`cluster_shape = [num_ctas_per_seq_kv, 1, 1]` when the split-KV profile
selects `use_cluster_reduction`). Each CTA of the cluster sends its
partial-O vectors and partial log-sum-exp values to the CTA that owns
the reduction slice with
`st.async.shared::cluster.mbarrier::complete_tx::bytes`
(`_store_partial_o_to_cluster_smem`,
`_store_partial_lse_to_cluster_smem`), crediting the owner's
`_cluster_reduction_barrier` through `mapa`. The owner waits in
`_cluster_wait_transaction_barrier` with
`prims.mbarrier_try_wait_parity(self._cluster_reduction_barrier, 0,
...)`, publishes lane 0's wait to the 128 correction lanes with a named
barrier, and then reduces the peer-written partials from its local
shared memory.

`prims.mbarrier_try_wait_parity` without a `scope` argument emits
`mbarrier.try_wait.parity` at the default `.cta` scope. The completing
operation is a release at `.cluster` scope performed by a **peer CTA's
thread** (PTX ISA, `st.async`: the complete-tx operation on the mbarrier
has `.release` semantics at `.cluster` scope). Under the PTX memory
model a release and an acquire synchronize only if each specifies a
scope that includes the thread executing the other. A `.cta`-scope
acquire does not include a thread of another CTA, so the owner's reads
of the partials have no happens-before edge to the peers' stores. The
named barrier that follows is CTA scope and does not widen the acquire.

**Change**: the two try-waits in `_cluster_wait_transaction_barrier`
(the probe with `time_limit=0` and lane 0's polling loop) pass
`scope=prims.MBarrierScope.CLUSTER, order=prims.MemOrder.RELAXED`, and
one `prims.fence_sync_restrict(prims.MemOrder.ACQUIRE)` follows the
loop, before the named barrier. This is the acquire pattern the ISA
gives for a remote complete-tx and the form the FMHA decode correction
uses since #9224; a scoped acquire on every try-wait would invalidate L1
on each poll. Nothing else changes. Configurations without the cluster
reduction (`split_kv == 1`, the keeps-MMA-AB profiles,
`reduction_mode="gmem_separate"`) are not affected.

No wrong result has been observed, and none is expected on current
parts: payload and complete-tx travel together on the DSMEM path. The
ISA does not promise that ordering, which is why #9224, #7443, #8853 and
#8856 made the same change for the FMHA decode correction and the
split-K mailboxes. Cost: one
`fence.acquire.sync_restrict::shared::cluster.cluster` per owner CTA and
reduction.

## Compile check

The kernel was compiled for `sm_100a` (CPU only) in a configuration that
selects the cluster reduction (16 heads, batch 8, max_kv_len 8192, bf16,
dense: profile `h16_splitkv`, `use_cluster_reduction=1`,
`num_ctas_per_seq_kv=16`), from the vendored copy of this tree in
TensorRT-LLM whose `_cluster_wait_transaction_barrier` is byte-identical
to this file's. Before the change the NVVM IR has the two try-waits of
the wait (probe and loop, inlined at both call sites) as
`mbarrier.try_wait.parity` with no scope or order; after it they carry
`order = relaxed, scope = cluster` and one `fence.sync_restrict
<acquire>` follows each loop. The 25 `st.async ... complete_tx` stores
and the rest of the kernel are unchanged. Not run on hardware.

## 🔍 Related Issues

#9224 (the same wait in the FMHA decode correction,
`kernels/fmha_decode/fmha_decode_resources/tmem_corr.py`), #7443, #8853,
#8856 (cluster-scope acquire on peer-completed mailbox barriers in the
split-K GEMMs). The vendored copy of this file in TensorRT-LLM is
updated by NVIDIA/TensorRT-LLM#22789, which pins this change on top of
NVIDIA/TensorRT-LLM#21852.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (ruff format + ruff check and codespell
on the changed file; mypy not run.)

## 🧪 Tests

- [ ] Tests have been added or updated as needed. (Not applicable:
memory-model conformance, no observable failure to test for.)
- [ ] All tests are passing (`unittest`, etc.). (Draft; not run on CI
yet. The change is limited to the `scope` / `order` keywords of two
existing `prims.mbarrier_try_wait_parity` calls and one added fence.)
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets:
`tests/attention/test_attention_ts_mla_decode.py`,
`tests/attention/test_prims_ts_decode_backend.py`

## Reviewer Notes

The change is the two `scope=` / `order=` additions, one fence and a
comment. `prims.MBarrierScope.CLUSTER` with `prims.MemOrder.RELAXED`
lowers to `mbarrier.try_wait.parity.relaxed.cluster`, and
`prims.fence_sync_restrict(ACQUIRE)` to
`fence.acquire.sync_restrict::shared::cluster.cluster`, the same
instructions #9224 emits in the FMHA decode correction.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved coordination during attention decoding so processing waits
for distributed memory updates to complete before using their results.
This helps keep subsequent operations consistent when work is shared
across processing units. No user-facing controls or workflows have
changed.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Signed-off-by: Bastian Hagedorn <bhagedorn@nvidia.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [def0599](https://github.com/flashinfer-ai/flashinfer/commit/def059972255f00f5b688e09f64d5b5a9560f8ea)

- **作者**: tlysanhuo
- **时间**: 2026-11-30T22:36:39Z
- **提交信息**: perf(sampling): reduce eager generator reservation overhead (#9308)

<!-- .github/pull_request_template.md -->

## 📌 Description

Eager sampling currently allocates, unpacks, and reconstructs a CPU
RNG-state tensor for every reservation. Use `initial_seed()` /
`get_offset()` / `set_offset()` under the existing lock to reduce this
host cost. CUDA Graph capture keeps the state-tensor path because
PyTorch forbids scalar offset access during capture; signed seed bits,
offset rounding, and int64 boundary/overflow behavior are preserved.

Replace the redundant tensor-only Graph test with capture/replay
coverage through `generator=` and the default generator across eight
public samplers (including chain speculative sampling), with
low/high-bit seeds. Add eager output and full-state equivalence checks.
The measurements below compare the original helper with this change in
the same process; the temporary comparison script is retained in the
original PR commit linked below.

**H100 80GB, PyTorch 2.14.0+cu130, CUDA 13.0,
`torch.inference_mode()`**; median of 9 alternating-order rounds × 400
calls after 50 warmups:

| Measurement | Before (μs) | After (μs) |
|---|---:|---:|
| Reservation host time, explicit Generator | 13.44 | 3.10 |
| Reservation host time, default Generator | 13.55 | 3.36 |
| Completed `sampling_from_probs`, B=1, V=32000, default Generator |
36.76 | 24.71 |
| Completed `sampling_from_logits`, B=1, V=32000, default Generator |
33.18 | 21.15 |
| Completed joint top-k/top-p, B=128, V=128256, default Generator |
314.64 | 312.96 |
| Completed `sampling_from_logits`, B=32, V=128256, default Generator |
58.31 | 63.54 |

Completed time includes enqueue and a synchronization per round,
amortized over its calls. GPUs were shared: GPU-limited timings
fluctuate, including the slower case shown above. This is a
host-overhead improvement; these results do not establish a general
GPU-limited or model-throughput speedup. The smaller-vocabulary
host-bound improvements also reproduced on a second H100.

```bash
git show 1dab1fc018963858c975dd5e695784362e6199e0:benchmarks/bench_sampling_rng.py > /tmp/flashinfer-bench-sampling-rng.py
PYTHONPATH=. python /tmp/flashinfer-bench-sampling-rng.py --batch-sizes 1 32 128 --vocab-sizes 32000 128256 --warmup 50 --rounds 9 --iterations 400
```

The [archived comparison
script](https://github.com/flashinfer-ai/flashinfer/blob/1dab1fc018963858c975dd5e695784362e6199e0/benchmarks/bench_sampling_rng.py)
emits host and completed times plus every raw round. The command above
runs from a checkout of this PR (which contains the original commit).
Per review, this temporary baseline is not added to the maintained
benchmark suite. Measurements were taken at `1dab1fc01896`; the
production helper is unchanged by the CI-test follow-up.

## 🔍 Related Issues

Follow-up to #9148, specifically the maintainer suggestions on [scalar
reservation](https://github.com/flashinfer-ai/flashinfer/pull/9148#discussion_r4515205025)
and [Generator Graph
coverage](https://github.com/flashinfer-ai/flashinfer/pull/9148#discussion_r4515205040).

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.). (Targeted tests listed
below.)
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/utils/test_sampling_seed_offset.py
tests/utils/test_sampling_rng_threaded.py tests/utils/test_sampling.py`

Validation on H100:

```bash
python -m pytest tests/utils/test_sampling_seed_offset.py tests/utils/test_sampling_rng_threaded.py -q
# 382 passed
python -m pytest tests/utils/test_sampling.py -k 'get_seed_and_offset or chain_speculative_sampling_reserves_current_range' -q
# 5 passed
pre-commit run --files flashinfer/sampling.py tests/utils/test_sampling_seed_offset.py tests/utils/test_sampling_rng_threaded.py
# passed (including mypy and Ruff)
```

With two H100s visible and device 1 current, the Generator/threaded
subset also passed (128 tests). A separate check reserved from device-1
generators with device 0 current and verified the device-0 RNG was
unchanged. The 32 new Graph tests pass with the original state-tensor
helper and fail with a naive scalar-only replacement at `get_offset()`
during capture. No full-repository or other-GPU-architecture suite was
run; the all-files hook and hook-install checkboxes above are
intentionally unchecked.

CI compatibility follow-up: PyTorch 2.13 (the CUDA 12.9 lane) requires
an explicitly supplied generator to be registered with the graph before
capture. The test now calls `graph.register_generator_state(generator)`
for that case; the default-generator path and production helper are
unchanged.

Local H100 checks with the same Python test dependencies:

- **PyTorch 2.13.0+cu129 / nvcc 12.9.86:** the pre-fix Graph test
reproduces **16 failures / 16 passes**, with all failures reporting
`Generator not registered with the capturing graph`. With registration,
the complete two-file suite above passes **382 tests**.
- **PyTorch 2.14.0+cu130 / nvcc 13.0.88:** the complete two-file suite
passes **382 tests** with registration.
- The temporary benchmark file has been removed from the PR diff per
review. Its original command, archived source link and measured results
are retained above.

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

The capture fallback preserves the existing behavior; this is not a
claim of a newly fixed Graph bug. The lock still serializes only
reservations through FlashInfer, not unrelated PyTorch RNG mutations.
The state-tensor fallback at signed-offset boundaries is intentional:
switching unconditionally to unsigned scalar offsets would change
existing overflow/wraparound behavior.

AI-assisted implementation, testing, and self-review with Codex.




<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved generator-backed sampling consistency with PyTorch seed and
offset state, including during CUDA graph capture and replay.
* Preserved generator state when offset reservations exceed supported
bounds.
* **Tests**
* Expanded coverage for generator reservations, boundary values,
overflow handling, CUDA graph capture and replay, and sampling against
explicit seed and offset inputs.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: tly <2200895168@qq.com>
Co-authored-by: Brian K. Ryu <43616432+bkryu@users.noreply.github.com>

### [f61dce8](https://github.com/flashinfer-ai/flashinfer/commit/f61dce827b9e80e9c92a9c422248d44857e6ce27)

- **作者**: roigarnettNvidia
- **时间**: 2026-11-30T22:36:14Z
- **提交信息**: feat(attention): Cake routes for Nemotron 3.5 Super with an NVFP4 KV cache (#9854)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add two routes to the Cake FMHA backend, `decode_super_nvfp4` and
`context_super_nvfp4`, for the attention geometry of Nemotron 3.5 Super
with an NVFP4 KV cache on SM100. They are taken by `backend="cake"` of
`trtllm_batch_decode_with_kv_cache` and
`trtllm_batch_context_with_kv_cache`. Every call with that geometry
takes one of them and runs on one of three new kernels or on
`trtllm-gen`. All other calls, and every other backend, are unchanged.

**Geometry.**
- FP8 E4M3 query; NVFP4 K/V with FP8 E4M3 block scales (`kv_cache_sf`).
- 32 query heads, 2 KV heads, head dimension 128.
- 128-token pages (`NHD` input is copied to `HND` first, as for
`trtllm-gen`).
- Compute capability 10.0 (`sm_100a`) only. SM103 calls keep Cake's
existing routes.

**Kernels.** The kernels were generated with Kernel Factory, then
integrated and cleaned up by hand. They ship as CUDA source in
`csrc/cake_fmha_super_nvfp4/`, are built by FlashInfer's JIT, and are
registered for AOT on `sm_100a` with CUDA 13.0 or newer. No cubins are
added. They serve causal dense attention with FP8 output (no sliding
window, sinks, LSE output, NVFP4 output, skip-softmax or block-sparse
attention).

| Kernel | Stage | Serves |
|---|---|---|
| `mtp` | decode | 2, 4, 6 or 8 query tokens per request (uniform), up
to 256 requests |
| `base` | decode | 1, 3 or 5 query tokens per request, or ragged query
lengths (one token at a time) |
| `prefill` | context | one request, up to 32768 query tokens |

**Why trtllm-gen inside Cake.** For this geometry, Cake's existing
fallback is `compat_v1`, a scalar reference kernel (one CTA per query
token and head, one key at a time). It is far too slow for this model:
one decode call at batch 256, 8 query tokens and 1M KV did not finish
within a 30-minute job on GB200, where the `mtp` kernel takes 21.3 ms.
So every call with the geometry takes the new routes, and the ones the
kernels do not serve run on the `trtllm-gen` FMHA kernels instead. Two
Cake ops already run non-Cake kernels under `backend="cake"`: mamba
`selective_state_update` (#4616) and bgmv MoE (#5809).

**Routing.** The kernel is a function of the call's shape and of how the
module was built (`select_decode_kernel` and `select_prefill_kernel` in
`flashinfer/cake_fmha_super_nvfp4.py`). The first match wins, and
everything not listed runs on `trtllm-gen`.

| Case | Kernel |
|---|---|
| Longest KV ≤ 8192 tokens (decode or prefill) | `trtllm-gen` |
| Any feature beyond causal dense attention with FP8 output |
`trtllm-gen` |
| Decode, > 8 query tokens or > 256 requests | `trtllm-gen` |
| Decode with `cum_seq_lens_q`, longest request 2 / 4 / 6 / 8 tokens |
`trtllm-gen` |
| Decode with `cum_seq_lens_q`, longest request 1 / 3 / 5 tokens |
`base` (one token at a time) |
| Decode, 6 query tokens, ≤ 2 requests | `mtp` |
| Decode, 6 query tokens with > 2 requests, or 7 query tokens |
`trtllm-gen` |
| Decode, 2 / 4 / 8 query tokens | `mtp` |
| Decode, 1 / 3 / 5 query tokens | `base` |
| Prefill, 1 request, ≤ 32768 query tokens, KV > 8192 | `prefill` |

- **Where the thresholds come from.** They were measured against
`trtllm-gen` on GB200 (152 SMs) and apply to every SM100 device.
- **Builds without the fused FP4 multiply (CUDA 13.0–13.3).** Decode
goes to the kernels only where a 13.0 build was measured clearly faster
(`NON_FUSED_DECODE_ROUTES`). Prefill routing is the same on every build.
- **Calls with `cum_seq_lens_q` count as ragged,** even when every
request has the same length: a CUDA graph captured from such a call
replays whatever offsets the buffer holds then.
- **No call the kernel would decline is sent to it.** Before choosing a
kernel, route selection asks the module whether it accepts the call
(`super_nvfp4_decode_reason` / `super_nvfp4_prefill_reason`: the checks
a launch makes, without launching). A call it would decline, such as a
too-small workspace or misaligned tensors, runs on `trtllm-gen`. A
launch that still declines raises.
- **Fallback results.** A call routed to `trtllm-gen` returns exactly
what `backend="trtllm-gen"` returns (tested byte for byte).
- **No usable build.** If the module fails to build (for example a
toolkit older than 13.0), it logs one error and every call with the
geometry runs on `trtllm-gen`.

**CUDA toolkit.** 13.0 minimum, 13.4 or newer recommended. From 13.4 the
decode kernels dequantize NVFP4 with the fused `E2M1 x E4M3` multiply;
13.0–13.3 compile a bit-identical FP16 sequence instead (checked
exhaustively over all FP4 words and scale bytes), which makes decode
about 1.25–1.4x slower at 16 or more requests. Prefill does not depend
on the toolkit.

**Prefill workspace.** The prefill kernel first dequantizes every
visible NVFP4 page into `workspace_buffer` as FP8: 64 KiB per 128-token
page plus a fixed 72 MiB, which is 584 MiB for a 1M-token KV.
`flashinfer.cake_fmha_super_nvfp4.prefill_workspace_bytes(max_kv_len)`
returns the size without loading the module. A smaller workspace is not
an error: the call runs on `trtllm-gen`. Decode needs at most about 43
MiB on 152 SMs.

**Files.**
- New: `csrc/cake_fmha_super_nvfp4/` (kernels, launchers, TVM-FFI
bindings, host-side plans and checks);
`flashinfer/cake_fmha_super_nvfp4.py` (routing and launch);
`flashinfer/jit/cake_fmha_super_nvfp4.py` (JIT spec).
- `flashinfer/cake_fmha.py`:
  - the two route components;
- `CakeFmhaSuperNvfp4Module` and `CakeFmhaSuperNvfp4TrtllmGenModule`,
which serve Cake's `cake_paged_attention_decode` /
`cake_paged_attention_context` interfaces with the new kernels and with
`trtllm-gen`;
- `select_cake_fmha_decode_route` gains optional `max_q_len` and `mask`,
and `select_cake_fmha_context_route` gains optional `use_fp16_softmax`
and `uses_spcompress`;
- `CakeFmhaContextRoute` gains `reads_device_scales` (the route takes
device scales with no host read) and `super_nvfp4_kernel`;
`CakeFmhaDecodeRoute` gains `super_nvfp4_kernel`.
- `flashinfer/decode.py`, `flashinfer/prefill.py`: pass the new selector
arguments; the context path converts device scales on the host only for
routes without `reads_device_scales`.
- `flashinfer/aot.py`: registers the module. `docs/api/cake_fmha.rst`:
describes the routes.
- `benchmarks/`: `--backends cake` for
`BatchDecodeWithPagedKVCacheWrapper` and
`BatchPrefillWithPagedKVCacheWrapper`, limited to this geometry, with
two sample lines.
- Tests: `tests/attention/test_cake_fmha_super_nvfp4.py` (GPU),
`tests/cpu/attention/test_cake_fmha_super_nvfp4_routing.py` (CPU).

**Compatibility.** No public API is removed or renamed. The selector
arguments and route fields are optional additions. Behaviour changes
only for `backend="cake"` calls with this geometry on SM100, which ran
on `compat_v1` before.

### Performance

**`flashinfer_benchmark.py`.** This branch on GB200, CUDA 13.4.1 build,
`--refcheck` against `trtllm-gen` with no mismatches. The baseline is
`trtllm-native`: the same API call with `backend="trtllm-gen"`. Median
of 30 iterations, in µs.

| Case | Served by | `trtllm-native` | `cake` | Speedup |
|---|---|---:|---:|---:|
| decode q 2, batch 32, KV 32K | `mtp` | 99.8 | 58.8 | 1.70x |
| decode q 4, batch 32, KV 32K | `mtp` | 100.5 | 63.7 | 1.58x |
| decode q 8, batch 32, KV 32K | `mtp` | 141.6 | 101.9 | 1.39x |
| decode q 1, batch 32, KV 32K | `base` | 76.8 | 59.4 | 1.29x |
| decode q 3, batch 32, KV 32K | `base` | 99.8 | 90.8 | 1.10x |
| decode q 5, batch 32, KV 32K | `base` | 139.7 | 119.9 | 1.17x |
| prefill batch 1, q 16384, KV 17408 | `prefill` | 1500.7 | 1341.2 |
1.12x |
| prefill batch 1, q 8192, KV 139264 | `prefill` | 9819.2 | 8889.3 |
1.10x |

The two sample lines in `benchmarks/samples/sample_testlist.txt` are the
first prefill and decode cases; each other case differs only in `--s_qo`
and `--s_kv`:

```sh
cd benchmarks
python3 flashinfer_benchmark.py --routine BatchDecodeWithPagedKVCacheWrapper --backends trtllm-gen trtllm-native cake \
  --page_size 128 --batch_size 32 --s_qo 2 --s_kv 32768 --num_qo_heads 32 --num_kv_heads 2 \
  --head_dim_qk 128 --head_dim_vo 128 --q_dtype fp8_e4m3 --kv_dtype nvfp4 --out_dtype fp8_e4m3 --refcheck
```

**Kernel microbenchmarks.** Measured on an earlier revision with the
same kernels and routing. GB200 (152 SMs), 740 points: decode batch
{1..256, powers of 2} x q {1..8} x KV {1K..1M}, and prefill of one
request, prefix {1K, 128K, 256K, 512K, 1M} x chunk {1K, 8K, 16K, 32K}.
Median of 100 samples after 20 warm-ups; speedup is the `trtllm-gen`
median over the new median. Node-to-node noise is about ±4%.

| Kernel (CUDA 13.4 build) | Points | Geomean | Points < 1.0 |
|---|---:|---:|---:|
| `mtp` decode | 203 | 1.47x | 4 |
| `base` decode | 189 | 1.28x | 13 |
| `prefill` | 19 | 1.17x | 0 |
| all points routed to the new kernels | 411 | 1.36x | 17 |
| all 740 points (fallbacks included) | 740 | 1.19x | |

| Longest KV | 16K | 32K | 64K | 128K | 256K | 512K | 1M |
|---|---:|---:|---:|---:|---:|---:|---:|
| `mtp` | 1.29 | 1.37 | 1.43 | 1.52 | 1.55 | 1.57 | 1.59 |
| `base` | 1.07 | 1.19 | 1.26 | 1.33 | 1.35 | 1.37 | 1.39 |

The routed points below 1.0 were accepted rather than adding more rules:
`base` at KV 16K with q 3 / 5 (0.87–0.98), `mtp` with q 6 at batch 1–2
and KV 512K–1M (0.92–0.98), `mtp` at KV 16K, batch 4, q 8 (0.96).

**End to end (vLLM).** Nemotron 3.5 Super NVFP4 with an NVFP4 KV cache
on one GB200 (TP 1, max model length 1M), AgentX multi-turn workload, 1
h per point at 1–64 sessions with MTP 1 / 3 / 7, dummy weights with
synthetic MTP acceptance. The two arms differ only in the attention
backend. Each point ran once per arm, so run-to-run noise is not
quantified. Ratios are new / `trtllm-gen`.

| Sessions | Output TPS/GPU | TPS/user | Avg latency |
|---|---|---|---|
| 1–8, MTP 1 / 3 | 1.00–1.03 | 1.01–1.08 | 0.94–0.99 |
| 1–8, MTP 7 | 1.00 | 0.99–1.01 | 1.00–1.01 |
| 16–32 | 1.01–1.07 | 1.15–1.37 | 0.77–0.87 |
| 64 | 1.12–1.32 | 1.88–2.13 | 0.52–0.57 |

At 64 sessions the `trtllm-gen` arm is close to overload, so these
ratios reflect queueing, not kernel speed.

### Accuracy

The kernels take each K/V value as its NVFP4 value times its block
scale, rounded to E4M3 with saturation at ±448, and round the output to
E4M3. Outputs are close to `trtllm-gen` but not bit-identical. Relative
L2 difference per output row (one head of one query token), GB200,
uniform and sharply peaked attention, 1 to 1M KV tokens, 1 to 256
requests:

| Compared | Mean | Largest row |
|---|---|---|
| new kernels vs `trtllm-gen` | 0.3%–4.9% | 8.9% |
| new kernels vs FP32 reference | 1.5%–4.1% | 8.9% |
| `trtllm-gen` vs FP32 reference | 1.1%–4.1% | 7.2% |

**Model evals.** A/B against `trtllm-gen` on the public Nemotron 3.5
Super NVFP4 checkpoint (vLLM, CUDA 13.4 build, TP 1, MTP 3, NVFP4 KV,
temperature 1.0, top-p 0.95, reasoning on). Deltas are new minus
`trtllm-gen`, with paired bootstrap 95% CIs over problems.

| Benchmark | Samples | New | trtllm-gen | Delta | 95% CI (pp) |
|---|---|---:|---:|---:|---|
| SciCode, whole problems | 65 x 8 repeats | 15.58% | 14.04% | +1.54 pp
| [-1.54, +4.42] |
| SciCode, pooled substeps | 65 x 8 repeats | 46.79% | 46.31% | +0.48 pp
| [-2.58, +3.24] |
| APEX (shortlist) | 47 | 89.36% | 87.23% | +2.13 pp | [-6.38, +10.64] |
| LiveCodeBench v6 | 192 | 86.46% | 86.46% | +0.00 pp | [-3.12, +3.12] |
| MMLU-ProX (en) | 1400 | 85.14% | 85.79% | -0.64 pp | [-1.79, +0.50] |

Every interval contains 0: no detectable accuracy difference at these
sample sizes.

### Known limitations

- **Hardware.** Validated on GB200 (152 SMs) only; other SM100 SM counts
are untested. SM103 keeps Cake's existing routes.
- **Toolkits.** 13.0 and 13.4 are tested; 13.1–13.3 are not. On
13.0–13.3 decode is slower and fewer shapes go to the kernels.
- **CUDA graphs.** The route is chosen at capture from the host
`max_kv_len`. vLLM captures decode with `max_model_len`, so short-KV
decode also runs on the kernels under graphs. This costs speed only.
- **Adaptive verification.** Decode with `cum_seq_lens_q` and 2 / 4 / 6
/ 8 query tokens runs on `trtllm-gen`, so vLLM's adaptive-verification
decode gets no `mtp` speedup.
- **Prefill** serves one request per call; batched prefill runs on
`trtllm-gen`.
- **Code shape.** The two decode kernels are largely duplicated, and the
prefill sources still read like generated code; both are planned
follow-ups.

## 🔍 Related Issues

Supersedes #9609 (closed), which proposed this as a separate
experimental backend, `backend="cake-nvfp4"`. Its tracking issue #9719
no longer applies. The vLLM integration will follow in a separate PR.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: targeted coverage is sufficient; only `backend="cake"` calls
with this geometry change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_cake_fmha_super_nvfp4.py
tests/cpu/attention/test_cake_fmha_super_nvfp4_routing.py
tests/attention/test_cake_fmha.py`

GB200, kernels JIT-built from this branch (rebased on current `main`):

| Check | Result |
|---|---|
| GPU + CPU tests, nvcc 13.4.1 (fused path) | 299 passed, 1 skipped (the
toolkit test, skipped by design when `FLASHINFER_NVCC` names the
compiler) |
| GPU + CPU tests, nvcc 13.0 (FP16 path) | 300 passed |
| `tests/attention/test_cake_fmha.py`: registry, manifest and selector
replay, no GPU | 12 passed, 23 skipped |
| `flashinfer_benchmark.py` cases above, `--refcheck` | 8 cases, no
mismatch |
| `pre-commit` on the changed files | pass |
| `check_pr_api_diff.py`; `check_pr_document.py` | 0 findings; 0 new
findings |

**GPU tests** (SM100 only): each kernel against `trtllm-gen` and an FP32
reference (uniform and peaked attention, batch 1–256, q 1–8, KV up to
1M, ragged queries, mixed request lengths, the causal range); device and
log2 scales, `NHD` and stacked caches, PDL on and off; CUDA graph
capture and replay, including new `cum_seq_lens_q` offsets; routing per
build; calls the kernels would decline run on `trtllm-gen` with
byte-identical output; prefill workspace sizing; calls outside the
geometry do not take the routes.

**CPU tests:** both routing tables at every threshold edge; offsets
routed as ragged; route selection around the module's checks (declines,
an unbuildable module, features beyond causal dense attention); the
argument mapping of both Cake interfaces onto the kernels and onto
`trtllm-gen`; workspace sizing.

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

- **trtllm-gen inside Cake.** This is the design choice most worth
discussing. Explicit backends usually fail closed (#8230 removed a
cuBLASLt fallback from `mm_bf16(backend="cute-dsl")`), but for this
geometry Cake's `compat_v1` is unusable as a fallback (see Description).
The fallback is silent, like mamba `selective_state_update`'s. If
maintainers prefer the bgmv MoE model, a one-time warning and an opt-out
environment variable are easy to add.
- **Outside Cake's registry.** The new routes are hand-written kernels
built by their own JIT spec, not exported from the Cake source product.
They are not in `csrc/cake_fmha/registry.json` or the pinned replay,
whose route counts are unchanged (no replay case has this geometry).
`cake_fmha_route_is_optimized` is not consulted for them.
- **Kernels live in `csrc/`,** next to Cake's other components, rather
than `include/flashinfer/`.
- **`sm_100a` only.** The JIT spec builds `sm_100a` whatever the
compilation context lists; SM103 was not tuned.
- **Where to look.**
- `csrc/cake_fmha_super_nvfp4/host.h`: every check that makes a kernel
decline a call.
- `csrc/cake_fmha_super_nvfp4/fp4_mul.cuh`: the toolkit-dependent
dequantization.
  - `flashinfer/cake_fmha_super_nvfp4.py`: both routing tables.
- `CakeFmhaSuperNvfp4TrtllmGenModule` in `flashinfer/cake_fmha.py`: the
argument mapping onto the `trtllm-gen` bindings.
- **Follow-ups.** De-duplicate the decode kernels and restyle the
prefill sources; support `cum_seq_lens_q` offsets in `mtp`; let the main
decode kernel overlap its predecessor under PDL.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added Cake FMHA support for Nemotron 3.5 Super NVFP4-KV attention on
SM100, including paged decode and prefill for supported input
configurations. Unsupported configurations continue to use the available
fallback.
* Added benchmark cases for NVFP4-KV decode and prefill using Cake and
other supported backends.
* **Documentation**
* Documented supported configurations, execution paths, and prefill
workspace requirements.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Roi Garnett <rgarnett@nvidia.com>
Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [581aed0](https://github.com/flashinfer-ai/flashinfer/commit/581aed0371e7bdd8fc3a3867a0260401e5ae32a2)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-11-30T21:54:13Z
- **提交信息**: docs: mark GitHub tracker milestone #10000 (#10000)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add a News entry marking #10000 in FlashInfer's GitHub tracker.

## 🔍 Related Issues

<!-- Link any related issues here -->

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

<!-- Optional: anything you'd like reviewers to focus on, concerns, etc.
-->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Documentation**
* Added a November 24, 2026 news entry noting FlashInfer reached 10,000
issues and pull requests.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [631fb57](https://github.com/flashinfer-ai/flashinfer/commit/631fb57229e0701f4b3495f42b26d7d24d0f0223)

- **作者**: Vincent
- **时间**: 2026-11-30T20:54:20Z
- **提交信息**: feat(batch_invariant): CUDA graph support and serving-engine call shapes for the batch-invariant attention wrappers (#9747)

## 📌 Description

This PR makes the batch-invariant attention wrappers of #8590 usable
from serving engines as they call FlashInfer today. It follows #9683
(LSE output and attention sinks) and stands directly on main. No term or
fingerprint changes: the receipts and every eager output bit are main's.

**Why.** vLLM and SGLang serve decode under CUDA graphs: one decode
wrapper per captured batch size, built with `use_cuda_graph=True` and
persistent page-table buffers, replanned outside the graph at every step
through `plan()` or `flashinfer.decode.fast_decode_plan`. SGLang also
captures paged prefill. The batch-invariant class refused the flag, and
it refused the neutral arguments engines pass on every call (unit
scales, `seq_lens`, `fixed_split_size`, `disable_split_kv`).

### CUDA graphs

`BatchDecodeWithPagedKVCacheWrapper` and
`BatchPrefillWithPagedKVCacheWrapper` with `batch_invariant=True` accept
`use_cuda_graph=True`. `run()` is captured once and a replan before
every replay refreshes what the launch reads, with the bits of an eager
wrapper on the same batch. The ragged prefill wrapper still refuses the
flag.

- **Contract**, the one of the other backends, for both mask modes (the
non-causal class of #9285 runs under graphs too; the mode is frozen at
the first plan, and `fast_decode_plan`, which has no mask-mode argument,
keeps it). The buffer tensors are required. Decode fixes the batch size
and `q_len_per_req`; prefill fixes the request slots and keeps total
rows within `max_total_num_rows`. Heads, head dim, page size, window and
`sm_scale` are frozen at the first plan. KV lengths, page tables and, on
prefill, per-slot query lengths may change at every plan.
- **Fixed launch.** At the first plan the wrapper fixes the kernel, a
launch grid of one CTA per SM and the capacities of the tables the
kernels read. The planner keeps split units only while the plan fits;
fused and split units compute the same bits. Fixed-launch kernels are
compile-time variants, so eager launches are unchanged.
- **Replan.** `plan()` rewrites the fixed tables in place from an array
planner that matches the reference planner entry for entry.
`fast_decode_plan` routes a batch-invariant wrapper to it with no device
readback.
- **Padding.** A decode request without keys is skipped in eager and
graph mode alike: zeros with an LSE of `-inf`, or with sinks the LSE of
the sink alone. On prefill, a slot without query rows writes nothing;
one with rows and no keys is refused.
- **Capability flag.**
`flashinfer.batch_invariant.ATTENTION_CUDA_GRAPH_WRAPPERS` names the
wrappers that take the flag, for engines to test.

### Call shapes

One rule per argument in
`flashinfer/attention/batch_invariant/neutral.py`: a value that cannot
change the result is accepted and has no effect on the bits; anything
else raises `BatchInvariantUnsupportedError` naming the argument.

| argument | accepted |
|---|---|
| `q_scale` / `k_scale` / `v_scale` / `o_scale` | `None` or exactly
`1.0`, as a number or a one-element floating-point tensor (a device
tensor is read once per tensor version, before any capture) |
| `seq_lens`, `seq_lens_q`, `block_tables` | values equal to the CSR
metadata the plan is built from |
| `fixed_split_size` | `None`, `-1`, any positive size (unused: the
class's chunks are constant by construction) |
| `disable_split_kv` | `False` or `True` (selects nothing: the plan is
the default plan) |

After a plan without a soft cap the wrappers' `_logits_soft_cap` reads
`0.0`, as after a regular plan.

### Performance

Same-GPU measurements on B300 and GB300, heads 32:8, page 16.

- **Eager paths** are unchanged against main: 0.99x-1.01x geomean for
decode and prefill.
- **Kernel time of a graph-mode wrapper against the eager kernels on the
same batch** (CUPTI kernel sums, which exclude the graph launch):
1.00x-1.06x slower in the decode geomeans at batch 8 and up and in
prefill, 1.07x-1.15x slower at batch 1 decode, and 1.2x-1.3x slower on
single small cells (1x1K prefill at D = 64, decode batches of 16 to 128
units).
- **A decode loop, per step including the replan,** runs 1.4x-11.5x
faster with `use_cuda_graph=True` than with the eager batch-invariant
wrapper. The host replan costs 0.08x-0.24x of an eager `plan()`.
- **Against the regular fa2 wrapper under graphs:** 0.73x-0.95x at 32K
keys with batch 64 and up, down to 0.16x-0.63x at 1K keys, where the
host replan dominates a single launch.

**Not in this PR.** `use_cuda_graph=True` on the ragged prefill wrapper;
a planner outside Python; soft cap, fp16 and low-bit KV. A prefill
`plan()` that omits `causal` plans the non-causal class, as on main.

## 🔍 Related Issues

Follows #8590 and #9683. Tracked in #9009.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --files
<changed files>` and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed:
`tests/attention/test_batch_invariant_attention.py` (CUDA graphs) and
`tests/attention/test_batch_invariant_attention_call_shape.py` (call
shapes). Graph tests capture `run()` once, then replan and replay bit
for bit against an eager wrapper (tile and chunk boundaries, a 620-step
decode loop, null requests, LSE and sinks, both mask modes,
`torch.inference_mode()`, prefill slots changing lengths, frozen-shape
violations). Call-shape tests replay vLLM's and SGLang's call sequences
against the minimal call.
- [x] All tests are passing: 513 tests in the two files. SM103 (B300 and
GB300): 511 passed, 2 skipped. SM100 (GB200): 509 passed, 4 skipped.
SM107 (Rubin): 513 passed. Without a device: 97 passed, 416 skipped. The
skips are tests for placements those parts lack. `tests/cpu` matches
main. The Lean model is main's, untouched.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [652a3af](https://github.com/flashinfer-ai/flashinfer/commit/652a3af9d4568f739181a7ec0e0e25dd740484a6)

- **作者**: Jimmy Zhou
- **时间**: 2026-11-30T19:16:28Z
- **提交信息**: benchmarks: GEMM coverage 12 -> 19 routines (#7621)

## 📌 Description

**Problem.** The unified benchmark script
(`benchmarks/flashinfer_benchmark.py`) had 11 GEMM routines when this PR
was opened (12 now: `main` has since added `mm_tf32`), and many public
GEMM APIs and backends had no benchmark line:

- Whole APIs: the MoE router GEMMs (`mm_M1_16_K*_N*`), MXFP4 grouped
GEMM, the masked grouped GEMM used by low-latency expert-parallel MoE,
ragged grouped GEMM (`grouped_mm`), the SVDQuant NVFP4 GEMM, and the
Prims-TS GEMMs with fused epilogues (`fp8_linear` / `fp4_linear`).
- Backends: prims-ts for FP8 / FP4; trtllm and cutile for groupwise FP8;
deepgemm, cute-dsl and cutile for grouped FP8 (that routine ignored
`--backends` and always ran cutlass); low-latency CuTe-DSL for MXFP8;
cutile and tgv for BF16 batched GEMM.
- Only 5 of those routines consulted the per-architecture backend table
(`routine_cc_to_supported_backends`). The other 7 (`mm_tf32` included)
tried every backend on every GPU and dropped the ones that failed, so
the set of backends measured on a new architecture was whatever happened
not to crash.

**What this PR adds.** GEMM routines go from 12 to 19. The changes are
under `benchmarks/`, plus one CPU-only test file,
`tests/cpu/gemm/test_gemm_benchmark_parser.py`.

- New routines: `router_gemm`, `group_gemm_mxfp4_nt_groupwise`,
`masked_grouped_gemm` (deepgemm / cute-dsl / cutile), `grouped_mm`
(cudnn / cutile), `mm_nvfp4_svdquant` (cutlass / auto), `fused_linear`
(prims-ts, `--epilogue linear | swiglu | qkv_qknorm_rope`),
`mm_mxfp8_mxfp4` (dense MXFP8 × MXFP4; its only kernel is the
batch-invariant one, so its one backend is `batch_invariant`).
- New backends on existing routines: as listed in the problem above.
`group_gemm_fp8_nt_groupwise` now honours `--backends`; its default
stays cutlass.
- New modes: e5m2 inputs and 128×128 activation-scale blocks
(`--scale_granularity_m 128`, the `gemm_fp8_nt_blockscaled` wrapper) for
`gemm_fp8_nt_groupwise`.
- New flags: `--scale_granularity_m`, `--expected_m`, `--rank`,
`--epilogue`. New `--backends` choices: `deepgemm`, `dsv3`,
`cute-dsl-unfused`, `cutlass-sm120`, `prims-ts`.
- Every GEMM routine now filters by the per-architecture table first,
then drops backends that break a rule the routine knows (scale layout,
shape) or whose trial call fails on the given shape. Every drop is
logged as `[WARNING]`, in the older routines too: compiler failures and
missing kernels raise the same `ValueError` as shape limits, so a
quieter level would hide a broken backend.
- Batch-invariant mode: `main` added a `batch_invariant` pseudo-backend
to five GEMM routines while this PR was open (`gemm_fp8_nt_groupwise`,
`bmm_fp8`, `mm_fp4`, `mm_mxfp8`, `mm_bf16`). The merge keeps it, lists
it in the per-architecture table (10.0 / 10.3 / 10.7) and runs it
through the same gates; `mm_mxfp8_mxfp4` adds the sixth. With
`--refcheck` each runs the bit-for-bit checks (sub-batch, one row alone,
permutation).
- `mm_tf32` (added on `main` by #9694 while this PR was open) had no
table row. The merge gives it one, taken from the library's guards
(cute-dsl on 10.0 / 10.3 / 10.7; cublas and auto from 8.0 up), and runs
it through the table filter like the other routines.
- A trial call that fails with a `NameError`, `AttributeError` or
`TypeError` now fails the line. Those are bugs in the benchmark itself,
and dropping the backend would hide them behind an exit code of 0. Other
exceptions still drop the backend, because shape limits and missing
kernels are legitimate reasons for a line to produce no row.
- Inputs that no backend can run are rejected with a message before any
kernel is launched: `--expected_m` outside `[1, --m]`, a non-BF16 output
for `mm_nvfp4_svdquant` or BF16 `masked_bmm`, and `--scale_granularity_m
128` without `--tile_size 128` and `m % 128 == 0`. The grouped CuTe-DSL
and DeepGEMM kernels are dropped when experts do not start on 128-row
boundaries, which both assume without checking.
- `masked_grouped_gemm` draws each group's valid rows around
`--expected_m` (0.7–1.3×). They are rounded up to 128 only when the line
requests cutile with a block-scaled dtype, whose kernels take whole
128-row scale tiles; the choice follows `--backends`, so a line runs the
same mask on every GPU. The CSV column `expected_m` records the request;
the log prints the mean actually drawn.
- Without `--backends`, `masked_grouped_gemm` picks the backend by dtype
(fp8 → deepgemm, nvfp4 / mxfp8 → cute-dsl, bf16 / mxfp4 → cutile), and
`grouped_mm` with mxfp4 picks cutile.
- `--refcheck` on the grouped routines (`group_gemm_mxfp4_nt_groupwise`,
`masked_grouped_gemm`, `grouped_mm`) uses the lowest per-group cosine
similarity, so one wrong group cannot hide behind the others. The
`fused_linear` bias is drawn at the magnitude of the GEMM result, so a
kernel that drops the bias fails the check.
- Without `--refcheck`, the cuTile block-scaled routines no longer build
the FP32 copies of the operands and scales that only the reference
needs.
- The new routines hand their operands to the timer, so CUDA-graph
timing (used when CUPTI is not installed or with `--use_cuda_events`)
rotates input copies and keeps L2 cold, as for the existing routines.

**Per-architecture table rows added.** Every 10.0 / 10.3 / 10.7 entry is
backed by a timed result line on B200, B300 or SM107 hardware, except
`mm_tf32`: it was timed on B300 only, and its 10.0 and 10.7 entries
follow the library's guards. The 8.7 / 9.0 / 11.0 / 12.x entries rest on
the library's architecture guards, cited in a comment per routine. 8.7
(Orin) gets `mm_bf16` and `bmm_bf16` rows so those two keep the cuDNN /
cuBLASLt coverage they had before they consulted the table, plus
`grouped_mm` (cudnn) and `mm_tf32` (cublas, auto), which the library
allows there. The README gains a GEMM-only table for the compute
capabilities its main matrix has no column for (8.7, 10.7, 11.0, 12.1).

| routine | SM100 / SM103 | SM107 |
|---|---|---|
| mm_bf16, mm_fp8, mm_fp4, mm_bf16_fp4, bmm_bf16, bmm_fp8 | full rows
(had none) | full rows |
| mm_tf32 (new on `main`, had no row) | cute-dsl, cublas, auto |
cute-dsl, cublas, auto |
| mm_mxfp8 | + cutedsl_low_latency, auto | + cutedsl_low_latency, cudnn,
auto |
| bmm_mxfp8 | + auto | + auto |
| gemm_fp8_nt_groupwise | + trtllm, cutile | + trtllm, cutile |
| group_gemm_fp8_nt_groupwise | + cutile, deepgemm, cute-dsl | + cutile,
deepgemm, cute-dsl |
| masked_grouped_gemm (new) | deepgemm, cute-dsl, cutile | deepgemm,
cute-dsl |
| grouped_mm (new) | cudnn, cutile | cudnn |
| router_gemm / group_gemm_mxfp4 / svdquant / fused_linear (new) | dsv3
/ cutlass / cutlass, auto / prims-ts | same |
| mm_mxfp8_mxfp4 (new) | batch_invariant | batch_invariant |
| bmm_fp8, mm_fp4, mm_bf16 | + batch_invariant | + batch_invariant |

Totals: +60 entries on 10.0, +60 on 10.3, +58 on 10.7, none removed.
cuTile on SM107 needs its tile compiler (`tileiras`) at 13.4 or newer:
13.2 has no `sm_107` target, so with it the trial call drops cutile and
those rows stay empty until the image is updated.

**Harness bugs fixed that change results** (the perf dashboard reads
this script):

- `gemm_fp8_nt_groupwise` trtllm got an untransposed weight scale; its
kernel expects `b_scale.t()`, as its unit test passes it. Most outputs
were wrong. The backend was not in the table, so no existing series used
it. trtllm is also pre-filtered to `k % 256 == 0` (the API checks only
`k >= 256`; other multiples of 128 abort).
- `bmm_bf16` cutile and tgv passed the trial call, then raised
"Unsupported backend" inside the timed loop, which killed the whole
case. Existing `bmm_bf16` lines now report their other backends too.
- `bmm_fp8` refcheck compared an fp16 output with a bf16 reference
without upcasting; the cosine similarity overflowed and read 0. It is
now computed in fp32. Timing is unaffected.
- The 6 routines that now filter by the table report the backends listed
for the architecture instead of whatever survived probing. On all 15
existing GEMM CI lists, every list gave the same or more rows than
`main` on B200 and on SM107.

**New CSV columns** (appended): `scale_granularity_m`, `expected_m`,
`rank`, `epilogue`. On existing lines they carry the flag defaults (`1`,
`None`, `32`, `linear`). A matching flashinfer-ci change adds them to
the GEMM dashboard key and reads those defaults as blank, so existing
series keep matching; it should land before testlists use the new flags.
e5m2 rows write `input_dtype` as `fp8_e5m2`, the CLI spelling.

**Still not covered.** cuTile single-backend utilities
(`ragged_block_scaled_bmm`, `gemm_alpha_beta`); SM12x-only grouped NVFP4
/ MoE GEMMs; SM80/90-only `fp8_blockscale_gemm_sm90` and
`SegmentGEMMWrapper` (no test hardware); `gemm_allreduce_two_shot`
(multi-GPU). The Cake backends and the experimental `prepare_fp4_gemm`
family are out of scope. cuTile block-scaled kernels (NVFP4 / MXFP8 /
MXFP4) did not build in the earlier test containers (tile compiler too
old). In the latest B300 run they build and pass `--refcheck` for
`masked_grouped_gemm` and `grouped_mm`; on B200 and SM107 those cutile
entries are still guard-backed only.

## 🔍 Related Issues

- #7506 (merged) fixed a DeepGEMM kernel-cache bug found here: `load()`
reloaded the kernel on every call, which also kept DeepGEMM off
CUDA-graph timing. This PR is rebased past it and times `deepgemm` with
CUDA graphs like every other backend.

One of five independent sibling PRs that extend
`flashinfer_benchmark.py`, each a single change off `main`:

- attention — #7620
- GEMM (this PR)
- MoE — #7622
- linear attention / SSM / comm — #7623
- norm / activation / quant / RoPE / sampling — #7624

All five edit `benchmarks/routines/flashinfer_benchmark_utils.py` and
`benchmarks/README.md`, each in its own family block, so whichever
merges later needs a trivial rebase.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
`tests/cpu/gemm/test_gemm_benchmark_parser.py` (CPU-only) parses every
GEMM line of the sample testlist and formats `--help` for every GEMM
routine, so a malformed help string or a sample line the parser rejects
fails on any Python version.
- [x] All tests are passing (`unittest`, etc.). The new test passes (20
cases); GPU validation was a pipeclean, below, with one known
`--refcheck` failure caused by a library bug (see Reviewer Notes).

**Pipeclean.** Every GEMM example testlist (kept outside this repo) was
run once with all five families merged on top of `main`, one case per
distinct routine / backend / dtype combination:

| | lists, rc=0 | cases | CSV rows |
|---|---|---|---|
| B200 (SM100) | 13 / 13 | 42 | 97 |
| B300 (SM103) | 13 / 13 | 42 | 97 |
| SM107 | 13 / 13 | 42 | 87 |

The B200 and SM107 runs were repeated after rebasing all five branches
onto today's `main` (the merge now includes #7486): same lists, same
case and CSV-row counts on every list.

After rebasing onto `main` (48219a237), the SM107 run was repeated
together with the cutile and deepgemm lines: 16 lists, all rc=0. With
`tileiras` 13.4, cutile runs and passes `--refcheck` on `mm_bf16`,
`bmm_bf16`, `gemm_fp8_nt_groupwise` and `group_gemm_fp8_nt_groupwise`.
Two DeepGEMM shapes have no SM107 kernel (`cubin not registered`,
eagerly too) and are dropped.

The latest commit (masked rows, default backends, cold-L2 operands) was
checked on SM107 with the same 16 lists, which gave the same exit codes
and result and error counts, plus 12 targeted lines: unrounded masked
rows for deepgemm and cute-dsl, the rounding when cutile is requested,
each new default backend, every new routine under `--use_cuda_events`,
and the e5m2 spelling. Every line that ran passes `--refcheck`; the two
cutile defaults are excluded on SM107 by the table, as expected. None of
the new routines now reports cold L2 as disabled. The `[WARNING]` drop
logging was changed after this run and only changes the log level.

**After the merge with `main` and the review fixes.** A 55-line smoke
list (every GEMM routine, every backend the table lists for the
architecture, `--refcheck` on every line) was run on B200 and on B300:
the 52 valid lines completed on both and gave the same 121 CSV rows on
each, with no check failure. The B200 run predates the last commit; the
B300 run includes it for the second half of the list. Nine more lines
for the last commit ran on B300 only: `mm_mxfp8_mxfp4` (bf16 and fp16
output, with and without `--autotune`), the masked rows log, and two
`--autotune` lines on older routines; all passed. Three deliberately
invalid lines were rejected with the intended messages. Not repeated on
SM107 since the merge; no SM12x, SM90 or Orin hardware was used, so
those rows remain guard-backed.

**After the second merge with `main` (fabcf6898) and the second round of
review fixes (dddfc1d17).** B300 only. Six new lines pass with
`--refcheck`: `mm_tf32` (three lines), a grouped FP8 line with 100 rows
per group where deepgemm and cute-dsl are dropped with a warning, and
BF16 `grouped_mm` with unaligned groups on cudnn and cutile. Four
timing-only cuTile block-scaled lines produce rows. The 55-line list
rejects the same three invalid lines and gives 120 rows, one fewer than
before: `fused_linear --input_dtype nvfp4 --epilogue linear --bias` now
fails its check (see Reviewer Notes). Not run on B200 or SM107 at this
commit.

In the runs before that, the only error lines were expected: the
cutile-only `masked_grouped_gemm` lines (MXFP4 everywhere, BF16 on
SM107, whose guard excludes it). The 15 existing GEMM CI lists were run
with `main`'s harness and this one on B200 and SM107 (see above), and
with this one on B300.

## Reviewer Notes

- The stronger bias check found a library bug that this PR does not
change: on SM103 the Prims-TS NVFP4 `fp4_linear` and `fp4_linear_swiglu`
return the same output with and without `bias`. `fused_linear
--input_dtype nvfp4 --bias --refcheck` therefore fails. The FP8 variants
apply the bias and pass. Filed as #9965.
- DeepGEMM grouped FP8 has no prebuilt kernel for 16 rows per expert on
SM100 / SM103 (`cubin not registered`); it has one for 128. The trial
call drops it with a warning. That is a library gap, not changed here.

- The MXFP4 grouped GEMM (`group_gemm_mxfp8_mxfp4_nt_groupwise`) guard
lists 11.0 but its dispatch raises "Unsupported device" there, so 11.0
is left out of the `group_gemm_mxfp4_nt_groupwise` row.
- `group_gemm_fp8_nt_groupwise(backend="cutile")` has no per-backend
guard in the library; its row follows observed runs.
- Timings from the pipeclean are not quoted: the machines were shared.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Expanded GEMM benchmarks to cover router, grouped, masked, ragged,
low-precision, SVDQuant, and fused operations.
* Added benchmark options for scale granularity, expected group size,
rank, and epilogue selection.
* Expanded backend and hardware-architecture coverage, with validation
of supported configurations.
* **Documentation**
* Updated GEMM reference tables with additional routines, options,
formats, and supported backends.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [17bff69](https://github.com/flashinfer-ai/flashinfer/commit/17bff69056545f5a3349377589e339c7b699cad6)

- **作者**: Cindy Zhang
- **时间**: 2026-11-30T18:50:16Z
- **提交信息**: Fix/cubin fp4 lazy import (#10102)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->
Fix the `flashinfer-cubin` wheel build failing with
`ModuleNotFoundError: No module named 'cutlass'`.

The FP4 runner introduced in #9901 imports `api_fp4` at module scope,
indirectly importing CUTLASS DSL when the cubin build backend imports
`flashinfer.artifacts`. The cubin build environment does not install
DSL.

Move the FP4 pair descriptors into a lightweight shared module and defer
kernel-dependent imports until their methods are called. Preserve the
existing exports and shared pair objects.

Add a CPU subprocess regression that blocks CUTLASS imports and
availability probes, then exercises the real artifact import path. This
also catches the regression in CI images where DSL is already installed.


## 🔍 Related Issues

<!-- Link any related issues here -->
Fix #10100 

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets:
`tests/cpu/infra/test_cubin_import_without_cutlass.py tests/cpu/gemm/
test_batch_invariant_jit_cache.py
tests/moe/test_unified_moe_batch_invariant_fp4.py`

Independent validation by @mercant1982 on `8190758ceb`: the unchanged
import regression passed (1 passed in 4.28s) in an isolated runtime
without CUTLASS, GPU devices, or network access, using Python 3.12.3 and
PyTorch 2.14.1+cu130.

This validates the no-DSL import path only; it does not establish full
cubin wheel build success or FP4 kernel/numerical correctness.

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

<!-- Optional: anything you'd like reviewers to focus on, concerns, etc.
-->
Most source changes relocate the existing pair descriptors. Kernel
implementations and numerical operations are unchanged.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Refactor**
* FP4 quantization support has been reorganized. Existing behavior and
public interfaces remain unchanged.
* **Tests**
* Added coverage for importing artifact-download functionality in
CPU-only environments without CUTLASS.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [f2cb62d](https://github.com/flashinfer-ai/flashinfer/commit/f2cb62d951d2eb11e1085bafb2d2e56469a2435c)

- **作者**: hanahhh
- **时间**: 2026-11-30T18:23:17Z
- **提交信息**: fix(moe): support SwiGLU alpha and beta on SM107 (#9713)

<!-- .github/pull_request_template.md -->

## 📌 Description

The SM107 CuTe DSL NVFP4 MoE supports `swiglu_limit` after #6374, but
its gather dispatcher still raises `NotImplementedError` for custom
`swiglu_alpha` or `swiglu_beta`. This prevents MiniMax-M3 NVFP4 from
using `flashinfer_cutedsl` on Rubin.

This PR extends the Rubin gather grouped GEMM to support those constants
for plain SwiGLU.

- **Kernel** adds `swiglu_alpha` and `swiglu_beta` as compile-time
constants. After expert scaling and the existing clamps, both the packed
and scalar epilogues compute `g * sigmoid(swiglu_alpha * g) * (u +
swiglu_beta)`, following the existing Blackwell semantics. The defaults
`alpha=1` and `beta=0` retain the existing activation expressions.
- **Dispatcher** passes both constants to the Rubin kernel and continues
to reject custom values for SiTU and Relu2. The existing kernel cache
key already includes alpha, beta, and the clamp limit.
- **Tests** enable the existing custom SwiGLU cases on SM107 and add
deterministic NVFP4 cases that detect when either parameter is ignored.

Fixes #9709.

## 🔍 Related Issues

- [#6075](https://github.com/flashinfer-ai/flashinfer/issues/6075)
tracks SwiGLU parameter support on SM107.
- [#6374](https://github.com/flashinfer-ai/flashinfer/pull/6374) added
`swiglu_limit` support to the Rubin kernel.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All targeted tests described below are passing.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_cute_dsl_fused_moe.py
tests/cpu/moe/test_sm107_swiglu_epilogue.py`

Expanded `test_swiglu_oai_accuracy` to cover alpha-only, beta-only, and
combined configurations. The existing SM107 functional, wrapper,
autotune, and CUDA graph cases now run with custom SwiGLU parameters.

New test `test_swiglu_parameter_sensitivity` uses exactly representable
NVFP4 operands so the effect of alpha and beta is visible after
quantization. Each case compares the kernel output with an independent
reference, then repeats the call with one parameter reset to its
default. The configured output must be at least twice as close to the
reference as the omitted-parameter output. On SM107, the configured
output matched the reference for these fixtures. Omitting alpha produced
11.1–14.3% relative L2 error and omitting beta produced 35.7–100%.

```bash
pytest tests/moe/test_cute_dsl_fused_moe.py \
  -k 'swiglu_oai_accuracy or swiglu_limit_accuracy or situ_accuracy or with_autotune or wrapper_cuda_graph or cuda_graph_wrapper_lifetime_after_autotune or invalid_situ_config'
pytest tests/moe/test_cute_dsl_fused_moe.py -k swiglu_parameter_sensitivity
```

- **SM107 (Vera Rubin)**. 96 native scalar/packed epilogue checks
passed. The targeted repository run had 46 passes and 42 skips for
existing SM107 restrictions (swap-ab, per-token activation scaling, and
GeGLU-tanh).
- **SM100 (B200)**. All 88 targeted repository control cases passed.
- **New NVFP4 cases**. All eight passed on both SM107 and SM100. The CPU
semantic test also passed all 90 cases.
- **MiniMax-M3 NVFP4**. On four Vera Rubin GPUs (TP4), vLLM selected
`FLASHINFER_CUTEDSL` with alpha 1.702, beta 1, and limit 7. CUDA graph
capture completed and all 21 functional smoke requests passed.

GPU runs used CUDA 13.4 and CuTe DSL 4.8.0.

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

- The Rubin kernel is adapted from TensorRT-LLM. The alpha/beta code
follows FlashInfer's Blackwell epilogue and is marked as a FlashInfer
adaptation for future source syncs.
- On SM107, the default NVFP4 MoE path showed no slowdown beyond
measured variation across three fixed-tactic CUPTI comparisons.
Deterministic finalize produced bitwise-equal outputs on the checked
top-k=4 shape.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Rubin fused MoE now supports configurable alpha and beta values for
SwiGLU, alongside its clipping limit. Defaults preserve existing
behavior.
* SwiGLU applies expert scaling and configured clipping before adding
beta to the up branch and using alpha in the sigmoid input.
* **Bug Fixes**
* Custom alpha and beta values are accepted for plain SwiGLU and
rejected for other activation types, including SiTU. GeGLU-tanh remains
unsupported on Rubin; Relu2 and SwiGLU clipping are supported.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Vincent Tombari <34876120+Vinnie6167@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [d13c968](https://github.com/flashinfer-ai/flashinfer/commit/d13c968869599b89f7a84c040c930ff49e8d4cd7)

- **作者**: Lee Nau
- **时间**: 2026-11-30T18:21:31Z
- **提交信息**: fix(moe): apply the NVFP4 256-alignment check in TrtllmFp4RoutedRunner (#10095)

## 📌 Description

Follow-up to #9367, from the non-blocking review note on that PR: the
unified MoE API's `TrtllmFp4RoutedRunner` reaches the same trtllm-gen
NVFP4 kernel as `trtllm_fp4_block_scale_moe` and
`trtllm_fp4_block_scale_routed_moe`, but its `pack_inputs` did not run
the hidden-size check #9367 added. A caller with a hidden size that is
128- but not 256-aligned (Nemotron 3 Nano's 2688) could still get wrong
output without an error through this path.

`TrtllmFp4RoutedRunner.pack_inputs` now calls the same
`_validate_fp4_nvfp4_hidden_size` for NVFP4×NVFP4, right after the pack
contract check and before any weight or device work, so the error and
its message match the flat entry points. `CakeStepFunNvfp4Runner`
inherits it.

The check is not added to `_validate_fp4_tensors`, because
`PrimsTsRunner` shares that helper and runs a different (Prims-TS CuTe
DSL) GEMM. I have no evidence that the 256 requirement applies there.

## 🔍 Related Issues

- #9333
- #9367

## 🧪 Tests

New CPU cases in
`tests/cpu/moe/test_trtllm_fp4_nvfp4_hidden_alignment.py` call
`TrtllmFp4RoutedRunner.pack_inputs` on a runner without `build()`:
- hidden 2688, 1152 and 384 are rejected with the same "multiple of 256"
error;
- hidden 2816, 3072 and 4096 pass the check and reach the weight view.

`ruff check` and `ruff format` (v0.12.8) pass.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* NVFP4 routed inference now checks hidden-size alignment before
processing weights. Unsupported sizes are rejected with a clear
validation error, while aligned sizes continue through the normal flow.
This makes input validation more consistent across the routed inference
paths.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [00ba136](https://github.com/flashinfer-ai/flashinfer/commit/00ba1367e3317f92fa161caa09977918db22b109)

- **作者**: Wookje Han
- **时间**: 2026-11-30T18:20:07Z
- **提交信息**: feat(comm): push-plane mode for all_gather_rmsnorm_fp4_quantize (#9732)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->
1. `all_gather_rmsnorm_fp4_quantize` (column all-gather + RMSNorm +
NVFP4 quant) exchanges rows through its own mailbox.
2. A framework that already owns a two-phase Lamport buffer for its push
collectives (e.g. SGLang's symmetric workspace) cannot use the above
function because they have different Lamport buffer construction &
contracts
3. This PR adds an opt-in mode in which the op exchanges through the
caller's buffer instead. The default (mailbox) mode is unchanged.

```python
plane = PushPlane(buffer, multicast_address, epoch, half_bytes, atom_bytes=4)
workspace = MNNVLCuteDSLAllGatherNormQuantWorkspace(tp, rank, max_tokens, hidden, group=group, push_plane=plane)

packed, scales = all_gather_rmsnorm_fp4_quantize(shard, weight, global_scale, workspace, eps=eps)
# Consumer only, on rows another kernel already pushed into the plane
# (e.g. the peer-store BF16 GEMM with layout="gather"):
packed, scales = all_gather_rmsnorm_fp4_quantize(None, weight, global_scale, workspace, eps=eps, num_tokens=m)
```

### Push-plane protocol
- Buffer: two halves of `half_bytes`. In the current phase's half, one
call is a dense `[tp, m, H/tp]` BF16 block, which is the
`layout="gather"` destination of the peer-store BF16 GEMM with
`slot_bytes = half_bytes / tp`. The buffer starts zeroed.
- Sentinel: zero means "not arrived", at granularity `atom_bytes`.
- `4` (a 32-bit word, the peer-store GEMM's rule): a zero word is stored
as `0x00008000`.
  - `2`: a BF16 +0 is stored as -0.
- The consumer re-arms what it read with zeros and reads -0 back as +0.
- Epoch: a rank-local int64; the phase is bit 0 of its high half, read
after the PDL wait.
- Each consumer cluster (one per token) adds to it once, after the
cluster barrier that follows its CTAs' re-arms.
- Token 0 adds `2**32 - (m - 1)` and the others add 1, so the phase
flips with the last cluster.
  - Producers (the publish kernel or the GEMM) never advance it.
- Ordering: every user of the plane runs on one stream, in the same
order on every rank.

### Changes
- `cute_dsl_primitives.py`: `mark_zero_u32x4`, `fragment_has_sentinel`,
`red_add_relaxed_gpu_u64`; `store_lamport_sentinel_u32x4` takes the
sentinel.
- Publish and consumer kernels: constexpr `lamport_2slot` (bool) and
`lamport_atom_bytes` (2 or 4), plus a runtime `half_elements`. The
defaults compile the existing mailbox code.
- `column_gather.py`:
  - `PushPlane` (with `ll_state()`);
  - the two-slot branch of `poll_owned_fragment`;
  - `commit_push_plane_epoch`.
- `all_gather_norm_quant.py`: the consumer commits the epoch in two-slot
mode; `shard=None` skips the publish.
- `protocol.py`: the LL all-reduce publish passes `half_elements = 0`.
- `mnnvl_cutedsl_ag.py`:
  - `push_plane=` on `MNNVLCuteDSLAllGatherNormQuantWorkspace`;
  - `supports_push_plane`;
  - `shard=None` / `num_tokens`;
  - exports `PushPlane`.

## Tests

`tests/comm/test_mnnvl_cutedsl_fused_collectives.py`:
- `test_all_gather_rmsnorm_fp4_quantize_push_plane[atom 2/4][graph][H
4096/8192][world 2/4/8]`:
  - M alternates between calls.
  - Inputs include ±0 lanes, blocks and rows, plus `[+0, 1.0]` words.
  - Another plane user runs between calls and between graph replays.
- Each call must be bitwise equal to the mailbox mode, equal across
ranks, and within `fp4_quantize`'s tolerance of the reference. Every
half must be re-armed, and the epoch must advance once per call.
- `test_all_gather_rmsnorm_fp4_quantize_gemm_push[graph][world 2/4/8]`:
the split-K BF16 GEMM stores `x @ w_slice.T` into the plane (peer store,
`layout="gather"`), then the consumer-only call runs. The result is
bitwise equal to the publish path on the same GEMM output, eager and
graph.

| SM107 | eager | CUDA graph |
|---|---|---|
| push_plane, world 2 / 4 (atom 2 and 4, H 4096 / 8192) | 8 / 8 | 8 / 8
|
| push_plane, world 8 (2 nodes) | 4 / 4 | 4 / 4 |
| gemm_push, world 2 / 4 / 8 | 3 / 3 | 3 / 3 |

Existing tests that share the changed code still pass on SM107:
- dual norm, norm-quant mailbox and MoE finalize: world 2/4 12 passed,
world 8 10 passed;
- `test_mnnvl_cutedsl_api`: 72 passed;
- `test_mnnvl_cutedsl_allreduce_api`: passed.
## 🔍 Related Issues

<!-- Link any related issues here -->

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

<!-- Optional: anything you'd like reviewers to focus on, concerns, etc.
-->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added optional push-plane support for all-gather RMSNorm and FP4
quantization, with two-slot publishing and configurable write
granularity.
* Added consumer-only operation to process peer-published data without
supplying a shard, including GEMM integration.
* Added push-plane configuration checks and tracing support for
shard-based and consumer-only calls.
* **Bug Fixes**
* Improved handling of zero-valued data and sentinel detection across
supported transfer sizes.
* **Tests**
* Added coverage for push-plane transfers, graph replay, varying token
counts, and comparisons with existing paths.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [d899014](https://github.com/flashinfer-ai/flashinfer/commit/d8990145e1e485d733412c7de991f71837dae65e)

- **作者**: Lain
- **时间**: 2026-11-30T17:08:40Z
- **提交信息**: perf(prims-ts): skip score masks on interior tiles in multi-token Swaps decode (#9475)

<!-- .github/pull_request_template.md -->

## 📌 Description

- Add the opt-in `fixed_seqlen_q` config field so that
`q_tiles_are_full` can be a compile-time value, and
`q_score_rows_need_mask` can be False whenever the Q tiles are full
- Now each tile first calls `_kv_tile_is_fully_unmasked_for_q_group`
once. When the tile lies entirely inside every query row's visible range
(tile_is_clean), the kernel only loads S and goes straight to the max
reduction. This skips many maskings.
- Mark the K/V ring stage offset and the Q descriptor warp-uniform so
the MMA warp keeps descriptor arithmetic on the uniform datapath.

**Performance**

Tested on a single B300. Shared KV, 32 Q head, 4 KV head. Seq Len Q 4.

|  Mask  | Batch | K/V len | Speedup |
|:------:|:-----:|:-------:|:-------:|
| causal | 16    | 4k      | 1.12×   |
| causal | 16    | 64k     | 1.16×   |
| causal | 64    | 16k     | 1.11×   |
| causal | 128   | 64k     | 1.11×   |
| dense  | 16    | 16k     | 1.10×   |
| dense  | 64    | 64k     | 1.11×   |
| dense  | 128   | 64k     | 1.12×   |

## 🔍 Related Issues

<!-- Link any related issues here -->

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [x] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

<!-- Optional: anything you'd like reviewers to focus on, concerns, etc.
-->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

## Summary

- **Performance**
- Improved attention decoding for eligible fixed-length query plans by
specializing for the exact query length. Packed queries and plans with
partial query groups or a single request retain flexible runtime-length
handling.
  - Reused reducer compilation across query lengths where applicable.

- **Bug Fixes**
- Preserved appropriate masking behavior across dense and sparse query
tiles, including when query lengths vary at runtime.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: siyuanf <siyuanf@nvidia.com>
Signed-off-by: Siyuan Fu <siyuanf@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [46522d4](https://github.com/flashinfer-ai/flashinfer/commit/46522d43a321685d409e7c277bce076287b6bf97)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-11-30T10:35:40Z
- **提交信息**: perf(moe_ep): fuse EPLB mapping into MegaMoE staging (#10024)

<!-- .github/pull_request_template.md -->

## 📌 Description

Map logical expert IDs to physical replicas and record expert load
during MegaMoE input staging. Callers pass their replica tables and
counters as `EplbRouting`. The fused quantizer maps routes for BF16
inputs. With prequantized inputs, the route-staging kernel maps IDs as
it writes them.

This covers NVFP4, MXFP4 weights with MXFP8 activations, and MXFP8
E4M3/E5M2 on SM100, SM103, and SM107. SM107 also supports MXFP4 weights
with MXFP4 activations.

Rubin CUDA-graph staging medians for MXFP4 weights and MXFP8
activations, using synthetic inputs and routes. Each call stages 192
rows at H5120, top-6, capacity 456, with 384 logical experts and 416
physical slots. Load recording is enabled. The baseline runs the vLLM
mapper before FlashInfer staging.

| Input | Separate mapper (µs) | Fused (µs) |
| --- | ---: | ---: |
| BF16 | 4.98 | 2.75 |
| Prequantized MXFP8 | 8.70 | 6.72 |

## 🔍 Related Issues

<!-- Link any related issues here -->

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [ ] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe_ep/test_sm100_auto_multirank.py
tests/moe_ep/test_sm107_preparation.py
tests/moe_ep/test_moe_ep_sm107_block_scaled_mega_multirank.py
tests/moe_ep/test_provider_package.py`

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

Assisted by Codex.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added logical expert routing for MegaMoE, mapping logical routes to
physical expert replicas with optional expert-load tracking.
* Available on supported Blackwell configurations with quantized or
prequantized inputs. Routing requires compatible staging settings and
route formats, and can be supplied during warmup and execution.
* **Documentation**
* Added guidance on supported configurations, replica mappings, load
counters, and warmup and execution requirements.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Akaash Parthasarathy <akaashp@nvidia.com>

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4864
- **最后更新**: 2026-11-30T12:39:07Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 34994
- **最后更新**: 2026-11-30T23:43:08Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [modelscope/DiffSynth-Engine](https://github.com/modelscope/DiffSynth-Engine)

## 仓库信息

- **描述**: None
- **语言**: Python
- **星标数**: 430
- **最后更新**: 2026-11-25T20:48:06Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Studio"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13451
- **最后更新**: 2026-12-01T03:04:24Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 1
- **主要提交者**: Zhongjie Duan

## AI分析总结

## DiffSynth-Studio 昨日提交分析（1/1 批，共 2 条）

### 1. 主要更新类型
- **功能新增**：为 Ming-Image-0.2 模型增加 CFG（Classifier-Free Guidance，无分类器引导）支持。
- **版本发布**：版本号升级至 2.2.4，属于常规的版本维护与发布动作。

### 2. 关键变更点及与项目整体方向的关系
- CFG 支持直接强化了 DiffSynth-Studio 作为**扩散模型生成工具集**的核心能力——引导强度是控制扩散模型生成质量与风格的关键超参数，Ming-Image-0.2 补齐 CFG 支持意味着该项目在集成新图像模型时更加完整、与主流推理配置对齐。
- 版本号更新（#1871）通常伴随变更日志整理或打包配置调整，是项目持续迭代、保持 PyPI 分发同步的常规流程（README 中可见 PyPI 徽章，说明项目重视对外发布）。
- 两者结合体现了项目"**快速跟进新模型 + 规律性发版**"的双轨节奏。

### 3. 对项目的影响和潜在意义
- **用户层面**：使用者可在 Ming-Image-0.2 上调节 CFG 引导系数，获得从保守到风格化的更宽创作空间，生成效果可控性提升。
- **生态层面**：版本 2.2.4 的发布使这些改进通过 pip 及时触达用户，降低"源码可用、正式包滞后"的摩擦，增强社区信任。
- 两条提交体量虽小，但反映项目处于**活跃维护期**，新模型接入与版本管理流程运转顺畅。

### 4. 值得关注的技术点
- **CFG 在 Ming-Image-0.2 上的实现方式**：需关注该模型是否原生支持空提示词/条件 dropout 训练；若为后加 CFG，可能涉及条件分支构造、guidance scale 插值（如 cfg rescale、APG 等变体）的取舍，值得深入阅读 diff。
- **版本号 2.2.4 的语义**：补丁号递增意味着大概率是向后兼容的增量更新，但也需确认 Ming-Image 的 CFG 开关是否引入了新的默认行为或配置项，升级时应留意兼容性说明。

### 5. 结合 README 项目背景的发展影响
DiffSynth-Studio 是 ModelScope 生态下面向扩散模型（文生图、视频生成等）的综合工作室，README 中的 Trendshift 徽章表明其社区热度较高。本次提交延续了项目一贯的发展路径：**以低门槛方式持续吸纳新兴模型（如 Ming-Image 系列）并保持高质量发版节奏**。CFG 支持的补全让新模型接入不再是"浅集成"，而是达到生产可用深度，这有助于巩固项目"一站式扩散模型试验场"的定位；规律的版本发布则保障了这条快速接入通道的可持续性。整体而言，这批提交规模不大，但精准服务于项目的长期方向——**广覆盖、快迭代、可分发**，对项目发展起到稳态推进而非转折性作用。

## 详细提交记录

### [f1a21de](https://github.com/modelscope/DiffSynth-Studio/commit/f1a21def4c78aebe8c83b8872f424d7eff029412)

- **作者**: Zhongjie Duan
- **时间**: 2026-11-30T05:52:13Z
- **提交信息**: update to version 2.2.4 (#1871)

### [e5b450a](https://github.com/modelscope/DiffSynth-Studio/commit/e5b450ad98f4ed7d2ad2af8874b46bc43b220099)

- **作者**: Zhongjie Duan
- **时间**: 2026-11-30T05:50:19Z
- **提交信息**: support Ming-Image-0.2 cfg (#1870)

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39224
- **最后更新**: 2026-12-01T02:01:35Z

## 提交统计

- **昨日提交总数**: 109
- **提交者数量**: 60
- **主要提交者**: heziiop, pllimax, sherdavincl9

## AI分析总结

# SGLang 昨日提交合并分析（109 个提交）

## 一、主要更新类型分布

- **性能优化**：约 35 项，占比最高，集中在采样管线、diffusion、attention/内核层面及多硬件后端。
- **Bug 修复**：约 33 项，覆盖采样、投机解码、HiCache、LoRA、encoder、AMD/NPU/MLU 硬件适配及依赖版本。
- **功能新增**：约 16 项，包括 MiniCPM5、motubrain2、ERNIE5.5、Hunyuan-4-Flash 等新模型支持与多硬件平台适配。
- **重构**：约 8 项，几乎全部围绕采样状态管理展开。
- **测试/CI/文档**：约 22 项，含 CI 精简、单测提速与文档完善。

## 二、关键变更点及与项目方向的关系

- **采样管线系统性重构**：将 watermark、logit_bias、采样参数统一收敛到 `SamplingFacts`，按 slot 读取、准入时一次性写入，删除 `VerifyRoute` 与 gather 复用，减少每步图执行的分支与状态写入，直接服务高吞吐推理目标。
- **Diffusion 子系统成熟化**：并行 PNG 编码与参考图像解码、MoE 融合 GEMM、CUDA Graph 回放、VAE 特征复用、相机投影缓存等十余项提交，表明多模态/视频生成推理成为重点投入方向，与 README 定位高度吻合。
- **投机解码持续深化**：DFly 架构支持 Hunyuan-4-Flash、gdn 位级精确元组重放、DSpark 贪心事实化、qwen4 verify 行对齐、verify buffer 生命周期修复，体现解码路径的严谨化。
- **硬件生态多元化**：AMD（ROCm monokernel、Inkling-2/MI35x、KimiK3 gfx950）、Ascend/NPU/MLU 融合算子、Intel XPU/CPU INT4/MoE 反量化缓存、NVIDIA SM90/SM120 均有针对性优化，跨平台推理是项目核心战略。
- **HiCache 分层缓存修复**：NIXL Tier-3、Mooncake L3 优先 MLA 分页、共享主机内存 staging，强化长上下文 KV 缓存能力。

## 三、对项目的影响和潜在意义

- **性能层面**：Triton 单次 kernel 融合 logit_bias、采样行复用、FA4 跳过 KV 拷贝、TENT RDMA 默认开启等"免开销化"优化，直接降低端到端延迟、提升吞吐与 GPU 利用率。
- **稳定性层面**：NaN logits 探测、请求中止守卫、依赖修复（fastokens 死锁、FlashInfer 版本）、OpenAI 兼容层错误语义修正，减少生产环境故障并提升可诊断性。
- **生态层面**：新增 motubrain2、MiniCPM5、ERNIE5.5 等模型支持扩大用户覆盖；Rust server、cookbook、activation monitor 文档完善降低接入门槛。
- **工程质量**：Req 移入 managers、scheduler 守卫、CI 精简（GPU e2e 移至 nightly、单测提速）为高频迭代提供可维护性保障。

## 四、值得关注的技术点

- **JIT 与融合内核**：hicache JIT 加载 DSA indexer、Megakernel-binding 统一 SWA key layout、fused all-reduce 模板化，体现底层 kernel 抽象收敛。
- **内存与带宽优化**：Kimi 图像下采样降峰值显存、Qwen-Image 参考 VAE 复用，针对多模态大模型显存瓶颈做精细化管理。
- **CUDA Graph 兼容张力**：XPU scratchpad 共享 workspace 双兼容、megakernel 跳过 Protocol 检查，反映图捕获与动态 kernel 的持续权衡。
- **AI 辅助开发常态化**：大量提交由 Claude/Cursor 协作完成，配套 CI audit skills 文档沉淀实践。

## 五、整体影响

本批提交显示 SGLang 正从"功能堆叠期"进入"架构收敛 + 生态并行"阶段：一方面用统一的 `SamplingFacts` 状态模型、缓存复用与融合内核清理性能和正确性瓶颈，另一方面在 AMD/Intel/NPU/MLU 上批量铺开模型支持。项目在巩固 LLM 推理核心的同时，正把大量资源倾斜到扩散/视频生成等多模态赛道，并向"跨硬件统一推理基础设施"演进，为更复杂的投机解码与分层缓存特性打下坚实地基。

## 详细提交记录

### [64f2f82](https://github.com/sgl-project/sglang/commit/64f2f82a2c42563a978e045ecbc9240cc15bccb3)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T23:49:39Z
- **提交信息**: [Fix] sampling: Probe and sanitize NaN logits at the same stages on decode and every speculative verify (#52428)

### [110bc20](https://github.com/sgl-project/sglang/commit/110bc20ebc60947cd963dde7af171c6273ae83e9)

- **作者**: Qiaolin Yu
- **时间**: 2026-11-30T23:28:20Z
- **提交信息**: [Perf] hunyuan_v4_flash: Fuse the IndexPool target-verify cache update into one kernel (#52692)

### [d606c4d](https://github.com/sgl-project/sglang/commit/d606c4d7248d06efd55a017a6a12c059e7144ba3)

- **作者**: yz-wqf
- **时间**: 2026-11-30T23:10:39Z
- **提交信息**: [Perf] diffusion: Encode large compressed PNG outputs in parallel strips (#49708)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ba6ae48](https://github.com/sgl-project/sglang/commit/ba6ae48a5fbda60796e38dec305787e197edc865)

- **作者**: Woo-Yeon Lee
- **时间**: 2026-11-30T22:55:54Z
- **提交信息**: [Fix] hf3fs: Align _batch_get file_results with batch_indices on partial L3 hits (#51431)

Co-authored-by: Zhiqiang Xie <zqx@meta.com>

### [c922c68](https://github.com/sgl-project/sglang/commit/c922c68a8fd90cd541e275632064ebb126bac9d8)

- **作者**: Yue Gang
- **时间**: 2026-11-30T22:53:33Z
- **提交信息**: [Feat] diffusion/model: Support motubrain2 (robotics) (#53535)

Signed-off-by: Yue Gang <gang.yue@shengshu.ai>
Co-authored-by: Yue Gang <gang.yue@shengshu.ai>

### [bea3cf9](https://github.com/sgl-project/sglang/commit/bea3cf94e3181e8e69c1710ca2ecd17bbb6dbdeb)

- **作者**: Jiaqi Yang
- **时间**: 2026-11-30T22:51:06Z
- **提交信息**: [Fix] bench_warm_cache: Count streamed output tokens from meta_info.completion_tokens (#40555)

Signed-off-by: Jiaqi Yang <yangjiaqi02@baidu.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [e7ff0d5](https://github.com/sgl-project/sglang/commit/e7ff0d588adfbaaf28a89e38a437e7ca3bf0675b)

- **作者**: ADiL
- **时间**: 2026-11-30T22:50:10Z
- **提交信息**: [Perf] hicache: Use the JIT kernel for the DSA indexer layer_first load (#33891)

Signed-off-by: adlashab <adlashab@amd.com>

### [51ed837](https://github.com/sgl-project/sglang/commit/51ed83752fb480189cd2cb56f3833eae96e7113c)

- **作者**: em-dreyer
- **时间**: 2026-11-30T22:50:03Z
- **提交信息**: [CI] diffusion: Use the main HF_TOKEN instead of the diffusion-specific secret (#54243)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [99f30aa](https://github.com/sgl-project/sglang/commit/99f30aa43fbe4b6270dfcfaf4b4c3ac62afe15f6)

- **作者**: desmond-intel
- **时间**: 2026-11-30T22:45:00Z
- **提交信息**: [Fix] minicpmv: Set loader attributes such as shared_experts_config on the inner model (#50277)

### [e5c7660](https://github.com/sgl-project/sglang/commit/e5c766023d1b09a27c09d9c35e49f597fb7eac99)

- **作者**: Dayuxiaoshui
- **时间**: 2026-11-30T22:42:00Z
- **提交信息**: [Perf] disaggregation: Enable TENT RDMA closest_tier_only by default (#52946)

### [2961ce1](https://github.com/sgl-project/sglang/commit/2961ce13b70a3c69ce043bc63ae20ed34990e903)

- **作者**: Wangyuane
- **时间**: 2026-11-30T22:19:16Z
- **提交信息**: [Fix] parser: Honor Qwen3.6-27B response template reasoning boundaries (#53548)

Co-authored-by: Wangyuaneee123 <352776470+Wangyuaneee123@users.noreply.github.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [3c62c91](https://github.com/sgl-project/sglang/commit/3c62c919d2c8f2bc74f68dbee902b9a97dd04a92)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T22:15:32Z
- **提交信息**: [Doc] skills: Add CI audit patterns from recent trims and simplify the CI skills (#54237)

### [f546072](https://github.com/sgl-project/sglang/commit/f546072262a35c9c07ee70afe8e2a5477044ebad)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T21:59:11Z
- **提交信息**: [Test] CI: Move superseded GPU e2e tests to nightly and trim inherited variant suites (#54045)

### [47db532](https://github.com/sgl-project/sglang/commit/47db53265deb10e5981a8e934183cf2769a82dac)

- **作者**: Qiaolin Yu
- **时间**: 2026-11-30T21:58:44Z
- **提交信息**: [Feat] speculative: Support SGLANG_SIMULATE_ACC_LEN in DFly (#52689)

### [4616431](https://github.com/sgl-project/sglang/commit/46164314e5d61b9a3be08928239a50485f696ade)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T21:43:47Z
- **提交信息**: [Fix] speculative: Run custom logit processors on each verify row's own history (#51820)

### [f862934](https://github.com/sgl-project/sglang/commit/f8629343f9f8d505a5b60f6b980296cf7b902918)

- **作者**: generalpacific
- **时间**: 2026-11-30T21:36:12Z
- **提交信息**: [Doc] install: Note the Rust toolchain a source install needs (#53565)

### [1bb4311](https://github.com/sgl-project/sglang/commit/1bb43116146648fe251e90d8acf50bf423438340)

- **作者**: Qiaolin Yu
- **时间**: 2026-11-30T21:10:47Z
- **提交信息**: [Feat] spec: DFly speculative decoding for Hunyuan-4-Flash (#51938)

### [435ab53](https://github.com/sgl-project/sglang/commit/435ab537cde015d50e6d9963341a2027df45c1b1)

- **作者**: Mick
- **时间**: 2026-11-30T21:04:17Z
- **提交信息**: [Perf] diffusion/MAGI: Run the MoE on fused routing and grouped expert GEMMs (#53949)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: WenhaoZhang <42087078+niehen6174@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8c6a8fc](https://github.com/sgl-project/sglang/commit/8c6a8fc2df92ca1345cd03e5b92a22d7565afab5)

- **作者**: yz-wqf
- **时间**: 2026-11-30T21:03:14Z
- **提交信息**: [Chore] ci: Grant yz-wqf CI permissions (#54172)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b5671a1](https://github.com/sgl-project/sglang/commit/b5671a197a3c5148f08ac3139d47689517d05caa)

- **作者**: Mick
- **时间**: 2026-11-30T21:02:33Z
- **提交信息**: [Test] diffusion: Check Nomas FP8 transfer synchronization directly (#53994)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [3282525](https://github.com/sgl-project/sglang/commit/3282525fb740da4c1fbde59bcbba2b5249a08e3b)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T20:49:32Z
- **提交信息**: [Chore] sampling: Move the MM pad shift check to req_types and fix two stale texts (#54228)

### [d3a0ca6](https://github.com/sgl-project/sglang/commit/d3a0ca6e726de30923127e68129fe7597636f7c1)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T20:43:08Z
- **提交信息**: [Refactor] scheduler: Add the guards for aborting a request on receipt (#49777)

### [7e32822](https://github.com/sgl-project/sglang/commit/7e32822b6d533ca1269e576fc900bdd105215cb0)

- **作者**: Yihao Wang
- **时间**: 2026-11-30T20:38:41Z
- **提交信息**: [Test] [MLU] server_args: Isolate platform facts in custom all-reduce default test (#54233)

### [71ebf96](https://github.com/sgl-project/sglang/commit/71ebf966a4913111485ddb655b97d8cd9c687ece)

- **作者**: chenxb002
- **时间**: 2026-11-30T20:25:35Z
- **提交信息**: [Fix] [MLU] distributed: Disable custom all-reduce by default (#50697)

Co-authored-by: chenxiaobing <chenxiaobing@cambricon.com>

### [886b79f](https://github.com/sgl-project/sglang/commit/886b79f1b960431721923b9341abb22858c0c3f8)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T19:23:12Z
- **提交信息**: [Perf] sampling: Gather and apply logit_bias in one Triton launch each (#54025)

### [042775c](https://github.com/sgl-project/sglang/commit/042775c7133e5f0cca76c020e56ae6f10ffbf5bc)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T19:22:28Z
- **提交信息**: [Perf] sampling: Reuse a decode step's sampling rows while its requests and slots are unchanged (#54024)

### [57d5896](https://github.com/sgl-project/sglang/commit/57d58964020fb0d0eed525d459e0e8cb526c12c5)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T19:16:52Z
- **提交信息**: [Refactor] scheduler: Move Req into managers/req.py (#54065)

### [814853f](https://github.com/sgl-project/sglang/commit/814853f92d5afb933b46f82a63cf5a184430c447)

- **作者**: Jimmy Shong
- **时间**: 2026-11-30T17:32:46Z
- **提交信息**: [Doc] docs: Remove references from the classify page (#54131)

### [f300e5f](https://github.com/sgl-project/sglang/commit/f300e5fa79be99c6f27d4af03a86eedb23b075f0)

- **作者**: WenhaoZhang
- **时间**: 2026-11-30T15:25:51Z
- **提交信息**: [Perf] diffusion: Default SM12.x attention to cuDNN SDPA with a Torch SDPA fallback (#52347)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [234a586](https://github.com/sgl-project/sglang/commit/234a5862651320108b70f70d2a0a3f8bd40f90d3)

- **作者**: Mick
- **时间**: 2026-11-30T15:16:50Z
- **提交信息**: [Perf] multimodal: Reduce peak GPU memory for large Kimi image downsampling (#52779)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [135e877](https://github.com/sgl-project/sglang/commit/135e87780c96eff203495c92c7eb4d00dbcf1422)

- **作者**: Mick
- **时间**: 2026-11-30T15:15:11Z
- **提交信息**: [Fix] rust-server: Accept configured media policies at startup (#53929)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [82d51db](https://github.com/sgl-project/sglang/commit/82d51db75150c3d5061784b117e16b2ddd5f7ffb)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-11-30T14:57:41Z
- **提交信息**: [Perf] diffusion: Decode Qwen-Image 2.1 edit references in parallel (#53951)

Signed-off-by: BBuf <1182563586@qq.com>

### [a8e5064](https://github.com/sgl-project/sglang/commit/a8e50640672e58438adfac617f84941ff9c00609)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-11-30T14:51:40Z
- **提交信息**: [CI] test: Skip Rust media URL tests on hosts behind a proxy (#54118)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ef6f167](https://github.com/sgl-project/sglang/commit/ef6f167dd291dec1fa3dd208b15dfae98be433d8)

- **作者**: sglang-bot
- **时间**: 2026-11-30T14:48:03Z
- **提交信息**: [Doc] blogs: Sync LMSYS SGLang blog cards (#54113)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [21ef22b](https://github.com/sgl-project/sglang/commit/21ef22b439ad573d7c0ead8cd38dc6b8bfdcb179)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-11-30T13:47:49Z
- **提交信息**: [Perf] diffusion: Replay multi-event Hy-Nomas video generation with Breakable CUDA Graph (#53939)

Signed-off-by: BBuf <1182563586@qq.com>

### [f69e723](https://github.com/sgl-project/sglang/commit/f69e7239f6d6928f492b5fa2d4da36764cd94959)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-11-30T13:11:33Z
- **提交信息**: [Perf] diffusion: Reuse reference VAE modes in Qwen-Image 2.1 edits (#53935)

Signed-off-by: BBuf <1182563586@qq.com>

### [082923c](https://github.com/sgl-project/sglang/commit/082923cc6bd969301b6957d7a5d5500eefc14894)

- **作者**: shun8686
- **时间**: 2026-11-30T13:02:45Z
- **提交信息**: [CI] [NPU] e2e: case-level topology and L3 HiCache GPQA coverage (#54119)

### [c070316](https://github.com/sgl-project/sglang/commit/c070316827796a1558601462bed8c907c9cfb956)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-11-30T12:15:34Z
- **提交信息**: [Perf] diffusion: Fuse GroupNorm and SiLU in the SM120 FLUX.2 reference encoder (#53636)

### [e24d051](https://github.com/sgl-project/sglang/commit/e24d05104465aff4c2a901bd26dece4f5fe8c134)

- **作者**: Jimmy Shong
- **时间**: 2026-11-30T12:14:21Z
- **提交信息**: [Doc] docs: Document activation monitors and Iris Content Guard (#54001)

### [91ba4d8](https://github.com/sgl-project/sglang/commit/91ba4d8d10d255c2982f8fc8ad1df33daf583b48)

- **作者**: ChangLiu0709
- **时间**: 2026-11-30T11:23:57Z
- **提交信息**: [Fix] [AMD] monokernels: Skip the target's capture check on a draft model's graph captures (#53137)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [bc9968e](https://github.com/sgl-project/sglang/commit/bc9968e1bd53f7b8538bd3185770a3cb32af7a33)

- **作者**: Kevin Mi
- **时间**: 2026-11-30T09:40:29Z
- **提交信息**: [Fix] [AMD] inkling2: Read the full sliding window in ROCm decode (#54027)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [352956d](https://github.com/sgl-project/sglang/commit/352956dc34f60d5be06cda7a2a8838034ed5b6de)

- **作者**: DarkSharpness
- **时间**: 2026-11-30T08:55:31Z
- **提交信息**: [Refactor] comm: Unify the fused all-reduce kernels into push / pull templates (#52087)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [135daf6](https://github.com/sgl-project/sglang/commit/135daf6d5a2508b958ac8622cc928a6f5ce693fb)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-11-30T08:53:08Z
- **提交信息**: [Doc] cookbook: Render AgentX sidecar-mode launches with their pinned srt-slurm (#54054)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b7f51f4](https://github.com/sgl-project/sglang/commit/b7f51f48d94a4606eb933ad0ea19bd9ed14179b6)

- **作者**: YAMY
- **时间**: 2026-11-30T08:41:31Z
- **提交信息**: [Refactor] megakernel-binding: Offer the SWA key layout through KvPoolView (#52920)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0b5bbdd](https://github.com/sgl-project/sglang/commit/0b5bbdd3967bd85626cfa122f3e5240ea0e7520f)

- **作者**: YAMY
- **时间**: 2026-11-30T08:39:59Z
- **提交信息**: [Fix] speculative: Keep superseded chain verify buffers alive for captured graphs (#52927)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4550d0d](https://github.com/sgl-project/sglang/commit/4550d0d6e095dff6a5fcd5b77136d0e99587125e)

- **作者**: cyxu0401
- **时间**: 2026-11-30T08:24:36Z
- **提交信息**: [Feat] minicpm5: Add MiniCPM5-15B-A2.5B support (#52071)

Co-authored-by: xuchengyang <xuchengyang@modelbest.cn>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [4d86ea2](https://github.com/sgl-project/sglang/commit/4d86ea2ea51aa52819c05b61ba57410ba1f5e92a)

- **作者**: Shuxiao Xie
- **时间**: 2026-11-30T08:21:30Z
- **提交信息**: [Fix] mem_cache: Make PLE logical clearing safe while KV memory is offloaded (#40480)

Co-authored-by: sha7doww <sha7doww@users.noreply.github.com>
Co-authored-by: Zhiqiang Xie <zqx@meta.com>

### [6d630df](https://github.com/sgl-project/sglang/commit/6d630df4674a100d74867c0fb08a048b117802d0)

- **作者**: pllimax
- **时间**: 2026-11-30T08:15:31Z
- **提交信息**: [Test] [NPU] qwen3.6-27b: restore eval batch 16 and trim decode graph sizes (#54020)

### [6ab2301](https://github.com/sgl-project/sglang/commit/6ab2301a23a1b49749629d3489b208cfbd1c423b)

- **作者**: Xinyu Jiang
- **时间**: 2026-11-30T08:09:32Z
- **提交信息**: [Fix] [AMD] attention: Default deterministic inference to Triton on HIP (#48083)

Co-authored-by: Zhiyao Jiang <jessicajiang324@gmail.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [7f43eb0](https://github.com/sgl-project/sglang/commit/7f43eb06f5edb498aa49fc939b10367ed2e67929)

- **作者**: Han-Yin Chang
- **时间**: 2026-11-30T07:33:16Z
- **提交信息**: [Fix] diffusion: Keep the linear+GELU fusion mounted on layerwise-offloaded weights (#53477)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [2fd87d7](https://github.com/sgl-project/sglang/commit/2fd87d71fe8485bcd9338541b3fe186ad3f4dfa3)

- **作者**: Han-Yin Chang
- **时间**: 2026-11-30T07:33:10Z
- **提交信息**: [Fix] diffusion/hunyuan: Align HunyuanVideo request sizes to the 16-pixel patch grid (#53243)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [ccaf6a3](https://github.com/sgl-project/sglang/commit/ccaf6a3baff2890822f2f429b8d3c4df71f7e2ec)

- **作者**: Noridom1
- **时间**: 2026-11-30T07:33:03Z
- **提交信息**: [Perf] [NVIDIA] attention/fa4: Skip the hd256 KV copy on SM90 for strided paged caches (#52080)

Signed-off-by: Noridom1 <phucnlt2@greennode.ai>

### [f0df902](https://github.com/sgl-project/sglang/commit/f0df902bf48b1eebbe4bce41a15095cbbebfd339)

- **作者**: Ziru
- **时间**: 2026-11-30T07:28:23Z
- **提交信息**: [Doc] [XPU] Cookbook: Update to the cookbook for models supported by Intel Arc Pro B-Series GPUs (#47370)

Co-authored-by: Niu Ziru <niuziru@a4bf018d3341.jf.intel.com>

### [d092854](https://github.com/sgl-project/sglang/commit/d092854f5f57f69078737e253a34b38697b999a9)

- **作者**: Ziru
- **时间**: 2026-11-30T07:26:02Z
- **提交信息**: [Doc] [CPU] Cookbook: Updated the component to include model startup commands for CPU-supported models. (#53276)

Co-authored-by: Niu Ziru <niuziru@a4bf018d3341.jf.intel.com>

### [91c9a8d](https://github.com/sgl-project/sglang/commit/91c9a8d59cb23db0c2a8e1273d607883b85f35a9)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-11-30T07:25:42Z
- **提交信息**: [Perf] Kernels: Use wider SM120 query tiles for long packed self-attention (#53621)

### [4ef6d17](https://github.com/sgl-project/sglang/commit/4ef6d17041d2fa9746bebc64590b2a157cb5e4ce)

- **作者**: amote-i
- **时间**: 2026-11-30T07:24:37Z
- **提交信息**: [Doc] [NPU] docs: update validated image version to b060 on npu (#54019)

### [6d7573d](https://github.com/sgl-project/sglang/commit/6d7573d3bfb5044cb61d7f9748c18ad13cfa89fa)

- **作者**: 黄孝君
- **时间**: 2026-11-30T07:00:18Z
- **提交信息**: [CI] docker: Bump NPU kernel and memfabric versions (#53960)

### [51b06ff](https://github.com/sgl-project/sglang/commit/51b06ff44fea87f80bc292928d597c4738df79fc)

- **作者**: Peng Xingchen
- **时间**: 2026-11-30T06:53:26Z
- **提交信息**: [Feat] [NPU] dsa: Support RoPE0 C8 KV cache for GLM-5.3 Flash (#52774)

### [c8872b9](https://github.com/sgl-project/sglang/commit/c8872b96c26c7ae3f02bc9e5c57fd846b7dbd6e1)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-11-30T06:52:01Z
- **提交信息**: [Perf] diffusion: Reuse the gate and up projection input in the PixelUMM FP8 decoder (#53783)

### [0a0dfbc](https://github.com/sgl-project/sglang/commit/0a0dfbc3fb74c216b7438bb8fc32d73f6862f7f1)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-11-30T06:41:53Z
- **提交信息**: [Perf] diffusion: Reuse MiniMax-H3 reference vision features across edit prompts (#53576)

### [bfe2718](https://github.com/sgl-project/sglang/commit/bfe2718f70d771008035f854289cfa1a6dfb6029)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T06:32:46Z
- **提交信息**: [Fix] mega_moe: Bound ERNIE eager decode by the automatic request cap (#54018)

### [9f1a9f6](https://github.com/sgl-project/sglang/commit/9f1a9f6273386d2ab99ac6f215c96ce2bde47a96)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-11-30T06:28:48Z
- **提交信息**: [Perf] Diffusion: Reuse decoded PNG references across edit requests (#53606)

### [bb37ae1](https://github.com/sgl-project/sglang/commit/bb37ae162d7026d77b47bdb33dc31cea7a1711f7)

- **作者**: Richard Wang
- **时间**: 2026-11-30T06:21:40Z
- **提交信息**: [Fix] diffusion/pi05: Skip LeRobot processor state in weight discovery (#52943)

Co-authored-by: yufoo1 <yufoo1.cs@gmail.com>

### [cc0a006](https://github.com/sgl-project/sglang/commit/cc0a00696a598742c1d00c9b1616dc05fd3cc856)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T06:13:19Z
- **提交信息**: [Test] unit: Speed up the slowest CPU unit tests (#54015)

### [1dfb18c](https://github.com/sgl-project/sglang/commit/1dfb18c785621dfe7262d6dd427fdc280c01b55f)

- **作者**: Kevin Mi
- **时间**: 2026-11-30T06:09:29Z
- **提交信息**: [Feat] [AMD] inkling2: Support Inkling-2-Mini on MI35x (#52751)

Co-authored-by: Chunan Zeng <zcnrex@gmail.com>
Co-authored-by: Ke Bao <ispobaoke@gmail.com>
Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>
Co-authored-by: Kate Cheng <203210648+katec846@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <35585791+BBuf@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Long(Tony) Lian <longlian@berkeley.edu>

### [476de35](https://github.com/sgl-project/sglang/commit/476de359188a7ddd092a34dfc0f6bf63f3d5a7ab)

- **作者**: Kevin Mi
- **时间**: 2026-11-30T05:51:10Z
- **提交信息**: [Refactor] [AMD] kimi-k3: Compose KimiK3MoE's gfx950 paths instead of a mixin (#51369)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [04b4556](https://github.com/sgl-project/sglang/commit/04b45569987488a6fd6c5f6a1ff2cdda0ae415c5)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T05:42:00Z
- **提交信息**: [Refactor] watermark: Seed each request's watermark once and skip the commits of unfinished chunks (#53680)

### [00c1bf1](https://github.com/sgl-project/sglang/commit/00c1bf18808221a44a6cb0833a92424975771b5b)

- **作者**: Kevin Mi
- **时间**: 2026-11-30T05:36:03Z
- **提交信息**: [Feat] [AMD] model: Add Inkling-2-Small MI35x support (#50187)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a514435](https://github.com/sgl-project/sglang/commit/a514435a8628d3a99dd80a6ac5fa6ce5b63c3c71)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T05:29:21Z
- **提交信息**: [Perf] sampling: Write each request's logit_bias once at admission and apply it by slot (#53695)

### [9998c01](https://github.com/sgl-project/sglang/commit/9998c0155238a3c24a95b1083212be4c61d32853)

- **作者**: Serge Panev
- **时间**: 2026-11-30T05:28:18Z
- **提交信息**: [Feat] [NVIDIA] hicache: Default to buffer_only staging on GPUs that share host memory (#51958)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0d4d571](https://github.com/sgl-project/sglang/commit/0d4d571d6578b175e233c77dc808cb1591206757)

- **作者**: AIbin
- **时间**: 2026-11-30T05:27:02Z
- **提交信息**: [Feat] ernie55: Serve the Python chat template, FP4 MegaMoE and DSpark FP8 draft (#51236)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [bc91a11](https://github.com/sgl-project/sglang/commit/bc91a114b24fd8d387a7525a1606daadc3f1336d)

- **作者**: ashwini rathi
- **时间**: 2026-11-30T05:10:28Z
- **提交信息**: [CI] [Intel] ci/xpu: Run scheduled PR Test (XPU) every 3 hours in a single job (#53861)

### [9f944e0](https://github.com/sgl-project/sglang/commit/9f944e00e4fc2f8e3c737041cb07cc32b8db5114)

- **作者**: Cao E
- **时间**: 2026-11-30T04:58:52Z
- **提交信息**: [Fix] [XPU] graph: make sgl-kernel scratchpads graph-safe with shared workspace and dual compatibility (#50900)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [7258c2c](https://github.com/sgl-project/sglang/commit/7258c2c8c0da352e4c74fa2aadbbcff34817442c)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-11-30T04:53:47Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches to InferenceX main a76d56f2 (#53988)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3088804](https://github.com/sgl-project/sglang/commit/3088804ea6add3c4838645a5325bc803e5cb0256)

- **作者**: William Hu
- **时间**: 2026-11-30T04:38:38Z
- **提交信息**: [Fix] [NVIDIA] kimi-k3: Replay SGLang's verify graph for batches the K3.1 megakernel does not serve (#53421)

### [8ccd7e5](https://github.com/sgl-project/sglang/commit/8ccd7e56df8783bed59dbd57346ee7eba3f1dfd5)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T04:01:21Z
- **提交信息**: [Refactor] speculative: Replace DSpark's simulated greedy None with a greedy SamplingBatchInfo and read facts (#53682)

### [94a5b49](https://github.com/sgl-project/sglang/commit/94a5b498c9a30b99e1add86ece935dd58cdd00c6)

- **作者**: Lee Nau
- **时间**: 2026-11-30T03:51:00Z
- **提交信息**: [Fix] attention: Default SM100 MHA to fa4 when trtllm-gen has no kernels for the head dims (#52653)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [2d8ce7e](https://github.com/sgl-project/sglang/commit/2d8ce7ebe1d11d44f1973912cb39426650a900fa)

- **作者**: heziiop
- **时间**: 2026-11-30T03:41:00Z
- **提交信息**: [Perf] [NPU] mem-cache: Use AscendC scatter for MLA cache writes (#53530)

### [fd3c7f6](https://github.com/sgl-project/sglang/commit/fd3c7f64615b944acd43c76e4f494158accb34e0)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T03:22:08Z
- **提交信息**: [Refactor] sampling: Make the watermark stage edit logits only and leave the draw to the pipeline (#53664)

### [1a88071](https://github.com/sgl-project/sglang/commit/1a88071a0a9a53dfa86821f052d3f1d87b32136d)

- **作者**: Lee Nau
- **时间**: 2026-11-30T03:21:58Z
- **提交信息**: [Chore] deps: Bump FlashInfer to 0.7.5.post1 (#51964)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [3810e97](https://github.com/sgl-project/sglang/commit/3810e9755552a62d6fd1d148be80506465beea1f)

- **作者**: sherdavincl9
- **时间**: 2026-11-30T03:09:53Z
- **提交信息**: [Feat] [NPU] ple: Support embedding offload with UVA (#41530)

### [bc557ab](https://github.com/sgl-project/sglang/commit/bc557abe8d1d854a491fd304ea0584e5b13417d4)

- **作者**: Hồ Sỹ Thế
- **时间**: 2026-11-30T03:08:04Z
- **提交信息**: [Feat] gdn: Bit-exact tuple replay for linear-chain spec verify (#42388)

Co-authored-by: BBuf <35585791+BBuf@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [aaacf50](https://github.com/sgl-project/sglang/commit/aaacf5095b779b6c1009d41bb1c3017792611a3c)

- **作者**: lingxling
- **时间**: 2026-11-30T03:07:58Z
- **提交信息**: [Feat] [NVIDIA] attention: Support DSA dense prefill on SM120 (#51473)

### [c364da7](https://github.com/sgl-project/sglang/commit/c364da75abc97dc407f90a27c0bf35d747ef4113)

- **作者**: Han-Yin Chang
- **时间**: 2026-11-30T03:07:51Z
- **提交信息**: [Fix] diffusion/cosmos3: Stream the Nano DiT in auto mode when it does not fit the GPU (#52122)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [80dc25f](https://github.com/sgl-project/sglang/commit/80dc25fdc0b3e8d8c52c53f8878b9c71189db0e6)

- **作者**: team-ai-agent
- **时间**: 2026-11-30T02:58:57Z
- **提交信息**: [Doc] [Intel] cookbook: add validated Xeon recipes for 23 autoregressive models (#50798)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: xinguozhu-2026 <xinguo.zhu@intel.com>
Co-authored-by: nzr-niu <ziru.niu@intel.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [eba6e40](https://github.com/sgl-project/sglang/commit/eba6e409404e78f3872ea5f0b63d27ef17cb8158)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-11-30T02:57:39Z
- **提交信息**: [Perf] diffusion: Reuse Hy-Nomas single-key camera projections across denoising steps (#53854)

### [fb7dc3e](https://github.com/sgl-project/sglang/commit/fb7dc3ee9ee694f0e9a3e6424451f2544b4d03e4)

- **作者**: Benjamin Truong
- **时间**: 2026-11-30T02:57:35Z
- **提交信息**: [Fix] deps: Raise fastokens floor to >=0.3.5 to avoid an HTTP-process deadlock (#51428)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e4da960](https://github.com/sgl-project/sglang/commit/e4da960392ebec03a3e2201a77346b7feccaf0d1)

- **作者**: Kailash Ranganathan
- **时间**: 2026-11-30T02:56:32Z
- **提交信息**: [Fix] lora: Correct GLM-5.3 Flash projection dimensions (#42795)

Co-authored-by: hanahhh <91857895+hanahhh@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8846981](https://github.com/sgl-project/sglang/commit/8846981b48a42efef6f1fc75ed40dd87b056d579)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T02:46:53Z
- **提交信息**: [Refactor] sampling: Group `SamplingBatchInfo` by writer and make `set_step_state` the one launch writer (#53657)

### [68c0235](https://github.com/sgl-project/sglang/commit/68c023569b278e770794b5b5971d1792ac63ab6a)

- **作者**: weireweire
- **时间**: 2026-11-30T02:45:12Z
- **提交信息**: [Perf] [NVIDIA] megakernel-binding: Skip the Protocol check in megakernel_can_run_graph without a tensor entry (#51690)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [356e475](https://github.com/sgl-project/sglang/commit/356e47594239d39c46c2547767950295b2621d6c)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T02:34:14Z
- **提交信息**: [Test] unit: Trim the per-commit CPU unit suite to high-signal tests (#53964)

### [36dfb75](https://github.com/sgl-project/sglang/commit/36dfb751a17e4128c6aa597572104506a6a8d1ee)

- **作者**: Ma Mingfei
- **时间**: 2026-11-30T02:21:42Z
- **提交信息**: [Perf] [Intel] cpu-kernels: Add L2 dequant cache for INT4 GEMM/MoE, optimize MoE block align, and split MXFP4 kernels (#53508)

### [3fc10a6](https://github.com/sgl-project/sglang/commit/3fc10a64a61ff93dff9897186c0246b1c8ed3b08)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T02:17:27Z
- **提交信息**: [Refactor] sampling: Store the stage facts in `SamplingFacts` and delete `VerifyRoute` (#53655)

### [0a3ec43](https://github.com/sgl-project/sglang/commit/0a3ec43026a23d71a9cb73acce21c6f583969805)

- **作者**: Shangming Cai
- **时间**: 2026-11-30T02:13:12Z
- **提交信息**: [Fix] encoder: Report an unsent embedding and a missing port over gRPC instead of answering success (#51139)

### [011c67e](https://github.com/sgl-project/sglang/commit/011c67e9daeb44c059787096bde6149fe35ff22b)

- **作者**: Shangming Cai
- **时间**: 2026-11-30T02:12:49Z
- **提交信息**: [Fix] encoder: Close video decoders on every exit of the video loading path (#51125)

### [faa190e](https://github.com/sgl-project/sglang/commit/faa190e24a93f49150750fdb0bd3bc270f4ab254)

- **作者**: Eric (Fengwei) Zhang
- **时间**: 2026-11-30T01:51:53Z
- **提交信息**: [Fix] qwen4: Align fused verify state rows with PP commit (#51216)

### [1d758d9](https://github.com/sgl-project/sglang/commit/1d758d9548a713fbe4248b9c299f4b5bb16517e2)

- **作者**: Meng, Hengyu
- **时间**: 2026-11-30T01:36:00Z
- **提交信息**: [Feat] xpu: Consolidate simple XPU enablements (#52622)

Co-authored-by: Ranjan Debnath <ranjan.debnath@intel.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: adithyaarvind999 <adithya.arvind@intel.com>
Co-authored-by: Shaojun Liu <61072813+liu-shaojun@users.noreply.github.com>

### [16539bf](https://github.com/sgl-project/sglang/commit/16539bf4e5587320305d38e06692ac7591d3c935)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T01:30:01Z
- **提交信息**: [Refactor] sampling: Store the sampler param facts once in `SamplingFacts` (#53649)

### [e67f5cc](https://github.com/sgl-project/sglang/commit/e67f5cc7464a55ad2bb24b6f790a65773cbdd5b9)

- **作者**: AndyLi429
- **时间**: 2026-11-30T01:27:12Z
- **提交信息**: [Perf] [NPU] deepseek-v4.1: Fuse A3 and A5 mHC pre-mix with CANN V2 (#53057)

Co-authored-by: AndyLi429 <AndyLi429@noreply.gitcode.com>

### [0f173a4](https://github.com/sgl-project/sglang/commit/0f173a4cf4783fe47bd0d8b3e312b189a427f6dc)

- **作者**: sglang-bot
- **时间**: 2026-11-30T01:23:57Z
- **提交信息**: [Chore] [AMD] monokernels: Pin sgl-amd-mono at 48b650ef (#53867)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [347450d](https://github.com/sgl-project/sglang/commit/347450da7c147e564da448214dd7f6b01bc4bedb)

- **作者**: Dan Jiang
- **时间**: 2026-11-30T01:23:51Z
- **提交信息**: [Perf] hunyuan_v4_flash: Single-pass iHC post + pre + RMSNorm on SM90 (#53156)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8a29a29](https://github.com/sgl-project/sglang/commit/8a29a29f6786e4d9c4174fb1014f51d9328088bd)

- **作者**: Bach Nguyen
- **时间**: 2026-11-30T01:23:45Z
- **提交信息**: [Fix] openai: Return 400, not 500, for a malformed legacy response_format.schema (#53448)

Co-authored-by: Jimmy Nguyen <bachng@amazon.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [6408532](https://github.com/sgl-project/sglang/commit/64085326d5777d5471b9f3740404b752ad09a7b8)

- **作者**: Nikolai
- **时间**: 2026-11-30T01:23:38Z
- **提交信息**: [Perf] [AMD] Qwen3.5/Qwen3.8: Opt-in AITER FlyDSL causal conv1d prefill (#41879)

Co-authored-by: Claude <noreply@anthropic.com>

### [3a18a97](https://github.com/sgl-project/sglang/commit/3a18a97c6a171318806772b92e96a574032438c0)

- **作者**: ashwini rathi
- **时间**: 2026-11-30T01:22:08Z
- **提交信息**: [CI] [Intel] ci/xpu: Add a job-started guard that refuses PR-authored workflows on XPU runners (#53009)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [61baa7f](https://github.com/sgl-project/sglang/commit/61baa7f0bd3517929b5764e63130edf1019ab2b8)

- **作者**: Mick
- **时间**: 2026-11-30T01:20:56Z
- **提交信息**: [Fix] diffusion: Run Z-Image padding tests with the required runtime (#53931)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [48df79d](https://github.com/sgl-project/sglang/commit/48df79dfbdad93a37ae9e5c552ce8488cec0bc1e)

- **作者**: chenxb002
- **时间**: 2026-11-30T01:19:41Z
- **提交信息**: [Feat] [MLU] ops: Add fused operator support (#49228)

### [d87b491](https://github.com/sgl-project/sglang/commit/d87b491357a0bf13e5a0f3c1bb7f3fc888eee5d2)

- **作者**: kpjeeja
- **时间**: 2026-11-30T01:16:18Z
- **提交信息**: [Fix] HiCache: NIXL Tier-3 Bug Fixes (#39550)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [086ebbd](https://github.com/sgl-project/sglang/commit/086ebbd5ff945f41d2c26fcefd70dbe8cdda9146)

- **作者**: dqh1900013087-tech
- **时间**: 2026-11-30T01:05:24Z
- **提交信息**: [Fix] [NPU] Hicache: support layer-first split MLA pages in Mooncake L3 (#53472)

### [db88d15](https://github.com/sgl-project/sglang/commit/db88d15323728480c2bc1c7bc4fbd55609fcfec6)

- **作者**: Liangsheng Yin
- **时间**: 2026-11-30T00:26:35Z
- **提交信息**: [Refactor] sampling: Read the per-slot sampling table by index in the graphs; delete the gather reuse (#53197)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1312
- **最后更新**: 2026-11-29T00:18:57Z

## 提交统计

- **昨日提交总数**: 9
- **提交者数量**: 2
- **主要提交者**: DefTruth, Butterfingrz

## AI分析总结

## 昨日提交分析（vipshop/cache-dit，共9条）

### 1. 主要更新类型
- **功能新增**：OpenAI 兼容图像/视频服务（Ray 轻量服务）、core 安装 extra
- **Bug 修复**：Ulysses BF16 O scale 字节打包错误
- **文档更新**：占比最高，README 快速开始、加速图表、模型链接、社区推荐等多轮打磨

### 2. 关键变更点与项目方向的关系
- **服务化能力扩展**：新增 OpenAI 兼容图像与视频服务（PR #1437、#1439），将 cache-dit 从纯推理引擎扩展为可直接对接 OpenAI 生态的服务组件，与 README 中"Inference Engine"定位互补，降低接入门槛。
- **量化精度修复**：`fix(ulysses)` 将 BF16 scale 以两个整数字节写入，修复 CUDA packer 中 FP16→U8 的错误转换，并补充 FP6/FP8 回归测试——直接保障量化推理正确性，呼应 README 强调的 Quantization 能力。
- **易用性提升**：core 安装 extra 让用户按需安装依赖；FLUX/H3 加速图表合并与基线对齐，强化性能宣传。

### 3. 对项目的影响与潜在意义
- 服务接口标准化后，可无缝接入现有 LLM/多模态调用链路，扩大用户群与社区集成（README 中 community integration 章节同步更新）。
- 量化 bug 修复提升多卡 Ulysses 并行 + 量化场景的可信度，是生产可用性的关键补强。
- 大量文档迭代表明项目正面向公开发布/推广阶段做打磨（PyPI 下载徽章、示例命令细化）。

### 4. 值得关注的技术点
- BF16 scale 打包：需注意跨 dtype 的字节级布局约定，新增的 FP6/FP8 双布局回归测试是良好实践。
- Ray + OpenAI 兼容服务的轻量实现，以及 H3 基准明确标注 PCIe 无 NVLink、单 GPU AdaLN 基线等细节，体现性能宣称的严谨性。
- 图像响应序列化优化（PR #1439），对服务吞吐有实际收益。

### 5. 对项目发展的整体影响
结合 README（PyTorch 原生 DiT 推理引擎，主打 Cache、并行、量化、CPU Offload），本批提交呈现"**一条主线 + 一条保障线**"的推进：主线是通过 OpenAI 兼容服务化和安装/文档优化扩大可用场景与用户触达；保障线是修复量化打包 bug 并补测试，夯实核心推理正确性。文档类提交虽多，但系统性地统一了性能图表、社区推荐与快速开始，说明项目正在为更广泛的社区采用做准备，整体处于功能成熟后的生态化与工程化加固阶段。

## 详细提交记录

### [19f86a5](https://github.com/vipshop/cache-dit/commit/19f86a52a06ed7e95176f338b583e9828f88ca83)

- **作者**: DefTruth
- **时间**: 2026-11-30T14:53:49Z
- **提交信息**: docs: justify README paragraphs and use explicit anchors (#1446)

Wrap prose paragraphs in <p align="justify">, and replace the markdown
emphasis, inline code and links inside them with <strong>/<code>/<a href>,
since GitHub parses such blocks as raw HTML.

### [094675c](https://github.com/vipshop/cache-dit/commit/094675ce57ac584ff2afe58bfda7b2a38651d8e2)

- **作者**: DefTruth
- **时间**: 2026-11-30T14:18:34Z
- **提交信息**: Update README.md

### [45c1c0a](https://github.com/vipshop/cache-dit/commit/45c1c0a4a0ac61e11eb89c83cd5f889c099d2f83)

- **作者**: DefTruth
- **时间**: 2026-11-30T14:16:28Z
- **提交信息**: Update README.md

### [f542f4c](https://github.com/vipshop/cache-dit/commit/f542f4c4a7f4cdd319f06b56a518eb1fb80e4108)

- **作者**: Butterfingrz
- **时间**: 2026-11-30T14:04:08Z
- **提交信息**: fix(ulysses): preserve BF16 O scale bytes (#1442)

Write the rounded BF16 scale as two integer bytes to avoid the
incorrect FP16-to-U8 conversion in the CUDA O packers. Add FP6
and FP8 regression coverage for both output layouts.

Signed-off-by: Butterfingrz <134290906+Butterfingrz@users.noreply.github.com>

### [8b96cbc](https://github.com/vipshop/cache-dit/commit/8b96cbcf6cda4d597c79dc3f93982b18c91229f4)

- **作者**: DefTruth
- **时间**: 2026-11-30T10:49:45Z
- **提交信息**: docs: polish README quick start and figures (#1441)

* docs: refresh README quick start and figures

* docs: align speedup baseline bars

* docs: align speedup bar rows horizontally

* docs: remove other platforms wording

* docs: expand H3 curl introduction

* Update README.md

* Update README.md

* Clarify cache acceleration in FLUX command example

Updated README to clarify cache acceleration in FLUX command.

* Update README.md

* Update README.md

* Update community integration section in README

Reorganized integration and recommendation sections for clarity.

* docs: clarify community recommendations

* docs: clarify community endorsements

* docs: restore community usage recommendation

### [2f1d3c7](https://github.com/vipshop/cache-dit/commit/2f1d3c795f8a7629c10c39a661e030c1d3c616cc)

- **作者**: DefTruth
- **时间**: 2026-11-30T09:53:24Z
- **提交信息**: docs: combine FLUX and H3 speedup figures (#1440)

### [8df82b0](https://github.com/vipshop/cache-dit/commit/8df82b0fbf7f461638c6bf17c14f97e823c42161)

- **作者**: DefTruth
- **时间**: 2026-11-30T09:13:47Z
- **提交信息**: Add core installs, faster image responses, and OpenAI Videos (#1439)

* Add core installation extra

* Optimize image response serialization

* Add OpenAI-compatible video serving

* Document video serving in generate CLI skill

* Update MiniMax H3 serving recipe and docs

* Clarify H3 single GPU AdaLN baseline

* Clarify H3 benchmark uses PCIe without NVLink

* Add cache-safe H3 no-NVLink figure

### [1c838d6](https://github.com/vipshop/cache-dit/commit/1c838d657dcf6dcb9d4c3c9e11a79ce49b9173c4)

- **作者**: DefTruth
- **时间**: 2026-11-30T07:03:31Z
- **提交信息**: Revise model names and links in README

Updated model names and links in the README to reflect recent changes and corrections.

### [65489e1](https://github.com/vipshop/cache-dit/commit/65489e1bc9ca09f9ad02982ef0ea844137c63d0f)

- **作者**: DefTruth
- **时间**: 2026-11-30T02:15:33Z
- **提交信息**: Merge pull request #1437 from vipshop/feat/serve-ray-openai

Add lightweight OpenAI-compatible image serving with Ray

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 97925
- **最后更新**: 2026-12-01T03:11:33Z

## 提交统计

- **昨日提交总数**: 68
- **提交者数量**: 57
- **主要提交者**: Xun Sun, hcl, Isaac M. Thompson

## AI分析总结

# vLLM 昨日提交综合分析（共 68 条）

## 一、主要更新类型
- **Bug 修复**（占比最高，约 45%）：覆盖内核、量化、多模态、投机解码、配置等领域，含非整除专家数越界读、64 位行偏移、`num_threads` 拒绝布尔值等边界问题。
- **性能优化**：CUDA 图（含可断点版本）、MoE GEMM、KV 缓存、Triton 内核调优、投机解码融合 draft metadata 更新。
- **功能新增**：Rust 前端能力扩展（gRPC、共享内存 mm 缓存、fastokens 编码）、EPD 的 KV-only decode 路径、Responses API 工具搜索、DP 协调器超时配置、多量化格式支持。
- **重构与清理**：MyPy 类型检查扩展至 tests/、设备抽象统一、编译缓存简化、Preload 启动逻辑简化、移除 MiniMax 死代码。
- **可观测性/文档/CI**：KV Offload CPU 块淘汰指标上报、CODEOWNERS 路由、配方文档、模型族标注回归检查。

## 二、关键变更与项目方向
- **Rust 前端持续演进**：新增 `GrpcLlm`、共享内存缓存，并多处与 Python 前端行为对齐（工具名、max_output_tokens 上限、批量提示上限），呼应"fast serving"目标。
- **硬件平台多元化**：XPU/Intel、ROCm/AMD、Ascend、SM12x（Rubin）相关修复密集，项目正降低对单一硬件依赖。
- **投机解码成熟化**：EAGLE 草稿模型 RMSNorm、Mistral 配置隔离、QSA side cache 融合元数据更新，进入精细化打磨阶段。
- **KV 缓存与 disaggregated serving**：KV Connector 轮询优化、CPU LRU 堆压缩消除 O(n) 停顿、MoRI-IO 传输、EPD 的 KV-only decode，KV 管理与预填充-解码分离成为核心抓手。
- **量化生态扩展**：MXFP4（Rubin K=64 block-scaled MMA 用于 DeepSeek-V4.1 专家 GEMM）、FP8、INC FP8、W8A8 INT8 预处理，持续投入低成本推理。

## 三、项目影响
- **稳定性提升**：大量边界条件修复（进程 fork 后 CUDA 初始化、越界读、dtype 保持）显著降低生产崩溃风险；启动超时可配置、参数校验、淘汰指标上报共同增强可运维性。
- **开发者体验**：Responses API 对齐 OpenAI 生态、启动逻辑简化、MyPy 覆盖扩展、文档修复，降低使用与维护门槛。
- **代码库健康度**：移除 MiniMaxText01 无用线性注意力代码，减少维护负担。

## 四、值得关注的技术点
- **MXFP4 走向可用**：cutlass MoE 越界修复与可断点 CUDA 图是关键进展。
- **FlexAttention 混合模型大 KV 块**与 **Triton 可调 BLOCK_SIZE**：内核对不同平台自适应能力增强。
- **EPD 架构灵活性**：通过 Python 层接口组合出 KV-only decode，无需重写核心引擎。
- **AI 辅助协作常态化**：多条提交出现 Claude、Codex、Copilot、`vllm-agent` 共同署名，需持续关注其对代码审查质量的影响。

## 五、整体评价
这批提交围绕 README 所述 "easy, fast, and cheap LLM serving" 三大目标：**fast** 通过 CUDA 图、KV 优化、内核与投机解码调优压低延迟；**cheap** 通过多量化格式与多硬件支持降低成本；**easy** 通过 Rust/Python 对齐、类型检查与文档改善体验。项目已进入"广度铺开 + 深度打磨"并行的成熟阶段，重心从新增大功能转向跨平台兼容、边界健壮性与生产就绪性，为大规模多模态与长上下文场景奠定基础。

## 详细提交记录

### [fa75129](https://github.com/vllm-project/vllm/commit/fa751295eef1d9c7c399dd3c1e4c0c47dfc3f795)

- **作者**: Ganesh Jagadeesan
- **时间**: 2026-11-30T23:32:11Z
- **提交信息**: [Bugfix][Cohere] Select RMSNorm for EAGLE drafts (#70888)

Signed-off-by: Chandrasekhara Ganesh Jagadeesan <ganesh.jagadeesan@cohere.com>
Signed-off-by: Ganesh Jagadeesan <ganesh.jagadeesan@cohere.com>
Co-authored-by: North Code <noreply@cohere.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [deeb0ad](https://github.com/vllm-project/vllm/commit/deeb0ad9511b2569867c7fa7ee8b6a854ca8d27a)

- **作者**: Martin Hickey
- **时间**: 2026-11-30T23:25:37Z
- **提交信息**: [MyPy][9/N] Parent rollups and enable `tests/` (#62891)

Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [9fe4317](https://github.com/vllm-project/vllm/commit/9fe4317d5d3392f0d3a0bb214e571a28aa5a1bcd)

- **作者**: Nick Hill
- **时间**: 2026-11-30T23:16:48Z
- **提交信息**: [KV Connector] Poll for finished KV transfers between steps (#69701)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Sy03 <1370724210@qq.com>
Co-authored-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [56a7bf4](https://github.com/vllm-project/vllm/commit/56a7bf43c4adbd9d893ed7a311620f09f09539ca)

- **作者**: Isaac M. Thompson
- **时间**: 2026-11-30T22:33:12Z
- **提交信息**: [Perf][BatchInvariant] Use breakable CUDA graphs for MXFP4 models (#68467)

Signed-off-by: Imthomp <it238@byu.edu>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [c63ee43](https://github.com/vllm-project/vllm/commit/c63ee4376ab5e588a1d2272053f85b50435e0c69)

- **作者**: John Calderon
- **时间**: 2026-11-30T22:23:19Z
- **提交信息**: [Bugfix][DeepSeek-V4.1] Use Rubin's K=64 block-scaled MMA in specialized-decode routed-expert GEMMs (#70867)

Signed-off-by: John Calderon <jcalderon@nvidia.com>

### [1f9a1e4](https://github.com/vllm-project/vllm/commit/1f9a1e4cbcac9c744f2e9bb20151172d4ccb56e2)

- **作者**: Yih-Dar
- **时间**: 2026-11-30T21:49:11Z
- **提交信息**: [Bugfix] Qwen3-VL video: replace the placeholder transformers replaces (huggingface/transformers#51229) (#70521)

Signed-off-by: ydshieh <ydshieh@users.noreply.github.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: ydshieh <ydshieh@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [867d790](https://github.com/vllm-project/vllm/commit/867d79083317f73c716a925db80392f2e6b37996)

- **作者**: Ilyas Moutawwakil
- **时间**: 2026-11-30T21:23:57Z
- **提交信息**: [Transformers backend] Use the flat `get_*_embeddings` when models have them (#69934)

Signed-off-by: IlyasMoutawwakil <moutawwakil.ilyas.tsi@gmail.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [2cbf899](https://github.com/vllm-project/vllm/commit/2cbf899168b177029dcb24d77e560d9f281546fc)

- **作者**: Andreas Karatzas
- **时间**: 2026-11-30T19:24:25Z
- **提交信息**: [Bugfix][UMBP] Reject DRAM watermarks that keep MORI from evicting (#64676)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b85d606](https://github.com/vllm-project/vllm/commit/b85d606581752593d1740d40b392f13ba8ac8e6e)

- **作者**: simon-veitner-redhat
- **时间**: 2026-11-30T19:08:34Z
- **提交信息**: [Model] Inkling2: support batch-sharded sampling (#70342)

Signed-off-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c1884d3](https://github.com/vllm-project/vllm/commit/c1884d3d7f5b7bba3a78e3a71ea01eb6037e7d7e)

- **作者**: jlqibm
- **时间**: 2026-11-30T18:45:46Z
- **提交信息**: [Bugfix][Kernel] MXFP4 cutlass MoE: fix experts quant out-of-bounds read for expert counts not divisible by 4 or 16 (#61336)

Signed-off-by: Jerry Quinn <jlquinn@us.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>

### [ebbbff8](https://github.com/vllm-project/vllm/commit/ebbbff8d9c4caea0edd653c99e65e1344148ea5c)

- **作者**: Li Tongxuan
- **时间**: 2026-11-30T18:39:24Z
- **提交信息**: [Bugfix][Multimodal] Preserve dtype promotion when batching tensor fields (#70397)

Signed-off-by: litongxuan <25120324@bjtu.edu.cn>

### [f8cb60f](https://github.com/vllm-project/vllm/commit/f8cb60fa994dc60b0df62eca1595db0d2eaf0918)

- **作者**: Sandeep Agrawal
- **时间**: 2026-11-30T18:16:41Z
- **提交信息**: [Bugfix][Spec Decode] Isolate Mistral EAGLE draft configuration (#67515)

Signed-off-by: Sandeep Agrawal <sandeepa@nvidia.com>
Co-authored-by: Benjamin Chislett <chislett.ben@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [dae5341](https://github.com/vllm-project/vllm/commit/dae5341d4eb34d2817fece1f428ded3ba85a1f53)

- **作者**: Isha Garg
- **时间**: 2026-11-30T18:04:52Z
- **提交信息**: [Bugfix][Frontend] Support image_pil chat content in MistralTokenizer (#70646)

Signed-off-by: Isha Garg <174958853+IshaGarg1103@users.noreply.github.com>
Co-authored-by: Antigravity <noreply@google.com>

### [63fa68b](https://github.com/vllm-project/vllm/commit/63fa68bc70a245cadf07c8e72f6233ce589faea2)

- **作者**: Micah Williamson
- **时间**: 2026-11-30T18:04:42Z
- **提交信息**: [ROCm][Bugfix] Fix RDNA4 Octave build with a GCC host compiler (#70859)

Signed-off-by: Micah Williamson <micah.williamson@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [2b2cecb](https://github.com/vllm-project/vllm/commit/2b2cecbcd0887bd350084d68fdc883764714c798)

- **作者**: Sage
- **时间**: 2026-11-30T17:10:03Z
- **提交信息**: [Rust Frontend] Add `GrpcLlm` (#70224)

Signed-off-by: Sage Ahrac <sagiahrak@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2eac7fa](https://github.com/vllm-project/vllm/commit/2eac7fa8582f65d693a5e8e69185724be494e2a6)

- **作者**: Sage
- **时间**: 2026-11-30T17:10:03Z
- **提交信息**: [Rust Frontend] Build ServerConfig before choosing the LLM (#70228)

Signed-off-by: Sage Ahrac <sagiahrak@gmail.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>

### [c779b52](https://github.com/vllm-project/vllm/commit/c779b521425f9b4cea1ff5e28a297e7b03b873ab)

- **作者**: Sage
- **时间**: 2026-11-30T17:10:03Z
- **提交信息**: [Rust Frontend] Make LlmInfo.fingerprint optional (#70226)

Signed-off-by: Sage Ahrac <sagiahrak@gmail.com>

### [c196c3f](https://github.com/vllm-project/vllm/commit/c196c3fbdf5f14044f844dec5afd57b5a79365d2)

- **作者**: Kevin H. Luu
- **时间**: 2026-11-30T16:59:32Z
- **提交信息**: [Bugfix] Force spawn in a process forked from one with CUDA initialized (#70792)

Signed-off-by: khluu <khluu000@gmail.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [72fb4d2](https://github.com/vllm-project/vllm/commit/72fb4d263663f3c59ef064c96ab3763a8a7c4ad0)

- **作者**: Pushkal Gupta
- **时间**: 2026-11-30T16:56:20Z
- **提交信息**: [Bugfix][Rust Frontend] Cap batched completion prompts at VLLM_MAX_COMPLETION_PROMPTS, like Python (#68988)

Signed-off-by: Pushkal-Gupta <pushkalgupta2005@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a639e3c](https://github.com/vllm-project/vllm/commit/a639e3ca1b9f960023de5349109636fc8856fc95)

- **作者**: John Calderon
- **时间**: 2026-11-30T16:28:05Z
- **提交信息**: Title: [Test] Fix Kimi MLA TokenSpeed comparison capacity on Rubin (#70198)

Signed-off-by: John Calderon <jcalderon@nvidia.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [74fe4c1](https://github.com/vllm-project/vllm/commit/74fe4c1b3d441352da098039a868f12a49529ee4)

- **作者**: TEJA P C
- **时间**: 2026-11-30T15:54:08Z
- **提交信息**: [Bugfix][MLA] Return fp32 decode LSE from TRITON_MLA (#70435)

Signed-off-by: TEJA P C <39472754+PCTEJA@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5cc265e](https://github.com/vllm-project/vllm/commit/5cc265e08003e85bfcf0729037cd15fc0f19ac63)

- **作者**: Lê Duy Khang
- **时间**: 2026-11-30T15:38:28Z
- **提交信息**: [Bugfix] Run FlexAttention on hybrid models with large KV blocks (#67859)

Signed-off-by: Khang Le Duy <ldkhang1201@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e9132ed](https://github.com/vllm-project/vllm/commit/e9132ed8bcfce7b191c4ff2ed51308b919e92d4a)

- **作者**: Harry Mellor
- **时间**: 2026-11-30T15:36:04Z
- **提交信息**: [Model] Remove `JinaEmbeddingsV5Model` and the `jina_task` override (#70800)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1705da5](https://github.com/vllm-project/vllm/commit/1705da570b314d68992ce268fadba0948d5dddbf)

- **作者**: Pushkal Gupta
- **时间**: 2026-11-30T15:33:53Z
- **提交信息**: [Bugfix][Rust Frontend] Keep dotted Kimi K2 tool names whole, like Python (#70489)

Signed-off-by: Pushkal-Gupta <pushkalgupta2005@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [71cbbc3](https://github.com/vllm-project/vllm/commit/71cbbc3d231f9d3f537fd2a415d1100b52e8c1bb)

- **作者**: Pushkal Gupta
- **时间**: 2026-11-30T15:32:57Z
- **提交信息**: [Bugfix][Rust Frontend] Reject Responses max_output_tokens above max_model_len, like Python (#70493)

Signed-off-by: Pushkal-Gupta <pushkalgupta2005@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [09cfb1a](https://github.com/vllm-project/vllm/commit/09cfb1a6033f453bbb666fe01eb94127b5965b32)

- **作者**: jcotant-inferact
- **时间**: 2026-11-30T14:20:06Z
- **提交信息**: [CI/Build] Broaden model-family labeling and add regression checks (#56350)

Signed-off-by: Joe Cotant <joe@inferact.ai>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Codex <noreply@openai.com>

### [1b62bfc](https://github.com/vllm-project/vllm/commit/1b62bfc593e0cc74e9b15958e6dc7aae5561b246)

- **作者**: aoshen02
- **时间**: 2026-11-30T13:54:47Z
- **提交信息**: [Misc] Narrow @aoshen02 frontend CODEOWNERS to RL generate paths (#70825)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [2beeadf](https://github.com/vllm-project/vllm/commit/2beeadf63a179cceafcc79d6a12b048d602880ce)

- **作者**: aoshen02
- **时间**: 2026-11-30T13:53:21Z
- **提交信息**: [Docs] Clarify reviewer review-request routing via CODEOWNERS (#70822)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [c1bbb54](https://github.com/vllm-project/vllm/commit/c1bbb54c082253d4698fd4e006a32f62c4397e32)

- **作者**: Elia Liu
- **时间**: 2026-11-30T13:39:07Z
- **提交信息**: [Docs][Multimodal] Point the UUID docs at the security guidance and fix a stale note (#66923)

Signed-off-by: Elia Liu <Elialiu760317@outlook.com>

### [631b64c](https://github.com/vllm-project/vllm/commit/631b64c5e3a0a8fea7faeafe4031960b913d33f5)

- **作者**: Qiu Chunshuo
- **时间**: 2026-11-30T13:22:22Z
- **提交信息**: [Bugfix][Config] Apply GQA/MQA DCP TP checks only when DCP > PCP (#70610)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8d6dfa4](https://github.com/vllm-project/vllm/commit/8d6dfa4a69f2e88d5772abf03aec381525765711)

- **作者**: Isotr0py
- **时间**: 2026-11-30T12:57:31Z
- **提交信息**: [2/4][Rust Frontend] Add basic shm mm cache support (#68476)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Signed-off-by: Dylan Chen <dylan@inferact.ai>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Codex <codex@openai.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Antigravity <noreply@google.com>

### [607c592](https://github.com/vllm-project/vllm/commit/607c592b7ac680f7693fbc392e2dbd9b23a495f2)

- **作者**: hcl
- **时间**: 2026-11-30T12:41:20Z
- **提交信息**: [Bugfix][MM] Do not offer cuDNN FP8 ViT attention on SM 12x (#65783)

Signed-off-by: Chenglun Hu <chenglunhu@gmail.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [054cc07](https://github.com/vllm-project/vllm/commit/054cc07d2a3ad4bb5427cb4ec1f8f2f9494fdc6c)

- **作者**: Roy Wang
- **时间**: 2026-11-30T12:30:26Z
- **提交信息**: [Recipe] Beam 1.0: add Iris Cyber Probe and Content Guard (#70814)

Signed-off-by: esmeetu <jasonailu87@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9132d6a](https://github.com/vllm-project/vllm/commit/9132d6aa23646543c0fd8e1eb6713b91ae0fca75)

- **作者**: Xinyu Chen
- **时间**: 2026-11-30T12:27:26Z
- **提交信息**: [XPU][MoE][GDN]  bump up kernel to 0.1.18 and change API interface (#69826)

Signed-off-by: Xinyu Chen <xinyu1.chen@intel.com>
Signed-off-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>

### [b365572](https://github.com/vllm-project/vllm/commit/b365572548479efe4bbe7e0641153d6d477bc0ba)

- **作者**: dorado269
- **时间**: 2026-11-30T12:24:37Z
- **提交信息**: [KV Offload] Remove O(n) heap compaction stalls in CPU LRU policy (#69540)

Signed-off-by: yihou <yihou@amd.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [818543b](https://github.com/vllm-project/vllm/commit/818543b95533f27325b0110773c8c1baaf2a549e)

- **作者**: Yizhou
- **时间**: 2026-11-30T12:22:33Z
- **提交信息**: [Refactor][MRV2] Remove the unused warmup flag and separate graph warmup (#70190)

Signed-off-by: Yizhou Liu <liu_yizhou@outlook.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [983590d](https://github.com/vllm-project/vllm/commit/983590dae994d0086e5b35e5b39ee16383293493)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-11-30T12:22:17Z
- **提交信息**: [Security] Bound scoring text before tokenization (#69939)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: Taneem Ibrahim <taneem.ibrahim@gmail.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [baf1dbe](https://github.com/vllm-project/vllm/commit/baf1dbedbdfdd45ef1f77740c7a9752b520998c0)

- **作者**: Thien Tran
- **时间**: 2026-11-30T11:02:26Z
- **提交信息**: [Benchmark][Rust] Support `--prompt-token-ids` for the speed-bench dataset (#70748)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5621382](https://github.com/vllm-project/vllm/commit/56213827d4c1808d9693c084d0635ac52ab52751)

- **作者**: Xun Sun
- **时间**: 2026-11-30T10:55:01Z
- **提交信息**: [Quantization] Forward pre-processed support for INC FP8 (#70179)

Signed-off-by: Xun Sun <UNIDY2002@outlook.com>

### [18936e9](https://github.com/vllm-project/vllm/commit/18936e9e24c777ca476bc1612e297f337688f503)

- **作者**: Miiikuuu
- **时间**: 2026-11-30T10:11:58Z
- **提交信息**: [Docs] Prepare PaddleOCR-VL recipe for the Ascend owner overlay (#65894)

Signed-off-by: miku1122 <miku1122@noreply.gitcode.com>
Signed-off-by: Miiikuuu <wzt2892169514@gmail.com>
Co-authored-by: miku1122 <miku1122@noreply.gitcode.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [db504ca](https://github.com/vllm-project/vllm/commit/db504ca070c6051f253b18520fd9b3c159809cf5)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-11-30T10:10:21Z
- **提交信息**: [Docs] Mark ExampleConnector as testing only (#70699)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>

### [925eb4c](https://github.com/vllm-project/vllm/commit/925eb4c0df20ed3afe49dc6c59e51236bfd98364)

- **作者**: LLBeYourself
- **时间**: 2026-11-30T10:05:52Z
- **提交信息**: [Model] dots.ocr: support encoder CUDA graph (#63074)

Signed-off-by: LLBeYourself <193214820+LLBeYourself@users.noreply.github.com>
Co-authored-by: LLBeYourself <193214820+LLBeYourself@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [9f20ef6](https://github.com/vllm-project/vllm/commit/9f20ef655b9c638768cbbc2a63e5f4d321ae64fc)

- **作者**: Wei-Cheng (Wayne) Chiu
- **时间**: 2026-11-30T09:42:49Z
- **提交信息**: [Bugfix] Use 64-bit row offsets in the block-FP8 Triton GEMM (#66200)

Signed-off-by: WEI CHENG CHIU <waynehacking8@gmail.com>

### [356cac9](https://github.com/vllm-project/vllm/commit/356cac99cec394690a4004c0d61bca81aedbd37d)

- **作者**: nitsingh2
- **时间**: 2026-11-30T09:25:17Z
- **提交信息**: [Feature][ROCm] Add MoRI-IO data transport for the EC CPU connector (#63674)

Signed-off-by: Nitin Singh <nitin.singh@amd.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [07ec84a](https://github.com/vllm-project/vllm/commit/07ec84a56da7d1ddff77bf10c8c3fdc437dd9fa6)

- **作者**: amirkl94
- **时间**: 2026-11-30T09:16:53Z
- **提交信息**: [Dependency] Upgrade FlashInfer to 0.7.6 (#70075)

### [866e5fd](https://github.com/vllm-project/vllm/commit/866e5fd8549866c217b09059b9d7a4f7f2fa77ce)

- **作者**: Qiming Zhang
- **时间**: 2026-11-30T09:15:15Z
- **提交信息**: [XPU][Docker] Install Python from deadsnakes PPA to match the main Dockerfile (#70738)

Signed-off-by: mayuyuace <qiming1.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5474bd1](https://github.com/vllm-project/vllm/commit/5474bd1bc8a1c6a2d16a9361c6b09006af026e94)

- **作者**: Louie Tsai
- **时间**: 2026-11-30T09:13:29Z
- **提交信息**: [Recipes][XPU] Fix Qwen3.5 GPTQ-Int4 serving configurations on Intel Arc Pro B70 (#70598)

Signed-off-by: louie-tsai <louie.tsai@intel.com>

### [43b5a75](https://github.com/vllm-project/vllm/commit/43b5a7585b9fec9465d4a2440de0b0d869702ed7)

- **作者**: Johnson Shi
- **时间**: 2026-11-30T09:03:13Z
- **提交信息**: [Model][Hardware] Inkling 2: enable FP8 (E4M3) KV cache on Ampere and Ada (SM80/SM86/SM89) (#70581)

Signed-off-by: Johnson Shi <13926417+johnsonshi@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5c71eb4](https://github.com/vllm-project/vllm/commit/5c71eb4fe3598949626d9195facdf37d84c020e5)

- **作者**: Jiangyun Zhu
- **时间**: 2026-11-30T08:12:57Z
- **提交信息**: [Perf][KDA] Export internal prefill checkpoints for FlashInfer KDA (#70664)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Antigravity <antigravity@google.com>

### [154fdf9](https://github.com/vllm-project/vllm/commit/154fdf916000463e7ac2d7580eab8d09f2ce29d5)

- **作者**: Pham Binh
- **时间**: 2026-11-30T08:00:47Z
- **提交信息**: [Doc][ROCm] Add verified MI300X and MI325X entries to Qwen3.8-27B recipe (#65021)

Signed-off-by: Pham Binh <194774975+phambinhfin@users.noreply.github.com>
Co-authored-by: Pham Binh <194774975+phambinhfin@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [612b02e](https://github.com/vllm-project/vllm/commit/612b02ef61124d4379e8da589f292197be587b44)

- **作者**: GuorongYe
- **时间**: 2026-11-30T07:56:41Z
- **提交信息**: [EPD] Partition per-video kwargs in the multimodal processor (#70365)

Signed-off-by: grYe99 <guorongye99@gmail.com>
Signed-off-by: GuorongYe <35474918+grYe99@users.noreply.github.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Codex <codex@openai.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

### [765e83a](https://github.com/vllm-project/vllm/commit/765e83ab406f47b0565c4f0bb6f4192dda4cb4d0)

- **作者**: Chaojun Zhang
- **时间**: 2026-11-30T07:47:29Z
- **提交信息**: [XPU][KV Offload] Allow async_init on XPU (#70522)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3acad59](https://github.com/vllm-project/vllm/commit/3acad5955faf70d2e64a0f56ca15aef685d870b2)

- **作者**: Yan Ma
- **时间**: 2026-11-30T07:31:49Z
- **提交信息**: [XPU] Enable DSpark batch-sharded sequential sampling (#68598)

Signed-off-by: Yan Ma <yan.ma@intel.com>

### [375b48a](https://github.com/vllm-project/vllm/commit/375b48aaf47d17190ee7e436261bf166da2938a0)

- **作者**: Xun Sun
- **时间**: 2026-11-30T07:28:46Z
- **提交信息**: [Quantization] Add pre-processed support for compressed W8A8 INT8 (#70161)

Signed-off-by: Xun Sun <UNIDY2002@outlook.com>

### [e11889c](https://github.com/vllm-project/vllm/commit/e11889cc51e9a66245a700c5551c9c0d03912f42)

- **作者**: Dylan
- **时间**: 2026-11-30T07:00:43Z
- **提交信息**: [Rust Frontend] Encode ordinary text with fastokens' own encode_ordinary (#70737)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a35ce48](https://github.com/vllm-project/vllm/commit/a35ce48cafae7a4747161a9b3ffd3aa697361dca)

- **作者**: cyxu0401
- **时间**: 2026-11-30T07:00:32Z
- **提交信息**: [Tool Parser] Fix MiniCPM5 XML tool calls (#69128)

Signed-off-by: cyxu0401 <162444998+cyxu0401@users.noreply.github.com>
Signed-off-by: tc-mb <tianchi_cai@icloud.com>
Signed-off-by: xuchengyang <xuchengyang@modelbest.cn>
Co-authored-by: Codex <codex@openai.com>
Co-authored-by: tc-mb <tianchi_cai@icloud.com>
Co-authored-by: xuchengyang <xuchengyang@modelbest.cn>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [bb77062](https://github.com/vllm-project/vllm/commit/bb77062e331c2bc3c09d2de357df2cc94b64f141)

- **作者**: Fadi Arafeh
- **时间**: 2026-11-30T06:59:22Z
- **提交信息**: [Triton] Enable tunable BLOCK_SIZEs based on current plarform (#65708)

Signed-off-by: Fadi Arafeh <fadi.arafeh@arm.com>
Signed-off-by: Lucas Wilkinson <lwilkins@redhat.com>
Co-authored-by: Lucas Wilkinson <lwilkins@redhat.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Lucas Wilkinson <LucasWilkinson@users.noreply.github.com>

### [4c09415](https://github.com/vllm-project/vllm/commit/4c0941508adbd4d8a6eb5d455e9ba281c2429743)

- **作者**: Tony Lin
- **时间**: 2026-11-30T06:52:09Z
- **提交信息**: [Fix] Use current_platform instead of torch.cuda for device abstraction (#70710)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [a1d645a](https://github.com/vllm-project/vllm/commit/a1d645a6eeeb5e4237de6d25f2257168de5b5755)

- **作者**: mispa-ms
- **时间**: 2026-11-30T06:42:12Z
- **提交信息**: [Bugfix][Kimi K3] Fix a shared-memory race in the native AttnRes kernel (#70553)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fae75f4](https://github.com/vllm-project/vllm/commit/fae75f425369fc2786776df975d74243e8668cb2)

- **作者**: Isotr0py
- **时间**: 2026-11-30T06:17:47Z
- **提交信息**: [Preload][Refactor] Simplify compile-cache bundling and deduplicate atomic writes (#70533)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2ff5b48](https://github.com/vllm-project/vllm/commit/2ff5b483730d16bd7d586b14b11c091a57005a6b)

- **作者**: Isotr0py
- **时间**: 2026-11-30T06:11:10Z
- **提交信息**: [Preload][Refactor] Simplify rank placement and launcher readiness (#70532)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [94e09ea](https://github.com/vllm-project/vllm/commit/94e09ea83c2bc6fcdf169fe80694dfb9b97f14c1)

- **作者**: vr8vr8
- **时间**: 2026-11-30T05:46:45Z
- **提交信息**: [Spec Decode][Qwen3.8] Enable fused draft metadata updates for the QSA side cache (#58449)

Signed-off-by: bilikas <valdas@vbtech.eu>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
Co-authored-by: kimseunghyun <incongnito12@gmail.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e0e5193](https://github.com/vllm-project/vllm/commit/e0e519327bd76b8838d1da95d4588346c84e02c7)

- **作者**: Tianyu Guo
- **时间**: 2026-11-30T05:01:09Z
- **提交信息**: [Frontend][EPD] Allow KV-only decode through Python Generate (#70011)

Signed-off-by: Tianyu Guo <guoty@inferact.ai>

### [24bf1ef](https://github.com/vllm-project/vllm/commit/24bf1ef10180c6c773ac67ef722877e0f0b4ab22)

- **作者**: Ronald
- **时间**: 2026-11-30T04:49:08Z
- **提交信息**: [Feature][DP] Make coordinator startup timeout configurable (#68635)

Signed-off-by: Ronald1995 <ronaldautomobile@163.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [e69335c](https://github.com/vllm-project/vllm/commit/e69335c6a72bc25ac40d636e6ddf6811f0d188de)

- **作者**: Itay Etelis
- **时间**: 2026-11-30T04:47:41Z
- **提交信息**: [KV Offload] Report CPU chunk eviction metrics (#68178)

Signed-off-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1b9e16f](https://github.com/vllm-project/vllm/commit/1b9e16f8bf271dbbf4690f4ded3ece12a4e962fe)

- **作者**: Jiangyun Zhu
- **时间**: 2026-11-30T04:19:38Z
- **提交信息**: [Cleanup] Remove unused MiniMaxText01 linear attention code (#70362)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Antigravity <noreply@google.com>

### [8aceb97](https://github.com/vllm-project/vllm/commit/8aceb9705f305981c03048e14afb458f2e94eb12)

- **作者**: 楼佳悦Joy
- **时间**: 2026-11-30T03:03:24Z
- **提交信息**: [Bugfix] Reject boolean values for model loader num_threads (#69793)

Signed-off-by: QRMM <qianrenmumu@qq.com>
Signed-off-by: 楼佳悦Joy <151140761+QRMM@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [42e8d5b](https://github.com/vllm-project/vllm/commit/42e8d5bd901e68f69efa5f87be78ab6225dbd8a0)

- **作者**: YAASHU DAVE
- **时间**: 2026-11-30T02:55:22Z
- **提交信息**: [Frontend][Responses] Support client-executed tool search (#69211)

Signed-off-by: Yaashu Dave <daveyaashu2411@gmail.com>
Co-authored-by: Chauncey <chaunceyjiang@gmail.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-01
**监控日期**: 2026-11-30
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8039
- **最后更新**: 2026-12-01T02:57:18Z

## 提交统计

- **昨日提交总数**: 38
- **提交者数量**: 27
- **主要提交者**: changwoo sohn, SFA_Sukhoi, White Jonas

## AI分析总结

## vllm-omni 昨日提交分析（第 1/1 批，38 条）

### 1. 主要更新类型
- **CI/构建（ROCm/AMD）**：约 10 条，占比最高，集中在 AMD NIGHTLY 测试覆盖。
- **Bug 修复**：约 12 条，涉及图像生成、扩散模型、KV 缓存、并行计算等。
- **文档更新**：约 5 条，新增模型部署 recipe 与行为说明。
- **功能新增**：如 ffmpeg 视频编码后端、MXFP8、部分管线运行等。
- **硬件适配**：Ascend NPU、NVIDIA SM120、ROCm 等多后端优化。
- **测试**：Nemotron 语音、OmniVoice 测试改进。

### 2. 关键变更点与项目方向的关系
- **ROCm/AMD 测试体系大幅强化**：将 TTS、Omni 全模型、扩散量化、LingBot 视频、SANA-Video、HunyuanVideo 等纳入阻塞式 NIGHTLY CI，说明项目正推动 AMD 后端从"实验性"走向"生产可信"，与"cheap omni-model serving for everyone"的普惠定位一致——降低对 NVIDIA 硬件的依赖。
- **多模态模型覆盖广泛**：涉及图像（Ming-Image、SDXL、Flux3、LongCat-Image、MiniMax-H3-Image、SANA）、视频（LingBot-Video、HunyuanVideo、Flux3）、语音/对话（Nemotron、MiniCPM-o、Duplex）、扩散（DLO、MAGI-2），体现 omni-modality 全栈服务能力的持续补齐。
- **API 兼容性修复**：修复 `/v1/images/generations` 与 `/v1/images/edits` 端点、stream_format 优先级文档、AR 输入过滤等，直接改善 OpenAI 兼容 API 的正确性。
- **资源管理与内存**：文件支持的权重卸载、Noisy KV 重复驱逐修复、AR 请求完成后释放缓存、exact-size host registration，均指向大模型推理的内存效率优化。
- **并行与分片正确性**：Flux3 张量并行 SwiGLU 权重分片、DLO 分片固定、MAGI-2 文本编码器 TP 分片、Ascend EagleSplitNormRopeConcat，保证多卡部署的数值正确性。

### 3. 对项目的影响和潜在意义
- **平台可信度提升**：ROCm 阻塞式 CI 落地意味着 AMD 回归会被主动拦截，减少"静默退化"，利好社区多硬件部署。
- **生产可用性增强**：多处 Bug 修复（ffmpeg 线程 preexec、opencv-headless、A3 启动超时、XPU NVFP4 LoRA 隔离）提升 CI 稳定性和部署成功率。
- **社区协作规范**：新增"AI 撰写 PR 需独立预审"文档，呼应大量 Co-authored-by Claude 记录，表明项目在拥抱 AI 辅助开发的同时建立质量门禁。
- **生态扩展**：多份硬件 recipe（RTX 3090 双卡、RTX PRO 6000、MiniCPM-o 部署配置）降低用户上手门槛。

### 4. 值得关注的技术点
- **ffmpeg 视频编码后端**（#7887）：为视频模态提供更可控的编码路径，可能替代依赖系统的 ffmpeg 调用。
- **部分管线运行**（#9839）：API Server 与 Orchestrator 支持 partial pipeline，为模块化/可裁剪部署铺路。
- **MXFP8 on Ascend** 与 **SM120 FP8 GEMM**：低精度推理向更多硬件延伸。
- **Duplex IPC 时钟确认转发**：全双工语音对话的实时性保障，是 omni 场景的核心难点。
- **SDXL pooled embeddings 批量对齐**：批推理下数值一致性，直接影响吞吐质量。

### 5. 对项目发展的整体影响
这批提交集中体现了 vllm-omni 从"多模态模型服务"向"**多硬件、高可靠、生产级**"演进的趋势：一方面通过 ROCm/Ascend/NVIDIA 多后端 CI 与硬件适配扩大支持面，兑现"for everyone"的普惠目标；另一方面通过 API 兼容修复、内存与并行正确性修复夯实 omni-modality 服务底座。文档 recipe 的补充则降低社区参与门槛。整体上，项目正处在**功能广度基本覆盖后，转向质量收敛与平台成熟度建设**的阶段，为后续稳定发布打基础。

## 详细提交记录

### [b8699bf](https://github.com/vllm-project/vllm-omni/commit/b8699bf29afe2c61aee0ad2454141fc007b8f06b)

- **作者**: haic0
- **时间**: 2026-11-30T20:36:36Z
- **提交信息**: [CI/Build][ROCm] Promote TTS full-model additions to blocking NIGHTLY CI (#11436)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [09f016d](https://github.com/vllm-project/vllm-omni/commit/09f016da414e4528b96d6fed4a9a308f5fb3b63f)

- **作者**: haic0
- **时间**: 2026-11-30T20:03:14Z
- **提交信息**: [CI/Build][ROCm] Qualify one-GPU LingBot-Video dense performance in AMD NIGHTLY (#11441)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [c646716](https://github.com/vllm-project/vllm-omni/commit/c646716f943e9fbe2dbaf27a4dc25432eeae8980)

- **作者**: haic0
- **时间**: 2026-11-30T19:59:16Z
- **提交信息**: [CI/Build][ROCm] Qualify two-GPU LingBot World accuracy captures in AMD NIGHTLY (#11442)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [f68fc76](https://github.com/vllm-project/vllm-omni/commit/f68fc7646f1946ae654e56b80f81ef7fc8fd4264)

- **作者**: haic0
- **时间**: 2026-11-30T19:58:49Z
- **提交信息**: [CI/Build][ROCm] Promote the one-GPU diffusion quantization NIGHTLY job (#11437)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [ed2f6dc](https://github.com/vllm-project/vllm-omni/commit/ed2f6dc452262e6734b1c3c56bd15b743b5fe243)

- **作者**: changwoo sohn
- **时间**: 2026-11-30T19:55:47Z
- **提交信息**: [Bugfix] Fix Ming-Image /v1/images/generations and /v1/images/edits (#11201)

Signed-off-by: ufoscw <3770446+ufoscw@users.noreply.github.com>
Co-authored-by: ufoscw <3770446+ufoscw@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [ad73610](https://github.com/vllm-project/vllm-omni/commit/ad73610b9f95f972aadf9f2d6d1ecf4b29badbd0)

- **作者**: haic0
- **时间**: 2026-11-30T19:46:19Z
- **提交信息**: [CI/Build][ROCm] Cover HunyuanVideo-1.5 CacheDiT in AMD NIGHTLY (#11439)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [fcd5212](https://github.com/vllm-project/vllm-omni/commit/fcd521284803c1e6ed6a149a500264d05d0f87e7)

- **作者**: haic0
- **时间**: 2026-11-30T19:42:28Z
- **提交信息**: [CI/Build][ROCm] Gate SANA-Video sequence-parallel numerics in AMD NIGHTLY (#11438)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [70e9e4a](https://github.com/vllm-project/vllm-omni/commit/70e9e4a081aefc1535982658bb6555038c86bd6a)

- **作者**: haic0
- **时间**: 2026-11-30T19:37:54Z
- **提交信息**: [CI/Build][ROCm] Promote Omni full-model additions to blocking NIGHTLY CI (#11435)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [839380e](https://github.com/vllm-project/vllm-omni/commit/839380e6d99b0fd9d41b31dcee68ed37d5257fef)

- **作者**: haic0
- **时间**: 2026-11-30T19:33:07Z
- **提交信息**: [CI/Build][ROCm] Cover three-rank pipeline noise prediction in AMD NIGHTLY (#11440)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [9e172f3](https://github.com/vllm-project/vllm-omni/commit/9e172f31fc01b91d58698891eaaac1551da96acd)

- **作者**: Alex Brooks
- **时间**: 2026-11-30T19:22:20Z
- **提交信息**: [Core] Allow API Server & Orchestrator to Run with Partial Pipelines (#9839)

Signed-off-by: Alex Brooks <albrooks@redhat.com>

### [f13a378](https://github.com/vllm-project/vllm-omni/commit/f13a378fcb4c79d0acf6fde0d308bf1c6818a8f3)

- **作者**: cherry77-cloud
- **时间**: 2026-11-30T18:51:45Z
- **提交信息**: [Bugfix] Align SDXL pooled embeddings for batched prompts (#10971)

Signed-off-by: taking-lying-flat <1615405@qq.com>

### [6b93ead](https://github.com/vllm-project/vllm-omni/commit/6b93ead1c1a86a0d0c0a8469785a69bdeb28163d)

- **作者**: Lingwei1943
- **时间**: 2026-11-30T18:29:57Z
- **提交信息**: [Docs] document stream_format precedence over the stream flag (#11077)

Signed-off-by: Lingwei1943 <lingwei1943@users.noreply.github.com>
Co-authored-by: Lingwei1943 <lingwei1943@users.noreply.github.com>

### [cda3859](https://github.com/vllm-project/vllm-omni/commit/cda3859ba7c569707c033b75ac810dbd7b1c263f)

- **作者**: lm10-arg
- **时间**: 2026-11-30T18:11:56Z
- **提交信息**: [Bugfix] Avoid threaded ffmpeg preexec in Cosmos3 (#11426)

Signed-off-by: lm10-arg <linluo@icloud.com>

### [402fffe](https://github.com/vllm-project/vllm-omni/commit/402fffeb415afdf86ba9390ddb11bf22c19e78f0)

- **作者**: Junqi Yang
- **时间**: 2026-11-30T18:07:13Z
- **提交信息**: [Bugfix] Align LongCat-Image Cache-DiT step counting with CFG (#11215)

Signed-off-by: LyrineYang <u202410239@hust.edu.cn>

### [8ac013c](https://github.com/vllm-project/vllm-omni/commit/8ac013c916d4fb306c6d6cfb06d91e6cd282cb8c)

- **作者**: tx-queyu
- **时间**: 2026-11-30T17:53:27Z
- **提交信息**: [Test][Nemotron-VoiceChat] Compare perception-window mel chunks with allclose (#11182)

Signed-off-by: tx-queyu <306678132+tx-queyu@users.noreply.github.com>
Co-authored-by: tx-queyu <306678132+tx-queyu@users.noreply.github.com>

### [bf1a5d6](https://github.com/vllm-project/vllm-omni/commit/bf1a5d653c38b63dc3ed3bb759c15045c34947ab)

- **作者**: SFA_Sukhoi
- **时间**: 2026-11-30T17:47:16Z
- **提交信息**: [Bugfix] Fix offline latent output for MiniMax-H3-Image (#11267)

Signed-off-by: beiningwu <sukhoi258@163.com>
Co-authored-by: beiningwu <sukhoi258@163.com>

### [883c271](https://github.com/vllm-project/vllm-omni/commit/883c271c3e74bbb7fd2adf1960832c2a781d08e2)

- **作者**: JasonHe-WQ
- **时间**: 2026-11-30T17:42:30Z
- **提交信息**: [Bugfix] Use opencv-python-headless in dev/demo extras and NPU CI image (#10299)

Signed-off-by: hewenqing.hwq <wenqinghe1016@gmail.com>
Signed-off-by: hewenqing.hwq <hewenqing.hwq@alibaba-inc.com>

### [4f7138e](https://github.com/vllm-project/vllm-omni/commit/4f7138eea4f80bf7c269147cf96c34668dc2a63c)

- **作者**: Tianyao Wu
- **时间**: 2026-11-30T17:18:27Z
- **提交信息**: [Bugfix][Duplex] Forward input clock acknowledgments across IPC (#11263)

Signed-off-by: Tianyao Wu <rayroy31@gmail.com>

### [ea92393](https://github.com/vllm-project/vllm-omni/commit/ea92393980c1ea79a9bcc8232f90ae1186a3a3e8)

- **作者**: Linze Shi
- **时间**: 2026-11-30T16:37:51Z
- **提交信息**: [CI/Build] Isolate the ModelOpt NVFP4 LoRA test from XPU defaults (#11145)

Signed-off-by: Linze-Shi <linzeshi0@gmail.com>

### [4a29d9c](https://github.com/vllm-project/vllm-omni/commit/4a29d9ce947d293ca0797abe102e7a0a95df618f)

- **作者**: Sheng GAO
- **时间**: 2026-11-30T16:24:02Z
- **提交信息**: [CI/Build] Give MiniMax-H3-Image A3 READY startup more time (#11387)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>

### [97f54e9](https://github.com/vllm-project/vllm-omni/commit/97f54e939259711ee71df2fc080b72d7ae10ff25)

- **作者**: SFA_Sukhoi
- **时间**: 2026-11-30T15:26:27Z
- **提交信息**: [Bugfix] Fix Flux3 SwiGLU weight sharding under tensor parallelism (#11196)

Signed-off-by: beiningwu <sukhoi258@163.com>
Co-authored-by: beiningwu <sukhoi258@163.com>

### [2031fa4](https://github.com/vllm-project/vllm-omni/commit/2031fa4e4d3e522935fd663a699b65fc2390f9f3)

- **作者**: White Jonas
- **时间**: 2026-11-30T14:48:56Z
- **提交信息**: [CI/Build] Share English transcript checks across OmniVoice tests (#11372)

Signed-off-by: White Jonas <115563639+WhiteJonas@users.noreply.github.com>

### [11d4767](https://github.com/vllm-project/vllm-omni/commit/11d47672099eb09c1625a2c6f981aebd24947906)

- **作者**: Anjie Hou
- **时间**: 2026-11-30T14:38:54Z
- **提交信息**: [Feature] Add ffmpeg video encoder backend (#7887)

Signed-off-by: specture724 <specture724@gmail.com>

### [184a6ea](https://github.com/vllm-project/vllm-omni/commit/184a6eaf065ab2ca7a4528241d407f80d1f5eff9)

- **作者**: Anjie Hou
- **时间**: 2026-11-30T14:36:07Z
- **提交信息**: [Bugfix][Diffusion] Pin DLO shards with exact-size host registration (#8158)

Signed-off-by: specture724 <specture724@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3a8a9ea](https://github.com/vllm-project/vllm-omni/commit/3a8a9ea9047387977385ec8c3121b00776f156cd)

- **作者**: WeiQing Chen
- **时间**: 2026-11-30T14:26:23Z
- **提交信息**: [Doc] Require independent pre-review for AI-authored PRs (#11406)

Signed-off-by: David Chen <40507679+david6666666@users.noreply.github.com>

### [8656334](https://github.com/vllm-project/vllm-omni/commit/8656334235dcd1c034dc61443fbcf6e3c4550ce3)

- **作者**: Peipei
- **时间**: 2026-11-30T11:55:04Z
- **提交信息**: [Hardware][Ascend] Enable MXFP8 for MiniMax H3 video VAE (#10298)

Signed-off-by: booker123456 <945658361@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [48ef9cf](https://github.com/vllm-project/vllm-omni/commit/48ef9cfc97fc6b3bfac887d3f02f314c0dcd4ab7)

- **作者**: Sheng GAO
- **时间**: 2026-11-30T11:23:56Z
- **提交信息**: [Bugfix] Prevent repeated Noisy KV eviction (#11383)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [21c77e7](https://github.com/vllm-project/vllm-omni/commit/21c77e77306a4625a2927a81377e8c4f738d2ebb)

- **作者**: Liang Yue
- **时间**: 2026-11-30T11:11:39Z
- **提交信息**: [Bugfix] Stop retaining final-stage cache entries after AR request completion (#9771)

Signed-off-by: Liang Cassie Yue <liangyue3666@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4b35f2c](https://github.com/vllm-project/vllm-omni/commit/4b35f2c77d864124d3d98a5406d0358a285f4d7d)

- **作者**: wangyu
- **时间**: 2026-11-30T10:41:59Z
- **提交信息**: [CI/Build] Run NPU tests after their image builds and reuse registry cache (#11318)

Signed-off-by: wangyu <410167048@qq.com>

### [119044e](https://github.com/vllm-project/vllm-omni/commit/119044e4754673a77f6ea440a6a66027e27298f3)

- **作者**: tx-queyu
- **时间**: 2026-11-30T07:39:19Z
- **提交信息**: [Bugfix] filter legacy AR inputs against the model forward signature (#10735)

Signed-off-by: tx-queyu <306678132+tx-queyu@users.noreply.github.com>
Signed-off-by: dengyunyang <584797741@qq.com>
Co-authored-by: tx-queyu <306678132+tx-queyu@users.noreply.github.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [8d07255](https://github.com/vllm-project/vllm-omni/commit/8d0725551b93ae0ece8dd31582fa2a700d850d64)

- **作者**: Zhenqiang Xu
- **时间**: 2026-11-30T07:17:57Z
- **提交信息**: [Hardware][Ascend] Integrate EagleSplitNormRopeConcat for MiniMax-H3 (#10262)

Signed-off-by: zqxu <xuzhenqiang3@huawei.com>
Co-authored-by: zqxu <xuzhenqiang3@huawei.com>
Co-authored-by: WeiQing Chen <40507679+david6666666@users.noreply.github.com>

### [597b163](https://github.com/vllm-project/vllm-omni/commit/597b163bbc25ef1b862e7cf1499c2fceb01dcc13)

- **作者**: Zhang Rui
- **时间**: 2026-11-30T05:15:50Z
- **提交信息**: [Model] Support file-backed weight offloading for MiniMax H3 FL2VA (#10512)

Signed-off-by: 2003ZhangR <3213008638@qq.com>
Signed-off-by: 汪志鹏 <wangzhipeng628@gmail.com>
Co-authored-by: 汪志鹏 <wangzhipeng628@gmail.com>

### [1cb1fe4](https://github.com/vllm-project/vllm-omni/commit/1cb1fe45f54c707f186aab8ff82e7fb992fcf682)

- **作者**: DarkMatter
- **时间**: 2026-11-30T04:25:13Z
- **提交信息**: [NPU] Bump mindiesd from 3.3.0 to 3.3.1 in NPU Dockerfiles (#11362)

Signed-off-by: DarkMatter9527 <1376576122@qq.com>

### [01c7fe1](https://github.com/vllm-project/vllm-omni/commit/01c7fe109b6b0149daa056deb0b83e5540a2f732)

- **作者**: cecilsd
- **时间**: 2026-11-30T02:34:18Z
- **提交信息**: [Hardware][NVIDIA][AuK] Enable FP8 linear GEMMs on SM120 (#11359)

Signed-off-by: cecilsd <127472276+cecilsd@users.noreply.github.com>

### [271ae22](https://github.com/vllm-project/vllm-omni/commit/271ae2227a23de100bacd46e463da500a6c7d2ae)

- **作者**: SYLAR
- **时间**: 2026-11-30T02:33:19Z
- **提交信息**: [Feature][Diffusion] MAGI-2: shard the Qwen3.5 text encoder with text_encoder_tp_size (#11358)

Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>

### [c3207db](https://github.com/vllm-project/vllm-omni/commit/c3207dbe6eb0661ace748393c407a5692f9ffd7f)

- **作者**: Haiyi Dong
- **时间**: 2026-11-30T00:59:06Z
- **提交信息**: [Doc] Use --deploy-config in the MiniCPM-o 4.5 turn recipe (#11324)

Signed-off-by: Haiyi Dong <a1530931035@gmail.com>

### [84e91b2](https://github.com/vllm-project/vllm-omni/commit/84e91b2d24621e13cb45aeebe5d8fa2431528905)

- **作者**: Haochong Liao
- **时间**: 2026-11-30T00:58:02Z
- **提交信息**: [Doc] Add Qwen-Image-2.1-Turbo recipe for two RTX 3090 GPUs (#11341)

Signed-off-by: barkly1te <219408398+barkly1te@users.noreply.github.com>
Co-authored-by: barkly1te <219408398+barkly1te@users.noreply.github.com>

### [73f1177](https://github.com/vllm-project/vllm-omni/commit/73f11770da840c95e0ca1faa7ace22dd48337e27)

- **作者**: Carmen Lok
- **时间**: 2026-11-30T00:56:27Z
- **提交信息**: [Doc] Add JoyAI-VL-Interaction recipe for RTX PRO 6000 Blackwell Max-Q (#11356)

Signed-off-by: Carmen Lok <lok@whitebad.com>

---
