# GitHub Stars 合并报告 - 2026-12-08

**合并日期**: 2026-12-09
**监控日期**: 2026-12-08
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


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2334
- **最后更新**: 2026-12-08T11:13:09Z

## 提交统计

- **昨日提交总数**: 6
- **提交者数量**: 3
- **主要提交者**: Coach257, cheehook, Bin Jia

## AI分析总结

# VeOmni 昨日提交分析

## 1. 主要更新类型

本次提交涵盖 **新功能**（Intel XPU/XCCL 支持）、**Bug修复**（FSDP2、Muon、FP4量化）、**性能与内存优化**（Muon buffer释放）、**文档重构**（Sphinx/AGENTS.md整合）及**代码重构**（SeedOmni运行时对齐），属于一次多维度的综合迭代。

## 2. 关键变更点及与项目方向的关系

- **新硬件后端（XPU/XCCL）**：项目核心目标是"Scaling Any Modality Model Training"，新增Intel GPU设备选择与XCCL集合通信后端，直接扩展了分布式训练的硬件覆盖范围，符合其"Model-Centric Distributed Recipe Zoo"的定位。
- **分布式训练稳定性修复**：FSDP2空参数守卫与Muon all-to-all buffer即时释放，均针对大规模分布式训练中的内存泄漏和边界条件问题，保障长时训练的可靠性。
- **低精度量化修复**：DeepSeek-V4 FP4 E2M1查找表中`-0.0`符号位保留，属于细粒度的数值精度问题，体现项目对前沿低精度训练（FP4/量化）的深度支持。
- **运行时布局统一**：将SeedOmni运行时与`VeOmniModelRuntime`对齐，减少框架内冗余实现，提升模块一致性。
- **文档体系整合**：合并Sphinx文档、AGENTS.md、子系统CONTRACT.md与skills，降低开发者（含AI辅助开发）理解与贡献的门槛。

## 3. 对项目的影响和潜在意义

这些变更从**硬件生态扩展**、**训练稳定性保障**和**工程规范性**三个层面同时推进。XPU支持为Intel加速器用户打开了入口；分布式修复直接减少大规模训练中的故障率；文档重构则有利于项目协作效率提升。整体呈现出从"功能实现"向"生产可用性"深化的趋势。

## 4. 值得关注的技术点

- **XCCL与XCCL后端集成**：需要关注其在异构通信场景下的性能表现，以及与已有NCCL后端的切换机制。
- **Muon优化器的all-to-all buffer管理**：Muon作为大模型训练中的流行优化器，其通信buffer的及时释放对多卡场景的显存占用有显著影响，验证pattern的引入说明此前存在实际踩坑。
- **FP4 E2M1量化精度**：DeepSeek-V4级别的超低精度训练是行业热点，符号位`-0.0`虽小，但在梯度累积或量化反量化链路中可能引发数值漂移，值得深入研究其修复方式。
- **SeedOmni与VeOmniModelRuntime对齐**：这意味着项目正在收敛内部抽象层，减少双轨运行时的维护负担，对后续多模态模型接入有架构性影响。

## 5. 对项目发展的总体影响

结合README中"Scaling Any Modality Model Training"的愿景，本次提交体现了项目在**广度**（新硬件后端）和**深度**（低精度量化、分布式稳定性）上同步扩展。文档与代码的规范化重构为更大规模的社区协作奠定基础。这些变化共同推动VeOmni从研究原型向可生产部署的多模态训练框架演进，与其论文和文档站点所呈现的成熟度目标一致。

## 详细提交记录

### [9027e1e](https://github.com/ByteDance-Seed/VeOmni/commit/9027e1e4dab4394786da475d61dff1f735b2def8)

- **作者**: cheehook
- **时间**: 2026-12-08T14:22:20Z
- **提交信息**: [misc, dist] feat: add Intel GPU (XPU) device selection and XCCL backend (#1387)

### [046be90](https://github.com/ByteDance-Seed/VeOmni/commit/046be908b9455e002292274acb8c88f50906a4e2)

- **作者**: Coach257
- **时间**: 2026-12-08T08:47:51Z
- **提交信息**: [omni, model] fix: guard FSDP2 empty-kwargs skip and empty ngram dequant (#1565)

Co-authored-by: enzoliao <10289480+enzoliao@users.noreply.github.com>

### [7b15c65](https://github.com/ByteDance-Seed/VeOmni/commit/7b15c65189d3d7121ab97f9765aff47462241d63)

- **作者**: Coach257
- **时间**: 2026-12-08T08:44:10Z
- **提交信息**: [dist, optim, perf] fix: free Muon all-to-all buffers promptly and validate patterns (#1567)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [49ec5be](https://github.com/ByteDance-Seed/VeOmni/commit/49ec5be182bdb76403a4521690dbc198a20a3762)

- **作者**: Coach257
- **时间**: 2026-12-08T08:38:05Z
- **提交信息**: [model] fix: preserve -0.0 signbit in DeepSeek-V4 FP4 E2M1 lookup table (#1566)

### [36d55a0](https://github.com/ByteDance-Seed/VeOmni/commit/36d55a07418f1864e39f8dd2fdd51b8a36f4b4f1)

- **作者**: Bin Jia
- **时间**: 2026-12-08T08:27:16Z
- **提交信息**: [docs, agent, ckpt] refactor: consolidate Sphinx docs, AGENTS.md, subsystem CONTRACT.md, and skills (#1563)

### [f01454c](https://github.com/ByteDance-Seed/VeOmni/commit/f01454c45b34aaa5bc34aa9fbb29a8644e4e984d)

- **作者**: Coach257
- **时间**: 2026-12-08T02:54:38Z
- **提交信息**: [omni, model] refactor: align SeedOmni runtime layout with VeOmniModelRuntime (#1553)

Co-authored-by: Cursor <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3069
- **最后更新**: 2026-12-09T05:53:36Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: Bilang ZHANG, Youyang Qu

## AI分析总结

## 1. 主要更新类型
- **提交 1**：功能新增（Apple Silicon / MPS 跨平台支持），附带文档更新与脚本兼容性调整。
- **提交 2**：性能优化（推理流水线重叠执行）。

## 2. 关键变更点及与项目方向的关系
- 提交 1 将 Seed-VC V1、YingMusic-SVC、YuE2-3B 三个音频模型的设备选择、同步与显存上报抽象为共享逻辑，新增 `PLATFORM=mps` 分支（常驻权重 + eager 执行），CUDA 侧的索引设备与峰值内存统计原样保留；CLI 与 HTTP 复用同一套 runner。这与 LightX2V "轻量、易部署"的定位契合，把使用门槛从 NVIDIA GPU 扩展到普通创作者手上的 Mac。
- 提交 2 让 minimax-h3-causal 的视频 VAE 解码与 DiT 的 KV 更新重叠执行，属于算子/流水线级的延迟压缩，直接服务项目"快速出片"的核心目标。

## 3. 影响与潜在意义
- M5 实测三模型 CLI/HTTP 分别约 51/47s、150/147s、60/59s，统一内存占用 1.2–7.3 GiB，表明方案具备真实可用性而非仅"能跑"。
- 本地与服务化行为一致，显著降低试用与迁移成本，有利于扩大用户和贡献者基数。
- 需留意：MPS 仅上报当前分配而非峰值，监控口径与 CUDA 不完全对齐；eager + 常驻权重的策略在引入编译或权重共享时需重新评估。

## 4. 值得关注的技术点
- 用设备感知 autocast 处理 YingMusic 的 DiT，并将 RMVPE 音高估计转为 FP32 再拷贝到 MPS，精准规避了 MPS 在半精度与特定算子上的短板。
- 验证方法可复现且严谨：CLI/HTTP 输出解码为完全一致的有限非静音 PCM，以 cents 为单位统计联合发声帧的音高中位误差（10 cents），并校验 YuE2 的语义结束符与 VAE 解码完成，比单纯贴耗时数字更有说服力。
- 启动脚本兼容 macOS 自带的 Bash 3.2，说明目标场景是桌面端开箱即用，而非仅 Linux 服务器。

## 5. 对项目发展的影响
README 表明 LightX2V 聚焦轻量视频/音频生成推理，提供 Docker 与中英文档。这两项提交分别从"硬件覆盖度"和"单次生成延迟"两个维度推进该目标：前者降低入门门槛、扩大社区基数，后者提升生产效率。二者叠加，有助于项目从研究者工具走向面向更广泛创作者的实用推理框架，并为后续在更多异构芯片上复用统一的设备抽象层积累经验。

## 详细提交记录

### [8f713bc](https://github.com/ModelTC/LightX2V/commit/8f713bc406fce76dfc0e972fc02e571c9db665e3)

- **作者**: Youyang Qu
- **时间**: 2026-12-08T11:44:38Z
- **提交信息**: Support Apple Silicon MPS inference for Seed-VC, YingMusic-SVC and YuE2 (#1793)

## Changes

Run Seed-VC V1 singing voice conversion, YingMusic-SVC and YuE2-3B song
generation on a single Apple Silicon GPU with `PLATFORM=mps`. The
existing CLI and HTTP service use the same model runners.

- Share device selection, synchronization and allocator reporting across
the three audio runners. The MPS path uses resident weights and eager
execution. It reports the current PyTorch allocation at request
completion. CUDA retains its indexed-device and peak-memory handling.
- Use device-aware autocast for the YingMusic DiT and convert RMVPE
pitch estimates to FP32 before transferring them to MPS.
- Make the single-device launch scripts work with macOS Bash 3.2 and
document the CLI and HTTP commands in English and Chinese.

## Apple Silicon validation

Apple M5, 24 GB unified memory, macOS 27.2.1, PyTorch 2.14.1. Each row
uses official example 1, real weights and a separate HTTP submission,
status poll and result download. Times measure generation after model
startup.

| Model | Example | Output | CLI / HTTP | MPS allocation at CLI
completion |
| --- | --- | --- | --- | --- |
| Seed-VC V1 | Convert the 28-second *See You Again* vocal to the
supplied `s2p1` reference, preserving pitch | 28.177 s, 44.1 kHz mono |
51.2 / 47.4 s | 1.20 GiB |
| YingMusic-SVC | Convert the 32-second *Lvzhou* lead excerpt using
`sun_yanzi.wav`, 100 steps and zero transposition | 31.997 s, 44.1 kHz
mono | 149.6 / 146.8 s | 1.69 GiB |
| YuE2-3B | Generate `city_lights` from the supplied English lyrics and
ABC melody | 32.879 s, 48 kHz stereo | 59.8 / 58.5 s | 7.29 GiB |

For each model, CLI and HTTP outputs decoded to identical, finite,
non-silent PCM. Median absolute source/output pitch error was 10 cents
on jointly voiced frames for both conversion examples. YuE2 reached its
semantic end token and completed VAE decoding. Manual listening
acceptance passed for all three outputs.

The combined change passed Ruff lint and formatting, Bash syntax checks,
and a real MPS device/RNG/synchronization/allocator check. Its model
files match the individually exercised branches. CUDA dispatch was
checked with mocks; CUDA hardware inference was not exercised.

Reproduction commands are in the [Seed-VC
guide](https://github.com/q6y6y6/LightX2V/blob/c9f10860ce02a73d5fb159fcc3858e9edf814453/scripts/seedvc/README.md#apple-silicon-mps),
[YingMusic
guide](https://github.com/q6y6y6/LightX2V/blob/c9f10860ce02a73d5fb159fcc3858e9edf814453/scripts/yingmusic/README.md#apple-silicon-mps)
and [YuE2
guide](https://github.com/q6y6y6/LightX2V/blob/c9f10860ce02a73d5fb159fcc3858e9edf814453/scripts/yue2/README.md#apple-silicon-mps).

Co-authored-by: q6y6y6 <203597611+q6y6y6@users.noreply.github.com>

### [f635256](https://github.com/ModelTC/LightX2V/commit/f63525655d2085a48e4eb9b26b81d6c6dddf2dcb)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-08T10:27:50Z
- **提交信息**: minimax-h3-causal: overlap video VAE decoding with DiT KV updates (#1792)

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2361
- **最后更新**: 2026-12-08T11:03:40Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7082
- **最后更新**: 2026-12-09T02:56:44Z

## 提交统计

- **昨日提交总数**: 39
- **提交者数量**: 25
- **主要提交者**: Brandon Zhang, Hua Huang, Akaash Parthasarathy

## AI分析总结

# FlashInfer 昨日提交分析总结

昨日 39 个提交以**基础设施维护与 Bug 修复**为主线，兼顾性能优化、功能扩展与测试完善，整体围绕"高性能 GPU 推理内核"定位展开。

## 一、主要更新

**性能优化**占比最高：Prefill PDL 移除冗余 barrier（小批量因果 prefill 提升 2.0–3.8%）；Cake GDP/KDA 预填充门控与调优（B200/GB300 geomean 提速约 3%–4%，prepared launch 最高 6.31×）；firefly NVFP4 MoE 引入 locality domains 与按 die 分块；Sage FP8 稀疏注意力移植（图延迟提升 13–42%，最高 1.725×）；SM120 MegaMoE W4A4/W4A8 优化；MLA split-KV 路由阈值细化（B200 加速 1.714×）。

**功能新增**包括：BF16-query/FP8 E4M3 KV 稀疏解码路由、FP8 DeCo-Attention 后端（SM90/100/103/107，长序列最高 1.6 倍加速）、MAGI-2 多头隐式 MoE 融合 BF16 内核、SM120 Sage BSA 的 LSE/GQA 支持、batch_invariant 加载预量化 FP8/FP4 专家权重（加载缩短约 15–25 倍）、SM120 Mamba2 SSD chunk-scan prefill 后端，以及面向 MoE 小批量大专家场景的协作块路由内核（移植自 TensorRT-LLM 并针对 B200 校准）。

**依赖与工程质量**：CUTLASS 子模块由 4.5.0 预发布升级至 v4.9.0（#10311），配套修复模板签名、调度器接口与 Windows 补丁识别；对齐 FMHA v2 与 TensorRT-LLM 导入文件的 Apache-2.0 许可头；CI 按声明 GPU 资源运行测试；统一基准脚本覆盖 17 类注意力 API；多 rank 测试资格改为从 `check_support()` 派生；隔离 KDA AOT 组合断言测试（#10490）。

**Bug 修复**涵盖：调优器图池引用泄漏（MoE 每次调用重新调优、GB300 启动超 2 小时）、autotuner 分布式缓存误删、VC-Attention 长序列崩溃与精度问题、SM107 寄存器分配回归、SwapAB 冷 L2 调优误选 tile、Windows MSVC 编译与 cuDNN 版本要求、MoE finalize 向量化路径指针对齐检查（#10368）、ColonelsMoE ceil 浮点舍入丢行（#10485）、跳过会挂起的 trtllm-gen BMM 配置（#10369），并移除死代码、规避 nvidia-cutlass-dsl 破坏性变更。

## 二、关键变更与项目方向

这些提交共同推动三大方向：一是**低精度化**，FP8/NVFP4/MXFP4 在注意力（DeCo、Sage）与 MoE 中全面铺开；二是**多架构覆盖**，SM90 至 SM120 获得一等支持，locality domains 利用 GB200 双 die 拓扑分区调度，SM120 上此前被 SSDCombined 拒绝的几何形状现已可用；三是**生产可靠性**，CUDA Graph 安全、位级确定性输出与调优器缓存修复显著提升企业级可用性。CUTLASS 升级是上层内核的基础演进，多项修复镜像上游 TensorRT-LLM，体现项目与 NVIDIA 官方栈保持同步、降低双维护成本。

## 三、技术关注点

PDL 下仅需单线程发出 `launch_dependents`，全 CTA barrier 纯属浪费；FP8 E4M3 可被 BF16 精确表示，保证两条路由位级一致；冷 L2 剖析中 `delay_kernel` 被主机入队时间耗尽导致误测，改用 CUDA graph 回放的根因分析十分深入；MoE 内核中 FC1→SwiGLU→FC2 中间值停留寄存器/TMEM，配合 cp.async.bulk 环形缓冲实现零 DRAM 中间结果；persistent launch 以独立计数器槽避免并发图重放冲突；CUDA graph 须在 green context 存活期间销毁；向量化 finalize 仅检查行宽整除而忽略 16 字节对齐会触发 `cudaErrorMisalignedAddress`，现以共享 `isAligned16` 统一防护；fast-math 下 `75/15 = 5.00000048` 被 ceil 抬到 6 造成丢行，说明数值健壮性不可忽视；路由内核保留 FlashInfer 特有的后处理契约（无偏 sigmoid 重算、CUDA graph padding、programmatic launch completion）。

## 四、整体影响

FlashInfer 正从单点注意力内核库演进为覆盖注意力、MoE、KDA、Mamba、autotuner 的全栈推理算子平台。性能提交集中在延迟敏感路径并持续拉开 Blackwell 上的差距，基础设施修复保障大规模 MoE 部署的启动与回归质量，许可合规与生态移植（TensorRT-LLM、SGLang、vLLM）夯实其作为推理内核标杆的基础设施地位。这批工作体现了项目成熟期的典型特征：保持与 NVIDIA 官方栈同步的同时稳步扩展硬件覆盖、深耕 MoE/Mamba 性能与正确性，并通过严格测试保障质量，为 vLLM 等框架在新硬件上的部署铺平道路，巩固了其作为 TRT-LLM 开源生态重要一环的地位。

## 详细提交记录

### [8d619ac](https://github.com/flashinfer-ai/flashinfer/commit/8d619acdd953a72c6618141f7a1dd2414b6a6006)

- **作者**: Dhiraj Reddy (cuDNN/FlashInfer)
- **时间**: 2026-12-08T23:16:18Z
- **提交信息**: feat(prims-ts): BF16-query / FP8 E4M3 K/V route for QToken sparse decode (#10181)

## 📌 Description

### Summary

`QTokenKvBlockSparsePagedTSWrapper` (the prims-ts
QToken-KvBlock-Sparse-Attention decode kernel, SM100-class) accepted
only matching Q/K/V dtypes or NVFP4 K/V. Serving engines that keep the
KV cache in FP8 E4M3 therefore had two options: quantize the query to
FP8 as well (the FP8 Q/K/V route, which changes the numerics) or not use
the kernel at all. This PR adds a third route: BF16 query, E4M3 K and V
from the paged HND cache, BF16 output, computed in BF16 on the exactly
expanded E4M3 values, as the existing BF16 route computes on an upcast
cache (the two outputs agree to BF16 rounding; the next paragraph has
the measured relation). The first consumer is SGLang's QSA decode
attention: its opt-in prims-ts backend (sgl-project/sglang#51976, still
open) accepts BF16 KV pools only, so `--kv-cache-dtype fp8_e4m3`
deployments of Qwen3.8-Flash-Next stay on the default gather path.

The route reuses the KeepsMmaAb Q64 one-instance recipe of the
BF16-query / NVFP4-KV route. The paged loader stages each 128-channel
E4M3 band of a KV128 tile (16 KB, the SW128 layout it already produces
for every 1-byte cache) in a three-stage raw ring; a transform warp
group (8 warps) expands each band exactly into one BF16 D128-band ring
stage (two stages per operand, one tile), and QK and PV run the BF16
Keeps MMAs with FP32 accumulation. Every E4M3 value is representable in
BF16, so the route runs on the operands of the BF16 route over the
upcast cache. The two outputs are bit-identical where that route takes
the same recipe (more than 16 Q rows per KV head). With fewer rows that
route takes a SwapsMmaAb recipe, which rounds intermediate values
differently: about half the output elements then differ, by one BF16 ulp
of the largest output in most geometries and two in some (never more in
about 10,000 runs on a B200), and both results are about equally close
to the FP32 reference. Per-tensor scales stay caller-composed as for FP8
Q/K/V: the K scale multiplies `sm_scale`, the V scale is `v_scale`.
Shared memory: 32 KB Q + 48 KB raw ring + 2 x 64 KB BF16 rings + 3 KB,
of 227 KB.

Supported with this PR: head_dim 256, fixed queries (decode) with at
most 64 Q rows per KV head (`group_size * Hq / Hkv`, one Q64 Keeps
tile), split-KV on or off. The resolver refuses FP16 queries, other head
dims, packed queries and wider groups with a `ValueError` that names the
accepted set; `kv_scale_factors` stay NVFP4-only. The Q128 tile would
fit one raw stage and is left unqualified rather than shipped untested.
`suggest_q_token_kv_block_sparse_group_size` takes the cache dtype
(`kv_dtype=torch.float8_e4m3fn`) and then suggests only groups within
that 64-row bound.

### What changes

Paths are under `flashinfer/attention/prims_ts/variants/` (the layout of
#9982, onto which this branch is rebased).

- `q_token_kv_block_sparse_metadata/grouping.py`:
`resolve_decode_config` admits (bf16 Q, e4m3 K/V, bf16 out) at head_dim
256 for fixed queries of at most 64 Q rows per KV head and routes it,
like the NVFP4-KV case, through the Keeps transform policy; the launch
gets `fp8_keeps_kv_profile`. BF16 Q always prefers Keeps and the
admitted geometry always yields the one-instance KV128 launch, so there
is no Swaps fallback for this dtype pair (asserted).
`suggest_group_size` takes `kv_dtype` and applies the same bounds.
- `q_token_kv_block_sparse_metadata/selection.py`:
`MAX_FP8_TRANSFORM_TILE_SIZE_Q = 64`, the one constant read by the
planning refusal and by the group suggestion; the coverage rule takes
the row bound as a parameter.
- `decode/kernel/config.py`: `fp8_keeps_kv_profile`; the whole-row
raw-stage rules (`num_raw_kv_head_dim_stages`, `raw_kv_head_dim_stage`)
and `uses_nvfp4_raw_register_capture` are now NVFP4-only, so an E4M3 raw
stage is one D128 band; a validator alternative for the FP8 Keeps
transform.
- `decode/kernel/resources/tmem_transformed_kv.py`:
`SmemFp8RawKvResource` (raw band-ring addressing) and
`SmemKvFromFp8Resource.transform_from_raw` (per-band E4M3 to BF16
expansion with `cvt.rn.bf16x2.e4m3x2`, one 16-byte chunk per
`ld.shared.v4` / two `st.shared.v4`).
- `decode/kernel/resources/smem_resources.py`: the lane-parallel Keeps
raw-ring loader computes band offsets from the storage dtype.
- `decode/kernel/tasks/transform_kv.py`:
`create_fp8_keeps_transform_task`, the K-head / K(i+1), V(i) / V-tail
loop of the NVFP4 task with a raw wait and release per band.
- `decode/kernel/schedule.py`: chooses the FP8 raw ring, ring writer and
task when the transformed K/V is E4M3.
- Docs: `decode/README.md`,
`q_token_kv_block_sparse_metadata/README.md`, the wrapper's `plan()` /
`run()` docstrings and the group-suggestion docstring (`kv_dtype`).
- Tests: policy rows (3/1 to 64/1, the full Q64 tile) and rejection rows
(FP16 Q, FP16 output, FP8 Q over BF16 K/V, head_dim 128, packed queries,
96 Q rows per KV head) in `tests/attention/test_attention_ts_decode.py`,
plus host tests that the group suggested for this cache is one planning
accepts (five geometries, including the reviewers' 152 requests x 8
tokens x 16/1 case, which gives G4 with `kv_dtype` and G8 without), that
the helper refuses the geometries planning refuses (at the 64/65
boundary), that `kv_dtype=q_dtype` is the default for every Q dtype, and
that `kv_dtype` is refused with `nvfp4_kv=True`.
`tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py`
gains a reference test (FP32 reference over the upcast cache, the BF16
route over the upcast cache, CUDA-graph replay on new queries, lengths
and ids, an inactive request) over Hq/Hkv 3/1 to 64/1, 4 to 64 rows, 4-
and 64-token fragments, split and non-split, k_scale 0.25 with v_scale
2.0; the existing current-block-budget grid (sliced K/V views, per-head
patterns, explicit request/position metadata, 8-token fragments, both
current-block modes) takes a `kv_dtype` and runs the new route at G1 and
G4 x 16 heads; and a rejection test for `kv_scale_factors` and FP16
queries.
- Benchmark:
`benchmarks/bench_prims_ts_q_token_kv_block_sparse_decode.py` (arms
`bf16`, `fp8kv`, `fp8q`; CUPTI when available, L2 flushed before every
iteration so back-to-back launches of these PDL kernels do not overlap
in the measurement). `--refcheck` compares every arm with an FP32
reference (error relative to the reference's largest value: 2 % for
`bf16` and `fp8kv`, 10 % for `fp8q`) and the `fp8kv` arm with the `bf16`
arm on the upcast cache (two BF16 ulps at the largest output magnitude),
and exits with status 1 when any comparison is out of tolerance (a
non-finite output counts as one). A `--context` that is not a multiple
of `--page-size` gets a partial final page.

### Correctness

**Local, B200 (SM100).** At the current head c3b7e5a93 (on main
24e93115c, which includes #6605 and #9647):
`test_attention_ts_q_token_kv_block_sparse_metadata.py` 345 passed; the
QToken-sparse subset of `test_attention_ts_decode.py`, with #6605's PDL
launch tests, 144 passed; the 13 route tests pass under
nvidia-cutlass-dsl 4.8.0, 4.9.0.dev1 and 4.9.0, and with PDL forced off
under 4.8.0 and 4.9.0. A PDL ordering probe of the E4M3 kernel (the
preceding kernel releases its dependents first and writes `sm_scale`,
`v_scale` or `seq_lens` late; eager and in a CUDA graph) passes with PDL
on and off, and the two modes give bit-identical outputs. Full files at
the previous head merged into main 8b48bee9f:
`test_attention_ts_decode_mixed_precision.py` 600 passed, 96 skipped;
`test_attention_ts_decode.py` 713 passed.

**Benchmark `--refcheck`, same GPU.** Run at ead59baed (the PR's files
are byte-identical at the current head); the default sweep and the 3-
and 4-token contexts were repeated at the current head with identical
refcheck lines. The default sweep (4 head ratios x 3 batch sizes) exits
0: the error against the FP32 reference is at most 0.5 % of the
reference's largest value for `bf16` and `fp8kv` and 3.3 % for `fp8q`
(tolerances 2 % and 10 %), and `fp8kv` differs from `bf16` on the upcast
cache by 2.44e-4 in every cell (one BF16 ulp at these magnitudes,
tolerance 4.88e-4). It also passes at contexts of 1, 3, 4 and 32767
tokens, with 64-token blocks at a 65,536-token context, and with a
partial final page. Injected faults are reported and make it exit 1: an
output filled with NaN, a zeroed FP8-query output, outputs scaled by
0.95 or 0.7, every output zeroed, and a zero upcast tolerance. At
c3b7e5a93 the default sweep and the 3- and 4-token contexts pass again
(48 of 48 comparisons each), as does the default sweep under
nvidia-cutlass-dsl 4.9.0 and with PDL forced off.

**Internal CI at 7a58c318d (pipeline 87057249).** Every GPU lane passed
with the tests executed: B200, GB200 and GB300 at CUDA 12.9 / 13.0 /
13.4 (334 and 673 passed, 600 passed + 96 skipped for the three files),
VR NVL72 (334 passed, 646 passed + 27 skipped, 600 passed + 96 skipped),
and H100, RTX Pro 6000 Blackwell and Spark for the host-side cases. The
pipeline was red for the CPU lane only: timeouts in
`tests/cpu/gemm/test_mxfp8_precompile.py` and
`tests/cpu/prims_ts/test_batched_gemm_schedule_validation.py`, which
import nothing this PR changes and failed the same way in three other
pipelines that day, while this branch's previous head passed that lane.

The first revision (5fd03c474, before the rebase over #9982) passed on a
B200: `test_attention_ts_q_token_kv_block_sparse_metadata.py` (334
passed, 330 before the new cases),
`test_attention_ts_decode_mixed_precision.py` (600 passed, 96 skipped)
and the NVFP4/FP8/transform/Keeps selection of
`test_attention_ts_decode.py` (265 passed); and on a B300 (SM103): 70
host-only cases and the 13 GPU cases.

### Performance

One exclusively allocated 8 x B300 node (SM103, 148 SMs, driver
580.126), GPU 0,
`benchmarks/bench_prims_ts_q_token_kv_block_sparse_decode.py
--refcheck`, `bench_gpu_time` with CUPTI (kernel time) and the L2
flushed before every iteration, median per decode step of one sparse
layer in microseconds, 32K context, 512 blocks of 4 tokens plus the tail
per request, page 64, head_dim 256. Measured at the first revision of
this branch (5fd03c474 on main def059972); the rebase over #9982 ported
this PR's kernel code to the new files without a functional change, and
the numbers have not been re-measured on the rebased head. The sweep ran
twice, alternated with the same sweep on the base commit (below); the
two passes agree within 0.5 us and the first is shown. "FP8 bytes" is
the K+V traffic of the E4M3 arms; the BF16 arm reads twice that.

| Hq/Hkv | rows | BF16 Q/K/V | BF16 Q, E4M3 K/V (this PR) | E4M3 Q/K/V |
FP8 bytes | this PR / BF16 | this PR / FP8-Q |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 3/1 | 64 | 31.8 | 29.7 | 25.8 | 67 MB | 0.93x | 1.15x |
| 3/1 | 128 | 47.8 | 42.3 | 34.6 | 134 MB | 0.88x | 1.22x |
| 3/1 | 256 | 90.6 | 80.7 | 65.1 | 269 MB | 0.89x | 1.24x |
| 6/1 | 64 | 31.8 | 29.5 | 25.8 | 67 MB | 0.93x | 1.14x |
| 6/1 | 128 | 47.9 | 42.4 | 35.2 | 134 MB | 0.88x | 1.20x |
| 6/1 | 256 | 91.1 | 81.0 | 65.1 | 269 MB | 0.89x | 1.24x |
| 12/1 | 64 | 31.9 | 29.4 | 25.8 | 67 MB | 0.92x | 1.14x |
| 12/1 | 128 | 48.7 | 42.2 | 34.3 | 134 MB | 0.87x | 1.23x |
| 12/1 | 256 | 92.3 | 81.0 | 64.8 | 269 MB | 0.88x | 1.25x |
| 24/2 | 64 | 48.9 | 42.1 | 34.6 | 134 MB | 0.86x | 1.22x |
| 24/2 | 128 | 93.1 | 80.9 | 64.5 | 269 MB | 0.87x | 1.25x |
| 24/2 | 256 | 174.4 | 151.6 | 115.8 | 538 MB | 0.87x | 1.31x |

The new route reads half the bytes of the BF16 route and runs 7 to 14 %
faster than it; it is 1.14x to 1.31x slower than the FP8-query route,
which runs FP8 tensor-core work on the same padded Q64 tile and needs no
transform warps. The transform's register grant between 48 and 80 and
the raw ring depth change nothing, and shared memory is full at three
raw stages. An earlier revision of this description named an E4M3 source
for the TMEM-transformed SwapsMmaAb recipe as the remaining lever. A
later exploratory decomposition (a shared B200, not a dedicated-node
measurement) does not support that: the FP8-query route runs the same
KeepsMmaAb Q64 recipe, more than half of the gap comes from BF16 instead
of FP8 operands, which this route keeps by design, and the recipe choice
moves the time by a few percent in either direction.

The existing routes are unchanged. The base commit (def059972) with the
same benchmark on the same GPU, run alternately with the branch (base,
branch, base, branch), gives for BF16 Q/K/V 31.5 / 48.4 / 90.9 us at 3/1
and 48.1 / 91.0 / 175.3 us at 24/2 for 64 / 128 / 256 rows, and for E4M3
Q/K/V 26.0 / 35.0 / 64.9 us and 34.7 / 65.0 / 117.3 us; every cell of
the two arms agrees with the branch within 1 us except BF16 24/2 at 128
rows (93.1 and 91.7 us on the branch against 91.0 and 90.9 us on the
base).

### End to end

SGLang with an FP8 KV cache, one exclusively allocated 8 x B300 node:
sgl-project/sglang#51976's branch plus the change that lets its
FlashInfer QSA decode backend accept FP8 pools (a follow-up PR to
#51976), FlashInfer built from this branch, Qwen3.8-Flash-Next-FP8, TP8,
`--kv-cache-dtype fp8_e4m3`, 32768-token prompts, 1024 output tokens,
launch order A B B A. A is the default QSA decode path (gather plus
trtllm-gen over the FP8 pool); B uses this route on all eight ranks. The
metric is the server-side decode step time (running requests divided by
the logged generation throughput, median over about 200 decode-log lines
per cell; both launches shown).

| running requests | A default (ms) | B this route (ms) | B / A |
|---:|---:|---:|---:|
| 1 | 3.82, 3.70 | 3.73, 3.76 | 0.995 |
| 8 | 4.60, 4.58 | 4.60, 4.59 | 1.000 |
| 32 | 7.41, 7.34 | 7.24, 7.24 | 0.982 |
| 64 | 9.14, 9.18 | 8.94, 8.98 | 0.978 |
| 128 | 11.44, 11.47 | 10.98, 11.01 | 0.960 |
| 256 | 15.41, 15.45 | 14.44, 14.49 | 0.937 |

The decode step shortens by 2 % at 32 to 64 running requests, 4 % at 128
and 6 % at 256, and is unchanged at 1 to 8. GSM8K (5-shot, greedy, 1319
questions, two launches each) is unchanged: A 0.974 and 0.973, B 0.975
and 0.973.

## 🔍 Related Issues

- sgl-project/sglang#51976 (the FlashInfer QSA decode backend; FP8 pools
follow in a separate PR once this route is in a released FlashInfer).
- The BF16-query / NVFP4-KV route this one mirrors.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Run on the changed files; every hook
including mypy passes.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets:
`tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py
tests/attention/test_attention_ts_decode.py
tests/attention/test_attention_ts_decode_mixed_precision.py`

## Reviewer Notes

- Rebased onto main 24e93115c. The only conflict was in the `plan()`
docstring, where this PR's dtype paragraph and #6605's `enable_pdl`
paragraph meet; both are kept, and `git range-diff` shows commits 2 to 9
identical and commit 1 changed in context only. The new last commit
moves the E4M3 Keeps transform to the CUTLASS DSL 4.9 Task API helpers
of #9647 (`runtime_domain_end`, `consumer_work_stage`), which its NVFP4
sibling already uses: without them the route hangs or returns wrong
values under nvidia-cutlass-dsl 4.9, which `requirements.txt`
(`>=4.8.0`) admits; under 4.8 the helpers are identities and the
generated code is unchanged. The route takes #6605's `enable_pdl` like
the other QToken dtypes.
- Review findings addressed after the first revision, one commit each:
the group suggestion now agrees with `plan` for this cache (`kv_dtype`);
the benchmark's `--refcheck` fails on a mismatch; a non-finite benchmark
output is recorded as a mismatch instead of stopping the sweep; the
benchmark accepts a context that is not a multiple of the page size.
- Corrections from a second pass over those fixes, one commit each: the
first revision said the result "equals" the BF16 route over the upcast
cache, which holds bit for bit only where both take the same recipe (the
Summary above has the measured relation); the `kv_dtype` entry is scoped
to non-NVFP4 caches and its errors are split by cause; tests at the
edges of that contract; the benchmark's reference tolerance is relative.
- The branch is rebased over #9982 (one folder per attention feature);
the feature commit is the same change ported to the new files, with no
kernel-code difference. Earlier it was rebased over #9771 (D512 grouped
Keeps for NVFP4 and FP8 K/V), where the only overlap is the whole-row
raw-stage rule: #9771 added `use_whole_tile_nvfp4_raw_stage`, this PR
narrows the Keeps-transform clause to NVFP4; both clauses are kept, the
D512 FP8 profile of #9771 is a homogeneous FP8 config and never enters
the transform path.
- The route keeps the head-aware 4-D paged copies for its K/V; the flat
compact-HND TMA locator path that pure BF16 and pure FP8 Keeps profiles
take on contiguous single-head caches is not enabled for it yet (a perf
follow-up once its 1-byte D128 bands are checked against that map).
- AI-assisted: design, code and tests were developed with Claude Code
and measured on the hardware named above.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added support for BF16 queries with FP8 E4M3 key/value caches for
selected sparse decode configurations, with BF16 output.
* Group-size recommendations now account for the cache format and limit
this configuration to 64 query rows per KV head.
* Added a benchmark for comparing supported cache and query formats,
with optional reference checks on compatible GPUs.

* **Documentation**
* Documented supported configurations, precision behavior, and
constraints for the new cache option.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [ef8f989](https://github.com/flashinfer-ai/flashinfer/commit/ef8f989043d23e46b5a26e72478ead3b1c2c66e8)

- **作者**: Adrian
- **时间**: 2026-12-08T23:11:18Z
- **提交信息**: test(moe_ep): derive Prims-TS skips from runner support (#10578)

## 📌 Description

The multi-rank tests duplicated Prims-TS format and SM107 compiler
qualification rules in a test helper. That helper could keep skipping
configurations after `PrimsTsRunner.check_support()` begins admitting
them.

Build the same `MoEConfig` used by the test, resolve its runner through
the mapping used by `MoELayer`, and use `check_support()` as the
eligibility source. Gather each rank’s outcome before skipping or
constructing communication buffers. Preserve the existing skip for an
unavailable native SM107 DSL target; gather unexpected errors and fail
consistently on every rank.

This follows up on #10518, which fixed the current SM107
`NoEligibleBackend` failures. #10482 remains the context for that
original failure; this PR does not claim to fix it again. The earlier
runner-based proposal in #10530 is closed.

## 🔍 Related Issues

Related: #10482, #10518, #10530.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] Existing pre-commit environment used.
- [x] Commit hooks are installed and ran.
- [ ] All-files pre-commit was not run; changed-file hooks passed.

## 🧪 Tests

- [x] Updated multi-rank eligibility checks to use the candidate runner.
- [ ] Tests were not run locally. Targeted CI is requested for
`tests/moe_ep/test_moe_ep_communication_multirank.py`.
- [ ] Full-scope CI is not required.

### 🧾 Test Coverage Requirements

- GPU architecture: two- and four-rank SM100, SM103, or SM107 lanes.
- CUDA Toolkit: one supported by the Prims-TS installation on the lane.
- Environment variables: launch with the existing torchrun test
configuration.
- Optional packages: `nvidia-cutlass-dsl`; native SM107 support is
needed to execute the qualified NVFP4 case.

## Reviewer Notes

Please focus on the narrow handling of the native-SM107 prerequisite,
and on ensuring all ranks receive the same skip/failure outcome before
proceeding. Changed-file pre-commit hooks, including guardwords, passed.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **Tests**
- Multi-rank MoE tests now check Prims-TS support on each rank and skip
consistently when any rank does not support the configuration.
- Unexpected runtime errors continue to fail tests, while a specific
unsupported-architecture condition is treated as a skip.
  - Removed a standalone eligibility test and its helper.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [e77d97c](https://github.com/flashinfer-ai/flashinfer/commit/e77d97caeb084ac819f7d10b1486ae3fd3fe5532)

- **作者**: Jimmy Zhou
- **时间**: 2026-12-08T23:10:26Z
- **提交信息**: bench(attention): cover attention, MLA and sparse attention APIs (#7620)

## 📌 Description

**Problem.** The unified benchmark script
(`benchmarks/flashinfer_benchmark.py`) could time only 10
attention-family routines. Many public attention APIs, and several
backends of the routines it did have, had no benchmark line at all:

- Whole APIs: paged KV-cache append, merging partial attention states,
MLA K concat, block-sparse attention, the MSA top-K select, and the DSA
indexer logits (`paged_mqa_logits`).
- Backends: decode `xqa` and `cute-dsl`; paged prefill `cute-dsl` and
`batch-attention` (the persistent mixed prefill/decode kernel); ragged
prefill `auto` and `cutile`; MLA wrapper `trtllm-gen` and `cutile`.
- Model features: sliding window, logit soft-cap, attention sinks, FP8
KV with one scale per token and head.
- SM107 (compute capability 10.7): the per-architecture backend table
(`routine_cc_to_supported_backends`) had no 10.7 entry for several
backends the library now accepts there.

**What this PR adds.** Attention-family routines go from 10 to 17. Only
files under `benchmarks/` change.

- New routines: `append_paged_kv_cache` (incl. NVFP4 and slot-mapping
writes), `merge_states`, `concat_mla_k`, `concat_mla_kv_quant_fp8` (the
fused MLA K/V pack + FP8 cast), `MSATopKSelect`, `paged_mqa_logits`,
`BlockSparseAttentionWrapper`.
- New backends: those listed above, plus `cute-dsl-rubin-mtp` (the
SM107-only FP8 multi-token-prediction MLA decode kernel) and DSv4 sparse
MLA looping over all its backends.
- New flags: `--window_left`, `--logits_soft_cap`, `--sinks`,
`--use_token_head_sf` (per-token-head FP8 KV scales),
`--sparse_mla_top_k` (token-sparse MLA decode), `--use_fp16_softmax` /
`--uses_spcompress` (SM107-only MLA knobs),
`--skip_softmax_threshold_scale_factor`, and for `top_k_varlen` the
page-table output (`--page_size`) and chunked-prefill mode (`--topk_mode
prefill --chunk_len`).
- A backend that cannot serve a requested mode is dropped rather than
run without it. Two cases are easy to miss: paged prefill with both
`--sinks` and `--logits_soft_cap` drops fa2/fa3/auto (their
attention-sink wrapper has no soft-cap), and the trtllm-gen-only knobs
drop decode `trtllm-native` off SM10x, where it resolves to xqa. Others:
batch decode with `--spec_dec_mask full` drops `cute-dsl`, ragged
prefill with `--window_left` drops `trtllm-native`, and the block-sparse
`vsa_sm100_blk64` backend is offered only when the query and KV head
counts match.
- A mode flag that a routine does not forward to the library (for
example `--sinks` on `merge_states`) skips the line with an `[ERROR]`
instead of timing it. The CSV writer fills the mode columns from the
command line, so the row would otherwise claim a mode that never ran.
- Backends that can only reject a shape while building or compiling the
kernel (cuDNN, CuTe DSL, cuTile, the `vsa_*` block-sparse kernels) are
tried once and dropped with a `[WARNING]` if they refuse; the line's
other backends still run. Out-of-memory errors are not treated as a
rejection and still stop the line.
- No FlashAttention-2-family backend (`fa2`, `fa2_tc`, `fa3`) is added
anywhere: their rows in the per-architecture table are the same as on
`main`. Routines that only those backends serve (single-request
decode/prefill, `VariableBlockSparseAttentionWrapper`) are therefore not
added, and `BlockSparseAttentionWrapper` lists only `cutile` and the
`vsa_*` kernels.
- The Cake backend is not offered anywhere (out of scope).
`concat_mla_kv_quant_fp8 --backends auto` is listed only on 10.7,
because on 10.0/10.3 the library's `auto` resolves to the Cake kernel
for most head counts; `specialized` is the non-Cake kernel and is listed
everywhere.

**Per-architecture table rows added** (backends added to existing
routines, or the full row for new routines). Every 10.0, 10.3 and 10.7
entry is backed by a timed result line on B200, B300 or SM107 hardware;
9.0 and 12.x rows rest on the library's own architecture guards.

| routine | SM100 / SM103 | SM107 |
|---|---|---|
| BatchDecodeWithPagedKVCacheWrapper | + cute-dsl, xqa | + cute-dsl, xqa
|
| BatchPrefillWithPagedKVCacheWrapper | + cute-dsl, batch-attention | +
cute-dsl, batch-attention |
| BatchPrefillWithRaggedKVCacheWrapper | + auto, cutile | + auto, cutile
|
| BatchMLAPagedAttentionWrapper | + cutile, trtllm-gen | + auto, cutile,
trtllm-gen, cute-dsl-rubin-mtp |
| trtllm_batch_decode_sparse_mla_dsv4 | + cute-dsl | + trtllm-gen (row
was empty) |
| BlockSparseAttentionWrapper (new) | cutile, vsa_sm100_blk64 | same |
| MSASparseAttention / MSASparseDecode | cudsl / cudsl, trtllm-gen |
same |
| MSATopKSelect (new) | cudsl | — |
| concat_mla_kv_quant_fp8 (new) | specialized | specialized, auto |
| other new routines | one row each (cuda / cute-dsl) | same |

Totals against current `main`: +20 entries on 10.0, +20 on 10.3, +22 on
10.7, none removed. cuTile on SM107 needs `tileiras` 13.4 or newer; with
an older one it is dropped at run time and the line's other backends
still run.

**Harness changes that alter existing results** (the perf dashboard
reads this script):

- cuDNN paged prefill raised a cuDNN version error that killed the whole
testlist line, so four existing paged-prefill lists produced 0 rows on
`main`. cuDNN backends are now tried and dropped at run time; those
lines report their other backends again.
- `trtllm-native` decode now records which kernel actually ran in
`resolved_backend` (`trtllm-gen` or `xqa`) instead of `trtllm-native`.
- Non-causal paged prefill lines now include trtllm-gen rows, and 10.7
lines gain rows for the newly listed backends.
- MSA lines (`MSASparseAttention`, `MSASparseDecode` and the other MSA
routines) no longer produce rows on SM90. On `main` these routines had
no per-architecture filter; they now have table rows, and those rows
have no 9.0 entry, so `cudsl` is dropped there with a warning. Adding a
9.0 entry is listed under "Still not covered".
- A line that sets a mode flag its routine ignores now produces no rows
(see above); on `main` it ran and the flag had no effect.

**New CSV columns** (added at the end of the attention and
sparse-attention column groups, so the general columns that follow them
shift right; existing columns keep their relative order and names — read
the CSV by column name, not position): `window_left`, `logits_soft_cap`,
`sinks`, `use_fp16_softmax`, `uses_spcompress`, `use_token_head_sf`,
`skip_softmax_threshold_scale_factor`, `kv_cache_kind`, `slot_mapping`,
`num_states`, `dsv4_layer`, `sparse_mla_top_k`, `compress_ratio`,
`seq_len_distribution`, `load_balance`, `return_values`, `topk_mode`,
`chunk_len`, `mqa_dtype`, `next_n`, `block_r`, `block_c`,
`block_density`. On existing lines they carry the flag defaults (for
example `window_left=-1`).

**Still not covered.** trtllm-gen decode FP4 output / LSE return /
decode context parallelism; MLA sinks, skip-softmax and LSE; the MLA
wrapper's `cute-dsl-*` variants and `autotune`; prims-ts sparse MLA
decode and q-token block-sparse wrappers;
`BatchDecodeWithAttentionSinkWrapper`; `fa3` decode on SM90; POD /
cascade wrappers; MSA rows for 9.0; single-request decode/prefill and
`VariableBlockSparseAttentionWrapper` (fa2-family only, left out on
purpose). `@flashinfer_experimental_api` modules, backward APIs and
multi-GPU attention are out of scope.

## 🔍 Related Issues

One of five independent sibling PRs that extend
`flashinfer_benchmark.py`, each a single change off `main`:

- attention (this PR)
- GEMM — #7621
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

- [ ] Tests have been added or updated as needed. No unit tests: this is
a benchmark-only change.
- [x] All tests are passing (`unittest`, etc.). Validation was a
pipeclean, below.

**Pipeclean.** Every attention example testlist (kept outside this repo)
was run once with all five families merged on top of `main`, one case
per distinct routine / backend / dtype combination:

| | lists, rc=0 | cases | CSV rows | lists with 0 rows (by design) |
|---|---|---|---|---|
| B200 (SM100) | 27 / 27 | 100 | 146 | SM107-only trtllm prefill list |
| B300 (SM103) | 27 / 27 | 100 | 146 | SM107-only trtllm prefill list |
| SM107 | 27 / 27 | 100 | 137 | MSA SM100 list (10.7 serves MSA only
through the NVFP4 paged path, covered by another list) |

The B200 and SM107 runs were repeated after rebasing all five branches
onto today's `main` (the merge now includes #7486): same lists, same
case and CSV-row counts on every list.

After the review round (rebase onto `main` at 6fd1320 plus the fix
commit 24b443c), a targeted set of 28 lines covering each changed code
path was run on B200: every reviewed case behaves as described above.
The full 27-list pipeclean and the SM103 / SM107 runs were not repeated
for that commit.

The pipeclean counts above predate commit 21c2003, which removed the
single-request and variable-block-sparse routines and the `fa2` / `fa3`
block-sparse backends; lines for those no longer exist.

After that commit, the attention-family lists were re-run on one GPU per
architecture: 49 lists, 168 cases each, taking the first case of every
distinct routine / backend / dtype / mode combination.

| GPU | Cases with rows | Dropped or filtered by design | Line aborted |
|---|---|---|---|
| H100 (SM90) | 69 | 81 | 17 |
| B200 (SM100) | 155 | 10 | 2 |
| B300 (SM103) | 155 | 10 | 2 |
| SM107 | 147 | 18 | 2 |

- The two aborted lines on SM100 / SM103 / SM107 were the same on all
three: a decode line where `trtllm-native` has no kernel for NVFP4 KV at
page size 32, and an MLA decode line where the CuTe DSL kernel rejects
32 heads. In both, the refusing backend took the other backends' rows
down with it. Commit 79c932a tries those backends once and drops them
with a `[WARNING]`; re-running the two lists on SM100 and SM107 gives no
aborts. That commit was not re-run on SM90 or SM103.
- The 17 aborted lines on SM90 are not introduced by this PR: 15 abort
the same way with `main`'s `benchmarks/` on the same node (FP8 / NVFP4
lines written for SM100+), and the other 2 request backends that
`main`'s parser does not accept.
- The run needs `nvidia-cudnn-frontend` 1.32 or newer, as current `main`
does.
- `attention_trtllm_ragged_sync_bf16` exits with an argument error on
every GPU (`--row_activity_mode default`); `main` rejects it too.

The existing attention CI lists were also re-run with this harness on
B200 and SM107: all rc=0 except one list that passes
`--row_activity_mode default`, which `main`'s argument parser also
rejects (a testlist bug, not this PR). A small FP8 ragged-prefill
refcheck mismatch between prims-ts and trtllm-native is identical on
`main`.

## Reviewer Notes

- `batch-attention` runs out of its fixed workspace on SM107 at
Llama-70B batch sizes; only GPT-OSS shapes are in the lists for that
backend there.
- Timings from the pipeclean are not quoted: the machines were shared.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Benchmarks now cover paged KV-cache updates, state merging, MLA
operations, paged MQA logits, block-sparse attention, and MSA top-k
selection.
* Top-k benchmarks add configurable decode and prefill modes, sequence
lengths, and output options.
* Attention benchmarks support additional configurations, including
sliding windows, soft caps, attention sinks, sparse MLA, and varied
cache layouts.
* Backend options now reflect hardware support, and unsupported
configurations are skipped.
* **Documentation**
* Benchmark guidance now describes supported attention modes, backend
constraints, and configuration options.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [390a097](https://github.com/flashinfer-ai/flashinfer/commit/390a097ae67d636b008570addadae0d5d8bbd59b)

- **作者**: Mingyang Wang
- **时间**: 2026-12-08T23:08:32Z
- **提交信息**: fix(attention): make BatchAttention and Cake bindings portable to Windows (#9735)

<!-- .github/pull_request_template.md -->

## 📌 Description

Native Windows nvcc/MSVC rejects preprocessing directives inside macro
arguments, which prevents BatchAttention and Cake FMHA JIT bindings from
compiling.

Use C++17 `if constexpr` for BatchAttention stride-mode dispatch and a
`static_assert` for unsupported modes. Move the four Cake FP8/NVFP4
conditionals outside complete `TVM_FFI_ICHECK_EQ` calls. Existing
stride, dtype, dimension, and kernel-launch behavior is preserved.

## 🔍 Related Issues

[NVBug 7110804](https://nvbugspro.nvidia.com/bug/7110804). Follows the
paged-prefill portability fix in #8048.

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

Targeted validation passed:

- BatchAttention: original Windows reproduction, 6 direct mode/layout
cases, 13 existing Windows cases, and 30 Linux checks.
- Cake: four binding configurations compiled on both Windows and Linux;
four Linux JIT selector tests and FP8 context/decode plus NVFP4 decode
reference checks passed.
- Changed-file pre-commit and `git diff --check` passed.

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_batch_attention_strides.py
tests/jit/test_batch_attention_generator_runtime.py
tests/attention/test_cake_fmha.py
tests/attention/test_cake_fmha_context_programs.py
tests/attention/test_cake_fmha_decode_programs.py`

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

* **Refactor**
* Attention configuration checks and dispatch now use compile-time
selection. Existing stride and data-type requirements are preserved.
  * No user-facing behavior changes are indicated.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [9e30cc8](https://github.com/flashinfer-ai/flashinfer/commit/9e30cc833d0a7d079d17d2e5f123c332bd14623c)

- **作者**: Zixin Huang
- **时间**: 2026-12-08T23:01:14Z
- **提交信息**: perf(prims_ts): batch prefill releases its PDL dependent without a CTA-wide barrier (+2.0–3.8 % on small causal prefill, B200) (#10575)

**Perf.** B200, `benchmarks/flashinfer_benchmark.py` default timer
(CUPTI, CUDA graph, one call per sample), median of 3 rounds, µs per
call, `+` = less time than `main`. Default `enable_pdl=None` (on).
Prims-TS prefill, B=2, Q=128, KV=1024, 32/8 heads, head dim 128, BF16
output:

| Case | `main` | this PR | before #6605 |
|---|---|---|---|
| `BatchPrefillWithPagedKVCacheWrapper`, FP8, causal, page 16 | 24.16 |
23.65 (+2.1 %) | 23.65 |
| `BatchPrefillWithPagedKVCacheWrapper`, BF16, causal, page 16 | 24.54 |
24.07 (+2.0 %) | 23.74 |
| `BatchPrefillWithRaggedKVCacheWrapper`, FP8, causal | 21.81 | 21.38
(+2.0 %) | 21.38 |
| `BatchPrefillWithRaggedKVCacheWrapper`, BF16, causal | 21.74 | 20.93
(+3.8 %) | 21.31 |
| `BatchPrefillWithPagedKVCacheWrapper`, BF16, non-causal, page 16 |
21.30 | 21.22 (+0.4 %) | 21.15 |

With 20 back-to-back calls in one CUDA graph, this PR is 0.2–2.5 %
faster per call than `enable_pdl=False` (paged FP8 and BF16 causal,
ragged BF16 causal, paged BF16 non-causal).

## Problem
#6605 made PDL the default for the Prims-TS context (prefill) kernel.
Under PDL, every CTA synchronized all 16 of its warps
(`barrier_cta_sync` over `block_warps`) before
`griddepcontrol.launch_dependents`. That barrier costs 0.4–0.8 µs per
call at these sizes, 2–4 % of a small causal prefill. It is not needed
for ordering: a dependent grid's `griddepcontrol.wait` returns only
after this whole grid has completed and its stores are visible.

## Fix
After `tcgen05_dealloc`, one elected thread of the deallocating (MMA)
warp issues `launch_dependents`, as the decode kernel already does.
Every CTA, including one whose request is empty, reaches the
deallocation, so every CTA still releases. The two comments that
described the release point are updated.

The paged BF16 causal case stays 0.33 µs above the pre-#6605 kernel in a
single call; that part comes with the `griddepcontrol.wait` (a build
without the wait matches the old time), and moving the wait to kernel
entry does not change it.

## Tests
| Run | Board | Result |
|---|---|---|
| `tests/attention/test_attention_ts_context.py` | B200 | 439 passed, 6
skipped |
| The five rows above, `main` vs this PR, 3 alternating rounds | B200 |
see the table |

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved the timing of dependent-grid release during attention
processing, coordinating it with completion of shared-memory
deallocation.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude <noreply@anthropic.com>

### [5281d56](https://github.com/flashinfer-ai/flashinfer/commit/5281d56f45eb1a8e4d30c07f1c026b842b15fe31)

- **作者**: Anerudhan Gopal
- **时间**: 2026-12-08T22:51:34Z
- **提交信息**: build: require cuDNN Frontend 1.34.0 or later (#10361)

<!-- .github/pull_request_template.md -->

## 📌 Description

Raise the minimum cuDNN Frontend version to 1.34.0 in the package
requirements, container installer, and backend notes. [Release
notes](https://github.com/NVIDIA/cudnn-frontend/releases/tag/v1.34.0)

## 🔍 Related Issues

Upstream release PR: NVIDIA/cudnn-frontend#3164.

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

Verified that the package requirement accepts 1.34.0 and excludes
1.33.0. The container script passed `bash -n`. All applicable
changed-file pre-commit checks passed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_cudnn_decode.py
tests/attention/test_cudnn_prefill.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: <!-- e.g. SM100 only; SM90 and SM100; any -->
- CUDA Toolkit: <!-- e.g. 12.9+; cu13 only; any -->
- Environment variables: <!-- e.g.
FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1; none -->
- Optional packages that must be installed for the tests to run rather
than skip:
<!-- e.g. nvidia-cudnn-frontend>=1.32.0, cupti-python, mpi4py; none -->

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

Prepared with AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
* Updated the minimum required cuDNN Frontend version to 1.34.0 across
installation requirements and development documentation.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [615ddef](https://github.com/flashinfer-ai/flashinfer/commit/615ddef9e7a3b304a88dd998deaf4122c4ad86ed)

- **作者**: eigen
- **时间**: 2026-12-08T22:47:06Z
- **提交信息**: perf(mla): extend Blackwell BF16 split-KV row bands and route wider sink decode to vhalf (#10526)

The Cake backend for `trtllm_batch_decode_with_kv_cache_mla` on
Blackwell has seven variants:

- BF16 page-32/64 decode
- the BF16 split-KV route with its reducers
- BF16 small-batch decode
- BF16 CLC decode for large batches
- FP8 page-32 decode
- the FP8 page-64 producers and split reducers
- a generic tail for other shapes

This PR changes host routing for the BF16 page-32/64 decode and BF16
split-KV variants only. It changes no kernels and does not change the
`backend="auto"` offer table.

- It extends the BF16 split-KV routing range on SM100a (B200, 148 SMs)
and SM103a (GB300, 152 SMs). Each query-row band uses its own
`max_seq_len` threshold:
  - 1–18 query rows (>= 4 splits): `max_seq_len >= 2049` (unchanged)
  - 19–24 query rows (3 splits): `max_seq_len >= 8192`
- 25–37 query rows on B200 / 25–38 on GB300 (2 splits): `max_seq_len >=
16384`
- BF16 decode with attention sinks can exceed `resident_clusters // 4`
query rows (18 on B200, 19 on GB300) without entering split-KV. This PR
routes that case to `mla_bf16_vhalf` instead of `mla_bf16_vquarter`.

Speedups against Cake on FlashInfer `main` (`67185658`):

- **B200 (sm_100a):** 143 touched shapes measured. Geomean speedup
1.714x (range 1.088x–3.682x). Summed time drops from 38.626 ms to 19.355
ms (2.00x). 0 regressions (> 1.02x).
- **GB300 (sm_103a):** 141 touched shapes measured. Geomean speedup
1.572x (range 0.984x–2.789x). Summed time drops from 30.623 ms to 16.569
ms (1.85x). 0 regressions (> 1.02x).

The other Cake variants of this kernel are BF16 small-batch, BF16 CLC,
FP8 page-32, the FP8 page-64 producers/reducers and the generic tail.
The family ships on `sm_100a` (B200) and `sm_103a` (GB300).

**Measurement setup.**

- B200: NVIDIA B200 (sm_100a, 148 SMs), driver 580.82.07, CUDA 13.5 JIT
(nvcc V13.5.37), torch 2.14.1+cu130.
- GB300: NVIDIA GB300 (sm_103a, 152 SMs), driver 580.167.08, CUDA 13.5
JIT (nvcc V13.5.37), torch 2.14.1+cu130.
- Both: same-node alternating A/B against FlashInfer `main` (`67185658`)
with `backend="cake"`. Times are the CUPTI kernel span over CUDA-graph
replay, with L2 flushed before every iteration (cold L2). Each value is
the median over 6 rounds of 3 reps each.

Column meanings:

- `lengths`: `uniform` = full KV length; `short` = random lengths in
KV/8..KV/4; `+ sinks` = attention sinks passed.
- `fastest non-Cake`: the minimum of explicitly tuned `trtllm-gen` and
`cute-dsl` on the same GPU and rounds.
- `speedup vs main`: `main / this PR`. A value > 1x means this PR is
faster.

**B200 (sm_100a)**

| dtype | page | batch | q | KV len | lengths | main (us) | this PR (us)
| fastest non-Cake (us) | speedup vs main |
| --- | --- | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: |
| BF16 | 32 | 19 | 1 | 8192 | uniform | 82.240 | 50.160 | 49.296 |
1.640x |
| BF16 | 32 | 24 | 1 | 8192 | uniform | 85.696 | 54.688 | 54.608 |
1.567x |
| BF16 | 32 | 24 | 1 | 8192 | short | 26.208 | 23.936 | 24.752 | 1.095x
|
| BF16 | 64 | 24 | 1 | 16384 | uniform + sinks | 301.552 | 97.728 |
97.360 | 3.086x |
| BF16 | 32 | 12 | 2 | 8192 | uniform | 82.736 | 49.328 | 49.873 |
1.677x |
| BF16 | 32 | 12 | 2 | 16384 | uniform | 161.088 | 89.560 | 87.528 |
1.799x |
| BF16 | 32 | 30 | 1 | 16384 | uniform | 185.912 | 132.688 | 127.200 |
1.401x |
| BF16 | 32 | 32 | 1 | 16384 | uniform | 190.904 | 137.392 | 133.856 |
1.389x |
| BF16 | 64 | 37 | 1 | 16384 | uniform + sinks | 355.968 | 142.320 |
141.192 | 2.501x |
| BF16 | 32 | 37 | 1 | 65536 | uniform | 838.080 | 576.681 | 558.864 |
1.453x |
| BF16 | 64 | 18 | 2 | 16384 | uniform + sinks | 327.304 | 130.584 |
126.768 | 2.506x |
| BF16 | 32 | 19 | 1 | 2048 | uniform + sinks | 42.032 | 26.520 | 24.768
| 1.585x |
| BF16 | 64 | 24 | 1 | 4096 | uniform + sinks | 76.129 | 46.400 | 36.192
| 1.641x |
| BF16 | 32 | 47 | 1 | 128 | uniform + sinks | 14.128 | 12.224 | 12.512
| 1.156x |
| BF16 | 64 | 47 | 1 | 16384 | uniform + sinks | 504.448 | 356.273 |
212.664 | 1.416x |
| BF16 | 32 | 64 | 1 | 4096 | short + sinks | 42.976 | 29.544 | 23.471 |
1.455x |
| BF16 | 64 | 128 | 1 | 2048 | uniform + sinks | 165.616 | 104.144 |
74.593 | 1.590x |
| BF16 | 32 | 256 | 1 | 512 | uniform + sinks | 101.504 | 63.520 |
51.568 | 1.598x |
| BF16 | 64 | 511 | 1 | 1024 | uniform + sinks | 357.152 | 215.096 |
148.256 | 1.660x |

**GB300 (sm_103a)**

| dtype | page | batch | q | KV len | lengths | main (us) | this PR (us)
| fastest non-Cake (us) | speedup vs main |
| --- | --- | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: |
| BF16 | 32 | 19 | 1 | 8192 | uniform | 68.000 | 44.144 | 42.400 |
1.540x |
| BF16 | 32 | 24 | 1 | 8192 | uniform | 75.136 | 52.304 | 52.240 |
1.437x |
| BF16 | 32 | 24 | 1 | 8192 | short | 23.296 | 23.008 | 23.312 | 1.013x
|
| BF16 | 64 | 24 | 1 | 16384 | uniform + sinks | 245.776 | 88.592 |
89.472 | 2.774x |
| BF16 | 32 | 12 | 2 | 8192 | uniform | 73.016 | 45.376 | 46.512 |
1.609x |
| BF16 | 32 | 12 | 2 | 16384 | uniform | 139.344 | 76.672 | 78.080 |
1.817x |
| BF16 | 32 | 30 | 1 | 16384 | uniform | 151.728 | 118.624 | 116.160 |
1.279x |
| BF16 | 32 | 32 | 1 | 16384 | uniform | 155.984 | 122.480 | 120.000 |
1.274x |
| BF16 | 64 | 38 | 1 | 16384 | uniform + sinks | 282.336 | 133.040 |
132.432 | 2.122x |
| BF16 | 32 | 38 | 1 | 65536 | uniform | 722.576 | 508.880 | 497.720 |
1.420x |
| BF16 | 64 | 18 | 2 | 16384 | uniform + sinks | 258.952 | 111.000 |
108.960 | 2.333x |
| BF16 | 64 | 24 | 1 | 4096 | uniform + sinks | 64.672 | 39.760 | 34.304
| 1.627x |
| BF16 | 32 | 47 | 1 | 128 | uniform + sinks | 13.088 | 11.328 | 12.176
| 1.155x |
| BF16 | 64 | 47 | 1 | 16384 | uniform + sinks | 392.336 | 297.856 |
185.944 | 1.317x |
| BF16 | 32 | 64 | 1 | 4096 | short + sinks | 35.968 | 25.120 | 22.112 |
1.432x |
| BF16 | 64 | 128 | 1 | 2048 | uniform + sinks | 127.616 | 89.200 |
71.312 | 1.431x |
| BF16 | 32 | 256 | 1 | 512 | uniform + sinks | 88.656 | 58.560 | 49.248
| 1.514x |
| BF16 | 64 | 511 | 1 | 1024 | uniform + sinks | 271.880 | 179.088 |
134.960 | 1.518x |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Improvements**
* Expanded optimized attention coverage for selected Blackwell devices,
supporting longer sequences and more query rows.
* Updated BF16 sink configurations to select split strategies based on
sequence length and workload size, including additional page-size
options.
* Added support for more large-sequence batch configurations in
automatic offer selection.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [09c1b48](https://github.com/flashinfer-ai/flashinfer/commit/09c1b486f927b512acfc27c452d5c3d2ca7fa9a1)

- **作者**: Vincent
- **时间**: 2026-12-08T21:49:48Z
- **提交信息**: fix(prims_ts): give the SM107 MXFP4xMXFP8 FC1 relay warp its group's registers (#10529)

## 📌 Description

**What broke.** On SM107 the flat Prims-TS MoE path for MXFP4 weights
with MXFP8 activations can no longer build 22 of its 247 tactics: none
of the 15 at token tile 64, 9 of 12 at tile 32 and 8 of 12 at tile 16.
Mapping one raises `Warp group ... has tasks with different
num_registers values: 'SyncTask' (56), 'MmaTask0' (48) ...`.
`tests/prims_ts/test_moe_bf16_support.py::test_config_mapper_mxfp4_mxfp8_uses_local_json_config_pair`
fails with `no buildable tactic found for tile_N=64`. The default tactic
(tile 32) still builds, so results are not affected; tuning space is
lost. Blackwell uses a different config file and is not affected.

**Cause.** #9777 made the SM107 config mapper default `sync_regs` to
`load_regs` when a JSON row does not state it. That suits the new NVFP4
rows. In the existing `MxFp4xMxFp8_FC1_2Cta_N16-64_K256-1024` rows the
relay task sits in the MMA warp group, whose tasks use `mma_regs` (48),
while `load_regs` is 40 or 56, so warp-group validation rejects those
rows.

**Fix.** Data only: that row table in `prims_ts_moe_configs_sm107.json`
gets a `sync_regs` column. The tile 32 and 64 rows state `mma_regs`, the
value in effect before #9777; the tile 16 rows state the value already
in effect, so they do not change. Four rows change behaviour. No Python
change; the mapper default and the NVFP4 rows are untouched.

**Not in this PR.** Four tile-16 tactics are still unbuildable for a
second reason from the same change (padding and work-schedule tasks of
one row share a warp group at 64 and 56 registers). Either budget can
move; which one is intended is for the kernel's author.

**Regression.** Against v0.7.6.post1, SM107 only. Single-commit before
and after on an SM107 GPU:

| Tree | Test file | Buildable at tile 16 / 32 / 64 |
|---|---|---|
| v0.7.6.post1 | 73 passed | 12/12, 12/12, 15/15 |
| parent of #9777 | 73 passed | 12/12, 12/12, 15/15 |
| #9777 | 1 failed, 74 passed | 8/12, 9/12, 0/15 |
| v0.7.7rc2 | 1 failed, 74 passed | 8/12, 9/12, 0/15 |
| this change | 75 passed | 8/12, 12/12, 15/15 |

## 🔍 Related Issues

Fixes #10483.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. Changed-file hooks passed; the
full-repository run was not performed.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.). On an SM107 GPU:
`tests/prims_ts/test_moe_bf16_support.py` 75 passed (was 1 failed, 74
passed); `tests/cpu/prims_ts` plus the two config test files 653 passed,
1 skipped, before and after; the reference check of every distinct
FC1/FC2 config at tiles 32 and 64 passes (15 of 15). NVFP4 tactics are
unchanged. The speed of the restored tactics was not measured; Blackwell
was not run (the file is SM107-only).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/prims_ts/test_moe_bf16_support.py
tests/cpu/prims_ts`

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Other**
* Updated tuning configuration entries with register synchronization
settings and corrected padding-register alignment. Configuration values
are otherwise unchanged.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [9c8f364](https://github.com/flashinfer-ai/flashinfer/commit/9c8f3644282cdfd4dee8255141b598af0d7da4f7)

- **作者**: eigen
- **时间**: 2026-12-08T21:35:05Z
- **提交信息**: perf(cake_gdp): probe split dual tables with compact fast gate scans on sm_100a and sm_103a prefill (#10547)

The Cake `chunk_gated_delta_product` prefill (`backend="cake"`) has four
state forms. One uses a dense FP32 state. The other three use state
pools (`state_indices`, with `output_state_indices` write slots) that
hold FP32, BF16 or FP16 state. This PR changes the sm_100a and sm_103a
prefill. It builds on #10472 and should be merged after it.

Before this PR, the grid-level gate probe ran only on whole-sequence
dual tables, and long slow-decay splits scanned gate history one chunk
per lane. This PR enables the grid-level gate probe on split dual tables
with at least 24 slow-gate rows, routes non-probed long splits
(`max_chunks >= 1024`) to the alternate program with a compact 3-tier
warm-up scan and double-buffered window scan, reuses per-stream resident
tensormap workspaces on eager launches, and adds a single-sequence fast
path in the host planner.

The first baseline is the previous Cake (`backend="cake"` at #10472,
88d89997e). Against it, the gains are on `mixh`, `gslow` and `mixa` for
split dual-table and long slow-decay workloads. Over the 147 target
workloads, the geomean speedup with `mixh` is 1.030× on B200 (maximum
1.456× on A_H40_L8192_d15) and 1.040× on GB300 (maximum 1.399× on
A_H20_L16384_d15). With `gslow`, the maximum speedup over the 147 target
workloads is 1.059× on B200 (A_H40_L8192_d1) and 1.062× on GB300
(A_H40_L8192_d1). With `mixa`, the maximum is 1.049× on B200
(A_H20_L32768_d1) and 1.069× on GB300 (A_H10_L32768_d4). Over the 40
additional workloads, the `mixh` maximum is 1.003× on B200
(A_H40_L2048_d32) and 1.005× on GB300 (A_H20_L2048_d1). With `gfi` and
`gmid`, the geomean over the 147 target workloads is 0.996–1.002× on
both GPUs. Over all five gates and all 187 workloads, the minimum ratio
against #10472 is 0.974× on B200 (`gfi`, A_H10_L32768_d8, target) and
0.975× on GB300 (`gmid`, A_H40_L8192_d4, target).

The second baseline is FlashInfer's `backend="cudnn"`, using the faster
of cuDNN 9.24.0 and 9.28.1 for each workload. Over the 147 target
workloads, the geomean speedup against it on B200 and GB300 is:

- `gfi`: 1.952× and 1.880×
- `gmid`: 1.844× and 1.794×
- `gslow`: 1.464× and 1.420×
- `mixh`: 1.448× and 1.422×
- `mixa`: 1.440× and 1.405×

No workload is slower than cuDNN on either GPU across all five gates and
all 187 workloads (0/187 on B200 and 0/187 on GB300, down from 7 and 9
at #10472). Over all five gates and all 187 workloads, the minimum
speedup against cuDNN is 1.014× on B200 (`mixa`, C_H80) and 1.009× on
GB300 (`mixa`, A_H80_L8192_d15). Over the 40 additional workloads, the
geomean against cuDNN is 1.29–1.91×, depending on the gate and GPU.

Cake also ships the gated delta product prefill on sm_90a and the gated
delta product decode on sm_90a, sm_100a, sm_103a and sm_107a; this PR's
changes are on sm_100a and sm_103a.

## Performance

NVIDIA B200 (sm_100a, 148 SMs) and NVIDIA GB300 (sm_103a, 152 SMs),
PyTorch 2.14.1+cu130 (CUDA runtime 13.0), kernels JIT-compiled with the
CUDA 13.4 toolkit, cuDNN 9.24.0 and 9.28.1 with cudnn-frontend 1.34.0,
and nvidia-cutlass-dsl 4.8.1. The settings are dense FP32 state,
`num_householder = 3`, pre-normalized q/k, bf16 q/k/v and output, K =
128 and V = 64. Each run times 320 CUDA-graph replays with warm L2, in
blocks of 8 replays per event pair. Each Cake latency is the median over
6 runs on 4 GPUs. Each cuDNN latency is the median over 3 runs per
version, and the cuDNN column shows the faster version for each
workload. Previous Cake is `backend="cake"` at #10472 (88d89997e).
Speedup = baseline latency / new latency, computed from the latencies in
the same row (> 1 means this PR is faster).

A_H{H}\_L{L}\_d{n} has H heads, n one-token sequences and one long
sequence of L tokens. For L = 65536, the long sequence has 65536 − n
tokens, so the total is 65536. B_H{H} is one 65536-token sequence.
C_H{H} is two sequences of 36864 and 28672 tokens.

Gates are g = exp(−softplus(0.5·x − b)) with x ~ N(0, 1). `gfi` uses b =
2 and `gmid` uses b = 4. `gslow` uses b = 6, which gives gates close to
1 and slow decay. With `mixh`, heads [0, H/2) use `gfi` and heads [H/2,
H) use `gslow`, both from the same x. With `mixa`, even heads use `gfi`
and odd heads use `gslow`. There is one table each for `gfi`, `gslow`,
`mixh` and `mixa`, covering the 147 target workloads. Each table gives
the cuDNN, previous Cake and new Cake latencies in µs for each GPU. It
also gives the speedup against cuDNN and against the previous Cake.
`gmid` and the 40 additional workloads appear only in the summary
numbers above.

### Gate `gfi`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|226.7|112.9|113.0|2.006|0.999|209.7|100.6|100.4|2.089|1.002|

|A_H10_L16384_d1|232.7|113.2|113.2|2.057|1.000|219.5|100.6|100.4|2.186|1.001|

|A_H10_L16384_d15|198.1|107.0|107.3|1.846|0.997|184.8|97.6|97.9|1.887|0.997|

|A_H10_L16384_d4|220.4|113.2|113.3|1.945|0.998|244.2|100.4|100.5|2.430|1.000|

|A_H10_L16384_d8|231.5|107.3|107.6|2.151|0.996|195.5|93.7|94.1|2.078|0.996|

|A_H10_L32768_d0|384.5|193.7|193.3|1.989|1.002|353.5|175.7|175.9|2.009|0.999|

|A_H10_L32768_d1|404.1|193.7|194.0|2.083|0.999|381.6|176.4|176.5|2.163|1.000|

|A_H10_L32768_d15|1097.7|191.2|196.0|5.602|0.976|1031.0|169.4|170.3|6.056|0.995|

|A_H10_L32768_d4|1057.5|188.9|193.9|5.453|0.974|425.6|168.9|170.2|2.501|0.992|

|A_H10_L32768_d8|1057.9|188.9|194.0|5.454|0.974|992.6|168.9|170.0|5.839|0.994|

|A_H10_L65536_d0|725.5|360.1|362.3|2.003|0.994|641.0|311.8|313.2|2.046|0.995|

|A_H10_L65536_d1|768.0|362.1|363.4|2.113|0.996|699.2|311.6|313.5|2.230|0.994|

|A_H10_L65536_d15|1227.5|357.5|361.2|3.398|0.990|1117.0|311.9|313.6|3.562|0.995|

|A_H10_L65536_d4|1196.2|360.4|367.2|3.258|0.982|795.0|311.8|313.4|2.536|0.995|

|A_H10_L65536_d8|1195.4|358.4|362.3|3.300|0.989|1085.6|311.5|313.4|3.464|0.994|
|A_H10_L8192_d0|143.9|68.5|68.4|2.105|1.002|132.8|65.5|65.6|2.025|0.999|
|A_H10_L8192_d1|145.7|68.9|68.6|2.123|1.004|136.7|65.8|65.8|2.077|0.999|

|A_H10_L8192_d15|135.7|63.9|63.7|2.129|1.002|129.4|59.6|59.6|2.170|1.001|
|A_H10_L8192_d4|141.3|69.4|69.6|2.031|0.997|129.5|66.0|65.9|1.965|1.001|
|A_H10_L8192_d8|140.2|63.2|63.0|2.226|1.004|132.4|59.6|59.7|2.217|0.999|
|A_H20_L1024_d1|74.0|33.2|33.3|2.223|0.998|70.0|32.3|32.6|2.147|0.992|
|A_H20_L1024_d16|70.1|41.5|41.5|1.691|1.000|66.4|41.0|41.0|1.618|1.000|
|A_H20_L1024_d32|88.6|51.5|51.7|1.713|0.996|82.8|47.3|47.3|1.749|0.999|
|A_H20_L1024_d4|84.2|34.9|35.0|2.404|0.997|80.2|32.9|32.9|2.438|0.999|

|A_H20_L1024_d64|135.4|82.4|82.7|1.638|0.997|126.8|77.9|77.9|1.628|1.000|

|A_H20_L16384_d0|380.5|192.8|192.7|1.975|1.000|360.5|185.6|185.5|1.943|1.000|

|A_H20_L16384_d1|477.4|187.6|187.6|2.544|1.000|449.0|179.0|183.2|2.450|0.977|

|A_H20_L16384_d15|372.2|187.2|187.8|1.982|0.997|337.9|184.9|188.6|1.792|0.981|

|A_H20_L16384_d4|1200.8|187.1|188.1|6.384|0.995|438.5|179.0|183.0|2.396|0.978|

|A_H20_L16384_d8|362.0|187.3|187.8|1.928|0.997|290.6|179.2|183.1|1.588|0.979|
|A_H20_L2048_d16|84.0|52.9|53.2|1.577|0.993|78.3|49.5|49.4|1.584|1.001|

|A_H20_L2048_d32|105.7|71.0|71.0|1.490|1.000|100.9|66.0|66.1|1.526|0.998|

|A_H20_L32768_d0|720.4|356.3|356.0|2.024|1.001|665.1|330.1|335.1|1.985|0.985|

|A_H20_L32768_d1|926.9|360.2|360.3|2.572|1.000|842.5|329.9|335.7|2.510|0.983|

|A_H20_L32768_d15|1192.9|358.1|358.8|3.325|0.998|1084.8|330.3|335.4|3.234|0.985|

|A_H20_L32768_d4|1159.7|359.8|360.0|3.221|1.000|1046.6|330.0|335.6|3.118|0.983|

|A_H20_L32768_d8|1170.0|356.3|356.9|3.279|0.999|1063.3|329.9|335.4|3.170|0.984|

|A_H20_L65536_d0|1519.2|734.7|727.5|2.088|1.010|1266.6|614.1|622.5|2.035|0.986|

|A_H20_L65536_d1|1998.5|732.6|727.1|2.748|1.007|1629.1|614.2|623.0|2.615|0.986|

|A_H20_L65536_d15|1640.3|751.4|745.0|2.202|1.009|1351.9|614.8|623.0|2.170|0.987|

|A_H20_L65536_d4|1572.9|733.6|724.9|2.170|1.012|1312.2|614.4|623.1|2.106|0.986|

|A_H20_L65536_d8|1598.2|741.2|737.1|2.168|1.006|1330.1|614.1|621.9|2.139|0.987|

|A_H20_L8192_d0|222.9|113.0|113.2|1.969|0.999|210.8|109.1|109.1|1.932|1.000|

|A_H20_L8192_d1|264.6|113.7|113.7|2.328|1.000|249.3|108.6|108.5|2.298|1.001|

|A_H20_L8192_d15|201.2|112.3|112.6|1.787|0.998|183.6|101.3|101.5|1.809|0.998|

|A_H20_L8192_d4|204.9|107.0|107.1|1.913|0.999|242.1|102.1|101.8|2.379|1.004|

|A_H20_L8192_d8|196.5|107.3|107.4|1.830|0.999|160.6|101.6|101.4|1.583|1.001|
|A_H24_L1024_d1|74.4|34.2|34.6|2.148|0.987|71.0|32.9|32.9|2.161|1.000|
|A_H24_L1024_d16|79.7|43.3|43.3|1.843|1.000|74.1|41.0|41.0|1.805|1.000|
|A_H24_L1024_d2|88.3|35.1|35.1|2.518|1.000|82.3|32.9|33.0|2.495|1.000|
|A_H24_L1024_d32|100.4|59.6|59.4|1.690|1.003|94.3|55.5|55.4|1.701|1.002|
|A_H24_L1024_d4|91.9|35.1|35.1|2.620|1.000|86.5|33.1|33.1|2.612|1.000|

|A_H24_L1024_d64|153.6|95.7|96.3|1.596|0.995|143.7|89.1|88.9|1.616|1.002|
|A_H24_L1024_d8|99.1|35.1|35.1|2.825|1.000|93.8|41.0|41.0|2.285|1.000|

|A_H24_L16384_d0|443.8|231.2|230.9|1.922|1.001|409.8|209.6|209.4|1.957|1.001|
|A_H24_L2048_d1|99.1|49.4|49.6|1.997|0.996|92.5|46.6|47.2|1.960|0.987|
|A_H24_L2048_d16|95.4|56.9|57.3|1.663|0.992|89.0|53.5|53.4|1.667|1.001|
|A_H24_L2048_d2|124.2|52.3|52.9|2.349|0.989|115.5|41.3|41.3|2.796|1.000|

|A_H24_L2048_d32|117.0|88.7|89.0|1.314|0.996|108.8|83.6|84.0|1.294|0.995|
|A_H24_L2048_d4|111.4|52.5|53.0|2.101|0.990|103.4|49.5|49.5|2.090|1.000|
|A_H24_L2048_d8|172.0|53.4|53.5|3.216|0.998|160.3|49.7|50.4|3.182|0.987|

|A_H24_L32768_d0|894.5|443.4|442.7|2.021|1.002|766.4|377.4|379.9|2.017|0.993|
|A_H24_L4096_d1|163.8|79.0|78.9|2.076|1.001|153.2|75.6|75.7|2.024|0.999|

|A_H24_L4096_d16|123.1|89.7|90.0|1.368|0.996|115.0|84.8|85.3|1.348|0.994|
|A_H24_L4096_d2|198.9|72.2|72.8|2.731|0.991|184.7|68.8|68.8|2.685|1.001|
|A_H24_L4096_d4|151.2|72.3|72.4|2.089|0.999|139.6|68.5|68.6|2.036|0.999|
|A_H24_L4096_d8|315.8|79.7|81.3|3.885|0.981|293.2|70.0|70.7|4.145|0.989|

|A_H24_L8192_d0|248.3|122.9|123.1|2.018|0.998|234.2|117.2|117.3|1.996|0.999|
|A_H40_L1024_d1|88.6|43.3|43.3|2.047|1.000|84.1|41.3|41.3|2.035|1.000|
|A_H40_L1024_d16|106.0|64.0|63.9|1.659|1.002|98.4|60.2|60.4|1.629|0.996|
|A_H40_L1024_d2|102.7|43.3|43.3|2.373|1.000|94.5|41.3|41.3|2.289|1.000|
|A_H40_L1024_d4|98.8|51.6|51.7|1.911|0.998|92.5|49.5|49.5|1.870|1.000|
|A_H40_L1024_d8|84.5|52.2|52.4|1.614|0.998|78.2|49.5|50.1|1.560|0.988|

|A_H40_L16384_d0|810.3|354.5|352.3|2.300|1.006|729.6|308.5|308.8|2.363|0.999|

|A_H40_L16384_d1|458.1|356.1|356.3|1.286|0.999|399.1|308.8|309.0|1.291|0.999|

|A_H40_L16384_d15|732.4|388.2|389.1|1.883|0.998|625.2|337.2|337.5|1.853|0.999|

|A_H40_L16384_d4|590.1|362.1|365.0|1.617|0.992|450.5|314.2|314.7|1.432|0.999|

|A_H40_L16384_d8|710.4|372.7|373.1|1.904|0.999|599.6|323.5|323.2|1.855|1.001|
|A_H40_L2048_d1|182.3|71.9|71.9|2.534|1.000|169.9|67.9|67.9|2.502|1.000|

|A_H40_L2048_d16|134.4|89.1|89.8|1.497|0.992|121.1|84.8|84.9|1.427|0.999|
|A_H40_L2048_d2|134.4|72.1|72.1|1.865|1.000|125.0|68.0|67.9|1.840|1.002|
|A_H40_L2048_d4|172.5|71.8|71.9|2.398|0.998|170.1|68.1|68.2|2.494|0.999|
|A_H40_L2048_d8|119.9|89.2|89.0|1.348|1.003|113.9|84.6|84.5|1.348|1.001|

|A_H40_L32768_d0|1679.8|721.4|717.1|2.343|1.006|1405.7|599.1|603.8|2.328|0.992|

|A_H40_L32768_d1|1743.5|727.8|722.4|2.413|1.007|1439.3|599.4|604.3|2.382|0.992|

|A_H40_L32768_d15|1815.7|747.0|741.8|2.448|1.007|1513.6|627.8|630.6|2.400|0.996|

|A_H40_L32768_d4|1736.7|723.9|721.3|2.408|1.004|1462.3|604.6|608.0|2.405|0.994|

|A_H40_L32768_d8|1772.4|737.5|727.7|2.436|1.013|1465.9|612.6|616.4|2.378|0.994|

|A_H40_L4096_d1|175.6|116.3|116.3|1.510|1.000|162.3|110.2|110.3|1.471|0.999|

|A_H40_L4096_d16|209.1|123.5|123.8|1.689|0.997|192.0|116.8|116.9|1.642|0.999|

|A_H40_L4096_d2|202.4|116.5|116.5|1.737|1.001|177.5|110.7|110.3|1.609|1.004|

|A_H40_L4096_d4|315.1|116.3|117.0|2.694|0.994|142.4|110.6|110.9|1.284|0.997|

|A_H40_L4096_d8|196.6|116.7|117.0|1.681|0.997|180.6|110.3|110.5|1.634|0.998|

|A_H40_L65536_d0|3395.7|1433.1|1422.8|2.387|1.007|2764.0|1179.4|1189.9|2.323|0.991|

|A_H40_L65536_d1|3477.5|1429.3|1434.0|2.425|0.997|2802.0|1180.2|1191.0|2.353|0.991|

|A_H40_L65536_d15|3530.6|1442.3|1452.8|2.430|0.993|2875.6|1212.4|1219.4|2.358|0.994|

|A_H40_L65536_d4|3461.0|1437.9|1436.0|2.410|1.001|2824.8|1186.0|1197.1|2.360|0.991|

|A_H40_L65536_d8|3485.6|1442.4|1447.4|2.408|0.997|2828.9|1195.7|1206.9|2.344|0.991|

|A_H40_L8192_d0|412.2|208.6|212.0|1.945|0.984|388.3|198.1|201.2|1.930|0.985|

|A_H40_L8192_d1|241.9|208.5|212.0|1.141|0.984|224.0|198.4|201.1|1.114|0.987|

|A_H40_L8192_d15|359.1|214.4|218.7|1.642|0.980|331.6|198.3|201.4|1.646|0.984|

|A_H40_L8192_d4|613.2|208.4|212.4|2.887|0.981|236.0|198.7|201.7|1.170|0.985|

|A_H40_L8192_d8|344.7|208.4|212.1|1.625|0.982|313.0|198.2|201.3|1.554|0.985|
|A_H80_L1024_d1|103.4|82.2|82.2|1.259|1.000|97.0|78.4|78.5|1.236|0.999|

|A_H80_L1024_d16|170.2|111.3|111.9|1.521|0.994|158.2|104.9|104.8|1.510|1.001|
|A_H80_L1024_d2|104.7|83.3|83.5|1.254|0.997|98.0|81.7|82.1|1.194|0.996|
|A_H80_L1024_d4|122.6|83.6|83.7|1.465|0.999|113.5|79.4|79.1|1.435|1.003|
|A_H80_L1024_d8|133.4|83.2|83.8|1.592|0.993|125.3|79.7|79.7|1.572|1.000|

|A_H80_L16384_d0|842.6|716.4|712.0|1.183|1.006|709.1|600.5|600.2|1.181|1.001|

|A_H80_L16384_d1|901.8|719.2|723.2|1.247|0.995|757.2|601.6|601.2|1.259|1.001|

|A_H80_L16384_d15|1396.3|756.2|762.0|1.832|0.992|1153.1|656.1|656.0|1.758|1.000|

|A_H80_L16384_d4|1360.5|711.9|720.0|1.890|0.989|1109.6|613.1|613.1|1.810|1.000|

|A_H80_L16384_d8|1339.4|723.6|722.8|1.853|1.001|1122.8|629.5|629.1|1.785|1.001|

|A_H80_L2048_d1|184.6|154.5|155.1|1.190|0.996|172.4|145.9|146.5|1.177|0.996|

|A_H80_L2048_d16|236.1|154.4|155.1|1.522|0.995|216.2|146.5|146.6|1.475|0.999|

|A_H80_L2048_d2|176.4|156.9|157.3|1.121|0.998|164.3|148.6|148.7|1.105|0.999|

|A_H80_L2048_d4|195.3|154.8|154.9|1.261|0.999|177.4|145.9|145.7|1.217|1.001|

|A_H80_L2048_d8|206.3|154.9|155.1|1.331|0.999|188.6|146.0|146.1|1.291|1.000|

|A_H80_L32768_d0|1629.4|1447.8|1429.3|1.140|1.013|1304.0|1172.2|1174.5|1.110|0.998|

|A_H80_L32768_d1|1762.4|1440.2|1421.7|1.240|1.013|1406.8|1176.9|1178.9|1.193|0.998|

|A_H80_L32768_d15|2769.5|1458.1|1469.5|1.885|0.992|2214.6|1233.1|1237.0|1.790|0.997|

|A_H80_L32768_d4|2728.4|1396.6|1401.2|1.947|0.997|2166.9|1186.2|1189.6|1.822|0.997|

|A_H80_L32768_d8|2737.5|1405.5|1425.3|1.921|0.986|2187.9|1201.4|1206.3|1.814|0.996|

|A_H80_L4096_d0|245.8|220.9|221.7|1.109|0.997|227.9|209.5|210.4|1.083|0.996|

|A_H80_L4096_d1|298.6|222.2|222.8|1.340|0.997|272.9|209.9|209.7|1.301|1.001|

|A_H80_L4096_d16|383.3|247.3|248.3|1.544|0.996|346.2|227.1|227.2|1.524|1.000|

|A_H80_L4096_d2|319.6|221.3|222.5|1.437|0.995|297.4|209.1|209.2|1.422|0.999|

|A_H80_L4096_d4|342.3|221.6|223.1|1.534|0.993|309.7|208.6|210.4|1.472|0.991|

|A_H80_L4096_d8|353.5|220.9|223.0|1.585|0.991|321.5|209.8|208.2|1.544|1.007|

|A_H80_L65536_d0|3186.4|2940.7|2869.3|1.111|1.025|2501.3|2321.3|2331.4|1.073|0.996|

|A_H80_L65536_d1|3366.4|2945.0|2850.9|1.181|1.033|2614.7|2322.0|2332.0|1.121|0.996|

|A_H80_L65536_d15|5392.4|2950.6|2892.5|1.864|1.020|4348.9|2378.6|2395.6|1.815|0.993|

|A_H80_L65536_d4|5379.6|2908.6|2773.0|1.940|1.049|4287.8|2334.6|2346.7|1.827|0.995|

|A_H80_L65536_d8|5361.7|2861.0|2775.8|1.932|1.031|4317.6|2350.8|2366.0|1.825|0.994|

|A_H80_L8192_d0|448.7|355.2|353.8|1.268|1.004|395.3|310.1|310.5|1.273|0.999|

|A_H80_L8192_d1|499.3|354.8|355.3|1.405|0.999|437.5|313.7|313.8|1.394|1.000|

|A_H80_L8192_d15|704.5|417.8|418.6|1.683|0.998|611.0|370.2|370.2|1.650|1.000|

|A_H80_L8192_d4|665.7|371.9|372.0|1.790|1.000|576.3|323.3|323.0|1.784|1.001|

|A_H80_L8192_d8|676.9|383.6|384.0|1.763|0.999|589.4|339.3|339.2|1.738|1.001|
|B_H10|763.1|378.6|381.5|2.000|0.992|641.4|311.6|313.2|2.048|0.995|
|B_H20|1540.2|747.8|739.5|2.083|1.011|1266.5|614.1|622.7|2.034|0.986|

|B_H40|3407.4|1445.0|1442.7|2.362|1.002|2764.2|1179.3|1190.1|2.323|0.991|

|B_H80|3209.0|2949.6|2890.8|1.110|1.020|2502.2|2322.5|2331.1|1.073|0.996|
|C_H10|777.5|368.7|364.8|2.131|1.011|671.0|315.2|316.3|2.121|0.996|
|C_H20|1805.1|700.4|696.8|2.591|1.005|1545.0|608.3|611.0|2.529|0.996|

|C_H40|1671.6|1459.8|1444.4|1.157|1.011|1347.1|1165.4|1164.7|1.157|1.001|

|C_H80|3252.3|2893.6|2871.2|1.133|1.008|2611.5|2295.0|2309.1|1.131|0.994|

### Gate `gslow`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|227.3|217.2|217.1|1.047|1.000|209.7|199.7|199.9|1.049|0.999|

|A_H10_L16384_d1|233.5|217.1|216.8|1.077|1.001|219.6|201.1|201.4|1.090|0.999|

|A_H10_L16384_d15|1202.7|380.5|380.6|3.160|1.000|1121.1|354.6|354.6|3.161|1.000|

|A_H10_L16384_d4|1202.0|224.8|225.0|5.342|0.999|244.2|218.0|217.7|1.122|1.001|

|A_H10_L16384_d8|1211.4|378.5|378.4|3.202|1.000|1130.1|352.5|352.5|3.206|1.000|

|A_H10_L32768_d0|387.5|377.5|377.6|1.026|1.000|354.0|348.9|348.9|1.015|1.000|

|A_H10_L32768_d1|407.0|391.0|391.4|1.040|0.999|381.7|353.0|353.3|1.080|0.999|

|A_H10_L32768_d15|1100.0|469.2|450.7|2.440|1.041|1031.2|435.6|411.9|2.503|1.057|

|A_H10_L32768_d4|1062.8|463.1|442.9|2.399|1.046|426.1|435.0|412.4|1.033|1.055|

|A_H10_L32768_d8|1063.4|461.4|440.9|2.412|1.046|992.8|435.2|411.6|2.412|1.057|

|A_H10_L65536_d0|729.7|656.9|634.9|1.149|1.035|641.7|586.0|555.0|1.156|1.056|

|A_H10_L65536_d1|769.2|657.1|634.7|1.212|1.035|699.3|585.9|556.7|1.256|1.052|

|A_H10_L65536_d15|1231.0|650.3|626.7|1.964|1.038|1117.3|587.4|557.1|2.006|1.054|

|A_H10_L65536_d4|1187.2|647.3|626.3|1.896|1.034|795.2|584.7|556.3|1.429|1.051|

|A_H10_L65536_d8|1187.7|649.7|621.2|1.912|1.046|1085.8|586.0|555.5|1.955|1.055|

|A_H10_L8192_d0|143.9|139.1|139.1|1.034|1.000|132.7|123.4|123.2|1.077|1.002|

|A_H10_L8192_d1|145.9|138.1|138.6|1.053|0.997|136.5|123.3|123.2|1.108|1.001|

|A_H10_L8192_d15|611.9|325.1|324.6|1.885|1.001|571.5|314.6|314.3|1.818|1.001|

|A_H10_L8192_d4|624.3|141.4|141.2|4.422|1.002|582.4|131.0|130.6|4.460|1.003|

|A_H10_L8192_d8|623.9|329.2|329.1|1.896|1.000|582.9|314.0|314.3|1.855|0.999|
|A_H20_L1024_d1|106.8|80.1|80.1|1.332|1.000|100.6|76.1|76.1|1.321|1.000|
|A_H20_L1024_d16|106.0|86.7|86.7|1.223|1.000|98.5|76.1|76.1|1.294|1.000|

|A_H20_L1024_d32|119.6|80.3|80.3|1.490|1.000|106.8|88.7|89.3|1.196|0.993|
|A_H20_L1024_d4|117.8|80.1|80.1|1.470|1.000|110.9|76.1|76.1|1.457|1.000|

|A_H20_L1024_d64|148.7|82.4|82.4|1.804|1.000|128.7|77.8|77.8|1.653|1.000|

|A_H20_L16384_d0|382.1|362.0|361.5|1.057|1.001|360.7|350.4|350.4|1.029|1.000|

|A_H20_L16384_d1|477.9|467.1|467.1|1.023|1.000|449.0|423.4|402.4|1.116|1.052|

|A_H20_L16384_d15|623.6|470.8|471.2|1.324|0.999|580.1|430.7|412.6|1.406|1.044|

|A_H20_L16384_d4|1201.0|467.6|467.7|2.568|1.000|1119.4|423.2|402.3|2.783|1.052|

|A_H20_L16384_d8|1199.2|468.4|468.0|2.562|1.001|1107.3|429.4|409.6|2.703|1.048|

|A_H20_L2048_d16|178.4|152.4|152.1|1.173|1.002|163.9|143.5|143.5|1.142|1.000|

|A_H20_L2048_d32|194.0|154.8|154.6|1.256|1.001|174.8|145.9|145.6|1.201|1.002|

|A_H20_L32768_d0|710.1|643.9|618.3|1.149|1.041|665.2|587.0|569.3|1.168|1.031|

|A_H20_L32768_d1|911.8|641.4|615.6|1.481|1.042|843.0|587.3|569.9|1.479|1.030|

|A_H20_L32768_d15|1175.4|640.8|610.9|1.924|1.049|1085.0|587.9|571.7|1.898|1.028|

|A_H20_L32768_d4|1127.2|640.6|612.5|1.840|1.046|1046.5|587.7|570.8|1.833|1.030|

|A_H20_L32768_d8|1143.5|644.4|612.5|1.867|1.052|1063.2|586.6|569.4|1.867|1.030|

|A_H20_L65536_d0|1514.8|1046.4|1021.5|1.483|1.024|1266.8|897.9|884.8|1.432|1.015|

|A_H20_L65536_d1|1976.3|1037.0|1005.7|1.965|1.031|1629.5|898.0|885.4|1.840|1.014|

|A_H20_L65536_d15|1621.8|1064.4|1037.1|1.564|1.026|1352.5|897.4|888.1|1.523|1.010|

|A_H20_L65536_d4|1558.9|1043.9|1017.3|1.532|1.026|1312.5|897.7|886.0|1.481|1.013|

|A_H20_L65536_d8|1596.8|1053.6|1027.3|1.554|1.026|1330.4|899.4|885.9|1.502|1.015|

|A_H20_L8192_d0|223.5|205.1|204.9|1.091|1.001|211.0|197.5|197.5|1.068|1.000|

|A_H20_L8192_d1|264.4|206.6|206.5|1.280|1.000|249.3|197.6|197.8|1.260|0.999|

|A_H20_L8192_d15|582.0|377.3|377.6|1.541|0.999|533.4|358.3|358.3|1.489|1.000|

|A_H20_L8192_d4|574.0|374.8|374.3|1.533|1.001|577.5|357.3|357.1|1.617|1.001|

|A_H20_L8192_d8|609.8|379.0|378.6|1.611|1.001|563.3|359.4|359.8|1.566|0.999|
|A_H24_L1024_d1|106.8|80.1|80.1|1.332|1.000|100.6|76.1|76.1|1.321|1.000|

|A_H24_L1024_d16|106.8|80.9|81.0|1.318|0.999|100.7|76.1|76.1|1.323|1.000|
|A_H24_L1024_d2|112.4|80.1|80.1|1.403|1.000|105.3|76.1|76.1|1.383|1.000|

|A_H24_L1024_d32|121.1|94.7|94.6|1.280|1.001|115.2|88.4|88.3|1.304|1.001|
|A_H24_L1024_d4|119.0|80.3|80.3|1.483|1.000|112.1|76.1|76.1|1.473|1.000|

|A_H24_L1024_d64|150.8|96.0|96.0|1.571|1.000|145.5|89.0|89.1|1.634|0.999|
|A_H24_L1024_d8|99.6|80.3|80.3|1.241|1.000|94.0|76.1|76.1|1.235|1.000|

|A_H24_L16384_d0|480.0|456.1|455.3|1.054|1.002|410.1|393.6|393.2|1.043|1.001|
|A_H24_L2048_d1|178.7|86.8|86.7|2.062|1.001|166.7|84.0|83.9|1.987|1.002|

|A_H24_L2048_d16|180.5|159.9|160.4|1.125|0.996|168.4|150.6|151.0|1.115|0.997|

|A_H24_L2048_d2|184.8|151.2|151.6|1.220|0.998|172.1|145.4|145.2|1.186|1.001|

|A_H24_L2048_d32|196.1|155.1|154.6|1.268|1.003|184.9|145.7|146.8|1.259|0.993|

|A_H24_L2048_d4|191.5|151.8|151.4|1.265|1.003|178.5|143.5|143.5|1.244|1.000|

|A_H24_L2048_d8|172.3|152.0|151.9|1.134|1.001|160.3|143.7|143.3|1.119|1.003|

|A_H24_L32768_d0|848.4|728.8|707.2|1.200|1.031|766.7|651.7|627.8|1.221|1.038|

|A_H24_L4096_d1|163.3|134.3|134.5|1.214|0.998|153.4|130.4|130.6|1.175|0.998|

|A_H24_L4096_d16|328.1|302.8|301.0|1.090|1.006|305.1|286.9|283.5|1.076|1.012|

|A_H24_L4096_d2|333.1|305.4|304.7|1.093|1.002|309.1|287.2|287.7|1.074|0.998|

|A_H24_L4096_d4|339.6|306.3|306.7|1.107|0.999|315.5|287.6|291.0|1.084|0.988|

|A_H24_L4096_d8|316.0|292.4|293.5|1.077|0.996|293.3|276.9|277.9|1.056|0.997|

|A_H24_L8192_d0|257.5|242.5|242.2|1.063|1.001|234.4|218.6|218.3|1.073|1.001|
|A_H40_L1024_d1|109.6|81.3|81.3|1.347|0.999|102.7|77.6|77.6|1.324|1.001|

|A_H40_L1024_d16|120.2|96.5|96.5|1.245|1.000|114.3|91.4|92.1|1.241|0.993|
|A_H40_L1024_d2|113.4|80.9|80.8|1.403|1.001|106.7|77.8|77.5|1.377|1.004|
|A_H40_L1024_d4|99.8|80.1|80.1|1.246|1.000|92.6|76.1|76.1|1.217|1.000|
|A_H40_L1024_d8|107.3|81.4|80.8|1.328|1.008|100.1|76.7|76.9|1.301|0.996|

|A_H40_L16384_d0|788.0|623.1|624.2|1.262|0.998|729.7|563.0|562.7|1.297|1.001|

|A_H40_L16384_d1|1251.5|622.6|622.8|2.009|1.000|1113.4|562.9|562.9|1.978|1.000|

|A_H40_L16384_d15|968.5|650.2|648.4|1.494|1.003|855.1|587.1|587.1|1.457|1.000|

|A_H40_L16384_d4|1239.9|626.2|625.8|1.981|1.001|1129.6|571.0|571.0|1.978|1.000|

|A_H40_L16384_d8|932.7|629.8|630.2|1.480|0.999|831.6|577.9|578.0|1.439|1.000|

|A_H40_L2048_d1|180.0|157.3|156.9|1.147|1.002|167.4|146.4|146.8|1.140|0.997|

|A_H40_L2048_d16|192.8|157.7|157.8|1.222|1.000|180.3|148.6|148.8|1.211|0.999|

|A_H40_L2048_d2|188.7|157.6|157.7|1.196|1.000|176.1|147.9|148.5|1.186|0.996|

|A_H40_L2048_d4|173.3|157.6|157.8|1.098|0.999|167.4|149.6|149.2|1.122|1.002|

|A_H40_L2048_d8|180.7|157.2|156.9|1.152|1.002|168.3|148.7|148.8|1.131|0.999|

|A_H40_L32768_d0|1664.5|1019.3|997.8|1.668|1.022|1405.8|854.2|840.7|1.672|1.016|

|A_H40_L32768_d1|1714.1|1022.8|996.7|1.720|1.026|1439.3|856.0|841.2|1.711|1.018|

|A_H40_L32768_d15|1796.8|1043.7|1017.7|1.766|1.026|1513.8|876.8|865.4|1.749|1.013|

|A_H40_L32768_d4|1720.9|1023.4|997.0|1.726|1.026|1462.8|857.0|845.5|1.730|1.014|

|A_H40_L32768_d8|1738.6|1032.7|1008.9|1.723|1.024|1466.2|865.1|851.3|1.722|1.016|

|A_H40_L4096_d1|326.8|306.3|307.6|1.063|0.996|303.3|289.0|289.9|1.046|0.997|

|A_H40_L4096_d16|339.8|321.2|320.7|1.059|1.001|314.6|295.9|295.2|1.066|1.002|

|A_H40_L4096_d2|336.1|307.4|307.4|1.093|1.000|311.7|290.2|289.4|1.077|1.003|

|A_H40_L4096_d4|315.9|306.9|307.3|1.028|0.999|303.4|290.6|289.4|1.049|1.004|

|A_H40_L4096_d8|328.3|307.7|308.3|1.065|0.998|304.6|289.0|290.0|1.050|0.996|

|A_H40_L65536_d0|3386.1|1742.5|1715.0|1.974|1.016|2764.0|1435.7|1423.1|1.942|1.009|

|A_H40_L65536_d1|3440.3|1745.4|1700.8|2.023|1.026|2801.7|1437.4|1423.4|1.968|1.010|

|A_H40_L65536_d15|3519.2|1775.4|1738.9|2.024|1.021|2875.7|1464.8|1451.0|1.982|1.010|

|A_H40_L65536_d4|3423.7|1753.6|1706.7|2.006|1.027|2824.8|1444.6|1431.7|1.973|1.009|

|A_H40_L65536_d8|3472.3|1750.1|1715.2|2.024|1.020|2828.9|1450.2|1437.1|1.969|1.009|

|A_H40_L8192_d0|412.7|417.3|394.5|1.046|1.058|388.4|393.8|371.1|1.047|1.061|

|A_H40_L8192_d1|613.6|418.1|394.8|1.554|1.059|568.5|394.9|371.7|1.530|1.062|

|A_H40_L8192_d15|595.9|437.7|417.7|1.427|1.048|555.5|402.6|387.5|1.433|1.039|

|A_H40_L8192_d4|613.1|426.4|403.6|1.519|1.057|568.6|403.7|381.8|1.489|1.057|

|A_H40_L8192_d8|591.0|426.0|405.6|1.457|1.050|544.3|404.0|382.0|1.425|1.058|
|A_H80_L1024_d1|103.4|82.3|82.2|1.258|1.001|97.0|78.4|78.5|1.236|0.999|

|A_H80_L1024_d16|158.0|111.7|111.5|1.417|1.002|146.0|104.9|104.5|1.397|1.003|
|A_H80_L1024_d2|104.7|83.7|83.5|1.255|1.003|98.1|81.7|81.7|1.200|1.000|
|A_H80_L1024_d4|114.2|83.6|83.6|1.365|0.999|106.4|79.2|79.2|1.344|1.000|
|A_H80_L1024_d8|129.0|83.6|83.4|1.547|1.002|121.2|79.7|80.0|1.515|0.997|

|A_H80_L16384_d0|1284.8|955.4|955.0|1.345|1.000|1114.5|853.8|854.4|1.304|0.999|

|A_H80_L16384_d1|1317.8|962.6|956.4|1.378|1.006|1135.4|850.4|850.3|1.335|1.000|

|A_H80_L16384_d15|1600.0|1021.0|1013.0|1.580|1.008|1366.7|898.8|898.5|1.521|1.000|

|A_H80_L16384_d4|1570.0|971.2|968.3|1.622|1.003|1329.2|861.5|862.2|1.542|0.999|

|A_H80_L16384_d8|1589.7|983.7|983.2|1.617|1.001|1344.2|874.8|874.4|1.537|1.000|

|A_H80_L2048_d1|181.8|155.5|155.3|1.170|1.001|170.2|146.1|147.2|1.157|0.993|

|A_H80_L2048_d16|232.3|154.5|154.2|1.506|1.002|211.9|147.1|146.7|1.445|1.003|

|A_H80_L2048_d2|176.4|157.1|157.3|1.121|0.999|164.3|148.6|148.5|1.106|1.001|

|A_H80_L2048_d4|186.1|154.9|154.6|1.204|1.002|172.2|145.8|145.8|1.182|1.000|

|A_H80_L2048_d8|200.7|155.1|154.2|1.301|1.006|185.5|145.9|145.9|1.271|1.000|

|A_H80_L32768_d0|2679.0|1657.5|1622.4|1.651|1.022|2198.5|1417.5|1409.0|1.560|1.006|

|A_H80_L32768_d1|2701.2|1650.6|1613.0|1.675|1.023|2220.0|1422.8|1416.3|1.567|1.005|

|A_H80_L32768_d15|2992.5|1712.2|1674.8|1.787|1.022|2428.2|1472.9|1465.3|1.657|1.005|

|A_H80_L32768_d4|2989.3|1665.0|1629.2|1.835|1.022|2397.4|1429.4|1422.1|1.686|1.005|

|A_H80_L32768_d8|2981.5|1679.0|1647.6|1.810|1.019|2407.1|1445.1|1436.9|1.675|1.006|

|A_H80_L4096_d0|322.0|301.1|300.6|1.071|1.002|300.1|282.7|282.5|1.062|1.001|

|A_H80_L4096_d1|344.3|300.9|300.8|1.145|1.000|320.7|282.7|283.8|1.130|0.996|

|A_H80_L4096_d16|379.8|328.4|328.7|1.155|0.999|347.5|304.1|304.2|1.142|1.000|

|A_H80_L4096_d2|319.7|299.6|300.7|1.063|0.996|297.4|282.4|283.1|1.050|0.997|

|A_H80_L4096_d4|334.0|300.9|301.2|1.109|0.999|310.5|282.9|283.4|1.096|0.998|

|A_H80_L4096_d8|350.5|300.8|301.1|1.164|0.999|321.2|283.2|283.6|1.133|0.998|

|A_H80_L65536_d0|5353.6|3190.8|3138.2|1.706|1.017|4366.9|2565.9|2560.2|1.706|1.002|

|A_H80_L65536_d1|5321.5|3187.2|3137.9|1.696|1.016|4389.3|2567.8|2561.0|1.714|1.003|

|A_H80_L65536_d15|5614.6|3210.8|3197.4|1.756|1.004|4560.6|2619.3|2612.7|1.746|1.003|

|A_H80_L65536_d4|5598.5|3160.1|3138.8|1.784|1.007|4515.4|2577.7|2572.5|1.755|1.002|

|A_H80_L65536_d8|5616.1|3164.2|3160.8|1.777|1.001|4538.4|2594.1|2584.6|1.756|1.004|

|A_H80_L8192_d0|614.3|592.9|593.2|1.035|0.999|571.7|553.5|553.7|1.033|1.000|

|A_H80_L8192_d1|636.6|592.6|592.8|1.074|1.000|592.6|554.9|554.7|1.068|1.000|

|A_H80_L8192_d15|910.1|646.2|646.4|1.408|1.000|826.3|601.9|601.8|1.373|1.000|

|A_H80_L8192_d4|881.0|604.3|603.9|1.459|1.001|798.2|565.6|565.6|1.411|1.000|

|A_H80_L8192_d8|889.9|618.7|618.8|1.438|1.000|811.0|575.5|575.9|1.408|0.999|
|B_H10|747.1|675.5|651.4|1.147|1.037|642.0|586.5|555.3|1.156|1.056|
|B_H20|1511.4|1052.6|1028.9|1.469|1.023|1266.6|898.0|885.1|1.431|1.015|

|B_H40|3390.5|1752.4|1714.6|1.977|1.022|2764.0|1436.1|1422.8|1.943|1.009|

|B_H80|5349.0|3173.0|3133.8|1.707|1.013|4366.8|2565.7|2559.0|1.706|1.003|
|C_H10|765.1|659.6|635.3|1.204|1.038|670.9|573.0|552.9|1.214|1.036|
|C_H20|1782.3|983.8|959.3|1.858|1.025|1545.3|866.2|849.5|1.819|1.020|

|C_H40|3016.7|1664.1|1615.9|1.867|1.030|2471.5|1410.6|1402.0|1.763|1.006|

|C_H80|4664.8|3162.7|3125.8|1.492|1.012|3761.6|2544.6|2538.2|1.482|1.002|

### Gate `mixh`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|227.8|218.2|217.9|1.046|1.001|209.9|199.6|200.1|1.049|0.997|

|A_H10_L16384_d1|233.4|217.2|217.3|1.074|0.999|219.7|201.3|201.4|1.091|1.000|

|A_H10_L16384_d15|1212.9|377.8|378.1|3.208|0.999|1153.6|357.3|357.5|3.227|1.000|

|A_H10_L16384_d4|1207.9|225.4|225.9|5.348|0.998|244.4|216.9|216.8|1.127|1.000|

|A_H10_L16384_d8|1217.6|377.6|377.5|3.226|1.000|1164.1|356.8|356.7|3.264|1.000|

|A_H10_L32768_d0|386.4|376.3|376.4|1.026|1.000|354.3|348.9|348.8|1.016|1.000|

|A_H10_L32768_d1|405.6|388.5|388.9|1.043|0.999|381.9|352.9|352.7|1.083|1.000|

|A_H10_L32768_d15|1097.1|625.5|454.3|2.415|1.377|1032.5|434.5|414.3|2.492|1.049|

|A_H10_L32768_d4|1056.3|538.2|446.8|2.364|1.205|426.3|442.9|415.3|1.027|1.066|

|A_H10_L32768_d8|1056.8|536.6|446.6|2.366|1.202|993.6|438.2|415.2|2.393|1.055|

|A_H10_L65536_d0|709.8|792.7|616.6|1.151|1.286|642.1|588.9|561.1|1.144|1.050|

|A_H10_L65536_d1|742.9|791.1|618.5|1.201|1.279|700.1|588.4|560.9|1.248|1.049|

|A_H10_L65536_d15|1191.9|792.4|616.0|1.935|1.286|1118.8|589.8|561.0|1.994|1.051|

|A_H10_L65536_d4|1146.0|792.9|617.6|1.856|1.284|795.5|588.0|560.9|1.418|1.048|

|A_H10_L65536_d8|1157.1|794.4|619.7|1.867|1.282|1087.3|588.6|561.3|1.937|1.049|

|A_H10_L8192_d0|144.5|139.2|139.3|1.038|1.000|133.5|123.3|123.2|1.083|1.001|

|A_H10_L8192_d1|146.2|139.0|138.8|1.053|1.002|137.4|123.2|123.2|1.116|1.000|

|A_H10_L8192_d15|617.0|323.9|323.9|1.905|1.000|586.1|310.4|310.4|1.888|1.000|

|A_H10_L8192_d4|631.5|141.7|141.8|4.452|0.999|601.8|130.8|130.8|4.600|1.000|

|A_H10_L8192_d8|629.4|327.9|328.1|1.918|0.999|598.7|313.6|313.6|1.909|1.000|
|A_H20_L1024_d1|113.4|80.1|80.0|1.418|1.001|108.4|75.9|75.9|1.429|1.000|

|A_H20_L1024_d16|111.1|86.3|86.3|1.288|1.000|106.2|76.0|76.0|1.398|1.000|

|A_H20_L1024_d32|122.4|80.0|80.1|1.527|0.998|115.3|88.4|88.4|1.305|1.000|
|A_H20_L1024_d4|128.5|80.1|80.1|1.604|1.000|124.4|76.0|75.9|1.639|1.001|

|A_H20_L1024_d64|151.8|82.7|82.6|1.839|1.001|141.5|78.0|77.9|1.816|1.001|

|A_H20_L16384_d0|381.6|360.8|361.2|1.056|0.999|360.6|349.7|349.9|1.030|0.999|

|A_H20_L16384_d1|477.9|465.8|466.4|1.025|0.999|449.5|491.2|401.1|1.121|1.224|

|A_H20_L16384_d15|619.3|470.6|470.0|1.317|1.001|576.2|579.7|414.5|1.390|1.399|

|A_H20_L16384_d4|1200.0|464.9|465.6|2.577|0.998|1157.6|491.5|401.4|2.884|1.225|

|A_H20_L16384_d8|1208.6|467.5|466.8|2.589|1.001|1148.6|502.6|410.8|2.796|1.223|

|A_H20_L2048_d16|184.6|150.2|150.0|1.230|1.001|175.2|141.7|141.6|1.237|1.000|

|A_H20_L2048_d32|197.4|153.6|153.2|1.288|1.002|187.2|143.7|143.7|1.303|1.000|

|A_H20_L32768_d0|703.9|636.0|612.2|1.150|1.039|664.9|734.3|570.5|1.166|1.287|

|A_H20_L32768_d1|896.9|636.4|613.1|1.463|1.038|843.0|734.6|571.3|1.476|1.286|

|A_H20_L32768_d15|1157.0|637.5|611.3|1.893|1.043|1085.1|735.5|576.5|1.882|1.276|

|A_H20_L32768_d4|1116.8|639.4|614.8|1.817|1.040|1047.7|736.0|571.6|1.833|1.288|

|A_H20_L32768_d8|1133.4|637.2|610.4|1.857|1.044|1063.9|733.5|570.2|1.866|1.286|

|A_H20_L65536_d0|1416.6|995.1|968.6|1.463|1.027|1266.9|1183.6|886.0|1.430|1.336|

|A_H20_L65536_d1|1845.3|994.1|963.1|1.916|1.032|1629.9|1180.7|885.5|1.841|1.333|

|A_H20_L65536_d15|1520.3|1006.8|982.7|1.547|1.024|1352.2|1183.5|886.1|1.526|1.336|

|A_H20_L65536_d4|1452.8|990.3|971.4|1.496|1.019|1312.7|1183.3|885.3|1.483|1.337|

|A_H20_L65536_d8|1497.7|1001.1|979.7|1.529|1.022|1330.6|1186.9|887.8|1.499|1.337|

|A_H20_L8192_d0|224.5|205.1|205.3|1.093|0.999|211.4|196.9|196.8|1.074|1.001|

|A_H20_L8192_d1|264.9|207.1|207.4|1.277|0.998|250.0|197.0|197.1|1.269|1.000|

|A_H20_L8192_d15|583.9|381.0|381.4|1.531|0.999|535.5|364.2|364.4|1.470|0.999|

|A_H20_L8192_d4|577.3|377.6|378.0|1.527|0.999|598.0|363.2|363.2|1.646|1.000|

|A_H20_L8192_d8|615.9|379.2|378.9|1.626|1.001|585.6|367.9|368.1|1.591|0.999|
|A_H24_L1024_d1|114.9|80.1|80.1|1.435|1.000|110.2|76.0|76.0|1.450|1.000|

|A_H24_L1024_d16|112.1|80.1|80.1|1.399|1.000|104.8|76.1|76.1|1.377|1.000|
|A_H24_L1024_d2|117.5|80.1|80.1|1.466|1.000|113.0|76.1|76.1|1.484|1.000|

|A_H24_L1024_d32|128.0|93.6|93.6|1.368|1.000|119.4|87.6|87.9|1.358|0.996|
|A_H24_L1024_d4|129.3|80.1|80.1|1.613|1.000|123.2|76.1|76.1|1.619|1.000|

|A_H24_L1024_d64|160.0|96.4|96.3|1.662|1.002|148.5|88.6|88.2|1.685|1.005|
|A_H24_L1024_d8|100.1|80.1|80.1|1.249|1.000|94.5|76.1|76.1|1.242|1.000|

|A_H24_L16384_d0|439.7|419.0|419.5|1.048|0.999|410.2|392.8|392.8|1.044|1.000|
|A_H24_L2048_d1|186.6|87.0|87.2|2.141|0.999|177.6|83.2|83.1|2.137|1.002|

|A_H24_L2048_d16|186.5|158.7|158.8|1.175|1.000|174.5|149.8|149.7|1.166|1.001|

|A_H24_L2048_d2|189.6|149.9|150.0|1.264|1.000|180.6|143.7|143.7|1.257|1.000|

|A_H24_L2048_d32|200.6|153.9|153.9|1.303|1.000|186.2|144.2|144.8|1.286|0.996|

|A_H24_L2048_d4|201.2|150.3|150.1|1.340|1.001|190.8|141.7|141.6|1.347|1.000|

|A_H24_L2048_d8|172.3|151.6|151.0|1.141|1.003|163.2|141.8|141.9|1.150|0.999|

|A_H24_L32768_d0|814.7|689.2|670.5|1.215|1.028|766.7|650.9|629.1|1.219|1.035|

|A_H24_L4096_d1|164.4|134.9|135.2|1.216|0.998|153.9|129.9|130.0|1.184|0.999|

|A_H24_L4096_d16|331.2|300.1|300.1|1.104|1.000|311.9|281.7|281.7|1.107|1.000|

|A_H24_L4096_d2|335.5|304.5|304.8|1.101|0.999|318.2|285.7|285.4|1.115|1.001|

|A_H24_L4096_d4|348.7|304.6|304.6|1.145|1.000|329.9|285.8|286.3|1.152|0.998|

|A_H24_L4096_d8|315.8|293.0|294.4|1.073|0.995|299.3|276.5|279.0|1.073|0.991|

|A_H24_L8192_d0|249.1|234.8|234.6|1.062|1.001|235.0|218.0|218.2|1.077|0.999|
|A_H40_L1024_d1|121.1|81.0|81.1|1.492|0.998|115.0|77.6|77.1|1.491|1.006|

|A_H40_L1024_d16|124.8|96.0|96.1|1.298|0.999|115.3|90.5|90.8|1.269|0.997|
|A_H40_L1024_d2|129.3|81.5|81.5|1.586|1.000|119.3|77.2|77.0|1.550|1.003|
|A_H40_L1024_d4|100.1|80.3|80.4|1.245|0.999|94.5|76.0|76.1|1.242|0.999|
|A_H40_L1024_d8|112.8|81.2|81.3|1.388|0.999|104.8|76.4|76.2|1.374|1.002|

|A_H40_L16384_d0|774.5|610.2|610.4|1.269|1.000|729.9|561.2|560.9|1.301|1.000|

|A_H40_L16384_d1|1232.9|611.1|610.9|2.018|1.000|1158.7|562.5|562.8|2.059|0.999|

|A_H40_L16384_d15|697.0|636.6|635.6|1.097|1.002|634.0|586.5|586.4|1.081|1.000|

|A_H40_L16384_d4|1220.5|617.7|617.5|1.976|1.000|1161.8|571.6|571.6|2.033|1.000|

|A_H40_L16384_d8|670.4|620.8|622.0|1.078|0.998|609.1|577.5|577.6|1.055|1.000|

|A_H40_L2048_d1|182.8|156.2|156.7|1.167|0.997|173.4|147.3|147.3|1.177|1.000|

|A_H40_L2048_d16|196.9|156.4|156.9|1.255|0.997|184.4|147.1|147.2|1.253|0.999|

|A_H40_L2048_d2|205.1|156.5|156.4|1.312|1.001|192.6|147.0|147.0|1.310|1.000|

|A_H40_L2048_d4|173.1|157.1|156.6|1.105|1.003|172.6|147.4|147.3|1.172|1.001|

|A_H40_L2048_d8|187.1|155.9|155.9|1.200|1.000|175.4|146.5|146.8|1.195|0.998|

|A_H40_L32768_d0|1569.7|987.7|960.2|1.635|1.029|1406.3|862.0|839.3|1.675|1.027|

|A_H40_L32768_d1|1618.9|988.9|960.7|1.685|1.029|1440.6|859.1|839.5|1.716|1.023|

|A_H40_L32768_d15|1707.4|1009.9|982.6|1.738|1.028|1515.5|873.4|857.5|1.767|1.019|

|A_H40_L32768_d4|1629.7|991.7|962.6|1.693|1.030|1464.5|854.3|838.4|1.747|1.019|

|A_H40_L32768_d8|1643.5|995.0|966.5|1.701|1.030|1467.6|862.3|847.1|1.733|1.018|

|A_H40_L4096_d1|335.5|306.8|307.8|1.090|0.997|317.4|287.0|287.7|1.103|0.998|

|A_H40_L4096_d16|343.6|321.1|321.9|1.068|0.998|321.7|295.4|293.9|1.095|1.005|

|A_H40_L4096_d2|360.8|307.4|306.6|1.177|1.002|335.4|288.8|288.2|1.164|1.002|

|A_H40_L4096_d4|315.1|307.5|307.3|1.026|1.001|313.6|288.7|289.1|1.085|0.999|

|A_H40_L4096_d8|332.4|308.3|307.1|1.082|1.004|313.6|287.5|288.2|1.088|0.998|

|A_H40_L65536_d0|3291.3|1730.0|1685.9|1.952|1.026|2766.0|1446.1|1427.5|1.938|1.013|

|A_H40_L65536_d1|3344.9|1740.4|1690.7|1.978|1.029|2804.4|1449.0|1428.3|1.963|1.014|

|A_H40_L65536_d15|3429.1|1742.3|1708.2|2.007|1.020|2879.1|1473.1|1455.3|1.978|1.012|

|A_H40_L65536_d4|3351.4|1730.4|1688.9|1.984|1.025|2828.1|1452.3|1434.2|1.972|1.013|

|A_H40_L65536_d8|3359.9|1742.4|1700.1|1.976|1.025|2830.9|1459.7|1441.6|1.964|1.013|

|A_H40_L8192_d0|412.7|498.6|398.2|1.036|1.252|389.1|467.7|371.2|1.048|1.260|

|A_H40_L8192_d1|628.8|503.8|399.6|1.574|1.261|591.6|469.0|372.4|1.589|1.260|

|A_H40_L8192_d15|599.5|609.2|418.3|1.433|1.456|557.8|485.0|389.6|1.432|1.245|

|A_H40_L8192_d4|612.9|518.7|405.0|1.513|1.281|585.9|485.0|388.1|1.510|1.249|

|A_H40_L8192_d8|590.8|518.7|408.8|1.445|1.269|554.3|478.8|383.9|1.444|1.247|
|A_H80_L1024_d1|105.0|82.4|82.3|1.275|1.001|98.5|78.2|78.2|1.260|1.000|

|A_H80_L1024_d16|164.9|111.6|111.4|1.480|1.001|153.2|104.7|104.7|1.463|1.001|
|A_H80_L1024_d2|105.0|83.4|83.3|1.261|1.002|98.6|82.0|81.9|1.204|1.000|
|A_H80_L1024_d4|116.2|83.5|83.5|1.392|0.999|108.6|79.1|78.8|1.378|1.003|
|A_H80_L1024_d8|125.4|83.5|83.6|1.500|0.998|118.0|79.1|79.1|1.493|1.000|

|A_H80_L16384_d0|1269.4|940.0|940.6|1.350|0.999|1155.6|850.6|850.6|1.359|1.000|

|A_H80_L16384_d1|1281.4|937.6|937.8|1.366|1.000|1172.7|848.8|848.7|1.382|1.000|

|A_H80_L16384_d15|1313.3|986.7|987.9|1.329|0.999|1155.7|894.3|894.2|1.292|1.000|

|A_H80_L16384_d4|1257.4|945.9|944.2|1.332|1.002|1115.2|859.8|859.9|1.297|1.000|

|A_H80_L16384_d8|1286.2|966.6|965.7|1.332|1.001|1133.7|874.4|874.2|1.297|1.000|

|A_H80_L2048_d1|185.3|154.9|155.6|1.191|0.996|174.3|149.3|149.2|1.168|1.001|

|A_H80_L2048_d16|221.3|154.4|154.8|1.430|0.997|211.5|146.2|146.1|1.448|1.000|

|A_H80_L2048_d2|177.2|156.8|156.6|1.131|1.001|166.4|149.5|149.2|1.115|1.002|

|A_H80_L2048_d4|189.6|154.1|154.1|1.230|1.000|176.4|145.7|145.8|1.210|1.000|

|A_H80_L2048_d8|199.4|154.8|154.7|1.289|1.001|185.0|146.0|146.0|1.268|1.000|

|A_H80_L32768_d0|2651.5|1648.4|1611.6|1.645|1.023|2255.8|1423.8|1412.1|1.598|1.008|

|A_H80_L32768_d1|2666.5|1638.6|1604.3|1.662|1.021|2285.0|1425.9|1414.5|1.615|1.008|

|A_H80_L32768_d15|2691.8|1700.6|1672.9|1.609|1.017|2211.0|1473.7|1465.4|1.509|1.006|

|A_H80_L32768_d4|2647.7|1654.9|1617.0|1.637|1.023|2178.3|1435.1|1424.7|1.529|1.007|

|A_H80_L32768_d8|2690.9|1665.5|1631.6|1.649|1.021|2193.2|1446.3|1437.0|1.526|1.006|

|A_H80_L4096_d0|339.3|301.0|301.2|1.127|0.999|317.9|285.8|284.8|1.116|1.004|

|A_H80_L4096_d1|354.9|300.7|301.6|1.177|0.997|332.0|283.0|286.6|1.158|0.987|

|A_H80_L4096_d16|367.6|328.6|329.8|1.115|0.996|340.8|304.8|306.5|1.112|0.994|

|A_H80_L4096_d2|319.9|301.2|301.2|1.062|1.000|301.5|283.3|285.2|1.057|0.993|

|A_H80_L4096_d4|335.5|300.5|301.3|1.113|0.997|314.8|284.6|287.6|1.095|0.990|

|A_H80_L4096_d8|348.3|300.8|301.2|1.156|0.999|323.5|283.7|285.4|1.134|0.994|

|A_H80_L65536_d0|5321.3|3140.0|3098.0|1.718|1.014|4467.0|2584.7|2584.7|1.728|1.000|

|A_H80_L65536_d1|5347.3|3114.6|3105.5|1.722|1.003|4483.9|2601.9|2588.9|1.732|1.005|

|A_H80_L65536_d15|5332.3|3146.2|3131.5|1.703|1.005|4341.5|2640.0|2630.5|1.650|1.004|

|A_H80_L65536_d4|5331.8|3080.1|3039.5|1.754|1.013|4292.8|2607.8|2596.3|1.653|1.004|

|A_H80_L65536_d8|5348.3|3128.8|3122.2|1.713|1.002|4318.4|2617.9|2610.1|1.655|1.003|

|A_H80_L8192_d0|635.8|596.5|596.8|1.065|0.999|596.8|552.8|553.0|1.079|1.000|

|A_H80_L8192_d1|650.0|600.4|601.1|1.081|0.999|609.1|553.0|553.2|1.101|1.000|

|A_H80_L8192_d15|687.0|644.3|644.8|1.065|0.999|614.4|603.2|603.6|1.018|0.999|

|A_H80_L8192_d4|640.3|606.3|605.9|1.057|1.001|583.3|564.8|564.9|1.033|1.000|

|A_H80_L8192_d8|660.2|626.8|626.8|1.053|1.000|593.5|576.0|575.7|1.031|1.001|
|B_H10|709.8|792.6|616.5|1.151|1.286|642.4|588.5|561.1|1.145|1.049|
|B_H20|1414.2|1005.6|984.4|1.437|1.021|1266.4|1180.9|884.5|1.432|1.335|

|B_H40|3284.0|1732.4|1698.0|1.934|1.020|2766.3|1447.8|1427.6|1.938|1.014|

|B_H80|5314.4|3147.6|3097.5|1.716|1.016|4466.4|2584.8|2585.6|1.727|1.000|
|C_H10|713.4|603.8|587.8|1.214|1.027|671.9|566.4|550.7|1.220|1.029|
|C_H20|1650.8|925.3|906.1|1.822|1.021|1545.8|865.1|846.2|1.827|1.022|

|C_H40|2930.8|1638.2|1594.6|1.838|1.027|2566.6|1417.7|1405.3|1.826|1.009|

|C_H80|3159.9|3133.2|3081.0|1.026|1.017|2624.1|2558.9|2544.3|1.031|1.006|

### Gate `mixa`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|227.8|218.0|218.1|1.045|1.000|210.1|200.5|200.3|1.049|1.001|

|A_H10_L16384_d1|233.4|217.7|217.4|1.074|1.001|219.9|201.5|201.6|1.091|1.000|

|A_H10_L16384_d15|1213.6|382.0|381.8|3.179|1.001|1131.0|356.6|356.5|3.173|1.000|

|A_H10_L16384_d4|1208.9|226.2|226.8|5.330|0.997|244.7|217.3|217.3|1.126|1.000|

|A_H10_L16384_d8|1217.7|382.8|382.7|3.182|1.000|1141.4|359.7|359.6|3.174|1.000|

|A_H10_L32768_d0|386.4|377.5|377.5|1.023|1.000|354.5|349.1|348.9|1.016|1.001|

|A_H10_L32768_d1|404.9|389.8|390.2|1.038|0.999|382.0|352.9|352.8|1.083|1.000|

|A_H10_L32768_d15|1097.5|469.8|458.5|2.394|1.025|1032.5|436.5|415.7|2.484|1.050|

|A_H10_L32768_d4|1056.4|459.6|449.6|2.350|1.022|426.2|444.9|416.2|1.024|1.069|

|A_H10_L32768_d8|1057.7|459.5|448.3|2.359|1.025|993.3|437.3|415.1|2.393|1.054|

|A_H10_L65536_d0|711.2|639.8|622.1|1.143|1.028|642.0|590.0|562.0|1.142|1.050|

|A_H10_L65536_d1|742.8|639.2|622.8|1.193|1.026|700.2|590.1|563.6|1.242|1.047|

|A_H10_L65536_d15|1192.8|637.6|621.5|1.919|1.026|1118.4|591.7|566.2|1.975|1.045|

|A_H10_L65536_d4|1147.4|640.3|623.7|1.840|1.026|794.7|589.9|563.6|1.410|1.047|

|A_H10_L65536_d8|1157.7|639.5|622.6|1.860|1.027|1086.8|590.2|561.7|1.935|1.051|

|A_H10_L8192_d0|144.4|139.7|139.4|1.036|1.002|133.4|123.7|123.4|1.081|1.003|

|A_H10_L8192_d1|146.2|139.3|139.3|1.050|1.000|137.4|123.5|123.6|1.112|0.999|

|A_H10_L8192_d15|616.1|330.9|331.0|1.862|1.000|575.5|322.8|322.8|1.783|1.000|

|A_H10_L8192_d4|631.8|143.2|142.8|4.425|1.003|590.1|130.8|131.1|4.502|0.998|

|A_H10_L8192_d8|629.4|332.7|332.7|1.892|1.000|587.8|321.7|321.6|1.827|1.000|
|A_H20_L1024_d1|113.7|80.1|80.1|1.419|1.000|106.9|76.2|76.2|1.403|1.000|

|A_H20_L1024_d16|111.1|87.2|87.0|1.276|1.001|104.6|76.5|76.4|1.369|1.000|

|A_H20_L1024_d32|122.4|80.4|80.2|1.526|1.002|115.4|90.2|90.0|1.282|1.003|
|A_H20_L1024_d4|129.0|80.1|80.3|1.608|0.998|123.1|76.2|76.2|1.615|1.000|

|A_H20_L1024_d64|150.8|82.4|82.5|1.828|0.999|142.0|78.0|78.0|1.820|1.000|

|A_H20_L16384_d0|381.6|361.7|361.7|1.055|1.000|360.8|350.3|350.4|1.030|1.000|

|A_H20_L16384_d1|478.3|470.3|470.1|1.018|1.000|449.2|420.9|411.8|1.091|1.022|

|A_H20_L16384_d15|620.8|477.6|477.9|1.299|0.999|575.7|433.2|420.7|1.368|1.030|

|A_H20_L16384_d4|1199.2|475.2|475.0|2.525|1.000|1133.4|422.8|408.4|2.775|1.035|

|A_H20_L16384_d8|1208.8|473.4|472.5|2.558|1.002|1125.7|429.3|418.7|2.688|1.025|

|A_H20_L2048_d16|184.3|151.8|151.8|1.214|1.000|172.5|143.5|143.5|1.202|1.000|

|A_H20_L2048_d32|197.1|154.5|154.6|1.275|1.000|184.2|144.8|145.2|1.269|0.998|

|A_H20_L32768_d0|704.6|647.0|617.5|1.141|1.048|665.0|590.1|578.2|1.150|1.021|

|A_H20_L32768_d1|897.1|648.6|618.1|1.451|1.049|843.0|590.1|578.3|1.458|1.020|

|A_H20_L32768_d15|1158.0|647.6|617.6|1.875|1.049|1085.2|592.5|582.0|1.865|1.018|

|A_H20_L32768_d4|1115.1|647.9|618.5|1.803|1.048|1047.6|592.0|579.5|1.808|1.022|

|A_H20_L32768_d8|1134.2|647.3|617.6|1.836|1.048|1063.9|589.9|579.1|1.837|1.019|

|A_H20_L65536_d0|1425.6|1009.3|981.5|1.452|1.028|1267.1|906.9|898.6|1.410|1.009|

|A_H20_L65536_d1|1874.7|1004.5|977.9|1.917|1.027|1629.8|908.8|900.0|1.811|1.010|

|A_H20_L65536_d15|1539.1|1024.1|999.0|1.541|1.025|1351.4|909.7|899.3|1.503|1.012|

|A_H20_L65536_d4|1479.8|1016.1|983.5|1.505|1.033|1312.6|906.7|898.9|1.460|1.009|

|A_H20_L65536_d8|1514.4|1016.4|995.1|1.522|1.021|1330.4|908.7|902.9|1.473|1.006|

|A_H20_L8192_d0|224.0|206.1|206.3|1.086|0.999|211.4|197.0|197.0|1.073|1.000|

|A_H20_L8192_d1|265.1|207.6|207.8|1.276|0.999|249.6|197.3|197.4|1.265|1.000|

|A_H20_L8192_d15|587.0|383.3|383.6|1.530|0.999|537.4|369.5|369.5|1.454|1.000|

|A_H20_L8192_d4|580.4|380.7|380.9|1.524|1.000|585.9|368.4|368.4|1.591|1.000|

|A_H20_L8192_d8|616.7|382.0|381.8|1.615|1.001|574.8|366.2|366.3|1.569|1.000|
|A_H24_L1024_d1|114.9|80.1|80.1|1.434|1.000|108.7|76.4|76.3|1.424|1.001|

|A_H24_L1024_d16|111.7|81.2|81.2|1.377|1.000|104.9|76.5|76.5|1.372|1.000|
|A_H24_L1024_d2|117.0|80.3|80.4|1.455|0.999|111.0|76.4|76.3|1.455|1.000|

|A_H24_L1024_d32|127.9|95.0|94.9|1.347|1.001|119.2|90.3|90.3|1.320|1.000|
|A_H24_L1024_d4|129.1|80.4|80.3|1.609|1.001|123.1|76.4|76.4|1.611|1.000|

|A_H24_L1024_d64|159.2|96.4|96.4|1.652|1.000|149.5|88.1|88.9|1.681|0.991|
|A_H24_L1024_d8|98.8|80.4|80.4|1.228|1.000|94.4|76.5|76.5|1.234|1.000|

|A_H24_L16384_d0|450.9|430.5|429.2|1.051|1.003|410.3|393.4|393.5|1.043|1.000|
|A_H24_L2048_d1|187.0|88.0|87.8|2.130|1.002|174.5|83.8|83.9|2.079|0.999|

|A_H24_L2048_d16|186.1|160.4|160.3|1.161|1.001|172.5|151.7|151.6|1.138|1.001|

|A_H24_L2048_d2|189.9|151.8|151.8|1.251|1.000|178.1|144.5|144.6|1.232|0.999|

|A_H24_L2048_d32|200.2|155.6|155.6|1.286|1.000|186.5|145.3|145.3|1.284|1.000|

|A_H24_L2048_d4|202.4|151.8|152.1|1.331|0.998|188.8|143.3|143.4|1.317|0.999|

|A_H24_L2048_d8|172.3|152.4|152.6|1.129|0.999|162.0|143.6|143.7|1.127|0.999|

|A_H24_L32768_d0|821.8|715.5|689.3|1.192|1.038|766.9|662.6|633.0|1.212|1.047|

|A_H24_L4096_d1|165.1|135.9|135.9|1.215|1.000|153.3|130.0|130.2|1.177|0.998|

|A_H24_L4096_d16|331.6|302.0|302.0|1.098|1.000|307.8|284.4|284.1|1.083|1.001|

|A_H24_L4096_d2|336.0|306.9|306.5|1.096|1.001|311.7|289.1|289.2|1.078|1.000|

|A_H24_L4096_d4|348.1|307.4|307.2|1.133|1.001|322.5|288.9|289.0|1.116|0.999|

|A_H24_L4096_d8|315.9|294.3|295.0|1.071|0.998|296.2|275.8|277.6|1.067|0.993|

|A_H24_L8192_d0|249.5|235.7|236.0|1.057|0.999|235.3|218.5|218.5|1.077|1.000|
|A_H40_L1024_d1|121.1|82.0|82.2|1.474|0.998|113.7|77.5|77.6|1.466|0.999|

|A_H40_L1024_d16|125.4|98.6|98.6|1.273|1.000|115.3|92.5|92.6|1.246|1.000|
|A_H40_L1024_d2|128.8|82.2|82.2|1.567|1.000|119.0|77.6|77.5|1.535|1.001|
|A_H40_L1024_d4|100.1|80.6|80.8|1.239|0.998|94.1|76.0|76.0|1.239|1.000|
|A_H40_L1024_d8|112.6|82.2|82.2|1.371|1.000|104.4|76.5|76.8|1.359|0.995|

|A_H40_L16384_d0|774.6|609.7|609.4|1.271|1.000|730.3|562.4|562.6|1.298|1.000|

|A_H40_L16384_d1|1232.7|610.5|611.0|2.017|0.999|1133.6|562.2|562.4|2.016|1.000|

|A_H40_L16384_d15|696.2|638.0|637.8|1.092|1.000|636.7|587.5|587.2|1.084|1.000|

|A_H40_L16384_d4|1220.9|614.0|613.9|1.989|1.000|1137.7|570.7|570.7|1.993|1.000|

|A_H40_L16384_d8|672.3|621.2|621.0|1.083|1.000|605.8|575.1|575.2|1.053|1.000|

|A_H40_L2048_d1|182.8|156.7|156.7|1.167|1.000|170.2|147.1|146.9|1.158|1.001|

|A_H40_L2048_d16|197.1|157.2|157.4|1.252|0.998|182.6|147.6|147.6|1.237|1.000|

|A_H40_L2048_d2|205.1|156.5|156.4|1.311|1.001|188.1|147.1|147.0|1.279|1.001|

|A_H40_L2048_d4|173.8|156.5|156.7|1.109|0.999|170.2|146.5|146.7|1.160|0.999|

|A_H40_L2048_d8|186.9|157.2|157.2|1.188|1.000|173.0|147.1|147.1|1.176|1.000|

|A_H40_L32768_d0|1612.5|1003.9|984.9|1.637|1.019|1406.1|860.8|841.2|1.672|1.023|

|A_H40_L32768_d1|1651.7|1006.5|986.1|1.675|1.021|1440.4|860.2|841.9|1.711|1.022|

|A_H40_L32768_d15|1737.9|1030.7|1006.1|1.727|1.024|1515.4|888.1|865.6|1.751|1.026|

|A_H40_L32768_d4|1665.5|1007.7|984.4|1.692|1.024|1464.2|865.7|846.7|1.729|1.022|

|A_H40_L32768_d8|1683.1|1015.4|993.1|1.695|1.022|1467.0|870.6|852.1|1.722|1.022|

|A_H40_L4096_d1|335.7|308.2|308.2|1.090|1.000|311.1|287.8|287.8|1.081|1.000|

|A_H40_L4096_d16|342.9|322.4|322.4|1.064|1.000|315.7|294.5|294.6|1.072|1.000|

|A_H40_L4096_d2|358.0|307.9|308.2|1.162|0.999|328.4|287.9|288.0|1.140|1.000|

|A_H40_L4096_d4|315.8|308.2|308.1|1.025|1.000|307.5|287.7|287.7|1.069|1.000|

|A_H40_L4096_d8|332.5|308.3|308.4|1.078|1.000|307.5|288.1|288.2|1.067|1.000|

|A_H40_L65536_d0|3333.2|1770.0|1721.6|1.936|1.028|2764.8|1450.5|1410.4|1.960|1.028|

|A_H40_L65536_d1|3365.6|1767.7|1724.5|1.952|1.025|2803.0|1451.8|1410.1|1.988|1.030|

|A_H40_L65536_d15|3452.5|1790.0|1748.5|1.975|1.024|2877.8|1477.1|1435.2|2.005|1.029|

|A_H40_L65536_d4|3396.9|1766.8|1723.2|1.971|1.025|2827.1|1457.5|1414.3|1.999|1.031|

|A_H40_L65536_d8|3410.7|1770.9|1732.1|1.969|1.022|2830.1|1464.8|1420.4|1.992|1.031|

|A_H40_L8192_d0|412.9|419.3|401.9|1.027|1.043|389.0|396.9|376.1|1.034|1.055|

|A_H40_L8192_d1|628.5|418.4|401.5|1.565|1.042|579.1|398.1|376.0|1.540|1.059|

|A_H40_L8192_d15|598.9|443.1|431.1|1.389|1.028|551.5|414.5|402.4|1.371|1.030|

|A_H40_L8192_d4|614.3|427.2|410.0|1.498|1.042|574.0|406.9|395.4|1.452|1.029|

|A_H40_L8192_d8|591.2|425.9|409.4|1.444|1.040|545.7|404.2|387.7|1.407|1.042|
|A_H80_L1024_d1|104.7|82.4|82.4|1.270|1.000|98.5|78.2|78.2|1.259|1.000|

|A_H80_L1024_d16|164.6|111.9|111.5|1.476|1.003|153.5|104.9|104.8|1.464|1.000|
|A_H80_L1024_d2|105.0|83.7|83.8|1.253|0.999|98.5|82.2|82.1|1.200|1.002|
|A_H80_L1024_d4|117.0|83.7|84.1|1.391|0.996|108.7|79.4|79.3|1.371|1.002|
|A_H80_L1024_d8|126.2|84.2|84.1|1.501|1.001|118.7|79.7|79.5|1.492|1.002|

|A_H80_L16384_d0|1286.8|967.5|967.4|1.330|1.000|1132.6|854.5|854.5|1.325|1.000|

|A_H80_L16384_d1|1315.1|971.7|968.4|1.358|1.003|1149.6|856.1|856.1|1.343|1.000|

|A_H80_L16384_d15|1334.4|1028.9|1026.5|1.300|1.002|1156.1|905.6|905.4|1.277|1.000|

|A_H80_L16384_d4|1288.4|986.9|984.6|1.309|1.002|1114.1|870.0|869.9|1.281|1.000|

|A_H80_L16384_d8|1296.3|994.8|996.4|1.301|0.998|1130.4|878.9|878.7|1.286|1.000|

|A_H80_L2048_d1|186.4|155.6|155.3|1.200|1.002|172.5|147.8|148.0|1.166|0.999|

|A_H80_L2048_d16|221.1|155.3|155.3|1.424|1.000|211.6|146.5|146.8|1.441|0.998|

|A_H80_L2048_d2|177.3|156.9|157.2|1.128|0.998|165.3|149.0|149.0|1.110|1.000|

|A_H80_L2048_d4|190.5|154.6|154.4|1.234|1.002|174.5|146.3|146.2|1.193|1.000|

|A_H80_L2048_d8|200.4|155.1|155.1|1.293|1.000|184.9|145.9|146.0|1.266|0.999|

|A_H80_L32768_d0|2734.1|1698.9|1638.0|1.669|1.037|2207.7|1432.7|1417.9|1.557|1.010|

|A_H80_L32768_d1|2772.7|1688.2|1645.1|1.685|1.026|2237.1|1440.3|1423.1|1.572|1.012|

|A_H80_L32768_d15|2732.5|1729.8|1705.6|1.602|1.014|2213.6|1483.8|1472.9|1.503|1.007|

|A_H80_L32768_d4|2693.8|1682.1|1644.0|1.639|1.023|2179.0|1454.3|1430.9|1.523|1.016|

|A_H80_L32768_d8|2706.4|1704.4|1679.4|1.612|1.015|2196.4|1463.7|1443.6|1.521|1.014|

|A_H80_L4096_d0|339.8|306.8|304.0|1.118|1.009|312.4|285.8|286.8|1.089|0.996|

|A_H80_L4096_d1|355.2|307.2|304.4|1.167|1.009|328.1|285.8|286.5|1.145|0.997|

|A_H80_L4096_d16|367.6|338.1|335.6|1.096|1.008|343.3|310.9|310.6|1.105|1.001|

|A_H80_L4096_d2|323.1|306.9|304.6|1.061|1.008|298.9|286.1|286.8|1.042|0.998|

|A_H80_L4096_d4|336.7|307.5|304.2|1.107|1.011|309.6|285.8|286.6|1.080|0.997|

|A_H80_L4096_d8|348.4|307.3|304.8|1.143|1.008|320.1|286.4|286.6|1.117|0.999|

|A_H80_L65536_d0|5537.7|3166.4|3103.8|1.784|1.020|4369.7|2594.8|2556.8|1.709|1.015|

|A_H80_L65536_d1|5564.0|3190.8|3122.2|1.782|1.022|4387.2|2598.5|2561.8|1.713|1.014|

|A_H80_L65536_d15|5441.5|3263.9|3191.9|1.705|1.023|4341.2|2647.9|2608.3|1.664|1.015|

|A_H80_L65536_d4|5430.1|3183.6|3099.4|1.752|1.027|4298.2|2610.3|2567.1|1.674|1.017|

|A_H80_L65536_d8|5441.8|3216.2|3169.2|1.717|1.015|4322.2|2618.1|2580.6|1.675|1.015|

|A_H80_L8192_d0|639.0|602.2|601.9|1.062|1.000|585.8|560.2|560.3|1.045|1.000|

|A_H80_L8192_d1|652.9|602.8|602.8|1.083|1.000|599.0|563.7|563.6|1.063|1.000|

|A_H80_L8192_d15|671.3|655.2|655.0|1.025|1.000|614.3|608.5|608.8|1.009|0.999|

|A_H80_L8192_d4|638.7|613.8|613.7|1.041|1.000|582.6|570.2|570.1|1.022|1.000|

|A_H80_L8192_d8|653.1|630.0|629.8|1.037|1.000|599.6|584.3|584.3|1.026|1.000|
|B_H10|712.0|645.2|627.6|1.134|1.028|642.3|589.9|562.0|1.143|1.050|
|B_H20|1442.2|1020.0|993.7|1.451|1.026|1266.7|908.1|898.3|1.410|1.011|

|B_H40|3334.8|1764.7|1730.8|1.927|1.020|2765.2|1450.2|1411.2|1.960|1.028|

|B_H80|5466.5|3230.8|3174.7|1.722|1.018|4368.6|2595.6|2555.8|1.709|1.016|
|C_H10|715.7|611.0|590.5|1.212|1.035|672.1|576.2|553.0|1.215|1.042|
|C_H20|1740.3|976.6|949.8|1.832|1.028|1546.0|867.5|851.6|1.815|1.019|

|C_H40|3007.4|1689.4|1626.7|1.849|1.039|2506.0|1422.2|1408.1|1.780|1.010|

|C_H80|3223.3|3213.5|3178.1|1.014|1.011|2615.2|2564.1|2539.1|1.030|1.010|


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* Improved GPU prefill planning for large split workloads, including
cases without long sequences or a suitable probe layout.
  * Expanded probe eligibility for split layouts with enough rows.
* Reused eligible workspace buffers and views across eager calls, while
keeping CUDA graph capture allocations local.
* Added an early route check to skip batches that cannot match the ZX
path.
* **Tests**
* Added coverage for split-layout probing, workspace reuse, and ZX route
checks.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [098dfbb](https://github.com/flashinfer-ai/flashinfer/commit/098dfbb58929fb685c3d74cc1db485f6334a5510)

- **作者**: Adrian
- **时间**: 2026-12-08T20:57:32Z
- **提交信息**: test: qualify SM107 Prims-TS multi-rank cases (#10518)

<!-- .github/pull_request_template.md -->

## 📌 Description

The multi-rank split-layer tests admitted SM107 configurations using
architecture alone, although PrimsTsRunner qualifies only NVFP4 x NVFP4
there and requires native SM107 compiler support. Gather each rank's
compiler qualification and use the same admission decision on every rank
before constructing communication buffers. The second split-layer test
now gathers capabilities as well. A shared dependency-free test helper
supports five focused CPU admission cases.

## 🔍 Related Issues

No linked public issue.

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

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/cpu/moe_ep/test_prims_multirank_eligibility.py
tests/moe_ep/test_moe_ep_communication_multirank.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: None for CPU tests; at least two SM100/SM103/SM107
GPUs for distributed integration, with SM107 needed to exercise the new
exclusions.
- CUDA Toolkit: Compatible with the selected GPU and installed CuTe DSL;
native SM107 support for the admitted SM107 path.
- Environment variables: Distributed integration uses torchrun or MPI
with rank/world-size settings; no additional variables for CPU tests.
- Optional packages that must be installed for the tests to run rather
than skip: PyTorch distributed/NCCL and nvidia-cutlass-dsl with
cutlass.experimental for GPU integration; compatible selected
communication backend.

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

After rebasing: five CPU admission cases passed. GPU execution remains
pending; these checks validate the admission decision, not collective
execution.

Changed-file pre-commit hooks, including the guardword scan, passed. The
all-files hook checkbox is intentionally unchecked because validation
was scoped to changed files.

Prepared with AI assistance; GPU validation remains explicitly noted
above where applicable.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Expanded automated coverage for multi-rank Prims-TS eligibility across
quantization formats and hardware capabilities.
* Added checks for consistent native-support results across ranks,
helping test runs skip unsupported configurations consistently.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [21cf2f3](https://github.com/flashinfer-ai/flashinfer/commit/21cf2f3a7042f075cbf08e55e93609d264f353f8)

- **作者**: Adrian
- **时间**: 2026-12-08T20:57:15Z
- **提交信息**: test: reset CUDA graphs before green-context teardown (#10519)

<!-- .github/pull_request_template.md -->

## 📌 Description

The reduced-stream replay test left destruction of its CUDA graph
executable to Python local teardown. Wrap capture and replay in
try/finally, synchronize the reduced stream, then reset the graph while
its owning green context is still alive. The graph is also reset when an
assertion or synchronization fails. Existing replay, changed-input,
numerical, and backend-dispatch assertions remain.

## 🔍 Related Issues

No linked public issue.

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

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_w4a16_mxfp4_latent_moe_sm90.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM90 (Hopper) with enough SMs for the eight-SM green
context.
- CUDA Toolkit: Compatible with PyTorch green-context support and the
existing SM90 kernel.
- Environment variables: None.
- Optional packages that must be installed for the tests to run rather
than skip: PyTorch exposing torch.cuda.green_contexts and the existing
kernel build dependencies.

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

After rebasing: Python syntax and changed-file hooks passed. H100 GPU
validation is pending. This is a lifetime-cleanup candidate; it has not
yet been shown to resolve the native graph-destruction crash.

Changed-file pre-commit hooks, including the guardword scan, passed. The
all-files hook checkbox is intentionally unchecked because validation
was scoped to changed files.

Prepared with AI assistance; GPU validation remains explicitly noted
above where applicable.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Improved cleanup and synchronization in the GPU graph replay test,
including after failures during capture, replay, or validation. This
helps ensure the test leaves the GPU graph in a consistent state and
makes subsequent test runs less likely to be affected by unfinished work
or leftover graph state.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [8721567](https://github.com/flashinfer-ai/flashinfer/commit/8721567b74873b41531bf6bd5b256cb758537a68)

- **作者**: Yibai Meng
- **时间**: 2026-12-08T20:53:59Z
- **提交信息**: fix(trtllm-gen): use the Apache-2.0 license header in fmha/kernelParams.h (#9467)

<!-- .github/pull_request_template.md -->

## 📌 Description

`include/flashinfer/trtllm/fmha/kernelParams.h` starts with a header
saying "Redistribution and use in source and binary forms, with or
without modification, are not permitted." That contradicts FlashInfer's
Apache-2.0 license, which covers the file, and leaves downstream users
who redistribute or translate this file without a clear grant.

The file came from TensorRT-LLM in #1051 ("Add Blackwell FMHA decode
kernel from TRT-LLM"). TensorRT-LLM publishes the same code under
Apache-2.0:

- at the time of the import:
`cpp/tensorrt_llm/kernels/trtllmGenKernels/fmha/kernelParams.h`
([426f6fd](https://github.com/NVIDIA/TensorRT-LLM/blob/426f6fd2bcb0611c72b4fa1b228973f9d6173b96/cpp/tensorrt_llm/kernels/trtllmGenKernels/fmha/kernelParams.h)),
Apache-2.0. Ignoring comments, the code matches the file as first added
here up to formatting, includes and namespaces.
- today:
`cpp/tensorrt_llm/kernels/trtllmGenKernels/fmha/trtllmGen_fmha_export/KernelParams.h`
and `KernelParamsDecl.h`
([3892f20](https://github.com/NVIDIA/TensorRT-LLM/blob/3892f2048ade/cpp/tensorrt_llm/kernels/trtllmGenKernels/fmha/trtllmGen_fmha_export/KernelParamsDecl.h)),
Apache-2.0, with the copyright line "Copyright (c) 2011-2026, NVIDIA
CORPORATION"; its `KernelParams` struct has the same fields as this
file's.

This PR replaces the header with TensorRT-LLM's Apache-2.0 header and
the same copyright line. Comment-only change; no code changes.

## 🔍 Related Issues

Header introduced in #1051.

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

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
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

The owners of the trtllm-gen FMHA export should confirm that Apache-2.0
is the intended license; it matches what TensorRT-LLM publishes.
`pre-commit run --files include/flashinfer/trtllm/fmha/kernelParams.h`
passes. No tests: the change is a comment.

Session:
`~/.omp/agent/sessions/-src-gitlab-yibaim-qwen3.6-single-engine-release/2026-11-13T19-30-27-652Z_01a1d663-cec4-76fe-ae16-e4fdc3db10c5.jsonl`,
experiment:
`~/logs/local/qwen3.6-single-engine/20261113T193058Z-release-license-review`,
on Yibai's workstation.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
  * Updated the file’s license notice to Apache License 2.0.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [a3b2da1](https://github.com/flashinfer-ai/flashinfer/commit/a3b2da1914725b02e8872df05667f8edd339045d)

- **作者**: hsr1234563
- **时间**: 2026-12-08T20:30:54Z
- **提交信息**: feat: support LSE and GQA in SM120 Sage BSA APIs (#10377)

Add optional return_lse and caller-owned LSE buffers to the CuTe DSL
Sage forward API. Write natural-log LSE from online softmax statistics
and remove the internal FP8 probability scaling offset. Expose the
actual K centering mean for caller-side sink correction; preserve
default return behavior and reject unsupported CAKE LSE requests.

Accept distinct Q and KV head counts, validate their ratio, pass
gqa_ratio to the existing kernel mapping, and specialize compile caches
by GQA ratio and LSE mode. Add block_sizes-aware KV quantization so
padding does not affect K means or K/V scales.

Add regression coverage for quantized-score LSE, GQA references,
internal padding, API compatibility, and CUDA Graph replay. Validation:
46 targeted tests passed; changed-file pre-commit hooks and git diff
--check passed. Prepared with AI assistance.

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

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

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: <!-- e.g. SM100 only; SM90 and SM100; any -->
- CUDA Toolkit: <!-- e.g. 12.9+; cu13 only; any -->
- Environment variables: <!-- e.g.
FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1; none -->
- Optional packages that must be installed for the tests to run rather
than skip:
<!-- e.g. nvidia-cudnn-frontend>=1.32.0, cupti-python, mpi4py; none -->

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

- **New Features**
- Added grouped-query attention support when the query-to-key/value head
ratio is a positive integer.
- Added optional log-sum-exp output, returned with attention results or
written to a provided buffer.
- Added optional block-length-aware K/V quantization and the ability to
include the K mean in quantization results.
- LSE output is available with the Sage backend; the Cake backend does
not support this option.
- **Bug Fixes**
  - Padded rows no longer affect K/V quantization statistics.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: root <root@R6KD-CX8aaS-GPU-13.cm.cluster>
Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [f948500](https://github.com/flashinfer-ai/flashinfer/commit/f9485007f1f3d8180f9b8eb12bb3002100443aea)

- **作者**: Wookje Han
- **时间**: 2026-12-08T20:24:48Z
- **提交信息**: fix(autotuner): keep the shared profiling graph pool referenced (#10505)

<!-- .github/pull_request_template.md -->

## 📌 Description

1. Since #9554, all autotuner profiling captures share one pool id per
device from `torch.cuda.graph_pool_handle()`, but nothing holds a
reference to that pool.
2. When no graph references it any more, PyTorch keeps the pool with
`use_count == 0`, and the next capture into the id fails the `use_count
> 0` assert. Every later tactic then fails to profile, no winner is
cached, and the op re-tunes on every call (an MoE model re-tunes once
per layer: more than 2 h at boot with `trtllm_fp4_block_scale_moe` on
SM107 TP4 / GB300 TP8 with `expandable_segments:True`).
3. This PR holds the pool with a `torch.cuda.MemPool()` and returns its
`id`, so the pool stays referenced while tuning. It reuses one pool per
device within each outermost `autotune()` context, then releases its
ownership on exit, which returns the pool's cached memory. With
`backend:cudaMallocAsync` (no private pools; `MemPool()` raises there on
PyTorch <= 2.14) it uses `graph_pool_handle()`, which that backend
ignores. No API change.

## 🔍 Related Issues

Follow-up to #9554.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/autotuner/test_profile_graph_pool.py
tests/autotuner tests/cpu/autotuner`

`test_profile_pool_memory_is_returned_when_autotune_exits` tunes a
workspace-allocating runner and checks the pool's segments in
`torch.cuda.memory._snapshot()`: present inside the context, none after
it exits, and the next context gets a new pool.
`test_profile_pool_outlives_a_graph_alive_at_autotune_exit` keeps a
graph captured into the pool alive past the context and checks the pool
is kept, the graph still replays, and the pool is released once the
graph is reset. `test_failed_tactic_graph_is_freed_before_autotune_exit`
tunes with tactics that fail during capture and GC disabled, and checks
no failed graph still holds the pool at exit (fails without the
`autotuner.py` change). All 8 tests in the file pass with the default
and `expandable_segments` allocators (5 pass + 3 skip with
`cudaMallocAsync`, where the first head failed every test);
`tests/autotuner` shows no new failure.

`test_shared_pool_outlives_a_retained_capture_allocation` reaches the
same `use_count == 0` state deterministically by keeping a buffer from
the first profiling capture alive; it fails on `main` (tactics after the
first fail to profile) and passes with this PR on SM107 (torch 2.15) and
GB300 (torch 2.14), with the default and the `expandable_segments`
allocator.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: any CUDA GPU
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## Reviewer Notes

Trade-off vs #9554: `memory_stats()` gains one private-pool entry per
tuning context instead of one per profiled tactic, and the pool's memory
is returned when tuning ends. Measured on SM107 (torch 2.15), 8 tactics
per context:

| | 1 context | 50 contexts | reserved after tuning |
|---|---|---|---|
| main (#9554) | +1 entry, `memory_stats()` 47.6 us | +1 entry, 47.5 us
| 2 MiB kept |
| this PR | +1 entry, 46.9 us | +50 entries, 279 us | 0 |

A serving framework that tunes once at startup adds one or two entries.
PyTorch 2.8 has no public call that frees a live pool's cache, so
keeping a single process-wide pool would keep its memory reserved.
In serving, the MoE ops hit the assert only with
`expandable_segments:True` (the same deployment without it tuned once);
the new retained-allocation test reaches the unreferenced state with
either allocator.
A failed tactic's graph is freed when the error is handled:
`_profile_single_kernel` now drops its reference to the re-raised
exception, which otherwise kept the failed frame (and its graph's pool
reference) alive until the next GC. If a graph outside the profiler
still uses the pool when the context exits, the pool is kept instead of
destroyed (PyTorch 2.8/2.9's `~MemPool` asserts `use_count() == 1`) and
released by the next pool creation once that graph is gone.
Profiling outside an `autotune()` context (e.g. another thread while
tuning mode is on) keeps one pool per device for the process.
Out of scope: the pool is shared per device while `AutoTuner._lock` is
per instance; production uses the singleton, so this PR neither fixes
nor widens that.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved memory-pool cleanup after profiling, including when CUDA
graphs remain active.
* Fixed cleanup after profiling errors while preserving error reporting.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [ae21596](https://github.com/flashinfer-ai/flashinfer/commit/ae21596595d279775c9fd383f42cfed181b27479)

- **作者**: feih-nv
- **时间**: 2026-12-08T20:19:55Z
- **提交信息**: chore: remove dead CUTLASS patch hook and unused SM90 allreduce headers (#10358)

<!-- .github/pull_request_template.md -->

## 📌 Description

Follow-up cleanup requested during review of #10311:

1. **Remove `apply_cutlass_patches()`** (`build_utils.py`,
`build_backend.py`, `tests/cpu/infra/test_cutlass_patches.py`):
- Upstream CUTLASS v4.9.0 already ships the 3-argument `EpiLoadPipeline`
constructor in `sm103_blockscaled_gemm_tma_warpspecialized.hpp`, making
`apply_cutlass_patches()` dead code that would only risk failing Windows
packaging if CUTLASS reformats that line again.
- Removes `apply_cutlass_patches()`, its unused `re` import, and the
`__main__` hook from `build_utils.py`; removes the `os.name == "nt"`
call site and import from `build_backend.py`; deletes
`tests/cpu/infra/test_cutlass_patches.py`.
2. **Remove unused vendored SM90 `GemmARUniversal` all-reduce headers**:
- Deletes
`csrc/nv_internal/tensorrt_llm/cutlass_extensions/include/cutlass_extensions/gemm/kernel/sm90_gemm_allreduce_tma_warpspecialized.hpp`,
`sm90_gemm_allreduce_tma_warpspecialized_pingpong.hpp`, and their
orphaned forward-declaration header `gemm_universal_allreduce.hpp`.
- None of the three are included anywhere in the repository, and the two
kernel headers still call one-argument
`TileScheduler::can_implement(args.scheduler)` against CUTLASS's
`TileSchedulerSelector`, which no longer compiles under CUTLASS v4.9.0.

## 🔍 Related Issues

Follow-up to #10311.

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
reviewers may adjust): `tests/cpu/infra/test_cuda_tile_ci.py
tests/cpu/infra/test_build_backend_slim_wheel.py
tests/cpu/infra/test_install_cutlass_dsl.py`

Local verification on `chore/cutlass-4.9-cleanup`:
- `pytest --noconftest tests/cpu/infra/test_cuda_tile_ci.py
tests/cpu/infra/test_build_backend_slim_wheel.py
tests/cpu/infra/test_install_cutlass_dsl.py`: all passed.
- `pre-commit run --files build_utils.py build_backend.py`: all hooks
passed (including `ruff check` and `ruff format`).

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

- `sm90_gemm_array_tma_warpspecialized_cooperative_precomputed.hpp` and
`sm90_gemm_array_tma_warpspecialized_pingpong_precomputed.hpp` (also
mentioned in #10311 review) are **intentionally kept**: both are
actively included by
`csrc/nv_internal/tensorrt_llm/kernels/cutlass_kernels/moe_gemm/launchers/moe_gemm_tma_ws_mixed_input_launcher.inl`
(and the pingpong header by
`sm90_gemm_array_tma_single_warpgroup_persistent.hpp`). Their
one-argument `TileScheduler::can_implement(args.scheduler)` call targets
FlashInfer's custom `PersistentTileSchedulerSm90GroupPrecomputed`
(`sm90_tile_scheduler_group_precomputed.hpp:279`), not CUTLASS's
`PersistentTileSchedulerSm90`, so they compile cleanly on CUTLASS
v4.9.0.



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Changes**
  * Removed the specialized SM90 GEMM all-reduce execution paths.
* Windows data-directory setup no longer applies an automatic
compatibility patch.
* The associated patching checks have also been removed. Users relying
on these specialized execution paths may see different build or runtime
behavior.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [8a15e9d](https://github.com/flashinfer-ai/flashinfer/commit/8a15e9d58b8f641888a42c02d68c7b7f0e02e626)

- **作者**: eigen
- **时间**: 2026-12-08T20:13:23Z
- **提交信息**: perf(cake_kda): extend and retune the prepared KDA prefill launch (#10496)

The Cake KDA prefill (`recurrent_kda` with `backend="cake"`, or `"auto"`
when it picks Cake) takes BF16 Q/K/V/G and beta with head dimension 128.
Its 8 variants combine bounded (`lower_bound`) or unbounded softplus
(`lower_bound=None`) gates, BF16 or FP32 state pools, and fixed or
packed variable-length (`cu_seqlens`) layouts. Of these, #10457 sent 6
to the prepared Cake launch (`prepare_bf16_kda_prefill`) where it is
faster, in both layouts: the unbounded gate with an FP32 state pool on
CC 10.0 and 10.3, the unbounded gate with a BF16 state on CC 10.3 only,
and the bounded gate with an FP32 state pool and an explicit
`prefill_workspace` on CC 10.3 only. This PR extends the prepared launch
to CC 10.0 (B200) for the unbounded gate with a BF16 state and for the
bounded gate (`lower_bound` in [-5.0, 0.0)) with an FP32 state pool and
an explicit `prefill_workspace`, and it speeds up all 6 variants in
calls with an explicit `prefill_workspace`. The baseline is the previous
Cake version, FlashInfer main after #10457. With the bounded gate and an
FP32 state pool, 24 of the 53 rows are 1.09x to 1.51x faster on GB300
and 47 are 1.16x to 3.55x faster on B200, and this PR is also faster
than FlashInfer's cuDNN KDA backend (same FP32 state) in all 53 rows on
both GPUs. With the unbounded gate and a BF16 state, 19 rows are 1.19x
to 2.97x faster on GB300 and 42 are 1.09x to 6.31x faster on B200. With
the unbounded gate and an FP32 state pool, 18 rows are 1.23x to 3.18x
faster on GB300 and 18 are 1.22x to 3.18x faster on B200. The other rows
read 0.99x to 1.01x.

Bounded-gate BF16-state calls and calls with state checkpoints keep
their existing Cake routes; the Cake KDA prefill family ships on sm_100a
(B200/GB200) and sm_103a (B300/GB300).

Measured on NVIDIA GB300 (sm_103a) and NVIDIA B200 (sm_100a) with CUDA
13.5; times are microseconds, the median of CUPTI-timed CUDA-graph
replays with cold L2; on each GPU, main Cake and this PR ran one after
the other in one task on the same GPU; the cuDNN column is FlashInfer's
cuDNN KDA backend on the same FP32 state (bounded gate only). In the
tables, "main Cake" is FlashInfer main after #10457.

### Bounded gate (lower_bound=-5), FP32 state pool, explicit
prefill_workspace

| Sequences x tokens | Layout | Heads | GB300 main Cake (us) | GB300
this PR (us) | GB300 speedup | GB300 cuDNN (us) | B200 main Cake (us) |
B200 this PR (us) | B200 speedup | B200 cuDNN (us) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 x 8192 | fixed | 1 | 124.5 | 91.8 | 1.36x | 110.8 | 219.2 | 96.1 |
2.28x | 117.7 |
| 1 x 8192 | fixed | 2 | 124.9 | 92.0 | 1.36x | 112.4 | 220.0 | 96.8 |
2.27x | 119.5 |
| 1 x 8192 | fixed | 4 | 131.3 | 93.4 | 1.41x | 113.2 | 223.7 | 99.2 |
2.26x | 120.3 |
| 1 x 8192 | fixed | 8 | 151.6 | 102.7 | 1.48x | 116.7 | 223.8 | 112.2 |
2.00x | 126.5 |
| 1 x 8192 | fixed | 12 | 177.8 | 121.8 | 1.46x | 141.3 | 294.7 | 131.2
| 2.25x | 153.7 |
| 1 x 8192 | fixed | 16 | 207.5 | 145.4 | 1.43x | 164.4 | 300.3 | 155.8
| 1.93x | 179.6 |
| 1 x 8192 | fixed | 24 | 291.6 | 194.3 | 1.50x | 226.0 | 330.7 | 207.3
| 1.60x | 246.3 |
| 1 x 8192 | fixed | 32 | 257.7 | 257.8 | 1.00x | 305.2 | 352.6 | 279.4
| 1.26x | 329.5 |
| 1 x 8192 | fixed | 48 | 283.4 | 283.3 | 1.00x | 388.3 | 435.8 | 314.4
| 1.39x | 421.6 |
| 1 x 8192 | fixed | 64 | 326.4 | 326.4 | 1.00x | 371.3 | 350.4 | 350.2
| 1.00x | 399.5 |
| 1 x 8192 | fixed | 96 | 350.1 | 350.1 | 1.00x | 454.2 | 438.4 | 438.2
| 1.00x | 489.7 |
| 1 x 8192 | packed | 1 | 127.8 | 91.7 | 1.39x | 111.5 | 341.0 | 96.1 |
3.55x | 118.1 |
| 1 x 8192 | packed | 2 | 125.0 | 91.8 | 1.36x | 112.6 | 340.2 | 96.9 |
3.51x | 119.5 |
| 1 x 8192 | packed | 4 | 131.2 | 93.6 | 1.40x | 113.2 | 340.4 | 99.5 |
3.42x | 120.3 |
| 1 x 8192 | packed | 8 | 151.8 | 102.7 | 1.48x | 116.7 | 329.9 | 112.4
| 2.94x | 126.8 |
| 1 x 8192 | packed | 12 | 179.0 | 121.0 | 1.48x | 141.2 | 294.4 | 130.7
| 2.25x | 152.7 |
| 1 x 8192 | packed | 16 | 208.1 | 145.6 | 1.43x | 164.4 | 300.3 | 156.0
| 1.93x | 179.7 |
| 1 x 8192 | packed | 24 | 291.7 | 193.8 | 1.51x | 225.9 | 330.9 | 207.4
| 1.60x | 246.5 |
| 1 x 8192 | packed | 32 | 257.5 | 257.4 | 1.00x | 302.2 | 352.9 | 280.0
| 1.26x | 326.2 |
| 1 x 8192 | packed | 48 | 283.5 | 283.5 | 1.00x | 388.5 | 435.8 | 314.6
| 1.39x | 421.7 |
| 1 x 8192 | packed | 64 | 324.6 | 324.6 | 1.00x | 371.2 | 436.9 | 373.5
| 1.17x | 399.6 |
| 1 x 8192 | packed | 96 | 406.4 | 406.4 | 1.00x | 454.1 | 438.3 | 438.2
| 1.00x | 489.7 |
| 4 x 2048 | packed | 4 | 77.4 | 71.1 | 1.09x | 83.3 | 121.5 | 76.4 |
1.59x | 90.5 |
| 4 x 2048 | packed | 16 | 89.6 | 89.5 | 1.00x | 109.3 | 118.7 | 101.9 |
1.16x | 116.6 |
| 4 x 2048 | packed | 32 | 110.7 | 110.7 | 1.00x | 127.2 | 121.7 | 121.7
| 1.00x | 138.7 |
| 16 x 512 | packed | 4 | 33.7 | 33.7 | 1.00x | 43.0 | 42.7 | 36.8 |
1.16x | 45.8 |
| 16 x 512 | packed | 16 | 72.2 | 72.2 | 1.00x | 78.3 | 78.7 | 78.6 |
1.00x | 85.0 |
| 16 x 512 | packed | 32 | 141.7 | 141.3 | 1.00x | 156.9 | 153.9 | 153.9
| 1.00x | 175.6 |
| 1 x 512 | packed | 8 | 28.7 | 28.7 | 1.00x | 41.6 | 37.8 | 30.7 |
1.23x | 43.8 |
| 1 x 512 | packed | 32 | 29.0 | 29.1 | 1.00x | 41.9 | 38.1 | 31.3 |
1.22x | 44.5 |
| 1 x 2048 | packed | 8 | 71.6 | 62.7 | 1.14x | 69.7 | 98.3 | 66.8 |
1.47x | 74.9 |
| 1 x 2048 | packed | 32 | 72.7 | 73.2 | 0.99x | 111.8 | 117.5 | 77.8 |
1.51x | 121.6 |
| 1 x 1024 | packed | 8 | 41.0 | 41.0 | 1.00x | 69.5 | 64.1 | 43.1 |
1.49x | 71.8 |
| 1 x 1024 | packed | 32 | 42.8 | 42.8 | 1.00x | 69.4 | 64.4 | 44.6 |
1.44x | 73.6 |
| 2 x 1024 | packed | 32 | 51.4 | 51.4 | 1.00x | 64.9 | 65.2 | 55.8 |
1.17x | 69.9 |
| 4 x 1024 | packed | 8 | 42.5 | 42.5 | 1.00x | 69.9 | 64.4 | 44.4 |
1.45x | 72.7 |
| 1 x 3072 | packed | 16 | 115.0 | 76.9 | 1.50x | 93.3 | 169.9 | 82.8 |
2.05x | 100.8 |
| 2 x 3072 | packed | 32 | 129.1 | 129.1 | 1.00x | 151.5 | 172.0 | 148.0
| 1.16x | 164.0 |
| 4 x 3072 | packed | 8 | 102.8 | 102.7 | 1.00x | 145.4 | 170.6 | 110.9
| 1.54x | 158.7 |
| 1 x 512 | packed | 1 | 31.6 | 31.7 | 1.00x | 41.1 | 40.8 | 33.5 |
1.22x | 43.4 |
| 1 x 512 | packed | 4 | 32.4 | 32.4 | 1.00x | 41.3 | 41.3 | 34.2 |
1.21x | 43.1 |
| 1 x 1024 | packed | 1 | 43.6 | 43.8 | 1.00x | 67.7 | 67.4 | 46.3 |
1.46x | 71.4 |
| 1 x 1024 | packed | 2 | 44.2 | 44.2 | 1.00x | 66.8 | 67.7 | 46.3 |
1.46x | 72.2 |
| 1 x 1024 | packed | 4 | 44.2 | 44.2 | 1.00x | 67.4 | 67.8 | 47.0 |
1.44x | 72.4 |
| 1 x 2048 | packed | 1 | 71.8 | 62.9 | 1.14x | 65.3 | 104.0 | 66.4 |
1.57x | 68.1 |
| 1 x 2048 | packed | 2 | 72.8 | 64.2 | 1.13x | 65.6 | 104.6 | 67.9 |
1.54x | 69.9 |
| 1 x 2048 | packed | 4 | 74.4 | 64.8 | 1.15x | 67.3 | 104.0 | 68.7 |
1.51x | 71.0 |
| 1 x 4096 | packed | 2 | 106.4 | 73.6 | 1.45x | 81.7 | 182.8 | 77.6 |
2.36x | 86.1 |
| 1 x 4096 | packed | 4 | 108.2 | 74.1 | 1.46x | 82.3 | 182.7 | 78.7 |
2.32x | 87.4 |
| 2 x 2048 | packed | 2 | 74.2 | 66.3 | 1.12x | 68.7 | 103.9 | 70.4 |
1.48x | 72.8 |
| 2 x 2048 | packed | 4 | 76.2 | 68.0 | 1.12x | 73.2 | 102.6 | 72.4 |
1.42x | 77.7 |
| 4 x 1024 | packed | 1 | 44.0 | 44.0 | 1.00x | 67.3 | 67.5 | 46.5 |
1.45x | 71.6 |
| 4 x 1024 | packed | 2 | 44.4 | 44.7 | 0.99x | 68.2 | 67.9 | 47.3 |
1.44x | 71.8 |

### Unbounded gate (lower_bound=None), BF16 state, explicit
prefill_workspace

| Sequences x tokens | Layout | Heads | GB300 main Cake (us) | GB300
this PR (us) | GB300 speedup | B200 main Cake (us) | B200 this PR (us) |
B200 speedup |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 x 8192 | fixed | 1 | 298.6 | 106.7 | 2.80x | 320.7 | 114.4 | 2.80x |
| 1 x 8192 | fixed | 2 | 299.2 | 111.6 | 2.68x | 320.7 | 119.3 | 2.69x |
| 1 x 8192 | fixed | 4 | 302.0 | 129.4 | 2.33x | 324.0 | 139.2 | 2.33x |
| 1 x 8192 | fixed | 8 | 306.9 | 162.1 | 1.89x | 330.4 | 180.1 | 1.83x |
| 1 x 8192 | fixed | 12 | 324.7 | 196.4 | 1.65x | 349.0 | 209.8 | 1.66x
|
| 1 x 8192 | fixed | 16 | 330.4 | 229.9 | 1.44x | 356.3 | 246.2 | 1.45x
|
| 1 x 8192 | fixed | 24 | 317.3 | 317.0 | 1.00x | 723.3 | 338.4 | 2.14x
|
| 1 x 8192 | fixed | 32 | 319.6 | 319.6 | 1.00x | 722.2 | 341.5 | 2.11x
|
| 1 x 8192 | fixed | 48 | 320.8 | 320.8 | 1.00x | 723.1 | 344.6 | 2.10x
|
| 1 x 8192 | fixed | 64 | 570.3 | 570.3 | 1.00x | 724.2 | 617.5 | 1.17x
|
| 1 x 8192 | fixed | 96 | 678.8 | 678.8 | 1.00x | 726.1 | 726.0 | 1.00x
|
| 1 x 8192 | packed | 1 | 318.1 | 107.1 | 2.97x | 721.9 | 114.5 | 6.31x
|
| 1 x 8192 | packed | 2 | 318.2 | 111.5 | 2.86x | 720.4 | 119.5 | 6.03x
|
| 1 x 8192 | packed | 4 | 321.2 | 129.2 | 2.49x | 719.8 | 139.1 | 5.18x
|
| 1 x 8192 | packed | 8 | 313.2 | 162.5 | 1.93x | 718.5 | 179.9 | 3.99x
|
| 1 x 8192 | packed | 12 | 196.6 | 196.1 | 1.00x | 722.6 | 209.6 | 3.45x
|
| 1 x 8192 | packed | 16 | 318.2 | 229.4 | 1.39x | 720.5 | 245.4 | 2.94x
|
| 1 x 8192 | packed | 24 | 316.9 | 317.1 | 1.00x | 723.4 | 338.5 | 2.14x
|
| 1 x 8192 | packed | 32 | 321.3 | 320.2 | 1.00x | 722.1 | 342.8 | 2.11x
|
| 1 x 8192 | packed | 48 | 321.0 | 321.0 | 1.00x | 723.2 | 344.8 | 2.10x
|
| 1 x 8192 | packed | 64 | 567.7 | 567.7 | 1.00x | 724.3 | 617.5 | 1.17x
|
| 1 x 8192 | packed | 96 | 678.8 | 678.8 | 1.00x | 726.1 | 726.0 | 1.00x
|
| 4 x 2048 | packed | 4 | 111.6 | 113.3 | 0.99x | 191.5 | 119.0 | 1.61x
|
| 4 x 2048 | packed | 16 | 151.2 | 150.2 | 1.01x | 191.1 | 164.0 | 1.17x
|
| 4 x 2048 | packed | 32 | 179.5 | 179.6 | 1.00x | 194.2 | 194.1 | 1.00x
|
| 16 x 512 | packed | 4 | 56.1 | 56.1 | 1.00x | 60.4 | 60.3 | 1.00x |
| 16 x 512 | packed | 16 | 108.4 | 108.3 | 1.00x | 118.0 | 117.9 | 1.00x
|
| 16 x 512 | packed | 32 | 214.1 | 214.0 | 1.00x | 232.1 | 232.0 | 1.00x
|
| 1 x 512 | packed | 8 | 53.6 | 53.6 | 1.00x | 57.6 | 57.6 | 1.00x |
| 1 x 512 | packed | 32 | 54.0 | 53.9 | 1.00x | 57.9 | 57.8 | 1.00x |
| 1 x 2048 | packed | 8 | 104.8 | 86.0 | 1.22x | 189.1 | 94.6 | 2.00x |
| 1 x 2048 | packed | 32 | 107.1 | 107.4 | 1.00x | 189.8 | 116.4 | 1.63x
|
| 1 x 1024 | packed | 8 | 69.7 | 69.7 | 1.00x | 101.5 | 74.8 | 1.36x |
| 1 x 1024 | packed | 32 | 71.6 | 71.6 | 1.00x | 101.8 | 78.0 | 1.30x |
| 2 x 1024 | packed | 32 | 95.4 | 95.4 | 1.00x | 102.5 | 102.5 | 1.00x |
| 4 x 1024 | packed | 8 | 72.7 | 72.7 | 1.00x | 101.6 | 79.2 | 1.28x |
| 1 x 3072 | packed | 16 | 140.8 | 140.8 | 1.00x | 278.5 | 151.8 | 1.84x
|
| 2 x 3072 | packed | 32 | 237.4 | 237.5 | 1.00x | 280.7 | 256.8 | 1.09x
|
| 4 x 3072 | packed | 8 | 143.2 | 143.1 | 1.00x | 279.5 | 154.3 | 1.81x
|
| 1 x 512 | packed | 1 | 56.0 | 56.0 | 1.00x | 59.7 | 59.9 | 1.00x |
| 1 x 512 | packed | 4 | 55.2 | 55.2 | 1.00x | 59.0 | 59.5 | 0.99x |
| 1 x 1024 | packed | 1 | 72.4 | 72.4 | 1.00x | 103.3 | 79.1 | 1.31x |
| 1 x 1024 | packed | 2 | 73.6 | 73.6 | 1.00x | 102.8 | 79.7 | 1.29x |
| 1 x 1024 | packed | 4 | 73.8 | 73.8 | 1.00x | 103.0 | 77.9 | 1.32x |
| 1 x 2048 | packed | 1 | 107.2 | 78.1 | 1.37x | 190.9 | 86.1 | 2.22x |
| 1 x 2048 | packed | 2 | 108.0 | 79.9 | 1.35x | 190.5 | 87.4 | 2.18x |
| 1 x 2048 | packed | 4 | 108.9 | 81.4 | 1.34x | 190.8 | 88.5 | 2.16x |
| 1 x 4096 | packed | 2 | 179.2 | 89.8 | 2.00x | 366.9 | 97.9 | 3.75x |
| 1 x 4096 | packed | 4 | 178.6 | 93.5 | 1.91x | 367.3 | 102.9 | 3.57x |
| 2 x 2048 | packed | 2 | 109.9 | 82.0 | 1.34x | 190.4 | 89.7 | 2.12x |
| 2 x 2048 | packed | 4 | 108.4 | 90.8 | 1.19x | 190.8 | 99.5 | 1.92x |
| 4 x 1024 | packed | 1 | 75.8 | 76.0 | 1.00x | 102.8 | 80.1 | 1.28x |
| 4 x 1024 | packed | 2 | 74.4 | 74.7 | 1.00x | 102.9 | 80.6 | 1.28x |

### Unbounded gate (lower_bound=None), FP32 state pool, explicit
prefill_workspace

| Sequences x tokens | Layout | Heads | GB300 main Cake (us) | GB300
this PR (us) | GB300 speedup | B200 main Cake (us) | B200 this PR (us) |
B200 speedup |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 x 8192 | fixed | 1 | 306.3 | 96.4 | 3.18x | 325.0 | 102.3 | 3.18x |
| 1 x 8192 | fixed | 2 | 306.9 | 99.5 | 3.08x | 323.5 | 106.0 | 3.05x |
| 1 x 8192 | fixed | 4 | 309.3 | 117.4 | 2.63x | 322.5 | 125.8 | 2.56x |
| 1 x 8192 | fixed | 8 | 302.1 | 148.8 | 2.03x | 320.8 | 165.4 | 1.94x |
| 1 x 8192 | fixed | 12 | 183.1 | 181.7 | 1.01x | 196.8 | 195.2 | 1.01x
|
| 1 x 8192 | fixed | 16 | 304.9 | 215.3 | 1.42x | 322.8 | 230.6 | 1.40x
|
| 1 x 8192 | fixed | 24 | 303.0 | 302.7 | 1.00x | 322.8 | 321.6 | 1.00x
|
| 1 x 8192 | fixed | 32 | 303.5 | 303.5 | 1.00x | 324.2 | 324.5 | 1.00x
|
| 1 x 8192 | fixed | 48 | 304.9 | 304.9 | 1.00x | 324.8 | 324.4 | 1.00x
|
| 1 x 8192 | fixed | 64 | 550.0 | 549.9 | 1.00x | 595.4 | 596.5 | 1.00x
|
| 1 x 8192 | fixed | 96 | 604.9 | 605.0 | 1.00x | 649.2 | 648.8 | 1.00x
|
| 1 x 8192 | packed | 1 | 304.6 | 96.3 | 3.16x | 323.0 | 102.2 | 3.16x |
| 1 x 8192 | packed | 2 | 305.2 | 100.0 | 3.05x | 321.5 | 106.8 | 3.01x
|
| 1 x 8192 | packed | 4 | 307.6 | 117.2 | 2.63x | 322.5 | 125.5 | 2.57x
|
| 1 x 8192 | packed | 8 | 303.6 | 148.5 | 2.04x | 318.8 | 165.0 | 1.93x
|
| 1 x 8192 | packed | 12 | 182.7 | 182.1 | 1.00x | 196.4 | 195.0 | 1.01x
|
| 1 x 8192 | packed | 16 | 301.2 | 215.3 | 1.40x | 323.7 | 230.7 | 1.40x
|
| 1 x 8192 | packed | 24 | 300.8 | 302.6 | 0.99x | 321.7 | 321.6 | 1.00x
|
| 1 x 8192 | packed | 32 | 303.6 | 303.5 | 1.00x | 323.5 | 323.6 | 1.00x
|
| 1 x 8192 | packed | 48 | 306.1 | 306.1 | 1.00x | 324.8 | 324.4 | 1.00x
|
| 1 x 8192 | packed | 64 | 549.7 | 549.7 | 1.00x | 595.3 | 596.4 | 1.00x
|
| 1 x 8192 | packed | 96 | 605.0 | 605.0 | 1.00x | 648.9 | 648.8 | 1.00x
|
| 4 x 2048 | packed | 4 | 96.7 | 96.9 | 1.00x | 102.7 | 103.3 | 0.99x |
| 4 x 2048 | packed | 16 | 132.4 | 131.0 | 1.01x | 141.2 | 141.9 | 1.00x
|
| 4 x 2048 | packed | 32 | 162.3 | 162.5 | 1.00x | 176.3 | 176.1 | 1.00x
|
| 16 x 512 | packed | 4 | 52.7 | 52.8 | 1.00x | 56.7 | 56.6 | 1.00x |
| 16 x 512 | packed | 16 | 97.2 | 97.2 | 1.00x | 110.6 | 110.5 | 1.00x |
| 16 x 512 | packed | 32 | 185.8 | 186.2 | 1.00x | 209.5 | 209.7 | 1.00x
|
| 1 x 512 | packed | 8 | 48.3 | 48.0 | 1.01x | 51.8 | 51.6 | 1.00x |
| 1 x 512 | packed | 32 | 48.3 | 48.0 | 1.01x | 51.7 | 51.6 | 1.00x |
| 1 x 2048 | packed | 8 | 93.2 | 73.2 | 1.27x | 97.2 | 79.0 | 1.23x |
| 1 x 2048 | packed | 32 | 92.1 | 92.2 | 1.00x | 98.2 | 98.5 | 1.00x |
| 1 x 1024 | packed | 8 | 56.6 | 56.6 | 1.00x | 60.3 | 59.9 | 1.01x |
| 1 x 1024 | packed | 32 | 56.8 | 56.8 | 1.00x | 60.7 | 60.3 | 1.01x |
| 2 x 1024 | packed | 32 | 85.2 | 85.2 | 1.00x | 90.9 | 91.0 | 1.00x |
| 4 x 1024 | packed | 8 | 57.9 | 57.9 | 1.00x | 61.3 | 60.8 | 1.01x |
| 1 x 3072 | packed | 16 | 128.1 | 128.1 | 1.00x | 135.3 | 135.3 | 1.00x
|
| 2 x 3072 | packed | 32 | 218.8 | 218.9 | 1.00x | 236.2 | 235.9 | 1.00x
|
| 4 x 3072 | packed | 8 | 127.5 | 127.6 | 1.00x | 136.6 | 136.0 | 1.00x
|
| 1 x 512 | packed | 1 | 53.4 | 53.4 | 1.00x | 56.4 | 56.4 | 1.00x |
| 1 x 512 | packed | 4 | 52.8 | 52.8 | 1.00x | 56.0 | 56.2 | 1.00x |
| 1 x 1024 | packed | 1 | 62.8 | 62.6 | 1.00x | 65.5 | 65.7 | 1.00x |
| 1 x 1024 | packed | 2 | 62.1 | 62.1 | 1.00x | 65.9 | 65.9 | 1.00x |
| 1 x 1024 | packed | 4 | 62.8 | 62.8 | 1.00x | 64.3 | 64.6 | 1.00x |
| 1 x 2048 | packed | 1 | 97.5 | 67.2 | 1.45x | 101.5 | 71.7 | 1.42x |
| 1 x 2048 | packed | 2 | 97.2 | 68.6 | 1.42x | 103.3 | 72.9 | 1.42x |
| 1 x 2048 | packed | 4 | 97.2 | 69.5 | 1.40x | 101.2 | 74.5 | 1.36x |
| 1 x 4096 | packed | 2 | 167.9 | 78.6 | 2.14x | 177.5 | 83.9 | 2.11x |
| 1 x 4096 | packed | 4 | 167.2 | 82.2 | 2.03x | 174.1 | 88.5 | 1.97x |
| 2 x 2048 | packed | 2 | 97.0 | 69.1 | 1.40x | 101.2 | 74.4 | 1.36x |
| 2 x 2048 | packed | 4 | 95.6 | 77.5 | 1.23x | 102.0 | 83.8 | 1.22x |
| 4 x 1024 | packed | 1 | 62.1 | 62.2 | 1.00x | 63.6 | 64.1 | 0.99x |
| 4 x 1024 | packed | 2 | 60.5 | 60.7 | 1.00x | 64.1 | 64.5 | 0.99x |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* Expanded prepared KDA execution to additional supported GPU
architectures for eligible BF16- and FP32-state workloads.
* Improved route selection for affine workloads, including bounded
FP32-state calls and certain small-head-count cases.
  * Improved handling of offset beta data in eligible BF16 workloads.

* **Documentation**
* Updated Cake eligibility guidance and performance information for
supported routes.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [5700376](https://github.com/flashinfer-ai/flashinfer/commit/5700376e2ea0682e317b7481d3bb64d465686ea3)

- **作者**: Mingyang Wang
- **时间**: 2026-12-08T20:06:44Z
- **提交信息**: Update FMHA v2 license notices (#10517)

<!-- .github/pull_request_template.md -->

## 📌 Description

Align 60 FMHA v2 header notices with the Apache-2.0 terms in
[TensorRT-LLM #8807](https://github.com/NVIDIA/TensorRT-LLM/pull/8807).
Follow [TensorRT-LLM
#9881](https://github.com/NVIDIA/TensorRT-LLM/pull/9881) for generated
source notices, including Jinja-rendered CUDA, API and cubin headers,
the generated Makefile, and the traits utility. The FMHA code and
generated payloads stay the same.

Update `csrc/cudnn_sdpa_utils.h` to Apache-2.0 with NVIDIA cuDNN
attribution, retaining the TensorRT-LLM attribution for the adapted TMA
helpers.

Use `BSD-3-Clause AND Apache-2.0` for
`flashinfer/cute_dsl/attention/fmha/sm120/fmha_prefill_fp8_tma.py`. The
original NVIDIA implementation retains BSD-3-Clause, and the FlashInfer
modifications use Apache-2.0. Include the full BSD-3-Clause terms in
`LICENSE.sm120-fp8-prefill.txt`.

AI assistance was used for source comparison, patch preparation, and
verification.

## 🔍 Related Issues

Part of
[#9551](https://github.com/flashinfer-ai/flashinfer/issues/9551).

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

Local validation passed. Compared the C++ below all 60 notices byte for
byte with the base. Rendered 168 sampled outputs for each
`GENERATE_CU_TRTLLM` setting (unset, false, true), including all four
Jinja templates. All 504 samples carried Apache-2.0 notices, and the
generated source outside the leading notices and adjacent blank lines
matched the base. Changed-file pre-commit and whitespace checks passed.
The cuDNN SDPA header body below the notice also matches the base byte
for byte. For the SM120 update, the Python syntax tree is unchanged, and
the new BSD text matches the existing project form and is included by
the package license-file pattern.

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: none (CPU-only source checks)
- CUDA Toolkit: none
- Environment variables: <!-- e.g.
FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1; none -->
- Optional packages that must be installed for the tests to run rather
than skip:
<!-- e.g. nvidia-cudnn-frontend>=1.32.0, cupti-python, mpi4py; none -->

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

The SM120 notice states which terms apply to the original NVIDIA
implementation and the FlashInfer modifications.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
* Updated licensing and copyright notices across attention components,
including Apache 2.0 terms and FlashInfer modification attribution.
* Clarified the BSD-3-Clause and Apache 2.0 licensing for the SM120 FP8
prefill component and added its BSD license text.
  * Standardized license notices in generated attention-kernel outputs.
  * No runtime behavior changes are included.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [a1bd14a](https://github.com/flashinfer-ai/flashinfer/commit/a1bd14ae23af4f88c6331eb2fb91e8732599db03)

- **作者**: eigen
- **时间**: 2026-12-08T19:09:49Z
- **提交信息**: perf(cake_gdp): probe every head's gates for whole-sequence dual tables on sm_100a and sm_103a prefill (#10472)

The Cake `chunk_gated_delta_product` prefill (`backend="cake"`) has four
state forms. One uses a dense FP32 state. The other three use state
pools (`state_indices`, with `output_state_indices` write slots) that
hold FP32, BF16 or FP16 state. This PR changes the sm_100a and sm_103a
prefill. It builds on #10449 and should be merged after it.

Some calls use a dual table, which plans the longest sequence in the
batch whole. Before this PR, each head in these calls picked its own
layout from its own gates. When half the heads decayed slowly and half
decayed fast, this per-head choice was slow. Now the alternate program
checks the gates of every head on the GPU at the start of its grid. A
head can stay slow-decaying throughout. In that case, every head runs
its slow-gate rows if every head is slow or if the table's load model
says the per-head layout is slower. Only tables where the load model can
force that layout carry the check. Other tables skip it, so short calls
do not pay for it. For example, the 80-head 4096-token classes keep the
check, and the 24-head class does not.

The first baseline is the previous Cake (`backend="cake"` at #10449,
a0fe631a8). Against it, the gain is on mixed gates with `mixh` for
A_H80_L4096 workloads. Over the 147 target workloads, the geomean
speedup with `mixh` is 1.011× on both B200 and GB300. The maximum is
1.319× on B200 and 1.306× on GB300, both on A_H80_L4096_d8. Over the 40
additional workloads, the `mixh` maximum is 1.484× on B200 and 1.491× on
GB300, both on A_H80_L4096_d32. With `gfi`, `gmid`, `gslow` and `mixa`,
the geomean over the target workloads is 0.997–1.002× on both GPUs.
Other workloads are within about ±3 % of the previous Cake. Over all
gates and all 187 workloads, the minimum is 0.970× on B200 (`gmid`,
A_H80_L65536_d4, target). On GB300 it is 0.980× (`mixa`,
A_H24_L1024_d64, target).

The second baseline is FlashInfer's `backend="cudnn"`, using the faster
of cuDNN 9.24.0 and 9.28.1 for each workload. Over the 147 target
workloads, the geomean speedup against it on B200 and GB300 is:

- `gfi`: 1.955× and 1.891×
- `gmid`: 1.842× and 1.801×
- `gslow`: 1.454× and 1.409×
- `mixh`: 1.404× and 1.353×
- `mixa`: 1.429× and 1.399×

With `gfi` and `gmid`, no target workload is slower than cuDNN. The
minimum is 1.088× on B200 and 1.078× on GB300 with `gfi`, and 1.125× and
1.111× with `gmid`. Some target workloads are slower than cuDNN:

- `gslow`: 1 on B200 (minimum 0.980×) and 2 on GB300 (minimum 0.981×)
- `mixh`: 5 on each GPU (minimum 0.833× on B200 and 0.831× on GB300)
- `mixa`: 1 on B200 (minimum 0.991×) and 2 on GB300 (minimum 0.952×)

Over the 40 additional workloads, the geomean against cuDNN is
1.29–1.93×, depending on the gate and GPU. No additional workload is
slower than cuDNN on either GPU. Across all five gates and 187
workloads, 7 rows on B200 and 9 on GB300 are slower than cuDNN with this
PR. With the previous Cake (#10449), the counts were 14 and 16. Every
row that is slower than cuDNN with this PR was also slower with the
previous Cake.

Cake also ships the gated delta product prefill on sm_90a and the gated
delta product decode on sm_90a, sm_100a, sm_103a and sm_107a; this PR's
changes are on sm_100a and sm_103a.

## Performance

NVIDIA B200 (sm_100a, 148 SMs) and NVIDIA GB300 (sm_103a, 152 SMs),
PyTorch 2.14.1+cu130 (CUDA runtime 13.0), kernels JIT-compiled with the
CUDA 13.4 toolkit, cuDNN 9.24.0 and 9.28.1 with cudnn-frontend 1.34.0,
and nvidia-cutlass-dsl 4.8.1. The settings are dense FP32 state,
`num_householder = 3`, pre-normalized q/k, bf16 q/k/v and output, K =
128 and V = 64. Each run times 320 CUDA-graph replays with warm L2, in
blocks of 8 replays per event pair. Each Cake latency is the median over
6 runs on 4 GPUs. Each cuDNN latency is the median over 3 runs per
version, and the cuDNN column shows the faster version for each
workload. Previous Cake is `backend="cake"` at #10449 (a0fe631a8).
Speedup = baseline latency / new latency, computed from the latencies in
the same row (> 1 means this PR is faster).

A_H{H}\_L{L}\_d{n} has H heads, n one-token sequences and one long
sequence of L tokens. For L = 65536, the long sequence has 65536 − n
tokens, so the total is 65536. B_H{H} is one 65536-token sequence.
C_H{H} is two sequences of 36864 and 28672 tokens.

Gates are g = exp(−softplus(0.5·x − b)) with x ~ N(0, 1). `gfi` uses b =
2 and `gmid` uses b = 4. `gslow` uses b = 6, which gives gates close to
1 and slow decay. With `mixh`, heads [0, H/2) use `gfi` and heads [H/2,
H) use `gslow`, both from the same x. With `mixa`, even heads use `gfi`
and odd heads use `gslow`. There is one table each for `gfi`, `gslow`,
`mixh` and `mixa`, covering the 147 target workloads. Each table gives
the cuDNN, previous Cake and new Cake latencies in µs for each GPU. It
also gives the speedup against cuDNN and against the previous Cake.
`gmid` and the 40 additional workloads appear only in the summary
numbers above.

### Gate `gfi`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|226.8|112.9|112.9|2.009|1.000|210.3|100.6|100.6|2.091|1.001|

|A_H10_L16384_d1|232.7|113.2|113.2|2.057|1.000|219.7|100.7|100.7|2.182|1.000|

|A_H10_L16384_d15|199.9|107.1|107.5|1.860|0.996|186.4|97.7|97.6|1.911|1.001|

|A_H10_L16384_d4|223.2|113.0|113.7|1.963|0.994|244.5|100.6|100.7|2.429|0.999|

|A_H10_L16384_d8|233.7|107.1|107.7|2.171|0.995|196.9|93.9|94.0|2.094|0.998|

|A_H10_L32768_d0|384.7|193.5|193.5|1.988|1.000|354.1|176.3|176.0|2.012|1.002|

|A_H10_L32768_d1|404.4|193.7|194.1|2.083|0.998|382.2|176.8|176.7|2.163|1.000|

|A_H10_L32768_d15|1097.6|191.3|192.2|5.711|0.995|1033.6|169.3|169.4|6.100|0.999|

|A_H10_L32768_d4|1057.2|188.7|190.2|5.558|0.992|426.3|168.7|169.1|2.521|0.998|

|A_H10_L32768_d8|1058.2|189.2|190.1|5.567|0.995|994.4|169.1|169.1|5.881|1.000|

|A_H10_L65536_d0|728.4|360.8|357.7|2.036|1.009|641.9|311.7|311.2|2.063|1.002|

|A_H10_L65536_d1|766.5|363.1|363.7|2.107|0.998|699.9|311.5|311.8|2.244|0.999|

|A_H10_L65536_d15|1235.0|358.5|360.5|3.426|0.994|1119.0|311.5|311.9|3.588|0.999|

|A_H10_L65536_d4|1196.6|359.8|361.3|3.312|0.996|795.3|311.2|311.7|2.551|0.998|

|A_H10_L65536_d8|1194.9|358.6|359.0|3.328|0.999|1087.2|311.4|311.8|3.487|0.999|
|A_H10_L8192_d0|143.9|68.5|68.5|2.099|0.999|133.3|65.6|65.6|2.032|0.999|
|A_H10_L8192_d1|145.7|69.1|68.9|2.115|1.003|137.3|65.5|65.7|2.091|0.998|

|A_H10_L8192_d15|139.5|63.7|63.7|2.189|1.000|129.4|59.6|59.7|2.166|0.997|
|A_H10_L8192_d4|141.6|69.2|69.5|2.037|0.996|130.9|65.9|65.9|1.987|1.000|
|A_H10_L8192_d8|141.6|62.9|63.1|2.243|0.997|132.9|59.6|59.7|2.226|0.998|
|A_H20_L1024_d1|76.0|33.3|33.3|2.285|1.000|70.2|32.8|32.8|2.144|1.003|
|A_H20_L1024_d16|70.7|41.5|41.5|1.704|1.000|67.0|41.0|41.0|1.631|1.000|
|A_H20_L1024_d32|89.5|51.8|51.8|1.729|1.001|83.3|47.3|47.3|1.762|1.001|
|A_H20_L1024_d4|85.6|35.1|35.1|2.442|1.000|80.2|32.9|32.9|2.441|1.000|

|A_H20_L1024_d64|136.4|82.4|82.3|1.658|1.002|126.8|77.9|77.9|1.628|1.000|

|A_H20_L16384_d0|380.5|192.8|193.0|1.971|0.999|360.7|186.0|185.5|1.944|1.003|

|A_H20_L16384_d1|477.6|187.4|188.0|2.540|0.997|449.7|179.9|179.1|2.511|1.004|

|A_H20_L16384_d15|372.2|187.2|188.0|1.980|0.996|338.2|186.0|184.8|1.830|1.006|

|A_H20_L16384_d4|1216.1|186.9|189.2|6.428|0.988|439.1|180.3|179.2|2.450|1.006|

|A_H20_L16384_d8|364.8|187.1|188.2|1.939|0.995|291.0|180.9|179.1|1.625|1.010|
|A_H20_L2048_d16|84.2|52.5|53.1|1.586|0.988|79.1|49.5|49.5|1.597|1.000|

|A_H20_L2048_d32|106.5|70.6|71.0|1.499|0.994|101.5|66.4|65.9|1.539|1.007|

|A_H20_L32768_d0|715.1|355.6|355.6|2.011|1.000|665.4|332.7|329.8|2.018|1.009|

|A_H20_L32768_d1|925.0|358.1|357.3|2.589|1.002|843.6|331.6|329.4|2.561|1.007|

|A_H20_L32768_d15|1196.6|355.6|355.9|3.362|0.999|1085.7|332.6|330.1|3.289|1.008|

|A_H20_L32768_d4|1148.1|358.7|358.3|3.204|1.001|1048.2|332.9|329.9|3.177|1.009|

|A_H20_L32768_d8|1169.3|356.6|356.6|3.279|1.000|1064.8|332.5|330.1|3.225|1.007|

|A_H20_L65536_d0|1502.9|730.1|728.5|2.063|1.002|1266.7|619.7|614.1|2.063|1.009|

|A_H20_L65536_d1|1981.4|724.4|726.7|2.727|0.997|1629.9|619.0|613.9|2.655|1.008|

|A_H20_L65536_d15|1625.2|740.8|744.6|2.183|0.995|1352.5|620.1|614.2|2.202|1.010|

|A_H20_L65536_d4|1549.7|727.5|727.7|2.130|1.000|1313.0|620.7|613.6|2.140|1.012|

|A_H20_L65536_d8|1600.5|738.1|737.3|2.171|1.001|1330.3|620.2|613.2|2.169|1.011|

|A_H20_L8192_d0|223.2|113.0|113.2|1.973|0.999|211.3|108.9|109.2|1.936|0.998|

|A_H20_L8192_d1|264.6|113.7|113.7|2.328|1.000|249.8|108.4|108.7|2.299|0.997|

|A_H20_L8192_d15|201.5|112.2|112.5|1.791|0.997|183.8|101.6|101.8|1.806|0.998|

|A_H20_L8192_d4|206.5|106.9|107.5|1.920|0.994|242.5|102.0|101.4|2.392|1.006|

|A_H20_L8192_d8|197.4|107.5|107.6|1.833|0.999|161.4|101.4|101.5|1.591|1.000|
|A_H24_L1024_d1|76.3|34.8|34.9|2.183|0.996|71.8|32.9|32.9|2.184|1.000|
|A_H24_L1024_d16|79.9|43.3|43.3|1.846|1.000|74.1|41.0|41.0|1.805|1.000|
|A_H24_L1024_d2|88.3|35.1|35.1|2.518|1.000|82.3|32.9|33.0|2.495|0.999|
|A_H24_L1024_d32|100.6|59.1|59.3|1.698|0.997|94.5|55.6|55.6|1.699|1.000|
|A_H24_L1024_d4|91.6|35.1|35.1|2.613|1.000|86.4|33.0|33.0|2.617|1.000|

|A_H24_L1024_d64|153.9|96.0|96.3|1.598|0.997|143.7|88.6|88.5|1.624|1.001|
|A_H24_L1024_d8|100.6|35.1|35.1|2.869|1.000|94.4|41.1|41.0|2.300|1.001|

|A_H24_L16384_d0|447.6|228.3|228.5|1.959|0.999|410.2|209.9|209.7|1.956|1.001|
|A_H24_L2048_d1|100.6|49.4|49.5|2.033|0.999|92.8|47.3|47.4|1.955|0.997|
|A_H24_L2048_d16|95.0|56.6|56.7|1.675|0.998|89.4|53.7|53.4|1.673|1.006|
|A_H24_L2048_d2|125.2|52.9|53.3|2.348|0.992|116.8|41.4|41.4|2.824|1.001|

|A_H24_L2048_d32|117.1|88.9|88.8|1.319|1.001|108.9|83.8|83.9|1.298|0.999|
|A_H24_L2048_d4|112.4|52.9|53.1|2.118|0.996|104.8|49.5|49.5|2.117|1.000|
|A_H24_L2048_d8|173.1|53.5|53.5|3.234|1.000|161.9|49.6|49.7|3.259|0.998|

|A_H24_L32768_d0|878.8|437.6|441.6|1.990|0.991|766.9|377.8|377.5|2.032|1.001|
|A_H24_L4096_d1|163.5|78.7|78.7|2.078|1.001|153.7|75.9|75.8|2.028|1.001|

|A_H24_L4096_d16|123.1|89.1|89.7|1.372|0.993|114.8|84.4|84.6|1.357|0.998|
|A_H24_L4096_d2|200.2|72.1|72.4|2.763|0.996|184.9|68.7|68.1|2.715|1.009|
|A_H24_L4096_d4|151.5|72.2|72.4|2.094|0.997|139.7|68.2|68.4|2.041|0.997|
|A_H24_L4096_d8|319.1|79.9|79.7|4.002|1.002|296.4|70.0|69.9|4.241|1.002|

|A_H24_L8192_d0|248.1|123.2|122.9|2.019|1.003|234.7|116.9|116.8|2.010|1.001|
|A_H40_L1024_d1|88.8|43.3|43.3|2.053|1.000|84.0|41.3|41.3|2.035|1.000|
|A_H40_L1024_d16|106.8|63.7|64.0|1.668|0.996|98.6|60.0|60.2|1.637|0.996|
|A_H40_L1024_d2|102.9|43.3|43.3|2.379|1.000|96.3|41.3|41.3|2.333|1.000|
|A_H40_L1024_d4|100.6|52.0|52.2|1.927|0.995|93.3|49.4|49.5|1.885|0.998|
|A_H40_L1024_d8|84.5|52.6|52.6|1.606|1.000|78.4|49.5|49.5|1.584|1.000|

|A_H40_L16384_d0|806.4|352.0|350.9|2.298|1.003|730.2|308.3|308.9|2.364|0.998|

|A_H40_L16384_d1|450.9|353.5|352.2|1.280|1.004|399.3|308.7|308.7|1.294|1.000|

|A_H40_L16384_d15|714.2|382.2|382.6|1.867|0.999|628.2|337.1|337.8|1.860|0.998|

|A_H40_L16384_d4|580.3|359.4|362.1|1.603|0.992|451.8|314.2|314.6|1.436|0.999|

|A_H40_L16384_d8|692.9|366.1|366.5|1.891|0.999|600.1|323.3|323.1|1.857|1.000|
|A_H40_L2048_d1|185.3|71.9|72.2|2.567|0.996|170.1|67.7|67.9|2.504|0.997|

|A_H40_L2048_d16|134.7|89.3|89.2|1.509|1.001|121.0|84.5|84.3|1.435|1.002|
|A_H40_L2048_d2|135.2|71.8|71.9|1.879|0.998|123.7|67.8|67.9|1.822|0.999|
|A_H40_L2048_d4|175.9|71.9|71.9|2.445|1.000|170.1|67.9|68.0|2.501|0.999|
|A_H40_L2048_d8|120.6|88.8|89.1|1.353|0.997|113.8|84.2|84.3|1.349|0.999|

|A_H40_L32768_d0|1677.4|717.7|719.9|2.330|0.997|1406.0|599.1|599.1|2.347|1.000|

|A_H40_L32768_d1|1709.1|715.2|720.3|2.373|0.993|1440.8|598.9|599.1|2.405|1.000|

|A_H40_L32768_d15|1795.3|738.5|737.8|2.433|1.001|1515.3|627.7|627.5|2.415|1.000|

|A_H40_L32768_d4|1733.1|718.5|722.8|2.398|0.994|1463.6|604.3|604.0|2.423|1.000|

|A_H40_L32768_d8|1726.2|727.2|729.7|2.366|0.997|1467.0|612.4|612.5|2.395|1.000|

|A_H40_L4096_d1|176.1|116.3|116.5|1.511|0.998|162.1|109.3|109.5|1.481|0.999|

|A_H40_L4096_d16|209.2|123.1|123.7|1.691|0.995|192.4|116.3|115.4|1.667|1.008|

|A_H40_L4096_d2|199.7|116.9|117.0|1.707|0.999|179.7|109.9|109.4|1.642|1.004|

|A_H40_L4096_d4|319.7|116.3|116.9|2.735|0.995|142.4|110.7|110.6|1.288|1.001|

|A_H40_L4096_d8|196.9|116.4|116.9|1.684|0.995|180.8|110.4|109.6|1.650|1.007|

|A_H40_L65536_d0|3386.6|1431.5|1446.2|2.342|0.990|2765.0|1179.0|1177.5|2.348|1.001|

|A_H40_L65536_d1|3446.4|1419.6|1437.0|2.398|0.988|2803.0|1179.6|1178.4|2.379|1.001|

|A_H40_L65536_d15|3491.0|1450.9|1457.7|2.395|0.995|2877.1|1212.3|1210.6|2.377|1.001|

|A_H40_L65536_d4|3456.5|1428.0|1437.8|2.404|0.993|2825.3|1185.4|1185.4|2.383|1.000|

|A_H40_L65536_d8|3462.4|1430.5|1445.5|2.395|0.990|2829.9|1195.1|1194.3|2.369|1.001|

|A_H40_L8192_d0|412.0|208.0|207.7|1.983|1.001|389.1|198.5|196.8|1.977|1.009|

|A_H40_L8192_d1|242.2|208.0|208.5|1.162|0.998|224.3|198.1|197.6|1.135|1.003|

|A_H40_L8192_d15|360.3|214.2|215.6|1.671|0.994|330.5|198.1|196.9|1.678|1.006|

|A_H40_L8192_d4|622.5|207.9|209.2|2.976|0.994|236.2|197.6|197.3|1.198|1.002|

|A_H40_L8192_d8|345.0|208.1|208.9|1.651|0.996|313.3|198.4|197.8|1.584|1.003|
|A_H80_L1024_d1|104.7|82.2|82.4|1.270|0.998|97.9|78.6|78.6|1.245|1.000|

|A_H80_L1024_d16|170.2|111.5|111.6|1.525|0.999|157.5|104.7|104.8|1.503|0.999|
|A_H80_L1024_d2|105.2|83.6|83.3|1.263|1.003|98.5|82.1|82.1|1.200|0.999|
|A_H80_L1024_d4|123.4|83.3|83.5|1.477|0.998|113.5|79.5|79.4|1.430|1.002|
|A_H80_L1024_d8|134.1|83.3|84.0|1.598|0.992|125.9|79.1|79.1|1.592|1.000|

|A_H80_L16384_d0|829.2|708.3|704.6|1.177|1.005|709.8|600.4|600.1|1.183|1.000|

|A_H80_L16384_d1|892.1|705.3|709.4|1.257|0.994|758.2|601.3|600.9|1.262|1.001|

|A_H80_L16384_d15|1370.8|755.7|758.0|1.808|0.997|1149.0|656.2|656.0|1.752|1.000|

|A_H80_L16384_d4|1346.9|707.8|714.5|1.885|0.991|1109.8|612.5|613.6|1.809|0.998|

|A_H80_L16384_d8|1332.5|720.1|723.7|1.841|0.995|1123.2|629.7|628.7|1.787|1.002|

|A_H80_L2048_d1|187.1|155.1|154.5|1.211|1.004|172.5|147.7|148.5|1.162|0.995|

|A_H80_L2048_d16|237.2|154.5|155.3|1.528|0.995|212.9|146.6|146.4|1.454|1.001|

|A_H80_L2048_d2|178.4|156.8|157.1|1.136|0.998|164.8|149.5|149.3|1.104|1.001|

|A_H80_L2048_d4|196.6|154.4|154.5|1.273|1.000|177.5|146.1|146.1|1.215|1.000|

|A_H80_L2048_d8|209.3|154.4|155.3|1.348|0.995|188.1|146.2|146.1|1.288|1.001|

|A_H80_L32768_d0|1619.1|1439.5|1444.9|1.121|0.996|1305.3|1171.5|1172.0|1.114|1.000|

|A_H80_L32768_d1|1743.2|1427.9|1436.6|1.213|0.994|1408.0|1176.3|1175.9|1.197|1.000|

|A_H80_L32768_d15|2738.7|1436.6|1471.0|1.862|0.977|2209.2|1232.1|1233.1|1.792|0.999|

|A_H80_L32768_d4|2715.6|1392.4|1420.4|1.912|0.980|2163.9|1185.3|1185.5|1.825|1.000|

|A_H80_L32768_d8|2721.3|1392.1|1426.5|1.908|0.976|2187.9|1200.8|1201.7|1.821|0.999|

|A_H80_L4096_d0|246.1|218.4|221.5|1.111|0.986|228.3|206.8|209.3|1.091|0.988|

|A_H80_L4096_d1|298.9|219.3|223.2|1.339|0.983|273.6|208.5|209.3|1.307|0.996|

|A_H80_L4096_d16|386.2|243.7|247.4|1.561|0.985|344.7|225.4|228.7|1.507|0.986|

|A_H80_L4096_d2|322.2|218.2|222.8|1.446|0.979|298.7|208.1|210.4|1.420|0.989|

|A_H80_L4096_d4|343.2|219.4|222.1|1.545|0.988|308.4|208.2|210.8|1.463|0.988|

|A_H80_L4096_d8|355.5|218.1|221.8|1.603|0.984|322.3|207.0|209.4|1.539|0.989|

|A_H80_L65536_d0|3143.8|2906.4|2890.8|1.088|1.005|2502.2|2320.1|2320.8|1.078|1.000|

|A_H80_L65536_d1|3339.0|2917.8|2886.9|1.157|1.011|2616.8|2320.3|2320.9|1.127|1.000|

|A_H80_L65536_d15|5351.1|2948.9|2896.2|1.848|1.018|4341.2|2378.0|2378.7|1.825|1.000|

|A_H80_L65536_d4|5324.1|2878.6|2840.4|1.874|1.013|4282.3|2333.2|2332.8|1.836|1.000|

|A_H80_L65536_d8|5354.0|2866.8|2798.3|1.913|1.024|4311.4|2349.6|2349.9|1.835|1.000|

|A_H80_L8192_d0|444.9|348.9|349.2|1.274|0.999|395.7|310.1|310.5|1.274|0.999|

|A_H80_L8192_d1|495.5|353.4|352.1|1.407|1.004|438.8|313.8|313.5|1.400|1.001|

|A_H80_L8192_d15|705.5|415.6|417.4|1.690|0.996|609.0|370.1|370.5|1.643|0.999|

|A_H80_L8192_d4|667.0|369.2|369.3|1.806|1.000|575.8|323.0|323.0|1.783|1.000|

|A_H80_L8192_d8|678.3|383.5|383.9|1.767|0.999|589.3|339.8|339.5|1.736|1.001|
|B_H10|762.0|377.6|379.5|2.008|0.995|641.7|311.6|311.1|2.063|1.002|
|B_H20|1526.7|744.9|741.6|2.059|1.004|1266.6|618.7|614.7|2.061|1.007|

|B_H40|3369.6|1430.6|1444.3|2.333|0.991|2765.5|1178.8|1178.6|2.347|1.000|

|B_H80|3172.6|2925.2|2908.6|1.091|1.006|2502.1|2320.5|2320.7|1.078|1.000|
|C_H10|781.4|369.1|368.6|2.120|1.001|671.3|314.9|316.0|2.124|0.996|
|C_H20|1803.6|695.1|696.7|2.589|0.998|1546.2|608.0|607.8|2.544|1.000|

|C_H40|1659.5|1450.7|1453.8|1.142|0.998|1346.3|1165.2|1164.8|1.156|1.000|

|C_H80|3217.9|2869.7|2863.8|1.124|1.002|2612.3|2292.8|2292.8|1.139|1.000|

### Gate `gslow`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|227.3|217.6|217.5|1.045|1.000|210.4|199.8|200.1|1.051|0.998|

|A_H10_L16384_d1|233.3|217.1|217.6|1.072|0.998|219.7|201.5|201.6|1.090|0.999|

|A_H10_L16384_d15|1222.0|378.9|379.0|3.225|1.000|1122.3|355.1|355.0|3.161|1.000|

|A_H10_L16384_d4|1221.3|225.0|225.0|5.427|1.000|244.4|217.5|217.6|1.123|0.999|

|A_H10_L16384_d8|1231.0|377.9|377.8|3.258|1.000|1131.6|353.8|354.0|3.197|0.999|

|A_H10_L32768_d0|386.8|377.6|377.5|1.025|1.000|354.6|349.0|349.2|1.015|0.999|

|A_H10_L32768_d1|406.8|390.7|390.9|1.041|1.000|382.4|353.5|353.4|1.082|1.000|

|A_H10_L32768_d15|1098.8|466.9|469.1|2.342|0.995|1033.6|436.2|436.1|2.370|1.000|

|A_H10_L32768_d4|1059.9|461.0|462.2|2.293|0.997|426.4|434.9|434.9|0.981|1.000|

|A_H10_L32768_d8|1061.8|457.5|458.7|2.315|0.997|994.4|434.9|434.9|2.286|1.000|

|A_H10_L65536_d0|718.5|642.3|644.5|1.115|0.997|642.7|587.2|586.9|1.095|1.001|

|A_H10_L65536_d1|755.6|642.5|643.3|1.175|0.999|700.0|586.7|586.3|1.194|1.001|

|A_H10_L65536_d15|1213.1|641.1|641.1|1.892|1.000|1119.5|587.8|588.0|1.904|1.000|

|A_H10_L65536_d4|1166.4|639.3|641.9|1.817|0.996|795.7|584.9|585.1|1.360|1.000|

|A_H10_L65536_d8|1176.6|637.7|639.7|1.839|0.997|1087.7|587.0|587.1|1.853|1.000|

|A_H10_L8192_d0|143.9|138.9|139.1|1.034|0.999|133.4|123.3|123.2|1.082|1.001|

|A_H10_L8192_d1|145.7|138.0|138.6|1.051|0.995|137.3|123.5|123.1|1.115|1.003|

|A_H10_L8192_d15|622.1|325.6|325.8|1.910|0.999|571.5|315.6|315.4|1.812|1.001|

|A_H10_L8192_d4|634.8|141.2|140.9|4.504|1.002|583.5|131.2|130.6|4.468|1.005|

|A_H10_L8192_d8|634.0|330.4|330.6|1.918|0.999|583.3|316.5|316.8|1.842|0.999|
|A_H20_L1024_d1|108.8|80.1|80.1|1.358|1.000|100.7|76.1|76.1|1.324|1.000|
|A_H20_L1024_d16|106.8|86.4|86.3|1.237|1.001|98.5|76.1|76.1|1.294|1.000|

|A_H20_L1024_d32|119.8|80.3|80.4|1.490|0.998|106.8|88.5|89.3|1.197|0.992|
|A_H20_L1024_d4|119.3|80.1|80.1|1.489|1.000|112.0|76.1|76.1|1.471|1.000|

|A_H20_L1024_d64|148.5|82.3|82.4|1.801|0.998|128.7|78.1|77.8|1.655|1.004|

|A_H20_L16384_d0|381.8|362.0|361.7|1.056|1.001|360.9|350.5|350.6|1.029|1.000|

|A_H20_L16384_d1|478.6|469.0|468.3|1.022|1.001|449.7|421.5|420.3|1.070|1.003|

|A_H20_L16384_d15|626.3|471.3|471.4|1.329|1.000|580.9|432.8|430.9|1.348|1.004|

|A_H20_L16384_d4|1216.1|468.1|468.4|2.596|0.999|1121.1|421.7|419.8|2.671|1.005|

|A_H20_L16384_d8|1213.4|468.9|468.3|2.591|1.001|1109.0|428.4|427.1|2.597|1.003|

|A_H20_L2048_d16|178.7|151.8|151.8|1.177|1.000|164.2|143.4|143.5|1.144|1.000|

|A_H20_L2048_d32|195.3|154.1|153.9|1.269|1.001|174.9|145.1|144.6|1.210|1.004|

|A_H20_L32768_d0|704.5|636.2|635.7|1.108|1.001|665.7|588.4|586.6|1.135|1.003|

|A_H20_L32768_d1|898.2|637.6|637.0|1.410|1.001|844.0|589.7|587.3|1.437|1.004|

|A_H20_L32768_d15|1161.0|638.3|637.9|1.820|1.001|1085.8|589.7|586.9|1.850|1.005|

|A_H20_L32768_d4|1118.5|637.7|637.2|1.755|1.001|1048.5|590.0|588.0|1.783|1.003|

|A_H20_L32768_d8|1137.9|639.6|640.3|1.777|0.999|1065.0|588.7|585.9|1.818|1.005|

|A_H20_L65536_d0|1485.8|1030.8|1034.8|1.436|0.996|1267.1|903.6|896.5|1.413|1.008|

|A_H20_L65536_d1|1941.4|1017.4|1018.9|1.905|0.999|1630.0|903.6|897.0|1.817|1.007|

|A_H20_L65536_d15|1594.5|1041.8|1046.7|1.523|0.995|1352.7|904.9|897.5|1.507|1.008|

|A_H20_L65536_d4|1532.5|1030.0|1028.0|1.491|1.002|1313.1|904.9|897.1|1.464|1.009|

|A_H20_L65536_d8|1579.4|1033.1|1033.1|1.529|1.000|1330.0|904.0|898.4|1.480|1.006|

|A_H20_L8192_d0|223.7|205.1|205.1|1.091|1.000|211.4|197.5|197.5|1.071|1.000|

|A_H20_L8192_d1|264.7|206.7|207.0|1.279|0.999|250.1|197.6|197.5|1.266|1.000|

|A_H20_L8192_d15|584.2|379.2|379.3|1.540|1.000|534.1|360.3|360.5|1.481|0.999|

|A_H20_L8192_d4|572.7|376.6|376.5|1.521|1.000|578.4|358.6|358.4|1.614|1.001|

|A_H20_L8192_d8|616.8|378.7|378.7|1.629|1.000|564.6|363.7|363.7|1.552|1.000|
|A_H24_L1024_d1|108.8|80.1|80.1|1.358|1.000|101.1|76.1|76.1|1.328|1.000|

|A_H24_L1024_d16|107.0|80.3|80.4|1.331|0.999|100.7|76.1|76.1|1.323|1.000|
|A_H24_L1024_d2|113.8|80.1|80.1|1.420|1.000|106.7|76.1|76.1|1.402|1.000|

|A_H24_L1024_d32|121.3|94.5|94.5|1.285|1.000|115.3|88.4|88.4|1.305|1.000|
|A_H24_L1024_d4|119.3|80.1|80.1|1.489|1.000|112.8|76.1|76.1|1.483|1.000|

|A_H24_L1024_d64|152.2|96.3|96.1|1.583|1.002|146.0|88.8|89.3|1.635|0.995|
|A_H24_L1024_d8|100.6|80.1|80.1|1.256|1.000|94.4|76.1|76.1|1.240|1.000|

|A_H24_L16384_d0|476.9|450.4|450.1|1.060|1.001|410.3|393.8|393.3|1.043|1.001|
|A_H24_L2048_d1|181.5|86.8|87.3|2.079|0.994|168.3|84.0|84.1|2.001|0.999|

|A_H24_L2048_d16|181.8|160.0|160.0|1.136|1.000|168.8|149.9|150.3|1.123|0.997|

|A_H24_L2048_d2|186.9|151.1|150.9|1.238|1.001|172.5|145.0|145.5|1.185|0.996|

|A_H24_L2048_d32|196.1|154.6|154.8|1.267|0.999|183.8|146.2|145.4|1.264|1.005|

|A_H24_L2048_d4|193.0|150.7|151.2|1.277|0.997|178.9|143.0|143.1|1.250|0.999|

|A_H24_L2048_d8|173.2|151.8|151.8|1.141|1.000|162.1|143.4|143.6|1.129|0.999|

|A_H24_L32768_d0|840.7|724.8|723.2|1.163|1.002|766.8|652.6|652.8|1.175|1.000|

|A_H24_L4096_d1|163.6|134.2|134.0|1.221|1.001|153.8|130.4|130.7|1.176|0.997|

|A_H24_L4096_d16|330.4|304.0|300.5|1.099|1.012|307.4|285.8|285.2|1.078|1.002|

|A_H24_L4096_d2|337.5|306.1|304.4|1.109|1.006|311.9|287.2|287.9|1.083|0.998|

|A_H24_L4096_d4|343.9|304.7|305.1|1.127|0.999|318.0|287.3|287.5|1.106|0.999|

|A_H24_L4096_d8|319.4|293.6|291.7|1.095|1.007|296.3|277.0|275.3|1.076|1.006|

|A_H24_L8192_d0|252.9|237.9|237.4|1.065|1.002|235.0|218.8|218.9|1.073|0.999|
|A_H40_L1024_d1|110.8|81.0|81.2|1.366|0.998|102.7|76.3|76.4|1.344|0.999|

|A_H40_L1024_d16|121.3|96.5|96.4|1.258|1.001|115.0|91.8|91.9|1.251|0.999|
|A_H40_L1024_d2|115.2|80.5|80.4|1.433|1.002|106.8|76.4|76.5|1.397|0.999|
|A_H40_L1024_d4|100.6|80.1|80.1|1.256|1.000|93.5|76.0|76.0|1.230|1.000|
|A_H40_L1024_d8|108.0|80.9|81.3|1.329|0.995|100.5|76.2|76.2|1.319|1.000|

|A_H40_L16384_d0|781.3|616.9|617.6|1.265|0.999|730.3|563.7|563.6|1.296|1.000|

|A_H40_L16384_d1|1239.7|616.6|616.4|2.011|1.000|1114.5|563.3|563.1|1.979|1.001|

|A_H40_L16384_d15|949.5|647.5|646.2|1.469|1.002|854.1|586.7|586.9|1.455|1.000|

|A_H40_L16384_d4|1238.7|620.2|619.5|2.000|1.001|1131.3|571.0|570.9|1.982|1.000|

|A_H40_L16384_d8|923.5|626.2|625.9|1.476|1.001|829.9|576.1|576.6|1.439|0.999|

|A_H40_L2048_d1|182.5|157.5|157.3|1.161|1.002|167.9|148.7|148.7|1.129|1.000|

|A_H40_L2048_d16|193.9|157.7|157.4|1.232|1.002|180.6|148.3|148.3|1.218|1.000|

|A_H40_L2048_d2|191.5|157.7|157.8|1.213|0.999|176.4|149.2|149.2|1.183|1.000|

|A_H40_L2048_d4|175.9|157.7|157.6|1.116|1.001|167.4|149.2|149.0|1.124|1.002|

|A_H40_L2048_d8|183.8|157.2|157.1|1.170|1.001|168.4|148.1|148.3|1.136|0.998|

|A_H40_L32768_d0|1639.1|1006.0|1005.4|1.630|1.001|1406.0|853.9|854.2|1.646|1.000|

|A_H40_L32768_d1|1690.9|1010.7|1008.2|1.677|1.002|1440.5|856.0|856.7|1.681|0.999|

|A_H40_L32768_d15|1771.1|1031.0|1027.5|1.724|1.003|1514.8|877.5|877.9|1.726|1.000|

|A_H40_L32768_d4|1695.0|1008.4|1010.3|1.678|0.998|1463.3|858.2|858.2|1.705|1.000|

|A_H40_L32768_d8|1715.6|1009.0|1012.9|1.694|0.996|1466.6|865.2|865.3|1.695|1.000|

|A_H40_L4096_d1|331.5|307.1|307.5|1.078|0.999|303.8|289.8|290.2|1.047|0.999|

|A_H40_L4096_d16|341.6|320.1|320.5|1.066|0.999|315.6|296.9|296.9|1.063|1.000|

|A_H40_L4096_d2|340.5|307.3|307.5|1.107|0.999|311.8|289.8|290.5|1.073|0.998|

|A_H40_L4096_d4|320.1|307.3|307.1|1.042|1.001|303.6|289.7|289.8|1.048|1.000|

|A_H40_L4096_d8|332.5|307.4|308.1|1.079|0.998|305.2|290.3|290.7|1.050|0.999|

|A_H40_L65536_d0|3356.0|1729.4|1727.0|1.943|1.001|2765.0|1434.1|1433.9|1.928|1.000|

|A_H40_L65536_d1|3388.3|1726.1|1734.1|1.954|0.995|2803.0|1436.3|1435.2|1.953|1.001|

|A_H40_L65536_d15|3479.4|1757.5|1753.4|1.984|1.002|2877.3|1464.3|1464.0|1.965|1.000|

|A_H40_L65536_d4|3410.7|1733.9|1726.9|1.975|1.004|2826.2|1445.6|1445.6|1.955|1.000|

|A_H40_L65536_d8|3423.6|1729.0|1731.6|1.977|0.999|2830.0|1449.7|1449.8|1.952|1.000|

|A_H40_L8192_d0|412.9|419.8|421.4|0.980|0.996|389.2|395.0|394.2|0.987|1.002|

|A_H40_L8192_d1|622.6|419.9|420.4|1.481|0.999|569.4|396.2|395.7|1.439|1.001|

|A_H40_L8192_d15|599.4|438.2|438.6|1.367|0.999|556.2|408.0|406.7|1.368|1.003|

|A_H40_L8192_d4|622.5|427.1|428.8|1.452|0.996|569.4|405.6|404.3|1.409|1.003|

|A_H40_L8192_d8|600.0|432.4|433.5|1.384|0.997|545.0|406.5|405.3|1.345|1.003|
|A_H80_L1024_d1|104.7|82.2|82.2|1.274|1.000|98.0|78.5|78.5|1.248|1.000|

|A_H80_L1024_d16|158.0|111.0|112.0|1.410|0.991|146.8|104.8|104.7|1.402|1.001|
|A_H80_L1024_d2|105.2|83.5|83.1|1.267|1.005|98.6|82.1|82.0|1.203|1.001|
|A_H80_L1024_d4|114.7|83.3|83.8|1.368|0.994|106.7|79.3|79.5|1.342|0.998|
|A_H80_L1024_d8|129.2|83.6|83.1|1.555|1.007|121.3|79.2|79.6|1.524|0.995|

|A_H80_L16384_d0|1270.3|948.9|944.9|1.344|1.004|1114.5|852.6|853.4|1.306|0.999|

|A_H80_L16384_d1|1304.2|950.4|947.4|1.377|1.003|1135.7|850.0|849.7|1.337|1.000|

|A_H80_L16384_d15|1569.3|1003.4|999.8|1.570|1.004|1366.0|898.1|898.0|1.521|1.000|

|A_H80_L16384_d4|1556.3|957.2|953.0|1.633|1.004|1330.4|860.4|860.8|1.545|0.999|

|A_H80_L16384_d8|1557.0|979.0|973.1|1.600|1.006|1343.8|874.1|873.8|1.538|1.000|

|A_H80_L2048_d1|184.6|156.3|156.1|1.182|1.001|170.3|148.2|148.3|1.149|1.000|

|A_H80_L2048_d16|232.6|154.4|154.4|1.507|1.000|214.0|146.8|146.1|1.465|1.005|

|A_H80_L2048_d2|178.7|156.4|156.4|1.142|1.000|164.7|149.6|148.7|1.108|1.006|

|A_H80_L2048_d4|186.4|154.6|154.1|1.209|1.003|172.3|146.0|146.2|1.179|0.999|

|A_H80_L2048_d8|201.7|154.2|154.6|1.305|0.998|186.4|146.1|146.1|1.277|1.000|

|A_H80_L32768_d0|2652.6|1645.2|1642.1|1.615|1.002|2199.2|1416.4|1416.4|1.553|1.000|

|A_H80_L32768_d1|2686.8|1637.3|1642.3|1.636|0.997|2221.3|1422.7|1422.9|1.561|1.000|

|A_H80_L32768_d15|2936.8|1695.5|1696.4|1.731|0.999|2425.7|1472.1|1471.9|1.648|1.000|

|A_H80_L32768_d4|2944.6|1634.3|1645.4|1.790|0.993|2399.1|1429.3|1428.9|1.679|1.000|

|A_H80_L32768_d8|2918.3|1655.7|1654.1|1.764|1.001|2405.2|1444.1|1444.3|1.665|1.000|

|A_H80_L4096_d0|325.6|297.0|300.8|1.083|0.987|300.3|283.1|284.5|1.056|0.995|

|A_H80_L4096_d1|348.0|297.3|300.7|1.158|0.989|321.9|283.4|282.9|1.138|1.002|

|A_H80_L4096_d16|380.3|325.4|328.7|1.157|0.990|349.8|303.8|304.6|1.148|0.997|

|A_H80_L4096_d2|323.1|298.5|300.5|1.075|0.993|298.6|283.1|282.6|1.057|1.002|

|A_H80_L4096_d4|336.4|298.3|300.4|1.120|0.993|311.4|281.4|284.7|1.094|0.989|

|A_H80_L4096_d8|350.6|298.8|300.5|1.167|0.994|322.3|283.3|284.5|1.133|0.996|

|A_H80_L65536_d0|5310.3|3141.2|3148.1|1.687|0.998|4367.6|2566.1|2567.2|1.701|1.000|

|A_H80_L65536_d1|5341.6|3133.1|3156.2|1.692|0.993|4390.4|2566.7|2567.6|1.710|1.000|

|A_H80_L65536_d15|5522.2|3186.2|3213.6|1.718|0.991|4557.0|2618.3|2618.6|1.740|1.000|

|A_H80_L65536_d4|5500.2|3138.6|3159.0|1.741|0.994|4515.0|2577.1|2577.6|1.752|1.000|

|A_H80_L65536_d8|5552.5|3154.8|3184.3|1.744|0.991|4536.0|2592.3|2592.4|1.750|1.000|

|A_H80_L8192_d0|619.6|592.8|592.9|1.045|1.000|572.2|553.2|553.2|1.034|1.000|

|A_H80_L8192_d1|642.0|592.7|592.7|1.083|1.000|593.5|553.4|553.4|1.072|1.000|

|A_H80_L8192_d15|910.4|645.6|645.7|1.410|1.000|825.7|602.3|602.6|1.370|0.999|

|A_H80_L8192_d4|882.0|603.7|603.9|1.461|1.000|797.9|565.9|566.0|1.410|1.000|

|A_H80_L8192_d8|890.7|618.8|618.9|1.439|1.000|810.7|576.4|576.2|1.407|1.000|
|B_H10|737.5|663.0|668.3|1.104|0.992|643.0|587.4|587.4|1.095|1.000|
|B_H20|1486.3|1038.3|1041.4|1.427|0.997|1266.1|903.5|896.9|1.412|1.007|

|B_H40|3351.3|1732.1|1740.2|1.926|0.995|2765.0|1435.3|1433.9|1.928|1.001|

|B_H80|5283.7|3147.1|3164.2|1.670|0.995|4367.8|2565.4|2568.1|1.701|0.999|
|C_H10|755.0|645.6|644.4|1.172|1.002|672.1|572.5|572.4|1.174|1.000|
|C_H20|1763.1|972.6|975.0|1.808|0.997|1545.3|866.6|865.4|1.786|1.001|

|C_H40|3004.0|1655.3|1659.0|1.811|0.998|2474.8|1410.0|1410.0|1.755|1.000|

|C_H80|4629.6|3116.2|3136.3|1.476|0.994|3759.3|2545.0|2545.2|1.477|1.000|

### Gate `mixh`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|228.4|218.2|218.4|1.046|0.999|211.2|201.2|201.5|1.048|0.998|

|A_H10_L16384_d1|233.6|217.7|217.8|1.073|0.999|221.1|201.9|201.9|1.095|1.000|

|A_H10_L16384_d15|1213.7|381.6|381.4|3.182|1.001|1130.8|358.1|358.3|3.156|1.000|

|A_H10_L16384_d4|1209.1|226.3|226.4|5.340|0.999|246.0|217.9|217.8|1.129|1.001|

|A_H10_L16384_d8|1217.7|379.0|378.8|3.215|1.001|1141.2|357.4|357.7|3.190|0.999|

|A_H10_L32768_d0|387.3|378.2|378.2|1.024|1.000|354.9|349.9|349.8|1.014|1.000|

|A_H10_L32768_d1|406.5|389.9|390.5|1.041|0.998|383.2|354.6|354.4|1.081|1.000|

|A_H10_L32768_d15|1098.6|625.3|626.6|1.753|0.998|1035.2|436.0|436.1|2.374|1.000|

|A_H10_L32768_d4|1059.0|539.5|540.2|1.961|0.999|427.7|446.4|446.6|0.958|1.000|

|A_H10_L32768_d8|1058.6|537.4|538.4|1.966|0.998|995.4|439.7|440.0|2.262|0.999|

|A_H10_L65536_d0|710.8|791.4|792.9|0.896|0.998|642.1|592.0|591.7|1.085|1.000|

|A_H10_L65536_d1|743.6|792.6|793.6|0.937|0.999|701.3|591.7|591.9|1.185|1.000|

|A_H10_L65536_d15|1194.0|791.9|794.1|1.504|0.997|1120.8|592.7|592.6|1.891|1.000|

|A_H10_L65536_d4|1147.8|792.0|793.8|1.446|0.998|796.7|590.8|591.1|1.348|0.999|

|A_H10_L65536_d8|1158.7|794.3|795.2|1.457|0.999|1088.7|591.4|591.5|1.840|1.000|

|A_H10_L8192_d0|144.6|139.8|139.5|1.037|1.002|134.6|124.7|124.7|1.079|1.000|

|A_H10_L8192_d1|146.4|139.5|139.1|1.052|1.002|138.2|124.4|124.2|1.112|1.001|

|A_H10_L8192_d15|615.4|321.7|321.8|1.912|1.000|574.7|311.1|311.1|1.847|1.000|

|A_H10_L8192_d4|631.6|142.5|142.6|4.429|1.000|590.2|131.3|131.4|4.491|1.000|

|A_H10_L8192_d8|629.1|324.8|324.8|1.937|1.000|587.6|313.8|313.9|1.872|1.000|
|A_H20_L1024_d1|112.9|80.1|80.1|1.409|1.000|106.8|76.0|76.0|1.405|1.000|

|A_H20_L1024_d16|111.1|86.3|86.3|1.288|1.000|104.8|76.1|76.1|1.377|1.000|

|A_H20_L1024_d32|122.5|80.1|79.9|1.532|1.002|115.0|88.4|88.5|1.300|0.999|
|A_H20_L1024_d4|129.3|80.1|80.1|1.613|1.000|123.0|76.0|76.0|1.617|1.000|

|A_H20_L1024_d64|150.5|82.6|82.4|1.826|1.002|141.9|78.4|78.1|1.817|1.004|

|A_H20_L16384_d0|382.2|362.2|362.5|1.054|0.999|361.3|351.7|351.7|1.027|1.000|

|A_H20_L16384_d1|479.2|465.9|466.5|1.027|0.999|450.8|497.2|495.4|0.910|1.004|

|A_H20_L16384_d15|619.8|467.9|467.5|1.326|1.001|577.2|584.9|582.0|0.992|1.005|

|A_H20_L16384_d4|1199.7|465.5|465.5|2.577|1.000|1134.0|497.9|496.0|2.286|1.004|

|A_H20_L16384_d8|1209.2|465.3|465.9|2.596|0.999|1125.4|506.7|504.9|2.229|1.003|

|A_H20_L2048_d16|184.6|150.7|150.8|1.224|0.999|172.7|141.8|141.8|1.218|1.000|

|A_H20_L2048_d32|197.1|153.9|153.7|1.282|1.001|184.7|144.5|144.4|1.279|1.000|

|A_H20_L32768_d0|704.6|635.9|636.0|1.108|1.000|665.9|740.7|737.4|0.903|1.004|

|A_H20_L32768_d1|897.9|637.9|637.8|1.408|1.000|845.0|740.7|738.1|1.145|1.004|

|A_H20_L32768_d15|1159.8|636.4|636.3|1.823|1.000|1086.5|742.4|739.2|1.470|1.004|

|A_H20_L32768_d4|1117.6|640.1|640.1|1.746|1.000|1049.2|741.6|739.2|1.419|1.003|

|A_H20_L32768_d8|1136.3|637.7|637.5|1.783|1.000|1065.0|740.4|738.4|1.442|1.003|

|A_H20_L65536_d0|1417.6|999.4|1002.1|1.415|0.997|1268.4|1191.6|1186.5|1.069|1.004|

|A_H20_L65536_d1|1864.7|990.1|991.0|1.882|0.999|1632.6|1190.2|1184.6|1.378|1.005|

|A_H20_L65536_d15|1538.9|1011.4|1012.7|1.520|0.999|1352.9|1193.2|1187.5|1.139|1.005|

|A_H20_L65536_d4|1465.5|1001.8|997.6|1.469|1.004|1314.5|1192.9|1187.5|1.107|1.004|

|A_H20_L65536_d8|1507.8|1007.0|1010.2|1.493|0.997|1331.2|1195.5|1190.7|1.118|1.004|

|A_H20_L8192_d0|224.3|205.8|206.0|1.089|0.999|212.4|197.9|197.8|1.074|1.000|

|A_H20_L8192_d1|265.6|207.6|207.7|1.279|1.000|250.6|198.2|198.3|1.264|1.000|

|A_H20_L8192_d15|584.7|379.7|380.0|1.539|0.999|534.6|365.0|365.1|1.464|1.000|

|A_H20_L8192_d4|578.7|375.3|375.5|1.541|1.000|586.3|364.4|364.5|1.609|1.000|

|A_H20_L8192_d8|617.0|375.8|375.8|1.642|1.000|573.8|369.1|369.1|1.555|1.000|
|A_H24_L1024_d1|114.9|80.1|80.1|1.434|1.000|108.6|76.1|76.1|1.427|1.000|

|A_H24_L1024_d16|112.6|80.1|80.1|1.406|1.000|104.9|76.1|76.1|1.378|1.000|
|A_H24_L1024_d2|117.2|80.1|80.1|1.463|1.000|110.9|76.1|76.1|1.457|1.000|

|A_H24_L1024_d32|127.5|94.2|93.6|1.362|1.006|119.5|88.4|88.3|1.353|1.000|
|A_H24_L1024_d4|129.5|80.1|80.1|1.617|1.000|122.9|76.1|76.1|1.615|1.000|

|A_H24_L1024_d64|159.0|96.4|96.4|1.649|1.000|149.1|89.0|89.3|1.670|0.997|
|A_H24_L1024_d8|99.6|80.1|80.1|1.243|1.000|94.5|76.1|76.1|1.242|1.000|

|A_H24_L16384_d0|436.3|425.3|425.2|1.026|1.000|411.0|394.8|394.6|1.042|1.000|
|A_H24_L2048_d1|186.9|87.6|87.6|2.133|0.999|174.4|84.5|84.5|2.064|1.000|

|A_H24_L2048_d16|185.3|159.7|159.6|1.161|1.001|172.5|150.4|150.4|1.147|1.000|

|A_H24_L2048_d2|190.7|151.0|151.1|1.262|1.000|176.7|143.8|143.7|1.230|1.000|

|A_H24_L2048_d32|200.7|154.3|154.3|1.301|1.000|186.5|145.7|145.9|1.278|0.999|

|A_H24_L2048_d4|202.1|151.4|151.2|1.337|1.002|188.4|141.8|141.7|1.329|1.000|

|A_H24_L2048_d8|172.3|151.8|151.8|1.135|1.000|160.5|142.6|142.9|1.123|0.998|

|A_H24_L32768_d0|815.2|691.6|691.1|1.180|1.001|767.5|654.9|655.3|1.171|1.000|

|A_H24_L4096_d1|164.0|136.1|136.0|1.206|1.001|154.6|131.0|131.0|1.180|1.000|

|A_H24_L4096_d16|331.0|301.0|301.0|1.100|1.000|306.6|283.4|283.6|1.081|0.999|

|A_H24_L4096_d2|336.3|305.6|305.7|1.100|1.000|311.8|286.9|287.4|1.085|0.998|

|A_H24_L4096_d4|348.3|305.8|306.8|1.135|0.997|323.4|288.0|287.3|1.126|1.002|

|A_H24_L4096_d8|316.2|291.5|294.0|1.076|0.991|295.1|278.1|274.8|1.074|1.012|

|A_H24_L8192_d0|249.5|235.7|235.5|1.059|1.001|236.0|219.3|219.5|1.075|0.999|
|A_H40_L1024_d1|121.1|81.4|81.4|1.487|1.000|113.1|77.9|77.9|1.452|1.000|

|A_H40_L1024_d16|124.4|96.5|96.5|1.289|1.000|115.8|91.4|91.4|1.266|0.999|
|A_H40_L1024_d2|128.3|81.9|81.8|1.568|1.002|120.6|77.6|77.7|1.552|0.999|
|A_H40_L1024_d4|100.4|80.4|80.4|1.247|0.999|93.0|76.1|76.1|1.222|1.000|
|A_H40_L1024_d8|112.6|81.5|81.9|1.376|0.996|103.6|76.8|76.7|1.352|1.001|

|A_H40_L16384_d0|775.3|608.9|608.4|1.274|1.001|731.8|562.9|562.7|1.300|1.000|

|A_H40_L16384_d1|1232.3|610.0|609.9|2.021|1.000|1134.7|564.6|564.8|2.009|1.000|

|A_H40_L16384_d15|699.1|636.3|636.2|1.099|1.000|637.0|588.4|588.4|1.083|1.000|

|A_H40_L16384_d4|1222.4|614.2|614.3|1.990|1.000|1138.3|573.1|573.0|1.987|1.000|

|A_H40_L16384_d8|671.7|620.7|620.5|1.083|1.000|612.4|579.4|579.3|1.057|1.000|

|A_H40_L2048_d1|184.3|156.5|157.4|1.171|0.994|170.3|147.5|148.1|1.150|0.996|

|A_H40_L2048_d16|196.6|157.5|157.4|1.249|1.001|182.4|147.8|147.7|1.234|1.000|

|A_H40_L2048_d2|204.4|156.9|157.9|1.294|0.994|188.5|148.0|147.7|1.276|1.001|

|A_H40_L2048_d4|174.3|157.1|157.6|1.106|0.996|170.3|148.1|148.3|1.148|0.998|

|A_H40_L2048_d8|187.1|156.5|156.4|1.196|1.001|172.6|147.4|147.9|1.167|0.997|

|A_H40_L32768_d0|1574.7|985.1|984.5|1.600|1.001|1408.3|865.7|865.5|1.627|1.000|

|A_H40_L32768_d1|1612.9|988.2|989.1|1.631|0.999|1443.2|862.5|862.4|1.674|1.000|

|A_H40_L32768_d15|1697.7|1008.5|1009.9|1.681|0.999|1518.6|876.1|876.3|1.733|1.000|

|A_H40_L32768_d4|1623.2|990.7|992.9|1.635|0.998|1467.2|856.9|857.0|1.712|1.000|

|A_H40_L32768_d8|1639.5|995.0|997.8|1.643|0.997|1470.4|865.4|865.2|1.699|1.000|

|A_H40_L4096_d1|336.0|307.3|308.0|1.091|0.998|311.3|289.5|288.3|1.079|1.004|

|A_H40_L4096_d16|343.4|322.0|322.4|1.065|0.999|315.9|295.4|296.0|1.067|0.998|

|A_H40_L4096_d2|361.3|308.8|308.5|1.171|1.001|329.2|289.3|289.3|1.138|1.000|

|A_H40_L4096_d4|318.6|309.2|308.0|1.034|1.004|307.3|289.0|289.1|1.063|1.000|

|A_H40_L4096_d8|333.4|309.1|308.3|1.081|1.002|307.4|289.2|289.9|1.060|0.997|

|A_H40_L65536_d0|3303.5|1743.5|1739.8|1.899|1.002|2769.9|1451.6|1451.1|1.909|1.000|

|A_H40_L65536_d1|3347.8|1740.8|1743.5|1.920|0.998|2808.4|1453.1|1452.9|1.933|1.000|

|A_H40_L65536_d15|3428.1|1748.0|1751.0|1.958|0.998|2883.4|1477.8|1476.5|1.953|1.001|

|A_H40_L65536_d4|3358.6|1743.8|1741.8|1.928|1.001|2831.6|1456.7|1456.1|1.945|1.000|

|A_H40_L65536_d8|3388.7|1754.8|1747.9|1.939|1.004|2835.2|1464.8|1464.4|1.936|1.000|

|A_H40_L8192_d0|413.9|498.0|496.7|0.833|1.003|390.1|470.9|469.6|0.831|1.003|

|A_H40_L8192_d1|629.8|503.1|502.8|1.252|1.000|578.8|472.1|470.5|1.230|1.004|

|A_H40_L8192_d15|599.8|607.0|607.4|0.988|0.999|551.8|488.8|487.5|1.132|1.003|

|A_H40_L8192_d4|620.4|515.2|516.3|1.202|0.998|573.5|488.7|487.5|1.176|1.002|

|A_H40_L8192_d8|591.9|515.0|515.7|1.148|0.999|543.4|482.9|481.1|1.130|1.004|
|A_H80_L1024_d1|104.5|82.4|82.2|1.270|1.002|98.1|78.4|78.4|1.252|1.001|

|A_H80_L1024_d16|164.6|111.6|111.4|1.478|1.002|153.9|105.2|105.3|1.462|0.999|
|A_H80_L1024_d2|105.0|83.9|83.7|1.254|1.002|98.6|82.3|82.2|1.200|1.001|
|A_H80_L1024_d4|116.7|84.0|84.0|1.390|1.000|108.6|79.9|79.9|1.359|1.000|
|A_H80_L1024_d8|125.4|83.7|83.7|1.498|1.000|118.7|79.9|79.9|1.486|1.000|

|A_H80_L16384_d0|1277.2|943.0|941.7|1.356|1.001|1131.1|853.3|853.4|1.325|1.000|

|A_H80_L16384_d1|1301.6|941.2|939.7|1.385|1.002|1147.7|851.7|851.7|1.348|1.000|

|A_H80_L16384_d15|1306.9|990.0|996.7|1.311|0.993|1147.0|897.2|897.3|1.278|1.000|

|A_H80_L16384_d4|1259.5|950.9|953.5|1.321|0.997|1116.1|863.0|863.4|1.293|1.000|

|A_H80_L16384_d8|1276.0|977.4|970.6|1.315|1.007|1130.8|877.7|877.1|1.289|1.001|

|A_H80_L2048_d1|186.0|155.1|156.2|1.191|0.993|172.7|148.9|148.8|1.161|1.001|

|A_H80_L2048_d16|221.7|154.8|155.0|1.430|0.999|212.2|147.2|147.1|1.443|1.001|

|A_H80_L2048_d2|177.4|157.4|157.4|1.127|1.000|165.6|150.0|149.9|1.105|1.000|

|A_H80_L2048_d4|189.9|154.9|154.6|1.229|1.002|174.4|146.4|146.6|1.190|0.999|

|A_H80_L2048_d8|200.2|155.3|155.2|1.290|1.000|184.8|147.0|147.1|1.256|0.999|

|A_H80_L32768_d0|2672.3|1642.0|1644.5|1.625|0.998|2206.3|1429.3|1428.9|1.544|1.000|

|A_H80_L32768_d1|2686.3|1632.0|1639.8|1.638|0.995|2235.1|1431.2|1430.1|1.563|1.001|

|A_H80_L32768_d15|2671.8|1706.5|1698.3|1.573|1.005|2209.9|1478.8|1478.6|1.495|1.000|

|A_H80_L32768_d4|2638.2|1655.4|1652.2|1.597|1.002|2182.6|1439.7|1440.1|1.516|1.000|

|A_H80_L32768_d8|2655.2|1672.6|1683.1|1.578|0.994|2192.7|1451.2|1451.2|1.511|1.000|

|A_H80_L4096_d0|339.2|397.8|301.5|1.125|1.319|312.3|371.4|285.0|1.096|1.303|

|A_H80_L4096_d1|354.9|395.3|301.3|1.178|1.312|326.2|370.7|284.1|1.148|1.305|

|A_H80_L4096_d16|367.5|421.6|330.7|1.111|1.275|341.7|394.1|307.1|1.113|1.283|

|A_H80_L4096_d2|322.2|397.0|301.5|1.069|1.317|299.2|370.9|284.5|1.052|1.304|

|A_H80_L4096_d4|336.3|394.8|302.7|1.111|1.305|309.5|373.3|286.7|1.079|1.302|

|A_H80_L4096_d8|347.5|398.2|301.9|1.151|1.319|320.2|371.8|284.6|1.125|1.306|

|A_H80_L65536_d0|5404.0|3123.1|3131.4|1.726|0.997|4367.1|2591.5|2590.5|1.686|1.000|

|A_H80_L65536_d1|5418.2|3093.2|3094.8|1.751|0.999|4382.4|2608.3|2607.5|1.681|1.000|

|A_H80_L65536_d15|5336.9|3142.2|3134.9|1.702|1.002|4338.9|2647.8|2646.6|1.639|1.000|

|A_H80_L65536_d4|5310.3|3091.3|3071.0|1.729|1.007|4295.1|2614.4|2613.8|1.643|1.000|

|A_H80_L65536_d8|5300.4|3112.3|3139.8|1.688|0.991|4324.3|2625.7|2625.2|1.647|1.000|

|A_H80_L8192_d0|636.7|596.6|596.6|1.067|1.000|585.6|554.5|554.5|1.056|1.000|

|A_H80_L8192_d1|650.7|599.2|598.9|1.087|1.001|598.1|554.7|554.5|1.079|1.000|

|A_H80_L8192_d15|676.7|644.9|645.0|1.049|1.000|612.7|605.3|605.6|1.012|0.999|

|A_H80_L8192_d4|639.6|604.9|604.9|1.057|1.000|586.1|566.7|566.6|1.034|1.000|

|A_H80_L8192_d8|657.1|624.5|624.1|1.053|1.001|594.1|577.2|577.5|1.029|0.999|
|B_H10|710.8|791.7|792.8|0.897|0.999|642.6|591.5|591.5|1.086|1.000|

|B_H20|1409.7|1007.4|1010.1|1.396|0.997|1267.9|1190.6|1184.7|1.070|1.005|

|B_H40|3262.7|1738.1|1735.7|1.880|1.001|2769.7|1452.6|1451.5|1.908|1.001|

|B_H80|5369.5|3138.8|3142.9|1.708|0.999|4366.8|2591.8|2590.7|1.686|1.000|
|C_H10|713.9|608.9|608.3|1.174|1.001|672.9|568.3|568.3|1.184|1.000|
|C_H20|1651.3|925.3|926.4|1.782|0.999|1548.3|869.1|868.7|1.782|1.001|

|C_H40|2944.4|1630.8|1625.0|1.812|1.004|2507.6|1422.9|1422.6|1.763|1.000|

|C_H80|3168.8|3162.3|3158.6|1.003|1.001|2605.8|2570.7|2570.6|1.014|1.000|

### Gate `mixa`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|228.1|217.9|217.8|1.047|1.000|211.4|201.6|201.7|1.048|1.000|

|A_H10_L16384_d1|232.7|217.4|217.2|1.071|1.001|221.4|202.2|202.2|1.095|1.000|

|A_H10_L16384_d15|1217.5|384.6|384.6|3.166|1.000|1159.3|358.1|358.3|3.236|1.000|

|A_H10_L16384_d4|1212.8|226.1|226.2|5.361|0.999|246.2|218.5|218.5|1.127|1.000|

|A_H10_L16384_d8|1221.8|381.3|381.4|3.203|1.000|1169.7|361.3|361.4|3.236|1.000|

|A_H10_L32768_d0|386.0|377.0|377.2|1.023|0.999|355.2|350.1|350.0|1.015|1.000|

|A_H10_L32768_d1|405.6|389.0|389.2|1.042|0.999|383.4|354.5|354.5|1.082|1.000|

|A_H10_L32768_d15|1097.8|465.8|467.9|2.346|0.995|1035.1|438.2|438.3|2.362|1.000|

|A_H10_L32768_d4|1056.9|458.8|460.3|2.296|0.997|427.4|448.7|448.7|0.952|1.000|

|A_H10_L32768_d8|1058.9|458.5|459.1|2.306|0.999|996.1|439.5|439.4|2.267|1.000|

|A_H10_L65536_d0|713.6|636.5|638.7|1.117|0.997|642.2|592.4|592.5|1.084|1.000|

|A_H10_L65536_d1|743.4|635.0|637.8|1.166|0.996|701.5|592.0|592.2|1.185|1.000|

|A_H10_L65536_d15|1192.0|634.7|637.3|1.870|0.996|1120.3|594.7|594.8|1.883|1.000|

|A_H10_L65536_d4|1147.6|636.4|638.5|1.797|0.997|796.1|592.9|592.8|1.343|1.000|

|A_H10_L65536_d8|1159.4|635.5|638.3|1.816|0.996|1088.2|593.8|593.6|1.833|1.000|

|A_H10_L8192_d0|144.1|139.0|139.3|1.035|0.998|134.8|124.8|124.7|1.081|1.000|

|A_H10_L8192_d1|146.2|138.4|138.6|1.055|0.999|139.2|125.1|124.8|1.115|1.002|

|A_H10_L8192_d15|618.9|330.2|330.1|1.875|1.000|589.7|324.1|324.0|1.820|1.000|

|A_H10_L8192_d4|633.9|142.6|142.6|4.446|1.000|604.2|131.5|131.6|4.590|0.999|

|A_H10_L8192_d8|631.4|332.5|332.6|1.899|1.000|601.8|322.7|323.0|1.863|0.999|
|A_H20_L1024_d1|112.9|80.1|80.1|1.409|1.000|108.7|76.2|76.2|1.427|1.000|

|A_H20_L1024_d16|110.8|86.9|86.9|1.275|1.000|106.2|76.9|76.7|1.385|1.002|

|A_H20_L1024_d32|123.1|80.4|80.4|1.532|1.000|116.7|90.3|90.3|1.292|1.000|
|A_H20_L1024_d4|129.3|80.4|80.4|1.608|1.000|124.1|76.6|76.5|1.622|1.002|

|A_H20_L1024_d64|150.0|82.6|82.6|1.817|1.001|143.2|78.3|78.3|1.829|1.001|

|A_H20_L16384_d0|381.9|361.6|362.0|1.055|0.999|361.9|352.3|352.3|1.027|1.000|

|A_H20_L16384_d1|478.9|469.6|469.5|1.020|1.000|450.9|426.2|424.7|1.062|1.003|

|A_H20_L16384_d15|618.8|474.1|473.8|1.306|1.001|576.9|437.3|435.8|1.324|1.004|

|A_H20_L16384_d4|1204.1|472.6|472.7|2.547|1.000|1162.4|428.3|426.2|2.728|1.005|

|A_H20_L16384_d8|1213.8|470.7|470.5|2.580|1.001|1153.8|432.9|430.9|2.678|1.005|

|A_H20_L2048_d16|184.1|152.3|152.2|1.209|1.001|175.4|143.5|143.5|1.222|1.000|

|A_H20_L2048_d32|197.1|155.3|155.5|1.268|0.998|188.3|145.6|145.6|1.293|1.000|

|A_H20_L32768_d0|705.4|644.7|644.6|1.094|1.000|666.5|596.4|592.7|1.125|1.006|

|A_H20_L32768_d1|898.0|646.5|645.9|1.390|1.001|844.5|596.5|592.9|1.424|1.006|

|A_H20_L32768_d15|1157.8|645.0|645.0|1.795|1.000|1086.9|598.8|594.6|1.828|1.007|

|A_H20_L32768_d4|1116.4|645.0|644.9|1.731|1.000|1049.5|598.4|594.9|1.764|1.006|

|A_H20_L32768_d8|1134.3|644.5|644.7|1.759|1.000|1065.0|596.2|592.7|1.797|1.006|

|A_H20_L65536_d0|1429.2|1000.6|1004.2|1.423|0.996|1267.9|917.6|910.8|1.392|1.007|

|A_H20_L65536_d1|1867.3|992.3|991.9|1.882|1.000|1630.8|919.1|912.7|1.787|1.007|

|A_H20_L65536_d15|1541.8|1011.2|1007.4|1.530|1.004|1352.5|918.9|912.5|1.482|1.007|

|A_H20_L65536_d4|1471.2|998.0|995.5|1.478|1.003|1314.1|917.2|910.1|1.444|1.008|

|A_H20_L65536_d8|1516.9|1015.3|1010.8|1.501|1.004|1331.0|918.6|911.9|1.460|1.007|

|A_H20_L8192_d0|224.1|205.3|205.8|1.089|0.998|212.7|198.3|198.4|1.072|1.000|

|A_H20_L8192_d1|264.8|206.9|207.1|1.279|0.999|250.7|198.7|198.8|1.261|1.000|

|A_H20_L8192_d15|588.2|380.9|381.2|1.543|0.999|539.3|371.5|371.8|1.451|0.999|

|A_H20_L8192_d4|580.5|378.5|378.4|1.534|1.000|600.6|370.1|370.2|1.622|1.000|

|A_H20_L8192_d8|618.8|379.6|379.5|1.631|1.000|589.1|368.2|368.2|1.600|1.000|
|A_H24_L1024_d1|114.9|80.4|80.4|1.430|1.000|110.8|76.6|76.6|1.446|1.000|

|A_H24_L1024_d16|112.1|81.5|81.4|1.377|1.002|105.2|77.3|77.3|1.361|1.000|
|A_H24_L1024_d2|117.2|80.4|80.4|1.458|1.000|112.8|76.6|76.6|1.473|1.001|

|A_H24_L1024_d32|127.5|94.9|95.0|1.341|0.999|119.5|90.3|90.3|1.323|1.000|
|A_H24_L1024_d4|129.5|80.4|80.4|1.611|1.000|124.3|76.8|76.7|1.621|1.000|

|A_H24_L1024_d64|159.2|96.3|96.3|1.654|1.000|150.4|88.5|90.3|1.666|0.980|
|A_H24_L1024_d8|98.8|80.4|80.4|1.229|1.000|94.6|76.9|77.0|1.229|0.999|

|A_H24_L16384_d0|448.7|429.0|428.0|1.048|1.002|411.1|395.3|395.4|1.040|1.000|
|A_H24_L2048_d1|187.9|87.6|87.5|2.146|1.000|178.5|85.3|85.5|2.086|0.998|

|A_H24_L2048_d16|185.9|160.5|160.5|1.158|1.000|174.8|151.7|151.7|1.152|1.000|

|A_H24_L2048_d2|190.7|152.1|152.2|1.253|0.999|180.7|145.1|145.0|1.246|1.001|

|A_H24_L2048_d32|200.2|155.9|155.9|1.284|1.000|186.8|146.1|146.3|1.277|0.999|

|A_H24_L2048_d4|201.7|152.3|152.3|1.324|1.000|192.4|143.5|143.7|1.339|0.999|

|A_H24_L2048_d8|172.3|152.6|152.7|1.128|0.999|163.5|143.8|143.9|1.136|0.999|

|A_H24_L32768_d0|828.5|709.6|709.7|1.167|1.000|767.8|665.5|666.3|1.152|0.999|

|A_H24_L4096_d1|164.3|136.0|136.1|1.207|0.999|154.5|131.3|131.3|1.177|1.000|

|A_H24_L4096_d16|331.9|303.2|303.3|1.094|1.000|313.6|285.3|285.6|1.098|0.999|

|A_H24_L4096_d2|337.9|308.0|308.0|1.097|1.000|319.8|290.4|290.3|1.102|1.000|

|A_H24_L4096_d4|348.5|308.4|308.2|1.131|1.001|330.2|290.0|289.9|1.139|1.000|

|A_H24_L4096_d8|316.0|293.4|294.3|1.074|0.997|300.2|278.3|276.7|1.085|1.006|

|A_H24_L8192_d0|248.4|235.1|235.2|1.056|1.000|236.3|219.8|219.8|1.075|1.000|
|A_H40_L1024_d1|121.2|82.0|82.0|1.477|0.999|116.5|78.0|78.0|1.493|1.000|

|A_H40_L1024_d16|125.7|98.6|98.6|1.275|1.000|116.3|93.4|93.1|1.249|1.002|
|A_H40_L1024_d2|128.1|82.2|82.2|1.559|1.000|121.4|78.0|78.0|1.556|1.000|
|A_H40_L1024_d4|100.6|80.6|80.5|1.250|1.002|94.9|76.2|76.2|1.245|1.000|
|A_H40_L1024_d8|112.4|82.2|82.2|1.368|1.000|105.7|77.9|77.7|1.360|1.001|

|A_H40_L16384_d0|774.9|608.4|609.0|1.272|0.999|731.7|563.5|563.6|1.298|1.000|

|A_H40_L16384_d1|1231.5|609.4|609.5|2.021|1.000|1162.7|563.4|563.4|2.064|1.000|

|A_H40_L16384_d15|696.5|637.2|637.3|1.093|1.000|638.1|588.3|588.7|1.084|0.999|

|A_H40_L16384_d4|1224.1|613.5|613.4|1.995|1.000|1166.3|571.6|571.7|2.040|1.000|

|A_H40_L16384_d8|670.8|621.2|621.1|1.080|1.000|605.6|576.4|576.1|1.051|1.000|

|A_H40_L2048_d1|185.1|156.7|156.8|1.180|0.999|174.5|147.7|147.8|1.181|1.000|

|A_H40_L2048_d16|196.9|157.4|157.4|1.250|1.000|185.0|148.1|148.1|1.249|1.000|

|A_H40_L2048_d2|204.8|156.4|156.5|1.308|0.999|191.4|147.8|147.8|1.295|1.000|

|A_H40_L2048_d4|175.6|156.7|156.7|1.120|1.000|174.3|147.6|147.6|1.180|1.000|

|A_H40_L2048_d8|186.9|157.0|156.9|1.191|1.001|176.7|147.8|147.6|1.197|1.001|

|A_H40_L32768_d0|1590.5|996.0|994.6|1.599|1.001|1407.4|862.6|862.6|1.632|1.000|

|A_H40_L32768_d1|1629.1|993.3|993.7|1.639|1.000|1442.6|862.5|862.0|1.674|1.001|

|A_H40_L32768_d15|1715.3|1017.7|1017.4|1.686|1.000|1517.7|888.9|889.2|1.707|1.000|

|A_H40_L32768_d4|1643.3|996.3|997.2|1.648|0.999|1466.0|866.9|866.9|1.691|1.000|

|A_H40_L32768_d8|1659.0|1004.8|1005.0|1.651|1.000|1469.2|872.5|872.7|1.684|1.000|

|A_H40_L4096_d1|336.4|308.0|307.9|1.092|1.000|318.3|289.3|289.3|1.100|1.000|

|A_H40_L4096_d16|343.2|322.1|322.2|1.065|1.000|322.4|295.8|295.7|1.090|1.000|

|A_H40_L4096_d2|358.3|307.8|307.9|1.164|1.000|334.1|289.1|289.1|1.156|1.000|

|A_H40_L4096_d4|320.0|307.8|307.7|1.040|1.000|314.4|289.0|288.9|1.088|1.000|

|A_H40_L4096_d8|332.7|308.0|308.0|1.080|1.000|314.6|289.1|289.1|1.088|1.000|

|A_H40_L65536_d0|3326.3|1749.0|1749.9|1.901|0.999|2765.7|1452.9|1453.0|1.903|1.000|

|A_H40_L65536_d1|3375.0|1748.9|1746.8|1.932|1.001|2804.5|1454.8|1454.7|1.928|1.000|

|A_H40_L65536_d15|3460.2|1765.6|1766.0|1.959|1.000|2880.0|1480.2|1480.2|1.946|1.000|

|A_H40_L65536_d4|3390.2|1741.6|1741.8|1.946|1.000|2828.1|1460.4|1460.4|1.937|1.000|

|A_H40_L65536_d8|3409.9|1752.2|1757.9|1.940|0.997|2831.4|1468.2|1468.0|1.929|1.000|

|A_H40_L8192_d0|412.4|415.0|416.2|0.991|0.997|390.2|399.3|398.5|0.979|1.002|

|A_H40_L8192_d1|629.5|414.4|414.7|1.518|0.999|594.0|401.1|400.3|1.484|1.002|

|A_H40_L8192_d15|598.7|438.6|440.7|1.358|0.995|554.6|416.4|416.7|1.331|0.999|

|A_H40_L8192_d4|623.4|424.4|425.9|1.464|0.997|588.3|410.3|409.3|1.437|1.003|

|A_H40_L8192_d8|592.0|425.4|425.5|1.391|1.000|559.2|408.4|407.2|1.373|1.003|
|A_H80_L1024_d1|104.7|82.2|82.2|1.274|1.000|99.0|78.5|78.6|1.260|0.999|

|A_H80_L1024_d16|164.6|112.1|111.8|1.472|1.002|154.2|105.4|105.6|1.459|0.998|
|A_H80_L1024_d2|104.7|83.6|83.7|1.251|0.999|99.8|82.8|82.7|1.206|1.000|
|A_H80_L1024_d4|116.0|83.9|83.6|1.387|1.004|109.3|80.0|80.0|1.365|1.000|
|A_H80_L1024_d8|125.8|83.8|83.7|1.503|1.001|119.4|80.1|80.0|1.491|1.000|

|A_H80_L16384_d0|1285.6|961.5|961.7|1.337|1.000|1156.6|858.1|858.2|1.348|1.000|

|A_H80_L16384_d1|1305.9|961.8|962.0|1.358|1.000|1173.8|859.2|859.1|1.366|1.000|

|A_H80_L16384_d15|1335.7|1014.2|1021.2|1.308|0.993|1151.8|909.2|909.0|1.267|1.000|

|A_H80_L16384_d4|1285.0|974.9|976.0|1.317|0.999|1115.3|873.7|873.5|1.277|1.000|

|A_H80_L16384_d8|1308.2|984.4|987.7|1.324|0.997|1129.7|882.1|882.0|1.281|1.000|

|A_H80_L2048_d1|186.6|155.9|155.8|1.198|1.000|175.2|149.3|149.7|1.170|0.997|

|A_H80_L2048_d16|220.4|155.1|154.8|1.424|1.002|212.1|147.7|147.6|1.437|1.000|

|A_H80_L2048_d2|176.9|157.6|157.3|1.124|1.002|167.6|149.9|150.1|1.116|0.999|

|A_H80_L2048_d4|188.9|154.9|155.0|1.219|0.999|177.1|147.5|147.5|1.201|1.000|

|A_H80_L2048_d8|199.7|154.9|155.1|1.287|0.999|186.5|147.0|147.0|1.269|1.000|

|A_H80_L32768_d0|2690.4|1670.4|1662.1|1.619|1.005|2255.8|1435.2|1436.0|1.571|0.999|

|A_H80_L32768_d1|2755.1|1666.7|1669.4|1.650|0.998|2286.0|1443.8|1443.9|1.583|1.000|

|A_H80_L32768_d15|2737.5|1717.7|1728.7|1.584|0.994|2211.3|1488.2|1487.9|1.486|1.000|

|A_H80_L32768_d4|2685.9|1666.9|1666.7|1.612|1.000|2179.5|1457.7|1457.9|1.495|1.000|

|A_H80_L32768_d8|2707.3|1696.9|1694.0|1.598|1.002|2197.0|1467.5|1467.8|1.497|1.000|

|A_H80_L4096_d0|339.8|300.9|306.2|1.110|0.983|319.0|284.0|286.7|1.113|0.990|

|A_H80_L4096_d1|355.1|301.7|306.9|1.157|0.983|334.0|284.0|286.6|1.165|0.991|

|A_H80_L4096_d16|367.1|332.5|338.5|1.085|0.983|344.2|308.0|311.5|1.105|0.989|

|A_H80_L4096_d2|323.5|301.7|306.9|1.054|0.983|303.1|284.2|286.9|1.057|0.991|

|A_H80_L4096_d4|336.1|301.7|306.9|1.095|0.983|315.8|284.6|286.8|1.101|0.992|

|A_H80_L4096_d8|346.3|301.7|307.2|1.127|0.982|324.1|284.8|287.2|1.128|0.991|

|A_H80_L65536_d0|5402.4|3155.1|3168.3|1.705|0.996|4466.6|2599.7|2598.9|1.719|1.000|

|A_H80_L65536_d1|5432.9|3122.9|3155.5|1.722|0.990|4481.6|2603.5|2603.6|1.721|1.000|

|A_H80_L65536_d15|5419.6|3240.8|3242.0|1.672|1.000|4338.7|2652.9|2652.0|1.636|1.000|

|A_H80_L65536_d4|5397.5|3155.4|3181.4|1.697|0.992|4299.1|2615.9|2615.7|1.644|1.000|

|A_H80_L65536_d8|5371.4|3160.8|3193.9|1.682|0.990|4321.6|2623.1|2622.9|1.648|1.000|

|A_H80_L8192_d0|639.0|600.9|601.2|1.063|0.999|598.5|562.2|562.2|1.064|1.000|

|A_H80_L8192_d1|652.8|603.4|603.1|1.082|1.000|610.9|562.4|562.1|1.087|1.001|

|A_H80_L8192_d15|678.9|654.7|654.6|1.037|1.000|613.0|610.0|609.8|1.005|1.000|

|A_H80_L8192_d4|639.0|612.9|612.9|1.042|1.000|582.5|571.3|571.3|1.020|1.000|

|A_H80_L8192_d8|656.1|630.8|630.9|1.040|1.000|597.9|585.7|585.4|1.021|1.000|
|B_H10|714.2|637.9|640.6|1.115|0.996|642.7|592.3|592.4|1.085|1.000|
|B_H20|1436.0|1013.5|1009.0|1.423|1.004|1267.7|918.2|912.7|1.389|1.006|

|B_H40|3325.2|1739.3|1745.0|1.906|0.997|2765.8|1453.0|1453.3|1.903|1.000|

|B_H80|5397.5|3169.6|3168.7|1.703|1.000|4466.5|2600.4|2600.6|1.717|1.000|
|C_H10|716.2|609.3|609.1|1.176|1.000|673.5|576.4|576.6|1.168|1.000|
|C_H20|1728.6|975.9|975.3|1.772|1.001|1547.4|870.5|870.5|1.778|1.000|

|C_H40|2984.1|1666.5|1661.9|1.796|1.003|2566.8|1426.0|1425.9|1.800|1.000|

|C_H80|3222.4|3196.9|3199.8|1.007|0.999|2634.8|2567.7|2567.5|1.026|1.000|


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an optional sequence-slot layout for eligible multi-sequence
workloads.
* Expanded ZX routing to support qualifying multi-item workloads and
per-route probe settings.
* Added optional slow-gate probing to help select an appropriate
execution path.
* **Improvements**
* Updated probe behavior to support a wider range of head counts and
coordinate mode selection across probe windows.
* Refined launch planning for Blackwell workloads, including workspace
sizing when probe data is used.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [e994301](https://github.com/flashinfer-ai/flashinfer/commit/e994301f8f44020812a5c4ee768b1248dc668551)

- **作者**: Hua Huang
- **时间**: 2026-12-08T19:04:35Z
- **提交信息**: perf(moe): firefly: locality domains on SM100 / SM103; long-batch PDL and K-256 gate/up by die on SM107 (#10460)

## 📌 Description

Follow-up to #9995 and #10276 (the experimental **firefly** NVFP4 routed
MoE backend). Five commits:

1. **Locality domains on SM100 / SM103** (`perf(moe): firefly: locality
domains on SM100 / SM103`). GB200 and GB300 drivers report two locality
domains (read with cuda-bindings 13.4 or later).
`FireflyNvfp4Config.prepare_weights(..., localize=...)`, so far used on
SM107 only, now takes effect there too: each expert of at least 4 MiB
keeps its two halves of rows in the two dies' memory, and the long
batches run their grouped GEMMs by die (`schedule_die`, with the
ordinary weights' tiles), except a non-gated gate/up from 128 routes per
expert and, after a CTA-pair gate/up, a down other than the token-major
CTA pairs (it skips the gate/up pairs' empty padding blocks). Short
batches and the direct path do not run by die there (by die they were
1-5% slower at M = 2-8). Over the `"split"` layout the direct path now
takes the N tiles of the two halves in turn, so that every wave reads
both dies' memory (also on SM107). Without `localize`, the kernel
launches on SM100 / SM103 do not change: a census of the configuration
and arguments of every launch (nine shapes x 39 M x both finalize and
input-scale settings) is identical to main's.
2. **Docs** (`docs(moe): firefly: where locality domains pay on SM100 /
SM103`): README, the die rules', `localize_weights`'s and
`FireflyNvfp4Config.prepare_weights`'s docstrings; the last is the only
change outside `flashinfer/experimental/`.
3. **SM107** (`perf(moe): firefly on SM107: long-batch PDL for 1-CTA
downs, gate/up by die in K 256`):
- Long batches at H > 1024: the gate/up triggers its dependents once its
TMEM is allocated (`GroupedGemm(trigger_early)`), and a 1-CTA down GEMM
launches with PDL through the existing `launch_pdl` path, loading its
first stages' weights before `griddepcontrol.wait`. Its TMA descriptor
copies go to a second half of the `tmaps` workspace, apart from the
gate/up's. CTA-pair downs launch as before. Not at H = 1024 (Nemotron 3
Super), where early 1-CTA downs were up to 3.7% slower.
- Short batches by die at H <= 4096 (`schedule_die.die_gate_up_k256`):
the weight-major gate/up at block_m 32 (64 where its K-512 stages fit)
takes K tiles of 256 to stay within 227 KB of shared memory; above that,
SM107's oversized shared-memory mode leaves no L1 data cache. Above H =
4096 the longer K loops want the weights in flight more (1.6-2.4%
slower), so they keep K 512.
4. **Refactor** (`refactor(moe): firefly: the die rules of every
architecture in schedule_die`): the decisions over weights split on the
dies' memory, so far spread over `schedule.Rules`,
`schedule_sm107.Rules` and a separate SM100 / SM103 class, move to one
module, `schedule_die` (`DieRules` gives each decision by architecture;
`CuteMoE` takes `rules` and `die_rules`); dead code and stale docstrings
go too. It changes no launch: a census of every launch with ordinary,
`"split"` and `"copy"` weights, on SM107 and with SM100 / SM103 device
properties, and the PTX of the kernels it touches are byte-identical
before and after.
5. **Review fixes** (`fix(moe): firefly: split weights without die
rules; tests and benchmark options`): since the fourth commit `CuteMoE`
raised an `AttributeError` on weights in the split layout where it has
no die rules (a GPU that reports one locality domain); there the direct
path keeps its ordinary limits, and the kernels address the split
layout. On SM100 / SM103, whose die schedule keeps the ordinary weights'
tiles, the workspace is sized once, for the ordinary weights.
`benchmarks/experimental/bench_firefly_moe.py` takes `firefly:split` /
`firefly:copy` backends and `--route-weights`. Docstrings: the
power-limit geometric mean of SM100 / SM103 by die is over the cells
that reach the limit; `long_by_die` and `localize_weights` name what
SM100 / SM103 run off-die. No launch changes: the census is
byte-identical before and after, on SM107, on GB200 and with SM100 /
SM103 device properties.

All changes only reschedule: with the unfused finalize the outputs are
bit-identical to main's.

Implementation and measurements were assisted by Claude Opus 5.5; the
author reviewed the code and takes responsibility for it.

## 🔍 Related Issues

Tracking issue: #9994. Follows #9995 (SM100 / SM103) and #10276 (SM107).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

  Suggested CI test targets: `tests/experimental/test_firefly_moe.py`

Results on this branch (or, where noted, on an earlier commit of it with
the same launches):

- `pytest tests/experimental/test_firefly_moe.py`: Rubin (SM107, two
GPUs visible) 74 passed, 2 skipped (the SM100 / SM103 die-rules test);
GB200 and GB300 71 passed, 5 skipped (the SM107-only tests), and
`tests/cpu/moe` 398 passed on both. The first commit adds a test of the
SM100 / SM103 die rules and runs the split-layout tests on SM100 / SM103
GPUs with two locality domains. The review fixes add a test of split
weights without die rules (output bits equal to the ordinary weights'),
a test of SM107's long-batch PDL (both finalize settings: graph replays
of new inputs against the reference and, unfused, the bits of the same
kernels launched without PDL), and check the direct path's two kernels
in the SM100 / SM103 test.
- End-to-end against an FP32 reference, CUDA graph replays with new
inputs: GB200, nine shapes x seven settings (per-token, per-tensor,
`"split"` and `"copy"` with the unfused finalize; fused), 945 / 945, the
unfused outputs bit-identical to saved reference outputs; Rubin, nine
shapes x M = 1, 4, 64, 1024, 4096 x two settings (ordinary weights,
per-token, unfused; `"split"`, per-tensor, fused), plus `"copy"`,
per-token, unfused at M = 64, 2048: 108 / 108. On earlier commits:
Rubin, nine shapes x M = 1-16384 x six settings, 810 / 810; GB300, seven
settings, 945 / 945. Fused outputs within the tolerance (relative RMSE
at most 0.0064).
- In every timed unfused cell below, the outputs of the two sides were
compared: identical.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 / SM107. The locality-domain tests
need a GPU with two locality domains (GB200, GB300, Rubin); the
die-schedule tests are split between SM107 and SM100 / SM103.
- CUDA Toolkit: any (tested with 13.4).
- Environment variables: none.
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl`; `cuda-bindings` >= 13.4 for the
locality-domain tests (earlier versions report one domain).

## 🔬 Experimental Track

- [x] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #9994
- [x] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [x] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [x] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [x] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [x] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

```experimental-tests
tests/experimental/test_firefly_moe.py
```

## 📈 Performance

Speedup = time before / time after (> 1: this PR faster). "Before" is
main `0ad3ea0ad`, whose firefly code main `5013c1838` (this branch's
base) still has; the fourth and fifth commits change no launch, so the
numbers hold for this branch. Nine routed-MoE shapes (in the details
below) x M = 1-16384 tokens, pre-routed ids with FP32 routing weights.

How it was measured: every ratio comes from one process that times both
versions in alternating blocks of CUDA graph replays (L2 flushed before
each replay; CUPTI span from the first kernel's start to the last
kernel's end, so GPU time only, no compilation or host time). Cells
where the GPU reaches its power limit are timed in the steady state
after 2 s of continuous replays (marked P), the others in short bursts.
Each ratio has a 95% interval over rounds; cells whose interval of this
PR's time over main's reached above 1.01 (a speedup possibly below 1 /
1.01) were rerun on another GPU in the reverse order. Absolute times
move by 2-3% between processes and GPUs, which is why both versions
share a process. `benchmarks/experimental/bench_firefly_moe.py
--backends firefly,firefly:split,firefly:copy --route-weights fp32`
times one version over the ordinary and the localized weights (each in
its own CUDA graph, one after another rather than alternating).

**Rubin (SM107).** Main's schedule is reproduced in the same process by
an experiment-only switch on this branch (its launches identical to
main's by the census). Only the cells whose launches change are listed
and timed (the census again), plus the cells that run the direct path
over `"split"` (DSV3, DSV4.1F and GLM-5.3F at M = 1: its new tile order,
a code change the census does not see). Both sides use the same
`localize` setting. A/A (main against itself): 0.991-1.009.

| Weights, activations, finalize | changed cells | slower > 1% | within
1% | faster > 1% | geomean | lowest | highest |
|---|---:|---:|---:|---:|---:|---|---|
| ordinary weights, per-token, unfused | 16 | 0 | 9 | 7 | 1.013 | 1.000
(DSV3 M=2048) | 1.050 (Qwen3-30B M=1536) |
| ordinary weights, per-token, fused | 27 | 0 | 13 | 14 | 1.019 | 1.001
(Qwen3.8-2.4T M=4096) | 1.060 (Qwen3-30B M=1536) |
| ordinary weights, per-tensor, unfused | 16 | 0 | 10 | 6 | 1.011 |
0.995 (Qwen3.6-35B M=6144) | 1.047 (Qwen3-30B M=1536) |
| ordinary weights, per-tensor, fused | 27 | 0 | 13 | 14 | 1.018 | 1.002
(Qwen3.8-2.4T M=3072) | 1.064 (Qwen3-30B M=1536) |
| `localize="split"`, per-token, unfused | 29 | 0 | 16 | 13 | 1.013 |
1.001 (Qwen3.8-2.4T M=3072) | 1.050 (Qwen3-30B M=1536) |
| `localize="split"`, per-token, fused | 48 | 0 | 25 | 23 | 1.016 |
1.000 (Qwen3.8-2.4T M=4096) | 1.060 (Qwen3-30B M=1536) |
| `localize="split"`, per-tensor, unfused | 29 | 0 | 18 | 11 | 1.012 |
0.995 (Qwen3.6-35B M=6144) | 1.047 (Qwen3-30B M=1536) |
| `localize="split"`, per-tensor, fused | 48 | 0 | 24 | 24 | 1.016 |
1.002 (Qwen3.8-2.4T M=4096) | 1.064 (Qwen3-30B M=1536) |
| `localize="copy"`, per-token, unfused | 33 | 1 | 23 | 9 | 1.010 |
0.988 (Qwen3.6-35B M=1536) | 1.045 (Qwen3-30B M=1024) |
| `localize="copy"`, per-token, fused | 52 | 0 | 29 | 23 | 1.013 | 0.991
(Qwen3.6-35B M=1536) | 1.051 (Qwen3-30B M=2048) |
| `localize="copy"`, per-tensor, unfused | 33 | 0 | 23 | 10 | 1.011 |
0.994 (Qwen3.6-35B M=512) | 1.052 (Qwen3-30B M=1024) |
| `localize="copy"`, per-tensor, fused | 52 | 0 | 30 | 22 | 1.013 |
0.996 (Qwen3.6-35B M=384) | 1.054 (Qwen3-30B M=2048) |

- The long-batch PDL saves a few microseconds per call: up to 1.06x on
the small shapes (Qwen3-30B, Qwen3.6-35B, calls of 45-210 us),
1.000-1.011x on the larger ones.
- K 256 by die: 1.003-1.026x on the short batches of GLM-5.3F,
Muse-Spark and Nemotron 3 Ultra.
- The direct path under `"split"`, M = 1: DSV3 1.013-1.031x, DSV4.1F
1.008-1.015x, GLM-5.3F 1.005-1.018x. The other M <= 4 cells under
`"split"` (15 per setting, through the grouped GEMMs with main's
launches) were timed as controls: 0.993-1.005x; they are not in the
counts above.
- One cell slower by more than 1%: Qwen3.6-35B, `"copy"`, per-token,
unfused, M = 1536: 0.988 (fused 0.991), reproduced on four GPUs in both
orders. `"copy"` runs small experts by die as well, so K 256 reaches
them; at M = 768-1024 the same rule gives that shape 1.003-1.020x. Left
as is (`localize=True` means `"split"`, which keeps small experts on the
ordinary layout).

**GB200 (SM100).** Main ignores `localize` on SM100 / SM103, so the
change seen by a caller passing it is this branch's localized weights
against its ordinary weights, whose launches are identical to main's.
The six shapes with experts of at least 4 MiB, all 15 M per table (the
other shapes keep the ordinary layout under `"split"`). A/A (ordinary
weights against themselves): 0.989-1.014.

| GPU, weights, activations, finalize | cells | slower > 1% | within 1%
| faster > 1% | geomean | lowest | highest |
|---|---:|---:|---:|---:|---:|---|---|
| GB200, `localize="split"`, per-token, unfused | 90 | 2 | 65 | 23 |
1.011 | 0.985 (Nemo3-Ultra M=1) | 1.091 (Muse-Spark M=4096) |
| GB200, `localize="split"`, per-token, fused | 90 | 0 | 65 | 25 | 1.013
| 0.993 (GLM-5.3F M=4) | 1.104 (DSV3 M=4096) |
| GB200, `localize="split"`, per-tensor, unfused | 90 | 0 | 66 | 24 |
1.011 | 0.991 (Nemo3-Ultra M=1) | 1.091 (Qwen3.8-2.4T M=8192) |
| GB200, `localize="split"`, per-tensor, fused | 90 | 0 | 65 | 25 |
1.013 | 0.990 (Qwen3.8-2.4T M=4) | 1.106 (DSV3 M=4096) |
| GB200, `localize="copy"`, per-token, unfused | 90 | 0 | 70 | 20 |
1.011 | 0.996 (Nemo3-Ultra M=1) | 1.095 (Qwen3.8-2.4T M=8192) |
| GB200, `localize="copy"`, per-token, fused | 90 | 0 | 68 | 22 | 1.013
| 0.995 (DSV4.1F M=2) | 1.103 (DSV3 M=4096) |
| GB200, `localize="copy"`, per-tensor, unfused | 90 | 0 | 68 | 22 |
1.012 | 0.991 (DSV4.1F M=2) | 1.089 (Muse-Spark M=4096) |
| GB200, `localize="copy"`, per-tensor, fused | 90 | 0 | 67 | 23 | 1.013
| 0.994 (GLM-5.3F M=2) | 1.105 (DSV3 M=4096) |

- The long batches (M >= 2048) gain up to 1.11x at the power limit: by
die, the traffic between the dies' L2 caches nearly vanishes, and at the
power limit the SM clock runs higher.
- `"split"` costs M <= 4 up to about 1.5% (reproduced on reruns:
Nemotron 3 Ultra M = 1, Qwen3.8-2.4T M = 4; DSV3 M = 2-4 on one of four
GPUs): the short batches and the direct path read half of each tile from
the other die's memory. `"copy"` keeps the ordinary weights for them, at
the cost of twice the weight memory.

<details>
<summary>Shapes and per-cell tables</summary>

| Column | Model (routed experts) | H | I | top_k | E | Activation |
|---|---|---:|---:|---:|---:|---|
| Qwen3-30B | Qwen3-30B-A3B | 2048 | 768 | 8 | 128 | SwiGLU |
| Qwen3.6-35B | Qwen3.6-35B-A3B | 2048 | 512 | 8 | 256 | SwiGLU |
| DSV3 | DeepSeek-V3 | 7168 | 2048 | 8 | 256 | SwiGLU |
| DSV4.1F | DeepSeek-V4.1-Flash | 5120 | 2304 | 6 | 384 | SwiGLU |
| GLM-5.3F | GLM-5.3-Flash | 4096 | 2048 | 8 | 288 | SwiGLU |
| Qwen3.8-2.4T | Qwen3.8-2.4T-A95B | 8192 | 2048 | 10 | 512 | SwiGLU |
| Muse-Spark | Muse-Spark-Open-816B-A42B (latent MoE) | 4096 | 4096 | 8
| 256 | SwiGLU |
| Nemo3-Super | Nemotron 3 Super 120B-A12B (latent MoE) | 1024 | 2688 |
22 | 512 | ReLU2 |
| Nemo3-Ultra | Nemotron 3 Ultra 550B-A55B (latent MoE) | 2048 | 5120 |
22 | 512 | ReLU2 |

Each cell: the speedup (**bold**: faster by more than 1%, *italic*:
slower by more than 1%) and main's time in us (this PR's time = main's /
speedup); P: steady state at the power limit; "=": launches identical to
main's.

**Rubin, ordinary weights, per-token activations, unfused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1024 | **1.047**<br>46.6 | = | = | = | = | = | = | = |
| 1536 | **1.050**<br>50.7 | = | = | = | = | = | = | 1.003<br>512.6 |
| 2048 | = | **1.022**<br>61.5 | 1.000<br>537.4 P | = | 1.003<br>344.0 |
= | 1.004<br>579.2 P | 1.005<br>522.4 |
| 3072 | = | **1.023**<br>68.8 | = | = | = | 1.001<br>1181 P | = | = |
| 4096 | = | **1.018**<br>83.1 | = | 1.002<br>623.5 P | = | = | = | = |
| 6144 | = | 1.005<br>101.8 | = | = | = | = | = | = |
| 8192 | = | **1.015**<br>122.6 | = | = | = | = | = | = |
| 12288 | = | **1.011**<br>163.6 | = | = | = | = | = | = |
| 16384 | = | 1.006<br>206.3 | = | = | = | = | = | = |

**Rubin, ordinary weights, per-token activations, fused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1024 | **1.050**<br>45.5 | = | = | = | = | = | = | = |
| 1536 | **1.060**<br>48.7 | = | = | = | = | = | = | 1.006<br>507.7 P |
| 2048 | **1.050**<br>58.1 | **1.048**<br>59.8 | 1.004<br>512.2 P | = |
1.008<br>338.7 | = | 1.007<br>579.0 P | 1.005<br>515.4 P |
| 3072 | = | **1.043**<br>63.3 | 1.004<br>528.5 P | = | 1.007<br>347.1 |
1.002<br>1146 P | 1.007<br>589.7 P | = |
| 4096 | **1.028**<br>76.1 | **1.033**<br>76.4 | = | 1.004<br>617.9 P |
**1.010**<br>375.1 P | 1.001<br>1172 P | = | = |
| 6144 | **1.028**<br>99.1 | **1.028**<br>92.0 | = | 1.004<br>637.4 P |
= | 1.002<br>1354 P | = | = |
| 8192 | **1.024**<br>121.5 | **1.022**<br>110.3 | = | = | = | = | = | =
|
| 12288 | = | **1.019**<br>145.5 | = | = | = | = | = | = |
| 16384 | = | **1.014**<br>183.6 | = | = | = | = | = | = |

**Rubin, ordinary weights, per-tensor activations, unfused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1024 | **1.045**<br>46.1 | = | = | = | = | = | = | = |
| 1536 | **1.047**<br>50.0 | = | = | = | = | = | = | 1.004<br>514.4 P |
| 2048 | = | **1.022**<br>61.5 | 1.000<br>535.0 | = | 1.002<br>343.6 | =
| 1.002<br>573.4 P | 1.004<br>525.5 P |
| 3072 | = | **1.017**<br>68.1 | = | = | = | 1.001<br>1173 P | = | = |
| 4096 | = | **1.015**<br>81.8 | = | 1.001<br>622.9 P | = | = | = | = |
| 6144 | = | 0.995<br>99.7 | = | = | = | = | = | = |
| 8192 | = | 1.009<br>120.3 | = | = | = | = | = | = |
| 12288 | = | **1.011**<br>160.6 | = | = | = | = | = | = |
| 16384 | = | 1.005<br>202.4 | = | = | = | = | = | = |

**Rubin, ordinary weights, per-tensor activations, fused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1024 | **1.058**<br>45.7 | = | = | = | = | = | = | = |
| 1536 | **1.064**<br>48.8 | = | = | = | = | = | = | 1.002<br>508.6 |
| 2048 | **1.042**<br>57.5 | **1.044**<br>59.6 | 1.003<br>510.9 P | = |
1.007<br>335.6 P | = | 1.004<br>571.0 P | 1.003<br>516.5 P |
| 3072 | = | **1.037**<br>62.9 | 1.003<br>526.6 P | = | 1.006<br>345.2 P
| 1.002<br>1147 P | 1.005<br>583.5 P | = |
| 4096 | **1.027**<br>74.5 | **1.030**<br>76.1 | = | 1.004<br>623.1 P |
**1.011**<br>371.9 P | 1.002<br>1172 P | = | = |
| 6144 | **1.030**<br>97.4 | **1.026**<br>90.4 | = | 1.004<br>641.8 P |
= | 1.003<br>1350 P | = | = |
| 8192 | **1.025**<br>118.9 | **1.023**<br>109.4 | = | = | = | = | = | =
|
| 12288 | = | **1.018**<br>143.0 | = | = | = | = | = | = |
| 16384 | = | **1.014**<br>180.6 | = | = | = | = | = | = |

**Rubin, `localize="split"`, per-token activations, unfused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | = | = | **1.028**<br>25.0 | 1.008<br>18.7 | **1.018**<br>17.9 | =
| = | = |
| 256 | = | = | = | = | = | = | = | 1.005<br>376.4 |
| 384 | = | = | = | = | 1.008<br>247.2 | = | 1.005<br>428.8 |
1.006<br>379.8 |
| 512 | = | = | = | = | 1.010<br>250.0 | = | 1.007<br>432.0 |
1.006<br>386.9 |
| 768 | = | = | = | = | **1.016**<br>255.8 | = | = | **1.020**<br>423.8
|
| 1024 | **1.047**<br>46.6 | = | = | = | = | = | = | **1.017**<br>434.1
|
| 1536 | **1.050**<br>50.7 | = | = | = | = | = | = | 1.005<br>429.1 P |
| 2048 | = | **1.022**<br>61.5 | 1.004<br>474.1 | = | 1.007<br>298.2 | =
| 1.004<br>498.4 | 1.005<br>440.1 P |
| 3072 | = | **1.023**<br>68.8 | = | = | = | 1.001<br>1048 P | = | = |
| 4096 | = | **1.018**<br>83.1 | = | **1.011**<br>552.2 P | = | = | = |
= |
| 6144 | = | 1.005<br>101.8 | = | = | = | = | = | = |
| 8192 | = | **1.015**<br>122.6 | = | = | = | = | = | = |
| 12288 | = | **1.011**<br>163.6 | = | = | = | = | = | = |
| 16384 | = | 1.006<br>206.3 | = | = | = | = | = | = |

**Rubin, `localize="split"`, per-token activations, fused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | = | = | **1.013**<br>23.6 | **1.015**<br>17.8 | 1.005<br>16.9 | =
| = | = |
| 256 | = | = | = | = | = | = | = | 1.007<br>375.2 |
| 384 | = | = | = | = | **1.017**<br>249.0 | = | **1.017**<br>435.7 |
1.007<br>376.8 |
| 512 | = | = | = | = | **1.018**<br>249.1 | = | **1.019**<br>437.1 |
1.006<br>381.2 |
| 768 | = | = | = | = | **1.022**<br>252.1 | = | 1.007<br>449.5 |
**1.021**<br>419.5 |
| 1024 | **1.050**<br>45.5 | = | = | = | 1.008<br>263.4 | = |
1.008<br>452.9 | **1.018**<br>427.9 |
| 1536 | **1.060**<br>48.7 | = | = | = | 1.006<br>268.9 | = |
1.007<br>461.1 | 1.007<br>419.9 |
| 2048 | **1.050**<br>58.1 | **1.048**<br>59.8 | 1.008<br>437.3 | = |
**1.010**<br>279.9 | = | 1.005<br>489.4 | 1.007<br>424.3 P |
| 3072 | = | **1.043**<br>63.3 | 1.003<br>464.8 P | = | 1.009<br>293.5 P
| 1.001<br>1025 P | 1.006<br>505.6 P | = |
| 4096 | **1.028**<br>76.1 | **1.033**<br>76.4 | 1.007<br>563.9 P |
1.005<br>542.4 | 1.009<br>308.7 P | 1.000<br>1048 P | 1.005<br>590.4 P |
= |
| 6144 | **1.028**<br>99.1 | **1.028**<br>92.0 | = | 1.006<br>561.1 P |
= | 1.002<br>1149 P | = | = |
| 8192 | **1.024**<br>121.5 | **1.022**<br>110.3 | = | 1.006<br>661.7 P
| = | = | = | = |
| 12288 | = | **1.019**<br>145.5 | = | = | = | = | = | = |
| 16384 | = | **1.014**<br>183.6 | = | = | = | = | = | = |

**Rubin, `localize="split"`, per-tensor activations, unfused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | = | = | **1.031**<br>24.9 | 1.008<br>18.8 | **1.014**<br>18.0 | =
| = | = |
| 256 | = | = | = | = | = | = | = | 1.005<br>376.6 |
| 384 | = | = | = | = | 1.008<br>247.3 | = | 1.005<br>428.7 |
1.006<br>380.0 |
| 512 | = | = | = | = | 1.010<br>249.8 | = | 1.008<br>432.1 |
1.006<br>387.2 |
| 768 | = | = | = | = | **1.012**<br>255.1 | = | = | **1.020**<br>423.8
|
| 1024 | **1.045**<br>46.1 | = | = | = | = | = | = | **1.019**<br>433.7
|
| 1536 | **1.047**<br>50.0 | = | = | = | = | = | = | 1.006<br>427.5 |
| 2048 | = | **1.022**<br>61.5 | 1.004<br>478.5 | = | 1.008<br>298.0 | =
| 1.004<br>499.2 P | 1.006<br>436.1 |
| 3072 | = | **1.017**<br>68.1 | = | = | = | 1.000<br>1076 P | = | = |
| 4096 | = | **1.015**<br>81.8 | = | 1.009<br>552.0 P | = | = | = | = |
| 6144 | = | 0.995<br>99.7 | = | = | = | = | = | = |
| 8192 | = | 1.009<br>120.3 | = | = | = | = | = | = |
| 12288 | = | **1.011**<br>160.6 | = | = | = | = | = | = |
| 16384 | = | 1.005<br>202.4 | = | = | = | = | = | = |

**Rubin, `localize="split"`, per-tensor activations, fused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | = | = | **1.024**<br>23.8 | **1.011**<br>17.9 | **1.012**<br>16.9
| = | = | = |
| 256 | = | = | = | = | = | = | = | 1.005<br>372.6 |
| 384 | = | = | = | = | **1.021**<br>249.7 | = | **1.017**<br>435.6 |
1.006<br>374.2 |
| 512 | = | = | = | = | **1.023**<br>250.2 | = | **1.018**<br>437.2 |
1.006<br>380.5 |
| 768 | = | = | = | = | **1.026**<br>252.8 | = | 1.007<br>449.2 |
**1.021**<br>415.0 |
| 1024 | **1.058**<br>45.7 | = | = | = | 1.007<br>263.3 | = |
1.007<br>451.2 | **1.019**<br>423.0 |
| 1536 | **1.064**<br>48.8 | = | = | = | 1.004<br>269.5 | = |
1.006<br>459.5 | 1.007<br>414.1 |
| 2048 | **1.042**<br>57.5 | **1.044**<br>59.6 | 1.009<br>444.9 | = |
1.010<br>282.5 | = | 1.005<br>490.2 P | 1.007<br>419.9 P |
| 3072 | = | **1.037**<br>62.9 | 1.004<br>475.7 P | = |
**1.011**<br>295.9 | 1.003<br>1043 P | 1.006<br>505.4 P | = |
| 4096 | **1.027**<br>74.5 | **1.030**<br>76.1 | 1.004<br>569.0 P |
1.004<br>542.0 | 1.008<br>307.3 P | 1.002<br>1065 P | 1.005<br>587.9 P |
= |
| 6144 | **1.030**<br>97.4 | **1.026**<br>90.4 | = | 1.006<br>560.8 P |
= | 1.003<br>1172 P | = | = |
| 8192 | **1.025**<br>118.9 | **1.023**<br>109.4 | = | 1.006<br>658.5 P
| = | = | = | = |
| 12288 | = | **1.018**<br>143.0 | = | = | = | = | = | = |
| 16384 | = | **1.014**<br>180.6 | = | = | = | = | = | = |

**Rubin, `localize="copy"`, per-token activations, unfused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 192 | 1.002<br>33.6 | = | = | = | = | = | = | = |
| 256 | 1.002<br>34.2 | = | = | = | = | = | = | 1.007<br>378.8 |
| 384 | = | 0.995<br>40.3 | = | = | 1.006<br>247.3 | = | 1.003<br>427.9
| 1.007<br>382.2 |
| 512 | = | 0.994<br>41.4 | = | = | 1.006<br>248.7 | = | 1.005<br>431.0
| 1.007<br>390.2 |
| 768 | = | **1.018**<br>47.6 | = | = | 1.010<br>253.8 | = | = |
**1.020**<br>422.9 |
| 1024 | **1.045**<br>44.0 | 1.009<br>49.2 | = | = | = | = | = |
**1.018**<br>438.9 |
| 1536 | **1.044**<br>47.1 | *0.988*<br>55.5 | = | = | = | = | = |
1.004<br>430.5 |
| 2048 | = | **1.035**<br>58.1 | 1.004<br>479.2 | = | 1.007<br>300.6 | =
| 1.000<br>503.9 | 1.005<br>440.1 |
| 3072 | = | **1.033**<br>65.1 | = | = | = | 1.001<br>1048 P | = | = |
| 4096 | = | **1.015**<br>77.5 | = | 1.009<br>551.4 P | = | = | = | = |
| 6144 | = | **1.012**<br>97.3 | = | = | = | = | = | = |
| 8192 | = | 0.997<br>120.2 | = | = | = | = | = | = |
| 12288 | = | 1.006<br>163.2 | = | = | = | = | = | = |
| 16384 | = | 1.006<br>206.2 | = | = | = | = | = | = |

**Rubin, `localize="copy"`, per-token activations, fused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 192 | 0.998<br>33.4 | = | = | = | = | = | = | = |
| 256 | 0.999<br>34.4 | = | = | = | = | = | = | 1.006<br>372.8 |
| 384 | = | 0.998<br>41.8 | = | = | **1.017**<br>248.9 | = |
**1.021**<br>438.3 | 1.006<br>374.3 |
| 512 | = | 0.996<br>42.7 | = | = | **1.019**<br>249.7 | = |
**1.022**<br>440.7 | 1.006<br>380.4 |
| 768 | = | **1.013**<br>51.6 | = | = | **1.021**<br>252.3 | = |
1.006<br>450.4 | **1.021**<br>415.6 |
| 1024 | **1.047**<br>41.9 | 1.003<br>53.2 | = | = | 1.008<br>263.4 | =
| 1.007<br>453.4 | **1.018**<br>423.7 |
| 1536 | **1.039**<br>43.8 | 0.991<br>56.7 | = | = | 1.005<br>269.0 | =
| 1.005<br>463.1 | 1.008<br>415.2 |
| 2048 | **1.051**<br>52.3 | **1.035**<br>55.0 | 1.006<br>436.1 | = |
**1.011**<br>280.0 | = | 1.005<br>496.0 P | 1.006<br>420.4 P |
| 3072 | = | **1.032**<br>58.5 | 1.005<br>465.6 P | = |
**1.010**<br>292.3 | 1.001<br>1023 P | 1.004<br>514.5 P | = |
| 4096 | **1.023**<br>72.7 | **1.040**<br>76.2 | 1.004<br>563.0 P |
1.005<br>549.5 | 1.009<br>307.5 P | 1.001<br>1044 P | 1.004<br>604.3 P |
= |
| 6144 | **1.028**<br>97.8 | **1.036**<br>89.6 | = | 1.004<br>569.5 P |
= | 1.002<br>1140 P | = | = |
| 8192 | **1.023**<br>121.2 | **1.028**<br>112.1 | = | 1.003<br>665.6 P
| = | = | = | = |
| 12288 | = | **1.017**<br>144.8 | = | = | = | = | = | = |
| 16384 | = | **1.015**<br>182.6 | = | = | = | = | = | = |

**Rubin, `localize="copy"`, per-tensor activations, unfused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 192 | 1.002<br>33.8 | = | = | = | = | = | = | = |
| 256 | 1.004<br>34.5 | = | = | = | = | = | = | 1.005<br>376.5 |
| 384 | = | 1.000<br>39.9 | = | = | 1.006<br>246.9 | = | 1.006<br>428.9
| 1.006<br>379.9 |
| 512 | = | 0.994<br>41.1 | = | = | 1.006<br>248.7 | = | 1.008<br>431.9
| 1.006<br>387.2 |
| 768 | = | **1.020**<br>46.7 | = | = | 1.009<br>253.7 | = | = |
**1.020**<br>422.9 |
| 1024 | **1.052**<br>44.1 | 1.008<br>48.7 | = | = | = | = | = |
**1.018**<br>433.3 |
| 1536 | **1.049**<br>47.5 | 1.001<br>54.7 | = | = | = | = | = |
1.005<br>428.3 P |
| 2048 | = | **1.030**<br>57.0 | 1.003<br>473.6 | = | 1.007<br>300.8 | =
| 1.004<br>499.6 P | 1.005<br>438.8 P |
| 3072 | = | **1.034**<br>63.8 | = | = | = | 1.000<br>1077 P | = | = |
| 4096 | = | **1.022**<br>77.8 | = | 1.004<br>554.6 P | = | = | = | = |
| 6144 | = | **1.012**<br>96.7 | = | = | = | = | = | = |
| 8192 | = | **1.012**<br>118.2 | = | = | = | = | = | = |
| 12288 | = | 1.004<br>160.3 | = | = | = | = | = | = |
| 16384 | = | 1.007<br>202.6 | = | = | = | = | = | = |

**Rubin, `localize="copy"`, per-tensor activations, fused finalize**

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 192 | 0.999<br>33.6 | = | = | = | = | = | = | = |
| 256 | 1.001<br>34.4 | = | = | = | = | = | = | 1.006<br>372.6 |
| 384 | = | 0.996<br>41.5 | = | = | **1.018**<br>249.0 | = |
**1.017**<br>435.8 | 1.006<br>374.2 |
| 512 | = | 0.996<br>42.6 | = | = | **1.019**<br>249.4 | = |
**1.018**<br>437.0 | 1.006<br>380.6 |
| 768 | = | **1.014**<br>51.1 | = | = | **1.021**<br>252.2 | = |
1.008<br>449.4 | **1.020**<br>414.3 |
| 1024 | **1.043**<br>41.8 | 1.007<br>52.7 | = | = | 1.007<br>263.1 | =
| 1.007<br>452.5 | **1.019**<br>422.9 |
| 1536 | **1.040**<br>43.4 | 0.997<br>56.7 | = | = | 1.007<br>268.3 | =
| 1.006<br>460.2 | 1.007<br>414.5 |
| 2048 | **1.054**<br>51.8 | **1.036**<br>54.3 | 1.007<br>436.7 | = |
**1.011**<br>279.5 | = | 1.007<br>489.4 | 1.007<br>420.0 P |
| 3072 | = | **1.035**<br>58.2 | 1.004<br>465.2 P | = | 1.010<br>293.2 P
| 1.001<br>1025 P | 1.006<br>505.5 P | = |
| 4096 | **1.026**<br>73.0 | **1.041**<br>74.5 | 1.006<br>564.9 P |
1.004<br>542.3 | 1.009<br>308.3 P | 1.000<br>1048 P | 1.005<br>590.8 P |
= |
| 6144 | **1.029**<br>96.5 | **1.027**<br>87.0 | = | 1.006<br>561.0 P |
= | 1.002<br>1150 P | = | = |
| 8192 | **1.024**<br>120.5 | **1.024**<br>109.5 | = | 1.006<br>662.2 P
| = | = | = | = |
| 12288 | = | **1.016**<br>142.3 | = | = | = | = | = | = |
| 16384 | = | **1.014**<br>179.5 | = | = | = | = | = | = |

**GB200, `localize="split"` against main (ordinary weights), per-token
activations, unfused finalize**

| M | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T | Muse-Spark |
Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1.001<br>35.1 | 1.007<br>25.3 | 1.005<br>23.8 | **1.021**<br>51.9
| 1.008<br>40.6 | *0.985*<br>45.6 |
| 2 | 0.990<br>62.6 | 1.006<br>42.0 | 1.001<br>39.2 | 0.993<br>86.0 |
0.991<br>69.0 | 0.996<br>77.8 |
| 4 | *0.986*<br>105.6 | **1.014**<br>68.8 | 0.993<br>68.1 |
0.990<br>156.4 | 0.997<br>118.8 | 0.997<br>136.8 |
| 8 | 1.004<br>202.1 | **1.011**<br>124.3 | 1.000<br>112.0 |
1.001<br>280.7 | 0.996<br>226.9 | 0.999<br>239.7 |
| 16 | 0.999<br>349.3 | 0.999<br>224.5 | 1.000<br>194.7 | 0.999<br>514.9
| 0.998<br>397.5 | 0.999<br>404.5 |
| 32 | 0.998<br>548.0 | 0.999<br>402.3 | 0.998<br>329.6 | 0.999<br>894.5
| 0.998<br>624.6 | 0.999<br>612.6 |
| 64 | 0.999<br>697.6 | 0.999<br>595.7 | 0.999<br>432.6 | 1.000<br>1330
| 0.998<br>794.6 | 1.001<br>750.4 |
| 128 | 1.000<br>806.4 | 1.000<br>870.4 | 0.999<br>509.3 | 1.002<br>1724
| 0.998<br>918.0 | 1.001<br>796.6 |
| 256 | 1.001<br>828.0 | 0.999<br>982.8 | 1.001<br>532.7 | 1.003<br>1888
| 0.997<br>939.1 | 1.003<br>826.6 |
| 512 | 1.002<br>851.0 | 1.000<br>1002 | 1.002<br>542.5 | 1.001<br>1934
| 0.996<br>953.4 | 1.002<br>846.9 |
| 1024 | 0.999<br>913.6 | 1.001<br>1028 | 0.997<br>580.8 | 1.000<br>1965
| 0.995<br>1009 | 1.001<br>902.4 |
| 2048 | **1.017**<br>997.6 P | 0.999<br>1099 | **1.026**<br>637.7 P |
1.000<br>2120 | **1.010**<br>1071 P | **1.011**<br>964.7 P |
| 4096 | **1.081**<br>1260 P | 1.004<br>1186 P | **1.042**<br>711.4 P |
**1.025**<br>2322 P | **1.091**<br>1323 P | **1.037**<br>1427 P |
| 8192 | **1.075**<br>1983 P | **1.085**<br>1462 P | **1.068**<br>995.7
P | **1.088**<br>3242 P | **1.083**<br>2135 P | **1.022**<br>2172 P |
| 16384 | **1.042**<br>3354 P | **1.059**<br>2297 P | **1.050**<br>1852
P | 1.004<br>5193 P | **1.054**<br>3631 P | **1.030**<br>4061 P |

**GB200, `localize="split"` against main (ordinary weights), per-token
activations, fused finalize**

| M | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T | Muse-Spark |
Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1.004<br>33.6 | 1.005<br>24.1 | 1.004<br>22.6 | **1.020**<br>50.5
| 1.007<br>39.9 | 0.999<br>45.3 |
| 2 | 0.999<br>62.8 | 1.003<br>40.6 | 0.999<br>39.0 | 0.994<br>86.0 |
1.002<br>68.6 | 1.002<br>77.1 |
| 4 | 0.997<br>106.5 | **1.016**<br>68.3 | 0.993<br>67.8 |
0.995<br>157.4 | 0.999<br>119.1 | 0.998<br>136.0 |
| 8 | 0.994<br>200.1 | **1.011**<br>123.9 | 0.998<br>111.6 |
0.996<br>280.1 | 0.996<br>226.6 | 0.999<br>238.8 |
| 16 | 0.997<br>348.5 | 1.000<br>224.6 | 1.000<br>194.4 | 0.999<br>514.4
| 0.998<br>396.8 | 0.999<br>403.8 |
| 32 | 0.998<br>547.9 | 0.999<br>402.2 | 0.998<br>329.5 | 0.999<br>894.1
| 0.998<br>624.3 | 1.000<br>611.6 |
| 64 | 0.999<br>697.0 | 0.999<br>595.5 | 1.000<br>433.0 | 1.000<br>1329
| 0.999<br>794.5 | 1.000<br>748.0 |
| 128 | 0.999<br>804.3 | 1.000<br>870.2 | 1.000<br>509.0 | 1.001<br>1719
| 0.998<br>917.7 | 1.001<br>791.6 |
| 256 | 0.999<br>822.9 | 1.000<br>980.9 | 1.000<br>531.1 | 1.001<br>1868
| 0.997<br>939.0 | 1.003<br>818.1 |
| 512 | 1.000<br>832.7 | 1.000<br>994.8 | 1.000<br>536.2 | 1.000<br>1906
| 0.997<br>947.5 | 1.002<br>833.7 |
| 1024 | 0.998<br>881.1 | 1.001<br>1006 | 0.996<br>574.6 | 0.999<br>1917
| 0.996<br>1002 P | 1.001<br>876.5 |
| 2048 | **1.019**<br>931.0 P | 0.999<br>1074 P | **1.019**<br>604.4 P |
0.999<br>2030 P | **1.018**<br>1054 P | **1.013**<br>917.6 P |
| 4096 | **1.104**<br>1290 P | **1.030**<br>1177 P | **1.044**<br>682.6
P | **1.030**<br>2284 P | **1.082**<br>1400 P | **1.038**<br>1378 P |
| 8192 | **1.074**<br>1901 P | **1.076**<br>1511 P | **1.086**<br>983.2
P | **1.100**<br>3145 P | **1.088**<br>2170 P | **1.022**<br>2247 P |
| 16384 | **1.064**<br>3182 P | **1.062**<br>2303 P | **1.063**<br>1756
P | **1.081**<br>5505 P | **1.060**<br>3570 P | **1.010**<br>3829 P |

**GB200, `localize="split"` against main (ordinary weights), per-tensor
activations, unfused finalize**

| M | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T | Muse-Spark |
Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.998<br>35.0 | 1.006<br>25.2 | 1.002<br>23.6 | **1.018**<br>51.6
| 1.003<br>40.9 | 0.991<br>46.1 |
| 2 | 0.999<br>63.5 | 1.001<br>41.5 | 0.994<br>39.3 | 0.996<br>86.3 |
0.999<br>69.4 | 1.001<br>78.4 |
| 4 | 1.000<br>107.4 | 1.006<br>67.8 | 0.992<br>68.3 | 0.991<br>158.0 |
0.999<br>119.9 | 0.996<br>136.9 |
| 8 | 0.996<br>201.3 | **1.011**<br>124.2 | 0.997<br>111.9 |
0.996<br>280.5 | 0.996<br>227.4 | 0.999<br>239.6 |
| 16 | 0.997<br>349.2 | 1.001<br>224.6 | 0.999<br>194.5 | 0.998<br>514.2
| 0.997<br>397.2 | 0.999<br>404.4 |
| 32 | 0.997<br>547.8 | 1.000<br>402.5 | 0.998<br>329.8 | 0.999<br>894.6
| 0.998<br>624.6 | 0.999<br>612.6 |
| 64 | 0.999<br>697.3 | 0.999<br>595.7 | 0.999<br>432.9 | 1.000<br>1330
| 0.998<br>794.8 | 1.001<br>751.0 |
| 128 | 1.000<br>806.5 | 1.000<br>870.5 | 0.999<br>509.1 | 1.002<br>1724
| 0.998<br>918.0 | 1.001<br>797.1 |
| 256 | 1.001<br>828.0 | 1.000<br>982.9 | 1.000<br>532.9 | 1.003<br>1888
| 0.996<br>938.9 | 1.003<br>826.8 |
| 512 | 1.002<br>849.5 | 1.000<br>1002 | 1.002<br>542.6 | 1.000<br>1934
| 0.995<br>952.9 | 1.003<br>846.8 |
| 1024 | 0.999<br>913.0 | 1.000<br>1026 | 0.997<br>581.5 | 1.000<br>1965
| 0.995<br>1009 | 1.001<br>902.4 P |
| 2048 | **1.029**<br>1002 P | 0.999<br>1099 | **1.019**<br>636.1 P |
1.000<br>2122 P | **1.010**<br>1069 P | **1.011**<br>966.8 P |
| 4096 | **1.086**<br>1294 P | **1.010**<br>1186 P | **1.028**<br>709.2
P | **1.027**<br>2312 P | **1.089**<br>1314 P | **1.031**<br>1471 P |
| 8192 | **1.070**<br>2009 P | **1.082**<br>1482 P | **1.067**<br>984.5
P | **1.091**<br>3330 P | **1.080**<br>2084 P | **1.022**<br>2262 P |
| 16384 | **1.057**<br>3392 P | **1.082**<br>2357 P | **1.058**<br>1827
P | **1.065**<br>5437 P | **1.053**<br>3572 P | **1.019**<br>4071 P |

**GB200, `localize="split"` against main (ordinary weights), per-tensor
activations, fused finalize**

| M | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T | Muse-Spark |
Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.996<br>33.9 | 1.007<br>24.0 | 1.001<br>22.7 | **1.018**<br>50.6
| 1.006<br>39.7 | 0.994<br>45.2 |
| 2 | 1.006<br>63.0 | 1.005<br>40.6 | 0.998<br>38.7 | 1.000<br>86.1 |
0.998<br>68.5 | 1.001<br>77.2 |
| 4 | 1.003<br>107.2 | **1.022**<br>68.5 | 0.997<br>68.0 |
0.990<br>157.3 | 1.001<br>119.2 | 0.998<br>135.8 |
| 8 | 0.995<br>200.1 | **1.011**<br>123.9 | 0.998<br>111.6 |
0.994<br>279.5 | 0.997<br>226.9 | 0.999<br>238.7 |
| 16 | 0.996<br>348.7 | 0.999<br>224.2 | 1.000<br>194.6 | 0.998<br>514.1
| 0.999<br>397.1 | 1.000<br>404.2 |
| 32 | 0.998<br>547.7 | 1.000<br>402.6 | 0.998<br>329.7 | 0.999<br>893.8
| 0.998<br>624.3 | 1.000<br>611.5 |
| 64 | 0.999<br>696.7 | 0.999<br>595.6 | 0.999<br>432.7 | 1.000<br>1329
| 0.998<br>794.1 | 1.000<br>748.8 |
| 128 | 0.999<br>804.5 | 1.000<br>870.6 | 0.999<br>508.5 | 1.000<br>1719
| 0.998<br>918.4 | 1.001<br>791.9 |
| 256 | 1.000<br>823.1 | 1.000<br>980.7 | 1.000<br>530.9 | 1.001<br>1868
| 0.997<br>938.9 | 1.003<br>818.2 |
| 512 | 1.000<br>832.4 | 1.000<br>994.7 | 1.000<br>536.6 | 0.999<br>1906
| 0.997<br>947.6 | 1.002<br>833.7 |
| 1024 | 0.999<br>880.5 | 1.001<br>1006 | 0.996<br>574.1 | 1.000<br>1916
| 0.996<br>1001 | 1.001<br>876.7 P |
| 2048 | **1.017**<br>927.3 P | 0.999<br>1073 | **1.018**<br>602.9 P |
0.999<br>2029 P | **1.015**<br>1050 P | **1.011**<br>919.6 P |
| 4096 | **1.106**<br>1255 P | **1.025**<br>1169 P | **1.040**<br>675.3
P | **1.028**<br>2273 P | **1.093**<br>1374 P | **1.038**<br>1402 P |
| 8192 | **1.067**<br>1882 P | **1.078**<br>1479 P | **1.081**<br>948.6
P | **1.086**<br>3059 P | **1.086**<br>2120 P | **1.017**<br>2254 P |
| 16384 | **1.063**<br>3159 P | **1.055**<br>2252 P | **1.067**<br>1735
P | **1.073**<br>5415 P | **1.063**<br>3508 P | **1.031**<br>3915 P |

**GB200, `localize="copy"` against main (ordinary weights), per-token
activations, unfused finalize**

| M | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T | Muse-Spark |
Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1.002<br>35.1 | 1.008<br>25.3 | 1.000<br>23.8 | 0.998<br>51.9 |
1.002<br>40.6 | 0.996<br>45.6 |
| 2 | 0.998<br>62.6 | 0.997<br>42.0 | 1.001<br>39.2 | 1.003<br>86.0 |
1.000<br>69.0 | 0.999<br>77.8 |
| 4 | 1.001<br>105.6 | 1.002<br>68.8 | 1.002<br>68.1 | 0.999<br>156.4 |
1.000<br>118.8 | 1.000<br>136.8 |
| 8 | 1.001<br>202.1 | 1.002<br>124.3 | 1.002<br>112.0 | 1.001<br>280.7
| 1.000<br>226.9 | 1.001<br>239.7 |
| 16 | 1.000<br>349.3 | 1.000<br>224.5 | 1.000<br>194.7 | 1.000<br>514.9
| 1.000<br>397.5 | 1.000<br>404.5 |
| 32 | 1.000<br>548.0 | 1.000<br>402.3 | 1.000<br>329.6 | 1.000<br>894.5
| 1.000<br>624.6 | 1.000<br>612.6 |
| 64 | 1.000<br>697.6 | 1.000<br>595.7 | 1.000<br>432.6 | 1.000<br>1330
| 1.000<br>794.6 | 1.000<br>750.4 |
| 128 | 1.000<br>806.4 | 1.000<br>870.4 | 1.000<br>509.3 | 1.000<br>1724
| 1.000<br>918.0 | 1.000<br>796.6 |
| 256 | 1.000<br>828.0 | 1.000<br>982.8 | 1.000<br>532.7 | 1.000<br>1888
| 1.000<br>939.1 | 1.000<br>826.6 |
| 512 | 1.000<br>851.0 | 1.000<br>1002 | 1.000<br>542.5 | 1.000<br>1934
| 1.000<br>953.4 | 1.000<br>846.9 |
| 1024 | 1.000<br>913.6 | 1.000<br>1028 | 1.000<br>580.8 | 1.000<br>1965
| 1.000<br>1009 | 1.000<br>902.4 |
| 2048 | **1.018**<br>997.6 P | 1.000<br>1099 | **1.025**<br>637.7 P |
1.000<br>2120 | **1.010**<br>1071 P | **1.011**<br>964.7 P |
| 4096 | **1.085**<br>1260 P | 1.005<br>1186 P | **1.042**<br>711.4 P |
**1.025**<br>2322 P | **1.087**<br>1323 P | **1.038**<br>1427 P |
| 8192 | **1.083**<br>1983 P | **1.080**<br>1462 P | **1.068**<br>995.7
P | **1.095**<br>3242 P | **1.083**<br>2135 P | **1.019**<br>2172 P |
| 16384 | **1.041**<br>3354 P | **1.059**<br>2297 P | **1.052**<br>1852
P | 1.002<br>5193 P | **1.056**<br>3631 P | **1.032**<br>4061 P |

**GB200, `localize="copy"` against main (ordinary weights), per-token
activations, fused finalize**

| M | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T | Muse-Spark |
Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.999<br>33.6 | 1.004<br>24.1 | 1.008<br>22.6 | 1.004<br>50.5 |
1.007<br>39.9 | 1.005<br>45.3 |
| 2 | 1.000<br>62.8 | 0.995<br>40.6 | 1.000<br>39.0 | 0.997<br>86.0 |
0.999<br>68.6 | 1.001<br>77.1 |
| 4 | 1.001<br>106.5 | 1.001<br>68.3 | 1.001<br>67.8 | 1.001<br>157.4 |
1.002<br>119.1 | 1.000<br>136.0 |
| 8 | 1.001<br>200.1 | 1.002<br>123.9 | 1.001<br>111.6 | 1.000<br>280.1
| 0.999<br>226.6 | 1.001<br>238.8 |
| 16 | 1.000<br>348.5 | 1.000<br>224.6 | 1.001<br>194.4 | 1.000<br>514.4
| 1.000<br>396.8 | 1.000<br>403.8 |
| 32 | 1.000<br>547.9 | 1.000<br>402.2 | 0.999<br>329.5 | 1.000<br>894.1
| 1.000<br>624.3 | 1.000<br>611.6 |
| 64 | 1.000<br>697.0 | 1.000<br>595.5 | 1.000<br>433.0 | 1.000<br>1329
| 1.000<br>794.5 | 1.000<br>748.0 |
| 128 | 1.000<br>804.3 | 1.000<br>870.2 | 1.000<br>509.0 | 1.000<br>1719
| 1.000<br>917.7 | 1.000<br>791.6 |
| 256 | 1.000<br>822.9 | 1.000<br>980.9 | 1.000<br>531.1 | 1.000<br>1868
| 1.000<br>939.0 | 1.000<br>818.1 |
| 512 | 1.000<br>832.7 | 1.000<br>994.8 | 1.000<br>536.2 | 1.000<br>1906
| 1.000<br>947.5 | 1.000<br>833.7 |
| 1024 | 1.000<br>881.1 | 1.000<br>1006 | 1.000<br>574.6 | 1.000<br>1917
| 1.000<br>1002 P | 1.000<br>876.5 |
| 2048 | **1.019**<br>931.0 P | 1.000<br>1074 P | **1.019**<br>604.4 P |
1.000<br>2030 P | **1.018**<br>1054 P | **1.013**<br>917.6 P |
| 4096 | **1.103**<br>1290 P | **1.030**<br>1177 P | **1.044**<br>682.6
P | **1.030**<br>2284 P | **1.085**<br>1400 P | **1.041**<br>1378 P |
| 8192 | **1.076**<br>1901 P | **1.075**<br>1511 P | **1.081**<br>983.2
P | **1.101**<br>3145 P | **1.095**<br>2170 P | **1.025**<br>2247 P |
| 16384 | **1.063**<br>3182 P | **1.059**<br>2303 P | **1.067**<br>1756
P | **1.079**<br>5505 P | **1.060**<br>3570 P | **1.011**<br>3829 P |

**GB200, `localize="copy"` against main (ordinary weights), per-tensor
activations, unfused finalize**

| M | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T | Muse-Spark |
Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.999<br>35.0 | 1.005<br>25.2 | 0.996<br>23.6 | 1.003<br>51.6 |
1.000<br>40.9 | 1.002<br>46.1 |
| 2 | 0.999<br>63.5 | 0.991<br>41.5 | 0.996<br>39.3 | 0.998<br>86.3 |
0.999<br>69.4 | 0.999<br>78.4 |
| 4 | 1.001<br>107.4 | 1.000<br>67.8 | 1.001<br>68.3 | 0.999<br>158.0 |
1.003<br>119.9 | 0.999<br>136.9 |
| 8 | 1.001<br>201.3 | 1.001<br>124.2 | 1.001<br>111.9 | 1.001<br>280.5
| 1.001<br>227.4 | 1.001<br>239.6 |
| 16 | 1.000<br>349.2 | 1.000<br>224.6 | 1.000<br>194.5 | 1.000<br>514.2
| 1.000<br>397.2 | 1.000<br>404.4 |
| 32 | 1.000<br>547.8 | 1.000<br>402.5 | 1.000<br>329.8 | 1.000<br>894.6
| 1.000<br>624.6 | 1.000<br>612.6 |
| 64 | 1.000<br>697.3 | 1.000<br>595.7 | 1.000<br>432.9 | 1.000<br>1330
| 1.000<br>794.8 | 1.000<br>751.0 |
| 128 | 1.000<br>806.5 | 1.000<br>870.5 | 1.000<br>509.1 | 1.000<br>1724
| 1.000<br>918.0 | 1.000<br>797.1 |
| 256 | 1.000<br>828.0 | 1.000<br>982.9 | 1.000<br>532.9 | 1.000<br>1888
| 1.000<br>938.9 | 1.000<br>826.8 |
| 512 | 1.000<br>849.5 | 1.000<br>1002 | 1.000<br>542.6 | 1.000<br>1934
| 1.000<br>952.9 | 1.000<br>846.8 |
| 1024 | 1.000<br>913.0 | 1.000<br>1026 | 1.000<br>581.5 | 1.000<br>1965
| 1.000<br>1009 | 1.000<br>902.4 P |
| 2048 | **1.029**<br>1002 P | 1.000<br>1099 | **1.020**<br>636.1 P |
1.000<br>2122 P | **1.010**<br>1069 P | **1.010**<br>966.8 P |
| 4096 | **1.085**<br>1294 P | **1.010**<br>1186 P | **1.029**<br>709.2
P | **1.028**<br>2312 P | **1.089**<br>1314 P | **1.033**<br>1471 P |
| 8192 | **1.072**<br>2009 P | **1.083**<br>1482 P | **1.066**<br>984.5
P | **1.076**<br>3330 P | **1.082**<br>2084 P | **1.028**<br>2262 P |
| 16384 | **1.057**<br>3392 P | **1.078**<br>2357 P | **1.055**<br>1827
P | **1.065**<br>5437 P | **1.054**<br>3572 P | **1.020**<br>4071 P |

**GB200, `localize="copy"` against main (ordinary weights), per-tensor
activations, fused finalize**

| M | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T | Muse-Spark |
Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | **1.010**<br>33.9 | 1.003<br>24.0 | 1.002<br>22.7 | 1.000<br>50.6
| 1.005<br>39.7 | 1.002<br>45.2 |
| 2 | 1.000<br>63.0 | 0.998<br>40.6 | 0.994<br>38.7 | 1.001<br>86.1 |
0.998<br>68.5 | 0.998<br>77.2 |
| 4 | 1.000<br>107.2 | 0.999<br>68.5 | 1.000<br>68.0 | 1.000<br>157.3 |
1.000<br>119.2 | 1.000<br>135.8 |
| 8 | 1.000<br>200.1 | 1.000<br>123.9 | 1.000<br>111.6 | 1.000<br>279.5
| 1.000<br>226.9 | 1.001<br>238.7 |
| 16 | 1.001<br>348.7 | 1.001<br>224.2 | 1.001<br>194.6 | 1.000<br>514.1
| 1.000<br>397.1 | 1.000<br>404.2 |
| 32 | 1.000<br>547.7 | 1.000<br>402.6 | 1.000<br>329.7 | 1.000<br>893.8
| 1.000<br>624.3 | 1.000<br>611.5 |
| 64 | 1.000<br>696.7 | 1.000<br>595.6 | 1.000<br>432.7 | 1.000<br>1329
| 1.000<br>794.1 | 1.000<br>748.8 |
| 128 | 1.000<br>804.5 | 1.000<br>870.6 | 1.000<br>508.5 | 1.000<br>1719
| 1.000<br>918.4 | 1.000<br>791.9 |
| 256 | 1.000<br>823.1 | 1.000<br>980.7 | 1.000<br>530.9 | 1.000<br>1868
| 1.000<br>938.9 | 1.000<br>818.2 |
| 512 | 1.000<br>832.4 | 1.000<br>994.7 | 1.000<br>536.6 | 1.000<br>1906
| 1.000<br>947.6 | 1.000<br>833.7 |
| 1024 | 1.000<br>880.5 | 1.000<br>1006 | 1.000<br>574.1 | 1.000<br>1916
| 1.000<br>1001 | 1.000<br>876.7 P |
| 2048 | **1.017**<br>927.3 P | 1.000<br>1073 | **1.018**<br>602.9 P |
1.000<br>2029 P | **1.015**<br>1050 P | **1.011**<br>919.6 P |
| 4096 | **1.105**<br>1255 P | **1.025**<br>1169 P | **1.040**<br>675.3
P | **1.027**<br>2273 P | **1.091**<br>1374 P | **1.038**<br>1402 P |
| 8192 | **1.066**<br>1882 P | **1.076**<br>1479 P | **1.081**<br>948.6
P | **1.086**<br>3059 P | **1.086**<br>2120 P | **1.019**<br>2254 P |
| 16384 | **1.063**<br>3159 P | **1.059**<br>2252 P | **1.067**<br>1735
P | **1.072**<br>5415 P | **1.064**<br>3508 P | **1.031**<br>3915 P |

</details>

## Reviewer Notes

- PDL ordering on SM107: before its `griddepcontrol.wait` the early down
reads only its weights and the tile lists ScatterChunks wrote before the
gate/up started; it writes its TMA descriptor copies to the second half
of `tmaps`, so that it cannot overwrite descriptors the gate/up still
uses.
- `localize` stays opt-in on every architecture; on SM100 / SM103 it
pays in long batches, most at the power limit.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added support for localized weight placement and die-aware scheduling
on SM100 and SM103 GPUs, alongside SM107.
* Added `"copy"` and `"split"` weight layouts, with scheduling that
varies by GPU architecture and workload.
  * Added an option to launch dependent work earlier for grouped GEMMs.
* Added benchmark options for routing-weight dtype and activation
quantization mode.

* **Documentation**
* Expanded guidance on locality domains, scheduling, weight layouts,
performance, and benchmark options.
* Clarified how split-layout weights are assigned across compute blocks.

* **Tests**
* Expanded coverage for localization and scheduling across SM100, SM103,
and SM107.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5f2f0b8](https://github.com/flashinfer-ai/flashinfer/commit/5f2f0b8b0aff23f912c32c36fc262b15a34c5ee3)

- **作者**: eigen
- **时间**: 2026-12-08T18:53:41Z
- **提交信息**: feat(cake_deco_fp8_attention): add FP8 DeCo-Attention backend for SM90/SM100/SM103/SM107 (#10484)

This PR adds the initial Cake backend for
`flashinfer.deco_fp8_attention` (`backend="cake"`), addressing #10454.
The kernel is single-pass FP8 DeCo-Attention with BF16 inputs and
outputs. Its variants cover:

- head_dim in {64, 128}
- NHD/HND dense and ragged varlen layouts
- MHA/GQA and cross-attention
- bottom-right causal masking
- compensation rank r in {0, 16, 32} on SM90/SM100/SM103, and r in {0,
32} on SM107
- `v_smooth` in {`"head"`, `"block"`} on SM90

The latency tables below compare this PR's end-to-end latency against
PyTorch BF16 `scaled_dot_product_attention` (SDPA). The measured path is
the full 5-stage `DecoFP8AttentionRunner` pipeline, including online
basis estimation and FP8 quantization.

Across the family, Cake ships ranks {0, 16, 32} on `sm_90a`, `sm_100a`
and `sm_103a`, ranks {0, 32} on `sm_107a`, and both `v_smooth` modes on
`sm_90a` only.

Speedup = BF16 SDPA latency / DeCo latency. Values above 1.00x mean DeCo
is faster.

**Table 1. NVIDIA H100 80GB HBM3 (`sm_90a`), CUDA 13.0, cooled (hot)
median latency (ms).**

| Workload | B | S | H_q | H_kv | D | Mask | BF16 SDPA (ms) | DeCo r=0
(ms, speedup) | DeCo r=16 (ms, speedup) | DeCo r=32 (ms, speedup) |
| --- | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: |
---: |
| Wan2.2-R1 | 1 | 4800 | 40 | 40 | 128 | non-causal | 0.788 (0.865) |
0.667 (1.18x / 1.25x hot) | 0.811 (0.97x / 1.05x hot) | 0.917 (0.86x /
0.93x hot) |
| Wan2.2-R2 | 1 | 32760 | 40 | 40 | 128 | non-causal | 35.384 (39.809) |
22.066 (1.60x / 1.59x hot) | 24.915 (1.42x / 1.41x hot) | 27.237 (1.30x
/ 1.32x hot) |
| Wan2.2-R3 | 1 | 75600 | 40 | 40 | 128 | non-causal | 205.610 (213.117)
| 123.063 (1.67x / 1.65x hot) | 140.383 (1.46x / 1.47x hot) | 151.418
(1.36x / 1.36x hot) |
| LLM-GQA-D128 | 2 | 8192 | 32 | 8 | 128 | causal | 1.731 (1.909) |
1.362 (1.27x / 1.29x hot) | 1.621 (1.07x / 1.09x hot) | 1.810 (0.96x /
0.99x hot) |
| LLM-GQA-D64 | 2 | 8192 | 32 | 8 | 64 | causal | 1.203 (1.266) | 0.986
(1.22x / 1.28x hot) | 1.199 (1.00x / 1.06x hot) | 1.294 (0.93x / 0.94x
hot) |

**Table 2. NVIDIA B200 (`sm_100a`), CUDA 13.0, cooled (hot) median
latency (ms).**

| Workload | B | S | H_q | H_kv | D | Mask | BF16 SDPA (ms) | DeCo r=0
(ms, speedup) | DeCo r=16 (ms, speedup) | DeCo r=32 (ms, speedup) |
| --- | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: |
---: |
| Wan2.2-R1 | 1 | 4800 | 40 | 40 | 128 | non-causal | 0.367 (0.389) |
0.433 (0.85x / 0.92x hot) | 0.517 (0.71x / 0.77x hot) | 0.592 (0.62x /
0.67x hot) |
| Wan2.2-R2 | 1 | 32760 | 40 | 40 | 128 | non-causal | 14.962 (17.056) |
10.807 (1.38x / 1.40x hot) | 11.605 (1.29x / 1.32x hot) | 12.215 (1.22x
/ 1.25x hot) |
| Wan2.2-R3 | 1 | 75600 | 40 | 40 | 128 | non-causal | 82.090 (89.853) |
53.593 (1.53x / 1.49x hot) | 57.241 (1.43x / 1.41x hot) | 59.565 (1.38x
/ 1.33x hot) |
| LLM-GQA-D128 | 2 | 8192 | 32 | 8 | 128 | causal | 0.775 (0.880) |
0.793 (0.98x / 1.09x hot) | 0.917 (0.85x / 0.95x hot) | 1.016 (0.76x /
0.86x hot) |
| LLM-GQA-D64 | 2 | 8192 | 32 | 8 | 64 | causal | 0.648 (0.661) | 0.640
(1.01x / 1.07x hot) | 0.705 (0.92x / 0.97x hot) | 0.779 (0.83x / 0.88x
hot) |

### End-to-End Accuracy (NVIDIA H100 PCIe 80GB, `sm_90a`, CUDA 12.9)

**Table 3. Video DiT (`FastWan2.2-TI2V-5B-FullAttn-Diffusers`, 30
layers, 480x832x49 frames, 8 denoising steps + VAE decode,
self-attention `[1, 5070, 24, 128]`, mean over 3 prompts vs BF16
SDPA).**

| Backend | Video PSNR (dB) | Video SSIM | Pixel Rel-L2 | Latent Rel-L2
| Latent CosSim | Denoise Time | Layer 29 Rel-L2 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| BF16 SDPA (ref) | — | 1.0000 | 0.00% | 0.00% | 1.00000 | 2.67 s |
0.00% |
| Pure FP8 QK+PV (unrotated, K-smooth) | 16.61 | 0.5952 | 35.27% |
51.47% | 0.85992 | — (sim) | 19.22% |
| DeCo FP8 r=0 (`v_smooth="head"`) | 18.27 | 0.6829 | 30.49% | 42.50% |
0.90073 | 2.43 s (1.10x) | 5.29% |
| DeCo FP8 r=16 (`v_smooth="head"`) | 19.35 | 0.7376 | 26.65% | 37.03% |
0.92518 | 2.46 s (1.09x) | 1.58% |
| DeCo FP8 r=32 (`v_smooth="head"`) | 19.25 | 0.7387 | 25.68% | 36.90% |
0.92932 | 2.49 s (1.07x) | 1.53% |
| DeCo FP8 r=16 (`v_smooth="block"`) | 19.78 | 0.7573 | 24.79% | 34.80%
| 0.93561 | 2.49 s (1.07x) | — |
| DeCo FP8 r=32 (`v_smooth="block"`) | 19.80 | 0.7500 | 25.23% | 35.45%
| 0.93137 | 2.51 s (1.06x) | 1.20% |
| SageAttention2 SM90 (`INT8 QK + FP8 PV`) | 19.93 | 0.7771 | 24.80% |
33.93% | 0.93794 | 2.75 s (0.97x) | 4.78% |

**Table 4. Causal GQA LLM (`Qwen2.5-7B-Instruct`, 28 layers, `S=4096`,
`H_q=28`, `H_kv=4`, `D=128`, vs BF16 SDPA).**

| Backend | PPL | ΔPPL | Top-1 Agreement | KL Divergence | Logits Rel-L2
| Layer 14 Rel-L2 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| BF16 SDPA (ref) | 1.4001 | 0.0000 | 100.00% | 0.00000 | 0.000% | 0.00%
|
| Pure FP8 QK+PV (unrotated, K-smooth) | 1.4016 | +0.0015 | 99.15% |
0.00145 | 9.479% | 8.62% |
| DeCo FP8 r=0 (`v_smooth="head"`) | 1.3992 | -0.0008 | 99.68% | 0.00087
| 5.400% | 3.94% |
| DeCo FP8 r=16 (`v_smooth="head"`) | 1.3974 | -0.0027 | 99.78% |
0.00050 | 4.703% | 3.17% |
| DeCo FP8 r=32 (`v_smooth="head"`) | 1.3980 | -0.0021 | 99.80% |
0.00052 | 4.330% | 2.88% |
| SageAttention2 SM90 (`INT8 QK + FP8 PV`) | 1.4002 | +0.0001 | 99.78% |
0.00042 | 4.068% | 2.81% |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added FP8 DeCo attention for supported NVIDIA GPU architectures with
head dimensions 64 and 128.
* Supports dense and variable-length inputs, causal masking, NHD/HND
layouts, and configurable rank and value smoothing.
* Added reusable runner and one-shot APIs, with optional caller-provided
workspace and output tensors.
  * Added ahead-of-time kernel specifications and package-level exports.
* **Tests**
* Added GPU coverage for supported architectures, input layouts,
variable-length sequences, accuracy, and workspace reuse.
* **Chores**
* Updated formatting exclusions for files in the aligned FMHA directory.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [47df192](https://github.com/flashinfer-ai/flashinfer/commit/47df1923da22d7bb327163afb2d63f1f85981a8a)

- **作者**: Adrian
- **时间**: 2026-12-08T15:59:08Z
- **提交信息**: ci: run GPU tests using declared resource requirements (#10245)

<!-- .github/pull_request_template.md -->

## 📌 Description

Multi-rank tests can silently skip their larger world sizes when
unit-test workers expose one GPU. Dedicated communication jobs cover
manually maintained file lists, so new distributed tests can be missed,
while `node_exclusive` currently grants extra GPUs as a side effect.
Selecting an unreserved TCP port also leaves a rendezvous race.

This change makes test declarations drive resource allocation and
execution:

- Introduce `gpu_resources(count=..., launcher="self"|"torchrun"|"mpi",
ranks=..., nodes=..., architecture=...)` and migrate numbered GPU
markers and selectors.
- Keep isolation separate from GPU count: `node_exclusive` runs alone
but sees one GPU unless additional devices are declared.
- Discover declared cases within the requested scope, batch compatible
requirements, reserve GPUs, and launch local MPI/torchrun groups with
complete per-rank results.
- Join existing Slurm ranks for multi-node tests, check matching
selections and outcomes, and bound worker lifetime and cleanup.
- Replace port probing with private file rendezvous in migrated
self-spawning communication tests.
- Add focused two-GPU SM107 cases while retaining existing four-GPU
matrices; separate host-only and single-GPU checks. Share `--full`
registration between native and matrix plugins.

### Execution after merge

The companion [CI MR
!705](https://gitlab-master.nvidia.com/dl/flashinfer/flashinfer-ci/-/merge_requests/705)
assigns explicit job roles and partitions distributed work. **Merge the
CI MR first, then this PR**, after validating the final source head with
the updated CI definitions:

| CI job | Selection and execution |
| --- | --- |
| GitLab `unit_test_*` | `UNIT_TEST_GPU_MODE=single`: ordinary and
self-managed single-GPU cases, with one visible device per worker.
Existing worker-sharing/exclusivity settings still apply. |
| GitLab `multi_gpu_test_*` | `multi`: locally supported cases requiring
multiple GPUs or an external launcher. Declarations determine GPU/rank
counts and launcher; tests may live anywhere under `tests/`. |
| GitLab `multi_node_test_*` | Separate executor selects declarations
supporting the allocated node count and joins existing Slurm ranks.
Current contract is one GPU rank per node; MPI uses PMI2. |
| GitHub native-runner lanes | Default `all`: parallel ordinary work,
then serial local resource groups. H100 retains two workers per GPU.
Multi-node-only cases are excluded; there is no general multi-node PR
lane. A10G and bare T4 retain their existing shard scopes. |

`TEST_PATH` continues to restrict selection. Local execution keeps
declarations whose `nodes` includes `1`; the multi-node executor matches
the actual node count. Hardware/backend checks can skip unsupported
cases. Insufficient allocation detected before launching a batch is
reported as unavailable coverage. Within an assigned batch, conftest
device/launcher guard failures indicate a mismatch with the declared
reservation. Test-owned skip reasons retain their meaning. A stream
without a suitable job/allocation does not gain multi-GPU coverage
merely from a marker. Specialized batch-invariance qualification retains
its dedicated execution path.

The multi-node executor uses an explicit distributed run ID when
supplied, or derives a shared ID from the Slurm job/step or CI job
identity. Old FlashInfer revisions ignore the new CI mode variable. No
GitHub workflow or runner allowlist change is included.

**Rollout prerequisite:** CI MR !705 now contains the role selection and
independent file-partition changes. Real multi-GPU/multi-node runs on
the final head, including evidence that the largest partition fits its
allocation, are still required before merge.

## 🔍 Related Issues

Companion change: `flashinfer-ci`, branch `adriant/gpu-test-resources`
(target: `unit-test`).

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
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested initial CI targets: `tests/infra/test_sharding tests/comm
tests/moe_ep`.

Rebased onto main `14e8b6a18`. The implementation is followed by
separate commits for the review fixes (`a0074565b`) and the newly merged
two-device SM120 prefill cases (`7bd9f2ff5`). The review fixes update
shared-Ulysses callers to accept file rendezvous, complete per-case GPU
declarations while retaining ordinary host cases, remove the redundant
plugin capacity guard, separate startup waiting from runtime peer
waiting, and add declaration/caller regression coverage.

Validation after rebase: 75 focused host checks passed across system
Python and the configured PyTorch environment, including real CPU Gloo
coordination. The declaration audit passed; newly merged shared-scratch
and SM120 cases retain coverage through explicit resource declarations.
Repository hooks, whitespace checks and the final push guard passed. GPU
kernel execution, multi-node hardware validation and partition timing
remain pending.


GPU kernel execution and real cluster PMI2/shared-storage behavior
remain unvalidated locally. After merging both changes, validate a
focused local multi-GPU communication/MoE scope and a four-node lane,
checking executed cases, every rank's reports, and completion records.
Broaden coverage across supported hardware after those checks.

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

Review resource selection, GPU visibility, rank-result completeness, and
failure cleanup. Implementation and review used AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* GPU tests can declare device, architecture, launcher, rank, and node
requirements, with support for all, single-GPU, and multi-GPU selection
modes.
* Multi-GPU and multi-node runs support automatic test discovery,
coordinated execution, and consolidated results.
* Node-exclusive tests default to one visible GPU; tests can declare
additional GPU needs.

* **Documentation**
* Expanded testing guidance with resource declarations, execution modes,
and distributed-run instructions.
  * Updated test commands to use resource-based selection.

* **Tests**
* Added coverage for resource-aware scheduling, distributed execution,
and failure handling.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [5840a4a](https://github.com/flashinfer-ai/flashinfer/commit/5840a4a8437e9363ecdb754f9e222b38e3d4baec)

- **作者**: Kaixi
- **时间**: 2026-12-08T14:44:27Z
- **提交信息**: fix(moe): default SwapAB CuTe-DSL cold-L2 autotuning to CUDA graph replay (#10304)

<!-- .github/pull_request_template.md -->

## 📌 Description

Default `CuteDslFusedMoERunner` (used by `CuteDslMoEWrapper`,
`cute_dsl_fused_moe`, and `CuteDslRunner`) to `use_cuda_graph=True` for
`SwapAB` cold-L2 autotuning while preserving `use_cuda_graph=False` by
default for `swap_ab=False` and keeping public `@flashinfer_api`
signatures unchanged.

### Root Cause

`CuteDslFusedMoERunner` runs cold-L2 profiling
(`use_cold_l2_cache=True`) and previously defaulted to
`use_cuda_graph=False` even for `swap_ab=True`. In
`AutoTuner._profile_single_kernel` (`cold_l2_profile`), eager profiling
(`graph is None`) issues a single `delay_kernel(5000)` (`5.0 ms`)
followed by `repeat=10` Python host launches interleaved with L2 flushes
and CUDA event recordings (`0.50 ms/sample` host-enqueue budget).

Even in **pure standalone FlashInfer** (single-GPU GB300 / SM103, zero
serving framework, `E=288` with `36` local experts, `top_k=8`, `H=4096`,
`inter=2048`), `10×` eager host-enqueue time already sits right on the
`5.0 ms` cliff: **`4.52–4.70 ms` median** (`90–94%` of the `5.0 ms`
budget, with spikes to `5.51–5.80 ms`) for `tile=16` at `m ∈ {32, 64,
128}` and **`5.91 ms` median** for `tile=256` at `m=128`. Under
multi-rank serving runtimes (e.g. disaggregated decode with Python
wrappers around MoE routing/launch), eager host-enqueue time routinely
reaches `0.66–1.11 ms/sample` (`6.6–11.1 ms` across 10 samples). Once
total host-enqueue time exceeds `5.0 ms`, `delay_kernel(5000)` drains
mid-loop and `start.elapsed_time(end)` measures CPU launch bubbles
(`0.15–1.42 ms`, flat across routing tiles) rather than GPU kernel
execution time (`~0.085 ms` for `tile=16` vs `~0.27 ms` for `tile=256`).
As a result, `AutoTuner` mis-selects `tile=256` on small-to-medium
decode buckets (observed on `42/46` decode buckets on GB300 / SM103),
regressing decode step time by `+3.0–3.4 ms/step`.

Switching `SwapAB` cold-L2 profiling to `use_cuda_graph=True` captures
the warmed-up `SwapAB` forward path once per tactic and replays it
behind `delay_kernel(100)` with zero per-sample host-launch overhead.

### Standalone FlashInfer Verification (Single-GPU GB300 / SM103, Zero
Serving Framework)

Tested with pure PyTorch + FlashInfer `CuteDslMoEWrapper(...,
quant_mode="w4a4", use_fused_finalize=False, swap_ab=True)` (`E=288/36`,
`top_k=8`, `H=4096`, `inter=2048`, `repeat=10`,
`stream_delay_micro_secs=5000`):

| `m` | Standalone `10×` Eager Host Enqueue (`tile=16` / `tile=256`) vs
`5.0 ms` Budget | Stock Eager (`cg=False`) Post-JIT Tune Wall / Win /
True Cold-L2 GPU Time | PR (`cg=True`) Post-JIT Tune Wall / Win / True
Cold-L2 GPU Time | Tune Speedup |
|---|---|---|---|---|
| `32` | `4.696 ms` (`4.558–5.509 ms`) / `4.676 ms` | `2.66 s`* /
`tile=16` / `0.0727 ms` | **`1.62 s`** / `tile=16` / **`0.0723 ms`** |
**`1.64×`** |
| `64` | `4.652 ms` (`4.537–5.797 ms`) / `4.528 ms` | `2.66 s` /
`tile=16` / `0.0845 ms` | **`1.53 s`** / `tile=32` / **`0.0844 ms`** |
**`1.73×`** |
| `128` | `4.519 ms` (`4.438–139.1 ms`) / **`5.909 ms`** | `2.66 s` /
`tile=16` / `0.0901 ms` | **`1.56 s`** / `tile=32` / **`0.0906 ms`** |
**`1.70×`** |

*\*First-call `m=32` eager wall time included one-time CuTe-DSL JIT
compilation (`84.87 s`); steady-state post-JIT eager profiling is `2.66
s/profile` (`m=64, 128`) vs `1.53–1.62 s/profile` with
`use_cuda_graph=True`.*

On an unloaded single GPU, standalone eager sits right on the `90–94%`
cliff (`4.52–4.70 ms` median, with tail spikes `> 5.0 ms`), so it still
selects `tile=16`, while `use_cuda_graph=True` completely removes
host-enqueue sensitivity, matches optimal cold-L2 GPU latency, and
accelerates tuning by **`1.70–1.73×`**.

### Multi-Rank Disaggregated Serving Verification (GB300 / SM103)

| Metric (`m=4`, GB300 / SM103) | Eager cold-L2 (`use_cuda_graph=False`)
| CUDA-graph cold-L2 (`use_cuda_graph=True`) |
|---|---|---|
| Measured `tile=16` latency | `0.108–1.424 ms` (host-stall flattened;
cliff spikes to `0.394 ms`) | **`0.0857–0.0873 ms`** (clean GPU kernel
time) |
| Measured `tile=256` latency | `0.162–1.415 ms` (host-stall flattened)
| **`0.2656–0.2708 ms`** (**`3.14×`** separation vs `tile=16`) |
| `SwapAB` autotune time per profile | `4.27–6.75 s` (`5.2–5.75 s` in
disaggregated serving) | **`3.23–3.58 s`** (faster tuning) |
| `tile=256` mis-selections across decode buckets | `42 / 46` buckets |
**`0 / 92`** captures (`tile=16/32/64` selected cleanly) |
| Live disaggregated decode recovery | Baseline regressed `-3.0 to -3.4
ms/step` | **`-3.0 to -3.4 ms/step` / `+25 to +30 tok/s/user`**
recovered |

### Changes

- `flashinfer/fused_moe/cute_dsl/tuner.py`: Change
`CuteDslFusedMoERunner.__init__(..., use_cuda_graph: Optional[bool] =
None)` so `None` resolves to `bool(swap_ab)` (`True` for `swap_ab=True`,
`False` for `swap_ab=False`), and pass
`use_cuda_graph=self.use_cuda_graph` into `self.tuning_config`. Explicit
`use_cuda_graph=False` / `True` overrides remain supported and keep
distinct runner hashes and `get_cache_key_extras` entries.
- `flashinfer/fused_moe/cute_dsl/fused_moe.py`: Keep
`autotune_use_cuda_graph: bool = False` on public `@flashinfer_api`
functions (`cute_dsl_fused_moe`, `cute_dsl_fused_moe_nvfp4`) for full
API compatibility, and pass `use_cuda_graph=autotune_use_cuda_graph or
swap_ab` to `CuteDslFusedMoERunner` in `cute_dsl_fused_moe`.
- `tests/moe/test_cute_dsl_fused_moe.py`: Add
`test_swap_ab_defaults_to_cuda_graph_cold_l2_autotuning` covering
default and explicit `use_cuda_graph` behavior and cache-key
consistency.

## 🔍 Related Issues

- Temporary downstream workaround in SGLang:
https://github.com/sgl-project/sglang/pull/54817 (to be reverted once
this upstream fix lands and is adopted in SGLang).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] Verified syntax (`python3 -m py_compile`) and whitespace (`git
diff --check`) on all modified files.

## 🧪 Tests

- [x] Unit test added
(`test_swap_ab_defaults_to_cuda_graph_cold_l2_autotuning` in
`tests/moe/test_cute_dsl_fused_moe.py`) and verified passing directly on
GB300 (SM103).
- [x] Validated both in pure standalone FlashInfer on single-GPU GB300
(`1.70–1.73×` faster post-JIT tuning, zero host-enqueue cliff
sensitivity, optimal cold-L2 GPU kernel latency) and end-to-end on GB300
disaggregated MoE decode serving (`0/92` `tile=256` mis-selections,
clean `3.14×` `tile=16` vs `tile=256` timing separation, `-3.0 to -3.4
ms/step` / `+25 to +30 tok/s/user` recovery).
- [x] This PR requires **full-scope** CI, not targeted tests.

Full-scope justification (added by @leejnau): this changes the default
autotune profiling mode (eager → CUDA-graph replay) for every SwapAB
CuTe-DSL MoE entry point (`CuteDslMoEWrapper`, `cute_dsl_fused_moe`,
unified `CuteDslRunner`), so the full suite is the final pre-merge check
after the targeted runs.

Suggested CI test targets: `tests/moe/test_cute_dsl_fused_moe.py
tests/moe/test_cute_dsl_moe_cache_key.py
tests/cpu/autotuner/test_autotuner_configs.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 and SM103
- CUDA Toolkit: 12.9+
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl` (CuTe DSL)

## Reviewer Notes

- `CuteDslFusedMoERunner` already includes `self.use_cuda_graph` in
`__hash__` and appends `"cuda_graph"` in `get_cache_key_extras`, so
tuning and serving paths produce identical cache keys for
`CuteDslMoEWrapper(..., swap_ab=True)` and `cute_dsl_fused_moe(...,
swap_ab=True)` while keeping explicit eager overrides separate.
- `CuteDslFusedMoERunner` warmup runs eagerly before `cold_l2_profile`
captures the CUDA graph, so kernel JIT compilation and persistent
stream/event initialization complete prior to capture.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Tactic profiling now uses CUDA Graph replay by default when `swap_ab`
is enabled. You can still explicitly choose CUDA Graph or eager
execution, and CUDA Graph autotuning remains enabled when requested
directly.
* **Documentation**
* Clarified the default CUDA Graph behavior for `swap_ab` and the
available execution options.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Lee Nau <lnau@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [14e8b6a](https://github.com/flashinfer-ai/flashinfer/commit/14e8b6a18649d0a8dd160ed4fefb0c806e5c2727)

- **作者**: Devanshi Jain
- **时间**: 2026-12-08T13:18:34Z
- **提交信息**: feat(batch_invariant): load pre-quantized experts into the fp8 per-tensor and fp4 MoE backends (`prepare_quantized_weights`) (#10266)

<!-- .github/pull_request_template.md -->

## 📌 Description

### Motivation

`BatchInvariantFp8PerTensorConfig` and `BatchInvariantFp4Config` take
only bf16 experts: `prepare_weights` quantizes them with its own scales,
so a checkpoint's fp8 / fp4 experts cannot be loaded as stored.

Callers dequantize and requantize, or import internals such as
`MoEWeightsE4M3`. SGLang needs this for ModelOpt NVFP4 checkpoints
([#8831
comment](https://github.com/flashinfer-ai/flashinfer/issues/8831#issuecomment-7289212898)).

### Modifications

- `BatchInvariantFp8PerTensorConfig.prepare_quantized_weights`: e4m3
experts with their per-expert and input dequantization scales.
- `BatchInvariantFp4Config.prepare_quantized_weights`: packed e2m1
experts with linear block scales (NVFP4, MXFP4, MXFP4 x MXFP8), plus
NVFP4's per-expert global dequantization scales.
- Both build the view `prepare_weights` builds and keep every code and
scale byte for byte; `inplace=True` reorders `w1` in its own storage, so
an engine holds one copy of the experts.

### Results

| Check (1x B200, base 09978c6b) | Result |
|---|---|
| New tests | 32 passed at f9585a6ec (main: the first 26 failed) |
| Existing batch-invariant MoE suites, 9 files | 849 passed, 15 skipped
(main: same) |
| `prepare_weights` views and outputs | 141/141 sha256 digests equal to
main |
| vLLM with a local patch (no vLLM PR),
`nm-testing/Qwen3-30B-A3B-Fp8-v1`: this API vs internal imports | 64/64
token and logprob streams identical; 29.04 GiB, 1,296,384 KV tokens in
both |

### Load time and memory

- Forward unchanged (same views, same kernels). Preparing the 128
experts of one Qwen3-30B-A3B layer (H 2048, I 768): fp8 2.34 ms vs 48.01
ms from bf16; nvfp4 1.66 ms vs 18.95 ms.
- Peak extra memory for that layer with `inplace=True`: fp8 3.0 MiB vs
384 MiB copying; nvfp4 62.3 MiB vs 254.3 MiB.

<details><summary>Design, tests, commands and raw output</summary>

- Signatures:
`BatchInvariantFp8PerTensorConfig.prepare_quantized_weights(w1,
w1_scale, w2, w2_scale, *, w1_input_scale, w2_input_scale, ...,
inplace=False)`; `BatchInvariantFp4Config.prepare_quantized_weights(w1,
w1_block_scale, w2, w2_block_scale, *, quant=None, w1_global_scale=None,
w2_global_scale=None, ..., inplace=False)`. Geometry arguments,
`activation`, `device`, `intermediate`, `intermediate_scales` are
`prepare_weights`'s.
- Scales are taken in the checkpoint's convention (`w = q * scale`) and
stored as given. Taking multipliers, as `prepare_weights` does, would
round each scale twice: `div(1, div(1, s)) != s` for 14.1% of fp32
values drawn log-uniform in [1e-4, 10) (400,000 draws). One exception:
NVFP4's static-intermediate `intermediate_scales` stay
`prepare_weights`'s multipliers.
- The fp8 class needs one constant a checkpoint does not store, the
intermediate's multiplier, formed by one correctly rounded division:
`div(1, w2_input_scale)`. Activations still take the multiplier:
`prepare_activations(x, hidden_states_scale_global=1 / w1_input_scale)`.
- NVFP4's `w1_global_scale` / `w2_global_scale` are the per-expert
dequantization global scales (ModelOpt's `weight_scale_2`, `amax / (448
* 6)`, as `CuTileNvfp4Config.prepare_weights` takes them), used as the
class's alphas. They are the reciprocal of the `448 * 6 / amax` global
scale that this class's `prepare_weights` and `nvfp4_quantize` take.
- The gate / up interleave is the row permutation `prepare_weights`
applies, on the bytes; fp4 block scales move into the 128x4 layout with
zero pad bytes, as the quantizers write them. `w2`, and `w1` when no
interleave applies (ungated activations), are used in place when
contiguous on `device`.
- `inplace=True` needs `w1` contiguous on `device` and leaves `w1` in
the backend's row order. Without it, the vLLM branch held a second copy
of `w13` (model 47.04 GiB, 1,099,776 KV tokens). Inplace load time for
the layer above: fp8 3.79 ms, nvfp4 4.14 ms.
- Refused by name before anything is written: floating experts, e5m2
codes, a `[E, 2]` gate / up scale pair, block scales in any shape other
than the linear `[E, rows, K / block]` (a flattened or padded swizzled
buffer; a swizzled buffer without padding has the linear shape and
cannot be detected, so the docstring asks for linear scales), nvfp4
without global scales, the MX pairs with them, a non-contiguous `w1`
with `inplace=True`, a CUDA weight kept in place whose address is not
16-byte aligned (32 for MXFP4 x MXFP8 on SM100 / SM103).
- Tests: the experts `prepare_weights` quantizes, handed back as a
checkpoint, give the same view and output bits (fp8 x 4 activations;
nvfp4 / mxfp4 / mxfp4 x mxfp8 x swiglu, relu2; nvfp4 static
intermediate). Random checkpoints give the class composed from its own
pieces bit for bit (fp8, nvfp4, mxfp4). Prefixes (1 to 333 tokens), a
permutation and sub-batches of a 500-token batch, and 3 tokens alone,
give each token its bits in the full batch (fp8 and all fp4 pairs).
- Mutants of the new code fail the new tests: rounding `w1_scale`
through `div(1, div(1, s))` (3 failed), no fp8 interleave (4 failed),
fp4 scale rows not interleaved (7 failed).
- Additive, plus one fix to existing behavior: `prepare_weights` now
takes NVFP4 `intermediate_scales` on the current device under
`device="cuda"` (refused before). No signature or default changes.
- The fp4 scales go to the 128x4 offsets in one scatter per GEMM through
`layout._offsets` (the index map `swizzle_sf` uses); calling
`swizzle_sf` once per expert took 54.97 ms for the layer above instead
of 1.66 ms.
- Not covered: the bf16 backend and the MXFP8 x MXFP8 pair of
`BatchInvariantFp8BlockConfig` keep `prepare_weights` only; its DeepSeek
fp8 pair (#10256) takes a `TrtllmFp8BlockConfig` DeepSeek weight view
through `from_trtllm_view`.
- vLLM side (local patch, not pushed and not proposed to vLLM): on
devanshi-code18/vllm `flashinfer-bi-fused-moe-fp8` at 3ad129e4, its
three internal imports (`interleave_fc1`, `MoEWeightsE4M3`,
`activation_of`) replaced by `prepare_quantized_weights(...,
inplace=True)`, 26 lines added, 43 removed; `VLLM_BATCH_INVARIANT=1`, 64
prompts x 256 sampled tokens, 4/4 probes alone equal to their batched
runs.
- Setup: 1x B200, torch 2.12.0+cu132, CUDA 13.2 (vLLM env: torch
2.14.0+cu130, nvidia-cutlass-dsl 4.8.0).

```text
pytest tests/moe/test_unified_moe_batch_invariant_quantized_weights.py
  PR    26 passed, 21 warnings in 19.42s   (warm JIT cache)
  main  26 failed, 21 warnings in 7.54s   (AttributeError: ... has no attribute 'prepare_quantized_weights')
pytest tests/moe/test_unified_moe_batch_invariant.py \
    tests/moe/test_unified_moe_batch_invariant_fp8.py \
    tests/moe/test_unified_moe_batch_invariant_fp4.py \
    tests/moe/test_unified_moe_batch_invariant_mxfp8.py \
    tests/moe/test_unified_moe_batch_invariant_mxfp4w8a.py \
    tests/moe/test_unified_moe_pack_contract.py \
    tests/batch_invariant/test_moe_lean.py \
    tests/batch_invariant/test_moe_mxfp8_lean.py \
    tests/batch_invariant/test_moe_mxfp4w8a_lean.py
  PR    849 passed, 15 skipped, 85 warnings in 1218.06s (0:20:18)
  main  849 passed, 15 skipped, 92 warnings in 1463.50s (0:24:23)
  skips: 6 Lean toolchain (elan / lake) not installed; 9 "<Runner> supports every routing mode" (pack contract)
pytest tests/kernels/moe/test_flashinfer_batch_invariant_moe.py   (vLLM)
  internal import  8 passed, 20 warnings in 25.48s
  this API         8 passed, 19 warnings in 15.49s
e2e: batch of 64: tokens equal 64/64, logprob bits equal 64/64 (16384 sampled tokens); probes alone equal 4/4
  internal import  Model loading took 29.04 GiB   GPU KV cache size: 1,296,384 tokens
  this API         Model loading took 29.04 GiB   GPU KV cache size: 1,296,384 tokens
  without inplace  Model loading took 47.04 GiB   GPU KV cache size: 1,099,776 tokens
scripts/load_time.py   (wall time incl. host, median of 7 after 2 warmups; peak = max_memory_allocated - allocated before)
  fp8   prepare_weights (bf16)               48.01 ms   3840.0 MiB
  fp8   prepare_quantized_weights            2.34 ms     384.0 MiB
  fp8   prepare_quantized_weights inplace    3.79 ms       3.0 MiB
  nvfp4 prepare_weights (bf16)               18.95 ms    348.1 MiB
  nvfp4 prepare_quantized_weights            1.66 ms     254.3 MiB
  nvfp4 prepare_quantized_weights inplace    4.14 ms      62.3 MiB
```

</details>

## 🔍 Related Issues

#8831 (the pre-quantized weight question in its 11/30 comments), tracker
#9009.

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
reviewers may adjust):
`tests/moe/test_unified_moe_batch_invariant_quantized_weights.py
tests/moe/test_unified_moe_batch_invariant_fp8.py
tests/moe/test_unified_moe_batch_invariant_fp4.py
tests/moe/test_unified_moe_batch_invariant_mxfp4w8a.py`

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

- Not a duplicate: no open PR adds pre-quantized weights to these
backends (searched 12/2); #10182 fixes the trtllm-gen finalize path from
the same issue.
- #10256 merged first; its two fp8-block rows of
`flashinfer/batch_invariant/README.md` sit between the rows this PR
edits, and the merge of main (f90f1715b) keeps both sides' rows.
- AI-assisted.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added support for preparing batch-invariant MoE weights from
pre-quantized FP8 and FP4 checkpoint weights while preserving supplied
weight codes and scales across supported formats.
* Added options for in-place preparation and gated weight layout
handling, with validation for incompatible shapes, scales, alignment,
and configurations.
* **Documentation**
* Expanded supported-operator guidance with checkpoint input paths,
scale layouts, and format-specific requirements.
* **Tests**
* Added coverage for quantized weight preparation, validation, output
consistency, and intermediate configurations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Devanshi Jain <devanshijain@meta.com>

### [89ac45c](https://github.com/flashinfer-ai/flashinfer/commit/89ac45c8b68df265c99f4d9594555daab457b455)

- **作者**: Louis Sugy
- **时间**: 2026-12-08T13:09:27Z
- **提交信息**: fix(moe): work around cutlass-dsl errors (#10096)

## 📌 Description

This MR addresses several errors with the latest `nvidia-cutlass-dsl`
wheels:

- A CLC teardown error when using clusters: TS doesn't execute the
producer tail for the work queue and CTAs >0 execute mbarrier.arrive on
a barrier in CTA 0's shared memory after it has exited (this will be
fixed DSL-side in newer versions, gated with an attribute to detect if
the DSL contains the fix)
- missing `cutlass.const_expr(...)`
- breaking API changes in `nvidia-cutlass-dsl`

## 🔍 Related Issues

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
reviewers may adjust): `tests/prims_ts` `tests/cpu/prims_ts`

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved reliability of batched and persistent GEMM operations by
synchronizing cluster shutdown when required by the installed CUTLASS
DSL.
* Improved compatibility with different CUTLASS scheduling APIs and
corrected schedule handling for batched GEMM operations.
* Corrected skipped-work handling and final K-tile waits in batched GEMM
processing.
* Avoided applying weight cache hints when the corresponding option is
disabled.
  * Resolved warp layout before kernel compilation.

* **Documentation**
* Documented the `FLASHINFER_PRIMS_TS_CLC_EXIT_BARRIER` setting,
including its automatic behavior and override values.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Alex Yang <aleyang@nvidia.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [2d4c4f2](https://github.com/flashinfer-ai/flashinfer/commit/2d4c4f272267c309ae3fa0e971e7f568b6d3fef9)

- **作者**: SYLAR
- **时间**: 2026-12-08T10:17:56Z
- **提交信息**: feat(moe): add fused BF16 multi-head latent MoE kernels for SM90, SM100 and SM120 (#10199)

## 📌 Description

Adds `flashinfer.fused_moe.multi_head_latent_moe`, the routed experts of
a Multi-Head Latent MoE layer (MAGI-2), with
CuTe DSL backends for SM90 (H100 / H200), SM100 (B200 / B300) and SM120
/ SM121 (RTX PRO 6000). `backend="auto"` picks
the compute backend for the GPU.

```python
weights = prepare_multi_head_latent_moe_weights(w_gate, w_up, w_down, router_weight)  # once
out = multi_head_latent_moe(x, weights, expert_bias, top_k=6, route_scale=4.9)       # x [T, H, D] bf16
```

### Kernel design

The local operator has four stages. The plan uses separate scan and fill
kernels. The operator is CUDA Graph safe, bitwise deterministic and
batch invariant.

1. **Router**: per-head fp32 sigmoid router on tensor cores (fp32 weight
split into 3 bf16 terms), bias-steered top-k
(ties to the lower index), normalized weights, and each slot's rank
within its expert. mma.sync on SM90 / SM120,
   tcgen05 with TMEM accumulators on SM100; both select bitwise alike.
2. **Plan**: scan + fill into expert-sorted 128-row blocks (on SM100
also paired into 2-CTA units).
3. **Fused expert MLP** (FC1 -> clamped SwiGLU -> FC2 per expert block;
the intermediate h never touches DRAM):
- **SM120**: 8 warps, each 16 rows x 256 columns; h stays in registers
(FC1 accumulators are reused as FC2
operands); weights stream as 24 KB `cp.async.bulk` chunks into a 4-stage
mbarrier ring issued by one thread.
     254 regs, 0 spills.
- **SM90**: a producer warpgroup (40 regs) gathers x rows and
TMA-streams weights; two consumer warpgroups (232
regs) ping-pong FC1 (SS wgmma) -> SwiGLU -> FC2 (RS wgmma, h from
registers). D in {128, 256}; other D (up to 512)
     use two kernels with h in DRAM.
- **SM100**: 2-CTA `tcgen05.mma.cta_group::2`, 256 rows per unit. FC1
accumulates in TMEM columns 0..255 and y in
256..511 for the whole unit; h goes through SMEM (double buffered).
Issue order G1(0), G1(1), G2(0), G1(2), ... so
the SwiGLU of chunk c overlaps G2(c-1) and G1(c+1). The TMA source
strides reorder the interleaved gate and up
rows as they enter SMEM, so callers can reuse their existing W13 bank.
Other shapes use two tcgen05 grouped GEMMs.
4. **Combine**: fixed-order fp32 weighted sum, one bf16 rounding.

Fused and two-GEMM paths give bitwise identical y. Offsets are 64-bit,
so x, y and out beyond 2^31 elements run.

### MAGI-2 workload

MAGI-2 splits a 3072-dim token into 12 heads of D=256; each head is its
own MoE (E=256 experts, top-6, I=1280, fp32
sigmoid router with a selection-only bias, clamped SwiGLU alpha=1.702 /
limit 7). The per-GPU benchmark uses three local heads at 115,600 tokens
for the 10 s workload. The 30 s shapes use approximately 340,000–680,000
tokens.

Existing kernels fit poorly: two-GEMM pipelines write the [M, I]
intermediate to DRAM (~10.6 GB per call), cuDNN
backends lack clamped SwiGLU, and no backend has the per-head router.

### Comparison with vLLM-Omni and SGLang

All ten workload shapes use BF16 with **256 experts per head (`E=256`),
256 input and output channels per expert (`D=256`), and intermediate
width `I=1280`**, with top-6 routing. `H` is the number of local heads.
The router supports up to 256 experts per head. The SM120/SM121 expert
backend requires `D=256`.

Measured on FlashInfer
[`bd6d501c`](https://github.com/flashinfer-ai/flashinfer/commit/bd6d501c3e77f25bf04d7dbaf6843cd9ec8bceeb),
the [vLLM-Omni MAGI-2 CUDA layer at
`b475b0c30`](https://github.com/vllm-project/vllm-omni/commit/b475b0c30),
and the [SGLang MAGI-2 routed kernels at
`52eca006`](https://github.com/sgl-project/sglang/commit/52eca006) (SM90
and SM100). Each row uses the same seeded activations, weights and bias
across implementations. The timed eager blocks include routing,
scheduling, expert compute and combine. Weight preparation and JIT
warmup run before timing. Latencies are medians of 12 same-device rounds
with rotated execution order. Speedups in parentheses are medians of the
per-round baseline/FlashInfer ratios, in baseline order. The maximum
sampled relative L2 differences were 0.00448 versus Omni and 6.96e-05
versus SGLang.

| H | T | RTX PRO 6000 · 600 W: Omni / FlashInfer (ms) | H100 SXM · 650
W: Omni / SGLang / FlashInfer (ms) | B200 · 1000 W: Omni / SGLang /
FlashInfer (ms) |
|---:|---:|---:|---:|---:|
| 3 | 1 | 0.357 / 0.117 (3.061×) | 0.577 / 0.339 / 0.132 (4.346× /
2.555×) | 0.313 / 0.136 / 0.078 (4.013× / 1.752×) |
| 3 | 128 | 1.012 / 0.974 (1.038×) | 0.778 / 0.995 / 0.738 (1.055× /
1.348×) | 0.508 / 0.371 / 0.301 (1.667× / 1.236×) |
| 3 | 4,096 | 1.582 / 1.152 (1.374×) | 1.373 / 1.198 / 0.847 (1.625× /
1.415×) | 1.058 / 0.451 / 0.358 (2.907× / 1.267×) |
| 3 | 28,906 | 5.178 / 3.261 (1.585×) | 6.562 / 3.921 / 3.320 (2.011× /
1.207×) | 4.392 / 1.638 / 1.077 (4.060× / 1.521×) |
| 3 | 115,600 | 19.257 / 12.160 (1.584×) | 28.032 / 17.177 / 14.894
(1.875× / 1.133×) | 15.644 / 5.764 / 3.703 (4.201× / 1.593×) |
| 3 | 340,000 | 55.753 / 35.009 (1.588×) | 87.574 / 56.166 / 47.848
(1.814× / 1.179×) | 43.789 / 16.679 / 10.608 (4.177× / 1.613×) |
| 3 | 680,000 | 111.335 / 70.493 (1.573×) | 194.497 / 127.291 / 105.711
(1.776× / 1.165×) | 84.355 / 34.002 / 20.933 (3.991× / 1.683×) |
| 2 | 115,600 | 12.913 / 8.181 (1.575×) | 27.402 / 16.790 / 14.738
(1.845× / 1.153×) | 10.144 / 3.794 / 2.506 (4.039× / 1.508×) |
| 6 | 115,600 | 38.724 / 24.583 (1.569×) | 76.982 / 47.534 / 40.949
(1.873× / 1.166×) | 32.844 / 11.684 / 7.349 (4.444× / 1.602×) |
| 12 | 115,600 | 77.557 / 49.093 (1.577×) | 151.788 / 101.322 / 85.428
(1.768× / 1.159×) | 63.856 / 23.957 / 15.189 (4.259× / 1.600×) |

On the H100 SXM, the 680,000-token median paired ratio versus SGLang was
1.165×, with individual rounds ranging from 0.863× to 1.332×. Earlier
targeted reruns of this commit at 650 W and 700 W also showed run-to-run
variation on that shape. The power limits identify the nodes' configured
caps. The measured SM clocks and power for the separate sustained
workload are below.

<details>
<summary>FlashInfer-only CUDA Graph and sustained timing at H=3,
T=115,600</summary>

| GPU and power limit | CUDA Graph (ms) | Sustained eager blocks (ms) |
Median SM MHz | Median board W |
|---|---:|---:|---:|---:|
| RTX PRO 6000 · 600 W | 12.411 | 12.412 | 2310 | 600 |
| H100 SXM · 650 W | 15.684 | 15.753 | 705 | 270 |
| B200 · 1000 W | 3.789 | 3.816 | 1462 | 990 |

All runs used vLLM 0.34.0, PyTorch 2.14.0+cu130, Triton 3.8.0 and
CUTLASS DSL 4.8.0. GPU drivers were RTX PRO 6000 620.70.10, H100
615.71.10, B200 615.71.10. Run the FlashInfer-only sweep with the
in-tree benchmark.

```bash
python benchmarks/bench_multi_head_latent_moe.py --heads 3 --tokens 1 128 4096 28906 115600 340000 680000 --sustained
python benchmarks/bench_multi_head_latent_moe.py --heads 2 6 12 --tokens 115600 --sustained
```

</details>

**Large T:** memory-gated tests run the op at H=3 T=680,000 (y > 2^31
elements) and H=12 T=700,000 (x and out > 2^31)
on each backend: finite, bitwise deterministic, matching the fp64 router
and reference. These are earlier correctness runs.

### Known limitations

- SM120/SM121 uses D=256 and an I divisible by 16. SM90 supports D in
{64, 128, 256, 512} with I divisible by 128, with a fused MLP at D=128
or 256. SM100 accepts a power-of-two D of at least 128 and an I
divisible by 128, with a fused MLP at D=256. The router supports up to
256 experts per head and top_k up to min(E, 32).
- Row indices are int32: T*H*top_k sorted rows must stay below ~2^31
(raises `ValueError`).

## 🔍 Related Issues

Head expert parallelism builds on this operator.
https://github.com/flashinfer-ai/flashinfer/pull/10267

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

`pytest tests/moe/test_multi_head_latent_moe*.py`:

| GPU | default tier | slow tier (`MHL_MOE_SLOW=1`, 160 fuzz configs,
large shapes) |
|---|---|---|
| RTX PRO 6000 (SM120) | 155 passed, 226 skipped | 301 passed, 220
skipped |
| H100 (SM90), incl. `tests/moe/test_unified_moe.py` | 590 passed, 227
skipped | 382 passed, 139 skipped |
| B200 (SM100), one GPU | 222 passed, 179 skipped | 379 passed, 162
skipped |

The split kernel head `6f71d61f` also passed the production-shape FP64
reference, bitwise determinism and CUDA Graph replay tests on each of
H100, B200 and RTX PRO 6000 (3 passed per GPU). The public package
import and standalone signature were checked on each run.

The table above records the earlier full local-operator test matrix.
Both B200 tiers ran on `e4453f9c`. The H100 and RTX PRO 6000 counts come
from earlier local-operator runs.
Skips include backend tests for other architectures.
Local-operator coverage includes an fp64 PyTorch reference, determinism,
batch invariance, CUDA Graph replay, bitwise fused/two-GEMM and
2-CTA/1-CTA checks, input validation, randomized fuzz cases and
memory-gated large-T tests.

- [x] Tests have been added or updated as needed.
- [x] The reported local test runs passed.
- [ ] This PR requires full-scope CI.

Suggested GPU CI command for an authorized reviewer:

`@flashinfer-bot run tests/moe/test_multi_head_latent_moe.py`

The CPU Trace Apply regression lives in
`tests/cpu/trace_apply/test_trace_apply.py`.

Local pre-commit checks passed on the earlier 27-file kernel split.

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

## Review follow-up

The single-device operation stays in `flashinfer.fused_moe`. The
companion #10267 covers expert-parallel dispatch, return, and
communication.

- The portable and SM100 routers preserve the original sigmoid score for
each selected expert. Bias participates in top-k selection only.
- Routing and expert compute share 16-byte-aligned activations. A
contiguous view with a misaligned address is copied once.
- The portable router uses a one-dimensional launch grid. The end-to-end
matrix includes a 4,194,241-token regression on SM90 and SM120.
- Public API cases are consolidated in
`tests/moe/test_multi_head_latent_moe.py`, including FP64 reference
comparisons, routing, input alignment, deterministic outputs, and CUDA
Graph replay.

Validation on `450fd4d2` with PyTorch 2.14.0+cu130 and CuTe DSL 4.8.0,
with the large-batch test enabled:

| GPU | Passed | Skipped |
| --- | ---: | ---: |
| H100 NVL | 11 | 1 |
| B200 | 10 | 2 |
| RTX PRO 6000 Blackwell Server Edition | 10 | 2 |

Skips are architecture-specific. Changed-file pre-commit checks passed.
The three-GPU performance comparison was measured on `bd6d501c`.

On `ff19f9fa`, trace export and Trace Apply share the same
prepared-weight mapping. The six CPU regression cases register a
candidate using the exported definition name, call the public API and
verify that the candidate receives the original weight tensors. They
cover SM90, SM100 and SM120 with and without routing outputs. The local
CPU Trace Apply, trace registry and template consistency suites passed
1,555 tests with 2 skipped.

## Reviewer Notes

- [x] Stable API tracing for `multi_head_latent_moe`. The registered
templates describe native prepared weights on SM90, SM100, and SM120,
with separate schemas for output-only and routing returns. One
checked-in SM90 example demonstrates the output-only schema. Shared
trace registry and consistency tests cover the registered backend and
routing variants.
- Proposed on the stable path (arch-neutral API); can move under
`flashinfer/experimental/` if preferred.
- Standalone op rather than a `MoELayer` backend: per-head routing and
clamped SwiGLU don't map onto current packs.
- Written with an AI coding assistant and reviewed by the author.

Claude Code and Codex assisted with implementation and validation.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **New Features**
- Added multi-head latent MoE support for compatible NVIDIA GPUs,
including weight preparation, expert routing, expert computation, and
optional routing details in results.
  - Added trace templates for supported GPU backends.
- **Documentation**
- Documented the operator, supported hardware, and key usage
constraints.
- **Tests**
- Added correctness coverage across supported GPU architectures,
including routing behavior, varied inputs, and CUDA graph replay.
- **Chores**
- Added a configurable benchmark with optional sustained-run
measurements and CSV output.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Signed-off-by: Sylar Li <sylarl@dl325-0510.ipp1a1.colossus.nvidia.com>
Co-authored-by: Sylar Li <sylarl@dl325-0510.ipp1a1.colossus.nvidia.com>

### [b8fdb29](https://github.com/flashinfer-ai/flashinfer/commit/b8fdb296dc04c41282a24b3dc08cfd92182a39de)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-08T07:58:49Z
- **提交信息**: perf(moe_ep): share scratch across MegaMoE workspaces (#10262)

<!-- .github/pull_request_template.md -->

## 📌 Description

Share launch scratch across fixed capacity plans on one MegaMoE layer.
Call `create_workspace_group()` to opt in. Each handle keeps its own
communication buffers, output and counters.

Both workspace calls accept a per-handle kernel variant and fixed knobs.
Inference and GenPhase handles reuse the layer's packed weights. Run the
group's forwards and graph replays in order on one CUDA stream.
Blackwell sharing supports unified CuTeDSL within one NVLink domain with
the default separate finalizer.

## 🔍 Related Issues

<!-- Link any related issues here -->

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

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/moe_ep/test_sm107_shared_scratch_multirank.py
tests/moe_ep/test_sm100_shared_scratch.py
tests/cpu/moe_ep/test_mega_workspace_api.py
tests/cpu/moe_ep/test_legacy_autotune_collective_failures.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: Rubin and Blackwell with at least two
NVLink-connected GPUs for their distributed tests. The host tests are
CPU-only.
- CUDA Toolkit: CUDA 13 with native support for the architecture under
test.
- Environment variables: Set `CUTE_DSL_ARCH` to the target architecture,
such as `sm_107a` or `sm_100a`.
- Optional packages that must be installed for the tests to run rather
than skip: `nvshmem4py-cu13` and CuTe DSL with support for the target
architecture.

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
* Added workspace groups for compatible MegaMoE profiles, allowing them
to share scratch memory while keeping outputs and other buffers
separate.
  * Added optional kernel-variant selection when creating a workspace.
* Added guidance on profile consistency, execution order, and graph
lifetime requirements.
* **Bug Fixes**
  * Improved cleanup when grouped workspace allocation or binding fails.
* Added checks for unsupported or inconsistent workspace configurations.
* Improved reliability of grouped workspaces across graph capture,
replay, and multi-rank execution.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Akaash Parthasarathy <akaashp@nvidia.com>

### [63b7cff](https://github.com/flashinfer-ai/flashinfer/commit/63b7cff139844abde25199a501a6cbfc69bf7819)

- **作者**: hsr1234563
- **时间**: 2026-12-08T04:22:24Z
- **提交信息**: perf(sparse): optimize Sage FP8 blk64 attention and KV tails (#10104)

Port BSA 9698fce (#9) FP8 softmax, scale prefetch, persistent
scheduling, epilogue, register allocation, and SM-count-aware split-KV
policy to CuTe. Preserve the existing Cake auto-backend preference.

Handle physical Q/KV tails, explicit block sizes, and variable sparse
counts. Include the BF16 TMA/masking/planner fixes proposed in
FlashInfer #5090. Fix CLC, partial-CTA TMEM barriers, and persistent
V-scale cache reuse. Write aligned caller outputs directly to avoid
temporary output copies.

Add reproducible old/new/Cake accuracy and performance comparisons, a
safe #5090 reproducer, CPU policy checks, graph replay and boundary
regressions. B200 validation: 141 passed, 33 skipped; 9 CPU tests
passed; targeted memcheck, synccheck, racecheck, and initcheck clean.
Measured FP8 graph latency improves 13-42%; document BF16 control
overhead and memory tradeoffs. SM103 and SM107 hardware validation
remains outstanding.


Sage FP8 attention — excluding quantization

| Q length | KV length | TopK | Old CuTe | New CuTe | Speedup |
|---:|---:|---:|---:|---:|---:|
| 4096 | 8192 | 32 | 39.072 | 22.656 | 1.725× |
| 4096 | 8192 | 128 | 80.640 | 62.624 | 1.288× |
| 16384 | 16384 | 256 | 444.415 | 385.727 | 1.152× |
| 64 | 16384 | 256 | 26.688 | 19.936 | 1.339× |
| 8192 | 65536 | 1024 | 1049.470 | 830.814 | 1.263× |

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Sage FP8 sparse attention on supported SM100-family GPUs now supports
variable sparse block counts, partial final KV blocks, and
caller-provided output buffers.
* Added automatic split selection and support for additional FP8 and
BF16 tail cases.
  * Added reproducible performance and numerical-accuracy benchmarks.
* **Bug Fixes**
* Improved handling of uneven KV layouts, masked tails, and preallocated
output layouts.
  * Zero softmax scales now raise an error.
* **Documentation**
* Added guidance on supported behavior, benchmark usage, and validation
results.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: root <root@umb-b200-248.ipp8c2.colossus.nvidia.com>
Co-authored-by: root <root@umbriel-b200-047.ipp4a1.colossus.nvidia.com>
Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [d1d6b4a](https://github.com/flashinfer-ai/flashinfer/commit/d1d6b4ae057bf77fb970b2046d765bb51f9ccbf4)

- **作者**: oiiai-oiiai
- **时间**: 2026-12-08T04:02:05Z
- **提交信息**: fix(autotuner): keep blocklisted managed-cache records during distributed retuning (#10016)

<!-- .github/pull_request_template.md -->

## 📌 Description

Rebased onto main, where #9777 already checks the tactics blocklist at
every cached-winner source. What is left of #10007:

A listed managed-store record is a miss on every rank that loads the
blocklist, so distributed tuning retires the key before profiling, and
`_discard_profile_cache` deleted the shared record. The record may still
serve processes that run without the blocklist, and if profiling then
fails (for example, an input OOM), nothing replaces it.
`_discard_profile_cache` now keeps such a record: this process never
serves it, and a successful retune overwrites it through publish.
`ManagedAutotuneCache.discard(keep=...)` decides on the record on disk,
not on this process's lookup memos. Publish and a conditional discard of
one entry hold that entry's `flock` (`locks/<operation_hash>.lock`) for
the file operation only, never while tuning, so the discard checks and
removes the same record and writers of one entry take turns.

Also adds tests for the managed-store and bundled-config checks from
#9777, and documents the rule in `backend_notes.md` and the autotuner v2
design doc.

## 🔍 Related Issues

Closes #10007. Follow-up to #9777 and #10015.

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
      Reason: not needed; Python-only autotuner change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/autotuner/test_tactics_blocklist.py
tests/cpu/autotuner/test_autotuner_distributed.py`

New CPU tests in `TestBlocklistAllSources` and
`tests/cpu/autotuner/test_managed_store_multiwriter.py` (runs in the CPU
lane of every CI run), and four gloo cases (`blocklisted_record_oom`,
`blocklisted_record_retune` and their `_prewarmed_miss` variants; world
sizes 2 and 4). Without the fix, the retirement tests and the gloo cases
fail because the record file is gone. On CPU, the rest of
`tests/autotuner` and `tests/cpu/autotuner` passes; the tests that fail
need CUDA, cuda-python or nvcc and fail without this change too. Not
rerun on a GPU; the change is Python-only.

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: any
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
  none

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

As agreed in #10007, the per-hit memory check, the late-load sweep and
the `generation` counter are gone. CodeRabbit's shortlist point on the
earlier version no longer applies: shortlists are process-local and
built after `_blocklist.filter`.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Cached tactics on the blocklist are now treated as cache misses across
supported cache sources, including during distributed autotuning.
* Blocklisted managed-cache entries remain stored when rejected,
preserving them for other processes. A successful retune replaces the
entry; unsuccessful profiling leaves it unchanged.
* Managed-cache retirement checks persisted records before removing
entries, helping preserve valid entries when cache updates occur
concurrently.
* **Documentation**
* Clarified how the tactics blocklist affects cached results and
profiling, including the handling of tactic `-1`, and documented
managed-cache behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Yang Xu <yanxu@nvidia.com>
Co-authored-by: Yang Xu <yanxu@nvidia.com>

### [7e0c9e1](https://github.com/flashinfer-ai/flashinfer/commit/7e0c9e1da348dbbd3acbf6d00594cd86b5ce308e)

- **作者**: Mr Knight
- **时间**: 2026-12-08T04:01:51Z
- **提交信息**: perf(moe_ep): SM120 nosync MegaMoE W4A4 (MXFP4/NVFP4) and W4A8 GIN/ring optimizations (#10367)

<!-- .github/pull_request_template.md -->

## 📌 Description

Follow-up to #9657 (SM120 nosync MegaMoE, W4A8). Two parts:

1. **W4A4**: `activation="mxfp4"` / `"nvfp4"` for the nosync kernel —
FP4 staged rows and FC1 output, k64 block-scaled FP4 MMA (`kind::mxf4` /
`kind::mxf4nvf4`), one JIT build per format. NVFP4 takes
`Nvfp4MoEWeights` (UE4M3 per-16 scales, per-expert multipliers). The
cake fallback stays W4A8, so `"nvfp4"` runs as the layer's only backend
(`Sm120_Mxfp4_Mxfp8_Bf16_Nosync_MegaMoeConfig(activation=...)`).
2. **Kernel and GIN optimizations for both W4A8 and W4A4**:

| Change | Where it helps | What it replaces |
| --- | --- | --- |
| Activation ring: W4A8 / W4A4 32- and 64-token items stage their K
steps through 3 / 4 shared-memory buffers, each with a full mbarrier
(every thread's `cp.async` landed) and an empty one (every warp's MMAs
done) | 32 / 64-token items (W4A8 224 tokens per rank, forced 64: 1220 →
1135 µs) | a double buffer with two CTA-wide `__syncthreads` per K step
|
| Chunked GIN rows + single-context polling: from `n * world_size`
routes' worth of 512 MXFP8 rows of hidden 5120 (~86 tokens per rank for
DeepSeek-V4.1-Flash, FP4 about twice that) a GIN source sends every
routed copy, in the receiver's (local expert, slot) order, straight into
its expert pool, in 4 puts of a quarter of its local experts on one
deterministic context `(src + dst) % nctx` with a signal each; in gated
launches (`kGate`) an FC1 item waits at its claim until the ready prefix
covers quarters `0..c` | 128–224 tokens per rank with GIN peers: EP8
across sockets, EP16 / EP32 | one put of the deduplicated token rows +
slot table, and every FC1 waiting for all rows of all sources (kept
below the threshold) |
| 2-of-4 GIN contexts for `capacity <= 256` | every EP8 / EP16 / EP32
call with GIN peers (halves per-poll signal loads: 2–5% across 1–224
tokens per rank) | polling all 4 contexts |
| The last CTA advances the GIN signal totals with all its threads |
every call with GIN peers (the 4 chunk counters made the serial loop
cost ~10 µs) | a serial loop on thread 0 |
| Width rule beyond 8 ranks (`H < 5120`: 32 from >32 at EP16, from ≥48
W4A8 / ≥80 W4A4 at EP32; stays in `{16, 32}` for 2 CTAs/SM with
row-major weights) | EP16 / EP32 at 64–224 tokens per rank (shorter FC2
NIC tail without dropping to 1 CTA/SM) | EP8 width crossover |
| W4A4 wide items read each K64 chunk's activations and scale word from
shared memory as the MMAs go | W4A4 32 / 64-token items: the
128-register builds spilled 96–256 B of stack (DeepSeek-V4-Flash NVFP4
EP8, 224 tokens per rank: 870 → 539 µs) | the whole step's activations
of every token group in registers |
| Benchmark: `--routing balanced` sends a rank's copies to its local
experts in turn, so every expert is reached | comparable numbers | `(g +
7 s) % E_local`, which left some experts idle (DeepSeek-V4.1-Flash EP16:
9 of 24 local experts reached), so #9657's tables are optimistic in
absolute terms; its nosync / cake ratios used the same routes and stand
|

No API change for W4A8 callers; the switch rule (`max_tokens_per_rank`
224, `max_tokens_per_expert` 128) is unchanged.

### Performance

RTX 6000D (8 per host, GPUs behind ConnectX-8 integrated switches: P2P
within a socket, NCCL GIN across sockets and hosts, 8 × 400 Gb/s RoCE
ports, NCCL 2.30.7, CUDA 13.0). `benchmarks/bench_megamoe_mxfp4_sm120.py
--routing balanced --cold-l2 --repeats 1 --rounds 20`, MoE layer only
(`compute_staged` after `stage_inputs`), µs per layer, slowest rank,
median of 20 rounds, every GPU idle.

- `main` (#9657, `2b2df4d9`) and `cake` (`--backend cake --transport
all_gin`) baselines: RTX 6000D CX8 hosts, `NCCL_IB_TC=96`, measured with
this PR's balanced routing.
- **this PR** (W4A8 / W4A4 MXFP4 / W4A4 NVFP4, `--backend nosync-only
--nosync-transport auto`): RTX 6000D CX8 hosts (1 / 2 / 4 hosts for EP8
/ EP16 / EP32), lossless `NCCL_IB_TC=160`, GPU clocks locked at 2430
MHz.
- Shapes: DeepSeek-V4.1-Flash (`flash41`: hidden 5120, intermediate
2304, 384 experts, top-6), GLM-5.3-Flash (`glm53flash`: 4096, 2048, 288,
top-8), DeepSeek-V4-Flash (`flash`: 4096, 2048, 256, top-6).

**DeepSeek-V4.1-Flash, EP8, one host (µs)**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: |
| `main` (#9657), W4A8 | 183.6 | 794.7 | 813.0 | 817.8 | 839.2 | 868.1 |
898.6 | 928.3 | 964.4 | 1006.4 |
| **this PR, W4A8** | **174.1** | **784.4** | **792.6** | **794.6** |
**813.1** | **825.3** | **853.0** | **866.3** | **897.0** | **929.5** |
| this PR, W4A4 MXFP4 | 170.0 | 782.3 | 788.5 | 786.4 | 796.7 | 806.9 |
823.0 | 841.7 | 847.9 | 868.4 |
| this PR, W4A4 NVFP4 | 174.1 | 862.2 | 870.4 | 866.3 | 870.4 | 878.6 |
888.8 | 899.1 | 911.3 | 931.8 |
| cake (W4A8) | 361.1 | 1010.0 | 1020.5 | 1041.5 | 1061.7 | 1086.2 |
1129.9 | 1125.0 | 1131.2 | 1146.8 |
| W4A8: this PR / `main` | 0.95× | 0.99× | 0.97× | 0.97× | 0.97× | 0.95×
| 0.95× | 0.93× | 0.93× | 0.92× |
| W4A8: this PR / cake | 0.48× | 0.78× | 0.78× | 0.76× | 0.77× | 0.76× |
0.75× | 0.77× | 0.79× | 0.81× |

**GLM-5.3-Flash, EP8, one host (µs)**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: |
| `main` (#9657), W4A8 | 170.5 | 463.9 | 474.8 | 490.4 | 517.5 | 549.5 |
599.6 | 688.1 | 741.2 | 790.5 |
| **this PR, W4A8** | **158.7** | **444.4** | **448.5** | **454.7** |
**477.2** | **497.7** | **552.9** | **620.5** | **665.6** | **706.5** |
| this PR, W4A4 MXFP4 | 155.6 | 442.4 | 444.4 | 448.5 | 460.8 | 479.2 |
509.9 | 544.8 | 590.8 | 616.4 |
| this PR, W4A4 NVFP4 | 159.7 | 473.1 | 475.1 | 477.2 | 487.4 | 506.6 |
538.6 | 578.3 | 620.5 | 633.8 |
| cake (W4A8) | 354.4 | 668.7 | 675.4 | 701.4 | 735.2 | 759.0 | 765.0 |
775.3 | 785.3 | 791.5 |
| W4A8: this PR / `main` | 0.93× | 0.96× | 0.94× | 0.93× | 0.92× | 0.91×
| 0.92× | 0.90× | 0.90× | 0.89× |
| W4A8: this PR / cake | 0.45× | 0.66× | 0.66× | 0.65× | 0.65× | 0.66× |
0.72× | 0.80× | 0.85× | 0.89× |

**DeepSeek-V4.1-Flash, EP16, two hosts (µs)**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: |
| `main` (#9657), W4A8 | 198.7 | 453.1 | 469.4 | 489.8 | 514.6 | 547.7 |
581.8 | 660.0 | 711.6 | 766.1 |
| **this PR, W4A8** | **184.3** | **438.3** | **447.5** | **459.8** |
**493.6** | **494.6** | **511.0** | **579.2** | **598.0** | **645.1** |
| this PR, W4A4 MXFP4 | 182.0 | 436.2 | 444.4 | 450.5 | 466.9 | 507.9 |
520.2 | 566.3 | 561.2 | 589.8 |
| this PR, W4A4 NVFP4 | 185.4 | 464.9 | 479.2 | 479.2 | 495.6 | 525.3 |
545.8 | 584.7 | 598.0 | 619.5 |
| cake (W4A8) | 422.1 | 676.5 | 679.5 | 705.0 | 766.7 | 814.9 | 814.9 |
856.8 | 905.0 | 932.6 |
| W4A8: this PR / `main` | 0.93× | 0.97× | 0.95× | 0.94× | 0.96× | 0.90×
| 0.88× | 0.88× | 0.84× | 0.84× |
| W4A8: this PR / cake | 0.44× | 0.65× | 0.66× | 0.65× | 0.64× | 0.61× |
0.63× | 0.68× | 0.66× | 0.69× |

**GLM-5.3-Flash, EP16, two hosts (µs)**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: |
| `main` (#9657), W4A8 | 183.4 | 297.0 | 313.4 | 338.4 | 377.1 | 430.0 |
479.5 | 582.7 | 656.2 | 762.4 |
| **this PR, W4A8** | **170.0** | **278.5** | **282.4** | **298.6** |
**350.2** | **362.5** | **401.4** | **486.4** | **540.7** | **622.6** |
| this PR, W4A4 MXFP4 | 167.9 | 274.4 | 278.5 | 284.7 | 320.5 | 356.4 |
388.1 | 421.6 | 473.1 | 534.5 |
| this PR, W4A4 NVFP4 | 171.8 | 288.8 | 294.9 | 307.2 | 350.2 | 374.8 |
410.6 | 439.3 | 483.3 | 550.5 |
| cake (W4A8) | 427.4 | 520.2 | 529.4 | 551.5 | 605.3 | 626.5 | 681.0 |
752.5 | 822.1 | 839.2 |
| W4A8: this PR / `main` | 0.93× | 0.94× | 0.90× | 0.88× | 0.93× | 0.84×
| 0.84× | 0.83× | 0.82× | 0.82× |
| W4A8: this PR / cake | 0.40× | 0.54× | 0.53× | 0.54× | 0.58× | 0.58× |
0.59× | 0.65× | 0.66× | 0.74× |

**DeepSeek-V4.1-Flash, EP32, four hosts (µs)**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: |
| **this PR, W4A8** | **190.5** | **280.6** | **286.7** | **311.3** |
**362.5** | **382.9** | **405.5** | **488.4** | **526.3** | **608.2** |
| this PR, W4A4 MXFP4 | 188.4 | 276.5 | 282.6 | 299.0 | 338.9 | 377.8 |
406.5 | 462.8 | 472.0 | 524.0 |
| this PR, W4A4 NVFP4 | 192.5 | 286.7 | 290.8 | 309.2 | 353.3 | 391.2 |
418.8 | 466.9 | 498.7 | 544.8 |

**GLM-5.3-Flash, EP32, four hosts (µs)**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: |
| **this PR, W4A8** | **176.1** | **194.6** | **208.9** | **235.5** |
**314.4** | **350.2** | **405.5** | **454.7** | **552.0** | **610.3** |
| this PR, W4A4 MXFP4 | 174.1 | 194.5 | 206.8 | 225.3 | 299.0 | 330.7 |
389.1 | 426.0 | 496.6 | 556.0 |
| this PR, W4A4 NVFP4 | 178.2 | 198.7 | 213.0 | 231.4 | 311.3 | 331.8 |
391.2 | 420.9 | 497.7 | 559.1 |

**DeepSeek-V4-Flash, EP32, four hosts (µs)**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: |
| **this PR, W4A8** | **161.8** | **184.3** | **188.4** | **211.7** |
**278.5** | **326.7** | **330.8** | **380.9** | **438.3** | **503.8** |
| this PR, W4A4 MXFP4 | 159.7 | 180.2 | 184.3 | 200.7 | 244.7 | 299.0 |
317.4 | 366.6 | 423.9 | 444.1 |
| this PR, W4A4 NVFP4 | 163.8 | 186.4 | 191.5 | 206.8 | 251.9 | 311.3 |
325.0 | 369.7 | 426.0 | 447.2 |

**H=3840 / I=1280 / E=384 / top-8, EP32, four hosts (µs)**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: |
| **this PR, W4A8** | **144.4** | **178.9** | **184.3** | **217.1** |
**290.8** | **307.2** | **355.7** | **407.5** | **475.1** | **585.7** |
| this PR, W4A4 MXFP4 | 142.4 | 172.0 | 179.2 | 205.8 | 257.0 | 293.6 |
354.3 | 447.2 | 442.1 | 538.6 |
| this PR, W4A4 NVFP4 | 145.4 | 180.2 | 184.3 | 208.7 | 259.1 | 297.0 |
358.4 | 403.1 | 447.2 | 544.8 |

## 🔍 Related Issues

Follow-up to #9657 and #8806.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (ruff 0.12.8 check / format, mypy 1.17.1,
and clang-format 19.1.1 on all changed files)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/moe_ep/test_moe_ep_sm120_w4a8_nosync_mega.py`

Changes to `tests/moe_ep/test_moe_ep_sm120_w4a8_nosync_mega.py`: W4A4
(MXFP4) through the layer with the cake fallback — EP2/4/8, skewed
routing, every item width, the model shapes, over GIN; every activation
format (W4A8, MXFP4, NVFP4) as the layer's only backend;
`test_sm120_nosync_chunked_rows` (EP8 `"auto"` and `"nic"`,
DeepSeek-V4.1-Flash, uneven rows, 1–224 tokens per rank: both GIN row
paths and the gated FC1 items, W4A8 and MXFP4); `quantize_input=False` +
`activation="mxfp4"` fallback check;
`test_sm120_nosync_multihost_model_shapes` also in MXFP4. Every call is
checked against a dense reference with the format's numerics.

On the final commit (RTX 6000D, ConnectX-8 hosts, `NCCL_IB_TC=160`):

| What | Ranks | Hosts | Result |
| --- | --- | --- | --- |
| full file, `FLASHINFER_TEST_MEGAMOE_SM120_NIC=1` | 2–8 | one | 76
passed, 14 skipped |
| `test_sm120_nosync_w4a4_model_shapes[dsv4_flash]` (5× repeat) | 4 |
one | 5/5 passed |
| `-k multihost` under `torchrun` | 16 | two | 12 passed on every rank |
| `-k multihost` under `torchrun` | 32 | four | 12 passed on every rank
|

Skipped: the cutedsl fallback (needs NVSHMEM) and the multi-host tests
outside `torchrun`.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM120 (≥ 2 GPUs; the GIN tests 8 GPUs on a
GIN-capable network)
- CUDA Toolkit: cu13
- Environment variables: `FLASHINFER_TEST_MEGAMOE_SM120_NIC=1` for the
GIN tests, `FLASHINFER_TEST_MEGAMOE_SM120_MULTIHOST=1` under `torchrun`
for the multi-host ones
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-nccl-cu13==2.30.7` (GIN tests)

## Reviewer Notes

- **Memory:** with GIN peers the staging region per GIN rank grows to
the larger of the old block and a call's routed copies (`capacity *
min(top_k, local experts)` rows), e.g. +95 MB per rank for
DeepSeek-V4.1-Flash at EP16 (the combine regions stay the larger part).
- **JIT:** builds with GIN pairs compile a second (`kGate`) variant of
the 16 / 32 / 64-token kernels; the P2P-only builds do not.
- **Counters:** the counter block grows by the 4 chunk counts per rank;
workspaces are sized from `counter_ints()` as before.
- **Defaults are empirical:** the chunk threshold, the ring depths,
2-context GIN cap (`capacity <= 256`), and the width rule come from RTX
6000D sweeps (balanced routing); `tokens_per_item` stays the override.
- **CUDA 13.4:** built with nvcc 13.4 (`nvcr.io` PyTorch 26.08 based
images) the W4A8 kernel at 32+ tokens per rank measured 1.3–2.2× slower
than with nvcc 13.0 on the same host, on `main` as well as here; not
investigated in this PR.

AI assistance: written with Devin and coding assistant.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added MXFP4 and NVFP4 activation support for eligible SM120 MoE
workloads, including configurable activation and scaling options.
* Added standalone NVFP4 weight support and expanded routing options for
distributing expert workloads.
* **Bug Fixes**
* Improved handling of chunked routing and expert arrivals, including
support for wider work items.
* **Documentation**
* Updated backend and performance guidance with supported formats,
routing behavior, and workload recommendations.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Yang Xu <yanxu@nvidia.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Yang Xu <yanxu@nvidia.com>

### [2c04ac4](https://github.com/flashinfer-ai/flashinfer/commit/2c04ac4aef8dc15448470b32e7493b581f63ab2f)

- **作者**: Yang Xu
- **时间**: 2026-12-08T02:51:52Z
- **提交信息**: feat(attention): add flashinfer.deco_attention (DeCo-Attention CuTe DSL kernels from TensorRT-LLM) (#10437)

## 📌 Description

Adds `flashinfer.deco_attention`: dense non-causal attention `softmax(q
k^T / sqrt(128)) v` for BF16 `[B, S, H, 128]`, computed with an NVFP4 QK
whose quantization error is compensated by low-rank channels and an FP8
(or, on SM120, NVFP4) PV. The kernels are TensorRT-LLM's DeCo-Attention
CuTe DSL kernels, copied unchanged.

**Public API** (`flashinfer/deco.py`, exported from `flashinfer`):

```python
out = flashinfer.deco_attention(q, k, v)                                   # one call; allocates out/workspace if not given
size = flashinfer.deco_attention_workspace_size(B, S, H, device)          # two steps, CUDA-graph capturable
ops = flashinfer.deco_attention_prepare(q, k, v, workspace, valid_seq_lens=None)
flashinfer.deco_attention_run(ops, out)
```

- `backend="auto"` is the only accepted value for now. Internally it
walks a registry of implementations (`name -> supports / workspace_size
/ prepare / run`) and takes the first that accepts the call, so another
implementation can register later without changing callers. The only
implementation today is the vendored CuTe DSL one (internal key
`cute_dsl`).
- `pv_format` (`"fp8"` / `"nvfp4"` / `None` = the GPU's default) is
shared. Implementation-specific knobs go in `backend_options`; for this
implementation those are `rank` (compensation rank, 32 by default) and
`rows` (int32 token indices the compensation basis is estimated on).
- Declines: `NotImplementedError` naming the reason when no
implementation takes the call (GPU arch other than
SM100/SM103/SM107/SM120, `nvidia-cutlass-dsl < 4.8.0`, or a device whose
arch differs from the process's kernel target; the upstream kernels fix
their target per process from CUDA device 0). Bad arguments (head dim !=
128, non-BF16, shape/alignment) raise `ValueError` from the upstream
checks.

**Vendored kernels** (`flashinfer/cute_dsl/attention/deco_attention/`,
62 files):

- Source: NVIDIA/TensorRT-LLM
`tensorrt_llm/_torch/visual_gen/cute_dsl_kernels/blackwell/deco_attention/`
at `7a44720abe0f72f78f45a9db4cf95d1d443aec77` (the latest commit
touching that path on TensorRT-LLM main as of 2026-12-05).
- Every file is byte-identical, license headers included, except **one
edit**:

  | File | Upstream | Here |
  |---|---|---|
| `runtime.py` line 28 | `from tensorrt_llm.logger import logger` |
`import logging` / blank / `logger = logging.getLogger(__name__)` |

It is the only `tensorrt_llm` import in the tree; the logger is used
once, to log each kernel compilation.
- `PROVENANCE.md` (new, in the dir) records project, path, commit,
paper, the edit and a re-sync recipe (`rsync` from upstream, re-apply
the edit, `diff -r` must show only those lines). Upstream's own
`README.md` is kept as-is.
- Excluded from ruff and mypy like the other verbatim TRT-LLM drops
(pyproject note: "DeCo attention CuTe DSL kernels from TRT-LLM; kept
as-is for clean re-sync"). `NOTICE` gets a credit entry. `README.md` and
`PROVENANCE.md` are package data.

## 🙏 Credits

The method and the kernels are **DeCo-Attention** by the TensorRT-LLM
authors (NVIDIA TensorRT-LLM,
`tensorrt_llm/_torch/visual_gen/cute_dsl_kernels/blackwell/deco_attention`),
described in arXiv 2611.32035. This PR only wraps them; all kernel
credit is theirs.

## 🧪 Tests

`tests/attention/test_deco_attention.py`:

- Relative L2 error of O vs an fp32 reference on randn, outlier (4
channels x10 in Q and K) and peaky (Q, K x2) inputs, at `[1, 4096, 4]`
and `[2, 1000, 2]`, for each PV format the GPU offers. Bounds are the
maxima measured over B200, B300, Rubin and RTX PRO 6000, x ~1.3: fp8
randn 0.17 / outlier 0.14 / peaky 0.37 (measured 0.126 / 0.107 / 0.282);
nvfp4 0.23 / 0.18 / 0.39 (measured 0.177 / 0.139 / 0.297). DeCo trades
accuracy for speed by design (NVFP4 QK, FP8 P); these errors match
TensorRT-LLM's own kernel on the same inputs (outputs are bitwise
identical, below).
- Two-step API equals the one-call API bitwise; `valid_seq_lens` per PV
format (padded rows are zero, the prefix matches the reference of the
prefix).
- S == 1 with a contiguous tensor whose `stride(1)` is not `H*128`
(`is_contiguous()` ignores size-1 strides) gives the same bytes as the
canonical layout; `deco_attention_prepare` normalizes such strides
without a copy.
- Declines: head dim 64, FP16, `backend="cute_dsl"` (not public),
unknown `backend_options`, a PV format the GPU does not offer; on a GPU
without an implementation, `NotImplementedError`.
- Covered GPUs are decided from the compute capability
(SM100/103/107/120) and `nvidia-cutlass-dsl >= 4.8.0`, not by asking the
operator, so a failing import on a covered GPU fails the tests.
- `deco_attention` has a `TraceTemplate`
(`flashinfer/trace/templates/deco.py`; fp32 reference, relative-L2
check), with an example and its JSON.
- No wall-clock thresholds.

Runs at 81572df95, nvidia-cutlass-dsl 4.8.x: B200, B300 and Rubin `14
passed, 8 skipped` (the nvfp4 cases and the unsupported-GPU test); RTX
PRO 6000 `21 passed, 1 skipped`.

## ⏱️ Performance: FlashInfer entry vs TensorRT-LLM's entry (B300)

Same process, same inputs, ABBA order (4 legs each). Device time: CUDA
graph of prepare + run, 10 calls per replay, median of 15 replays, then
median over legs. Host time: eager enqueue cost per call (GPU kept
busy). Outputs are bitwise identical at every shape.

| S x H (B=1) | FlashInfer device (us) | TRT-LLM device (us) | FI vs
TRT-LLM | FI host (us/call) | TRT-LLM host (us/call) | bitwise equal |
|---|---|---|---|---|---|---|
| 4096 x 24 | 251.4 | 251.2 | slower by 0.1% | 146.0 | 135.7 | True |
| 16384 x 24 | 1202.2 | 1206.6 | faster by 0.4% | 201.7 | 193.4 | True |
| 32768 x 24 | 4311.1 | 4307.0 | slower by 0.1% | 146.5 | 137.1 | True |
| 75648 x 40 | 36155.4 | 36170.0 | faster by 0.0% | 147.3 | 139.5 | True
|

Device time is the same kernel: every gap is within ±0.4%, inside
leg-to-leg spread. The wrapper adds 8-10 us of host time per prepare+run
pair (registry lookup, API logging decorator, device guard), which the
CUDA-graph path does not pay.

## 🔍 Related Issues

None.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks on the changed files and fixed any reported
issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

  Suggested CI test targets: `tests/attention/test_deco_attention.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100, SM103, SM107 or SM120 (other GPUs run only
the decline test)
- CUDA Toolkit: any supported by nvidia-cutlass-dsl 4.8
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cutlass-dsl>=4.8.0

## Reviewer Notes

- The vendored dir must stay byte-identical; please review
`flashinfer/deco.py`, the tests and the packaging lines, and check the
vendored tree with the `diff -r` in `PROVENANCE.md`.
- Ready for review; please do not merge yet (merge waits for an explicit
go).
- GPU CI: `/bot run tests/attention/test_deco_attention.py
tests/trace/test_template_registry.py`. GPUs other than
SM100/103/107/120 run only the unsupported-GPU decline test; the
functional tests ran on B200, B300, Rubin and RTX PRO 6000 (above).
- TensorRT-LLM #22970 (tuning knobs, breaking) is absorbed in a separate
follow-up PR.

<!-- note to self: claude::8502b14e-3320-4033-8d96-1cfcbdf73259 — "DECO
worker: DeCo-Attention vs FROST/cuDNN dense" (task DECO phase 3) -->

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f00cff5](https://github.com/flashinfer-ai/flashinfer/commit/f00cff54f2b25db9985b4973be98f6ccd6d304e1)

- **作者**: Harrison Zhang
- **时间**: 2026-12-08T01:51:01Z
- **提交信息**: fix(prims-ts): VC-Attention on long sequences and repeatable results (#10327)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

**Background**
VC-Attention is a quantized attention kernel for video models. Before
each attention call, a
preparation step groups similar value tokens into tiles of 128 and
quantizes Q, K and V.
  
**What was wrong**
1. **Long sequences crashed.** With 8-bit Q/K and more than 262144 key
tokens, the kernel
failed at launch with "launch shared memory exceeds current GPU". It
stored one K scale per
128-token tile in shared memory, and that table outgrew the memory
available.
2. **Results were not repeatable.** The same input could give slightly
different outputs on
each run. The preparation did two things in an order that varies between
runs on the GPU:
it summed the tokens of each cluster, and it listed the tokens picked
for V repair.
3. **Accuracy dropped on very long sequences.** The tiles of one cluster
sat next to each
other. Their means added up to a large running sum in the kernel before
other clusters
cancelled it, and the tensor core's truncating adds lost precision at
that scale.

**The fix**
1. The K-scale table is capped at 2048 entries. On longer sequences the
kernel refills it
     every 2048 tiles, with the same code that filled it before.
2. The cluster sums are computed with a matrix product, which gives the
same bits on every
     run. The tokens picked for V repair are sorted before use.
3. The tiles of each cluster are spread over the sequence with a fixed
stride. Each tile
     keeps its tokens.
  
**Effect**
  - Sequences above 262144 tokens now run. Tested up to 4194304 tokens.
- Sequences up to 262144 tokens compile to the same kernel binary as on
main, so their speed
    is unchanged.
- The same input now gives bit-identical outputs on every run. On main,
a repeated grouping
matched the first one 5 times out of 10 at 131072 tokens and 0 out of 10
at 524288.
- With tile means, the error no longer grows with length. On main it was
0.07 at 1M tokens
and 0.14 at 2M. It is now 0.035 up to 4M tokens, the same as V repair.
  - The grouping step is about 8 % cheaper in GPU cycles than on main.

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

`tests/attention/test_attention_ts_vc.py` passes on B300 and B200. It
gains three checks in
existing tests: a 393216-token case, a grouping repeated three times at
524288 tokens, and the
  order of the V repair rows.

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: <!-- e.g. SM100 only; SM90 and SM100; any -->
- CUDA Toolkit: <!-- e.g. 12.9+; cu13 only; any -->
- Environment variables: <!-- e.g.
FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1; none -->
- Optional packages that must be installed for the tests to run rather
than skip:
<!-- e.g. nvidia-cudnn-frontend>=1.32.0, cupti-python, mpi4py; none -->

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

* **Bug Fixes**
* Improved VC attention support for long key/value sequences by keeping
quantization scales available as processing advances across tiles.
* Repair selections are processed in token order, with consistent
selection when residual energies are tied.
* **Improvements**
* Quantization grouping spreads full tiles through the sequence while
keeping tokens within each tile together. Identical inputs produce
consistent groupings, and partial tail tiles retain their sorted
position.
* Cluster totals are accumulated with improved numerical consistency
under mixed-precision settings.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [c7fb6c7](https://github.com/flashinfer-ai/flashinfer/commit/c7fb6c7d0b80e6d396afa6f3e68e0f58924df354)

- **作者**: ameynaik-hub
- **时间**: 2026-12-08T01:43:03Z
- **提交信息**: feat(kda): UMMA (tcgen05) backend for the experimental KDA ReplaySSM verify+flush kernel, with persistent launch, fp16 state and stochastic rounding (#9762)

<!-- .github/pull_request_template.md -->

## 📌 Description

Adds a **tcgen05 / UMMA (TMEM)** backend for the experimental KDA (Kimi
K3) ReplaySSM verify + flush kernel, the KDA counterpart of the GDN UMMA
kernel (#6274). It is selected through the existing experimental entry
`flashinfer.kda_decode.kda_delta_rule_mtp_ucache_flush` with a new
`backend="auto" | "hmma" | "umma"` argument.

**Stacked on #4864.** This branch contains #4864's commits (the HMMA
kernel, validation, tests and benches) plus the UMMA work on top. Until
#4864 merges, review the commits after `35c5d7597`; once it merges, this
PR's diff shrinks to the UMMA delta, the same way #6274 sat on #4081.

What is new relative to #4864:

- **UMMA kernel**
(`flashinfer/experimental/kda_ucache_flush/kda_replay_mtp_umma.py`, one
(request, head) per CTA). A fork of the GDN UMMA kernel with KDA's
per-key-channel decay folded into the UMMA operands: `e^{G_P}` scales
the readout operand, the window weights `w_j = e^{G_P - G_j}` scale the
history keys used by both the history and fold UMMAs, and `e^{G_P}` is
applied per column in the flush read-modify-write. bf16 operands use the
BF16 instruction-descriptor bits. Native T = 1..8 (HMMA builds T in {4,
8}); `w_ring` = 16 only (a 16-row window over the 32-slot ring).
- **Persistent variant** (`kda_replay_mtp_umma_persistent.py`) used
automatically at large batch (H <= 256, enough items per CTA slot): 4
CTAs per SM claim (request, head) items from a global counter and load
the next item's state while the current one computes. Each
CUDA-graph-captured launch gets its own counter slot, so concurrent
graph replays never share one. A launch that is aborted mid-flight
leaves its counter dirty; `persistent_counter_reset()` clears it. Output
is bitwise identical to the one-item kernel.
- **fp16 state pool and stochastic rounding** (UMMA only, same API and
schemes as GDN): an fp16 `initial_state_source` selects the fp16 pool;
`stochastic_rounding="philox"` (`rand_seed`, `philox_rounds` >= 2) or
`"lcg"` rounds the flushed state. Rings and outputs stay bf16.
- **`backend="auto"` picks UMMA on B200 (SM100) and Rubin (SM107)** and
keeps HMMA on SM90, other SM10x parts (B300 / SM103 is unmeasured) and
`pdl_trigger=True`. `backend="umma"` works on any SM10x. Calling the
experimental API is the opt-in, as before.
- Benchmark `bench_kda_ucache_flush.py` gains `--backend`, fractional
`--folds` (6.25 = 1/16 of rows flush), `--order random flush_first`,
`--state-dtype`, `--sr` and `--json`, with a cross-backend refcheck
before timing.

**Backwards compatibility.** New keyword arguments only (`backend`,
`stochastic_rounding`, `rand_seed`, `philox_rounds`). With the default
`backend="auto"`, B200 and Rubin callers now run the UMMA kernel:
results are within the existing tolerances of HMMA, not bitwise equal.

### Performance (B200, H = HV = 12, K = V = 128, w_ring = 16, bf16
state, random flush-row order)

ncu kernel time in µs (one call, cold cache), with DRAM % =
`dram__bytes.sum / gpu__time_duration.sum / ncu sustained peak` (~8.18
TB/s):

| Config | Backend | B=8 | B=64 | B=512 | B=1024 | B=2048 |
|---|---|---|---|---|---|---|
| T=4, 25 % flush | HMMA | 13.3 | 21.1 | 87.7 (46 %) | 165.8 (51 %) |
319.3 (54 %) |
| T=4, 25 % flush | UMMA | 8.6 | 15.3 | 60.9 (67 %) | 112.3 (76 %) |
214.5 (81 %) |
| T=8, 50 % flush | HMMA | 13.4 | 22.6 | 110.6 (46 %) | 208.8 (51 %) |
406.2 (54 %) |
| T=8, 50 % flush | UMMA | 9.4 | 18.7 | 86.4 (59 %) | 158.4 (70 %) |
304.4 (75 %) |
| T=1, 1/16 flush | UMMA (HMMA has no T=1) | 8.2 | 12.3 | 50.9 (65 %) |
89.9 (75 %) | 168.3 (81 %) |

UMMA / HMMA is 1.16-1.55x over B = 1..2048, both flush-row orders, at T
in {4, 8}.

fp16 pool and stochastic rounding, UMMA, B = 2048, µs (DRAM %):

| Config | bf16 | fp16 RN | fp16 + LCG | fp16 + Philox (10 rounds) |
|---|---|---|---|---|
| T=1, 1/16 flush | 170.1 (80 %) | 169.7 (80 %) | 169.1 (80 %) | 181.0
(76 %) |
| T=4, 25 % flush | 214.8 (81 %) | 215.2 (81 %) | 222.5 (78 %) | 257.0
(68 %) |
| T=8, 50 % flush | 306.6 (74 %) | 306.1 (74 %) | 346.5 (66 %) | 372.8
(60 %) |

Reproduce (cold-L2 CUPTI medians; at B >= 1024 these swing with power
capping on long runs, so the tables above use ncu):
```
python benchmarks/experimental/bench_kda_ucache_flush.py --t 4 --backend hmma umma --batches 8 64 512 1024 2048 --folds 25 --order random flush_first
python benchmarks/experimental/bench_kda_ucache_flush.py --t 8 --backend umma --state-dtype fp16 --sr none philox lcg --batches 512 2048 --folds 50
```

### Validation

- `tests/experimental/test_kda_ucache_flush.py` (HMMA, pinned),
`test_kda_ucache_flush_umma.py` (re-runs every base case on UMMA +
UMMA-only tests: HMMA parity, NaN-poisoned stale ring rows, persistent
== one-item bitwise, concurrent graph/stream launches, dirty-counter
recovery, H up to 256), `test_kda_ucache_flush_umma_fp16.py` (fp16
re-run + exact stochastic-rounding checks): on head 3367a449a, B200: 79
passed (base + containment + experimental API), 262 passed (UMMA), 302
passed / 7 skipped (fp16).
- Two independent adversarial audits (fp64 reference written from the
contract, guard-banded tensors, ~7,500 fuzzed kernel runs, stress with
graphs/streams/aborted captures, 466M flushed elements checked
bit-for-bit against an independent numpy Philox / LCG / `cvt.rs` model).
They found an H > 128 shared-memory overrun, a missing proxy fence
before the u-window release, a shared persistent counter under
concurrent graph replay, and `philox_rounds=1` silently running 2
rounds; all are fixed here with regression tests.
- compute-sanitizer 2027.1 memcheck / racecheck / synccheck / initcheck
across one-item and persistent kernels, bf16 / fp16 RN / Philox / LCG
and T in {1, 4, 8}: clean.
- Numerics: UMMA's max output error against an fp64 reference is <=
HMMA's on identical inputs (5.6e-3 vs 6.6e-3 relative); the fp16 pool
halves the folded-state error versus bf16.

### Update: warp-uniform TMEM addressing and Rubin (SM107) support

New commits since the first push (`79766b915`..`ac41074be`):

- **Warp-uniform `tcgen05.ld` / `tcgen05.st` addresses** (`79766b915`).
The consumers passed the per-thread index as the TMEM lane field; PTX
requires a warp-uniform address whose lane field is `32 * (warp % 4)`.
Every LDTM/STTM now takes one uniform-register address. Bitwise
identical (480 configs), B200 ncu 0.96-1.008x.
- **HMMA launch fault on Rubin at T=4, B*HV >= 4*SMs** (`b062ff19e`).
Root cause: the CuTe DSL derives the SMEM carveout from
`min_blocks_per_mp` x SMEM, and the tma-late T<=4 schedule asked for 7
CTAs/SM where only 6 fit; SM107 fails that launch (err 719) while SM100
tolerates it (same defect as #4957). On SM107 only, the HMMA launch now
caps blocks/SM at the SMEM fit and pins `preferred_smem_carveout=100`
(about 25 % faster than forcing 1 block/SM). B200 output unchanged.
- **4 CTAs/SM on Rubin** (`6468e95c0`). SM107 has 16 named barriers per
SM; the UMMA kernels used ids 1-4 (3 CTAs/SM). Two barriers are merged,
so ids are 1-3. Rubin theoretical occupancy 56 -> 75 % (one-item) and 75
-> 100 % (persistent); one-item kernel 1.17x geomean on Rubin. B200
bitwise identical, ncu 0.998x geomean.
- **Rubin persistent dispatch** (`affc500c1`): on SM107 the persistent
kernel is used at T <= 4 with >= 12 items per CTA slot (within 0.4 % of
the per-point best choice). B200 keeps its rule.
- **`auto` -> UMMA on Rubin** (`ac41074be`): UMMA beats the (fixed) HMMA
kernel at every measured point on Rubin TS4B (board 699-2G558-0201-T4B,
212 SMs, clocks locked):

| B | T=4, 0 % flush | T=4, 25 % | T=8, 0 % | T=8, 25 % |
|---|---|---|---|---|
| 8 | 1.52x | 1.72x | 1.48x | 1.63x |
| 64 | 1.24x | 1.38x | 1.28x | 1.38x |
| 512 | 1.23x | 1.32x | 1.16x | 1.28x |
| 2048 | 1.28x | 1.38x | 1.15x | 1.28x |

(UMMA / HMMA speed-up, CUPTI cold-L2 median of 100 replays; ncu
cross-check 1.09-1.69x.)

Validation on the head commit: B200 - 396 passed, 388 passed / 11
skipped; UMMA 384/384 and HMMA 48/48 bitwise vs the previous head;
compute-sanitizer 2027.1 clean (78 runs). Rubin TS4B -
`test_kda_ucache_flush.py` 53, `_umma` 343, `_umma_fp16` 388 passed / 11
skipped; the HMMA T=4 fault repro passes 24/24; compute-sanitizer 2027.1
clean (30 runs).

### Update: review fixes (`fa1d43048`..`3367a449a`)

- **CodeRabbit review** (`fa1d43048`): fp32 parameter cache removed
(in-place `A_log` / `dt_bias` updates are seen, including on graph
replay); capture check on the inputs' device; integer `flush_min`;
16-byte alignment checks before any launch (read-only inputs copied,
misaligned in-place buffers rejected); internally overlapping `output`
rejected; K~ proxy fence in the one-item kernel; persistent counter
reset requires an idle device and synchronizes; arena top-up waits for
its zero fill.
- **`w_ring=32` removed** (`2755852a1`): KDA is w16 only (16-row window,
32-slot ring); other values raise `ValueError` before launch. All
benchmarks here were w16; compiled w16 kernels are unchanged.
- **HMMA proxy-fence race fixed** (`2f404f178`): three in-kernel TMA
reloads of shared memory lacked a proxy fence after generic-proxy
accesses. H100 NVL, B = 4096, T = 8: 2/1500 and 9/1500 launches differed
before, 0/3000 after (both load schedules); racecheck clean. HMMA about
1-1.7 % slower on B200.
- **fp16 readout bound** (`3367a449a`): the exact rescale was reverted
(7-8 % at T = 8); the coherent error bound is documented and tested
instead.
- Validation on `3367a449a`: B200 UMMA outputs bit-identical to
`c0f45001d` (104/104 configs: bf16, fp16, fp16 + Philox, T = 1..8,
one-item and persistent); compute-sanitizer 2027.1 clean on both UMMA
kernels and HMMA; B200 bench vs `c0f45001d` (CUPTI cold-L2 minimum, two
GPU-swapped rounds): UMMA bf16 / fp16 / fp16 + Philox within about +-1.5
% at T = 1 / 4 / 8.

## 🔍 Related Issues

- Stacked on #4864 (KDA ReplaySSM HMMA kernel, the experimental
feature's tracker).
- GDN UMMA kernel this ports: #6274.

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

(`pre-commit run --files <changed files>` passes on the head commit.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason:

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/experimental/test_kda_ucache_flush.py
tests/experimental/test_kda_ucache_flush_umma.py
tests/experimental/test_kda_ucache_flush_umma_fp16.py`

## 🔬 Experimental Track

- [x] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #4864 (the feature's tracker; no separate issue yet)
- [x] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [x] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [x] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [x] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [x] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

```experimental-tests
tests/experimental/test_kda_ucache_flush.py
tests/experimental/test_kda_ucache_flush_umma.py
tests/experimental/test_kda_ucache_flush_umma_fp16.py
```

## Reviewer Notes

- `backend="auto"` here selects between two backends of an API that is
itself experimental (both arms live under `flashinfer/experimental/`);
it does not route a stable API to an experimental backend.
- Known limits, documented in the docstrings:
- With an fp16 pool, the readout operand goes subnormal once every
channel has strongly decayed (max G_P below about -10); the checkpoint
readout term can then be lost coherently, up to about K * 2^-25 *
max|S0| (~3.8e-6 max|S0| at K = 128) per output (G_P = -12.5 on all
channels, |S0| = 60000: y = 0 vs 0.224; negligible for |S0| <= ~100). An
exact power-of-two rescale fixes it but costs 7-8 % at T = 8, B >= 1024
(fp16 round-to-nearest), so it is not included.
  - The fp16 pool saturates to +-Inf above 65504.
- A dirty persistent counter (only an aborted launch leaves one) needs
`persistent_counter_reset()`; a self-healing tagged counter worked but
cost ~10 %.
- Under sustained back-to-back load the B200 hits its power cap; there
the persistent kernel is on par with the one-item kernel.
- The persistent kernel keeps two compile-time-off debug hooks (IKET
warp-phase ranges behind `KDA_UMMA_IKET=1`, and a hang-watchdog
address); they emit no code by default.
- `_umma_helpers.philox4x32_streams` (shared with GDN) runs 2 rounds
when asked for 1. KDA rejects `philox_rounds < 2`; the GDN entry still
accepts 1 and is untouched here.

AI assistance: the kernel, tests and benchmarks were developed with
Claude Code and reviewed/validated as described above.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an experimental KDA speculative-decode capability that verifies
draft tokens, updates history, and folds eligible history into state.
* Added backend selection, supported state-precision options, and
optional stochastic rounding.
  * Added an example demonstrating the workflow.

* **Documentation**
* Documented supported configurations, limitations, backend options, and
profiling controls.

* **Tests**
* Added coverage for correctness, validation, backend behavior,
determinism, and state-precision options.

* **Benchmarks**
* Added benchmarks for tuning the verify-and-flush kernel and comparing
it with recurrent verification.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [2796bd8](https://github.com/flashinfer-ai/flashinfer/commit/2796bd865911eb63e7f4c05a3b53199251ec5966)

- **作者**: feih-nv
- **时间**: 2026-12-08T01:00:25Z
- **提交信息**: chore: bump CUTLASS to v4.9.0 (#10311)

## 📌 Description

Move the CUTLASS submodule from `b46b16d0` (a 4.5.0 pre-release) to the
v4.9.0 tag `0383f97e`. Minimal compatibility updates follow CUTLASS
changes:

- `fmha_common.hpp`: `SM100_MMA_F8F6F4_SS` is a class template now, so
the TS conversion matches `MMA_Atom<SM100_MMA_F8F6F4_SS<...>>` directly.
- `nvfp4_svdquant_gemm_collective_sm120.h`:
`TileScheduler::can_implement` takes the hardware info.
- `build_utils.py`: recognize CUTLASS v4.9.0's multiline 3-argument
`EpiLoadPipeline` constructor in `apply_cutlass_patches()` so Windows
packaging treats it as already patched (with unit tests in
`tests/cpu/infra/test_cutlass_patches.py`).

`nvidia-cutlass-dsl` is a separate pin and is not changed.

## 🔍 Related Issues

#9445 (incidental fix from the upstream CUTLASS v4.9.0 bump; A/B
verified on GB300 below).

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
- [x] All tests are passing (`unittest`, etc.).

Correctness, same case list before and after the bump, 0 failures and
the same skip count on each GPU:

| GPU | Cases | Failed | Skipped |
| --- | ---: | ---: | ---: |
| GB200 | 16130 | 0 | 5043 |
| GB300 | 16130 | 0 | 4947 |
| VR200 | 16130 | 0 | 4913 |

VR200 after the bump: 11217 passed, 4913 skipped, in 31:08 (CUDA 13.4,
`flashinfer-ci-cu134-aarch64-20261124-98c130a.sqsh`,
`FLASHINFER_CUDA_ARCH_LIST=10.7a`, `CUTE_DSL_ARCH=sm_107a` — covers the
native `sm_107a` path with `cutlass_supports_sm107() == True`).

Compilation of the full module list passed for 9.0a, 10.0a, 10.3a,
11.0a, 12.0a, and 12.1a.

Performance on a GB300, CUPTI kernel time, four paired repetitions,
median microseconds. Ratio is bump / base. Every case is inside ±3%.

| Case | Base (us) | Bump (us) | Ratio |
| --- | ---: | ---: | ---: |
| gemm-fp8 128x4096x4096 | 11.472 | 11.568 | 1.008 |
| gemm-fp8 1024x4096x4096 | 21.744 | 21.752 | 1.000 |
| gemm-fp8 4096x4096x4096 | 65.217 | 64.705 | 0.992 |
| fmha B1 Q1024 KV1024 causal | 25.640 | 25.000 | 0.975 |
| fmha B8 Q512 KV2048 full | 118.177 | 118.657 | 1.004 |
| fmha B4 Q4096 KV4096 causal | 589.475 | 586.875 | 0.996 |
| moe fp16 8 tokens | 50.321 | 50.048 | 0.995 |
| moe fp16 256 tokens | 62.368 | 62.297 | 0.999 |
| moe fp16 2048 tokens | 119.713 | 120.136 | 1.004 |

Incidental #9445 check on GB300 (SM103, 2 shapes × 11 tactics ×
synced/eager/graph with delayed PDL SFA write): base (`b46b16d0`) hit
50/50 NaN on all 10 PDL tactics in eager and graph (26/66 passed, 40/66
failed); bump (`0383f97e`) passed 66/66 (0 mismatch, 0 NaN).

Not covered:

- SM110, SM120, and SM121 were only checked to compile.
- `tests/gemm/test_group_gemm_fp4.py` skipped every case.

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

Two SM90 headers still call `TileScheduler::can_implement` with one
argument, which CUTLASS 4.9 rejects:
`csrc/nv_internal/tensorrt_llm/cutlass_extensions/include/cutlass_extensions/gemm/kernel/sm90_gemm_allreduce_tma_warpspecialized.hpp`
and `sm90_gemm_allreduce_tma_warpspecialized_pingpong.hpp`. Nothing
includes them, so the build does not reach them. Left unchanged on
purpose.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved compatibility for low-precision attention workloads on
Blackwell GPUs.
* Corrected hardware capability checks for certain GEMM workloads on
SM120 GPUs, helping supported configurations pass validation.
* **Refinements**
* Improved build-time handling of supported SM103 epilogue
configurations, including variations in whitespace and line endings.
* Updated underlying GPU computation components, which may improve
compatibility with these workloads.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [45462ac](https://github.com/flashinfer-ai/flashinfer/commit/45462acc22e1ce71f9f6f910ba1d05de052311ce)

- **作者**: Brandon Zhang
- **时间**: 2026-12-08T00:58:55Z
- **提交信息**: mamba: specialized Mamba2 SSD chunk-scan prefill backend for SM120 (RTX PRO 6000) (#9574)

### What

Adds a specialized Mamba2 SSD chunk-scan prefill backend for SM120
through SSDCombined. The supported contract is chunk_size=128,
headdim=64, dstate=128, ngroups=8, nheads=64 or 128, BF16 input/output,
dt_softplus, no z, batch dimension 1. One call serves one sequence or
several packed sequences (`cu_seqlens`: int32 offsets read on the
device, boundaries need not be chunk-aligned, an empty sequence keeps
its state), with optional dense per-sequence `initial_states`
`[num_seqs, nheads, headdim, dstate]` and `return_final_states=True`,
which returns a tensor of the same shape. The state dtype is BF16 or
FP32. `x`/`dt`/`B`/`C` may be token-strided views whose values are
contiguous within a token (last-axis slices of one fused projection),
which the kernel reads in place; any other strided view is copied first.
`dt_bias` may be BF16 or FP32. Caller-owned `final_states`, state slots
and flags, `null_slot_id`, the `seq_idx`/`chunk_indices`/`chunk_offsets`
triple, `seq_chunk_cumsum`, checkpoints, batch > 1 and FP16 state are
not served: the call raises `NotImplementedError` with the reason. NH128
additionally requires at least 136 SMs. Sequence lengths and the
sequence count are runtime values, not an exact-shape allowlist.

Automatic dispatch selects this backend only for its supported SM120
contract. Explicit cute/cake selections and off-surface calls preserve
their existing behavior. FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1
disables specialization. Runtime dispatch/fallback counters and explicit
warmup remain available.

### Why

SSDCombined previously rejected this geometry on SM120. This provides a
FlashInfer-resident implementation with guarded public dispatch and
CUDA-graph support.

Intended caller: a serving prefill that already calls `SSDCombined` for
its Mamba2 layers, in the form vLLM's FlashInfer SSD path uses on
SM100/SM103: one packed token stream with batch dimension 1 and
`cu_seqlens`, dense per-sequence initial states (zero for new requests,
cached states for chunked prefill and prefix hits),
`return_final_states=True` with a BF16 or FP32 state cache, strided
`x`/`B`/`C` views and FP32 `A`/`dt_bias`. That call form is what the
contract above now serves on SM120 through `backend="auto"`; the earlier
contract (one sequence, zero initial state, no final state) could not
back a serving prefill. Turning it on in an engine is a caller-side
change (its architecture gate and backend name) outside this PR.
Prefills that need intermediate (checkpoint) states are not served and
keep the caller's own path.

### Accuracy

The kernel is the one from before the carried-state fix with two
numerical changes: the carried state, described here, and `dt =
softplus(dt + dt_bias)`, described in the last bullet below. The defect
was that the SSM state a later 64-row window reads through `C.state` was
published as a single BF16 image, so two state components that agree to
more than 8 bits cancelled to zero. The state is now published as two
BF16 planes, the rounded value and its rounding residual, and `C.state`
runs over both, into the same FP32 accumulator. The FP32 state
registers, the single launch per call and everything else are as before
the fix. The per-window certificate, the FP64 recovery kernels and the
per-call workspace of the previous head are removed.

Accuracy bar, as tested: (1) the carried state is never a single BF16
image where a later row reads it, and every carried-state test passes
bit for bit; (2) the backend is no less accurate than the reference
chunk scan
(`tests/mamba/triton_reference/ssd_combined.py::mamba_chunk_scan_combined`)
on the tested input classes: the 15 adversarial inputs of the test file
at both head counts, random-normal inputs, and inputs with serving-like
per-head constants. Inputs on which the reference itself misses the FP64
recurrence by most of the output peak are not required to match FP64;
their tests assert `error <= reference error * 1.05`, with the reference
run in the test (a recorded reference error is used where Triton is not
importable).

Peak-normalized error against the sequential FP64 recurrence (`max|out -
ref| / max|ref|`; "exact" = equal to the BF16-rounded FP64 result bit
for bit). Reference and this backend on SM120 silicon; the shipped
`SSDCombined` backends `cute` and `cake` of main on SM103 silicon, same
inputs:

| Input (all at both head counts) | reference | shipped `cute` | shipped
`cake` | this backend, nheads 64 | this backend, nheads 128 | test |
|---|---|---|---|---|---|---|
| carried state, read at row 64, amplitude 1 | exact | exact | 0.0031 |
exact | exact | hard |
| carried state, row 64, amplitude 1024 | exact | exact | 0.0031 | exact
| exact | hard |
| carried state, row 192, amplitude 1 | exact | exact | 0.0031 | exact |
exact | hard |
| carried state, row 192, amplitude 1024 | exact | exact | 0.0031 |
exact | exact | hard |
| two steps of 2^127 with a 2^-126 decay rate | exact | 0.0048 | exact |
exact | exact | hard |
| dt step of 2^30, T=3 | 0.75 | 0.75 | 1 | exact | exact | hard |
| dt step of 2^30 at token 0, T=129 | 1 | 1 | 1 | exact | exact | hard |
| dt step of 2^30 at token 64, T=129 | 1 | 1 | 1 | exact | exact | hard
|
| score cancellation, T=2 | 1.9 | 1 | 1 | 1.9 | exact | hard at nheads
128, relative at 64 |
| weighted score cancellation, row 15 | 7 | 7 | 1 | 7 | exact | hard at
nheads 128, relative at 64 |
| weighted score cancellation, row 29 | 7 | 7 | 1 | 7 | exact | hard at
nheads 128, relative at 64 |
| weighted score cancellation, row 56 | 7 | 7 | 1 | 7 | exact | hard at
nheads 128, relative at 64 |
| weights 256 and 256.5 with opposite B | 1 | 1 | 1 | 1 | 1 | relative |
| C.B = 1 + 2^-30 - 1 | 1 | 1 | 1 | 1 | 1 | relative |
| B*C underflows fp32, x = 2^100 | 1 | 1 | 1 | 1 | 1 | relative |

- The reference, `cute` and `cake` each miss 10 of the 15 inputs. This
backend's error is at most the reference's on all 15 at both head
counts: equal on the inputs both resolve or both miss, smaller on the
rest.
- Relaxed tests ("relative"): the three `precision_before_staging`
inputs, on which the reference, `cute`, `cake` and this backend all
return 0, and the four score-cancellation inputs at nheads 64 (new
tests; the reference misses them by 1.9 and 7.0 times the peak, this
backend by the same amounts). Everything else keeps its absolute
assertion, including the large-step and nheads-128 score inputs that the
reference and the shipped backends miss.
- The reference reads a BF16 state image at every 128-token chunk
boundary. With the carried-state reproducer moved to rows 128 or 256 the
reference, `cute` and `cake` return 0; this backend returns the expected
value bit for bit (new test).
- Random-normal and serving-like inputs: the reference and this backend
both sit at BF16 output rounding, 0.2 % to 0.5 % of the output peak.
- `dt = softplus(dt + dt_bias)`. Until this push both kernels used
`exp(z)` for `z < -5`, which is high by about a third of a percent near
-5, the size of a BF16 rounding step. On the second review's row (one
token, `dt = 0`, FP32 `dt_bias = -5.018631458282471`, `x = 1`, `B = C =
e0`, `D = -216/32768`; exact output 8.8e-10) the reference returns 0 and
this backend returned 3.05e-5 at nheads 64 and 2.17e-5 at nheads 128.
The nheads-64 kernel now forms dt exactly as the reference does
(`log(exp(z) + 1)` in FP32 with the same fast exponential and
full-precision log, `z` itself above 20) and returns 0 on that row. Over
46.9 million softplus arguments (z from -120 to 4000, both `dt_bias`
dtypes, with dense windows around -5, 8, 20 and -16.64) its BF16 image
of dt equals the reference's bit for bit; 27 % differed before. The
nheads-128 kernel carries a rounding residual, so it uses
`log1p(exp(z))`, which keeps the low bits that the reference's `exp(z) +
1` drops. It returns 4.7e-10 on the review's row (error 4.1e-10; the
reference's is 8.8e-10), and over 93.7 million arguments its image is
never further from the FP64 softplus than the reference's by more than
0.002 of a BF16 step.

A call is one kernel launch and allocates no workspace: only its
outputs, and a contiguous copy of an input passed as a view the kernel
cannot read in place. `docs/development/backend_notes.md` lists what a
call and a captured graph allocate. A failed first submission remains
retryable; successful submission binds the module to its device.
Capability/SM-count caches are keyed by explicit device index; capture
state is checked on each call, per entry (plain, sequence/state, and
sequence/state on strided views).

### Performance

Measured on SM120 silicon (RTX PRO 6000 Blackwell Server Edition, CUDA
13.3) at the validated commit, against the Triton reference chunk scan
in the same process and against the commit before the carried-state fix.
Same BF16 inputs and a preallocated output for every arm; arms
interleaved, five rounds, medians; each arm instantiated twice. Lenses:
CUDA-graph replay with a cold L2 cache (the repository's
`bench_gpu_time` method: ten calls in one graph, each on its own copy of
every tensor), graph replay single and 16 back to back, eager call to
completion, and device time of back-to-back eager calls.

One sequence, no states (the form of the first review). Graph replay,
cold L2, microseconds per call:

| nheads | T | reference us | this backend us | before the fix us |
reference / this | reference / before |
|---|---|---|---|---|---|---|
| 64 | 128 | 14.9 | 6.1 | 5.5 | **2.43x** | 2.72x |
| 64 | 256 | 20.2 | 10.8 | 9.6 | **1.87x** | 2.11x |
| 64 | 512 | 27.9 | 18.0 | 15.3 | **1.55x** | 1.82x |
| 64 | 1024 | 49.4 | 32.7 | 27.3 | **1.51x** | 1.81x |
| 64 | 2048 | 92.8 | 55.9 | 45.2 | **1.66x** | 2.05x |
| 64 | 4096 | 206.4 | 106.5 | 85.0 | **1.94x** | 2.43x |
| 64 | 8192 | 489.4 | 207.3 | 163.9 | **2.36x** | 2.99x |
| 64 | 16384 | 1045.4 | 407.5 | 318.2 | **2.57x** | 3.29x |
| 64 | 32768 | 2146.1 | 809.0 | 630.6 | **2.65x** | 3.40x |
| 128 | 128 | 19.3 | 12.0 | 11.5 | **1.60x** | 1.67x |
| 128 | 256 | 25.6 | 19.6 | 17.6 | **1.30x** | 1.45x |
| 128 | 512 | 45.1 | 35.6 | 31.9 | **1.27x** | 1.41x |
| 128 | 1024 | 85.7 | 63.8 | 55.5 | **1.34x** | 1.55x |
| 128 | 2048 | 190.9 | 120.8 | 103.0 | **1.58x** | 1.85x |
| 128 | 4096 | 463.2 | 233.5 | 197.0 | **1.98x** | 2.35x |
| 128 | 8192 | 989.8 | 457.7 | 383.8 | **2.16x** | 2.58x |
| 128 | 16384 | 1982.9 | 906.6 | 757.7 | **2.19x** | 2.62x |
| 128 | 32768 | 4002.6 | 1825.6 | 1523.8 | **2.19x** | 2.63x |

All five lenses, same form. The nine captured shapes are T = 120 to
16384 at nheads 64 and 4416 to 15645 at nheads 128, weighted by their
dispatch counts (sum 117879):

| Lens | smallest reference / this, nheads 64 | smallest, nheads 128 |
nine captured shapes, weighted geomean, serve-calibrated inputs | same,
random inputs |
|---|---|---|---|---|
| graph replay, cold L2 | 1.51x (nheads 64, T=1024) | 1.27x (nheads 128,
T=512) | 2.14x | 2.14x |
| graph replay, single | 1.36x (nheads 64, T=2048) | 1.15x (nheads 128,
T=1024) | 2.05x | 2.04x |
| graph replay, back to back | 1.36x (nheads 64, T=2048) | 1.16x (nheads
128, T=1024) | 2.09x | 2.08x |
| eager call, completed | 2.38x (nheads 64, T=8192) | 2.11x (nheads 128,
T=4096) | 2.40x | 2.39x |
| device time, eager back to back | 2.35x (nheads 64, T=8192) | 1.96x
(nheads 128, T=4096) | 2.31x | 2.33x |

The call forms a serving prefill uses (FP32 state; the reference takes
initial states with its `seq_idx`/`chunk_indices`/`chunk_offsets`
tables). "Projection views" passes `x`/`B`/`C` as last-axis slices of
one `[1, T, d_inner + 2*ngroups*dstate]` activation and `dt` as the tail
slice of the `[1, T, 2*d_inner + 2*ngroups*dstate + nheads]` input
projection, with an FP32 `dt_bias`; the other rows use separate
contiguous tensors and a BF16 `dt_bias`. The views rows cover T = 128 to
8192 and the nine shapes:

| Call form | smallest reference / this, graph replay cold L2 |
smallest, graph replay single | nine shapes weighted, cold L2 | nine
shapes weighted, single |
|---|---|---|---|---|
| final states out | 1.35x (nheads 128, T=256) | 1.28x (nheads 128,
T=256) | 2.55x | 2.48x |
| initial states in | 2.59x (nheads 128, T=256) | 2.15x (nheads 128,
T=128) | 4.09x | 3.99x |
| initial states in, final states out | 2.38x (nheads 128, T=256) |
2.03x (nheads 128, T=128) | 3.76x | 3.66x |
| 4 packed sequences, initial states in, final states out | 1.98x
(nheads 128, T=128) | 1.88x (nheads 64, T=120) | 3.61x | 3.56x |
| contiguous, FP32 `dt_bias`: one sequence, no states | 1.24x (nheads
128, T=512) | 1.17x (nheads 128, T=1024) | 1.99x | 1.94x |
| projection views, FP32 `dt_bias`: one sequence, no states | 1.15x
(nheads 128, T=512) | 1.06x (nheads 128, T=1024) | 1.95x | 1.89x |
| contiguous, FP32 `dt_bias`: 4 packed sequences, initial states in,
final states out | 1.99x (nheads 128, T=128) | 1.87x (nheads 64, T=128)
| 3.61x | 3.57x |
| projection views, FP32 `dt_bias`: 4 packed sequences, initial states
in, final states out | 1.92x (nheads 128, T=128) | 1.85x (nheads 64,
T=128) | 3.53x | 3.48x |

- This backend is faster than the reference in every measured cell: 1320
cells, both head counts, five lenses. That is 900 cells for the five
call forms on contiguous tensors with a BF16 `dt_bias` (T = 128 to 32768
and the nine shapes) and 420 for the two forms with an FP32 `dt_bias`,
on contiguous tensors and on projection views (T = 128 to 8192 and the
nine shapes). The plain form was run three times and the FP32-`dt_bias`
forms twice; the tables show the lowest value of the runs, except the
first table, which is one run. The smallest margin in any run is 1.06x
(projection views, one sequence without states, nheads 128, T=1024); the
smallest per group: plain form 1.15x (nheads 128, T=1024), contiguous
tensors with an FP32 `dt_bias` 1.17x (nheads 128, T=1024), projection
views 1.06x (nheads 128, T=1024).
- The reference's time differs from run to run by up to 11 % under graph
replay at mid lengths (T = 256 to 4176); this backend's by up to 7 %
(one-chunk calls aside, see below). At nheads 128, T=1024 (the smallest
plain margin) the three runs read 1.15x to 1.28x for graph replay single
and back to back.
- Projection views. At the previous push the wrapper copied every view,
and one sequence without states was level with or behind the reference
under graph replay at short lengths (nheads 64 at T = 120, 128, 512,
1024, 2048, 2519; nheads 128 at T = 128, 256, 512, 1024): 0.80x to
1.00x, measured in the same jobs. The kernel now reads the views in
place and the same cells are 1.06x to 2.00x. With states and packed
sequences the copies already left it ahead (smallest 1.56x), and it is
now 1.85x at the smallest. The kernels that serve contiguous tensors are
instruction for instruction the ones from before the strided variants
were added.
- Against the kernel before the carried-state fix it is 1.07x to 1.29x
slower under graph replay at nheads 64 and 1.07x to 1.20x at nheads 128
(T = 256 and up): the second state plane doubles the `C.state` products,
and the reference's softplus adds a full-precision log per token and
head (0.7 % to 1.3 % of the call at nheads 64, at most 0.3 % at nheads
128). The first review's two cells, cold L2, T=8192: nheads 64 207 us
(before the fix 164, reference 489); nheads 128 458 us (before 384,
reference 990).
- Each arm was instantiated twice in every job. Apart from the cells of
the next bullet, the two instances agree within 4 % in all but 10 of
4191 cells; the largest difference is 7.8 % (this backend's arm,
contiguous tensors with an FP32 `dt_bias`, nheads 64, T=120, graph
replay single).
- One-chunk calls at nheads 64 (T = 120 and 128) have two timing levels
under back-to-back graph replay: an instance reads between 6.7 and 8.6
us (reference 15.1 us or more).
- Programmatic dependent launch was measured on the nheads-64 kernel at
an earlier commit and gave no gain (equal back to back, 1 % to 7 %
slower with a cold L2), so it is not used; the nheads-128 kernel is a
cooperative launch and cannot use it.
- `backend="auto"` admits the whole contract above on SM120: no measured
cell is slower than the reference in any lens, and main has no other SSD
backend on this architecture.
- `benchmarks/bench_specialized_mamba2_ssd_prefill_sm120.py` reproduces
the cold-L2 graph-replay comparison for the plain, state and packed
forms and, as `views`, for the packed form on projection views with an
FP32 `dt_bias`.

### Scope and validation

CUDA >=13.3 is required for the SM120 compilation path. The module is
built with fast math, as before the carried-state fix. The validation
summary below lists what was run at the validated commit.

AI-assisted implementation and review used Claude Code, Codex, and
NVIDIA-hosted GPT-6.2 Astra.

## CI

- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: Targeted SSD/Mamba tests cover the affected dispatch and
implementation.

Suggested CI test targets: tests/mamba/test_cake_ssd_combined.py
tests/mamba/test_cake_ssd_combined_capture.py
tests/mamba/test_chunk_scan_combined.py
tests/mamba/test_specialized_ssd_prefill_sm120.py

<!-- codex-consolidated-validation -->
## Follow-up validation

Addresses the review of 2026-12-03 (speed against the Triton reference
chunk scan, a contract that covers a serving prefill, the kill-switch
row of `docs/development/environment_variables.md`, a
backend-vs-reference benchmark script) and the review of 2026-12-04: `dt
= softplus(dt + dt_bias)` now gives the reference's BF16 image at nheads
64 and a value no less accurate than the reference's at nheads 128, with
the skip-cancellation row and a softplus scan as tests; the SSD section
of `docs/development/backend_notes.md` describes the current precision
and allocation in place of the removed recovery design; projection views
are read in place, and the benchmark script measures them.

Validation at the validated commit:
- SM120 silicon (RTX PRO 6000 Blackwell Server Edition, CUDA 13.3,
PyTorch 2.13, TVM-FFI 0.1.16, Triton 3.7):
`tests/mamba/test_specialized_ssd_prefill_sm120.py` 176 passed with two
GPUs visible (the four two-device tests included; 172 passed + 4 skipped
with one GPU). In the same job `test_cake_ssd_combined.py` 471 passed,
`test_cake_ssd_combined_capture.py` 78 passed,
`test_cake_ssd_combined_state_slots.py` 12 passed, with their
SM100/SM103/SM107-only cases skipped; `test_chunk_scan_combined.py` is
skipped entirely off datacenter Blackwell.
- Tests new in this push: the second review's skip-cancellation row at
both head counts (error no larger than the reference's); the BF16 image
of dt over the softplus argument range for both `dt_bias` dtypes (nheads
64: bit for bit the reference's image; nheads 128: no further from FP64
than the reference's); projection views with and without states, one and
several sequences, bit for bit against the same call on contiguous
copies and with no input copied; the large-step path on views; capture
and replay of the entry that reads views; a view the kernel cannot read
in place is copied and gives the same bits.
- Tests from the previous push: packed sequences with and without
initial states in both state dtypes, against the FP64 recurrence and bit
for bit against one call per sequence; a prefill continued from a
returned state; initial and final states against the reference chunk
scan; element-strided views and FP32 `dt_bias`; CUDA-graph replay with
offsets and states changed between replays; the carried-state case at
128-token chunk boundaries; ordinary inputs against the reference;
refusals of the call forms not served; a call allocates nothing beyond
its outputs.
- Shipped-backend accuracy: `SSDCombined(backend="cute")` and
`backend="cake"` of main on SM103 silicon, same container and toolkit,
on the same inputs as the accuracy table.
- CPU-only comparison against the base main commit over `tests/infra`,
`tests/cpu` and the packaging/API tests: 13,355 tests, identical outcome
on every test.
- `ruff`, `clang-format`, `nvcc` `sm_120a` compile and the repository's
pre-commit hooks pass on the changed files.

Validated commit: 74ba5df586346e5e590ea14b0b399aa5ae5ce7be.
Implementation and review used Claude Code.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [1517811](https://github.com/flashinfer-ai/flashinfer/commit/1517811eb192645825e8215a59c9f8055d851037)

- **作者**: feih-nv
- **时间**: 2026-12-08T00:55:44Z
- **提交信息**: perf(moe): add cooperative block kernel for small-batch large-expert trtllm-gen routing (#10414)

<!-- .github/pull_request_template.md -->

## 📌 Description

Ports `routingIndicesCoopBlockKernel` from TensorRT-LLM [PR
#17190](https://github.com/NVIDIA/TensorRT-LLM/pull/17190) (commit
[`1dfb7b134562`](https://github.com/NVIDIA/TensorRT-LLM/commit/1dfb7b134562934783c0e63dc6cb4a0ac462dc87))
to FlashInfer's `routingCustom` backend, with FlashInfer-specific
adaptations and a B200-calibrated zero-regression dispatch policy.

### Problem
For small decode batches (`T <= 4`) on large-expert tiers (`512 <=
MaxNumExperts <= 1024`), `routingIndicesBlockKernel` runs one warp per
token over `MaxNumExperts / 32` register candidates while
`__launch_bounds__(1024)` caps register count at 64/thread, causing
heavy local-memory spills (e.g., `16.75–18.69 us` at `E=1024`,
`9.06–10.99 us` at `E=896` on B200).

### Changes
- **`include/flashinfer/trtllm/fused_moe/RoutingCustomPolicy.cuh`**:
- Added `IsElementwise` trait to `NoOpPreprocess`, `SigmoidPreprocess`,
`SigmoidBiasPreprocess`, `LogitBiasPreprocess` (`true`) and
`SoftmaxPreprocess` (`false`).
  - Added `CoopBlockKernelMaxNumExperts = 1024`.
-
**`csrc/fused_moe/trtllm_backend/trtllm_fused_moe_routing_custom.cuh`**:
- Added `routingIndicesCoopBlockKernel` and `launchCoopBlockKernel` in
`FLASHINFER_ROUTING_CUSTOM_BLOCK_GROUP`, compiled only for elementwise
policies on `[512, 1024]` expert tiers.
  - Preserved FlashInfer-specific contracts:
- Uses `PostprocessSupportsLaneOwnedTopK` / `PostprocessNeedsRawScores`
(`applyForLaneWithScores` / `applyWithScores`) so
`ScaledSumNormalizePostprocess` and `LogitBiasScaledSumPostprocess`
recompute unbiased `sigmoid(raw)` (`sigmoid_accurate` / `sigmoid_exp`)
from raw logits without bias cancellation.
- Writes `mPtrRoutingReplayOut`, calls `initRoutingTilePadding` on
active CTA tiles (CUDA-graph padding contract), triggers
`cudaTriggerProgrammaticLaunchCompletion()` immediately after
`cudaGridDependencySynchronize()` (matching `routingIndicesBlockKernel`
/ #6546 so downstream PDL BMM1 cubins overlap their prologue with
routing), respects `localExpertExtent = mNumLocalExperts <<
mLocalExpertsStrideLog2`, avoids loading uninitialized `smemOffset` for
non-local experts, and invalidates extracted winners with sentinel `0`
(safe even for `-INFINITY` logits).
- Added `coopBeatsBlock` dispatch heuristic calibrated via B200 CUPTI
measurements (avoiding regressions on `E < 512` and higher-`T` cases
where `routingIndicesBlockKernel` or `useSplitStaticBoundary` is faster)
and `FLASHINFER_ROUTING_COOP_BLOCK_KERNEL` (`0`/`1`/`auto`) runtime
switch scoped to eligible raw-score calls for A/B testing.
- **`docs/development/environment_variables.md`**:
  - Documented `FLASHINFER_ROUTING_COOP_BLOCK_KERNEL`.
- **`tests/moe/test_trtllm_gen_routing.py`**:
- Added `test_coop_block_bit_exact` verifying bit-for-bit equivalence
against default non-cooperative routing across `Renormalize`,
`DeepSeekV3 (n_group=1)`, `MiniMax2`, `LogitBiasSigmoidRenorm`, and
`LogitBiasSigmoid` (`E in {512, 576, 896, 1024}`, `K in {8, 16, 22,
32}`, `T in {1..4}`, `fp32`/`bf16`, EP sharding, and poisoned
active-tile padding), plus forced cooperative CUDA-graph replay coverage
in `test_routing_tile_padding`.

### Performance (NVIDIA B200, SM 10.0, CUPTI median over 100 iters, 15
warmup)

Standalone `trtllm_gen_routing` GPU kernel time (microseconds) comparing
`FLASHINFER_ROUTING_COOP_BLOCK_KERNEL=0` (Before) vs default `auto`
(After):

| Routing / Shape | `T` | Before (`us`) | After (`us`) | Speedup |
Dispatched Kernel |
| --- | ---: | ---: | ---: | ---: | --- |
| `DeepSeekV3 (n_group=1)`, `E=1024, K=22, bf16` | 1 | 16.75 | 8.00 |
**2.09x (+109.4%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=1024, K=22, bf16` | 2 | 16.86 | 10.43 |
**1.62x (+61.7%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=1024, K=22, bf16` | 3 | 17.10 | 12.85 |
**1.33x (+33.1%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=1024, K=22, bf16` | 4 | 17.15 | 15.01 |
**1.14x (+14.3%)** | `CoopBlock` |
| `MiniMax2`, `E=1024, K=32, bf16` | 1 | 18.69 | 9.63 | **1.94x
(+94.0%)** | `CoopBlock` |
| `MiniMax2`, `E=1024, K=32, bf16` | 2 | 18.54 | 12.96 | **1.43x
(+43.1%)** | `CoopBlock` |
| `MiniMax2`, `E=1024, K=32, bf16` | 3 | 18.99 | 16.14 | **1.18x
(+17.6%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=1024, K=22, fp32` | 1 | 14.02 | 7.95 |
**1.76x (+76.3%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=1024, K=22, fp32` | 2 | 14.10 | 10.37 |
**1.36x (+36.0%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=1024, K=22, fp32` | 3 | 14.29 | 12.75 |
**1.12x (+12.0%)** | `CoopBlock` |
| `MiniMax2`, `E=1024, K=32, fp32` | 1 | 15.90 | 9.58 | **1.66x
(+65.9%)** | `CoopBlock` |
| `MiniMax2`, `E=1024, K=32, fp32` | 2 | 16.08 | 12.93 | **1.24x
(+24.4%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=896, K=16, bf16` | 1 | 10.99 | 6.64 |
**1.66x (+65.5%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=896, K=16, bf16` | 2 | 11.44 | 8.38 |
**1.36x (+36.5%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=896, K=16, bf16` | 3 | 11.25 | 10.13 |
**1.11x (+11.1%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=896, K=16, fp32` | 1 | 9.06 | 6.61 |
**1.37x (+37.0%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=896, K=16, fp32` | 2 | 9.10 | 8.32 |
**1.09x (+9.4%)** | `CoopBlock` |
| `Renormalize`, `E=1024, K=32, fp32` | 1 | 13.94 | 9.50 | **1.47x
(+46.6%)** | `CoopBlock` |
| `Renormalize`, `E=1024, K=32, fp32` | 2 | 14.22 | 12.66 | **1.12x
(+12.4%)** | `CoopBlock` |
| `Renormalize`, `E=896, K=16, fp32` | 1 | 8.37 | 6.37 | **1.31x
(+31.4%)** | `CoopBlock` |
| `Renormalize`, `E=896, K=16, fp32` | 2 | 8.56 | 8.10 | **1.06x
(+5.7%)** | `CoopBlock` |
| `Renormalize`, `E=896, K=16, bf16` | 1 | 6.22 | 5.46 | **1.14x
(+14.1%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=512, K=8, fp32` | 1 | 6.11 | 4.86 |
**1.26x (+25.7%)** | `CoopBlock` |
| `DeepSeekV3 (n_group=1)`, `E=512, K=22, bf16` | 1 | 8.05 | 6.66 |
**1.21x (+20.9%)** | `CoopBlock` |
| `Renormalize`, `E=768, K=16, fp32` | 1 | 7.26 | 6.02 | **1.21x
(+20.7%)** | `CoopBlock` |
| `Renormalize`, `E=576, K=8, fp32` | 1 | 5.50 | 4.75 | **1.16x
(+15.8%)** | `CoopBlock` |

Cases outside `coopBeatsBlock` (including `E < 512`, `T=4` on `E=896
K=16` which stays on `useSplitStaticBoundary`, and `MiniMax2 E=1024 K=32
bf16 T=4`) stay on their existing kernels (`1.00x`, zero regressions).

## 🔍 Related Issues

- Upstream TensorRT-LLM PR:
https://github.com/NVIDIA/TensorRT-LLM/pull/17190
(`1dfb7b134562934783c0e63dc6cb4a0ac462dc87`)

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
      Reason:

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_trtllm_gen_routing.py
tests/moe/test_trtllm_gen_routing_small_batch.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 / SM120 / SM121
- CUDA Toolkit: 12.8+
- Environment variables: none (`FLASHINFER_ROUTING_COOP_BLOCK_KERNEL` is
toggled inside `test_coop_block_bit_exact` via `monkeypatch`)
- Optional packages that must be installed for the tests to run rather
than skip: none

## 🔬 Experimental Track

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

- Local B200 verification: `pytest tests/moe/test_trtllm_gen_routing.py
tests/moe/test_trtllm_gen_routing_small_batch.py` passed (`1443 passed,
24 skipped`; `72 passed` on `test_coop_block or
test_routing_tile_padding`), and end-to-end `trtllm_fp4_block_scale_moe`
(`enable_pdl=True/False`) verified bitwise identical outputs across
`DeepSeekV3` (`E=512/896/1024`) and `LogitBiasSigmoidRenorm` (`E=1024`)
at `T=1..4` (e.g., `87.26 -> 85.01 us`, `1.027x` whole-MoE on
`DeepSeekV3 E=512 K=22 T=1` with `enable_pdl=True`).
- Unlike upstream TRT-LLM (which enables `CoopBlock` for all `T <= 4`
and `E <= 1024`), FlashInfer's `routingIndicesBlockKernel` already uses
`redux.sync` with tight per-tier instantiations and
`useSplitStaticBoundary` at `T=4`. Scoping `coopBeatsBlock` to the
`[512, 1024]` high-expert tiers keeps compile time low and avoids
regressions on small-`E` / higher-`T` decode shapes.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added cooperative routing for eligible raw-score workloads with 1–4
tokens, 512–1,024 dispatched experts, and elementwise score
preprocessing.
* Eligible workloads can select cooperative routing automatically, or it
can be forced on or off.
* **Documentation**
  * Documented the routing option and its configuration values.
* **Tests**
* Added consistency checks across routing methods, data types, shard
configurations, and supported token counts, including initialization of
unused routing slots.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [0598cc9](https://github.com/flashinfer-ai/flashinfer/commit/0598cc9d3d3431b7bbe7a6870b08289e5f38b815)

- **作者**: feih-nv
- **时间**: 2026-12-08T00:55:12Z
- **提交信息**: fix(moe): skip known-hanging trtllm-gen BMM configs and unsupported C multicast (#10369)

<!-- .github/pull_request_template.md -->

## 📌 Description

Mirror TensorRT-LLM's `skipQuirks()` and `mUseCMultiCast` config filter
in `TrtllmGenBatchedGemmRunner` (`csrc/trtllm_batched_gemm_runner.cu`):

- Skip BatchM 2CTA m256 configs (`mTileM == 128 && mClusterDimX == 2 &&
mClusterDimY == 1 && mClusterDimZ == 1 && !mTransposeMmaOutput`) that
hang randomly.
- Skip `TileScheduler::Static` + `mUseTmaOobOpt` + `mTileN == 64`
configs that hang on Blackwell MoE cubins.
- In the pinned `batched_gemm-389ee97-4d954ad` manifest (9,098 configs),
132 configs match this quirk across `sm100f` (60), `sm103a` (12), and
`sm107a` (60) covering NVFP4, DeepSeek FP8, MXFP4xBF16, MXFP4xMXFP8, and
MXInt4xBF16.
- Every affected runner config group (51/51) retains safe `Persistent`
alternatives (0 orphaned groups).
- Because `getValidConfigIndices()` ranks `Static` ahead of `Persistent`
whenever `numCtas <= multiProcessorCount`, these known-hanging kernels
were previously exposed to both default config selection and autotuning.
- Reject cubins with `mUseCMultiCast` enabled since the host runner does
not wire multicast completion barrier pointers.
- Add regression test `test_skip_quirks_keeps_tile64_tactics_available`
in `tests/moe/test_trtllm_gen_moe_autotune_tactics.py` verifying that
tile-64 tactics remain non-empty for every affected SM100 MoE dtype
family.

## 🔍 Related Issues

Mirrors `skipQuirks()` and `!options.mUseCMultiCast` in upstream
TensorRT-LLM `KernelRunner.cpp` from NVIDIA/TensorRT-LLM#12440 (commit
[`467011e641f7`](https://github.com/NVIDIA/TensorRT-LLM/commit/467011e641f75b2d4e4c492bb452d4be9c87a85f)).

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
      Reason:

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/moe/test_trtllm_gen_moe_autotune_tactics.py
tests/moe/test_trtllm_gen_fused_moe.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103
- CUDA Toolkit: 12.8+
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## 🔬 Experimental Track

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

```experimental-tests
```

## Reviewer Notes

Verified locally on B200 (SM100):
- Valid tile-64 tactic counts (`top_k=4, H=4096, I=2048, E=16, T=512`)
before -> after `skipQuirks`:
  - `NvFP4xNvFP4`: `96 -> 64` (total `592 -> 560`)
  - `MxFP4xBf16`: `64 -> 16` (total `192 -> 144`)
  - `DeepSeekFp8`: `16 -> 4` (total `48 -> 36`)
  - `MxInt4xBf16`: `64 -> 16` (total `144 -> 96`)
  - `MxFP4xMxFP8`: `16 -> 16` (total `642 -> 642`)
- `pytest -v tests/moe/test_trtllm_gen_moe_autotune_tactics.py -k
"test_skip_quirks_keeps_tile64_tactics_available or
test_expert_parallel_adds_at_most_one_smaller_tile or
test_autotuner_queries_global_expert_count"` — **12 passed**.
- `pytest -v tests/moe/test_trtllm_gen_moe_autotune_tactics.py -k
"test_trtllm_fp8_routed_moe_all_tactics_correctness and DeepSeekFp8 and
16"` — **1 passed**.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved batched GEMM configuration filtering to avoid incompatible
kernel configurations.
* **Tests**
* Added coverage to verify that tile-N 64 MoE tactics remain available
across supported data types on applicable hardware.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [27a63e0](https://github.com/flashinfer-ai/flashinfer/commit/27a63e0bde6074b576c727fc51bfef7a61e1d0fc)

- **作者**: feih-nv
- **时间**: 2026-12-08T00:55:00Z
- **提交信息**: fix(moe): check pointer alignment before vectorized trtllm-gen MoE finalize (#10368)

<!-- .github/pull_request_template.md -->

## 📌 Description

Vectorized finalize kernels in `moe::dev::finalize::run`
(`finalizeKernelSmallBatchOrdered`, `finalizeKernelSmallBatch`,
`finalizeKernelWarpPerToken`, `finalizeKernelMultiExpertTokens`, and
`finalizeKernelVecLoad`) issue 128-bit (`float4` / `VecElem`) loads and
stores, and `finalizeKernelVecLoad` additionally reads
`expandedIdxToPermutedIdx` and `expertWeightsPtr` in packed
`TopKUnrollFactor`-element vectors. Previously, `finalize::run` only
checked row-width divisibility (`hiddenDim % finalizeElemsPerVector == 0
&& hiddenDimPadded % finalizeElemsPerVector == 0`) without checking
pointer alignment, causing `cudaErrorMisalignedAddress` faults on all
five vectorized finalize paths when callers passed contiguous
non-16-byte-aligned views.

Changes:
- Hoist `isAlignedTo` / `isAligned16` from `namespace activation` to
`namespace moe::dev` in
`csrc/fused_moe/trtllm_backend/trtllm_fused_moe_dev_kernel.cu` so both
`activation` and `finalize` share the same helper.
- Guard vectorized finalize dispatch on 16-byte alignment of `inPtr`,
`outPtr`, and optional `inPtr2` (falling back to the scalar
`finalizeKernel` when misaligned), and guard `finalizeKernelVecLoad` on
packed alignment of `expandedIdxToPermutedIdx` and `expertWeightsPtr`.
- Add `isAligned16(data.inPtr) && isAligned16(data.outPtr)` to the
`mSingleExpertTokensDone` host-side `FLASHINFER_CHECK` (which has no
scalar fallback) so misaligned pointers fail cleanly on host instead of
faulting asynchronously on device.
- Add regression tests in
`tests/prims_ts/test_moe_finalize_two_input.py` covering all five
vectorized finalize paths.

## 🔍 Related Issues

Mirrors the pointer alignment guard in upstream TensorRT-LLM
`DevKernel.cu` from NVIDIA/TensorRT-LLM#18714 (commit
[`3933f6217025`](https://github.com/NVIDIA/TensorRT-LLM/commit/3933f6217025e008da713664536e4046e35b873e)).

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
      Reason:

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/prims_ts/test_moe_finalize_two_input.py
tests/moe/test_trtllm_gen_fused_moe.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100
- CUDA Toolkit: 12.8+
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cutlass-dsl (for
`tests/prims_ts/test_moe_finalize_two_input.py`)

## 🔬 Experimental Track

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

```experimental-tests
```

## Reviewer Notes

Verified locally on B200 (SM100):
- Before fix: all 5 vectorized finalize paths (`small-batch-ordered`,
`small-batch-split`, `warp-per-token`, `vec-load`,
`multi-expert-tokens`) faulted with `cudaErrorMisalignedAddress` on
contiguous non-16-byte-aligned views.
- After fix: `pytest -v tests/prims_ts/test_moe_finalize_two_input.py` —
**291 passed** (including 11 new misaligned-pointer regression cases).

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved MoE finalize handling for buffers that are not aligned for
vectorized processing. The operation now uses a compatible processing
path when possible, helping preserve correct results across supported
execution modes.
* Multi-expert finalize calls now report an error when input or output
buffers do not meet the required alignment.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [dae368f](https://github.com/flashinfer-ai/flashinfer/commit/dae368f589a9b05030528d2dbf1e90412bd1dc0b)

- **作者**: Adrian
- **时间**: 2026-12-08T00:44:55Z
- **提交信息**: test: isolate KDA AOT portfolio assertions (#10490)

<!-- .github/pull_request_template.md -->

## 📌 Description

The KDA AOT portfolio test fails for SM103 capabilities after standalone
GEMM providers were added to `gen_all_modules`, because it assumes the
complete module list contains only its mocked providers.

Compare only the FlashKDA/Cake KDA portfolio names, retaining the exact
generator-call and target assertions. Independent AOT providers can
register their modules without breaking this test.

## 🔍 Related Issues

Related to #9258, which added standalone GEMM AOT registration.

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

Changed-file hooks passed; the full-repository hook run was not
performed.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.). Full-suite validation
was not performed.

- `FLASHINFER_CUDA_ARCH_LIST=10.0a
FLASHINFER_WORKSPACE_BASE=/tmp/flashinfer-kda-test python -m pytest -q
tests/jit/test_flash_kda_packed_t1_jit.py`: **22 passed**.
- Reproduced the original SM103 portfolio assertion failure before the
change.
- Changed-file pre-commit hooks, including guardword checks, passed.
- Validation generates metadata/source only; GPU execution was not
performed.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: targeted validation is sufficient for this test-only change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/jit/test_flash_kda_packed_t1_jit.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: None; capability detection and KDA generators are
mocked.
- CUDA Toolkit: Metadata/source generation only; kernels are not
compiled or executed.
- Environment variables: Without a visible GPU, set
`FLASHINFER_CUDA_ARCH_LIST=10.0a`; use a writable
`FLASHINFER_WORKSPACE_BASE`.
- Optional packages that must be installed for the tests to run rather
than skip:
Normal FlashInfer test/build dependencies; no optional GPU execution
package is required.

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

Prepared with AI assistance. Validation limitations are listed above.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Updated automated checks to verify the Flash KDA and Cake KDA module
names. The checks no longer validate the full module list or its
provider ordering, and now account for additional providers activated by
test capabilities. This narrows the assertions to the two relevant
module names.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [b145406](https://github.com/flashinfer-ai/flashinfer/commit/b145406a354b747e3cd12bd694cd992e64022dc4)

- **作者**: Szymon Ożóg
- **时间**: 2026-12-08T00:40:09Z
- **提交信息**: fix(moe) Fix ceil function in ColonelsMoE (#10485)

<!-- .github/pull_request_template.md -->

## 📌 Description

Fixes rouding issues with old ceil function where under some configs we
would miss certain rows. Under fast math some floating point divisions
would not match exacly eg. 75/15 =5.00000048 and ceil rounds it up to 6,
this fixes our ceil rounding function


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

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: <!-- e.g. SM100 only; SM90 and SM100; any -->
- CUDA Toolkit: <!-- e.g. 12.9+; cu13 only; any -->
- Environment variables: <!-- e.g.
FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1; none -->
- Optional packages that must be installed for the tests to run rather
than skip:
<!-- e.g. nvidia-cudnn-frontend>=1.32.0, cupti-python, mpi4py; none -->



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved workload sizing for BF16 mixture-of-experts processing,
including handling cases with no tokens to process. This helps ensure
block and execution-wave counts are calculated consistently across
workloads.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4883
- **最后更新**: 2026-12-09T06:48:32Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35070
- **最后更新**: 2026-12-09T06:07:55Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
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


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13478
- **最后更新**: 2026-12-09T05:30:39Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 1
- **主要提交者**: Hong Zhang

## AI分析总结

## 提交分析总结（第 1/1 批，共 2 个提交）

### 1. 主要更新类型
以**功能新增**为主，辅以 **Bug 修复**。`55cae7b` 是大型特性提交（Vidu-S3 Pro 模型支持），`040ba98` 是针对内存泄漏的修复。

### 2. 关键变更点及与项目方向的关系
- **Vidu-S3 Pro/MoE 支持**：引入 Vidu-S3 系列模型（Pro MoE 与 Mini dense），新增量化线性层支持、entropack 量化、MoE 示例与脚本，直接扩展 DiffSynth-Studio 作为多模态生成工具的模型覆盖面，符合项目"聚合前沿扩散模型"的定位。
- **并行推理体系升级**：从 VRAM offload 切换到 FSDP 并行，新增 CFG 并行、`_repeated_blocks` 分片声明（DiT/文本编码器/ControlNet/图像编码器分片，VAE 保持复制）、种子广播、pin memory、模型预取（prefetch）及激活/磁盘 offload 的 VRAM 优化，表明项目在**大规模模型高效推理**方向持续投入。
- **文档与注册**：重写 Vidu-S3 双语文档（Mini 为主）、更新 README/索引、示例脚本加入 `dataset_snapshot_download`，保持文档与代码同步。
- **内存泄漏修复（#1891）**：修复预取过程中的 VRAM 泄漏（`fix prefetch vram leak`），保障长时程推理稳定性。

### 3. 对项目的影响和潜在意义
- 用户可直接通过 DiffSynth 体验 Vidu-S3 系列视频生成能力，提升平台作为一站式视频生成 Studio 的价值。
- FSDP + CFG 并行 + 预取的组合显著降低大模型推理门槛，使消费级/中端 GPU 也能运行 Pro 级模型，扩大潜在用户群。
- 内存泄漏修复提升了长时间推理的可靠性，对生产部署尤为关键。

### 4. 值得关注的技术点
- **FSDP 分片策略**：通过 `_repeated_blocks` 声明式地对齐各组件的分片粒度，VAE 刻意保持复制以避免解码开销——体现了对各模块计算特性的细粒度权衡。
- **CFG 并行与 seed 广播**：在分布式环境下保持生成一致性，是并行采样正确性的关键。
- **MoE 量化方案**：entropack 量化 + quant linear 修复，展示了对 MoE 稀疏结构做显存压缩的工程实践。
- **模块间耦合度高**：该提交跨越模型、并行、量化、文档多个层面，评审与回归测试成本较高。

### 5. 对项目发展的整体影响
结合 README 可知，DiffSynth-Studio 定位为多模态（图像/视频/音频）扩散模型的统一推理与训练平台。本次提交在**模型丰富度**（新增 Vidu-S3 家族）和**推理工程能力**（FSDP 并行、量化、显存优化）两条主线上同时推进，一方面巩固了"新模型快速接入"的核心竞争力，另一方面通过系统性的并行与显存优化为后续更大规模模型的接入铺平了道路，使项目从"能跑新模型"向"高效、稳定地跑大模型"演进，进一步强化了其在开源视频生成工具链中的领先地位。

## 详细提交记录

### [040ba98](https://github.com/modelscope/DiffSynth-Studio/commit/040ba98b3769726bb0df9f6ad253b901b9362af8)

- **作者**: Hong Zhang
- **时间**: 2026-12-08T11:08:34Z
- **提交信息**: fix memory leak (#1891)

### [55cae7b](https://github.com/modelscope/DiffSynth-Studio/commit/55cae7ba6f128e283db3ddff9e87bf71896349bf)

- **作者**: Hong Zhang
- **时间**: 2026-12-08T06:48:51Z
- **提交信息**: Support Vidu-S3 Pro models (#1889)

* cfg parallel

* update docs with cfg parallel

* support fsdp parallel inference

* add fsdp block declarations and convert parallel scripts to fsdp

Declare _repeated_blocks across DiT/text-encoder/controlnet/image-encoder
components for FSDP sharding (VAE left replicated). Convert non-quantized
parallel inference scripts from VRAM offload to FSDPConfig.

* support magi-2-preview init

* effect verified codes

* verified commit

* verified refactor

* verified refactor for sp

* verified refactor for distributed

* magi-2-preview cfg parallel

* verified refactor pipeline

* fix sp bug and mult_ref

* verified commit

* verified seed broadcast

* verified pin memory

* support model prefetch

* fix prefetch vram leak & support cfg merge

* optimize activation vram

* optimize disk offload

* optimize refiner vram & refactor example

* update docs

* revert

* init vidu

* verified refactor

* verified refactor

* verified commit

* verified style convert

* Remove MoE examples, rewrite Vidu-S3 docs (Mini only), register in README/index

- Delete Pro (MoE) inference scripts; keep Mini dense examples
- Rewrite en/zh Vidu-S3 docs: Mini only, user-facing, current PIL/VideoData inputs
- Register Vidu-S3 in docs index.rst, docs README, root README (history/table/framework)
- Add dataset_snapshot_download to Mini example scripts

* fix quant linear & clean code

* refine dir

* add entropack quant

* support vidu_moe

* refine scripts

* update scriptes

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39603
- **最后更新**: 2026-12-09T06:41:13Z

## 提交统计

- **昨日提交总数**: 83
- **提交者数量**: 59
- **主要提交者**: LuckyStep, Schwinn Saereesitthipitak, WenhaoZhang

## AI分析总结

# SGLang 昨日提交总结（共 83 条提交）

## 1. 主要更新类型

- **性能优化（约 40%）**：涵盖算子融合、调度-计算重叠、自定义 all-reduce、MoE tile 选择、NVFP4 GEMM、缓存优化等。
- **Bug 修复（约 35%）**：集中在多模态、线性注意力（GDN/ReplaySSM）、内存缓存、FP8/FP32 路由、Anthropic 兼容层与确定性问题。
- **功能新增（约 15%）**：扩散模型流式预览、Vidu S3 支持、检查点生命周期、HiCache、MTP draft pool 内存缓存、工具调用约束等。
- **文档/测试/CI/依赖（约 10%）**：各硬件平台 cookbook 更新、夜间测试覆盖、serde_json 安全升级（RUSTSEC-2026）。

## 2. 关键变更与项目方向

- **多硬件生态全面铺开**：AMD（MI355X/gfx950/aiter/Triton）约 15 条提交，含 DeepSeek-V4.1 稀疏注意力、mHC mega-launch；NVIDIA 老架构（SM80/SM90）与新架构（SM107、H200 CARv2、Inkling2 NVFP4）同步优化；NPU、XPU、MLU、Intel CPU 均有 cookbook 或功能提交，降低硬件锁定风险。
- **多模态与扩散模型扩展**：视频 latent 流式预览、TAESD/TAESHV 解码器按请求选择、Vidu S3 Avatar/Editing 支持，呼应"LLM + 多模态"定位。
- **长上下文与投机解码稳定性**：linear-attn 多条修复、beam search 去 trie 加速、spec decoding 会话恢复、MTP draft pool 内存管理，提升高级解码特性生产可靠性。
- **分布式 KV 与运维能力**：KV 索引器、Global KVCM 后端推进跨节点 KV 缓存共享；WeightCache 快照协议与检查点生命周期路由为热加载/版本切换打基础。
- **数值确定性体系化**：AMD gfx950、MXFP8 SM107 批不变量化器、MQA-logits 分块等确定性修复，满足可复现推理需求。

## 3. 项目影响

内存缓存多条边界修复可减少 OOM 与调度抖动，提高高并发稳定性；确定性增强利于金融等合规场景；CI 与测试修复（simulator-test-cpu、layer-boundary、NIXL elastic-ep 测试进 extra CI）说明高速迭代中仍重视主干质量；安全依赖升级保障 sgl-router 生产可用。总体上，项目正从"功能快速扩张期"过渡到"多硬件成熟优化期"，巩固高吞吐推理服务竞争力，为多模态与大规模集群商业化落地提供支撑。

## 4. 值得关注的技术点

- **2shot_push 自定义 all-reduce**：H200 通信-计算重叠调优，直接影响多卡延迟。
- **FlashInfer 批不变量化器**：SM107 上 MXFP8 的批不变性，属较深数值语义问题。
- **GDN 状态池原地解码**：对线性注意力长上下文模型的内存效率意义重大。
- **MoE tile 选择（EP4 + BF16 prefill）与 bounded-LPM gate 向量化**：算子级与调度级双重微优化。
- **低层内存优化**：CudaGraphBufferRegistry 别名拷贝跳过、huge page PLE 表、TMA FP8 MoE、Triton 3.8/3.9 配置。
- **结构化输出**：强制工具调用降级为 JSON-schema 约束，增强 OpenAI/Anthropic 兼容层。
- **协作模式**：大量提交由 Claude/Cursor/Copilot 等 AI 工具共同署名，AI 辅助开发已深度嵌入内核与调度代码。

## 5. 发展展望

本批提交显示三条主线：性能上通过内核融合与调度重叠持续压榨吞吐；广度上全面铺开国产/AMD/老代 GPU 多硬件适配；功能上向多模态生成、分布式 KV 共享、生产级运维延伸。SGLang 正在成为覆盖更多模型形态与硬件的成熟推理引擎，为后续更稳定的多模态推理版本奠定基础。

## 详细提交记录

### [c9ea3c9](https://github.com/sgl-project/sglang/commit/c9ea3c90a74a65d821a7086e901f1b7f316aef6a)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-08T23:59:44Z
- **提交信息**: [Feat] nemotron_h: Add ReplaySSM spec verify for Mamba2 layers on FlashInfer (#53205)

### [b547666](https://github.com/sgl-project/sglang/commit/b547666ddf14f4d72e04e676e0b510582dfa0183)

- **作者**: zijiexia
- **时间**: 2026-12-08T23:41:06Z
- **提交信息**: [Fix] DSV4: count folded encoder-SWA replay rows in the prefill-graph DP vote (#50272)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Yuwei An <ayw.sirius19@gmail.com>

### [d59c1fd](https://github.com/sgl-project/sglang/commit/d59c1fdf2720b36897abdc9a7c0f8d8db99a0e9e)

- **作者**: Xinyu Liu
- **时间**: 2026-12-08T23:40:43Z
- **提交信息**: [Perf] beam-search: Faster beam search without a trie (#54346)

Co-authored-by: Xinyu Liu <5219270+lauthu@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [0b82e7b](https://github.com/sgl-project/sglang/commit/0b82e7b5aaf6c3ae112a25f293f5972e3e62690d)

- **作者**: Dan Jiang
- **时间**: 2026-12-08T23:10:59Z
- **提交信息**: [Perf] [NVIDIA] qsa: Run SM90 sparse decode through FA3 paged attention over the KV pool (#55443)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>

### [12bf3ae](https://github.com/sgl-project/sglang/commit/12bf3ae4251f9277d326033eb29a623d091546e2)

- **作者**: Andrew Belunov
- **时间**: 2026-12-08T22:57:57Z
- **提交信息**: [Feat] processor: Lower forced tool calls without a tool parser to a JSON-schema constraint (#55386)

### [8485722](https://github.com/sgl-project/sglang/commit/8485722417a7b7125a2d66b22cf6ac3efa0aaf4e)

- **作者**: chenxb002
- **时间**: 2026-12-08T22:40:38Z
- **提交信息**: [Test] [MLU] model: Document Qwen3-8B serving and add single-device nightly coverage (#56123)

### [fbb3864](https://github.com/sgl-project/sglang/commit/fbb386415a10279f04e6cde9b1e11f4a35c67e5d)

- **作者**: Weiliang Liu
- **时间**: 2026-12-08T22:38:17Z
- **提交信息**: [Perf] model_executor: Skip aliasing copies in CudaGraphBufferRegistry.fill_from (#55260)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [6486898](https://github.com/sgl-project/sglang/commit/6486898fe9655c64437946c57cf3232e885652cd)

- **作者**: Jimmy Shong
- **时间**: 2026-12-08T22:32:12Z
- **提交信息**: [Fix] anthropic: Preserve Kimi Messages stream usage (#48765)

### [21c8ebd](https://github.com/sgl-project/sglang/commit/21c8ebd146f64268934f073dc3440db7e080f431)

- **作者**: Shri Rajamanikandan Vasudevan
- **时间**: 2026-12-08T21:13:53Z
- **提交信息**: [Fix] test: Handle reasoning-effort alias during malformed-request collection (#56227)

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>

### [d89ff3c](https://github.com/sgl-project/sglang/commit/d89ff3ccd0097e1650502bb54ec067611e268662)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-08T21:11:43Z
- **提交信息**: [Fix] function_call: Preserve text around streamed Ling3 tool calls (#56021)

### [97cbe93](https://github.com/sgl-project/sglang/commit/97cbe93cbf2aa7b902e983ca526b40c12f8e8658)

- **作者**: Cheng Wan
- **时间**: 2026-12-08T21:04:32Z
- **提交信息**: [Fix] linear-attn: Keep padded verify entries off a request's scratch row (#56015)

### [09cd930](https://github.com/sgl-project/sglang/commit/09cd93015a328781e52fe993bc7e0c67fe59f445)

- **作者**: sglang-bot
- **时间**: 2026-12-08T20:35:12Z
- **提交信息**: [Chore] [AMD] monokernels: Pin sgl-amd-mono at db7d6606 (#56287)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [9ac41e0](https://github.com/sgl-project/sglang/commit/9ac41e0a05310f1c1323ca8c752dc2e886bedc03)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-08T20:19:08Z
- **提交信息**: [Fix] [AMD] attention: guard None custom_mask in aiter CUDA-graph verify (DSpark MLA+TP) (#53054)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [371a13a](https://github.com/sgl-project/sglang/commit/371a13af3d9b91151702e2a2609cf1621417ef1f)

- **作者**: June Wu
- **时间**: 2026-12-08T20:03:08Z
- **提交信息**: [Doc] [NVIDIA] cookbook: Add Vera Rubin recipe for DeepSeek-V4.1-Flash-1017 (#56062)

### [a3564f7](https://github.com/sgl-project/sglang/commit/a3564f72099a14aadfa90360271d0c43a2461926)

- **作者**: Mick
- **时间**: 2026-12-08T19:41:53Z
- **提交信息**: [Feat] diffusion: Stream latent previews of video jobs (#55159)

Co-authored-by: jiangkaiyuan <jiangkaiyuan@sunrise-ai.com>
Co-authored-by: akai <935572631@qq.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Jack47 <scsvip@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2916572](https://github.com/sgl-project/sglang/commit/291657290bf5431b087ff0f295bd2386d7105cb2)

- **作者**: elvischenv
- **时间**: 2026-12-08T19:33:40Z
- **提交信息**: [Perf] kimi_k3: Overlap attention-TP shared-expert collectives on a side stream (#55249)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [ced8def](https://github.com/sgl-project/sglang/commit/ced8def02845e076aa2b6c9d8f1b895eaa91209f)

- **作者**: YAMY
- **时间**: 2026-12-08T16:55:52Z
- **提交信息**: [Perf] ple: back the pinned PLE host table with transparent huge pages (#51065)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3d4f065](https://github.com/sgl-project/sglang/commit/3d4f0658d19e0db14c20b03f120ba74be814f361)

- **作者**: Cheng Wan
- **时间**: 2026-12-08T14:20:28Z
- **提交信息**: [Fix] linear-attn: Key KDA fused-accept scratch by request row (#56157)

### [0bb3a9f](https://github.com/sgl-project/sglang/commit/0bb3a9f42386f5000487d58210dac8d4006d40ae)

- **作者**: Cheng Wan
- **时间**: 2026-12-08T14:13:57Z
- **提交信息**: [Fix] mem_cache: Price the window bound on the raw prompt length at reservation (#56368)

### [c817c99](https://github.com/sgl-project/sglang/commit/c817c9937ebabf382b391879869fdecf6171d173)

- **作者**: Devashish Lal
- **时间**: 2026-12-08T13:48:52Z
- **提交信息**: [Fix] disaggregation: Use the dispatch DP rank for prefill bootstrap routing (#55237)

### [91f40b1](https://github.com/sgl-project/sglang/commit/91f40b144d7908fcbdf22af9ce8d452b3ef3d0fd)

- **作者**: amote-i
- **时间**: 2026-12-08T13:44:48Z
- **提交信息**: [Doc] [NPU] cookbook: update npu cookbooks (#56347)

### [70a304d](https://github.com/sgl-project/sglang/commit/70a304dcfdfa74060cad46d0cd5e9446c80db584)

- **作者**: akai
- **时间**: 2026-12-08T13:04:35Z
- **提交信息**: [Feat] diffusion/model: support Light decoders (TAESD/TAEHV) which are chosen per request (#44018)

Co-authored-by: jiangkaiyuan <jiangkaiyuan@sunrise-ai.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Jack47 <scsvip@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [442a2f4](https://github.com/sgl-project/sglang/commit/442a2f47b7cb8f5ab343ee415f2959d63ca6b6d2)

- **作者**: Mick
- **时间**: 2026-12-08T13:03:42Z
- **提交信息**: [Refactor] diffusion: Resize MiniMax-H3 image outputs with mm.resize_rgb (#56064)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d78464b](https://github.com/sgl-project/sglang/commit/d78464bf61bc3702265453be0a756c2552b562d4)

- **作者**: Mick
- **时间**: 2026-12-08T13:02:49Z
- **提交信息**: [Perf] multimodal: Cast pixel values to the model dtype before transport (#55538)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8f0bb4d](https://github.com/sgl-project/sglang/commit/8f0bb4daee027ee69444b6e2105b0ba07942f1ea)

- **作者**: Cheng Wan
- **时间**: 2026-12-08T12:47:52Z
- **提交信息**: [Fix] mem_cache: Bound a decode's window rows by what retirement keeps (#56009)

### [6d6b760](https://github.com/sgl-project/sglang/commit/6d6b760f80a578f0ed07144c9206716ee370baf7)

- **作者**: Cheng Wan
- **时间**: 2026-12-08T12:47:23Z
- **提交信息**: [Fix] linear-attn: Pass contiguous q/k/v to the FlashInfer KDA verify kernel (#56160)

### [7f61bb6](https://github.com/sgl-project/sglang/commit/7f61bb6e62914f291d5f1793185d07dd0535e601)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-08T12:38:38Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches (Qwen3.8 RTX PRO 6000, GLM-5.3 B300 / H200) (#56356)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5bc5d37](https://github.com/sgl-project/sglang/commit/5bc5d37130c8e53c6d61c643af5c0a111943096c)

- **作者**: Mohammed Alkindi
- **时间**: 2026-12-08T12:29:43Z
- **提交信息**: [Fix] parallel_prompt_encode: fall back when post-processor lacks num_special_tokens_to_add (#50661)

Signed-off-by: Mohammed Alkindi <alkndymhmd692@gmail.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [97bd78a](https://github.com/sgl-project/sglang/commit/97bd78a77e88e5d54ecbe3fcbac84407377289c1)

- **作者**: Thanhhao
- **时间**: 2026-12-08T12:28:17Z
- **提交信息**: [Fix] scheduler: Size the min-free-slots threshold to the admission cap (#53218)

Co-authored-by: Hao Phan <htphan@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [293c620](https://github.com/sgl-project/sglang/commit/293c6208a71cd707a293d464bc8dee6e10cb79f1)

- **作者**: Thanhhao
- **时间**: 2026-12-08T12:27:26Z
- **提交信息**: [Fix] minimax-m3: Build the MSA-v1 page table with one 2-D gather (#53219)

Co-authored-by: Hao Phan <htphan@nvidia.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [ad6b27c](https://github.com/sgl-project/sglang/commit/ad6b27cbf7ce362362b4395bcc10541a68e831dd)

- **作者**: Yuedong Wu
- **时间**: 2026-12-08T12:26:54Z
- **提交信息**: [Feat] minimax_m3_vl: Support `--language-model-only` (#53336)

Signed-off-by: Yuedong Wu <dwcn22@outlook.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d38c3ec](https://github.com/sgl-project/sglang/commit/d38c3eca8d68eefb94bd3672cd17ea94d1830a5e)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-08T12:26:08Z
- **提交信息**: [Fix] multimodal: Load GLM-5.3-Flash media processors with a separate tokenizer (#53523)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [e5fd474](https://github.com/sgl-project/sglang/commit/e5fd474dd5349053dbfada2bcd57bcece7c88a39)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-08T12:25:22Z
- **提交信息**: [Fix] multimodal: Reject GLM5.3 images without a prompt placeholder (#54076)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [38209af](https://github.com/sgl-project/sglang/commit/38209afc397b72bcc8162d66b60c83debe643a49)

- **作者**: Zhangheng
- **时间**: 2026-12-08T11:52:57Z
- **提交信息**: [Feat] router: add KV indexer placement extensions and Global KVCM backend (4/N) (#56248)

Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>
Co-authored-by: Zheng Duan <200704041+zhengd-nv@users.noreply.github.com>

### [e35602d](https://github.com/sgl-project/sglang/commit/e35602d73444eab7768121357b0dcb6da9c12587)

- **作者**: Shu Wang
- **时间**: 2026-12-08T11:52:10Z
- **提交信息**: [Fix] gpt-oss: Fix expert weight loading with pipeline parallelism (#55649)

### [f6038cc](https://github.com/sgl-project/sglang/commit/f6038cc426d742dbf31ebc58e0a8ec8308b54f7e)

- **作者**: Shunkangz
- **时间**: 2026-12-08T11:25:13Z
- **提交信息**: [Feat] WeightCache: Define the weight snapshot protocol, schema, and config (#53081)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Zane <zanes@nvidia.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [d94fc7c](https://github.com/sgl-project/sglang/commit/d94fc7c3631fa9a5ddf7106bd10862d2a14f6e2c)

- **作者**: Rio
- **时间**: 2026-12-08T11:10:40Z
- **提交信息**: [Fix] [NPU] prefill-graph: Match kernel metadata ABI and AllGather rank widths (#53732)

Co-authored-by: kyrotiko <yy417168602@gmail.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [79ad62b](https://github.com/sgl-project/sglang/commit/79ad62bcfbcda01a879b301110b091715039fde9)

- **作者**: Aurick Qiao
- **时间**: 2026-12-08T10:04:14Z
- **提交信息**: [Fix] GDN: Mask unused ReplaySSM history before checkpoint arithmetic (#42688)

### [0003562](https://github.com/sgl-project/sglang/commit/0003562b6e3ca393260b8f03e33b45b5c7329472)

- **作者**: team-ai-agent
- **时间**: 2026-12-08T09:49:37Z
- **提交信息**: [Doc] [CPU] Cookbook: add Intel Xeon CPU recipes for Anima and SANA-Video (#55956)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [6a39864](https://github.com/sgl-project/sglang/commit/6a3986496a53ac4937e02c32164de45ba85a2c17)

- **作者**: kpjeeja
- **时间**: 2026-12-08T09:44:27Z
- **提交信息**: [Feat] [Intel] HiCache: Support unified-memory HiCache on XPU (#48600)

### [87f661d](https://github.com/sgl-project/sglang/commit/87f661d56daf65f167ef0d193f79e240e289efd1)

- **作者**: Schwinn Saereesitthipitak
- **时间**: 2026-12-08T09:31:23Z
- **提交信息**: [Feat] checkpoint: Process checkpoint lifecycle with prepare/status/restore routes (#45769)

Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [ced7b28](https://github.com/sgl-project/sglang/commit/ced7b28436cd2a537444e44245efc31f4ecd5461)

- **作者**: pllimax
- **时间**: 2026-12-08T09:12:32Z
- **提交信息**: [CI] [NPU] npu-nightly: Fix GLM-5.3-Flash router policy and Kimi-K3 32P warmup timeout (#56151)

### [f3f8147](https://github.com/sgl-project/sglang/commit/f3f8147658f798590e6019d67bb118dbe1fd5566)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-08T09:10:56Z
- **提交信息**: [Fix] session: Resume a streaming turn from a tracked state under spec decoding (#56245)

### [994642f](https://github.com/sgl-project/sglang/commit/994642fbc8dbae7c9e8ebdb1dbcc9d258f4a0b34)

- **作者**: sherdavincl9
- **时间**: 2026-12-08T08:51:56Z
- **提交信息**: [Doc] [NPU] hicache: Document HiCache and Mooncake configuration (#55195)

### [887cb7b](https://github.com/sgl-project/sglang/commit/887cb7b36ed2f1ccfbf6b4a7e5bed3cb621c957f)

- **作者**: Khoa Pham
- **时间**: 2026-12-08T08:44:05Z
- **提交信息**: [Fix] multimodal: Define the dots video regexes in flatten_runner (#56236)

### [3d43092](https://github.com/sgl-project/sglang/commit/3d43092f8f4ef221c905fbe8ecce7894f9821557)

- **作者**: Jiayao Zhang 张嘉瑶
- **时间**: 2026-12-08T08:38:19Z
- **提交信息**: [Perf] [B200] moe: Add Triton 3.8.0 TMA FP8 MoE configs for DeepSeek-V3/R1 & Qwen3-MoE (#54069)

### [9dc135a](https://github.com/sgl-project/sglang/commit/9dc135a266019f573fdd23268a8d6066b59306f3)

- **作者**: chuyeh
- **时间**: 2026-12-08T08:06:25Z
- **提交信息**: [Doc] [AMD] cookbook: Fix the Qwen4-35B-A3B AMD image tag and Docker launch notes (#55243)

### [c532517](https://github.com/sgl-project/sglang/commit/c53251712ea072c01f866bd7c1eb7db5424beed0)

- **作者**: Siddhant Rajhans
- **时间**: 2026-12-08T08:05:05Z
- **提交信息**: [Fix] anthropic: attach inline system messages in place to preserve prefix cache (#47138)

### [1123916](https://github.com/sgl-project/sglang/commit/11239168397eda3d70206a8add815a8f5a6c39ff)

- **作者**: syang-genai
- **时间**: 2026-12-08T08:00:28Z
- **提交信息**: [Perf] [SM80] deepseek_v4: Fuse the indexer head scores into one kernel on SM80 (#54322)

Co-authored-by: xwzheng1020 <xwzheng@ustc.edu.cn>

### [3961c74](https://github.com/sgl-project/sglang/commit/3961c742ba22c6c821fcf108c5d1c9ebe2fdf37f)

- **作者**: syang-genai
- **时间**: 2026-12-08T08:00:18Z
- **提交信息**: [Perf] [SM80] deepseek_v4: Run the fused decode mHC post + combine + norm on SM80 (#54279)

Co-authored-by: xwzheng1020 <xwzheng@ustc.edu.cn>

### [36db012](https://github.com/sgl-project/sglang/commit/36db012c3e2d884e440a1039d2ba94149790db7e)

- **作者**: Dan Jiang
- **时间**: 2026-12-08T08:00:07Z
- **提交信息**: [Perf] [NVIDIA] minimax-m3: Add an early-release instantiation of the decode radix top-k (#54733)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a058e01](https://github.com/sgl-project/sglang/commit/a058e010f853ce2a4de8cfd9e6f5a2454dd3bd31)

- **作者**: YC Yen-Ching Tseng
- **时间**: 2026-12-08T07:42:33Z
- **提交信息**: [Fix] [AMD] dsa: Use two pipeline stages for DCP sparse MLA decode on Triton 3.9 (#55520)

### [f83de77](https://github.com/sgl-project/sglang/commit/f83de775b3c072690d3c3b45237f78e447678b28)

- **作者**: kk
- **时间**: 2026-12-08T07:40:38Z
- **提交信息**: [Perf] [AMD] dsv4: Decoder tail graphs and any-context breakable prefill graph for V4.1 on HIP (#49563)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [83f2bd6](https://github.com/sgl-project/sglang/commit/83f2bd6a5428df930724c7b23b78909196714862)

- **作者**: chuyeh
- **时间**: 2026-12-08T07:28:56Z
- **提交信息**: [Doc] [AMD] cookbook: Add single-GPU Qwen3.8-Flash-Next FP8 AgentX recipe on MI355X (#56171)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [8e7ea12](https://github.com/sgl-project/sglang/commit/8e7ea124dd90e8e51e4cfa4e3a836aedb06875d5)

- **作者**: kk
- **时间**: 2026-12-08T06:58:23Z
- **提交信息**: [Perf] [AMD] dsv41: Faster prefill small kernels (SwiGLU MXFP8, indexer top-k, MXFP8 quant) (#53023)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [17cd3ac](https://github.com/sgl-project/sglang/commit/17cd3ac37d133e14c79d8f410adbbe42758fe0a8)

- **作者**: kk
- **时间**: 2026-12-08T06:54:39Z
- **提交信息**: [Perf] [AMD] dsv41: Scheduler-side engram row staging on HIP (#52770)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [536dd58](https://github.com/sgl-project/sglang/commit/536dd58d5d60e1faff6654b246d7d9920ae32f5e)

- **作者**: Elizaveta Martirosian
- **时间**: 2026-12-08T06:47:23Z
- **提交信息**: [Fix] [NPU] multimodal_gen: Fix LLaDA-Image support for NPU backend (#51069)

Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [d0b2c3b](https://github.com/sgl-project/sglang/commit/d0b2c3b22b3921af043a26d2ed0cf8b74530a7f2)

- **作者**: Shunkangz
- **时间**: 2026-12-08T06:37:54Z
- **提交信息**: [Perf] kv-shard: Pass the row's rotation base when a request releases (#55384)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Shunkang <182541032+Shunkangz@users.noreply.github.co>

### [eca8f54](https://github.com/sgl-project/sglang/commit/eca8f5490d608462680a7f7deb28f631541f29f8)

- **作者**: kk
- **时间**: 2026-12-08T06:28:04Z
- **提交信息**: [Perf] [AMD] dsv41: Sparse attention on aiter opus for the V41_NEW KV layout (4/5) (#51268)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [220ab4c](https://github.com/sgl-project/sglang/commit/220ab4cbb3c622bf2549fc5a74c63fed68fd8853)

- **作者**: kk
- **时间**: 2026-12-08T06:19:15Z
- **提交信息**: [Perf] [AMD] dsv41: Run the gfx950 mHC boundary as one aiter FlyDSL mega-mHC launch (3/5) (#51267)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [fba287b](https://github.com/sgl-project/sglang/commit/fba287ba3613bb3d0d997b1c655bcaddd6f1e2d6)

- **作者**: WenhaoZhang
- **时间**: 2026-12-08T05:58:32Z
- **提交信息**: [Feat] diffusion/model: support Vidu S3 Avatar and Editing (#55987)

Co-authored-by: Vidu-S3 <366004858+Vidu-S3@users.noreply.github.com>
Co-authored-by: mickqian <30898949+mickqian@users.noreply.github.com>
Co-authored-by: BBuf <35585791+BBuf@users.noreply.github.com>
Co-authored-by: AgainstEntropy <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick <mickjagger19@icloud.com>

### [5a7d4df](https://github.com/sgl-project/sglang/commit/5a7d4df6fce8df811a8bee00d93b6aef6aa9671e)

- **作者**: Chunan Zeng
- **时间**: 2026-12-08T05:52:29Z
- **提交信息**: [Perf] custom-all-reduce: Retune the SM90 (H200) CARv2 table and enable 2shot_push (#55669)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5b62916](https://github.com/sgl-project/sglang/commit/5b62916d07b3cafefbe8d88e558d16a810c3ebe6)

- **作者**: Shangming Cai
- **时间**: 2026-12-08T05:32:19Z
- **提交信息**: [Chore] sgl-router: Bump serde_json to 1.0.157 for RUSTSEC-2026-0649/0650 (#56221)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [e17d121](https://github.com/sgl-project/sglang/commit/e17d12107ec581bced0f0bab25b3a00a67f8f154)

- **作者**: Aarne Talman
- **时间**: 2026-12-08T05:11:25Z
- **提交信息**: [Fix] [AMD] deterministic: Use one partition in the MiniMax Gluon sparse prefill (#46786)

Co-authored-by: Thomas Wang <thomawan@amd.com>

### [3a796ea](https://github.com/sgl-project/sglang/commit/3a796eaf66bb68b31c9febcffcd391b22c03eb70)

- **作者**: Aarne Talman
- **时间**: 2026-12-08T05:10:04Z
- **提交信息**: [Fix] deterministic: Size the MQA-logits chunks without free memory (#48426)

### [0d040b1](https://github.com/sgl-project/sglang/commit/0d040b10b60f90e25c7bc8c153e19a0fe946ef83)

- **作者**: Aarne Talman
- **时间**: 2026-12-08T05:07:45Z
- **提交信息**: [Perf] [AMD] deterministic: Allow AITER MLA decode on gfx950 with a fixed KV split count (#50099)

### [878e6f1](https://github.com/sgl-project/sglang/commit/878e6f1f4366e2c56896d9d672023ba2828659c9)

- **作者**: radwivedula
- **时间**: 2026-12-08T04:48:18Z
- **提交信息**: [Perf] [AMD] muse-spark/moe: Pick faster routed-expert MoE tiles for EP4 verify and BF16 prefill on gfx950 (Hyperloom) (#54921)

Signed-off-by: Ravi Dwivedula
Co-authored-by: Ravi Dwivedula <186108083+radwivedula@users.noreply.github.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [a30ceda](https://github.com/sgl-project/sglang/commit/a30ceda526ca707bc2524069d752ea57426d3d7c)

- **作者**: Xun Sun
- **时间**: 2026-12-08T04:23:17Z
- **提交信息**: [Test] elastic-ep: Register NIXL-based EP coverage in extra CI (#54375)

Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [03f22db](https://github.com/sgl-project/sglang/commit/03f22dbf07b4eb298a8103726b83d8c2dc4a585f)

- **作者**: Kate Cheng
- **时间**: 2026-12-08T03:40:32Z
- **提交信息**: [Perf] Inkling2: add small tiles for routed NVFP4 GEMMs (#51888)

Co-authored-by: katec846 <katec846@users.noreply.github.com>
Co-authored-by: yunhsuanc <yunhsuanc@yunhsuanc-dvt-01.nvidia.com>
Co-authored-by: Chunan Zeng <zcnrex@gmail.com>

### [214cdae](https://github.com/sgl-project/sglang/commit/214cdae83982fe33e402600694b26685a360bb21)

- **作者**: amote-i
- **时间**: 2026-12-08T03:20:57Z
- **提交信息**: [Doc] [NPU] cookbook: add Qwen3.5 dense Atlas A3 recipes (#56161)

### [1e14b05](https://github.com/sgl-project/sglang/commit/1e14b05c174142c087e2c88ffc2545c8e673112c)

- **作者**: Zhangheng
- **时间**: 2026-12-08T02:38:06Z
- **提交信息**: [Feat] mem_cache: support MTP draft pools in hybrid linker assembler and state-slot admission budget (#54621)

Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>
Co-authored-by: Zheng Duan <200704041+zhengd-nv@users.noreply.github.com>

### [6759201](https://github.com/sgl-project/sglang/commit/6759201afabb3058e04619bb1601736c09fddf56)

- **作者**: Yuwei An
- **时间**: 2026-12-08T02:19:04Z
- **提交信息**: [Refactor] kernel_plugins: Give the Kimi K3.1 DFlash runtime round methods in its binding (#56126)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1f02e92](https://github.com/sgl-project/sglang/commit/1f02e92a47b42fb419431fce6624f8673cb207f3)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-08T01:55:45Z
- **提交信息**: [Fix] simulator: Repair simulator-test-cpu on main (bindings lock, PD e2e host memory) (#56036)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: merge-check <merge-check@local>

### [68ba032](https://github.com/sgl-project/sglang/commit/68ba032835dbc3533665d192168f772a5e16e025)

- **作者**: Lee Nau
- **时间**: 2026-12-08T01:53:02Z
- **提交信息**: [Fix] moe: Keep FP32 router logits for DeepSeekV3 routing on the FlashInfer TRT-LLM FP8 per-tensor path (#56022)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9f00f13](https://github.com/sgl-project/sglang/commit/9f00f1371846ea687d8e88c9380a9dcd7e9e3fe3)

- **作者**: lkhun9311
- **时间**: 2026-12-08T01:45:22Z
- **提交信息**: [Perf] scheduler: Vectorize the bounded-LPM gate prefix comparison (#51644)

### [12a4308](https://github.com/sgl-project/sglang/commit/12a4308443b7c58fd3eada1fa3dc904b6000091d)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-08T01:10:26Z
- **提交信息**: [Refactor] gdn: Replace FlashInferGDNKernel.use_state_pool with per-use conditions (#56117)

### [1796c3a](https://github.com/sgl-project/sglang/commit/1796c3afccbbdaffff9fde89df011b4a1778d4d2)

- **作者**: LuckyStep
- **时间**: 2026-12-08T00:53:07Z
- **提交信息**: [Fix] [NVIDIA] kvcache: Gate fused FP8 prefix-valid commit kernel on SM89+ (#45488)

Co-authored-by: Andy365-365 <andy365-365@users.noreply.github.com>

### [9241f85](https://github.com/sgl-project/sglang/commit/9241f85d054f83213046343b2f7510ec5165ff1f)

- **作者**: Bingxu Chen
- **时间**: 2026-12-08T00:52:16Z
- **提交信息**: [CI] [AMD] nightly-benchmark: Add MiniMax-M3 to the fixed-length bench on MI35x (#55633)

Co-authored-by: Michael Zhang <13900043+michaelzhang-ai@users.noreply.github.com>

### [be94dd1](https://github.com/sgl-project/sglang/commit/be94dd16ec4c1fcc5d67ba2fe558cbe932ab76f7)

- **作者**: Brian K. Ryu
- **时间**: 2026-12-08T00:48:00Z
- **提交信息**: [Fix] [NVIDIA] deterministic: Make the MXFP8 dense path batch-invariant on SM107 with FlashInfer's batch-invariant quantizer and GEMM (#52696)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [de96b60](https://github.com/sgl-project/sglang/commit/de96b60a74eb0cc6e9223987828b286994172164)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-08T00:37:48Z
- **提交信息**: [Test] layer-boundary: Give the Qwen4-Exp test configs num_experts (#56112)

### [4a498f4](https://github.com/sgl-project/sglang/commit/4a498f4680cac10341d3ea371288e75d4c67a1ce)

- **作者**: Dan Jiang
- **时间**: 2026-12-08T00:34:06Z
- **提交信息**: [Perf] [NVIDIA] gdn: Run the FlashInfer GDN decode in place on the state pool on SM90 (#55288)

### [da2ffad](https://github.com/sgl-project/sglang/commit/da2ffad9445918c1eb549fcd4bf1b08cbcd13607)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-08T00:19:49Z
- **提交信息**: [Chore] srt: Remove unread module variables and fix test patches that reach nothing (#56102)

### [51d9f3d](https://github.com/sgl-project/sglang/commit/51d9f3de389d77052ddfd6640dfb0b36e3b12fe7)

- **作者**: zijie
- **时间**: 2026-12-08T00:02:42Z
- **提交信息**: [Doc] [AMD] cookbook: Update Muse Spark Open MI355X AgentX recipe to the 1205 image (#56104)

Co-authored-by: Zijie Chen <300606707+zijiecode@users.noreply.github.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1316
- **最后更新**: 2026-12-08T09:10:23Z

## 提交统计

- **昨日提交总数**: 15
- **提交者数量**: 2
- **主要提交者**: Butterfingrz, DefTruth

## AI分析总结

## 提交分析总结（vipshop/cache-dit，共16条）

### 1. 主要更新类型
- **功能新增**：SM120 TP-Overlap 分布式功能、离线 trace 修复工具、模块化 pipeline LoRA 融合
- **文档更新**：占比较高，涵盖 ComfyUI 集成指南、profiler 技能文档、README 多轮修订
- **Bug 修复**：H3 deferred move、量化 LoRA 重载、TP overlap review 问题、ComfyUI 运行时生命周期加固

### 2. 关键变更点与项目方向的关系
- **SM120 Green-Context TP-Overlap**（#1481、#1491）：支持 FP8、SVDQ W8A8、BF16 三种精度的张量并行重叠，直接呼应 README 中"Cache、并行、量化"三大核心能力，是本批最具技术含量的变更，配套了 profiler 采样和 PRO 5000 实测数据的验证文档。
- **ComfyUI 集成**（#1487–#1490）：从代码到文档形成完整闭环，包括运行时生命周期加固、步数变更重载、模型身份校验等防御性修复，表明项目正积极拓展生态入口，降低用户接入门槛。
- **LoRA 相关修复与增强**（#1479、#1480）：修复 H3 deferred move、步数/时长限制、`--disable-fuse-lora`，并支持模块化 pipeline 的 LoRA 融合与重载，完善了微调模型的服务链路。
- **开发者工具链**：新增 `cache-dit-profiler` skill 和离线 SM120 trace 修复工具，强化了性能分析与调试能力。

### 3. 对项目的影响和潜在意义
- SM120 并行重叠提升了推理吞吐，巩固了"高性能推理引擎"定位；profiler 工具链使性能问题可复现、可诊断。
- ComfyUI 集成大幅扩展用户群体（图像生成社区），有助于下载量与社区活跃度增长。
- 大量文档与 README 迭代说明项目正走向成熟发布状态，重视新手引导与开发者体验。

### 4. 值得关注的技术点
- **Green-Context TP-Overlap**：利用 SM120 硬件特性将 TP 通信与计算重叠，需关注其与量化路径（FP8/SVDQ）的协同。
- **防御性设计**：ComfyUI 侧的模型身份守卫、fail-fast 量化 LoRA 重载、H3 Serve 时长与 pipeline 输入语义对齐，体现了对边界条件的重视。
- **离线 trace 修复工具**：针对 SM120 TP-Overlap 的采样数据后处理，暗示该硬件路径的 profiling 仍存在需要修补的原始数据问题。

### 5. 对项目发展的整体影响
结合 README，本批提交从三个维度推动 cache-dit 发展：**性能层面**通过 SM120 并行重叠兑现"Parallelism"承诺；**生态层面**通过 ComfyUI 与 LoRA 能力扩大用户覆盖面；**工程质量层面**通过 profiler skill、测试和文档体系提升可维护性。三者共同支撑项目从"PyTorch 原生推理引擎"向"功能完备、生态开放的 DiT 推理平台"演进。当前重点应是确保 SM120 新路径的稳定性，并观察 ComfyUI 集成带来的用户反馈以迭代优化。

## 详细提交记录

### [e7597a6](https://github.com/vipshop/cache-dit/commit/e7597a662a6b433f54d0eca596f0f9472898aa00)

- **作者**: Butterfingrz
- **时间**: 2026-12-08T23:57:00Z
- **提交信息**: docs(gc_tp): expand SM120 TP-Overlap design doc with profiler captures and PRO 5000 results

### [befaf6c](https://github.com/vipshop/cache-dit/commit/befaf6cf36480f2a64d4b2246aa82df3086b4d69)

- **作者**: Butterfingrz
- **时间**: 2026-12-08T23:56:39Z
- **提交信息**: docs(skill): add cache-dit-profiler skill and TP-Overlap trace guides

### [5e1e02a](https://github.com/vipshop/cache-dit/commit/5e1e02a103493336d28b0330479510716f5863ac)

- **作者**: Butterfingrz
- **时间**: 2026-12-08T23:56:13Z
- **提交信息**: feat(profile): add offline SM120 TP-Overlap trace repair tool and tests

### [a48f1e7](https://github.com/vipshop/cache-dit/commit/a48f1e7e5f901386ea11082eebfffccb6a769b84)

- **作者**: DefTruth
- **时间**: 2026-12-08T09:52:50Z
- **提交信息**: chore(docs): update README (#1491)

* Update README.md

* Update image dimensions in README.md

* Update image dimensions in README.md

### [add3efe](https://github.com/vipshop/cache-dit/commit/add3efef744527505cf9b233ded2d5b151d79c79)

- **作者**: DefTruth
- **时间**: 2026-12-08T09:07:19Z
- **提交信息**:  Enhance README with ComfyUI integration info (#1490)

* Update README.md

* Enhance README with ComfyUI integration info

Added ComfyUI integration details and quick start section.

### [4bfbbf6](https://github.com/vipshop/cache-dit/commit/4bfbbf63b48e4ec75a1110f8b55e46c7d114f785)

- **作者**: DefTruth
- **时间**: 2026-12-08T07:28:49Z
- **提交信息**: Merge pull request #1479 from Butterfingrz/fix/pika-h3-deferred-move-lora-step-lock

fix(h3): fix transformer_ref deferred move, --disable-fuse-lora, and H3 step/duration limits

### [d80697e](https://github.com/vipshop/cache-dit/commit/d80697e28450a282e95c5af26bf85ab013255641)

- **作者**: DefTruth
- **时间**: 2026-12-08T07:26:25Z
- **提交信息**: Merge origin/main into fix/pika-h3-deferred-move-lora-step-lock

Preserve terminal-zero schedule counting, resolve BlockAdapter deferred moves, and align H3 Serve duration validation with pipeline input semantics.

### [f8aacee](https://github.com/vipshop/cache-dit/commit/f8aaceebaff50c4415936c50982049cbecc1e786)

- **作者**: DefTruth
- **时间**: 2026-12-08T07:04:23Z
- **提交信息**: Merge pull request #1480 from Butterfingrz/feat/modular-pipeline-lora-fusion-and-reload

feat(cli): support modular pipeline LoRA fusion

### [f716c1a](https://github.com/vipshop/cache-dit/commit/f716c1a5f127384f8a67fb862ad7416a5036daaa)

- **作者**: DefTruth
- **时间**: 2026-12-08T06:45:55Z
- **提交信息**: fix(cli): keep quantized LoRA reload fail-fast

### [f37ed88](https://github.com/vipshop/cache-dit/commit/f37ed882bcfc84b2e56345e82f0a1f3a65608bc3)

- **作者**: DefTruth
- **时间**: 2026-12-08T06:18:14Z
- **提交信息**: Merge PR #1480 for review

### [489ae4c](https://github.com/vipshop/cache-dit/commit/489ae4c305c8a7f82ce318a5ca48776ecb45c691)

- **作者**: DefTruth
- **时间**: 2026-12-08T05:59:25Z
- **提交信息**: feat(distributed): add SM120 Green-Context TP-Overlap for FP8, SVDQ W8A8, and BF16 (#1481)

feat(distributed): add SM120 Green-Context TP-Overlap for FP8, SVDQ W8A8, and BF16

### [37c6e0d](https://github.com/vipshop/cache-dit/commit/37c6e0d3abe1bfccabad570fd7145ef75cd1f916)

- **作者**: DefTruth
- **时间**: 2026-12-08T04:52:25Z
- **提交信息**: fix(distributed): address TP overlap review findings

### [ae01d42](https://github.com/vipshop/cache-dit/commit/ae01d42c441ece4d26d3c0ac850b9c01de0187d7)

- **作者**: DefTruth
- **时间**: 2026-12-08T03:33:39Z
- **提交信息**: docs: document ComfyUI skill in developer guide (#1489)

### [4ca7330](https://github.com/vipshop/cache-dit/commit/4ca7330d93b48b075b49db0a66e2b7abcf30f714)

- **作者**: DefTruth
- **时间**: 2026-12-08T03:28:03Z
- **提交信息**: chore(docs): add cache-dit comfyui link to README.md (#1488)

* Update README.md

* Update README.md

* Update README.md

* Update ComfyUI link in README.md

* Update README.md

### [780511f](https://github.com/vipshop/cache-dit/commit/780511fff4c29a0604af51de3a33f35de5aab2a1)

- **作者**: DefTruth
- **时间**: 2026-12-08T03:18:01Z
- **提交信息**: feat: add ComfyUI integration for cache-dit (#1487)

* feat: add ComfyUI integration

* docs: add ComfyUI H3-Image quick start

* docs: detail ComfyUI installation steps

* docs: merge ComfyUI README into user guide

* docs: restore ComfyUI prerequisites section

* docs: use relative ComfyUI quick start links

* docs: clarify ComfyUI verified model presets

* docs: add Qwen Turbo ComfyUI example

* docs: use local model paths in ComfyUI guide

* fix: harden ComfyUI runtime lifecycle

* docs: annotate ComfyUI widget values

* docs: add cache-dit ComfyUI skill

* fix: reload ComfyUI runtime on step changes

* fix: guard ComfyUI runtime model identity

* docs: use main raw URLs for ComfyUI screenshots

* docs: fix ComfyUI MkDocs links and nav

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98532
- **最后更新**: 2026-12-09T06:40:28Z

## 提交统计

- **昨日提交总数**: 122
- **提交者数量**: 89
- **主要提交者**: Or Ozeri, Tan Pin Siang, Kirill Bilchenko

## AI分析总结

# vLLM 昨日提交总结（共 122 条）

## 一、主要更新类型
- **性能优化（约 40 条）**：ROCm 侧覆盖 DSv4.1 解码、MoE FP8 调优、CSA 索引器内核、AITER 升级与 Octave KV 内核；NVIDIA 侧包括 Ergo 专用解码、DeepGEMM 更新、Hopper FP8 内核（端到端吞吐约 +30%）；Intel XPU 新增 XPU_ATTN 注意力后端与逐序列因果掩码；CPU 支持 FP8/MXFP4 量化及精确 top-k/top-p 采样。
- **Bug 修复（约 40 条）**：集中在 KV Offload/Connector、分布式 rendezvous 与 hang、采样器 batch invariance、Spec Decode、MoE 内核同步、LoRA 多场景、多模态与 CUDA graph 兼容。
- **功能新增（约 25 条）**：Rust 前端补齐 `/v1/responses/render`、媒体域白名单、token 级 EPD gRPC 交接与 `--dry-run` 校验；Azure Blob KV 卸载后端；ROCm 上 MXFP4A16 权重量化与 MI350 `nvfp4_per_token`；EVS 视频 token 裁剪；Mooncake 层级 KV 传输、UMBP 流水线并行 prefill 及多模型 PP 分片传输。
- **CI/文档/重构（约 15 条）**：ROCm MI300/MI355/R9700 硬件测试矩阵大规模扩展、Transformers 最低版本提升至 5.18、FP8/int8 线性内核目录拆分、类型检查基线清理。

## 二、关键变更与项目方向
- **硬件生态多平台并进**：ROCm 提交占比最高，XPU、CPU、Zen CPU、Rust 前端持续投入，直接呼应 README「cheap LLM serving for everyone」的普惠目标。
- **KV Offload/Connector 走向生产可用**：单日出现十余条修复与功能（串行化、ARC 回退、direct FS、同步加载限制、文档指南、Azure Blob 对象存储），分层卸载正从实验特性转为可维护子系统。
- **Rust 前端产品化**：十余条提交补齐 OpenAI/Anthropic 协议边缘情况（refusal 回放、null 参数、beam search、shm 缓存命中），目标是与 Python 前端功能对等。
- **Recipe 生态扩展**：Qwen、GLM、Ergo、MiniCPM、Kimi、MiniMaxM3.1-Flash 等配方降低上手门槛。

## 三、对项目的影响与潜在意义
性能提交带来可量化收益，直接降低单位推理成本；KV Offload 文档化与依赖版本提升降低维护成本；采样器 FP32 logits 连续性修复保障多卡 batch invariance 与生产可复现性；基准测试修复（TP>1 下 custom all-reduce 的 `graph_vs_eager` 假阳性）提升性能数据可信度。大量 vllm-agent、Claude、Codex 共同署名，显示人机协作已成日常开发模式。

## 四、值得关注的技术点
- **DSv4.1 mono decode**：fp8_e4m3 KV cache + K1/K2 合并 + DSpark 草稿融合的多层优化叠加。
- **MoE 内核同步**：`moe_align_block_size_small_batch_expert_kernel` barrier 竞态修复，及 PP 下内核预热死锁规避。
- **CUDA graph 与动态特性权衡**：拒绝 encoder tower/connector LoRA 的图捕获、DP 图协商修复。
- **Mamba/投机解码成熟**：prefill 节点跳过投机块、分配器计入 external-hit 状态块。
- **EPD token 级 gRPC 交接**：面向 disaggregated 架构的关键通信机制。

## 五、整体影响
这批提交同时推进三条主线：推理性能天花板（多硬件解码与量化内核）、系统可靠性（KV 体系修复潮、batch invariance、分布式 hang）、工程基础设施现代化（Rust 前端对齐、类型检查与 CI 矩阵）。三者共同支撑「易用、快速、低成本」的愿景——性能决定成本，可靠性决定可用性，基础设施决定迭代速度。短期内 KV Offload 与 Rust 前端最接近里程碑式稳定，值得持续跟踪。

## 详细提交记录

### [b624cae](https://github.com/vllm-project/vllm/commit/b624cae81f5dedfd2f72592508c70596ed00b4c3)

- **作者**: Fangzhou Ai
- **时间**: 2026-12-08T22:40:28Z
- **提交信息**: [ROCm][Perf][DSv4.1] Faster DSv4.1 mono decode: fp8_e4m3 KV, merged K2+K1, K2 seam, DSpark draft fusions, step glue and fused LM head (#72023)

Signed-off-by: Fangzhou Ai <fangzhou.ai@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Fangzhou Ai <fai@crsuse2-m2m-v3-195.us-east2-a.compute.internal>

### [886755e](https://github.com/vllm-project/vllm/commit/886755e952337f3c994e6df011c8a6c622b4d2f6)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-08T22:33:01Z
- **提交信息**: [Build] Search the CUDA PyTorch index before PyPI in Docker installs (#72916)

Signed-off-by: Kevin Luu <51931015+khluu@users.noreply.github.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [4307593](https://github.com/vllm-project/vllm/commit/43075931c496100ad259dd6a7019a21a29b905e7)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-08T22:25:52Z
- **提交信息**: [CI][ROCm] Mirror PP equivalence tests on AMD (#67354)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a51307a](https://github.com/vllm-project/vllm/commit/a51307ae9ca2893add808d978c3c69a21a3c7c7d)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-08T22:11:53Z
- **提交信息**: [Bugfix][Kernel] Fix barrier_error in moe_align_block_size_small_batch_expert_kernel (#72887)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: crucible-bot[bot] <299632118+crucible-bot[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [53bbcf1](https://github.com/vllm-project/vllm/commit/53bbcf18aba2da8d7a0853e3b1d5aae401e757a5)

- **作者**: Kiran Thumma
- **时间**: 2026-12-08T22:01:09Z
- **提交信息**: [ROCm][Build] Install device code through the device-<arch> extras in one pip install (#67573)

Signed-off-by: Kiran Thumma <167153338+kiran-thumma@users.noreply.github.com>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [70d00f8](https://github.com/vllm-project/vllm/commit/70d00f8b312e253093c9dfde9c6d8d389e97b462)

- **作者**: Misha Goin
- **时间**: 2026-12-08T21:30:47Z
- **提交信息**: [Refactor][Quantization] Split FP8 and int8 linear kernels into fp8/ and int8/, drop ScaledMM names (#68505)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [31e1946](https://github.com/vllm-project/vllm/commit/31e19466055f1fdc4d45d353e74342c26d8daf2d)

- **作者**: Itay Etelis
- **时间**: 2026-12-08T21:29:24Z
- **提交信息**: [FT] Pause healthy engines for recovery (#65200)

Signed-off-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>

### [1338105](https://github.com/vllm-project/vllm/commit/1338105843fc8baa2c199bf9af49f16cd73f0ce0)

- **作者**: Lingbou
- **时间**: 2026-12-08T21:28:36Z
- **提交信息**: [Bugfix][Distributed] Prevent rendezvous hang in stateless DP on port collision (#61049) (#61102)

Signed-off-by: Xingqiu Xu <hilbertanjou83@gmail.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: Itay Alroy <ialroy@nvidia.com>

### [1c22d81](https://github.com/vllm-project/vllm/commit/1c22d8158a320223d77314a07aeb12a764c6c49e)

- **作者**: Chinmay-Kulkarni-AMD
- **时间**: 2026-12-08T21:16:00Z
- **提交信息**: [ZenCPU][CI] Re-land the zen5 CPU tests as optional steps (#69834)

Signed-off-by: Chinmay Kulkarni <Chinmay.Kulkarni@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [0b7e4fe](https://github.com/vllm-project/vllm/commit/0b7e4fefc40b01820cbad52a32e0f05f31c7ebee)

- **作者**: gtkrish85
- **时间**: 2026-12-08T21:10:49Z
- **提交信息**: [Chore] Burn down the ty baseline: Phase 1, PR 1 (Cleanups) (#72653)

Signed-off-by: gtkrish85 <krishnamoorthy.gt@gmail.com>
Signed-off-by: Krishnamoorthy <krishnamoorthy.gt@gmail.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [168833e](https://github.com/vllm-project/vllm/commit/168833ef852b30f3538f66f1fe6db8e7be633713)

- **作者**: dev-jin
- **时间**: 2026-12-08T20:50:44Z
- **提交信息**: [CI][Test] Run the multimodal root tests that no job selects (#71081)

Signed-off-by: Jin Chun <developer@jinchun.ca>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3a1f132](https://github.com/vllm-project/vllm/commit/3a1f13268eddff3c4b029b2894df2fc497b845b8)

- **作者**: John Calderon
- **时间**: 2026-12-08T20:33:21Z
- **提交信息**: [CI/Build] Drop nixl-cu12 from CUDA 13 release images; verify KV connectors on aarch64/nightly images (#71639)

Signed-off-by: John Calderon <jcalderon@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>

### [42a82be](https://github.com/vllm-project/vllm/commit/42a82be1d783f37921c9f0101e0479314fb930df)

- **作者**: czhu-cohere
- **时间**: 2026-12-08T20:29:46Z
- **提交信息**: [Bugfix][Batch Invariance] Keep the sampler's FP32 logits copy contiguous (#72565)

Signed-off-by: Conway Zhu <conway.zhu@cohere.com>
Co-authored-by: North Code <noreply@cohere.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [acc9667](https://github.com/vllm-project/vllm/commit/acc9667300d0200b23d3b69f83050b46e6b3f120)

- **作者**: stefankoncarevic
- **时间**: 2026-12-08T20:12:11Z
- **提交信息**: [ROCm] Drop the block-table wipe now that AITER bounds its page gather (#72867)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [1802262](https://github.com/vllm-project/vllm/commit/1802262d3342b58d83940e1595a35c366301c670)

- **作者**: Aarushi Jain
- **时间**: 2026-12-08T19:49:35Z
- **提交信息**: [ROCm][CI] Give the R9700 GPQA steps their own config so the server starts (#72852)

Signed-off-by: aarushjain29 <aarushi.jain2@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2603341](https://github.com/vllm-project/vllm/commit/2603341622d91d3af8d12fddc5ce127f1936fb3e)

- **作者**: Bandham Manikanta
- **时间**: 2026-12-08T19:44:53Z
- **提交信息**: [MRV2][Sampler] Warm up seeded native top-k/top-p without PP deadlock (#54425, #62129) (#54630)

Signed-off-by: Manikanta Bandham <bandhammanikanta@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [17bcbd3](https://github.com/vllm-project/vllm/commit/17bcbd30e4157d9fafdcc448f112b1a9cdc7510d)

- **作者**: Almog Tavor
- **时间**: 2026-12-08T19:24:30Z
- **提交信息**: [Bugfix] Exclude the compilation peak from memory profiling (#54209)

Signed-off-by: almogtavor <almogtavor@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [04e567b](https://github.com/vllm-project/vllm/commit/04e567badea97c485316d8a1bfd97fea0138419c)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-08T18:16:13Z
- **提交信息**: [ROCm][Quantization] Run compressed-tensors MXFP4A16 checkpoints weight-only on ROCm (#72165)

Signed-off-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [087f3bf](https://github.com/vllm-project/vllm/commit/087f3bfe386780135d897e384d2fdfe70ac3ff0d)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-08T18:15:29Z
- **提交信息**: [ROCm][Tests] Harden the DSv41 decode kernel tests and run them on MI355 (#72155)

Signed-off-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [8d4732c](https://github.com/vllm-project/vllm/commit/8d4732c9a189645536ebb22b08f17b3937a4e0da)

- **作者**: sssqqeer
- **时间**: 2026-12-08T17:09:27Z
- **提交信息**: [KV Offload] Make OffloadingEvent serializable without ReqContext (#70047)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [453d8e4](https://github.com/vllm-project/vllm/commit/453d8e439d1cd09275627ceb638cb4184e875370)

- **作者**: Hemant Kumar
- **时间**: 2026-12-08T17:08:57Z
- **提交信息**: [Bugfix][KV Offload] Descend past ineligible shared T1 chunks in ARC (#72778)

Signed-off-by: Hemant <heman10x@gmail.com>
Co-authored-by: Gemini <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bcf33c0](https://github.com/vllm-project/vllm/commit/bcf33c0fe2389ad9ad19033a0d3a6a99e1d45e90)

- **作者**: Harry Mellor
- **时间**: 2026-12-08T17:01:16Z
- **提交信息**: [CI] Bump Transformers version to 5.26.0 (#71824)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5799338](https://github.com/vllm-project/vllm/commit/5799338f25e53178765f3878425e29b81eedd6ad)

- **作者**: sssqqeer
- **时间**: 2026-12-08T16:47:23Z
- **提交信息**: [KV Offload] Honor cpu.invalidate hints in the CPU offloading tier (#71189)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a55135a](https://github.com/vllm-project/vllm/commit/a55135a69929eb94a2d0ee16774e369d8674b285)

- **作者**: Ankit Raj
- **时间**: 2026-12-08T16:45:34Z
- **提交信息**: [Bugfix][KV Offload] Direct FS: forget failed loads and require every rank's file (#72259)

Signed-off-by: Ankit1478 <119005879+Ankit1478@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5446a98](https://github.com/vllm-project/vllm/commit/5446a98511cc1a4c75cf48984d865291c44ee403)

- **作者**: Sherif Waly
- **时间**: 2026-12-08T16:43:29Z
- **提交信息**: [Bugfix][ToolParser] Deduplicate Kimi K3 tool arguments (#71657)

Signed-off-by: Sherif Waly <sherif.waly@mistral.ai>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [e1917a5](https://github.com/vllm-project/vllm/commit/e1917a5ebdfecc581fd5b8384e6a41bd9853b68d)

- **作者**: linitra24
- **时间**: 2026-12-08T16:33:03Z
- **提交信息**: [Bugfix][LoRA] Honor target modules when selecting MoE backends (#72762)

Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [05a3e0e](https://github.com/vllm-project/vllm/commit/05a3e0ef245f1fcea2514a23544726722d639a7b)

- **作者**: linitra24
- **时间**: 2026-12-08T16:32:38Z
- **提交信息**: [LoRA] Consolidate startup compatibility checks in LoRAConfig (#72405)

Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [2d281d1](https://github.com/vllm-project/vllm/commit/2d281d11161f16ef3fcaf9bc4df5f9d1d2cf48fc)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-08T16:29:43Z
- **提交信息**: [Bugfix][Spec Decode] Build FULL-replay draft metadata for the captured max_seq_len (#71416)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [917ce22](https://github.com/vllm-project/vllm/commit/917ce22b5a952dbe251c74f104f2e363edba5d7e)

- **作者**: Tan Pin Siang
- **时间**: 2026-12-08T16:19:50Z
- **提交信息**: [Bugfix][ROCm] Stop forcing legacy HSA IPC in ROCm images (#72701)

Signed-off-by: Tan Pin Siang <tanpinsiang@gmail.com>
Co-authored-by: Li <chuali@amd.com>

### [ee5ed66](https://github.com/vllm-project/vllm/commit/ee5ed66ae651d33488778b425c145de42c9e8d4c)

- **作者**: Martin Hickey
- **时间**: 2026-12-08T16:07:14Z
- **提交信息**: [Rust Frontend] Forward structured outputs and stream_interval in GrpcLlm (#71624)

Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [130bbe3](https://github.com/vllm-project/vllm/commit/130bbe3e4d1c9fc0b8c9df8e62b9dfd679c28088)

- **作者**: djramic
- **时间**: 2026-12-08T15:37:07Z
- **提交信息**: [ROCm] Lower the extensible KV cache margin floor back to 2 GiB (#69471)

Signed-off-by: Djordje Ramic <djoramic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [f19f681](https://github.com/vllm-project/vllm/commit/f19f6812a9e6d7b2d7135f8fc5559855d6864600)

- **作者**: Bugen Zhao
- **时间**: 2026-12-08T15:18:34Z
- **提交信息**: [CI][Rust Frontend] Run more Python server tests against the Rust frontend (#71534)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cf992d9](https://github.com/vllm-project/vllm/commit/cf992d92d6388986c3e66a29cc6cb00dbde9c8fe)

- **作者**: John Calderon
- **时间**: 2026-12-08T15:16:53Z
- **提交信息**: [Bugfix] Fix DeepEP JIT kernel loading with CUDA 13.5 (#70393)

Signed-off-by: John Calderon <jcalderon@nvidia.com>

### [3d9a9d2](https://github.com/vllm-project/vllm/commit/3d9a9d2735c2bef4844391f6ba746a468df79484)

- **作者**: Elvir Crnčević
- **时间**: 2026-12-08T15:16:00Z
- **提交信息**: [Bugfix] Fix NUMA bindings for external-LB child servers (#71886)

Signed-off-by: Elvir Crncevic <elvircrn@gmail.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>

### [05574f8](https://github.com/vllm-project/vllm/commit/05574f85bfc35d44f0a0652285bb81c396930c1d)

- **作者**: akii96
- **时间**: 2026-12-08T14:43:17Z
- **提交信息**: [ROCm][Step5] Give the CSA prefill indexer its own ROCm kernel, with native fnuz FP8 MFMA on gfx942 (#65410)

Signed-off-by: Aakif Nawaz <aakif.nawaz@amd.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>

### [75b6ad6](https://github.com/vllm-project/vllm/commit/75b6ad67b2ec6247dfc22620ec63f257caceade6)

- **作者**: Fadi Arafeh
- **时间**: 2026-12-08T14:28:51Z
- **提交信息**: [CI] Amend Automatic CPU labels (#72504)

Signed-off-by: Fadi Arafeh <fadi.arafeh@arm.com>

### [4d9d33e](https://github.com/vllm-project/vllm/commit/4d9d33efaf179c85491a8785c8b37118d0c2b4c5)

- **作者**: xiaowen-hbw
- **时间**: 2026-12-08T14:23:09Z
- **提交信息**: [Perf][MoE] Add tuned FP8 [32,32] fused_moe configs for H20-3e and RTX PRO 5000 (Qwen3.8-Flash-Next TP4) (#72775)

Signed-off-by: hebowen <hebowen@alibaba-inc.com>
Co-authored-by: hebowen <hebowen@alibaba-inc.com>
Co-authored-by: Antigravity <noreply@google.com>

### [5bb1622](https://github.com/vllm-project/vllm/commit/5bb1622d6187db095698fa48fafaedc926340a1a)

- **作者**: Kirill Bilchenko
- **时间**: 2026-12-08T14:17:59Z
- **提交信息**: [Spec Decode] Enable adaptive verification for FlashInferMLASparseSM120Backend (#72500)

### [26b6983](https://github.com/vllm-project/vllm/commit/26b69837e5a0b0b21d89ea036f596d2276e897c2)

- **作者**: lkhun9311
- **时间**: 2026-12-08T14:16:02Z
- **提交信息**: [Bugfix][KV Connector] Finish HF3FS saves of preempted requests before reuse (#69271)

Signed-off-by: lkhun9311 <96328441+lkhun9311@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ef3d773](https://github.com/vllm-project/vllm/commit/ef3d77311ce0d582affe39b13546253b88b0ac79)

- **作者**: milesial
- **时间**: 2026-12-08T13:59:17Z
- **提交信息**: [Model] Nemotron Shortcut: EVS video token pruning for frames and tubelets (#69772)

Signed-off-by: Alexandre Milesi <milesial@users.noreply.github.com>
Signed-off-by: milesial <milesial@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4b4f92c](https://github.com/vllm-project/vllm/commit/4b4f92cb994d0c89f8341ddcc006ec7d9ef31a1c)

- **作者**: Netanel Haber
- **时间**: 2026-12-08T13:52:39Z
- **提交信息**: [Bugfix][Model] SDSA: fix the MTP head's union prefill masks (#72514)

Signed-off-by: Netanel Haber <nhaber@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0d3ed24](https://github.com/vllm-project/vllm/commit/0d3ed249d56c2147455f58a1038d1dba39d4d0d2)

- **作者**: linxi
- **时间**: 2026-12-08T13:40:08Z
- **提交信息**: [Bugfix][KV Connector] Disable sync loads for Mamba models in OffloadingConnector (#72696)

Signed-off-by: ShengXin Chen <116082594+linxiLIFE@users.noreply.github.com>
Signed-off-by: linxi <116082594+linxiLIFE@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fcb9846](https://github.com/vllm-project/vllm/commit/fcb9846571400236f60b08e9ce876dd0aaee5df8)

- **作者**: Or Ozeri
- **时间**: 2026-12-08T13:39:09Z
- **提交信息**: [Docs][KV Offload] Add component-role and code-principle guides (#72395)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [869ecfd](https://github.com/vllm-project/vllm/commit/869ecfde924209b0a344f0abbed0e5724f0cda42)

- **作者**: Yih-Dar
- **时间**: 2026-12-08T13:34:52Z
- **提交信息**: [Bugfix][Multimodal] Qwen3-VL dummy video and GLM4.1V test: count padded frames in the transformers video budget (#71561)

Signed-off-by: ydshieh <ydshieh@users.noreply.github.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: ydshieh <ydshieh@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [8bef933](https://github.com/vllm-project/vllm/commit/8bef93323b2440d18fcc7bbd7cfb8b6f63050761)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-08T13:03:17Z
- **提交信息**: [CI][ROCm] Run the MI300 DPX groups broken by #71717 on MI300 (#72791)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [a3790f5](https://github.com/vllm-project/vllm/commit/a3790f520de4785c9f9e593afb372f15f76c6df8)

- **作者**: Tony Lin
- **时间**: 2026-12-08T12:35:48Z
- **提交信息**: [CI] Fix Kimi Linear generation test hang after CPU thread-pool initialization (#72794)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [33fcfc6](https://github.com/vllm-project/vllm/commit/33fcfc6d2237a3add4d449ca7d9324e0d1ffc4fe)

- **作者**: Jee Jee Li
- **时间**: 2026-12-08T12:31:34Z
- **提交信息**: [Perf][Model] Ergo: NVIDIA specialized decode (#72238)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d26baa6](https://github.com/vllm-project/vllm/commit/d26baa6e90c1f6700160c99d116f93f3351b42e4)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-08T12:27:49Z
- **提交信息**: [Rust Frontend] Support media domain and local path allow-lists (#72506)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [eb95044](https://github.com/vllm-project/vllm/commit/eb9504410e3ec5adcae3a418e30089917beadf44)

- **作者**: Artur Fierka
- **时间**: 2026-12-08T12:20:54Z
- **提交信息**: [XPU][Qwen4] NVFP4 KV cache, BLOCK_N 8 QSA launch config, pinned PLE and bf16 KV fixes, kernel tests (#71939)

Signed-off-by: Artur Fierka <artur.fierka@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mike Garuccio <3801085+mgaruccio@users.noreply.github.com>
Co-authored-by: duncanmcqueen <206344294+duncanmcqueen@users.noreply.github.com>
Co-authored-by: KeesVeugen <5656531+KeesVeugen@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [36b0fd4](https://github.com/vllm-project/vllm/commit/36b0fd4d9409bb0c50543d19bd2a5f0c0dc36a7a)

- **作者**: Oxana Korzh
- **时间**: 2026-12-08T11:45:26Z
- **提交信息**: [ROCm][Bugfix][DSv4.1] Keep the amd_kernels indexer route's skip_decode within its own call (#72621)

### [def26c7](https://github.com/vllm-project/vllm/commit/def26c70c960bcff1c17c49742a76d9e6eb97f28)

- **作者**: Hexiang Wang
- **时间**: 2026-12-08T11:37:03Z
- **提交信息**: [Bugfix][KV Connector][Mooncake] Raise the ZMQ socket limit so many concurrent KV pulls don't fail with EMFILE (#72215)

### [dc0702a](https://github.com/vllm-project/vllm/commit/dc0702a0459636bc09e243e5212f67c8cc707939)

- **作者**: Yifei Wang
- **时间**: 2026-12-08T11:06:40Z
- **提交信息**: [Bugfix][KV Connector] Fix handshake metadata key collision across PCP ranks (#67329)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d81a40f](https://github.com/vllm-project/vllm/commit/d81a40fe7403d8d8a04dc5d1d08df4c6c5e1eb24)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-08T10:50:34Z
- **提交信息**: [Rust Frontend] Serve /v1/responses/render (#72236)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fce0986](https://github.com/vllm-project/vllm/commit/fce098680c0ee62b132f460a4f6f8f24615905a7)

- **作者**: Isotr0py
- **时间**: 2026-12-08T10:25:33Z
- **提交信息**: [3/4][Rust Frontend] Skip media fetch and decode on shm mm cache hits (#70942)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Jan Kwieciński <153385549+Jankwi@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d257f5e](https://github.com/vllm-project/vllm/commit/d257f5e0550b603eb5fadce9e8f389445a70a0ce)

- **作者**: Ylean
- **时间**: 2026-12-08T10:23:41Z
- **提交信息**: [Bugfix][Multimodal] Bound async media fetches by the same total deadline as sync (#72732)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Signed-off-by: Isotr0py <2037008807@qq.com>
Co-authored-by: Isotr0py <2037008807@qq.com>

### [34de7d2](https://github.com/vllm-project/vllm/commit/34de7d270d2cb7a68728ed7adbf94529ef16e8f5)

- **作者**: Krishnakumar R (KK)
- **时间**: 2026-12-08T10:19:59Z
- **提交信息**: [KV Offload][Tiering] Add Azure Blob backend to object storage tier (#71646)

Signed-off-by: Krishnakumar R (KK) <65895020+kk-src@users.noreply.github.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [40eb744](https://github.com/vllm-project/vllm/commit/40eb744fbb24ae4c6f17edc5d0b3be46509decbf)

- **作者**: Ziyang Ma
- **时间**: 2026-12-08T09:34:58Z
- **提交信息**: [XPU][CI/Release] Remove find-links for vllm-xpu-kernels (#71720)

Signed-off-by: RyanMa29 <ziyang.ma@intel.com>
Signed-off-by: Ziyang Ma <ziyang.ma@intel.com>

### [b09bc47](https://github.com/vllm-project/vllm/commit/b09bc47aab579fd75c33e0a331f8c68e15b0c415)

- **作者**: Harry Mellor
- **时间**: 2026-12-08T09:30:51Z
- **提交信息**: [Model] Count Qwen3-VL video patches with the HF video processor (#71853)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [18c1a4a](https://github.com/vllm-project/vllm/commit/18c1a4a8bca40ff529d80f2a2e0f41565aeeee9a)

- **作者**: Hemant Kumar
- **时间**: 2026-12-08T09:29:55Z
- **提交信息**: [Bugfix][Rust Frontend] Default omitted repetition_detection fields (#71714)

Signed-off-by: Hemant <heman10x@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f038c5c](https://github.com/vllm-project/vllm/commit/f038c5c4d993ba38e102c50ae782a9e18f22ca16)

- **作者**: Jee Jee Li
- **时间**: 2026-12-08T08:49:18Z
- **提交信息**: [Kernel] Update DeepGEMM commit (#72654)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [3f4d556](https://github.com/vllm-project/vllm/commit/3f4d556f21415e8827e5d2766c52d880fdc6b430)

- **作者**: Vaibhav Tripathi
- **时间**: 2026-12-08T08:48:06Z
- **提交信息**: [Bugfix][Rust Frontend] Replay the assistant refusal field in chat history (#72228)

Signed-off-by: Vaibhavtripathi7 <vaibhavtripathi2020@outlook.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [de4be63](https://github.com/vllm-project/vllm/commit/de4be6302f25130aa34e827ca5a354f4a4d2b32a)

- **作者**: Bugen Zhao
- **时间**: 2026-12-08T08:47:13Z
- **提交信息**: [Rust Frontend][EPD] Token-level EPD handoff over gRPC Generate (#68713)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [25ab0b4](https://github.com/vllm-project/vllm/commit/25ab0b46ddf58ec87b76904d123aaae9f6b6564b)

- **作者**: Reid
- **时间**: 2026-12-08T08:46:14Z
- **提交信息**: [Rust Frontend] Support output logging for /v1/responses (#72379)

Signed-off-by: reidliu41 <reid201711@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d40e7e8](https://github.com/vllm-project/vllm/commit/d40e7e8722c94a879a99ef06caed73ca812684ad)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-08T08:45:35Z
- **提交信息**: [Rust Frontend] Strip Claude Code billing header from system messages (#71828)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2b4f371](https://github.com/vllm-project/vllm/commit/2b4f371e76db0f904df244c4673e7cce3c60fc28)

- **作者**: Hemant Kumar
- **时间**: 2026-12-08T08:44:41Z
- **提交信息**: [Rust Frontend] Accept null disable_parallel_tool_use on /v1/messages (#71713)

Signed-off-by: Hemant <heman10x@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0bd5e55](https://github.com/vllm-project/vllm/commit/0bd5e55eee76c92ef803d649099f3d21d7311e25)

- **作者**: Hemant Kumar
- **时间**: 2026-12-08T08:44:05Z
- **提交信息**: [Bugfix][Rust Frontend] Preserve decode options on /v1/*/render (#72564)

Signed-off-by: Hemant <heman10x@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [61d671c](https://github.com/vllm-project/vllm/commit/61d671c256906b4d79a499d0746b386f098a1c6b)

- **作者**: Wentao Ye
- **时间**: 2026-12-08T08:41:51Z
- **提交信息**: [GLM 5.3 Flash Perf] Support hopper fp8 latency specialized kernel, 30% E2E Throughput Improvement (#72496)

Co-authored-by: vllm-agent <claw@inferact.ai>

### [67fc819](https://github.com/vllm-project/vllm/commit/67fc81930318a1e2042c52d0fd09fadd659956b6)

- **作者**: Xinyu Chen
- **时间**: 2026-12-08T08:33:49Z
- **提交信息**: [XPU][Attention] Add XPU_ATTN backend (#69588)

Signed-off-by: Xinyu Chen <xinyu1.chen@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4aa07cd](https://github.com/vllm-project/vllm/commit/4aa07cdaecb53e9ea1d6a85eb942bda179db686d)

- **作者**: Aaron Cheng
- **时间**: 2026-12-08T08:23:07Z
- **提交信息**: [Rust Frontend] Support beam search (use_beam_search, length_penalty) (#64862)

Signed-off-by: Aaron Cheng <aircondi5@gmail.com>
Signed-off-by: Dylan Chen <dylan@inferact.ai>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>

### [d0a1039](https://github.com/vllm-project/vllm/commit/d0a10399e5c9e8252dd24dc5e0bf2596d6cf647a)

- **作者**: Jee Jee Li
- **时间**: 2026-12-08T08:15:37Z
- **提交信息**: [MISC] Enable nightly Docker and registry tests for MiniCPM5-15B-A2.5B (#72706)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [43d8e6f](https://github.com/vllm-project/vllm/commit/43d8e6f21f8f106e920c74451c6fbebe499cf5b9)

- **作者**: Li, Jiang
- **时间**: 2026-12-08T08:13:44Z
- **提交信息**: [CPU] Support compressed-tensors W8A16 FP8 and MXFP4 W4A16 on CPU (#72418)

Signed-off-by: jiang1.li <jiang1.li@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a02fdf5](https://github.com/vllm-project/vllm/commit/a02fdf5667ebe34a6f1ae3886fee2a7e573cb8b7)

- **作者**: Li, Jiang
- **时间**: 2026-12-08T08:13:06Z
- **提交信息**: [CPU][Sampler] Exact C++ top-k/top-p kernel for x86 (#70150)

Signed-off-by: jiang1.li <jiang1.li@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4fe6dfb](https://github.com/vllm-project/vllm/commit/4fe6dfb8f0f1fd5f941c1cff51d77927fc94e461)

- **作者**: Zheng Gong
- **时间**: 2026-12-08T08:00:12Z
- **提交信息**: [ROCm][Perf][DSv4.1] Mono: tuned K1/K2 for every compress ratio at TP2 (#68124)

Signed-off-by: Zheng Gong <zgong@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [d817aa2](https://github.com/vllm-project/vllm/commit/d817aa21aa81bca7f0fd12b1d961df1d59317261)

- **作者**: Yogaraj Alamenda
- **时间**: 2026-12-08T07:59:11Z
- **提交信息**: [Recipe] Add Qwen recipes with IAXL KVShrink support (#65687)

Signed-off-by: Yogaraj Alamenda <yogaraj.alamenda@intel.com>
Co-authored-by: Copilot <175728472+Copilot@users.noreply.github.com>

### [5cff913](https://github.com/vllm-project/vllm/commit/5cff9138becafbcb3435f7564c321d082dfc37bf)

- **作者**: Bugen Zhao
- **时间**: 2026-12-08T07:30:43Z
- **提交信息**: [Rust Frontend] Add `vllm-rs frontend --dry-run` to check whether the frontend can serve a configuration (#72400)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b1d86f8](https://github.com/vllm-project/vllm/commit/b1d86f817783a37d856f66bc4365075e455630ca)

- **作者**: Bugen Zhao
- **时间**: 2026-12-08T07:30:43Z
- **提交信息**: [Rust Frontend] Name `--args-json` rejections as the user set them, and take logging out of it (#72399)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [26cabc8](https://github.com/vllm-project/vllm/commit/26cabc89c2cd575c12156fb4b4bc8fc436e91d02)

- **作者**: TongLiu678
- **时间**: 2026-12-08T07:19:33Z
- **提交信息**: [Bugfix][KV Offload] Record partial-tail and bridge event residency on HIT_PENDING (#72419)

Signed-off-by: Tong Liu <tongliu6556@gmail.com>
Co-authored-by: Tong Liu <tongliu6556@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e18abae](https://github.com/vllm-project/vllm/commit/e18abae0783b6484e1ad53f69a491bcee5bf4277)

- **作者**: Johnson
- **时间**: 2026-12-08T07:18:43Z
- **提交信息**: [CI] Fix ty failure on MultiModalConfig kwargs in ModelConfig (#72684)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>

### [cc5391e](https://github.com/vllm-project/vllm/commit/cc5391ef5811f1f7efe7629a073b7f995bc43739)

- **作者**: 王金旭
- **时间**: 2026-12-08T06:27:06Z
- **提交信息**: [Refactor][PCP] Replace hardcoded sparse MLA CUDA graph allowlist with layer capability (#72486)

Signed-off-by: wjinxu <105263726+wjinxu@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [786ee51](https://github.com/vllm-project/vllm/commit/786ee51675937dce157c0d9bc0b81d93bd0eb97f)

- **作者**: Yicong Wang
- **时间**: 2026-12-08T06:26:32Z
- **提交信息**: [Feature][PCP] Enable multimodal PCP for Kimi-VL and Kimi-K2.5/K2.6 (#71552)

Signed-off-by: wangyicong <wangyicong@bytedance.com>
Co-authored-by: Codex <codex@openai.com>

### [0f5452d](https://github.com/vllm-project/vllm/commit/0f5452dd0c3068dc72335336a302454629382bba)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-08T06:18:26Z
- **提交信息**: [Perf][LoRA] Clear variable-slice LoRA slots once (#72360)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6a98006](https://github.com/vllm-project/vllm/commit/6a9800614abc0382c63f4dc58b58d1dddb534890)

- **作者**: Tony Lin
- **时间**: 2026-12-08T06:17:43Z
- **提交信息**: [Kimi-Linear/K3][XPU] Isolate Kimi implementations from ROCm (#71469)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f07ca06](https://github.com/vllm-project/vllm/commit/f07ca06331e194be6b7ef56504f38a0f258535ee)

- **作者**: Arpit Rawat
- **时间**: 2026-12-08T05:16:28Z
- **提交信息**: [Perf][Inkling2] Use head-tail block distribution and _tanh_approx in _blend_rms_norm_kernel (2-3% E2E gains on Inkling2 Mini on B200) (#71920)

Signed-off-by: Arpit Rawat <arpitrawat0404@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b54c779](https://github.com/vllm-project/vllm/commit/b54c779b37790b38e34cbef70831eb5c1df1e553)

- **作者**: Yizhou
- **时间**: 2026-12-08T04:49:13Z
- **提交信息**: [Feature][KV Connector][Mooncake] Add opt-in layerwise KV transfer (#65613)

Signed-off-by: Yizhou <136800916+yiz-liu@users.noreply.github.com>
Signed-off-by: nwpu-zxr <978074293@qq.com>
Co-authored-by: nwpu-zxr <978074293@qq.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: weijinqian0 <1184188277@qq.com>

### [ec3d17c](https://github.com/vllm-project/vllm/commit/ec3d17cbb9d71e03a1ecf284392c59d97d1011e5)

- **作者**: Thien Tran
- **时间**: 2026-12-08T04:25:07Z
- **提交信息**: [Perf][Ergo] Fuse strict thinking logits processor into a single Triton kernel (#72412)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [16ef422](https://github.com/vllm-project/vllm/commit/16ef4223f64fa0c48f4daae76903bbf15ec67d67)

- **作者**: Harry Huang
- **时间**: 2026-12-08T04:13:32Z
- **提交信息**: [Core][Spec Decode] Allow prefill nodes to skip Mamba speculative blocks (#70829)

Signed-off-by: huanghaoyan.hhy <huanghaoyan.hhy@alibaba-inc.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Antigravity <noreply@google.com>

### [03fe760](https://github.com/vllm-project/vllm/commit/03fe7609f02ed90a94d9c1be02f5db821c80a109)

- **作者**: Martin Hickey
- **时间**: 2026-12-08T04:04:01Z
- **提交信息**: [Frontend] Expose canonical KV cache group metadata (#48121)

Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [34f5ee5](https://github.com/vllm-project/vllm/commit/34f5ee5388df8621382f3204ff86bc73d8bac83a)

- **作者**: xiangdong
- **时间**: 2026-12-08T04:02:48Z
- **提交信息**: [XPU][CI] Add more case in Intel GPU nightly test (#72179)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>

### [d542fec](https://github.com/vllm-project/vllm/commit/d542fec1b26051748544c3f6e940cf166d10dff7)

- **作者**: Nils Matteson
- **时间**: 2026-12-08T03:57:39Z
- **提交信息**: [Config] Skip compiler source hashing when compilation is disabled (#69748)

Signed-off-by: Nils Matteson <nils@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [aa6565e](https://github.com/vllm-project/vllm/commit/aa6565ef4fe17a7e2436d896df68fe85a3e414bb)

- **作者**: Yarikama
- **时间**: 2026-12-08T03:57:18Z
- **提交信息**: [Bugfix][Multimodal] Treat non-positive fps as unset for video/jpeg and the GLM-GA loader (#69453)

Signed-off-by: yarikama <amaki30226@gmail.com>

### [43315b3](https://github.com/vllm-project/vllm/commit/43315b3408c824e72fa42b3dd6ed13cd06635ec4)

- **作者**: linitra24
- **时间**: 2026-12-08T03:45:29Z
- **提交信息**: [LoRA][Perf] Use grouped LoRA for DeepSeek-V4 wo_a (#71819)

Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [ed3a521](https://github.com/vllm-project/vllm/commit/ed3a5210ce1f64919b67fd3bb66c5fe6c70b9ea7)

- **作者**: YueshenZ
- **时间**: 2026-12-08T03:45:04Z
- **提交信息**: [Bugfix][LoRA] Fix adapter initialization for packed embeddings (#71177)

Signed-off-by: Shen <312058264+YueshenZ@users.noreply.github.com>
Co-authored-by: Shen <312058264+YueshenZ@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [230b807](https://github.com/vllm-project/vllm/commit/230b80709e362fe9a79311c6367dadb2906a1340)

- **作者**: waizuichougou
- **时间**: 2026-12-08T03:44:01Z
- **提交信息**: [Bugfix][LoRA] Fix embedding adapter routing for Transformers inputs (#71881)

Signed-off-by: waizuichougou <2082431897@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e2d392c](https://github.com/vllm-project/vllm/commit/e2d392cd288e6a608a1b91c774e2d2c4daf1d8ef)

- **作者**: Banghao Xu
- **时间**: 2026-12-08T03:43:38Z
- **提交信息**: [Bugfix][Multimodal][LoRA] Reject encoder CUDA graphs with tower/connector LoRA (#72066)

Signed-off-by: forward <xbh2002@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f3f8f01](https://github.com/vllm-project/vllm/commit/f3f8f016d7b1830127b03bf77dcc6294577a914a)

- **作者**: beanscrack
- **时间**: 2026-12-08T03:21:35Z
- **提交信息**: [Perf][Qwen4Exp] SM120 split-K plans for the fused HC down+SiLU kernel (#72560)

Signed-off-by: beanscrack <169484512+beanscrack@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fa6a195](https://github.com/vllm-project/vllm/commit/fa6a1956498449c5538507f955a48160ef9db456)

- **作者**: liuzhenwei
- **时间**: 2026-12-08T03:18:07Z
- **提交信息**: [XPU][CI] Mock is_xpu in SM120 flattened qlen test (#72584)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [eea6499](https://github.com/vllm-project/vllm/commit/eea64998523a0c507f080799a2476d5f75527519)

- **作者**: vorapolsiloai
- **时间**: 2026-12-08T03:07:24Z
- **提交信息**: [ROCm][Multimodal][MiniMax-M3, M3.1-Flash] FP8 ViT attention: opt-in AITER asm path for head_dim 80 (padded to 128); single-writer scale file (#64928)

Signed-off-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [db8f03f](https://github.com/vllm-project/vllm/commit/db8f03fe87c8e7a28b0e019d75fc0bc2f22448d9)

- **作者**: Josh Schell
- **时间**: 2026-12-08T03:01:42Z
- **提交信息**: [ROCm] Bump AITER to v0.1.31.post1 (#72322)

Signed-off-by: josh schell <josh.schell@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Andy Friedrich <afriedri@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [88d02a4](https://github.com/vllm-project/vllm/commit/88d02a4aaaced39f9b48300c768f5ebac6ad957f)

- **作者**: LDD19
- **时间**: 2026-12-08T02:57:37Z
- **提交信息**: [Perf][Qwen4Exp] Split-K Triton HC down+SiLU for decode batches on SM8x (#72080)

Signed-off-by: LDD19 <contact@liquidateme.me>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [712cd47](https://github.com/vllm-project/vllm/commit/712cd47af6c2c26f956fdc0677bba33ff1963bc9)

- **作者**: ChengYM
- **时间**: 2026-12-08T02:51:10Z
- **提交信息**: [KV Connector][UMBP] Support pipeline-parallel prefill producers (#68559)

Signed-off-by: ChengYM5685 <Yueming.Cheng@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4d2516d](https://github.com/vllm-project/vllm/commit/4d2516dab72579aef2c7d1f54da292c908516e9f)

- **作者**: ChengYM
- **时间**: 2026-12-08T02:50:58Z
- **提交信息**: [KV Connector][MoRIIO] Prefer the LBHNC KV cache layout for non-MLA models (#67863)

Signed-off-by: ChengYM5685 <Yueming.Cheng@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Claude <noreply@anthropic.com>

### [e099daf](https://github.com/vllm-project/vllm/commit/e099daf1601337fa66dde9a2bb3facb85e51f0ec)

- **作者**: ChengYM
- **时间**: 2026-12-08T02:50:27Z
- **提交信息**: [MORI] Run MORI EPv2 on Quark MXFP4 MoE models; stop passing the received-row count (#66733)

Signed-off-by: ChengYM5685 <Yueming.Cheng@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fb87fa1](https://github.com/vllm-project/vllm/commit/fb87fa1c265046b2dc29b92932a75c171536b398)

- **作者**: Jee Jee Li
- **时间**: 2026-12-08T02:49:33Z
- **提交信息**: [Perf][Model] Ergo: fuse QK-norm, RoPE and KV insert (#72370)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b57e6c4](https://github.com/vllm-project/vllm/commit/b57e6c4dfb6b6ecdb7358efb406ebf55f64bd2e9)

- **作者**: Bastian Hagedorn
- **时间**: 2026-12-08T02:44:14Z
- **提交信息**: [Bugfix][GDN] Order s_g_cu reads before the next chunk's stores in the CuteDSL O kernel (#72337)

Signed-off-by: Bastian Hagedorn <bhagedorn@nvidia.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Kimi Code <noreply@moonshot.ai>

### [6315699](https://github.com/vllm-project/vllm/commit/6315699291fc3d0b75b4d5ac0695bae5fb6d72b1)

- **作者**: Gyula Chinoradszki
- **时间**: 2026-12-08T02:39:39Z
- **提交信息**: [CI] Fix flaky encoder CUDA graph check in the Mooncake EC E2E test (#71880)

Signed-off-by: Gyula Chinoradszki <gchinora@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [544eea8](https://github.com/vllm-project/vllm/commit/544eea86633b12ae0f10230752d4b568c58cdcb4)

- **作者**: Nick Hill
- **时间**: 2026-12-08T02:38:54Z
- **提交信息**: [Docs] Require a Python without the frame-stack bug for performance work (#72543)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c8fb7d1](https://github.com/vllm-project/vllm/commit/c8fb7d12fc9b764cd1df72858e9a6063e9390bca)

- **作者**: Thien Tran
- **时间**: 2026-12-08T02:30:57Z
- **提交信息**: [Recipe] Qwen4-35B-A3B: support nightly wheels, NVFP4 K/V cache on DGX Spark (#72610)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [66b9129](https://github.com/vllm-project/vllm/commit/66b9129877aee2ce909616eb21080c9046ded6d0)

- **作者**: Sherif Waly
- **时间**: 2026-12-08T02:27:06Z
- **提交信息**: [Bugfix][MRV2] Honor DP CUDA graph agreement during redispatch (#72294)

Signed-off-by: Sherif Waly <sherif.waly@mistral.ai>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1b6097d](https://github.com/vllm-project/vllm/commit/1b6097dc52c5e386edc6739a2924b692b88229e7)

- **作者**: JartX
- **时间**: 2026-12-08T02:08:46Z
- **提交信息**: [Bugfix][ROCm] Octave KV: no scratch in RDNA decode kernels (gfx1151, ROCm 10), test it (#72230)

Signed-off-by: JartX <sagformas@epdcenter.es>
Signed-off-by: tjtanaa <tunjian.tan@embeddedllm.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: tjtanaa <tunjian.tan@embeddedllm.com>

### [3d9b063](https://github.com/vllm-project/vllm/commit/3d9b063e66ec3663435b3258ddfde93e073eec85)

- **作者**: linxi
- **时间**: 2026-12-08T01:49:08Z
- **提交信息**: [Bugfix][Core] Count the external-hit state block in Mamba's allocation predictor (#70743)

Signed-off-by: ShengXin Chen <116082594+linxiLIFE@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [783549b](https://github.com/vllm-project/vllm/commit/783549bd09f26690bb7aedc2968b3b303e12d965)

- **作者**: Nick Hill
- **时间**: 2026-12-08T01:47:52Z
- **提交信息**: [Perf] FlashInferMLA: skip FlashInfer's auto dispatch in eager decode calls (#72126)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [86e12b7](https://github.com/vllm-project/vllm/commit/86e12b7aa6e371fa4341624d0ee8320a09ebe9ef)

- **作者**: Nick Hill
- **时间**: 2026-12-08T01:47:39Z
- **提交信息**: [Perf] TritonMLA: allocate decode outputs with torch.empty (#72020)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [49042f1](https://github.com/vllm-project/vllm/commit/49042f1d19ba8091ec00172a8c5ef5a654b5dfba)

- **作者**: Nick Hill
- **时间**: 2026-12-08T01:47:09Z
- **提交信息**: [Perf][MRV2] Read grammar bitmasks over UVA (#71717)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Yiliu Dong <91178480+qianlihuang@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [92d2755](https://github.com/vllm-project/vllm/commit/92d275529675e74b3b9b12d25b2d4ce47fa8c6c6)

- **作者**: Aaron Hao
- **时间**: 2026-12-08T01:42:07Z
- **提交信息**: [Docs] Note that inproc trainers can pass an iterator to update_weights directly (#72562)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [52c991b](https://github.com/vllm-project/vllm/commit/52c991bb36283d6303f00d8cbea034c57d0eb0ab)

- **作者**: Yifei Wang
- **时间**: 2026-12-08T01:25:00Z
- **提交信息**: [PP] Send sequence-parallel shards between stages for DeepSeek-V3.2/V4/V4.1, MiniMax-M3 and Step5 (#72131)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Signed-off-by: simondanielsson <simon.danielsson99@hotmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: LostFox11 <LostFox11@163.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: simondanielsson <simon.danielsson99@hotmail.com>

### [bc6b89a](https://github.com/vllm-project/vllm/commit/bc6b89ad68217d7efa9e9a59631aebc1a04464a5)

- **作者**: Harry Mellor
- **时间**: 2026-12-08T01:03:44Z
- **提交信息**: [Misc] Raise the minimum Transformers version to 5.18.0 (#71846)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [716091d](https://github.com/vllm-project/vllm/commit/716091df5f0e99dc6e7631964bc9af4ac2f91220)

- **作者**: haic0
- **时间**: 2026-12-08T00:55:34Z
- **提交信息**: [Recipe][ROCm] Add Amazon-FMR/Ergo on AMD Instinct MI350X and MI355X (#71232)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f656ef9](https://github.com/vllm-project/vllm/commit/f656ef94f37511bfa8613bb34e036bce2f78477c)

- **作者**: Roydon Sequeira
- **时间**: 2026-12-08T00:32:07Z
- **提交信息**: [Bugfix][Frontend] Keep special tokens when truncating from an explicit side (#61363)

Signed-off-by: Roydon Sequeira <136970995+roydonsequeira@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6329e83](https://github.com/vllm-project/vllm/commit/6329e83d43423dde472e33ddee705f77a4c02c04)

- **作者**: Wentao Ye
- **时间**: 2026-12-08T00:21:03Z
- **提交信息**: [CI Bug] Fix multuple ci `ty` error (#72494)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f2cbd74](https://github.com/vllm-project/vllm/commit/f2cbd7426754449c2e6949458821e4f6a1834ea0)

- **作者**: Guancheng Fu
- **时间**: 2026-12-08T00:11:12Z
- **提交信息**: [XPU][Attention] Enable per-sequence causal masking with FA2 (#57747)

Signed-off-by: Guancheng Fu <guancheng.fu@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>

### [9b97235](https://github.com/vllm-project/vllm/commit/9b9723511fb83fc29c0ed3b76bdd6e02770cb46b)

- **作者**: Ryan Rock
- **时间**: 2026-12-08T00:03:46Z
- **提交信息**: [Bugfix][Bench] Fix spurious graph_vs_eager at TP>1 with custom all-reduce (#72570)

Signed-off-by: Ryan Rock <ryan.rock@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [353cd1d](https://github.com/vllm-project/vllm/commit/353cd1da892febb63331415c4c1f1acc1e4aa654)

- **作者**: fxmarty-amd
- **时间**: 2026-12-08T00:02:16Z
- **提交信息**: [ROCm] Support `nvfp4_per_token` quantization on MI350, used by default for `MiniMaxAI/MiniMaxM3.1-Flash` (#70882)

Signed-off-by: Felix Marty <Felix.Marty@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-09
**监控日期**: 2026-12-08
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8226
- **最后更新**: 2026-12-09T06:10:46Z

## 提交统计

- **昨日提交总数**: 32
- **提交者数量**: 24
- **主要提交者**: DarkMatter, Sheng GAO, Minsub Lee (Matt)

## AI分析总结

# vllm-omni 昨日提交分析（32条）

## 1. 主要更新类型

- **Bug修复**：约9条，占比最高，集中在TTS、扩散模型和调度器
- **CI/构建**：约8条，测试调度与基准测试流水线优化
- **性能优化**：约5条，涉及Qwen3-Omni、MiniMax-H3、MiniCPM-o
- **硬件支持**：约4条，覆盖MUSA、Ascend、Intel XPU
- **功能新增**：3-4条，包括执行摘要日志、Vidu S3管线
- **模型支持**：新增Vidu S3 Avatar/Editing管线、MiniCPM-o duplex

## 2. 关键变更点及与项目方向的关系

- **多模态服务核心强化**：Ming-3.0-TTS、Qwen3-Omni TTS、MiniMax-H3图像/视频的多个bugfix与性能优化，直接服务于README中"easy, fast, cheap omni-modality serving"的定位
- **异构硬件生态扩展**：MUSA S5000、Ascend（MindIE-SD稀疏注意力）、Intel XPU（FastH3 VSA）三条硬件线并行推进，体现跨平台部署战略
- **调度与执行架构演进**：磁盘后端成为组件声明能力、扩散runner的step等待/恢复调度、seeded-request调度隔离改为显式opt-in，属于核心框架的渐进式重构
- **实时/流式能力**：Hy-SimulMT流式会话契约、duplex编码器、实时基准ACK修复，强化低延迟交互场景

## 3. 对项目的影响和潜在意义

- 大量bugfix（参考音频左填充、TTS基准元数据、CUDA OOM重试）提升生产环境稳定性，降低用户使用门槛
- CI优化（weekly化慢测试、PR评论触发Buildkite、超时对齐）缩短反馈周期，支撑高频次多模态模型迭代
- 执行摘要日志（`--enable-execution-summary`）增强可观测性，对调试复杂多模态管线价值显著

## 4. 值得关注的技术点

- **跨模态代码复用**：Qwen3-Omni Code2Wav复用Qwen3-TTS的`TimeMajorConvStack`，体现模块化设计成熟
- **分布式训练/推理**：MiniMax-H3部分HSDP分片、稀疏并行注意力委托MindIE-SD、分布式offload修复
- **内核级优化**：Hopper上的融合fc1 SwiGLU、种子Talker内核预热，针对特定硬件架构的深度调优
- **协作模式**：多条提交有AI工具（Codex、Claude、Cursor Agent）联合署名，反映AI辅助开发已常态化

## 5. 对项目发展的整体影响

这些提交显示项目正处于**从功能铺开转向生产就绪**的关键阶段：一方面通过密集bugfix和CI治理夯实稳定性，另一方面在多模型（Vidu、MiniMax-H3、MiniCPM-o、Qwen系）× 多硬件（CUDA、Ascend、MUSA、XPU）矩阵上持续扩张覆盖。核心调度与执行架构的渐进重构为后续更大规模的omni模型服务奠定基础，而流式/实时能力的完善则使项目在交互式多模态应用场景中更具竞争力，整体朝着"人人可用的快速廉价全模态服务"愿景稳步推进。

## 详细提交记录

### [6fe1b60](https://github.com/vllm-project/vllm-omni/commit/6fe1b60f5fb8944764204e55eece9b6ee0aed471)

- **作者**: Yucheng Hu
- **时间**: 2026-12-08T23:17:29Z
- **提交信息**: [Bugfix] Restore Qwen2.5-VL M-RoPE positions in LongCat-Image(-Edit) prompt encoding (#11542)

Signed-off-by: Yucheng Hu <yc6820@outlook.com>

### [618418b](https://github.com/vllm-project/vllm-omni/commit/618418b2343a05a1484dc13382868f3d4ace36a1)

- **作者**: wangqiankun13
- **时间**: 2026-12-08T19:50:43Z
- **提交信息**: [Bugfix] Avoid fixed default noise for Ming-Image edits (#11849)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>

### [5167974](https://github.com/vllm-project/vllm-omni/commit/5167974e7f9ed945420a11324c6fa8f731958f65)

- **作者**: Litao Chen
- **时间**: 2026-12-08T18:16:10Z
- **提交信息**: [Bugfix] Preserve TTS benchmark metadata in the default output directory (#11588)

Signed-off-by: Chen12413 <18898662113@163.com>

### [bb49cfc](https://github.com/vllm-project/vllm-omni/commit/bb49cfc818f4ed3f1bebb9d83d3fd81ced870d04)

- **作者**: Maithili Joshi
- **时间**: 2026-12-08T18:05:42Z
- **提交信息**: [Frontend] Define Hy-SimulMT streaming session contract and policy interfaces (#9571)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [33e717a](https://github.com/vllm-project/vllm-omni/commit/33e717a65fca182645ba992587ee393cb7fea4ec)

- **作者**: R0CKSTAR
- **时间**: 2026-12-08T14:54:30Z
- **提交信息**: [Hardware][MUSA] Support Vidu S3 Mini on MUSA S5000 (#11851)

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

### [7c156e8](https://github.com/vllm-project/vllm-omni/commit/7c156e88b94edb1cca1a0a77bebf2dfdc2feb7c4)

- **作者**: kinnara
- **时间**: 2026-12-08T14:52:20Z
- **提交信息**: [MiniMax-H3] Add shift coverage for LightX2V Turbo v1.1 8-step and v1.3 4-step (#11034)

Signed-off-by: kinnara <kinnara1989@gmail.com>
Co-authored-by: Weiming Liao <fayespica@outlook.com>

### [644a232](https://github.com/vllm-project/vllm-omni/commit/644a232f0226035dec3840df713e9e3c8ae4fa16)

- **作者**: Zhongyu Yang
- **时间**: 2026-12-08T14:51:26Z
- **提交信息**: [Bugfix] Make seeded-request scheduler isolation an explicit opt-in (#11246)

Signed-off-by: yangzhongyu <yangzhongyu@modelbest.cn>
Co-authored-by: yangzhongyu <yangzhongyu@modelbest.cn>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [88bd2da](https://github.com/vllm-project/vllm-omni/commit/88bd2dac8e629ab5928f85cf72a9a265373062a5)

- **作者**: Minsub Lee (Matt)
- **时间**: 2026-12-08T14:14:59Z
- **提交信息**: [Bugfix] Left-pad reference audio for Ming-3.0-TTS 0.5B (#11648)

Signed-off-by: matt <matt@rtzr.ai>
Co-authored-by: Codex <codex@openai.com>

### [86b1d74](https://github.com/vllm-project/vllm-omni/commit/86b1d74d1aaec5622601a58d1ba744e417467dbd)

- **作者**: kryocode
- **时间**: 2026-12-08T13:08:17Z
- **提交信息**: [Hardware][Ascend] Delegate MiniMax-H3 sparse parallel attention to MindIE-SD (#10352)

Signed-off-by: kryocode <405832872@qq.com>
Signed-off-by: liuliyang <l00816061@china.huawei.com>
Co-authored-by: TRAE CLI <traecli@bytedance.com>
Co-authored-by: liuliyang <l00816061@china.huawei.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [6971635](https://github.com/vllm-project/vllm-omni/commit/6971635ee67a8d334bcd204256de8e40a9de2cee)

- **作者**: MuweiZ
- **时间**: 2026-12-08T12:53:26Z
- **提交信息**: [Core] [1/N] Make disk backing a first-class, component-declared capability (#10935)

Signed-off-by: MuweiZ <50815423+MuweiZ@users.noreply.github.com>

### [5abb981](https://github.com/vllm-project/vllm-omni/commit/5abb981c7018a94d09b3051170161d46f33fc0a1)

- **作者**: Dong1017
- **时间**: 2026-12-08T12:35:59Z
- **提交信息**: [Core] Dispatch step wait and resume in the main diffusion runner (#11548)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Co-authored-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>
Co-authored-by: kunkunblueberry <kunkunblueberry@users.noreply.github.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

### [d4eeade](https://github.com/vllm-project/vllm-omni/commit/d4eeadee5000e4b7c0403b961488d5964d2e5c1a)

- **作者**: wangyu
- **时间**: 2026-12-08T11:19:58Z
- **提交信息**: [CI/Build] Move HunyuanVideo, LingBot, and Merge TTS cases to weekly (#11798)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [16935e2](https://github.com/vllm-project/vllm-omni/commit/16935e214c7919b359798833f0692d779d23316f)

- **作者**: ChenNingCong
- **时间**: 2026-12-08T10:54:50Z
- **提交信息**: [Perf][Qwen3-Omni] Enable time-major conv stack by default on CUDA for Code2Wav, reusing Qwen3-TTS's `TimeMajorConvStack` (#11810)

Signed-off-by: ChenNingCong <chenningcong393069484@gmail.com>
Signed-off-by: Sy03 <1370724210@qq.com>
Co-authored-by: ChenNingCong <chenningcong393069484@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Sy03 <1370724210@qq.com>

### [b794daf](https://github.com/vllm-project/vllm-omni/commit/b794daf2a58f8522ba8a3da5af01ce8cf85dcc88)

- **作者**: DarkMatter
- **时间**: 2026-12-08T09:47:11Z
- **提交信息**: [Doc][NPU] Refresh the Atlas 800T A3 performance for MiniMax-H3-Image (#11682)

Signed-off-by: DarkMatter9527 <1376576122@qq.com>

### [343ed93](https://github.com/vllm-project/vllm-omni/commit/343ed935f165be975f0f859db6f978dc99a425e0)

- **作者**: Dong1017
- **时间**: 2026-12-08T09:42:00Z
- **提交信息**: [CI/Build] Align MiniMax-H3 startup timeouts on GPU and NPU (#11832)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [921db66](https://github.com/vllm-project/vllm-omni/commit/921db6647c86abd6231aab49d742affb93d27295)

- **作者**: LHXuuu
- **时间**: 2026-12-08T09:21:21Z
- **提交信息**: [Model] Optimize Ming3 Audio Tiny serving (#11349)

Signed-off-by: LHXuuu <xulianhao.xlh@antgroup.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: Zheng Wengang <zwg0606@gmail.com>

### [8468864](https://github.com/vllm-project/vllm-omni/commit/8468864a621b993cd8277da2051cc59e080a521e)

- **作者**: Sheng GAO
- **时间**: 2026-12-08T09:12:41Z
- **提交信息**: [Bugfix] Fix MiniMax-H3 distributed layerwise offload follow-on T2VA failure (#11180)

Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [a129b75](https://github.com/vllm-project/vllm-omni/commit/a129b75a1d9c9f84b7b8dfae538ed01d07f1859f)

- **作者**: amy-why-3459
- **时间**: 2026-12-08T08:11:28Z
- **提交信息**: [Model][Benchmark] MiniCPM-o duplex encoders, scheduling, Talker graphs and realtime profiling (#11382)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Signed-off-by: amy-why-3459 <221522807+amy-why-3459@users.noreply.github.com>
Co-authored-by: amy-why-3459 <221522807+amy-why-3459@users.noreply.github.com>
Co-authored-by: Codex <noreply@openai.com>

### [ee3c7f9](https://github.com/vllm-project/vllm-omni/commit/ee3c7f9475e8a4f38012e1edad1eaa70953ed833)

- **作者**: Yukim1
- **时间**: 2026-12-08T08:03:47Z
- **提交信息**: [CI/Build] Requeue diffusion tests once on CUDA OOM (#10848)

Signed-off-by: zwhzzz0821 <2831474076@qq.com>

### [40b0aeb](https://github.com/vllm-project/vllm-omni/commit/40b0aeb3dfe75041787b352af5e11a915379f767)

- **作者**: SYLAR
- **时间**: 2026-12-08T06:56:34Z
- **提交信息**: [Feature] Add --enable-execution-summary: per-request execution log (#11316)

Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>

### [95e6053](https://github.com/vllm-project/vllm-omni/commit/95e60538572bde67fb319ad8d727888c1b324adb)

- **作者**: wangyu
- **时间**: 2026-12-08T06:26:34Z
- **提交信息**: [CI/Build] Run one Buildkite job from a PR comment (#11294)

Signed-off-by: wangyu <410167048@qq.com>

### [e94eab7](https://github.com/vllm-project/vllm-omni/commit/e94eab7ab9ed7ad0734f74c8d0305d8d6433df02)

- **作者**: y-null
- **时间**: 2026-12-08T05:39:00Z
- **提交信息**: [Hardware][Ascend] Reduce MiniCPM-o duplex input and handoff overhead (#11743)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [3d936fc](https://github.com/vllm-project/vllm-omni/commit/3d936fc5b4ae8592542fa743b543488b14cd91e5)

- **作者**: Dong1017
- **时间**: 2026-12-08T04:56:02Z
- **提交信息**: [Perf][MiniMax-H3] Run the fused fc1 SwiGLU kernel on Hopper (#11729)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [f4326df](https://github.com/vllm-project/vllm-omni/commit/f4326df65b2f20fc4e50eb432d808ee7148e4f7f)

- **作者**: NATURE
- **时间**: 2026-12-08T04:31:12Z
- **提交信息**: [Bugfix] Send realtime benchmark playback ACKs only when advertised (#11786)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [a06306d](https://github.com/vllm-project/vllm-omni/commit/a06306d109ce15804940a58e0e614bdb2afbf830)

- **作者**: wangqiankun13
- **时间**: 2026-12-08T04:30:58Z
- **提交信息**: [CI/Build] Include native step count in Qwen-Image-2.1-Turbo benchmark names (#11827)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>

### [4b8cfd0](https://github.com/vllm-project/vllm-omni/commit/4b8cfd0690a17b3498ea9982edd666b02f54fb5c)

- **作者**: psv666
- **时间**: 2026-12-08T04:18:05Z
- **提交信息**: [CI/Build] Run Qwen3-Omni A3 Seed-TTS benchmarks nightly (#11780)

Signed-off-by: psv666 <2693925048@qq.com>
Signed-off-by: psv666 <150513104+psv666@users.noreply.github.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [c439b68](https://github.com/vllm-project/vllm-omni/commit/c439b68ef05435c93f31b03bb1795f8cf00ed06f)

- **作者**: psv666
- **时间**: 2026-12-08T04:01:37Z
- **提交信息**: [Bugfix] Warm the Qwen3-Omni seeded Talker kernel before serving (#11814)

Signed-off-by: psv666 <2693925048@qq.com>

### [2ac2793](https://github.com/vllm-project/vllm-omni/commit/2ac279339d42ba163863a2220fb0f61d58f1f6fa)

- **作者**: Vidu-S3
- **时间**: 2026-12-08T02:55:46Z
- **提交信息**: [Model] Add Vidu S3 Avatar and Editing pipelines (#11808)

Signed-off-by: Vidu-S3 <vidu_s@163.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>

### [66c240b](https://github.com/vllm-project/vllm-omni/commit/66c240bbe6aeed01e7a5c8d27640e0ae4ebd6a38)

- **作者**: Dong1017
- **时间**: 2026-12-08T02:33:34Z
- **提交信息**: [CI][MiniMax-H3] Gate the partial-HSDP recipe at the official reference (#11657)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [68024ea](https://github.com/vllm-project/vllm-omni/commit/68024ea41d9a1b1a5654fe589472b40c5b1d67ae)

- **作者**: Yi Liu
- **时间**: 2026-12-08T01:26:44Z
- **提交信息**: [Feature][XPU] FastH3 VSA on Intel XPU (#10607)

Signed-off-by: yiliu30 <yi4.liu@intel.com>

### [f7bb2c4](https://github.com/vllm-project/vllm-omni/commit/f7bb2c453a1698422c42d1e2820b608be2d854b9)

- **作者**: Dong1017
- **时间**: 2026-12-08T01:25:45Z
- **提交信息**: [Perf][MiniMax-H3] Allow partial HSDP sharding (#11655)

### [235871b](https://github.com/vllm-project/vllm-omni/commit/235871b08aca6ae9a98a6db9a3a7cafbd027e65c)

- **作者**: wangyu
- **时间**: 2026-12-08T01:17:15Z
- **提交信息**: [CI/Build] Back isolated H100 hf-cache emptyDir with Memory (#11811)

---
